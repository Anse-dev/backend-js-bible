# 09 — Sécurité

La sécurité n'est pas une fonctionnalité qu'on ajoute à la fin. C'est une propriété du design. Règle de base : **toute entrée est hostile, tout client ment, tout secret finit par fuiter**.

## 1. Penser en attaquant

Avant d'écrire un endpoint, pose quatre questions (modélisation de menace express) :

1. Qu'est-ce qui a de la valeur ici (argent, données personnelles, accès) ?
2. Qui peut appeler ceci, et que se passe-t-il s'il change chaque paramètre ?
3. Que se passe-t-il s'il appelle mille fois, ou deux fois en même temps ?
4. Que voit un attaquant qui a volé un jeton, un mot de passe, une sauvegarde ?

Principes : moindre privilège, défense en profondeur, refus par défaut, échec fermé, surface minimale.

## 2. Authentification

### Mots de passe

- Hachage lent et salé : **Argon2id** (préféré), sinon scrypt ou bcrypt. Jamais SHA-256 ou MD5 seuls.
- Longueur minimale, pas de règles de composition absurdes, vérification contre les mots de passe compromis.
- Réponses et durées identiques que le compte existe ou non (pas d'énumération d'utilisateurs).
- Limitation de débit et verrouillage progressif sur la connexion, la réinitialisation et la vérification de code.
- Jetons de réinitialisation : aléatoires (`crypto.randomBytes(32)`), à usage unique, courts, stockés **hachés**.

### Sessions ou JWT

| | Session côté serveur (cookie opaque) | JWT |
|---|---|---|
| Révocation | immédiate | difficile (liste de refus ou durée courte) |
| État | stockage (Redis) | aucun |
| Taille | petite | grande |
| Bon pour | applications web classiques | service à service, API tierces, mobile avec rafraîchissement |

Pour une application web avec ton propre backend, la session en cookie est plus simple et plus sûre. Un JWT n'est pas « plus moderne », c'est un autre compromis.

Si JWT :

- Fixe l'algorithme attendu à la vérification ; refuse `none` ; ne laisse pas le jeton choisir.
- Vérifie `exp`, `iss`, `aud`. Durée d'accès courte (5 à 15 min) + jeton de rafraîchissement **rotatif** avec détection de réutilisation.
- Le contenu est lisible par tous : aucun secret dedans.
- Stockage navigateur : cookie `HttpOnly; Secure; SameSite`, pas `localStorage` (lisible par tout script injecté).

### OAuth 2.0 et OpenID Connect

- OAuth délègue une **autorisation** ; OIDC ajoute l'**identité** (jeton d'identité).
- Flux à utiliser : code d'autorisation **avec PKCE** (web, mobile, SPA), identifiants client (machine à machine). Flux implicite et mot de passe : abandonnés.
- Valide `state` (CSRF) et la liste exacte des URI de redirection.
- N'écris pas ton propre serveur d'autorisation : utilise un fournisseur ou une bibliothèque éprouvée.

## 3. Autorisation

C'est la première cause de failles d'API. S'authentifier ne suffit pas : il faut vérifier que **cet** utilisateur a droit à **cet** objet.

```ts
// Faille (BOLA/IDOR) : n'importe quel utilisateur connecté lit n'importe quelle facture
const facture = await db.one('SELECT * FROM factures WHERE id = $1', [req.params.id]);

// Correct : la propriété fait partie de la requête
const facture = await db.oneOrNone(
  'SELECT * FROM factures WHERE id = $1 AND organisation_id = $2',
  [req.params.id, acteur.organisationId],
);
if (!facture) throw new Introuvable();   // 404, pas 403 : ne confirme pas l'existence
```

- Vérifie au niveau de l'objet **et** du champ (un utilisateur ne doit pas pouvoir envoyer `role: "admin"` dans un PATCH : c'est l'affectation de masse ; n'accepte que les champs listés par le schéma).
- Centralise les règles (une couche de politiques), teste chaque rôle sur chaque endpoint.
- Multi-locataire : l'identifiant du locataire vient du jeton, jamais du corps de la requête. La sécurité au niveau ligne de PostgreSQL (RLS) ajoute un filet.
- Modèles : RBAC (rôles), ABAC (attributs), ReBAC (relations, à la Zanzibar).

