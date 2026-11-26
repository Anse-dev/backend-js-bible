# Backend JS Bible

Le chemin complet pour passer de « je fais marcher une API » à « je conçois, livre et exploite des systèmes backend fiables », en JavaScript et TypeScript.

Ce dépôt condense deux choses :

1. **Le savoir** — seize chapitres denses : modèles mentaux, règles, pièges, code, exercices, questions d'auto-évaluation.
2. **Les sources** — environ 300 ressources gratuites triées (cours de Harvard, du MIT, de Stanford, de CMU et de Berkeley, livres en accès libre, dépôts publics, documentation officielle, articles d'ingénierie), rangées par chapitre et par ordre de difficulté.

## Ce que ce dépôt est, et ce qu'il n'est pas

Soyons honnêtes : aucun document ne transfère quarante ans d'expérience. L'expérience, ce sont des systèmes construits, cassés et réparés. Ce que ce dépôt fait, c'est t'éviter les détours : il te dit **quoi** apprendre, **dans quel ordre**, **avec quelle source**, et **comment vérifier** que c'est acquis. Le niveau vient des projets du chapitre 13, pas de la lecture.

Compte **18 à 24 mois** à dix heures par semaine pour atteindre un vrai niveau senior en partant d'un niveau débutant confirmé. Le niveau au-delà (staff) se gagne ensuite en production.

## Sommaire

| # | Chapitre | Ce que tu y gagnes |
|---|---|---|
| 00 | [État d'esprit](00-etat-d-esprit.md) | La façon de raisonner : lois, méthode de résolution, débogage, compromis |
| 01 | [Fondations informatiques](01-fondations-cs.md) | Complexité, structures de données, système, réseau, concurrence |
| 02 | [JavaScript en profondeur](02-javascript-profond.md) | Fermetures, `this`, boucle d'événements, asynchrone, mémoire, V8 |
| 03 | [TypeScript](03-typescript.md) | Rendre les états invalides irreprésentables |
| 04 | [Node.js de l'intérieur](04-nodejs-interne.md) | libuv, flux, contre-pression, workers, arrêt propre |
| 05 | [HTTP et conception d'API](05-http-et-api.md) | REST, erreurs, pagination, idempotence, versionnement, webhooks |
| 06 | [Bases de données](06-bases-de-donnees.md) | Modélisation, index, transactions, isolation, migrations, cache |
| 07 | [Architecture et conception](07-architecture-et-design.md) | Couplage, hexagonal, DDD, monolithe modulaire, ADR |
| 08 | [Systèmes distribués](08-systemes-distribues.md) | Échec partiel, retries, outbox, sagas, consensus, messagerie |
| 09 | [Sécurité](09-securite.md) | Authentification, autorisation, injections, secrets, OWASP |
| 10 | [Tests](10-tests.md) | Tests de composant, doublures, propriétés, mutation, charge |
| 11 | [Performance et observabilité](11-performance-et-observabilite.md) | Logs, métriques, traces, SLO, profilage, fuites mémoire |
| 12 | [Production et DevOps](12-production-et-devops.md) | Conteneurs, CI/CD, déploiement, incidents, post-mortems |
| 13 | [Les douze projets](13-projets.md) | Le parcours pratique, du CLI au magasin répliqué par Raft |
| 14 | [Lire du code de production](14-lire-du-code.md) | Quelles codebases lire, quoi y lire, quels blogs suivre |
| 15 | [Listes de contrôle](15-checklists.md) | Revue de code, mise en production, design doc, ADR, post-mortem, diagnostic |

## Le parcours en cinq paliers

Chaque palier a une condition de sortie vérifiable. Tant qu'elle n'est pas remplie, tu ne passes pas au suivant.

### Palier 1 — Apprenti (3 à 4 mois)

*Tu sais écrire un service correct.*

- Chapitres : 00, 02, 03, début de 01 (complexité, structures), début de 04.
- Projets : 1, 2, 3.
- Cours d'appui : CS50x, Le Tutoriel JavaScript Moderne, TypeScript Handbook.
- **Sortie** : une API authentifiée sur PostgreSQL, en TypeScript strict, testée contre une vraie base, sans `any`, que tu peux expliquer ligne par ligne.

### Palier 2 — Praticien (4 à 5 mois)

*Tu sais ce qu'il y a sous le framework.*

- Chapitres : 01 (système, réseau), 04 en entier, 05, 06.
- Projets : 4, 5, 6, 7.
- Cours d'appui : The Missing Semester, Use The Index Luke, High Performance Browser Networking, CS50 SQL.
- **Sortie** : tu as écrit un serveur HTTP sur TCP et une file de jobs fiable ; tu lis un plan d'exécution ; tu expliques la boucle d'événements au tableau, phases comprises.

### Palier 3 — Concepteur (4 à 5 mois)

*Tu conçois des systèmes qui tiennent dans le temps.*

- Chapitres : 07, 09, 10, lecture régulière du 14.
- Projets : 8, 9, 10.
- Cours d'appui : CMU 15-445, PortSwigger Web Security Academy, domain-driven-hexagon, nodejs-testing-best-practices.
- **Sortie** : un produit multi-locataire dont le métier se teste sans base, où changer de fournisseur de paiement ne touche qu'un adaptateur, et qui résiste à ta propre tentative d'attaque.

### Palier 4 — Exploitant (4 à 6 mois)

*Tu livres et tu exploites.*

- Chapitres : 08, 11, 12, 15.
- Projets : 11, puis Gossip Glomers.
- Cours d'appui : cours de Martin Kleppmann, Google SRE Book, Amazon Builders' Library.
- **Sortie** : déploiement sous charge sans requête perdue, SLO et alertes en place, restauration chronométrée, un post-mortem rédigé.

### Palier 5 — Maître (continu)

*Tu rends les autres meilleurs.*

- Projet 12 (Raft), MIT 6.5840, CMU 15-721, articles fondateurs.
- Contributions à des projets libres, design docs, revues de code, mentorat.
- **Sortie** : il n'y en a pas. C'est une pratique.

## La routine

| Fréquence | Quoi |
|---|---|
| Chaque jour | 30 minutes de lecture de code de production (chapitre 14) |
| Chaque semaine | Un kata de mémoire (chapitre 13), un article d'ingénierie, une avancée sur le projet en cours |
| Chaque mois | Relire les questions d'auto-évaluation des chapitres terminés ; écrire une page sur ce que tu as appris |
| Chaque projet | README, ADR, journal des erreurs commises |
| Chaque bug difficile | Une entrée dans ton journal : hypothèse, mesure, cause, prévention |

## Si tu ne devais retenir que vingt ressources

| Sujet | Ressource |
|---|---|
| Socle | [CS50x (Harvard)](https://cs50.harvard.edu/x/) |
| Outillage | [The Missing Semester (MIT)](https://missing.csail.mit.edu/) |
| JavaScript | [Le Tutoriel JavaScript Moderne](https://fr.javascript.info/) |
| JavaScript, le pourquoi | [You Don't Know JS Yet](https://github.com/getify/You-Dont-Know-JS) |
| Boucle d'événements | [What the heck is the event loop anyway?](https://www.youtube.com/watch?v=8aGhZQkoFbQ) |
| TypeScript | [Total TypeScript Essentials](https://www.totaltypescript.com/books/total-typescript-essentials) |
| Node | [Bonnes pratiques Node.js](https://github.com/goldbergyoni/nodebestpractices/blob/master/README.french.md) |
| Node, interne | [Don't Block the Event Loop](https://nodejs.org/learn/asynchronous-work/dont-block-the-event-loop) |
| Système | [Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/) |
| Réseau | [High Performance Browser Networking](https://hpbn.co/) |
| API | [Zalando RESTful API Guidelines](https://opensource.zalando.com/restful-api-guidelines/) |
| Idempotence | [Idempotency (Stripe)](https://stripe.com/blog/idempotency) |
| Index | [Use The Index, Luke](https://use-the-index-luke.com/) |
| Bases, interne | [CMU 15-445](https://15445.courses.cs.cmu.edu/fall2025/) |
| Architecture | [domain-driven-hexagon](https://github.com/Sairyss/domain-driven-hexagon) |
| Distribué, théorie | [Cours de Martin Kleppmann](https://www.youtube.com/playlist?list=PLeKd45zvjcDFUEv_ohr_HdUFe97RItdiB) |
| Distribué, pratique | [MIT 6.5840](https://pdos.csail.mit.edu/6.824/) |
| Sécurité | [PortSwigger Web Security Academy](https://portswigger.net/web-security/all-materials) |
| Tests | [nodejs-testing-best-practices](https://github.com/goldbergyoni/nodejs-testing-best-practices) |
| Fiabilité | [Google SRE Book](https://sre.google/sre-book/table-of-contents/) |

Et un seul livre payant, s'il n'en fallait qu'un : *Designing Data-Intensive Applications* de Martin Kleppmann.

## Sur les liens

Les liens ont été vérifiés le 26 novembre 2026 : les dépôts GitHub et les pages nodejs.org par ouverture directe, les autres par recoupement dans des résultats de recherche. Le web bouge ; si un lien est mort, cherche le titre. Les ressources payantes ou partiellement payantes sont signalées comme telles. La quasi-totalité est en anglais : l'offre francophone de ce niveau est mince, et lire l'anglais technique fait partie du métier.
