# 08 — Systèmes distribués

Dès que tu as une base et un serveur, tu as un système distribué. Dès que tu appelles une API de paiement, tu en as un difficile.

## 1. Les huit illusions

1. Le réseau est fiable.
2. La latence est nulle.
3. La bande passante est infinie.
4. Le réseau est sûr.
5. La topologie ne change pas.
6. Il y a un seul administrateur.
7. Le transport ne coûte rien.
8. Le réseau est homogène.

Chacune, crue, produit une panne.

## 2. Le problème fondamental : l'échec partiel

Tu envoies une requête, tu n'as pas de réponse. Trois cas indiscernables : la requête n'est pas arrivée ; elle a été traitée mais la réponse s'est perdue ; elle est encore en cours. **Tu ne peux pas savoir.** Tout le chapitre découle de là.

Conséquence : la livraison « exactement une fois » n'existe pas sur le réseau. On obtient un **effet** exactement une fois par *au moins une fois + idempotence*.

## 3. Le kit de survie de tout appel sortant

```ts
async function appeler<T>(fn: (signal: AbortSignal) => Promise<T>, { essais = 3, timeoutMs = 2000, baseMs = 100 } = {}): Promise<T> {
  let derniere: unknown;
  for (let i = 0; i < essais; i++) {
    try {
      return await fn(AbortSignal.timeout(timeoutMs));          // 1. timeout
    } catch (e) {
      derniere = e;
      if (!estRejouable(e) || i === essais - 1) break;           // 2. ne rejouer que ce qui peut l'être
      const plafond = baseMs * 2 ** i;                           // 3. backoff exponentiel
      await new Promise((r) => setTimeout(r, Math.random() * plafond)); // 4. aléa complet
    }
  }
  throw new Error('appel échoué', { cause: derniere });
}
```

| Mécanisme | Rôle | Piège |
|---|---|---|
| **Timeout** | ne jamais attendre indéfiniment | absent par défaut presque partout |
| **Retry + backoff + aléa** | absorber les pannes brèves | sans aléa : synchronisation des clients ; sans budget : tempête de retries qui achève le service malade |
| **Idempotence** | rendre le retry sûr | à prévoir côté serveur |
| **Disjoncteur** | cesser d'appeler un service en panne, échouer vite | seuils à régler |
| **Cloisonnement (bulkhead)** | une dépendance lente ne consomme pas toutes les ressources | pool ou sémaphore par dépendance |
| **Délestage** | refuser tôt (503) plutôt que s'effondrer | mesurer la file d'attente |
| **Repli (fallback)** | réponse dégradée | le repli doit être testé |
| **Propagation d'échéance** | arrêter le travail dont plus personne n'attend le résultat | transmettre le délai restant |

Ne rejoue que : erreurs réseau, timeouts, 502/503/504, 429 (en respectant `Retry-After`). Jamais un 4xx de validation. Ne rejoue un POST que s'il est idempotent.

Les retries se multiplient entre couches : trois niveaux à trois essais = 27 appels. Ne rejoue qu'à un seul niveau.

## 4. Cohérence

- **CAP** : en cas de partition réseau, il faut choisir entre cohérence (refuser de répondre) et disponibilité (répondre avec une donnée possiblement périmée). Hors partition, le compromis est entre cohérence et latence (PACELC).
- **Linéarisabilité** : tout se passe comme s'il n'y avait qu'une copie. **Cohérence à terme** : les copies convergent si les écritures cessent.
- Garanties intermédiaires utiles à offrir : *lire ses propres écritures*, *lectures monotones*.
- Ce n'est pas un choix global : le solde d'un compte exige de la cohérence forte, le compteur de « j'aime » non. Décide par donnée.

## 5. Temps et ordre

- Les horloges des machines divergent et peuvent reculer. Ne décide jamais d'un ordre entre machines sur la foi d'horodatages locaux.
- Horloges logiques (Lamport, vectorielles) pour ordonner sans horloge commune.
- Pour ordonner dans un seul système : séquence de base, numéro de version, position dans un journal.

## 6. Réplication et consensus

| Modèle | Idée | Compromis |
|---|---|---|
| Meneur unique | les écritures passent par un nœud | simple ; retard des répliques ; bascule délicate |
| Multi-meneurs | plusieurs nœuds acceptent les écritures | conflits à résoudre |
| Sans meneur (quorum) | W + R > N | cohérence réglable, réparation en lecture |

