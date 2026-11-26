# 11 — Performance et observabilité

Deux disciplines, une même règle : **on ne devine pas, on mesure**.

## 1. Observabilité : pouvoir répondre à « pourquoi ? »

La supervision dit *que* quelque chose ne va pas. L'observabilité permet de comprendre *pourquoi*, y compris pour une panne jamais vue.

### Les trois signaux

| Signal | Répond à | Coût | Outils |
|---|---|---|---|
| **Métriques** | combien, à quelle vitesse, quelle tendance | faible | Prometheus, Grafana |
| **Logs** | que s'est-il passé pour cette requête | moyen à élevé | pino → Loki, OpenSearch |
| **Traces** | où est passé le temps, à travers les services | moyen (échantillonné) | OpenTelemetry → Tempo, Jaeger |

Le lien entre les trois : un **identifiant de corrélation** (identifiant de trace) présent partout, propagé par `AsyncLocalStorage` et par l'en-tête `traceparent`.

### Logs

- **Structurés (JSON)**, sur la sortie standard, un événement par ligne. pino.
- Niveaux : `error` (quelqu'un doit agir), `warn` (anormal mais géré), `info` (événement métier), `debug` (désactivé en production).
- Chaque ligne porte : horodatage, niveau, service, version, identifiant de trace, identifiant de l'acteur, et le contexte utile.
- Journalise une erreur **une seule fois**, là où elle est traitée, avec sa cause chaînée.
- Rédaction des champs sensibles configurée dans le logger.
- Une ligne « canonique » par requête (méthode, route, statut, durée, utilisateur, nombre de requêtes SQL) vaut mieux que vingt lignes éparses.

### Métriques

- Types : compteur (ne fait que monter), jauge (monte et descend), histogramme (distribution, pour les durées).
- Méthode **RED** pour chaque service : débit (Rate), erreurs (Errors), durée (Duration).
- Méthode **USE** pour chaque ressource : utilisation, saturation, erreurs.
- Les quatre signaux d'or : latence, trafic, erreurs, saturation.
- **Cardinalité** : jamais d'identifiant d'utilisateur ou d'URL brute en étiquette. Utilise le gabarit de route (`/users/:id`).
- Spécifiques à Node : retard et utilisation de la boucle d'événements, tas utilisé, durée des pauses GC, handles actifs, connexions du pool en attente.

### Percentiles

La moyenne cache tout. Si le p99 est à 2 s, un utilisateur sur cent attend 2 s, et une page qui fait dix appels a presque 10 % de chances de tomber dessus. On suit p50, p95, p99. On n'additionne pas et on ne moyenne pas des percentiles : on agrège les histogrammes.

### SLI, SLO, budget d'erreur

- **SLI** : la mesure (« part des requêtes servies en moins de 300 ms sans erreur »).
- **SLO** : l'objectif (99,9 % sur 30 jours).
- **Budget d'erreur** : ce qui reste (0,1 % = 43 min par mois). Budget entamé : on gèle les fonctionnalités et on fiabilise. Budget intact : on peut livrer plus vite.
- **Alerte sur les symptômes** vus par l'utilisateur (taux de consommation du budget), pas sur les causes (CPU à 80 %). Chaque alerte doit être actionnable et renvoyer à une fiche de conduite ; sinon on la supprime.

### Sondes de santé

- **Vivacité** : le processus doit-il être redémarré ? Ne vérifie pas les dépendances, sinon une panne de base redémarre tout en boucle.
- **Disponibilité** : peut-il recevoir du trafic ? Vérifie les dépendances indispensables.
- **Démarrage** : laisse le temps de s'initialiser.

## 2. Performance : la méthode

1. **Définis l'objectif** (p95 < 200 ms à 500 req/s).
2. **Mesure en conditions réalistes** : volume de données de production, concurrence réelle.
3. **Trouve le goulot** avec un profileur. C'est rarement là où tu penses.
4. **Change une chose.**
5. **Remesure.** Garde ou annule.

Loi d'Amdahl : optimiser ce qui prend 5 % du temps rapporte au mieux 5 %.

### Où part le temps, statistiquement

1. La base : requêtes non indexées, N+1, trop d'allers-retours, attente d'une connexion du pool.
2. Les appels réseau en série qui pourraient être parallèles ou évités.
3. La sérialisation et le parsing de gros JSON.
4. Le blocage de la boucle d'événements.
5. La pression mémoire et le GC.
6. Très loin derrière : le choix du framework.

### Outils

| Question | Outil |
|---|---|
| Quel débit et quelle latence ? | autocannon, k6 |
| Où part le CPU ? | `node --cpu-prof`, `--inspect` + Chrome DevTools, flame graphs, clinic flame |
| La boucle est-elle bloquée ? | `monitorEventLoopDelay`, `eventLoopUtilization`, clinic doctor |
| Qu'est-ce qui occupe la mémoire ? | instantanés du tas (trois, à comparer), `--heap-prof` |
| Quelle requête SQL est lente ? | `pg_stat_statements`, `EXPLAIN (ANALYZE, BUFFERS)`, `auto_explain` |
| Où part le temps entre services ? | traces distribuées |

**Lire un flame graph** : la largeur est le temps passé, pas l'ordre chronologique. Cherche les plateaux larges en haut des piles.

### Diagnostiquer une fuite mémoire

1. Confirmer : le tas après GC monte de façon continue sous charge stable.
2. Prendre un instantané, appliquer de la charge, en prendre un deuxième, puis un troisième.
3. Comparer : quels types d'objets croissent ?
4. Remonter la chaîne de rétention jusqu'à la racine.
5. Coupables habituels : cache sans borne, écouteurs accumulés, fermetures, timers, tableaux globaux.

### Leviers, du plus rentable au moins rentable

1. Ne pas faire le travail : cache, pagination, sélection des seules colonnes utiles.
2. Faire moins d'allers-retours : jointures, lots, `Promise.all`.
3. Index et requêtes.
4. Déporter : file de jobs pour tout ce qui n'a pas besoin d'être dans la requête (e-mail, PDF, appels tiers).
5. Flux plutôt que tampons.
6. Réutiliser les connexions (keep-alive, pools).
7. Compression, HTTP/2, CDN pour ce qui est cacheable.
8. Workers pour le CPU.
9. Mise à l'échelle horizontale.
10. Micro-optimisations du code, en dernier, et seulement sur un point chaud prouvé.

## 3. Capacité

- Connais ton point de rupture : monte la charge jusqu'à dégradation, note le débit et la ressource saturée.
- Garde de la marge (viser 50 à 60 % d'utilisation au pic normal).
- Au-delà de la saturation, la latence explose de façon non linéaire (files d'attente). Mieux vaut refuser (délestage) que tout ralentir.

## 4. Exercices

1. Instrumente un service avec OpenTelemetry (traces HTTP + PostgreSQL), pino corrélé et métriques RED ; construis le tableau de bord.
2. Définis deux SLO et l'alerte de consommation du budget associée.
3. Introduis volontairement : un N+1, un blocage de boucle, une fuite mémoire, un pool trop petit. Diagnostique chacun avec les outils, sans regarder le code.
4. Profile un endpoint, produis le flame graph, obtiens un gain mesuré de 2× et documente avant/après.
5. Trouve le point de rupture d'un service avec k6 et identifie la ressource limitante.
6. Écris la ligne de log canonique par requête.

## 5. Auto-évaluation

- Pourquoi la moyenne est-elle un mauvais indicateur de latence ?
- Différence entre RED et USE ?
- Pourquoi ne faut-il pas vérifier la base dans la sonde de vivacité ?
- Qu'est-ce que la cardinalité et pourquoi peut-elle mettre à terre un système de métriques ?
- Comment distinguer une fuite mémoire d'un tas simplement grand ?

## Ressources

- [Google SRE Book](https://sre.google/sre-book/table-of-contents/) et [The Site Reliability Workbook](https://sre.google/workbook/table-of-contents/) — livres gratuits, EN — SLO, budgets d'erreur, alertes, post-mortems.
- [OpenTelemetry pour Node.js](https://opentelemetry.io/docs/languages/js/getting-started/nodejs/) — doc, EN.
- [Prometheus, nommage](https://prometheus.io/docs/practices/naming/) et [instrumentation](https://prometheus.io/docs/practices/instrumentation/) — doc, EN.
- [The RED Method (Grafana)](https://grafana.com/blog/2018/08/02/the-red-method-how-to-instrument-your-services/) — article, EN.
- [pinojs/pino](https://github.com/pinojs/pino) — le logger structuré de référence.
- [Node.js Diagnostics, parcours par symptôme](https://nodejs.org/learn/diagnostics/user-journey) — doc officielle, EN.
- Guides Node : [Profiling](https://nodejs.org/learn/getting-started/profiling), [Flame graphs](https://nodejs.org/learn/diagnostics/flame-graphs), [Heap snapshot](https://nodejs.org/learn/diagnostics/memory/using-heap-snapshot) — EN.
- [Brendan Gregg, flame graphs](https://www.brendangregg.com/FlameGraphs/cpuflamegraphs.html) — EN ; son [site](https://www.brendangregg.com/) couvre aussi la méthode USE.
- [A New Way to Profile Node.js (Matteo Collina)](https://infoq.com/presentations/profile-nodejs) — vidéo, EN.
- [Clinic.js](https://clinicjs.org/documentation/) — EN — utile mais plus activement maintenu.
- [The story of a V8 performance cliff in React](https://v8.dev/blog/react-cliff) — étude de cas, EN.
