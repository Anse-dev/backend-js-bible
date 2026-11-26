# 06 — Bases de données

C'est le chapitre où se joue l'essentiel. La plupart des problèmes de performance et de correction d'un backend sont des problèmes de données. Choix par défaut : **PostgreSQL**, jusqu'à preuve mesurée du contraire.

## 1. Modélisation

- Pars des **invariants métier**, pas des écrans.
- Normalise (3ᵉ forme normale) par défaut : chaque fait est stocké une seule fois. Dénormalise ensuite, à dessein, pour une lecture mesurée comme trop lente, en sachant qui maintient la copie.
- Fais porter les règles par la base : `NOT NULL`, `UNIQUE`, `FOREIGN KEY`, `CHECK`, contraintes d'exclusion. Une règle vérifiée seulement dans le code sera violée par un script, une course ou un autre service.

```sql
CREATE TABLE reservations (
  id          uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  salle_id    uuid NOT NULL REFERENCES salles(id),
  periode     tstzrange NOT NULL,
  montant     bigint NOT NULL CHECK (montant >= 0),   -- plus petite unité monétaire
  statut      text NOT NULL CHECK (statut IN ('en_attente','confirmee','annulee')),
  cree_le     timestamptz NOT NULL DEFAULT now(),
  -- deux réservations actives ne peuvent pas se chevaucher : garanti par la base
  EXCLUDE USING gist (salle_id WITH =, periode WITH &&) WHERE (statut <> 'annulee')
);
-- nécessite l'extension btree_gist
```

- Types : `timestamptz` (jamais `timestamp` nu), `numeric` ou entier pour l'argent, `uuid` (v7 de préférence, ordonné dans le temps, plus doux pour les index) ou `bigint` identité, `jsonb` pour le vraiment variable et pas pour esquiver la modélisation.
- Suppression logique (`supprime_le`) : chaque requête et chaque contrainte d'unicité doit en tenir compte. Ne l'adopte que si le métier l'exige.

## 2. Index

Un index B-tree est un arbre trié : il sert l'égalité, les intervalles, le tri et les préfixes.

- **Index composite** `(a, b, c)` : utilisable pour `a`, `a,b`, `a,b,c`. Pas pour `b` seul. Règle : colonnes d'égalité d'abord, puis tri ou intervalle.
- **Index couvrant** (`INCLUDE`) : la requête est servie sans lire la table.
- **Index partiel** : `WHERE statut = 'en_attente'` — petit et ciblé.
- **Index sur expression** : `lower(email)`.
- Autres : GIN (`jsonb`, tableaux, recherche plein texte), GiST (intervalles, géographie), BRIN (très grandes tables naturellement ordonnées).
- Un index coûte à chaque écriture et occupe de la mémoire. Supprime ceux qui ne servent pas (`pg_stat_user_indexes`).
- Indexe les clés étrangères : PostgreSQL ne le fait pas tout seul.

### Lire un plan

```sql
EXPLAIN (ANALYZE, BUFFERS) SELECT ...;
```

| Dans le plan | Signification |
|---|---|
| `Seq Scan` sur une grande table | pas d'index utilisable (ou il n'est pas rentable) |
| `Index Scan` / `Index Only Scan` | bon signe |
| `rows=` estimé très loin du réel | statistiques périmées (`ANALYZE`) |
| `Sort` avec `external merge` | tri sur disque, `work_mem` trop faible ou index manquant |
| `Nested Loop` avec beaucoup de lignes | jointure mal servie |

Ce qui empêche l'usage d'un index : fonction sur la colonne (`WHERE date(cree_le) = ...`), `LIKE '%x'`, conversion implicite de type, `OR` mal placé, faible sélectivité.

## 3. Transactions et isolation

ACID : **A**tomicité (tout ou rien), **C**ohérence (contraintes respectées), **I**solation, **D**urabilité.

| Niveau | Empêche | Laisse passer |
|---|---|---|
| Read Committed (défaut PostgreSQL) | lecture sale | lecture non répétable, mise à jour perdue en lecture-puis-écriture, write skew |
| Repeatable Read (instantané) | lectures non répétables et fantômes en PostgreSQL | write skew |
| Serializable | tout | échecs de sérialisation à rejouer (`40001`) |

### Les anomalies à savoir reconnaître

- **Mise à jour perdue** : deux transactions lisent, calculent, écrivent ; la seconde écrase la première.
- **Write skew** : chacune vérifie une condition sur un ensemble, puis écrit une ligne différente ; la condition est violée au total (deux médecins quittent la garde en même temps).

### Les remèdes

```sql
-- 1. Écriture atomique : la condition est dans le UPDATE
UPDATE comptes SET solde = solde - $1 WHERE id = $2 AND solde >= $1;  -- 0 ligne = refus

-- 2. Verrou pessimiste
SELECT * FROM comptes WHERE id = $1 FOR UPDATE;

-- 3. Verrou optimiste
UPDATE comptes SET solde = $1, version = version + 1 WHERE id = $2 AND version = $3;

-- 4. File de travail concurrente sans blocage
SELECT id FROM jobs WHERE statut = 'en_attente'
ORDER BY cree_le LIMIT 10 FOR UPDATE SKIP LOCKED;
```

