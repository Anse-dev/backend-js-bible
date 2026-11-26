# 04 — Node.js de l'intérieur

## 1. Architecture

```
Ton code JS
   │
API Node (fs, net, http, stream, crypto...)   ← lib/ du dépôt nodejs/node
   │
Liaisons C++
   │
V8 (exécute le JS, GC)        libuv (boucle d'événements, E/S, pool de threads)
```

- **Un seul thread exécute ton JavaScript.** Les E/S réseau sont non bloquantes et gérées par le noyau (`epoll`/`kqueue`/IOCP).
- Le **pool de threads libuv** (4 par défaut, `UV_THREADPOOL_SIZE`) traite ce que le noyau ne sait pas faire en asynchrone : système de fichiers, `dns.lookup`, `crypto.pbkdf2`/`scrypt`, `zlib`. Quatre hachages de mots de passe simultanés suffisent à le saturer et à retarder toutes les lectures de fichiers.

## 2. Les phases de la boucle

```
timers → pending callbacks → idle/prepare → poll (E/S) → check (setImmediate) → close callbacks
```

Entre chaque callback : la file `process.nextTick`, puis les microtâches (promesses).

- `setTimeout(fn, 0)` s'exécute à la phase timers, `setImmediate(fn)` à la phase check. Dans un callback d'E/S, `setImmediate` passe toujours en premier.
- `process.nextTick` récursif affame la boucle. À réserver aux cas précis.

### Ne bloque jamais la boucle

Bloquent : `JSON.parse`/`stringify` sur de gros volumes, expressions régulières à retour arrière catastrophique (ReDoS), boucles lourdes, `fs.*Sync`, `crypto.*Sync`, tri de gros tableaux, compression synchrone.

Mesure : `perf_hooks.monitorEventLoopDelay()` et `performance.eventLoopUtilization()`.

Remèdes, dans l'ordre : ne pas faire le calcul (cache, pagination), le faire en flux, le découper, le déporter dans un `worker_threads`, le sortir dans une file de jobs.

## 3. Streams et contre-pression

Un stream traite la donnée par morceaux : mémoire constante quelle que soit la taille.

| Type | Exemple |
|---|---|
| Readable | `fs.createReadStream`, requête HTTP entrante |
| Writable | `fs.createWriteStream`, réponse HTTP |
| Duplex | socket TCP |
| Transform | `zlib.createGzip`, parseur CSV |

**Contre-pression** : si le consommateur est plus lent que le producteur, la donnée s'accumule en mémoire. `write()` renvoie `false` quand le tampon dépasse `highWaterMark` ; il faut attendre `drain`. `pipeline` gère cela et la propagation des erreurs.

```js
import { pipeline } from 'node:stream/promises';
import { createReadStream, createWriteStream } from 'node:fs';
import { createGzip } from 'node:zlib';

await pipeline(
  createReadStream('gros.csv'),
  async function* (source) {              // un générateur asynchrone sert de Transform
    for await (const morceau of source) yield morceau.toString().toUpperCase();
  },
  createGzip(),
  createWriteStream('gros.csv.gz'),
);
```

Règles : toujours `pipeline`, jamais `.pipe()` nu (il ne propage pas les erreurs et fuit des descripteurs). Ne jamais accumuler un corps de requête sans limite de taille.

## 4. Buffers

- `Buffer` est une vue sur de la mémoire brute hors du tas V8 (sous-classe de `Uint8Array`).
- `buf.slice`/`subarray` **partagent** la mémoire, ils ne copient pas.
- `Buffer.allocUnsafe` ne met pas à zéro : peut exposer d'anciennes données.
- Compare les secrets avec `crypto.timingSafeEqual`, jamais avec `===`.
- Un caractère UTF-8 peut être coupé entre deux morceaux : utilise `TextDecoder` en mode flux ou `setEncoding`.

## 5. Utiliser tous les cœurs

| Mécanisme | Mémoire | Usage |
|---|---|---|
| `worker_threads` | isolée, partage possible via `SharedArrayBuffer`, transfert d'`ArrayBuffer` | calcul intensif (images, parsing, chiffrement) |
| `cluster` | processus séparés partageant un port | historique ; souvent remplacé par plusieurs conteneurs |
| `child_process` | processus séparé | lancer un autre programme |
| Plusieurs instances derrière un répartiteur | isolée | la norme en conteneurs : une instance, un cœur |

Garde un **pool** de workers (piscina) : en créer un par requête coûte plus que le calcul.

## 6. HTTP en Node

