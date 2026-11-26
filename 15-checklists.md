# 15 — Listes de contrôle

L'expérience condensée en cases à cocher. À copier dans tes modèles de demande de fusion et de design doc.

## Avant d'écrire du code

- [ ] Je peux énoncer le problème en une phrase, et dire pour qui.
- [ ] Je connais les volumes : requêtes par seconde, taille des données, latence acceptable.
- [ ] J'ai listé les invariants métier.
- [ ] J'ai listé ce qui peut échouer et ce que fait le système dans chaque cas.
- [ ] J'ai envisagé au moins deux solutions, dont « ne rien construire ».
- [ ] Je sais comment revenir en arrière.

## Revue de code (la sienne d'abord)

**Correction**

- [ ] Les cas limites sont traités : vide, nul, zéro, négatif, très grand, doublon.
- [ ] Deux exécutions simultanées ne corrompent rien (cherche chaque « lire puis écrire »).
- [ ] Rejouer l'opération ne double pas l'effet.
- [ ] Les erreurs sont traitées ou propagées avec contexte ; aucun `catch` vide.
- [ ] Aucun `await` oublié ; aucune promesse flottante.

**Données**

- [ ] Les écritures liées sont dans une même transaction ; la transaction est courte et sans appel réseau.
- [ ] Les requêtes utilisent un index (plan vérifié sur un volume réaliste).
- [ ] Pas de N+1 ; pas de `SELECT *` sur une liste ; pas de liste sans limite.
- [ ] La migration est rétrocompatible avec la version précédente du code et ne verrouille pas une grande table.

**Sécurité**

- [ ] Entrées validées par schéma, champs inconnus refusés.
- [ ] Autorisation vérifiée sur l'objet, pas seulement sur la route.
- [ ] Aucune concaténation dans du SQL, une commande ou un chemin.
- [ ] Aucun secret ni donnée personnelle dans les logs ou les réponses.
- [ ] Sortie filtrée par un DTO explicite.

**Robustesse**

- [ ] Chaque appel sortant a un timeout.
- [ ] Les retries sont bornés, avec backoff et aléa, uniquement sur des opérations idempotentes.
- [ ] Toute file, tout cache, tout tampon est borné.

**Exploitabilité**

- [ ] Logs structurés avec identifiant de corrélation ; métriques pour le nouveau chemin.
- [ ] Un drapeau de fonctionnalité si le changement est risqué.
- [ ] Je saurais diagnostiquer une panne de ce code à trois heures du matin avec ce qui est journalisé.

**Lisibilité**

- [ ] Les noms disent l'intention, dans le vocabulaire du métier.
- [ ] Les commentaires expliquent le pourquoi, pas le quoi.
- [ ] Le changement est petit ; ce qui n'a rien à voir est dans une autre demande.
- [ ] Les tests décrivent le comportement et échoueraient si je cassais la règle.

## Prêt pour la production

**Service**

- [ ] Configuration validée au démarrage ; échec immédiat et explicite si elle est invalide.
- [ ] Arrêt propre sur `SIGTERM` (testé).
- [ ] Sondes de vivacité et de disponibilité distinctes.
- [ ] Processus sans état local ; plusieurs instances possibles.
- [ ] Limites : taille de corps, débit, durée de requête, taille de pool.
- [ ] `unhandledRejection` et `uncaughtException` journalisées, puis sortie.

**Données**

- [ ] Sauvegardes automatiques et restauration **testée** ; RPO et RTO connus.
- [ ] `statement_timeout`, `lock_timeout`, `idle_in_transaction_session_timeout` réglés.
- [ ] Taille totale des pools inférieure aux connexions disponibles.
- [ ] Procédure de migration et de retour arrière écrite.

**Observabilité**

- [ ] Tableau de bord RED par service ; métriques de la boucle d'événements et du tas.
- [ ] Traces distribuées avec propagation du contexte.
- [ ] SLO définis ; alertes sur la consommation du budget ; chaque alerte a sa fiche de conduite.

**Sécurité**

- [ ] HTTPS, en-têtes de sécurité, CORS restreint.
- [ ] Secrets dans un gestionnaire, rotation possible.
- [ ] Dépendances auditées en CI ; image non root, analysée.
- [ ] Journal d'audit des actions sensibles.

**Livraison**

- [ ] Chaîne CI complète sous dix minutes.
- [ ] Déploiement progressif, retour arrière en une commande, testé.
- [ ] Test de charge réalisé ; point de rupture et ressource limitante connus.
- [ ] Coût mensuel estimé.

## Design doc : gabarit

1. **Contexte et problème** — pourquoi maintenant.
2. **Objectifs et non-objectifs.**
3. **Exigences chiffrées** — charge, latence, disponibilité, cohérence, sécurité, coût.
4. **Proposition** — schéma, API, modèle de données, flux principaux.
5. **Modes d'échec** — pour chaque composant : que se passe-t-il s'il tombe, ralentit, répond en double.
6. **Alternatives écartées** — et pourquoi.
7. **Migration, déploiement, retour arrière.**
8. **Observabilité et exploitation.**
9. **Questions ouvertes.**

## ADR : gabarit

```markdown
# ADR-012 : File de jobs sur PostgreSQL plutôt que Redis

Date : 2026-11-26 — Statut : accepté

## Contexte
Ce qui nous force à décider, contraintes, chiffres.

## Décision
Ce qu'on fait, en une ou deux phrases.

## Options écartées
- Option B : pourquoi non.
- Option C : pourquoi non.

## Conséquences
Ce que ça nous apporte, ce que ça nous coûte, ce qui déclencherait une révision.
```

## Post-mortem : gabarit

1. **Résumé** — trois phrases.
2. **Impact** — qui, combien, combien de temps.
3. **Chronologie** — horodatée, factuelle.
4. **Détection** — comment l'a-t-on su, aurait-on pu le savoir plus tôt.
5. **Causes** — techniques et organisationnelles ; jamais « erreur humaine ».
6. **Ce qui a bien fonctionné.**
7. **Actions** — chacune avec responsable et échéance.

## Diagnostic rapide en production

| Symptôme | Regarde d'abord |
|---|---|
| Latence qui monte partout | retard de la boucle d'événements, saturation du pool de connexions, dépendance lente (traces) |
| Latence sur un endpoint | plan de la requête SQL, N+1, appel tiers sans timeout |
| Erreurs 502/504 intermittentes | `keepAliveTimeout` face au répartiteur, arrêt non propre pendant les déploiements |
| Mémoire qui monte, redémarrages (code 137) | fuite (instantanés du tas), limite du conteneur face à `--max-old-space-size` |
| CPU à 100 % sur un cœur | boucle bloquée : profil CPU, regex, gros JSON |
| `EMFILE` | fuite de descripteurs, `ulimit -n` |
| Connexions à la base épuisées | transaction non fermée, pool × instances trop grand, `idle in transaction` |
| Interblocages | ordre d'acquisition des verrous |
| Doublons (commande, paiement, e-mail) | idempotence manquante sur un retry ou un message rejoué |
| Données incohérentes entre services | double écriture sans outbox, consommateur non idempotent |
| File qui grossit | retard des consommateurs, message empoisonné, pas de lettres mortes |
| Tout tombe après la panne d'un tiers | pas de timeout, pas de disjoncteur, retries en cascade |
