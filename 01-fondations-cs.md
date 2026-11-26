# 01 — Fondations informatiques

Les frameworks changent tous les cinq ans. Ce chapitre, lui, n'a presque pas bougé depuis 1980. C'est ce qui fait qu'un ingénieur expérimenté apprend un nouvel outil en un week-end.

## 1. Complexité

| Notation | Nom | Exemple | n = 1 000 000 |
|---|---|---|---|
| O(1) | constant | accès `Map`, index de tableau | 1 |
| O(log n) | logarithmique | recherche dichotomique, B-tree | ~20 |
| O(n) | linéaire | parcours, `Array.includes` | 10⁶ |
| O(n log n) | quasi linéaire | tri | ~2·10⁷ |
| O(n²) | quadratique | double boucle, `includes` dans une boucle | 10¹² (inutilisable) |

Réflexes :

- Une boucle dans une boucle sur la même collection : soupçonne O(n²). Remplace la recherche intérieure par un `Map` ou un `Set`.
- Le N+1 en base est la version réseau du O(n²) : une requête par élément au lieu d'une requête groupée.
- La complexité en **espace** compte aussi : charger un fichier de 2 Go en mémoire tue le processus. D'où les streams.
- Les constantes comptent à petite échelle ; la complexité compte à grande échelle. Mesure.

```js
// O(n²) : 10 000 x 10 000 = 100 millions de comparaisons
const communs = a.filter((x) => b.includes(x));

// O(n) : un passage pour construire, un passage pour filtrer
const setB = new Set(b);
const communsRapide = a.filter((x) => setB.has(x));
```

## 2. Structures de données et leur usage réel en backend

| Structure | En JS | Où tu la croises |
|---|---|---|
| Tableau dynamique | `Array` | Partout. `push`/`pop` O(1), `shift`/`unshift` O(n) |
| Table de hachage | `Map`, `Set`, objet | Cache, déduplication, jointures en mémoire, index hash |
| File | tableau + index, liste chaînée | Files de jobs, BFS, buffers |
| Pile | `Array` | Pile d'appels, parsing, annulation |
| Tas (heap) | à écrire | Timers de Node, files de priorité, top-K, ordonnanceurs |
| Arbre équilibré (B-tree) | — | Index de PostgreSQL et MySQL |
| LSM-tree | — | RocksDB, Cassandra, LevelDB |
| Trie | à écrire | Routeurs HTTP (find-my-way de Fastify), autocomplétion |
| Graphe | `Map<nœud, voisins>` | Dépendances, permissions, réseaux sociaux, résolution de modules |
| Filtre de Bloom | à écrire | « Probablement présent / sûrement absent » sans toucher le disque |
| Skip list | — | Sorted sets de Redis |
| Anneau de hachage cohérent | à écrire | Sharding, répartition de cache |

À savoir écrire de mémoire : recherche dichotomique, BFS, DFS, tri fusion, tas binaire, LRU cache (`Map` conserve l'ordre d'insertion, ce qui donne un LRU en vingt lignes).

```js
class LRU {
  #max; #map = new Map();
  constructor(max) { this.#max = max; }
  get(k) {
    if (!this.#map.has(k)) return undefined;
    const v = this.#map.get(k);
    this.#map.delete(k); this.#map.set(k, v); // remonte en position « récent »
    return v;
  }
  set(k, v) {
    this.#map.delete(k);
    this.#map.set(k, v);
    if (this.#map.size > this.#max) this.#map.delete(this.#map.keys().next().value);
  }
}
```

## 3. Système d'exploitation