Règles :

- Transactions **courtes**. Jamais d'appel HTTP à l'intérieur : tu tiens des verrous et une connexion pendant un temps que tu ne maîtrises pas.
- Même ordre d'acquisition des verrous partout, sinon interblocages.
- Prévoyez le rejeu sur `40001` (sérialisation) et `40P01` (interblocage).
- `idle in transaction` est un incident : il bloque le VACUUM et retient des verrous.

## 4. Connexions

- Une connexion PostgreSQL est un processus : coûteuse. On utilise un **pool**.
- Taille du pool : petite. Dix à vingt connexions par instance suffisent le plus souvent. Total = instances × taille de pool, à garder sous `max_connections`. Au-delà : PgBouncer.
- Fixe `statement_timeout`, `lock_timeout`, `idle_in_transaction_session_timeout`.
- Toujours des **requêtes paramétrées**. Jamais de concaténation.

## 5. Le N+1

```js
const commandes = await db.query('SELECT * FROM commandes LIMIT 50');
for (const c of commandes) c.client = await db.query('SELECT * FROM clients WHERE id = $1', [c.client_id]);
// 51 requêtes
```

Remèdes : une jointure, ou une seconde requête `WHERE id = ANY($1)`, ou un dataloader. Active le journal des requêtes en développement et compte-les par endpoint.

## 6. ORM ou SQL

| | ORM (Prisma, TypeORM, MikroORM) | Constructeur (Kysely, Drizzle, Knex) | SQL direct (pg) |
|---|---|---|---|
| Productivité CRUD | élevée | moyenne | faible |
| Contrôle du SQL | faible | élevé | total |
| Typage | bon | très bon | manuel |
| Piège | N+1 silencieux, requêtes opaques | — | verbosité |

Quel que soit l'outil : **sache lire le SQL généré** et écrire à la main les requêtes critiques. Un ORM ne dispense pas de connaître SQL ; il en cache les erreurs.

SQL à maîtriser : jointures, `GROUP BY`/`HAVING`, sous-requêtes, CTE (y compris récursives), fonctions de fenêtrage (`ROW_NUMBER`, `LAG`, sommes cumulées), `INSERT ... ON CONFLICT`, `RETURNING`, `LATERAL`, `DISTINCT ON`.

## 7. Migrations sans interruption

Le code ancien et le code nouveau tournent **en même temps** pendant un déploiement. D'où le schéma étendre → migrer → contracter :

1. Ajoute la nouvelle colonne, nullable (instantané).
2. Déploie le code qui écrit dans les deux.
3. Remplis l'historique **par lots**.
4. Déploie le code qui lit la nouvelle.
5. Supprime l'ancienne dans une version ultérieure.

Pièges PostgreSQL :

- `CREATE INDEX` verrouille les écritures : utilise `CREATE INDEX CONCURRENTLY`.
- Ajouter une contrainte : `NOT VALID` puis `VALIDATE CONSTRAINT`.
- Toute modification de schéma prend un verrou exclusif bref mais attend derrière les transactions longues, et bloque alors tout le monde : mets un `lock_timeout` et réessaie.
- Une migration est versionnée, relue, testée sur une copie de taille réelle, et ne se modifie jamais après application.

## 8. Fonctionnement interne à connaître

- **MVCC** : une mise à jour crée une nouvelle version de ligne ; les lecteurs ne bloquent pas les écrivains. Les versions mortes sont nettoyées par VACUUM. Une transaction longue empêche ce nettoyage et fait gonfler les tables.
- **WAL** : toute modification est d'abord écrite dans un journal séquentiel. C'est la base de la durabilité, de la réplication et de la restauration à un instant donné.
- **Réplication** : asynchrone par défaut, donc les répliques ont du retard. Lire sur une réplique juste après avoir écrit peut renvoyer l'ancien état.
- **Sauvegarde** : une sauvegarde jamais restaurée n'existe pas. Teste la restauration régulièrement. Connais ton RPO (perte tolérée) et ton RTO (durée de reprise).

## 9. Monter en charge, dans l'ordre

1. Corriger les requêtes et les index.
2. Cache (voir ci-dessous).
3. Machine plus grosse.
4. Répliques de lecture.
5. Partitionnement de tables (par date, par locataire).
6. Sharding — en dernier recours ; il coûte les transactions et les jointures globales.

## 10. Redis et le cache