- **Consensus** (Raft, Paxos) : faire s'accorder des nœuds sur une suite de décisions malgré les pannes, tant qu'une majorité vit. C'est ce qui tourne dans etcd, Consul, Kafka (KRaft). Lis l'article Raft : il est fait pour être compris.
- **Split brain** : deux nœuds se croient meneurs. Remède : quorum et jetons de clôture.
- **Verrou distribué** : un verrou avec expiration peut être perdu sans que son détenteur le sache (pause GC, réseau). Pour la correction, il faut un **jeton de clôture** monotone vérifié par la ressource. Un verrou Redis convient pour l'efficacité (éviter un travail en double), pas pour la sécurité.

## 7. Messagerie

| | File (RabbitMQ, SQS, BullMQ) | Journal (Kafka, Redpanda, NATS JetStream) |
|---|---|---|
| Modèle | un message, un consommateur, puis supprimé | journal durable, relecture possible, groupes de consommateurs |
| Ordre | au mieux | garanti par partition |
| Usage | tâches de fond | flux d'événements, intégration entre services |

Règles :

- Livraison **au moins une fois** : chaque consommateur est idempotent (table des messages traités avec contrainte d'unicité, dans la même transaction que l'effet).
- L'ordre n'est garanti que par clé de partition. Conçois pour tolérer le désordre, ou choisis la clé avec soin.
- **File de lettres mortes** après N échecs, avec alerte. Un message empoisonné ne doit pas bloquer la file.
- Surveille le **retard des consommateurs** : c'est la métrique reine.
- Évolution des schémas de messages : même discipline que pour une API.

## 8. Le problème de la double écriture et l'outbox

```ts
await db.commit(commande);
await bus.publier('CommandeCreee');   // crash ici : la commande existe, l'événement est perdu
```

Inverser l'ordre ne règle rien. La solution est l'**outbox transactionnelle** :

1. Dans la **même transaction**, écris la donnée métier et une ligne dans une table `outbox`.
2. Un relais lit la table (sondage avec `SKIP LOCKED`, ou capture des changements via le WAL avec Debezium) et publie.
3. Il marque la ligne comme publiée. Doublons possibles en cas de crash, d'où l'idempotence en face.

Côté réception, le symétrique s'appelle **inbox**.

## 9. Transactions entre services : la saga

Pas de transaction distribuée en pratique (2PC bloque et couple). À la place, une **saga** : une suite de transactions locales, chacune avec une **compensation**.

```
réserver stock → débiter paiement → créer expédition
      ↓ échec du paiement
libérer stock
```

- **Chorégraphie** : chaque service réagit aux événements. Simple à démarrer, difficile à suivre au-delà de trois étapes.
- **Orchestration** : un coordinateur pilote (machine à états persistée, ou moteur comme Temporal). Plus lisible, plus facile à superviser.
- Une compensation n'est pas un retour arrière : c'est une nouvelle action métier (remboursement), et elle peut échouer elle aussi.
- Les états intermédiaires sont visibles : modélise-les (`en_attente_de_paiement`).

## 10. Mise à l'échelle

- **Sans état** dans les processus : l'état vit dans la base, le cache, le stockage objet. C'est ce qui permet d'ajouter des instances.
- Répartition de charge, vérifications de santé (vivacité ≠ disponibilité), mise à l'échelle automatique.
- Partitionnement : par plage, par hachage, hachage cohérent. Attention aux clés chaudes.
- **Contre-pression de bout en bout** : une file sans borne ne fait que retarder l'effondrement. Borne tout.
- Multi-locataire : isoler le voisin bruyant (quotas, files par locataire).

## 11. Conception de système : la méthode

1. **Exigences** fonctionnelles et non fonctionnelles, chiffrées (utilisateurs, req/s, volume, latence, disponibilité).
2. **Estimations** de coin de table.
3. **API** et **modèle de données**.
4. **Schéma d'ensemble** : client, répartiteur, services, stockage, cache, files.
5. **Approfondir** les deux points durs.
6. **Goulots, pannes, compromis** : que se passe-t-il si chaque boîte tombe ?

Sujets classiques à savoir traiter : raccourcisseur d'URL, limiteur de débit, fil d'actualité, messagerie instantanée, notifications, traitement de paiements, planificateur de tâches, stockage de fichiers, recherche, classement temps réel.

## 12. Exercices

1. Implémente l'outbox sur PostgreSQL, tue le processus à des instants aléatoires et prouve qu'aucun événement n'est perdu.
2. Écris un consommateur idempotent et envoie-lui chaque message trois fois dans le désordre.
3. Écris un disjoncteur (fermé, ouvert, semi-ouvert) et teste-le contre un service qui tombe.
4. Implémente une saga de commande orchestrée, avec compensations et reprise après crash de l'orchestrateur.
5. Fais les défis Gossip Glomers (diffusion, compteur, journal répliqué, transactions).
6. Implémente Raft (élection puis réplication de journal) en suivant l'article.
7. Avec Toxiproxy, injecte latence et coupures entre ton service et sa base ; observe, corrige.

