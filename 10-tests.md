# 10 — Tests

Un test sert à une chose : pouvoir modifier le code sans peur. Une suite qui casse à chaque refactoring ou qui passe alors que la production est en panne ne remplit pas ce rôle.

## 1. Ce qu'on attend d'un bon test

- **Il échoue quand le comportement casse**, et seulement dans ce cas.
- Il teste un **comportement observable** (entrée → sortie, effet visible), pas l'implémentation.
- Il est **déterministe** : pas d'horloge réelle, d'aléatoire non maîtrisé, d'ordre d'exécution, de réseau externe.
- Il est **lisible** : on comprend le scénario sans ouvrir d'autre fichier.
- Il est **rapide**, sinon personne ne le lance.

Structure : *Préparer, Agir, Vérifier*. Un test, un scénario. Le nom décrit le comportement : « refuse le retrait quand le solde est insuffisant ».

## 2. Quelle forme pour la suite en backend

La pyramide classique (beaucoup d'unitaires, peu d'intégration) convient mal à un backend dont la valeur est dans la base et les échanges. Répartition efficace :

| Niveau | Quoi | Proportion |
|---|---|---|
| **Unitaire** | règles de domaine pures, calculs, machines à états | là où il y a de la logique |
| **Composant / intégration** | le service entier via son API HTTP, **vraie base**, tiers simulés à la frontière réseau | le gros de la suite |
| **Contrat** | accord entre un consommateur et un fournisseur | à chaque frontière entre équipes |
| **Bout en bout** | quelques parcours critiques sur l'environnement déployé | très peu |

Le test de composant donne le meilleur rapport confiance/coût : il traverse la validation, l'autorisation, le SQL réel, les contraintes, les transactions.

```ts
import { test, before, after } from 'node:test';
import assert from 'node:assert/strict';

test('POST /commandes est idempotent sur la même clé', async () => {
  const entetes = { authorization: jetonDe(utilisateur), 'idempotency-key': 'k-1' };
  const corps = { produitId, quantite: 2 };

  const [a, b] = await Promise.all([
    api.post('/commandes', corps, entetes),
    api.post('/commandes', corps, entetes),
  ]);

  for (const r of [a, b]) assert.ok([200, 201, 409].includes(r.status)); // rejouée ou « en cours », jamais 500
  const { rows } = await db.query('SELECT count(*)::int AS n FROM commandes WHERE utilisateur_id = $1', [utilisateur.id]);
  assert.equal(rows[0].n, 1);          // on vérifie l'état, pas seulement la réponse
});
```

## 3. Vraie base, pas de simulacre

- Simuler la base ne teste ni le SQL, ni les contraintes, ni les transactions : précisément ce qui casse.
- **Testcontainers** ou Docker Compose : un PostgreSQL et un Redis réels, mêmes versions qu'en production, migrations appliquées.
- Isolation : chaque test crée ses propres données avec des identifiants uniques. Évite le nettoyage global entre tests, qui interdit le parallélisme.
- Vitesse : conteneur démarré une fois, `fsync=off` en test, base modèle clonée.

## 4. Doublures : le moins possible, au bon endroit

| Doublure | Rôle |
|---|---|
| Stub | renvoie une réponse fixe |
| Fake | implémentation simplifiée qui fonctionne (dépôt en mémoire) |
| Spy | enregistre les appels |
| Mock | vérifie des appels attendus |

Règles :

- Simule ce que tu ne possèdes pas, **à la frontière réseau** (interception HTTP avec `nock`, `msw` ou `undici` MockAgent), pas tes propres classes.
- Préfère un fake à un mock : vérifier « la méthode X a été appelée avec Y » couple le test à l'implémentation.
- Teste aussi les réponses désagréables des tiers : 500, timeout, lenteur, JSON invalide, doublon de webhook.
- Horloge et aléatoire injectés (`mock.timers` de `node:test`, ou une interface `Horloge`).

## 5. Quoi tester en priorité

1. Les règles métier et leurs cas limites (zéro, négatif, vide, maximum, doublon).
2. Les **chemins d'erreur** : ils sont moins exercés et plus bogués que le chemin nominal.
3. L'autorisation : chaque rôle, et l'objet d'un autre utilisateur.
4. La concurrence : deux requêtes simultanées sur la même ressource.
5. L'idempotence : rejouer chaque requête et chaque message.
6. Les migrations : montée, et compatibilité avec la version précédente du code.
7. Chaque bug corrigé : d'abord le test qui le reproduit, puis la correction.