- **Processus** : espace mémoire isolé. **Thread** : fil d'exécution partageant la mémoire du processus. Node exécute ton JS sur un seul thread, plus un pool de threads libuv (4 par défaut) pour le disque, DNS (`dns.lookup`), crypto et zlib.
- **Appel système** : la frontière entre ton programme et le noyau (`read`, `write`, `accept`, `epoll_wait`). Chaque appel a un coût ; d'où les buffers.
- **Descripteur de fichier** : un entier qui désigne un fichier, une socket, un pipe. Limité par `ulimit -n`. « EMFILE: too many open files » = fuite de descripteurs ou limite trop basse.
- **E/S bloquante vs non bloquante** : `epoll` (Linux), `kqueue` (BSD/macOS), IOCP (Windows) permettent à un thread de surveiller des milliers de sockets. C'est la base de Node, nginx, Redis.
- **Mémoire virtuelle** : pile (petite, rapide, par thread), tas (grand, géré par le GC). RSS = mémoire physique réellement occupée. Un conteneur qui dépasse sa limite est tué par l'OOM killer (code de sortie 137).
- **Signaux** : `SIGTERM` (demande d'arrêt propre, envoyé par Kubernetes et Docker), `SIGKILL` (non interceptable), `SIGINT` (Ctrl+C). Un serveur sérieux gère `SIGTERM` : il cesse d'accepter, termine les requêtes en cours, ferme ses connexions, puis sort.
- **Changement de contexte** : passer d'un thread à l'autre coûte. C'est pourquoi un modèle à boucle d'événements bat un modèle « un thread par connexion » pour les charges dominées par les E/S.

## 4. Réseau

### Le trajet d'une requête

`DNS → TCP (3 échanges) → TLS (1 aller-retour en 1.3) → requête HTTP → réponse`. Chaque étape peut échouer ou être lente. D'où : keep-alive, pools de connexions, timeouts à chaque étage.

### TCP à retenir

- Flux d'octets fiable et ordonné, pas de notion de « message ». C'est à toi de délimiter (longueur préfixée, séparateur).
- Contrôle de flux (la fenêtre du récepteur) et contrôle de congestion. La contre-pression (backpressure) des streams de Node en est le reflet applicatif.
- Une connexion coûte à établir : réutilise-la (`keep-alive`, pool).
- Blocage en tête de file : un paquet perdu bloque tout le flux. HTTP/2 multiplexe sur une seule connexion TCP et en souffre ; HTTP/3 passe sur QUIC (UDP) pour l'éviter.

### HTTP

| Version | Transport | Point clé |
|---|---|---|
| 1.1 | TCP | Texte, une requête à la fois par connexion, keep-alive |
| 2 | TCP | Binaire, multiplexage, compression d'en-têtes |
| 3 | QUIC/UDP | Pas de blocage en tête au niveau transport, reprise rapide |

- Méthodes **sûres** (GET, HEAD) : pas d'effet de bord. **Idempotentes** (GET, PUT, DELETE) : répéter ne change rien de plus. POST et PATCH ne le sont pas par défaut.
- Codes à ne pas confondre : 400 (requête mal formée), 401 (non authentifié), 403 (authentifié mais interdit), 404, 409 (conflit d'état), 422 (validation), 429 (trop de requêtes), 500 (bug chez nous), 502/503/504 (problème en amont ou surcharge).
- Cache : `Cache-Control`, `ETag` + `If-None-Match` (304), `Vary`.

### TLS et DNS

- TLS garantit confidentialité, intégrité et authentification du serveur par certificat. mTLS authentifie aussi le client.
- DNS a un cache et un TTL : un changement d'IP n'est pas instantané. `dns.lookup` de Node passe par le pool de threads et peut le saturer.

## 5. Concurrence

- **Concurrence** : gérer plusieurs choses en cours. **Parallélisme** : en exécuter plusieurs au même instant.
- **Condition de course** : le résultat dépend de l'ordre d'exécution. En Node, il n'y a pas de course sur la mémoire dans un seul thread, mais il y en a à chaque `await` : entre la lecture et l'écriture, un autre traitement a pu passer.

```js
// Course classique : deux requêtes simultanées lisent le même solde
const compte = await repo.find(id);        // les deux lisent 100
if (compte.solde < montant) throw new Error('insuffisant');
await repo.update(id, compte.solde - montant); // les deux écrivent 50 : un retrait perdu
```

Solutions : opération atomique en base (`UPDATE ... SET solde = solde - $1 WHERE id = $2 AND solde >= $1`), verrou (`SELECT ... FOR UPDATE`), verrouillage optimiste (colonne `version`), ou sérialisation par file.

- **Interblocage (deadlock)** : deux transactions attendent chacune le verrou de l'autre. Prévention : toujours acquérir les verrous dans le même ordre.
- **Encodage** : UTF-8, un caractère ≠ un octet ≠ une unité de code JS. `'é'.length` peut valoir 1 ou 2 selon la normalisation. Normalise (`NFC`) avant de comparer.
- **Flottants** : `0.1 + 0.2 !== 0.3`. L'argent se stocke en entiers (centimes) ou en `numeric`, jamais en `float`.
- **Temps** : stocke en UTC, convertis à l'affichage. Une horloge peut reculer : pour mesurer une durée, `performance.now()` ou `process.hrtime.bigint()`, pas `Date.now()`.

## 6. Exercices

1. Implémente un tas binaire minimal et sers-t'en pour un « top 10 des IP les plus actives » sur un fichier de logs de 1 Go, en streaming.
2. Écris un serveur TCP d'écho avec `node:net`, puis un mini serveur HTTP/1.1 par-dessus, sans le module `http`.
3. Écris un routeur à base de trie gérant `/users/:id` et les jokers.
4. Reproduis la course du retrait ci-dessus avec 100 requêtes simultanées, puis corrige-la de trois façons.
5. Avec `strace -c node app.js` (Linux), compte les appels système d'une requête HTTP.
6. Implémente un anneau de hachage cohérent avec nœuds virtuels et mesure la part de clés déplacées quand un nœud disparaît.

## 7. Auto-évaluation

- Pourquoi un B-tree et pas un arbre binaire pour un index sur disque ?
- Que se passe-t-il, appel système par appel système, quand Node accepte une connexion ?
- Pourquoi un `Map` plutôt qu'un objet comme dictionnaire ?
- Quelle différence entre `SIGTERM` et `SIGKILL`, et qu'en fait Kubernetes ?
- Pourquoi HTTP/2 peut-il être plus lent que HTTP/1.1 sur un réseau avec pertes ?

## Ressources

**Parcours**

- [CS50x, Introduction to Computer Science (Harvard)](https://cs50.harvard.edu/x/) — cours, EN — le socle : C, mémoire, algorithmes, SQL, web.
- [The Missing Semester of Your CS Education (MIT)](https://missing.csail.mit.edu/) — cours, EN — shell, Git, débogage, profilage : l'outillage que personne n'enseigne.
- [Teach Yourself Computer Science](https://teachyourselfcs.com/) — EN — neuf matières, un livre et un cours chacune ; le plan de fond sur deux à trois ans.
- [ossu/computer-science](https://github.com/ossu/computer-science) — dépôt, EN — un cursus complet de licence en cours gratuits.
- [jwasham/coding-interview-university](https://github.com/jwasham/coding-interview-university) — dépôt, EN — à utiliser comme liste de contrôle.

**Algorithmes et structures de données**

- [Algorithmique pour l'apprenti programmeur (OpenClassrooms)](https://openclassrooms.com/fr/courses/1467201-algorithmique-pour-lapprenti-programmeur) — cours, FR — complexité, récursivité, structures de base.
- [Big-O Cheat Sheet](https://bigocheatsheet.com/) — EN — tableau des complexités.
- [trekhleb/javascript-algorithms](https://github.com/trekhleb/javascript-algorithms) — dépôt, EN/FR — algorithmes et structures en JavaScript, expliqués.
- [TheAlgorithms/JavaScript](https://github.com/TheAlgorithms/JavaScript) — dépôt, EN — implémentations de référence.
- [CS 61B, Data Structures (Berkeley)](https://fa25.datastructur.es/) — cours, EN — structures de données avec projets conséquents.
- [MIT 6.006, Introduction to Algorithms](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/) — cours, EN — la référence universitaire.

**Machine et système d'exploitation**

- [Putting the "You" in CPU](https://cpu.land/) — article, EN — comment un programme s'exécute réellement ; une soirée de lecture.
- [From Nand to Tetris](https://www.nand2tetris.org/) — cours, EN — construire un ordinateur de la porte logique au système.
- [Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/) — livre gratuit, EN — processus, threads, mémoire virtuelle, fichiers.
- [MIT 6.1810, Operating System Engineering](https://ocw.mit.edu/courses/6-1810-operating-system-engineering-fall-2023) — cours, EN — on modifie un vrai noyau Unix ; niveau expert.

**Réseau**

- [Les réseaux de zéro (Zeste de Savoir)](https://zestedesavoir.com/tutoriels/2789/les-reseaux-de-zero/) — cours, FR — le meilleur cours réseau gratuit en français.
- [Un aperçu de HTTP (MDN)](https://developer.mozilla.org/fr/docs/Web/HTTP/Aperçu) — doc, FR.
- [alex/what-happens-when](https://github.com/alex/what-happens-when) — dépôt, EN — tout ce qui se passe entre la touche Entrée et la page affichée.
- [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/) — livre, EN — les sockets à la main.
- [The Illustrated TLS 1.3 Connection](https://tls13.xargs.org/) — EN — chaque octet d'une poignée de main TLS.
- [HTTP/3 explained](https://http3-explained.haxx.se/en) — livre, EN — QUIC et HTTP/3 par l'auteur de curl.
- [High Performance Browser Networking](https://hpbn.co/) — livre gratuit, EN — TCP, TLS, HTTP/2 sous l'angle de la latence.
- [Stanford CS144](https://cs144.github.io/) — cours, EN — on implémente sa propre pile TCP.