## 4. Injections

| Attaque | Cause | Défense |
|---|---|---|
| Injection SQL | concaténation | requêtes paramétrées, toujours ; liste blanche pour les noms de colonnes de tri |
| Injection NoSQL | objet là où on attend une chaîne (`{"$gt": ""}`) | validation de schéma stricte |
| Injection de commande | `exec` avec une entrée | `execFile`/`spawn` avec tableau d'arguments, sans shell |
| Traversée de chemin | `../../etc/passwd` | résoudre le chemin puis vérifier qu'il reste sous la racine |
| SSRF | le serveur récupère une URL fournie | liste blanche de domaines, bloquer IP privées et métadonnées cloud (169.254.169.254), revalider après redirection |
| Pollution de prototype | fusion récursive d'un JSON avec `__proto__` | validation de schéma, `Object.create(null)`, `Map` |
| ReDoS | regex à retour arrière catastrophique | éviter les quantificateurs imbriqués, borner la longueur, moteur RE2 |
| Désérialisation | exécuter ce qu'on désérialise | JSON seulement, jamais `eval` ni `vm` sur une entrée |
| XSS | sortie non échappée | échappement contextuel, CSP ; une API JSON répond `application/json` |

Valide en **liste blanche** à la frontière : type, format, longueur, plage. Refuse les champs inconnus.

## 5. Web : CSRF, CORS, en-têtes

- **CSRF** ne concerne que l'authentification par cookie. Défenses : `SameSite=Lax` ou `Strict`, jeton anti-CSRF, vérification de l'en-tête `Origin`.
- **CORS** n'est pas une protection du serveur : il assouplit la politique du navigateur. Jamais `Access-Control-Allow-Origin: *` avec des identifiants ; ne reflète pas aveuglément l'origine reçue.
- En-têtes : `Strict-Transport-Security`, `Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`. Le paquet `helmet` pose les défauts.
- HTTPS partout, y compris en interne quand c'est possible.

## 6. Secrets et cryptographie

- Aucun secret dans le dépôt, l'image Docker, les logs ou les messages d'erreur. Gestionnaire de secrets, rotation prévue dès le départ.
- Un secret poussé dans Git est compromis : on le **révoque**, on ne se contente pas de le supprimer.
- N'invente jamais d'algorithme ni de protocole. Utilise les primitives de haut niveau : AES-256-GCM ou ChaCha20-Poly1305 (chiffrement authentifié), HMAC-SHA256 (signature symétrique), Ed25519 (signature asymétrique), `crypto.randomBytes`/`randomUUID` pour l'aléatoire (jamais `Math.random` pour un jeton).
- Comparaison en temps constant : `crypto.timingSafeEqual`.
- Chiffrer ≠ hacher ≠ encoder. Base64 n'est pas une protection.

## 7. Chaîne d'approvisionnement

- Fichier de verrouillage commité ; `npm ci` en CI.
- Audit automatique des dépendances, mises à jour régulières et petites.
- Méfiance envers les scripts d'installation (`--ignore-scripts` quand c'est possible), les paquets récents à nom proche d'un paquet connu (typosquatting), et les dépendances d'une seule fonction.
- Moins de dépendances = moins de surface. La bibliothèque standard d'abord.
- CI : jetons à privilèges minimaux, actions tierces épinglées par empreinte.

## 8. Données personnelles et journalisation

- Collecte le minimum, conserve le minimum, chiffre au repos et en transit.
- Jamais de mot de passe, jeton, numéro de carte ou donnée de santé dans les logs. Configure la **rédaction** dans le logger.
- Journal d'audit des actions sensibles (qui, quoi, quand, depuis où), en ajout seul.
- Journalise les échecs d'authentification et d'autorisation, et alerte sur leurs pics.