- `http.createServer` est la base de tous les frameworks. Lis son code une fois.
- Réglages serveur à connaître : `server.requestTimeout`, `headersTimeout`, `keepAliveTimeout` (doit dépasser celui du répartiteur de charge en amont, sinon 502 aléatoires), `maxHeaderSize`.
- Côté client : `fetch` natif repose sur **undici**. Réutilise les connexions (agent/pool), fixe un timeout, borne la taille des réponses.

### Arrêt propre

```js
const serveur = app.listen(port);

async function arreter(signal) {
  log.info({ signal }, 'arrêt en cours');
  serveur.close();                           // n'accepte plus de nouvelles connexions
  setTimeout(() => process.exit(1), 25_000).unref();  // garde-fou
  await fileDeJobs.close();
  await pool.end();                          // base de données
  process.exit(0);
}
process.on('SIGTERM', () => arreter('SIGTERM'));
process.on('SIGINT', () => arreter('SIGINT'));
```

Sans cela, chaque déploiement coupe des requêtes en cours.

## 7. Contexte asynchrone

`AsyncLocalStorage` transporte un contexte (identifiant de requête, utilisateur, transaction) à travers les `await` sans le passer en paramètre.

```js
import { AsyncLocalStorage } from 'node:async_hooks';
import { randomUUID } from 'node:crypto';

export const contexte = new AsyncLocalStorage();

app.use((req, res, next) => {
  contexte.run({ requeteId: req.headers['x-request-id'] ?? randomUUID() }, next);
});

// n'importe où plus bas, sans paramètre
log.info({ requeteId: contexte.getStore()?.requeteId }, 'commande créée');
```

C'est ce qui permet la corrélation des logs et le traçage distribué.

## 8. Gestion des erreurs au niveau processus

- `uncaughtException` et `unhandledRejection` : journalise, puis **quitte**. L'état du processus n'est plus fiable. Laisse l'orchestrateur relancer.
- Un `EventEmitter` qui émet `error` sans écouteur fait planter le processus. Tout stream et toute socket doivent avoir leur gestion d'erreur.

## 9. Bibliothèque standard à connaître

`node:test` et `node:assert` (lanceur de tests natif), `node:fs/promises`, `node:stream/promises`, `node:events` (`once`, `on`), `node:timers/promises`, `node:crypto` (`randomUUID`, `scrypt`, `timingSafeEqual`, `webcrypto`), `node:perf_hooks`, `node:diagnostics_channel`, `node:util` (`parseArgs`, `promisify`, `inspect`), `node:worker_threads`, `fetch`, `AbortController`, `--watch`, `--env-file`, `--inspect`, `--cpu-prof`, `--heap-prof`.

Avant d'ajouter une dépendance, vérifie que la bibliothèque standard ne le fait pas déjà. Chaque dépendance est du code que tu exécutes sans l'avoir lu.

## 10. Choisir un framework

| | Idée directrice | Quand |
|---|---|---|
| Express | minimal, écosystème immense | existant, prototypes |
| Fastify | performance, schémas JSON, plugins encapsulés | API neuve sans cadre imposé |
| NestJS | structure imposée, injection de dépendances, modules | équipes nombreuses, gros domaines |
| Hono | léger, multi-runtime (Node, Bun, Deno, edge) | edge, fonctions |

Le framework est un détail d'adaptation. Le métier ne doit pas en dépendre (chapitre 07).

## 11. Exercices

1. Écris un serveur HTTP avec `node:http` seul : routage, parsing JSON avec limite de taille, gestion d'erreurs, arrêt propre.
2. Traite un CSV de 5 Go ligne par ligne avec mémoire plate ; vérifie avec `process.memoryUsage()`.
3. Bloque volontairement la boucle (hachage synchrone) et mesure l'effet sur le p99 avec autocannon ; corrige avec un pool de workers.
4. Sature le pool libuv avec `crypto.pbkdf2` et observe le retard des `fs.readFile`.
5. Écris un middleware de contexte avec `AsyncLocalStorage` et un logger qui ajoute automatiquement l'identifiant de requête.
6. Reproduis un 502 lié à `keepAliveTimeout` derrière nginx, puis corrige.
7. Lis `lib/events.js` et `lib/internal/streams/pipeline.js` dans nodejs/node et résume-les en une page.

## 12. Auto-évaluation

- Qu'est-ce qui s'exécute sur le pool de threads et qu'est-ce qui n'y passe pas ?
- Pourquoi `pipe()` sans gestion d'erreur fuit-il des descripteurs ?
- Que se passe-t-il si `write()` renvoie `false` et que tu continues d'écrire ?
- Pourquoi faut-il quitter après une `uncaughtException` ?
- Quand un `worker_thread` est-il préférable à une file de jobs, et l'inverse ?

## Ressources

**Démarrer**

