# 02 — JavaScript en profondeur

Objectif : pouvoir prédire ce que fait n'importe quel bout de JS sans l'exécuter, et expliquer pourquoi.

## 1. Types et valeurs

- Sept primitifs (`string`, `number`, `bigint`, `boolean`, `undefined`, `null`, `symbol`) et les objets. Les primitifs sont immuables et comparés par valeur ; les objets sont comparés par référence.
- `number` est un flottant IEEE 754 sur 64 bits. Entiers exacts jusqu'à `Number.MAX_SAFE_INTEGER` (2⁵³ − 1). Au-delà : `BigInt`. Un identifiant 64 bits venu d'une base ou d'une API se manipule en chaîne ou en `BigInt`.
- Coercition : utilise `===`. Les seules valeurs fausses sont `false`, `0`, `-0`, `0n`, `''`, `null`, `undefined`, `NaN`. `??` ne réagit qu'à `null`/`undefined`, `||` à toute valeur fausse :

```js
const port = config.port || 3000; // bug : port 0 devient 3000
const port2 = config.port ?? 3000; // correct
```

- Copie : l'étalement `{...o}` est superficiel. Copie profonde : `structuredClone(o)`.

## 2. Portée, fermetures, hoisting

- `var` a une portée de fonction et est hissé initialisé à `undefined`. `let`/`const` ont une portée de bloc et une zone morte temporelle. Utilise `const` par défaut, `let` si nécessaire, jamais `var`.
- Une **fermeture** est une fonction qui garde l'accès aux variables de la portée où elle a été créée, même après la fin de celle-ci. C'est la base des modules, des fabriques, des middlewares, de la mémoïsation.

```js
function limiteur(max, fenetreMs) {
  let compteur = 0;                     // état privé capturé
  setInterval(() => { compteur = 0; }, fenetreMs).unref();
  return () => ++compteur <= max;
}
```

- Une fermeture retient ce qu'elle capture : c'est aussi une source classique de fuite mémoire (un gros objet capturé par un callback jamais retiré).

## 3. `this`, prototypes, classes

`this` dépend de **la façon dont la fonction est appelée**, pas de l'endroit où elle est écrite :

| Appel | `this` |
|---|---|
| `obj.f()` | `obj` |
| `f()` | `undefined` en mode strict (les modules ES le sont) |
| `new F()` | le nouvel objet |
| `f.call(x)` / `f.bind(x)` | `x` |
| fonction fléchée | celui de la portée englobante, non modifiable |

```js
class Service {
  constructor(repo) { this.repo = repo; }
  async lister() { return this.repo.all(); }
}
const s = new Service(repo);
router.get('/', s.lister);            // bug : this est perdu
router.get('/', () => s.lister());    // correct
```

- Chaque objet a un prototype ; la recherche de propriété remonte la chaîne. `class` est une syntaxe sur ce mécanisme, avec en plus les champs privés `#x` réellement privés.
- Préfère la composition à l'héritage. Deux niveaux d'héritage, c'est déjà beaucoup.

## 4. La boucle d'événements

JS exécute une tâche jusqu'au bout, puis vide **toutes** les microtâches, puis passe à la tâche suivante.

