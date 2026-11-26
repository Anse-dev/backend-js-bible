# 05 — HTTP et conception d'API

Une API est un contrat public. Une fois des clients branchés dessus, chaque détail devient permanent (loi de Hyrum). On la conçoit lentement et on l'implémente vite.

## 1. REST bien fait

- Les URL désignent des **ressources** (noms, au pluriel) ; les méthodes HTTP désignent les **actions**.

| Besoin | Requête | Succès |
|---|---|---|
| Lister | `GET /commandes?statut=payee&limit=20` | 200 |
| Lire | `GET /commandes/{id}` | 200, 404 |
| Créer | `POST /commandes` | 201 + `Location` |
| Remplacer | `PUT /commandes/{id}` | 200 ou 204 |
| Modifier partiellement | `PATCH /commandes/{id}` | 200 |
| Supprimer | `DELETE /commandes/{id}` | 204 |
| Action métier | `POST /commandes/{id}/annulation` | 200, 202 ou 409 |

- Une action qui n'est pas un CRUD se modélise comme une sous-ressource (`/annulation`, `/remboursements`), pas comme un verbe dans l'URL.
- Traitement long : réponds `202 Accepted` avec une URL de suivi, ne garde pas la connexion ouverte.

## 2. Format d'erreur unique

Adopte RFC 9457 (Problem Details) et tiens-t'y partout :

```json
{
  "type": "https://api.exemple.com/erreurs/solde-insuffisant",
  "title": "Solde insuffisant",
  "status": 409,
  "code": "SOLDE_INSUFFISANT",
  "detail": "Le solde disponible est de 1500 XOF.",
  "requeteId": "01J9Z..."
}
```

- `code` stable et documenté : les clients branchent dessus, pas sur le texte.
- Jamais de stack trace, de requête SQL ni de nom de table dans une réponse.
- Erreurs de validation : renvoie **toutes** les erreurs d'un coup, avec le chemin du champ.

## 3. Pagination

| | Offset (`?page=3`) | Curseur (`?apres=abc`) |
|---|---|---|
| Simplicité | élevée | moyenne |
| Coût en base | `OFFSET 100000` lit et jette 100 000 lignes | constant, s'appuie sur l'index |
| Stabilité si insertions | doublons ou éléments sautés | stable |
| Aller à la page N | oui | non |

Par défaut : **curseur**, opaque (encodé), basé sur une clé de tri unique, par exemple `(cree_le, id)` :

```sql
SELECT * FROM commandes
WHERE (cree_le, id) < ($1, $2)
ORDER BY cree_le DESC, id DESC
LIMIT 21;   -- 21 pour savoir s'il existe une page suivante
```

Toujours une limite maximale côté serveur. Une liste sans pagination est une panne programmée.

## 4. Idempotence

Le client ne peut pas distinguer « la requête n'est pas arrivée » de « la réponse s'est perdue ». Il va réessayer. Pour toute création ou tout effet financier :

1. Le client envoie `Idempotency-Key: <uuid>`.
2. Le serveur enregistre la clé (contrainte d'unicité) **dans la même transaction** que l'effet.
3. Sur une clé déjà vue : renvoie la réponse stockée, sans rejouer l'effet.
4. Si la clé est réutilisée avec un corps différent : 422.
5. Si la première requête est encore en cours : 409.

Sans cela, un double clic ou un retry réseau facture deux fois.

## 5. Versionnement et évolution

- Changements **compatibles** : ajouter un champ optionnel, un endpoint, une valeur d'énumération (si les clients tolèrent l'inconnu).
- Changements **cassants** : supprimer ou renommer un champ, changer un type, rendre un champ obligatoire, changer une sémantique ou un code d'erreur.
- Privilégie l'évolution additive. Quand il faut casser : nouvelle version (`/v2` ou en-tête), période de dépréciation annoncée (`Deprecation`, `Sunset`), mesure de l'usage de l'ancienne version avant extinction.
- Le serveur doit ignorer les champs inconnus en lecture tolérante et les refuser en écriture stricte ; décide et documente.

## 6. Contrat d'abord

- Écris la spécification **OpenAPI** avant le code, ou génère-la depuis les schémas de validation. Une seule source de vérité pour : validation des entrées, sérialisation des sorties, documentation, clients générés, tests de contrat.
- Valide les **sorties** aussi : c'est ce qui empêche de laisser fuiter un champ interne (`motDePasseHash`).
- Ne renvoie jamais l'entité de base telle quelle. Passe par un DTO de réponse explicite.

## 7. Limitation de débit et protection

- Algorithmes : seau à jetons (autorise les rafales), fenêtre glissante, fenêtre fixe (simple, effet de bord aux frontières).
- Réponds `429` avec `Retry-After`. Limite par clé d'API ou utilisateur, pas seulement par IP.
- En multi-instances, le compteur vit dans Redis (script Lua ou `INCR` + `EXPIRE` atomiques).
- Autres bornes obligatoires : taille du corps, nombre d'éléments dans un tableau, profondeur d'imbrication, durée de requête.