## 9. Les dix risques d'API (OWASP API Security 2023), en une ligne chacun

1. Autorisation au niveau objet cassée.
2. Authentification cassée.
3. Autorisation au niveau propriété cassée (affectation de masse, sur-exposition).
4. Consommation de ressources non bornée.
5. Autorisation au niveau fonction cassée (endpoint admin accessible).
6. Accès non restreint à des flux métier sensibles (achat automatisé, abus).
7. SSRF.
8. Mauvaise configuration de sécurité.
9. Inventaire défaillant (vieilles versions et endpoints oubliés encore en ligne).
10. Consommation non sûre d'API tierces (faire confiance à ce qu'elles renvoient).

## 10. Exercices

1. Fais les parcours injection SQL, authentification, contrôle d'accès, SSRF et JWT de PortSwigger Web Security Academy.
2. Écris une API volontairement vulnérable aux dix risques ci-dessus, exploite chacun, corrige chacun, ajoute le test de non-régression.
3. Implémente connexion, sessions, réinitialisation de mot de passe et rafraîchissement rotatif avec détection de réutilisation.
4. Implémente une matrice de tests d'autorisation : chaque rôle × chaque endpoint × objet d'un autre locataire.
5. Fais les deux premières séries de Cryptopals.
6. Passe un de tes projets au crible de l'OWASP ASVS niveau 1.

## 11. Auto-évaluation

- Pourquoi un hachage rapide est-il un mauvais hachage de mot de passe ?
- Pourquoi renvoyer 404 plutôt que 403 sur l'objet d'un autre ?
- Dans quel cas CSRF est-il impossible ?
- Pourquoi PKCE, même pour un client confidentiel ?
- Comment révoquer un JWT avant son expiration ?
- Qu'est-ce qu'une SSRF et pourquoi vise-t-elle 169.254.169.254 ?

## Ressources

- [CS50's Introduction to Cybersecurity (Harvard)](https://cs50.harvard.edu/cybersecurity) — cours, EN — bases solides et accessibles.
- [OWASP Top 10:2025](https://top10.owasp.org/2025/) — EN ; [édition 2021 en français](https://owasp.org/Top10/2021/fr/).
- [OWASP API Security Project](https://owasp.org/www-project-api-security/) — EN — les risques propres aux API.
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org) — EN — fiches directement applicables, dont [Node.js](https://cheatsheetseries.owasp.org/cheatsheets/Nodejs_Security_Cheat_Sheet.html), [REST](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html), [stockage des mots de passe](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) et [JWT](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_Cheat_Sheet.html).
- [Node.js Security Best Practices](https://nodejs.org/learn/getting-started/security-best-practices) — doc officielle, EN — le modèle de menace de Node.
- [PortSwigger Web Security Academy](https://portswigger.net/web-security/all-materials) — cours et laboratoires, EN — la meilleure formation offensive gratuite.
- [Recommandations ANSSI, authentification multifacteur et mots de passe](https://messervices.cyber.gouv.fr/guides/recommandations-relatives-lauthentification-multifacteur-et-aux-mots-de-passe) — FR — la référence française.
- [OAuth 2.0, types de flux](https://oauth.net/2/grant-types/) et [bonnes pratiques de sécurité (RFC 9700)](https://oauth.net/2/oauth-best-practice/) — EN.
- [How OpenID Connect Works](https://openid.net/foundation/how-connect-works/) — EN.
- [lirantal/awesome-nodejs-security](https://github.com/lirantal/awesome-nodejs-security) — dépôt, EN.
- [OWASP ASVS](https://github.com/OWASP/ASVS) — EN — référentiel d'exigences vérifiables pour auditer une application.
- [Crypto 101](https://www.crypto101.io/) — livre gratuit, EN — la cryptographie pour développeurs.
- [Cryptography I (Dan Boneh, Stanford)](https://www.coursera.org/learn/crypto) — cours, EN — certificat payant, contenu en accès libre.
- [Cryptopals](https://cryptopals.com/) — défis, EN — apprendre à casser pour ne jamais « rouler sa crypto ».