- [Introduction to Node.js](https://nodejs.org/learn/getting-started/introduction-to-nodejs) — parcours officiel, EN.
- [Formation JavaScript côté serveur (Grafikart)](https://grafikart.fr/formations/javascript-backend) — vidéo, FR — fichiers, flux, serveur HTTP, Fastify.
- [workshopper/learnyounode](https://github.com/workshopper/learnyounode) — atelier en ligne de commande, EN.
- [The Odin Project, NodeJS](https://theodinproject.com/paths/full-stack-javascript/courses/nodejs) — parcours par projets, EN.
- [freeCodeCamp, Back-End Development and APIs](https://www.freecodecamp.org/learn/back-end-development-and-apis-v9/) — certification gratuite, EN.
- [OpenClassrooms, Node.js, Express et MongoDB](https://openclassrooms.com/us/courses/6390246-passez-au-full-stack-avec-node-js-express-et-mongodb) — cours, FR.
- [Linux Foundation, Introduction to Node.js (LFW111)](https://training.linuxfoundation.org/training/introduction-to-nodejs-lfw111/) — cours gratuit, EN.
- Udemy : catalogues filtrés gratuits [Node.js](https://www.udemy.com/topic/nodejs/free/) et [TypeScript](https://www.udemy.com/topic/typescript/free/) — qualité inégale, à réserver aux introductions.

**La référence des pratiques**

- [Bonnes pratiques Node.js (goldbergyoni/nodebestpractices)](https://github.com/goldbergyoni/nodebestpractices/blob/master/README.french.md) — dépôt, FR — à relire avant chaque revue d'architecture.

**Boucle d'événements et libuv**

- [The Node.js Event Loop](https://nodejs.org/learn/asynchronous-work/event-loop-timers-and-nexttick) — doc officielle, EN.
- [Don't Block the Event Loop](https://nodejs.org/learn/asynchronous-work/dont-block-the-event-loop) — doc officielle, EN — obligatoire avant la production.
- [Overview of Blocking vs Non-Blocking](https://nodejs.org/learn/asynchronous-work/overview-of-blocking-vs-non-blocking) — doc, EN.
- [Everything You Need to Know About Node.js Event Loop (Bert Belder)](https://www.youtube.com/watch?v=PNa9OMajw9w) — vidéo, EN — par un auteur de libuv.
- [A Complete Visual Guide to the Node.js Event Loop](https://www.builder.io/blog/visual-guide-to-nodejs-event-loop) — article, EN.
- [Event Loop and the Big Picture](https://dev.to/deepal/event-loop-and-the-big-picture-nodejs-event-loop-part-1-3kjb) — série, EN.
- [libuv, Design overview](https://docs.libuv.org/en/v1.x/design.html) — doc, EN — la vérité sous Node.
- [Do Not Thrash the Node.js Event Loop (Matteo Collina)](https://www.usenix.org/conference/srecon23emea/presentation/collina) — vidéo, EN — délestage et utilisation de la boucle.

**Flux, tampons, parallélisme, contexte**

- [How to use streams](https://nodejs.org/learn/modules/how-to-use-streams) et [Backpressuring in Streams](https://nodejs.org/learn/modules/backpressuring-in-streams) — doc, EN.
- API [Stream](https://nodejs.org/api/stream.html), [Buffer](https://nodejs.org/api/buffer.html), [Worker threads](https://nodejs.org/api/worker_threads.html), [Cluster](https://nodejs.org/api/cluster.html) — doc, EN.
- [AsyncLocalStorage](https://nodejs.org/api/async_context.html) — doc, EN ; et [The Road to Async Context (James Snell)](https://www.youtube.com/watch?v=8Tkpxv_DA0Y) — vidéo, EN.
- [ECMAScript modules](https://nodejs.org/api/esm.html), [Test runner](https://nodejs.org/api/test.html), [Permission model](https://nodejs.org/api/permissions.html), [Diagnostics channel](https://nodejs.org/api/diagnostics_channel.html) — doc, EN.
- [nodejs/node, doc/contributing](https://github.com/nodejs/node/tree/main/doc/contributing) — docs internes du cœur, EN.
- [Shell scripting with Node.js](https://exploringjs.com/nodejs-shell-scripting/ch_about-book.html) — livre gratuit, EN.

**Frameworks et autres runtimes**

- [Fastify](https://fastify.dev/docs/latest/), [Express 5](https://expressjs.com/en/5x/guide/routing/), [NestJS](https://docs.nestjs.com/techniques/performance), [Hono](https://hono.dev/docs) — docs officielles, EN.
- [Deno, compatibilité Node](https://docs.deno.com/runtime/fundamentals/node/) et [Bun](https://bun.com/docs) — docs, EN.
