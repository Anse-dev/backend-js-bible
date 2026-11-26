# 13 — Les projets : là où le niveau monte vraiment

Lire donne le vocabulaire. Construire donne le niveau. Ces douze projets sont ordonnés ; chacun force l'apprentissage d'un bloc de concepts. Ne passe au suivant que quand les critères de réussite sont remplis.

**Règles communes** : TypeScript strict, tests, README qui explique les décisions, un ADR par choix structurant, un journal de ce que tu as appris et de ce qui a cassé.

## Palier 1 — Fondations

### 1. CLI de suivi de tâches

- **Objectif** : un outil en ligne de commande persistant dans un fichier JSON.
- **Concepts** : `node:fs/promises`, `util.parseArgs`, modules, erreurs, `node:test`.
- **Réussi quand** : aucune dépendance externe ; écriture atomique (fichier temporaire puis renommage) ; un fichier corrompu donne un message clair, pas une stack trace.

### 2. API REST sur PostgreSQL, en SQL direct

- **Objectif** : un blog (auteurs, articles, commentaires) avec Fastify et `pg`, sans ORM.
- **Concepts** : HTTP, validation par schéma, migrations, index, requêtes paramétrées, pagination par curseur, format d'erreur unique.
- **Réussi quand** : OpenAPI générée ; aucune requête sans index sur 1 million de lignes ; tests de composant sur une vraie base.

### 3. Authentification et autorisation complètes

- **Objectif** : inscription, connexion, sessions, réinitialisation, rôles, multi-locataire.
- **Concepts** : Argon2id, cookies sûrs, CSRF, rafraîchissement rotatif, limitation de débit, contrôle d'accès au niveau objet.
- **Réussi quand** : la matrice de tests rôle × endpoint × objet d'autrui passe ; pas d'énumération de comptes possible.

## Palier 2 — Sous le capot

### 4. Serveur HTTP/1.1 sur `node:net`

- **Objectif** : servir des fichiers et une API d'écho sans le module `http`.
- **Concepts** : TCP, découpage des messages, parsing, keep-alive, `Content-Length` et transfert par morceaux, flux, contre-pression.
- **Réussi quand** : `curl` et un navigateur fonctionnent ; un fichier de 2 Go est servi à mémoire constante ; les requêtes malformées ne font pas tomber le serveur.

### 5. Proxy inverse avec cache

- **Objectif** : un proxy qui met en cache une origine lente.
- **Concepts** : `Cache-Control`, `ETag`, TTL, LRU, protection contre la ruée, Redis, timeouts, disjoncteur.
- **Réussi quand** : mille requêtes simultanées sur une clé expirée ne déclenchent qu'un appel à l'origine ; l'origine en panne donne une réponse dégradée, pas une cascade.

### 6. File de jobs sur Redis

- **Objectif** : un mini BullMQ : jobs différés, tentatives avec backoff, priorités, lettres mortes.
- **Concepts** : atomicité par scripts Lua, livraison au moins une fois, idempotence, reprise des jobs bloqués, arrêt propre.
- **Réussi quand** : tuer les workers au hasard (`kill -9`) pendant une heure ne perd aucun job et n'en exécute aucun deux fois de façon visible.

### 7. Chat temps réel multi-instances

- **Objectif** : WebSocket avec salons et présence, sur trois instances derrière un répartiteur.
- **Concepts** : pub/sub, état partagé, reconnexion avec reprise, ordre des messages, contre-pression par client lent.
- **Réussi quand** : redémarrer une instance ne perd pas de message ; un client lent ne dégrade pas les autres.

## Palier 3 — Systèmes

### 8. Clone de Redis en TypeScript

- **Objectif** : protocole RESP, `GET`/`SET`/`DEL`/`EXPIRE`/`INCR`, listes, persistance par journal d'ajout, réplication simple.
- **Concepts** : boucle d'événements, protocole binaire, structures de données, expiration, `fsync`, récupération après crash.
- **Réussi quand** : `redis-cli` et `redis-benchmark` fonctionnent contre ton serveur.

### 9. Moteur de stockage clé-valeur

- **Objectif** : un B-tree ou un LSM-tree sur disque, avec journal d'écriture anticipée.
- **Concepts** : pages, format sur disque, WAL, récupération, compaction, filtres de Bloom.
- **Réussi quand** : tuer le processus à un instant aléatoire ne corrompt jamais les données validées ; tu sais expliquer pourquoi PostgreSQL utilise un B-tree et Cassandra un LSM.