- **Microtâches** : callbacks de promesses (`then`, suite d'un `await`), `queueMicrotask`. En Node, `process.nextTick` passe encore avant.
- **Macrotâches** : timers, E/S, `setImmediate`.

```js
setTimeout(() => console.log('timeout'), 0);
setImmediate(() => console.log('immediate'));
Promise.resolve().then(() => console.log('promesse'));
process.nextTick(() => console.log('nextTick'));
console.log('synchrone');
// synchrone, nextTick, promesse, puis timeout/immediate (ordre non garanti depuis le module principal)
```

Conséquence majeure : **un calcul synchrone long bloque tout le serveur**. Dix millisecondes de CPU par requête plafonnent à 100 req/s, quel que soit le nombre de cœurs.

## 5. Asynchrone : promesses et async/await

- Une promesse a trois états, et n'en change qu'une fois. `async` renvoie toujours une promesse ; `await` suspend la fonction et rend la main à la boucle.
- **Séquentiel vs concurrent** :

```js
// 3 allers-retours l'un après l'autre
const u = await getUser(id);
const c = await getCommandes(id);
const f = await getFactures(id);

// 3 allers-retours en même temps
const [u2, c2, f2] = await Promise.all([getUser(id), getCommandes(id), getFactures(id)]);
```

| Combinateur | Comportement |
|---|---|
| `Promise.all` | échoue dès le premier rejet, les autres continuent en arrière-plan |
| `Promise.allSettled` | attend tout, ne rejette jamais |
| `Promise.race` | premier réglé (succès ou échec) |
| `Promise.any` | premier succès |

- **Pièges à connaître** :
  - `array.forEach(async ...)` n'attend rien. Utilise `for...of` (séquentiel) ou `Promise.all(array.map(...))` (concurrent).
  - `Promise.all` sur 10 000 éléments ouvre 10 000 opérations d'un coup. Borne la concurrence (`p-limit`, ou un pool maison).
  - Une promesse rejetée sans `catch` fait planter le processus (`unhandledRejection`) depuis Node 15.
  - `return await` dans un `try` est nécessaire pour que le `catch` attrape l'erreur.
  - Toute attente doit avoir un **timeout** et idéalement une **annulation** :

```js
const res = await fetch(url, { signal: AbortSignal.timeout(3000) });
```

- **Limiteur de concurrence**, à savoir écrire :

```js
async function mapLimite(items, limite, fn) {
  const resultats = new Array(items.length);
  let i = 0;
  const ouvrier = async () => {
    while (i < items.length) {
      const idx = i++;                 // sûr : pas d'await entre lecture et incrément
      resultats[idx] = await fn(items[idx], idx);
    }
  };
  await Promise.all(Array.from({ length: Math.min(limite, items.length) }, ouvrier));
  return resultats;
}
```

## 6. Itérateurs, générateurs, itération asynchrone

- Un itérable implémente `[Symbol.iterator]`. Un générateur (`function*`) produit des valeurs à la demande : paresseux, mémoire constante.
- `for await...of` consomme les flux asynchrones (streams, pagination, curseurs de base) en respectant la contre-pression.

```js
async function* pages(client) {
  let curseur;
  do {
    const { items, suivant } = await client.list({ curseur });
    yield* items;
    curseur = suivant;
  } while (curseur);
}
for await (const item of pages(client)) traiter(item);
```

## 7. Modules

| | CommonJS | ES Modules |
|---|---|---|
| Syntaxe | `require` / `module.exports` | `import` / `export` |
| Chargement | synchrone, à l'exécution | asynchrone, analysé statiquement |
| Liaisons | copie de la valeur | liaisons vivantes |
| `await` au niveau racine | non | oui |
| Activation | défaut historique | `"type": "module"` ou `.mjs` |

- Un module est évalué une seule fois puis mis en cache : c'est un singleton de fait. Pratique et dangereux (état global caché, tests couplés).
- Les dépendances circulaires donnent des `undefined` à l'import en CJS et des erreurs de zone morte en ESM. Symptôme d'un mauvais découpage.
- `exports` dans `package.json` définit l'API publique d'un paquet.

## 8. Erreurs

- Lance toujours des instances d'`Error`. Chaîne les causes : `new Error('paiement refusé', { cause: err })`.
- Distingue **erreur opérationnelle** (prévisible : timeout, entrée invalide, 404 ; on la traite) et **erreur de programmation** (bug : `undefined is not a function` ; on laisse planter et on redémarre proprement).
- Définis des classes d'erreurs métier avec un code stable, et traduis-les en réponse HTTP à un seul endroit.

```js
class ErreurMetier extends Error {
  constructor(code, message, options) {
    super(message, options);
    this.name = 'ErreurMetier';
    this.code = code;       // ex. 'SOLDE_INSUFFISANT' : stable, testable, documentable
  }
}
```

- N'avale jamais une erreur (`catch {}` vide). Soit tu la traites, soit tu la propages avec du contexte.

## 9. Mémoire et ramasse-miettes

- V8 a un GC générationnel : jeune génération (collectes fréquentes et rapides) et vieille génération (marquage-balayage, plus coûteux). La plupart des objets meurent jeunes.
- Est vivant tout ce qui est atteignable depuis une racine (globales, pile, fermetures actives).
- Fuites typiques : `Map` ou tableau global qui grossit sans borne (cache sans éviction), écouteurs d'événements jamais retirés, timers non annulés, fermetures retenant de gros objets, promesses qui ne se règlent jamais.
- `WeakMap`/`WeakRef` permettent d'associer des données à un objet sans l'empêcher d'être collecté.

## 10. Ce que V8 optimise

- Les objets de même « forme » (mêmes propriétés ajoutées dans le même ordre) partagent une classe cachée ; l'accès aux propriétés devient un décalage mémoire. Initialise toutes les propriétés dans le constructeur, dans le même ordre, et n'utilise pas `delete`.
- Une fonction appelée toujours avec les mêmes types est compilée en code machine optimisé. Mélanger les types provoque une désoptimisation.
- Ne micro-optimise pas à l'aveugle : profile d'abord (chapitre 11).

## 11. Exercices

1. Réimplémente `Promise.all`, `Promise.allSettled`, `Promise.race` et un `promisify`.
2. Écris une classe `MaPromesse` conforme à Promises/A+ et passe la suite de tests officielle.
3. Écris `retry(fn, { essais, delai, facteur, jitter, signal })` avec backoff exponentiel et annulation.
4. Écris un `EventEmitter` minimal, puis provoque et diagnostique une fuite d'écouteurs.
5. Écris `debounce`, `throttle`, `memoize` (avec TTL et taille maximale).
6. Prédis puis vérifie l'ordre de sortie de dix extraits mêlant `setTimeout`, `setImmediate`, `nextTick`, promesses et `await`.
7. Crée une fuite mémoire volontaire, prends deux instantanés du tas avec `--inspect`, trouve le coupable.

## 12. Auto-évaluation

- Pourquoi `await` dans une boucle `for` n'est pas toujours une erreur ?
- Quelle différence entre microtâche et macrotâche, et pourquoi une récursion de microtâches affame-t-elle les E/S ?
- Que capture exactement une fermeture : la valeur ou la variable ?
- Pourquoi `Promise.all` ne « annule » pas les autres promesses quand l'une échoue ?
- Que renvoie `typeof null`, et pourquoi `[] + {}` donne une chaîne ?

## Ressources

**Pour apprendre**

- [Le Tutoriel JavaScript Moderne](https://fr.javascript.info/) — cours, FR — le meilleur point d'entrée en français ; bascule sur [la version anglaise](https://javascript.info) si un chapitre manque.
- [MDN, JavaScript](https://developer.mozilla.org/fr/docs/Web/JavaScript) — doc, FR — lis au moins [Closures](https://developer.mozilla.org/fr/docs/Web/JavaScript/Guide/Closures) et [Gestion de la mémoire](https://developer.mozilla.org/fr/docs/Web/JavaScript/Guide/Memory_management).
- [Eloquent JavaScript](https://eloquentjavascript.net/) — livre gratuit, EN — complet, avec exercices.
- [You Don't Know JS Yet](https://github.com/getify/You-Dont-Know-JS) — livres, EN — la référence sur portée, fermetures, `this`, prototypes, types.
- [Exploring JavaScript](https://exploringjs.com/js) et [Deep JavaScript](https://exploringjs.com/deep-js/) — livres, EN — précis et à jour ; le second pour le niveau avancé.

**Pour se tester**

- [leonardomso/33-js-concepts](https://github.com/leonardomso/33-js-concepts) — dépôt, EN — la liste des concepts à maîtriser.
- [lydiahallie/javascript-questions](https://github.com/lydiahallie/javascript-questions) — dépôt, EN/FR — QCM avancés expliqués.
- [mbeaudru/modern-js-cheatsheet](https://github.com/mbeaudru/modern-js-cheatsheet) — dépôt, EN — aide-mémoire de la syntaxe moderne.

**Boucle d'événements**

- [What the heck is the event loop anyway? (Philip Roberts)](https://www.youtube.com/watch?v=8aGhZQkoFbQ) — vidéo, EN — à voir avant tout le reste.
- [In The Loop (Jake Archibald)](https://www.youtube.com/watch?v=cCOL7MC4Pl0&vl=en) — vidéo, EN — tâches et microtâches.
- [Tasks, microtasks, queues and schedules](https://jakearchibald.com/2015/tasks-microtasks-queues-and-schedules/) — article, EN — la référence sur l'ordonnancement.
- [JavaScript Visualized: Event Loop](https://dev.to/lydiahallie/javascript-visualized-event-loop-3dif) — article, EN — révision animée en dix minutes.

**Dans le moteur V8**

- [JavaScript engines, how do they even? (Franziska Hinkelmann)](https://www.youtube.com/watch?v=p-iiEDtpy6I) — vidéo, EN — introduction au pipeline interpréteur/JIT.
- [Shapes and Inline Caches](https://mathiasbynens.be/notes/shapes-ics) puis [optimizing prototypes](https://mathiasbynens.be/notes/prototypes) — articles, EN — indispensables avant d'optimiser.
- [Fast properties in V8](https://v8.dev/blog/fast-properties) et [Elements kinds in V8](https://v8.dev/blog/elements-kinds) — articles, EN.
- [Trash talk: the Orinoco garbage collector](https://v8.dev/blog/trash-talk) — article, EN — le GC en détail.
- [Faster async functions and promises](https://v8.dev/blog/fast-async) — article, EN — le coût réel d'un `await`.
- [Sparkplug](https://v8.dev/blog/sparkplug), [Maglev](https://v8.dev/blog/maglev), [Ignition](https://v8.dev/docs/ignition) — EN — les étages du compilateur.
- [thlorenz/v8-perf](https://github.com/thlorenz/v8-perf) — dépôt, EN — synthèse appliquée à Node.

**Lire la spécification**

- [Understanding the ECMAScript spec, part 1](https://v8.dev/blog/understanding-ecmascript-part-1) — article, EN.
- [TimothyGu/es-howto](https://www.github.com/TimothyGu/es-howto) — guide, EN.
