# 03 — TypeScript

TypeScript n'est pas de la décoration. Bien utilisé, il transforme des bugs de production en erreurs de compilation. Mal utilisé (`any` partout), il donne une fausse confiance.

## 1. Le modèle mental

- Les types **disparaissent à la compilation**. Aucune vérification à l'exécution. Tout ce qui vient de l'extérieur (corps HTTP, variables d'environnement, base, API tierce, `JSON.parse`) est `unknown` tant qu'il n'a pas été validé.
- Le typage est **structurel** : deux types sont compatibles s'ils ont la même forme, quel que soit leur nom.
- Un type est un **ensemble de valeurs**. `never` est l'ensemble vide, `unknown` l'ensemble de tout. Union = réunion, intersection = intersection.

## 2. Configuration non négociable

```jsonc
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,   // tab[i] est T | undefined
    "exactOptionalPropertyTypes": true,
    "noImplicitOverride": true,
    "noFallthroughCasesInSwitch": true,
    "verbatimModuleSyntax": true,
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "target": "ES2023",
    "skipLibCheck": true
  }
}
```

`strict: false` sur un projet neuf est une faute. Sur un projet existant, on l'active option par option.

## 3. Les outils qui changent tout

### Unions discriminées et exhaustivité

```ts
type Paiement =
  | { etat: 'en_attente' }
  | { etat: 'reussi'; transactionId: string; payeLe: Date }
  | { etat: 'echoue'; raison: string };

function libelle(p: Paiement): string {
  switch (p.etat) {
    case 'en_attente': return 'En attente';
    case 'reussi': return `Payé (${p.transactionId})`;
    case 'echoue': return `Échec : ${p.raison}`;
    default: {
      const _exhaustif: never = p;   // erreur de compilation si un état est ajouté et oublié
      return _exhaustif;
    }
  }
}
```

C'est « rendre les états invalides irreprésentables » : impossible d'avoir un `transactionId` sur un paiement échoué.

### Types marqués (branded types)

```ts
type Marque<T, M extends string> = T & { readonly __marque: M };
type UserId = Marque<string, 'UserId'>;
type CommandeId = Marque<string, 'CommandeId'>;

declare function trouverCommande(id: CommandeId): Promise<unknown>;
declare const userId: UserId;
// trouverCommande(userId); // erreur : on ne confond plus deux identifiants
```

Même idée pour `Centimes`, `Email` validé, `HtmlEchappe`.

### Rétrécissement et gardes de type

```ts
function estErreurPg(e: unknown): e is { code: string } {
  return typeof e === 'object' && e !== null && 'code' in e && typeof (e as { code: unknown }).code === 'string';
}
try { /* ... */ } catch (e) {          // e est unknown
  if (estErreurPg(e) && e.code === '23505') { /* violation d'unicité */ }
  else throw e;
}
```

### Valider aux frontières, déduire le type

```ts
import { z } from 'zod';

const CreerCommande = z.object({
  produitId: z.string().uuid(),
  quantite: z.number().int().positive().max(100),
});
type CreerCommande = z.infer<typeof CreerCommande>;   // une seule source de vérité

const entree = CreerCommande.parse(req.body);          // unknown -> type sûr, ou erreur
```

Même traitement pour la configuration : parse `process.env` une fois au démarrage, échoue immédiatement si une variable manque.

### Génériques, `satisfies`, types utilitaires

```ts
async function avecRetry<T>(fn: () => Promise<T>, essais = 3): Promise<T> { /* ... */ return fn(); }

const routes = {
  sante: { methode: 'GET', chemin: '/health' },
  creer: { methode: 'POST', chemin: '/commandes' },
} satisfies Record<string, { methode: 'GET' | 'POST'; chemin: string }>;
// vérifié contre le contrat, mais les clés et littéraux restent précis
```

À connaître : `Partial`, `Required`, `Readonly`, `Pick`, `Omit`, `Record`, `ReturnType`, `Parameters`, `Awaited`, `NonNullable`, `keyof`, `typeof`, types indexés `T[K]`, types mappés, types conditionnels avec `infer`, littéraux de gabarit.

### Le type Result

Pour les échecs **attendus** du métier, un retour typé force l'appelant à traiter le cas, ce qu'une exception ne fait pas :

```ts
type Result<T, E> = { ok: true; valeur: T } | { ok: false; erreur: E };

type ErreurRetrait = 'SOLDE_INSUFFISANT' | 'COMPTE_BLOQUE';
declare function retirer(id: string, montant: number): Promise<Result<{ solde: number }, ErreurRetrait>>;
```

Garde les exceptions pour l'inattendu (bug, panne d'infrastructure).