## 13. Auto-évaluation

- Pourquoi « exactement une fois » est-il impossible, et qu'obtient-on à la place ?
- Pourquoi un retry sans aléa aggrave-t-il une panne ?
- Pourquoi un verrou Redis ne suffit-il pas à garantir l'exclusion mutuelle ?
- Quelle différence entre outbox par sondage et par capture des changements ?
- Que signifie W + R > N ?
- Quelle différence entre sonde de vivacité et sonde de disponibilité, et que se passe-t-il si on les confond ?

## Ressources

**Intuitions**

- [Fallacies of distributed computing](http://en.wikipedia.org/wiki/Fallacies_of_distributed_computing) — EN.
- [Distributed Systems for Fun and Profit](http://book.mixu.net/distsys/) — livre court et gratuit, EN — temps, ordre, réplication, CAP.
- [The CAP FAQ](https://github.com/henryr/cap-faq) — EN — ce que CAP dit et ne dit pas.
- [donnemartin/system-design-primer](https://github.com/donnemartin/system-design-primer) — dépôt, EN — le classique de la conception de systèmes.
- [karanpratapsingh/system-design](https://github.com/karanpratapsingh/system-design) — dépôt, EN — plus linéaire, du DNS aux études de cas.
- [ByteByteGoHq/system-design-101](https://github.com/ByteByteGoHq/system-design-101) — dépôt, EN — un schéma par concept.

**Cours**

- [Distributed Systems, Martin Kleppmann (Cambridge)](https://www.youtube.com/playlist?list=PLeKd45zvjcDFUEv_ohr_HdUFe97RItdiB) — vidéos, EN — environ sept heures limpides.
- [aphyr/distsys-class](https://github.com/aphyr/distsys-class) — plan de cours, EN — par l'auteur de Jepsen, très orienté production.
- [MIT 6.5840, Distributed Systems](https://pdos.csail.mit.edu/6.824/) — cours et travaux pratiques, EN — MapReduce, Raft, magasin répliqué.

**Articles fondateurs**

- [Raft](https://raft.github.io/) — le consensus conçu pour être compris.
- [Paxos Made Simple (Lamport)](https://www.microsoft.com/en-us/research/publication/paxos-made-simple/)
- [Time, Clocks, and the Ordering of Events (Lamport)](https://amturing.acm.org/p558-lamport.pdf)
- [Dynamo (Amazon)](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
- [Spanner (Google)](https://static.googleusercontent.com/media/research.google.com/en//archive/spanner-osdi2012.pdf)
- [Kafka](http://notes.stephenholiday.com/Kafka.pdf) et [The Log (Jay Kreps)](http://engineering.linkedin.com/distributed-systems/log-what-every-software-engineer-should-know-about-real-time-datas-unifying)
- [PACELC (Abadi)](http://cs-www.cs.yale.edu/homes/dna/papers/abadi-pacelc.pdf)
- [papers-we-love](https://github.com/papers-we-love/papers-we-love) — bibliothèque d'articles classés par thème.

**Patrons**

- [Idempotency (Stripe)](https://stripe.com/blog/idempotency) et [Idempotency Keys in Postgres (brandur)](https://brandur.org/idempotency-keys) — EN.
- [Microservices.io, catalogue](http://microservices.io/patterns) — saga, outbox transactionnelle, CQRS.
- [Patterns of Distributed Systems (Unmesh Joshi)](https://martinfowler.com/articles/patterns-of-distributed-systems/) — EN — les briques internes de Kafka, etcd, Cassandra.
- [How to do distributed locking (Kleppmann)](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html) — EN — à lire avant tout verrou Redis.
- [Amazon Builders' Library](https://aws.amazon.com/builders-library/) — EN — commence par [timeouts, retries et backoff avec jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/).

**Messagerie**

- [RabbitMQ Tutorials](https://www.rabbitmq.com/getstarted.html), [Apache Kafka](https://kafka.apache.org/quickstart), [NATS](https://docs.nats.io) — docs officielles, EN.

**Pratique**

- [Gossip Glomers](https://fly.io/dist-sys/) — défis de systèmes distribués, validés par [Maelstrom](https://github.com/jepsen-io/maelstrom) ; faisables en Node.