## Palier 4 — Niveau senior et au-delà

### 10. SaaS multi-locataire en architecture hexagonale

- **Objectif** : facturation par abonnement avec fournisseur de paiement et webhooks.
- **Concepts** : DDD, agrégats, transactions, outbox, idempotence, saga avec compensations, machine à états, design doc.
- **Réussi quand** : le domaine se teste sans base ; changer de fournisseur de paiement ne touche qu'un adaptateur ; webhooks en double, en désordre ou en retard ne produisent aucune incohérence comptable.

### 11. Mise en production observable

- **Objectif** : déployer le projet 10 et l'exploiter.
- **Concepts** : Docker, CI/CD, infrastructure as code, OpenTelemetry, SLO, alertes, test de charge, déploiement sans interruption, sauvegarde et restauration, fiches de conduite.
- **Réussi quand** : déploiement sous charge sans requête perdue ; restauration chronométrée ; un inconnu comprend une panne provoquée à partir du seul tableau de bord.

### 12. Magasin clé-valeur répliqué par Raft

- **Objectif** : réussir les défis Gossip Glomers en Node, puis écrire un magasin linéarisable.
- **Concepts** : consensus, élection, réplication de journal, partitions réseau, horloges, linéarisabilité.
- **Réussi quand** : le vérificateur Maelstrom valide la linéarisabilité sous partitions.

## Katas à refaire jusqu'à l'automatisme

Trente à soixante minutes chacun, de mémoire, sans documentation :

- LRU cache ; limiteur à seau à jetons ; `retry` avec backoff et aléa ; limiteur de concurrence de promesses ; disjoncteur.
- `EventEmitter` ; `Promise.all` ; `debounce`/`throttle` ; pipeline de middlewares à la Koa (`compose`).
- Routeur à trie ; parseur de requête HTTP ; parseur JSON.
- Tas binaire ; hachage cohérent ; filtre de Bloom.
- Pagination par curseur en SQL ; file `SKIP LOCKED` ; transfert d'argent sans course.

## Ressources

- [codecrafters-io/build-your-own-x](https://github.com/codecrafters-io/build-your-own-x) — le catalogue de référence ; en JS, vise serveur web, Git, moteur de regex, client BitTorrent, bundler.
- [practical-tutorials/project-based-learning](https://github.com/practical-tutorials/project-based-learning) — tutoriels par projet, classés par langage.
- [roadmap.sh, Backend Projects](https://roadmap.sh/backend/projects) et [20 Backend Project Ideas](https://roadmap.sh/backend/project-ideas) — projets gradués.
- [Build Your Own Web Server From Scratch in Node.js](https://build-your-own.org/webserver/) — livre en ligne, en partie payant — pour le projet 4.
- [Build Your Own Redis](https://build-your-own.org/redis/) et [Build Your Own Database](https://build-your-own.org/database/) — livres en ligne (le second en partie payant) — pour les projets 8 et 9, à réimplémenter en TypeScript.
- [Let's Build a Simple Database](https://cstack.github.io/db_tutorial/) — clone de SQLite pas à pas.
- [Crafting Interpreters](https://craftinginterpreters.com/) — livre gratuit — écrire un interpréteur puis une machine virtuelle.
- [From Nand to Tetris](https://www.nand2tetris.org/) — construire un ordinateur complet.
- [Protohackers](https://protohackers.com/) — défis de programmation réseau, parfaits pour `node:net`.
- [Gossip Glomers](https://fly.io/dist-sys/) — défis de systèmes distribués, pour le projet 12.
- [MIT 6.5840](https://pdos.csail.mit.edu/6.824/) — travaux pratiques Raft, après Gossip Glomers.
- [Cryptopals](https://cryptopals.com/) — défis de cryptographie.
- [Coding Challenges (John Crickett)](https://codingchallenges.substack.com/) — recoder wc, grep, jq, curl, un répartiteur de charge.
- [Exercism, piste JavaScript](https://exercism.org/tracks/javascript) et [Advent of Code](https://adventofcode.com/) — pour les réflexes de langage et d'algorithmique.
- [type-challenges](https://github.com/type-challenges/type-challenges) — niveaux facile et moyen en entier.