## 6. Techniques avancées

- **Tests basés sur les propriétés** (fast-check) : au lieu d'exemples, tu énonces une propriété (« encoder puis décoder rend l'original », « le total ne dépend pas de l'ordre des lignes ») et l'outil génère des centaines de cas, puis réduit le contre-exemple.
- **Tests de mutation** (Stryker) : l'outil modifie ton code ; si aucun test n'échoue, tes tests ne vérifient rien à cet endroit. La vraie mesure de qualité, là où la couverture ne dit que ce qui a été exécuté.
- **Tests de contrat** (Pact, ou validation des réponses contre l'OpenAPI) : détecter une rupture d'API sans environnement partagé.
- **Tests de charge** (k6, autocannon) : avec des seuils (p95 < 300 ms, erreurs < 0,1 %), sur un jeu de données de taille réaliste.
- **Injection de pannes** (Toxiproxy) : latence, coupures, pour vérifier timeouts, retries et disjoncteurs.

## 7. TDD, sans dogme

Rouge (un test qui échoue) → vert (le minimum pour passer) → refactoring. Excellent pour la logique de domaine et la correction de bugs. Moins adapté à l'exploration. Ce qui compte : que le test ait été vu rouge au moins une fois, sinon tu ne sais pas s'il teste quelque chose.

## 8. Tests instables

Un test qui échoue une fois sur vingt détruit la confiance dans toute la suite. Causes : état partagé, dépendance à l'ordre, horloge réelle, `sleep` au lieu d'attendre une condition, ports fixes, service externe. On le **corrige ou on le supprime** dans la journée ; on ne le relance pas jusqu'à ce qu'il passe.

## 9. Intégration continue

Ordre du plus rapide au plus lent, échec au plus tôt : formatage et lint → types → tests unitaires → tests de composant → build de l'image → analyse de sécurité → déploiement. Objectif : moins de dix minutes. La branche principale est toujours déployable.

## 10. Exercices

1. Écris la suite de composant d'une API de commandes avec Testcontainers : nominal, validation, droits, idempotence, concurrence.
2. Trouve un bug avec fast-check dans une fonction de calcul de remise ou de pagination que tu croyais correcte.
3. Lance Stryker sur un module « couvert à 100 % » et tue les mutants survivants.
4. Remplace des mocks de classes internes par un fake et une interception HTTP ; constate que le refactoring ne casse plus les tests.
5. Écris un test de charge k6 avec seuils et fais-le échouer en introduisant un N+1.
6. Corrige un test instable en trouvant sa cause, pas en ajoutant un retry.

## 11. Auto-évaluation

- Pourquoi 100 % de couverture ne prouve-t-il rien ?
- Pourquoi simuler la base de données est-il un mauvais calcul ?
- Différence entre un mock et un fake, et conséquence sur le refactoring ?
- Comment tester une condition de course de façon reproductible ?
- Qu'est-ce qu'un test de contrat apporte qu'un test bout en bout n'apporte pas ?

## Ressources

- [goldbergyoni/nodejs-testing-best-practices](https://github.com/goldbergyoni/nodejs-testing-best-practices) — dépôt, EN — tests de composant backend avec vraie base ; la stratégie la plus pragmatique.
- [goldbergyoni/javascript-testing-best-practices](https://github.com/goldbergyoni/javascript-testing-best-practices) — dépôt, EN, traduction française incluse.
- [The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html) — article, EN.
- [Software Testing Guide (Martin Fowler)](https://martinfowler.com/testing/) — EN — dont [Mocks Aren't Stubs](https://martinfowler.com/articles/mocksArentStubs.html).
- [Lanceur de tests natif de Node](https://nodejs.org/learn/test-runner/using-test-runner) — doc, EN.
- [Testcontainers pour Node.js](https://testcontainers.com/guides/getting-started-with-testcontainers-for-nodejs/) — doc, EN.
- [fast-check](https://fast-check.dev/) — tests basés sur les propriétés.
- [StrykerJS](https://stryker-mutator.io/docs/stryker-js/getting-started/) — tests de mutation.
- [Pact](https://docs.pact.io/implementation_guides/javascript/readme) — tests de contrat.
- [Grafana k6](https://grafana.com/docs/k6/latest/) et [autocannon](https://github.com/mcollina/autocannon) — tests de charge.