## 8. Au-delà de REST

| Style | Force | Faiblesse | Quand |
|---|---|---|---|
| REST/JSON | universel, cacheable | sur- ou sous-récupération | API publiques, CRUD |
| GraphQL | le client choisit ses champs | N+1 (dataloader), cache et limitation plus durs | fronts variés, agrégation |
| gRPC | binaire, typé, flux, rapide | pas natif navigateur | service à service |
| tRPC | types de bout en bout sans génération | couple client et serveur TS | monorepo TS |
| Webhooks | pousse les événements | livraison au moins une fois, sécurité | notifier des tiers |
| SSE | flux serveur → client simple | unidirectionnel | notifications, progression |
| WebSocket | bidirectionnel | état, mise à l'échelle | chat, temps réel |

### Webhooks : émettre et recevoir

- Émetteur : signe la charge (HMAC-SHA256 avec horodatage), réessaie avec backoff, inclus un identifiant d'événement unique.
- Récepteur : vérifie la signature **sur le corps brut**, refuse les horodatages trop anciens (rejeu), déduplique par identifiant d'événement, répond 2xx vite et traite en asynchrone.

## 9. Liste de contrôle d'un endpoint

- [ ] Authentification et autorisation (au niveau de l'objet, pas seulement de la route)
- [ ] Entrée validée par schéma, bornes sur tailles et listes
- [ ] Sortie filtrée par un DTO explicite
- [ ] Idempotence si effet de bord
- [ ] Pagination si liste
- [ ] Erreurs au format commun, codes stables
- [ ] Timeout sur chaque appel sortant
- [ ] Logs structurés avec identifiant de requête, métriques, trace
- [ ] Documenté dans OpenAPI, testé (nominal, erreurs, droits)

## 10. Exercices

1. Conçois sur papier l'API d'un système de réservation (créneaux, réservations, annulations, paiements). Écris l'OpenAPI avant toute ligne de code.
2. Implémente la pagination par curseur et prouve avec `EXPLAIN ANALYZE` qu'elle reste constante à la page 10 000.
3. Implémente `Idempotency-Key` et teste-le avec 50 requêtes simultanées portant la même clé : un seul effet.
4. Écris un limiteur à seau à jetons en mémoire, puis distribué avec Redis.
5. Écris un récepteur de webhooks : signature, anti-rejeu, déduplication, traitement asynchrone.
6. Fais évoluer une API de façon cassante sans casser un client existant.

## 11. Auto-évaluation

- Pourquoi PUT est idempotent et pas POST ? Comment rendre POST idempotent ?
- Différence entre 401 et 403 ? Entre 400, 409 et 422 ?
- Pourquoi `OFFSET` devient-il lent ?
- Pourquoi vérifier une signature de webhook sur le corps brut et non sur le JSON reparsé ?
- Ajouter une valeur à une énumération en sortie est-il un changement cassant ?

## Ressources

- [HTTP sur MDN](https://developer.mozilla.org/fr/docs/Web/HTTP) — doc, FR — le socle avant tout guide REST.
- [RFC 9110, HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html) — norme, EN — pour trancher toute question de sémantique.
- [RESTful web API design (Microsoft)](https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design) — article, EN — le meilleur guide d'introduction.
- [Zalando RESTful API Guidelines](https://opensource.zalando.com/restful-api-guidelines/) — EN — règles précises et justifiées, à adopter telles quelles.
- [Google AIP](https://google.aip.dev/) — EN — une décision de conception par page (erreurs, pagination, opérations longues).
- [Learn OpenAPI](https://learn.openapis.org/) — doc officielle, EN.
- [Designing robust and predictable APIs with idempotency (Stripe)](https://stripe.com/blog/idempotency) — article, EN ; implémentation PostgreSQL complète chez [brandur.org](https://brandur.org/idempotency-keys).
- [API versioning (Stripe)](https://stripe.com/blog/api-versioning) — article, EN.
- [Scaling your API with rate limiters (Stripe)](https://stripe.com/blog/rate-limiters) — article, EN.
- [Evolving API Pagination at Slack](https://slack.engineering/evolving-api-pagination-at-slack/) — article, EN — de l'offset au curseur.
- [Webhooks.fyi](https://webhooks.fyi/) — EN — bonnes pratiques côté émetteur et récepteur.
- [Learn GraphQL](https://graphql.org/learn/) et [gRPC](https://grpc.io/docs/) — docs officielles, EN.
- [Mise en cache HTTP (MDN)](https://developer.mozilla.org/fr/docs/Web/HTTP/Guides/Caching) — doc, FR.