## 4. Les interdits

| À éviter | Pourquoi | À la place |
|---|---|---|
| `any` | désactive le contrôle et se propage | `unknown` + validation |
| `as Type` sur une donnée externe | mensonge au compilateur | schéma de validation |
| `!` (non-null) | « fais-moi confiance » | vérification explicite |
| `enum` numériques | pièges à l'exécution | union de littéraux ou `as const` |
| `Function`, `object`, `{}` | trop larges | signatures précises |
| `// @ts-ignore` | masque tout | `// @ts-expect-error` avec explication |

## 5. Exécution et outillage

- Node sait exécuter directement du TypeScript « effaçable » (suppression des types) dans ses versions récentes ; vérifie la documentation de ta version. `tsx` reste pratique en développement.
- En CI, `tsc --noEmit` vérifie les types ; la transpilation peut être confiée à un outil plus rapide (esbuild, swc).
- ESLint avec `typescript-eslint` : active au minimum `no-floating-promises` et `no-misused-promises`, qui attrapent les `await` oubliés.

## 6. Exercices

1. Modélise une machine à états de commande (créée, payée, expédiée, livrée, annulée) où seules les transitions valides compilent.
2. Écris un `EventEmitter` typé : `on('commande.payee', (e) => ...)` avec `e` correctement déduit.
3. Écris un mini routeur dont le type des paramètres est déduit du chemin (`'/users/:id/posts/:postId'` → `{ id: string; postId: string }`) avec des littéraux de gabarit.
4. Fais 30 exercices de type-challenges, niveaux facile et moyen.
5. Prends un fichier rempli de `any` dans un vrai projet et élimine-les tous sans `as`.
6. Écris un chargeur de configuration validé qui plante au démarrage avec un message listant toutes les variables manquantes.

## 7. Auto-évaluation

- Différence entre `unknown`, `any` et `never` ?
- Pourquoi `interface` et `type` ne sont-ils pas interchangeables partout ?
- Qu'apporte `noUncheckedIndexedAccess` et quel bug évite-t-il ?
- Pourquoi un type marqué n'a-t-il aucun coût à l'exécution ?
- Quand préférer un `Result` à une exception ?

## Ressources

- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/2/basic-types.html) — doc officielle, EN — à lire en entier une fois.
- [Total TypeScript Essentials](https://www.totaltypescript.com/books/total-typescript-essentials) — livre gratuit, EN — du démarrage aux génériques.
- [Beginner's TypeScript Tutorial](https://www.totaltypescript.com/tutorials/beginners-typescript) — exercices interactifs, EN.
- [The TSConfig Cheat Sheet](https://totaltypescript.com/tsconfig-cheat-sheet) — article, EN — configuration recommandée et justifiée.
- [Référence tsconfig](https://www.typescriptlang.org/docs/handbook/tsconfig-json.html) et [option `strict`](https://www.typescriptlang.org/tsconfig/strict.html) — doc, EN.
- [tsconfig/bases](https://github.com/tsconfig/bases) — dépôt, EN — bases par version de Node, dont `@tsconfig/strictest`.
- [Modules, Theory](https://www.typescriptlang.org/docs/handbook/modules/theory.html) et [Choosing Compiler Options](https://www.typescriptlang.org/docs/handbook/modules/guides/choosing-compiler-options.html) — doc, EN — clarifie ESM/CJS et `moduleResolution`.
- [TypeScript Deep Dive](https://github.com/basarat/typescript-book) — livre gratuit, EN — classique, daté par endroits.
- [Exploring TypeScript](https://exploringjs.com/ts/book/ch_computing-with-types-overview.html) — livre gratuit en ligne, EN — excellent sur les types mappés et conditionnels.
- [type-challenges](https://github.com/type-challenges/type-challenges) — dépôt, EN — l'entraînement de référence.
- [gvergnaud/type-level-typescript-workshop](https://github.com/gvergnaud/type-level-typescript-workshop) — exercices, EN — programmation au niveau des types ; le [cours associé](https://type-level-typescript.com/) est en partie payant.
- [Google TypeScript Style Guide](https://google.github.io/styleguide/tsguide.html) — EN — base pour un guide d'équipe.
- [TypeScript Performance](https://github.com/microsoft/TypeScript/wiki/Performance) — wiki, EN — quand `tsc` devient lent.
- [Running TypeScript natively](https://nodejs.org/learn/typescript/run-natively) — doc Node, EN.