- Structures : chaînes, hachages, listes, ensembles, ensembles triés, streams. Usages : cache, sessions, limitation de débit, verrous, files (BullMQ), classements, pub/sub.
- Redis est monothread : une commande O(n) (`KEYS *`) bloque tout le monde.
- Modèle par défaut **cache-aside** : lire le cache ; en cas d'absence, lire la base et remplir avec un TTL ; à l'écriture, **supprimer** la clé plutôt que la réécrire.
- Pièges : ruée (une clé populaire expire, mille requêtes recalculent en même temps → verrou ou rafraîchissement anticipé), pénétration (clés inexistantes → mettre en cache l'absence), avalanche (tout expire en même temps → TTL avec aléa).
- Un cache est une copie périmée par définition. Décide combien de péremption le métier tolère, clé par clé.

## 11. Autres stockages, quand

| Besoin | Outil |
|---|---|
| Relationnel, transactions | PostgreSQL |
| Recherche plein texte avancée | PostgreSQL FTS d'abord, puis OpenSearch/Meilisearch |
| Documents à schéma très variable | `jsonb`, ou MongoDB |
| Analytique sur gros volumes | ClickHouse, BigQuery, DuckDB |
| Séries temporelles | TimescaleDB |
| Fichiers | stockage objet (S3), jamais la base |
| Embarqué, un seul nœud | SQLite |
| Vecteurs | pgvector |

## 12. Exercices

1. Charge 10 millions de lignes ; optimise cinq requêtes lentes avec `EXPLAIN (ANALYZE, BUFFERS)` et note le gain de chacune.
2. Reproduis une mise à jour perdue et un write skew avec deux sessions `psql`, puis corrige chacun de deux manières.
3. Écris une file de jobs sur PostgreSQL avec `SKIP LOCKED`, tentatives, backoff et reprise après crash.
4. Renomme une colonne d'une table de 50 millions de lignes sans interruption, sous charge.
5. Provoque un interblocage, lis le journal, corrige par l'ordre des verrous.
6. Écris un cache-aside avec protection anti-ruée et invalide-le correctement.
7. Mets en place une sauvegarde continue et restaure à un instant précis.

## 13. Auto-évaluation

- Pourquoi l'ordre des colonnes d'un index composite compte-t-il ?
- Que garantit et ne garantit pas Read Committed ?
- Pourquoi pas d'appel HTTP dans une transaction ?
- Que se passe-t-il si une transaction reste ouverte six heures ?
- Pourquoi supprimer la clé de cache plutôt que la mettre à jour ?
- Comment dimensionner un pool de connexions ?

## Ressources

**SQL et modèle relationnel**

- [CS50's Introduction to Databases with SQL (Harvard)](https://cs50.harvard.edu/sql/) — cours, EN — modélisation, normalisation, jointures, index.
- [SQL.sh](https://sql.sh/) — cours, FR — référence commande par commande.
- [PostgreSQL Exercises](https://pgexercises.com/) — exercices, EN — la pratique qui manque aux tutoriels.
- [Documentation PostgreSQL en français](https://docs.postgresql.fr/) — doc, FR — traduction complète du manuel.
- [Manuel Dalibo « Développer avec PostgreSQL »](https://public.dalibo.com/exports/formation/manuels/formations/dev1/dev1.handout.pdf) — PDF, FR — support de formation professionnel.

**Index, plans, transactions**

- [Use The Index, Luke](https://use-the-index-luke.com/) — livre en ligne, EN — le guide de l'indexation pour développeurs.
- [explain.dalibo.com](https://explain.dalibo.com) — outil — rend lisible un plan `EXPLAIN`.
- [PostgreSQL, Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html) — doc, EN — la source de vérité.
- [ept/hermitage](https://github.com/ept/hermitage) — dépôt, EN — ce que chaque niveau d'isolation garantit réellement, base par base.
- [Jepsen, Consistency Models](https://jepsen.io/consistency) — EN — la carte des modèles de cohérence.

**Fonctionnement interne**

- [CMU 15-445, Database Systems (Andy Pavlo)](https://15445.courses.cs.cmu.edu/fall2025/) — cours, EN — le cours de référence.
- [Let's Build a Simple Database](https://cstack.github.io/db_tutorial) — tutoriel, EN — un clone de SQLite pas à pas.
- [Architecture of SQLite](https://sqlite.org/arch.html) — doc, EN — un moteur SQL complet en quelques pages.
- [The Internals of PostgreSQL](https://www.interdb.jp/pg/) — livre en ligne, EN — MVCC, WAL, réplication.
- [PostgreSQL 14 Internals](https://postgrespro.com/community/books/internals) — PDF gratuit, EN — le plus profond sur verrous, index et planificateur.
- [Designing Data-Intensive Applications](https://dataintensive.net/) — livre **payant**, EN — le livre à acheter s'il n'en faut qu'un.
- [CMU 15-721, Advanced Database Systems](http://15721.courses.cs.cmu.edu/spring2024) — cours, EN — niveau recherche.

**Migrations, Redis, MongoDB**

- [Online migrations at scale (Stripe)](https://stripe.com/blog/online-migrations) — article, EN — double écriture, remplissage, bascule.
- [ankane/strong_migrations](https://github.com/ankane/strong_migrations) — dépôt, EN — outil Rails, mais son README est le meilleur catalogue des migrations PostgreSQL dangereuses.
- [Documentation Redis](https://redis.io/docs/latest/develop/get-started/) — doc, EN.
- [MongoDB University](https://learn.mongodb.com/) — cours officiels gratuits, EN.
- [Jepsen, Analyses](https://jepsen.io/analyses) — EN — audits de cohérence de bases réelles.
