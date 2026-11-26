# 14 — Lire du code de production

Les écrivains lisent. Les ingénieurs expérimentés aussi. Trente minutes par jour dans une codebase reconnue transmettent ce qu'aucun cours ne formalise : les conventions, la gestion des cas tordus, ce que les auteurs ont choisi de **ne pas** faire.

## Méthode

1. **Pars d'une question**, pas du premier fichier. « Comment Fastify encapsule-t-il un plugin ? », « Que fait `pg` quand la connexion tombe en pleine requête ? »
2. Lis le README, la doc d'architecture et `CONTRIBUTING` s'ils existent.
3. Trouve le point d'entrée (`main`/`exports` de `package.json`) et suis **un seul** chemin d'exécution de bout en bout.
4. Lance le code sous débogueur (`node --inspect-brk`) avec un point d'arrêt et remonte la pile.
5. Lis les **tests** : ils documentent les cas limites.
6. Lis l'historique : `git log -S`, `git blame`, puis la demande de fusion et sa discussion. C'est là qu'est le « pourquoi ».
7. Écris une page de synthèse. Si tu ne peux pas, tu n'as pas compris.
8. Pour aller au bout : corrige un bug étiqueté « good first issue ».

## Par où commencer

| Ordre | Dépôt | Ce qu'il faut y lire | Ce que tu en retires |
|---|---|---|---|
| 1 | [sindresorhus/p-limit](https://github.com/sindresorhus/p-limit) | le fichier unique | concurrence de promesses ; à réécrire de tête |
| 2 | [expressjs/express](https://github.com/expressjs/express) | `lib/application.js`, `lib/response.js`, le routeur | la chaîne de middlewares, lisible en une soirée |
| 3 | [nodejs/node](https://github.com/nodejs/node) | `lib/events.js`, `lib/net.js`, `lib/http.js`, `lib/internal/streams/` | ce que font réellement tes `await` et tes flux |
| 4 | [fastify/fastify](https://github.com/fastify/fastify) | cycle de vie des hooks, encapsulation des plugins, sérialisation par schéma | une API conçue pour la performance |
| 5 | [pinojs/pino](https://github.com/pinojs/pino) | sérialisation, écriture asynchrone, transports en workers | pourquoi un logger peut être rapide |
| 6 | [nodejs/undici](https://github.com/nodejs/undici) | Dispatcher, Pool, Client | keep-alive, pipelining, timeouts : le moteur de `fetch` |
| 7 | [brianc/node-postgres](https://github.com/brianc/node-postgres) | `pg-protocol`, `pg-pool` | ce qui se passe sous tout ORM |
| 8 | [taskforcesh/bullmq](https://github.com/taskforcesh/bullmq) | scripts Lua, classe Worker, jobs bloqués | une file fiable et atomique |
| 9 | [honojs/hono](https://github.com/honojs/hono) | les routeurs, `compose` | TypeScript avancé, portabilité multi-runtime |
| 10 | [kysely-org/kysely](https://github.com/kysely-org/kysely) | l'AST de requêtes, les plugins | l'inférence de types appliquée à SQL |
| 11 | [nestjs/nest](https://github.com/nestjs/nest) | `packages/core` : conteneur, scanner de modules, pipeline | démystifie décorateurs et injection |
| 12 | [medusajs/medusa](https://github.com/medusajs/medusa) | modules, moteur de workflows avec compensation | un vrai domaine métier, des sagas réelles |

## Autres codebases instructives

**Accès aux données**

- [drizzle-team/drizzle-orm](https://github.com/drizzle-team/drizzle-orm) — `drizzle-orm/src/pg-core` et le gabarit `sql` : du SQL typé sans génération de code.
- [prisma/prisma](https://github.com/prisma/prisma) — `packages/client` : génération de types depuis le schéma, transactions interactives.
- [knex/knex](https://github.com/knex/knex) — compilation par dialecte, pool, verrou des migrations.
- [typeorm/typeorm](https://github.com/typeorm/typeorm) — `src/query-builder`, `src/persistence` (Unit of Work) ; à lire aussi pour ses compromis discutables.
- [redis/ioredis](https://github.com/redis/ioredis) et [redis/node-redis](https://github.com/redis/node-redis) — pipeline, reconnexion, cluster ; deux conceptions à comparer.

**Applications complètes**

- [trpc/trpc](https://github.com/trpc/trpc) — `packages/server` : inférence de bout en bout sans génération.
- [strapi/strapi](https://github.com/strapi/strapi) — système de plugins, génération d'API depuis des types de contenu.
- [directus/directus](https://github.com/directus/directus) — dossier `api/` : permissions fines, introspection d'un schéma SQL existant (licence à code source disponible).
- [payloadcms/payload](https://github.com/payloadcms/payload) — configuration par le code, hooks, contrôle d'accès, adaptateurs de base.
- [n8n-io/n8n](https://github.com/n8n-io/n8n) — `packages/workflow`, `packages/core` : moteur d'exécution, mode file avec workers (licence fair-code).
- [calcom/cal.com](https://github.com/calcom/cal.com) — monorepo tRPC + Prisma, logique de disponibilités et de fuseaux horaires.
- [supabase/supabase](https://github.com/supabase/supabase) — assemblage des services et politiques de sécurité au niveau ligne.

**Exemples d'architecture et gabarits**

- [Sairyss/domain-driven-hexagon](https://github.com/Sairyss/domain-driven-hexagon) — DDD, hexagonal et CQRS expliqués puis implémentés en NestJS. Lis le README en entier, puis le module `user`.
- [practicajs/practica](https://github.com/practicajs/practica) — les bonnes pratiques Node transformées en code (erreurs, configuration, tests).
- [fastify/demo](https://github.com/fastify/demo) — la structure recommandée par la communauté Fastify.
- [santiq/bulletproof-nodejs](https://github.com/santiq/bulletproof-nodejs) — architecture en trois couches avec Express ; bon palier avant l'hexagonal.
- [realworld-apps/realworld](https://github.com/realworld-apps/realworld) — la même application dans des dizaines de piles ; compare [l'implémentation Express](https://github.com/gothinkster/node-express-realworld-example-app) et [l'implémentation NestJS](https://github.com/lujakob/nestjs-realworld-example-app).
- [kgrzybek/modular-monolith-with-ddd](https://github.com/kgrzybek/modular-monolith-with-ddd) — en C#, mais les décisions d'architecture et leur documentation sont exemplaires et transposables.
- [oskardudycz/EventSourcing.NodeJS](https://github.com/oskardudycz/EventSourcing.NodeJS) — event sourcing en Node et TypeScript.

**Annuaires**

- [sindresorhus/awesome-nodejs](https://github.com/sindresorhus/awesome-nodejs) — à consulter avant d'écrire ou d'ajouter une dépendance.
- [nestjs/awesome-nestjs](https://github.com/nestjs/awesome-nestjs) — projets NestJS réels à lire.

## Lecture au long cours

Un article par semaine, pas plus, mais chaque semaine.

**Blogs d'ingénierie**

- [Stripe Engineering](https://stripe.com/blog/engineering) — idempotence, versionnement d'API, lignes de log canoniques.
- [Cloudflare Blog](https://blog.cloudflare.com/) — les meilleurs post-mortems publics ; lis chaque rapport d'incident.
- [Netflix TechBlog](https://netflixtechblog.com/) — résilience, observabilité, ingénierie du chaos.
- [Discord : How Discord Stores Trillions of Messages](https://discord.com/blog/how-discord-stores-trillions-of-messages) — une migration de base sans interruption.
- [Shopify Engineering](https://shopify.engineering/) — monolithe modulaire, sharding, pics de charge.
- [GitHub Engineering](https://github.blog/engineering/) — infrastructure Git, rapports de disponibilité.
- [Figma Engineering](https://www.figma.com/blog/engineering/) — mise à l'échelle de PostgreSQL.
- [kilimchoi/engineering-blogs](https://github.com/kilimchoi/engineering-blogs) — annuaire pour bâtir son flux RSS.
- [binhnguyennus/awesome-scalability](https://github.com/binhnguyennus/awesome-scalability) — articles classés par principe.

**Auteurs**

- [danluu.com](https://danluu.com/) — essais appuyés sur des données ; commence par [Reading postmortems](https://danluu.com/postmortem-lessons/).
- [Julia Evans](https://jvns.ca/) — réseau, Linux et débogage expliqués simplement ; lis [A debugging manifesto](https://jvns.ca/blog/2022/12/08/a-debugging-manifesto/).
- [Martin Kleppmann : How to do distributed locking](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)
- [High Scalability](https://highscalability.com/) — profils d'architecture de sites réels.
- [The Pragmatic Engineer](https://blog.pragmaticengineer.com/) — le blog est gratuit, la lettre en partie payante.

**Veille**

- [Node Weekly](https://nodeweekly.com/issues) et [JavaScript Weekly](https://javascriptweekly.com/) — dix minutes par semaine.
- [2ality](https://2ality.com/) — propositions TC39, nouveautés TypeScript et Node.
- [Blog V8, étiquette internals](https://v8.dev/blog/tags/internals)
- [mcollina/public-speaking](https://github.com/mcollina/public-speaking) — toutes les conférences de Matteo Collina (flux, performance, HTTP).
- [GOTO Conferences](https://www.youtube.com/@GOTO-) — conférences d'architecture.

**En français**

- [OCTO Talks](https://blog.octo.com/) — le blog d'architecture francophone de référence.
- [Devoxx FR](https://www.youtube.com/@devoxxfrvideos) — conférences gratuites, beaucoup sur l'architecture et l'exploitation.
- [InfoQ FR, architecture hexagonale](https://www.infoq.com/fr/archi-hexagonale/articles/)
- [Blog de Stéphane Robert](https://blog.stephane-robert.info/) — Docker, Kubernetes, Terraform, CI/CD.

## Carrière et posture

- [StaffEng, guides](https://staffeng.com/guides/) — ce qu'on attend au-delà de senior ; lis [Staff archetypes](https://staffeng.com/guides/staff-archetypes/).
- [Google Engineering Practices : Code Review](https://google.github.io/eng-practices/review/) — la norme de revue de code à adopter telle quelle.
- [Design Docs at Google](https://www.industrialempathy.com/posts/design-docs-at-google/) — structure, longueur, quand ne pas en écrire.
- [Companies Using RFCs or Design Docs](https://blog.pragmaticengineer.com/rfcs-and-design-docs/) — modèles et exemples publics.
- [Architecture Decision Record](https://github.com/joelparkerhenderson/architecture-decision-record) et [adr.github.io](https://adr.github.io/) — gabarits d'ADR.
- [charlax/professional-programming](https://github.com/charlax/professional-programming) — liste de lecture ; pioche « On Being A Senior Engineer ».
- [Software Engineering at Google, chapitre Code Review](https://abseil.io/resources/swe-book/html/ch09.html)
