# 07 — Architecture et conception

L'architecture, c'est l'ensemble des décisions coûteuses à changer. Son but n'est pas l'élégance : c'est de garder le coût du changement bas pendant des années.

## 1. Les deux forces

- **Cohésion** : ce qui change ensemble vit ensemble.
- **Couplage** : ce qui est séparé se connaît le moins possible.

Tout le reste (SOLID, hexagonal, DDD, microservices) est une application de ces deux idées. Un bon découpage se reconnaît à ceci : une demande métier typique ne touche qu'un seul module.

## 2. La complexité

- Complexité **essentielle** : celle du problème. Complexité **accidentelle** : celle qu'on a ajoutée.
- Un **module profond** offre une interface simple qui cache beaucoup de travail. Un module superficiel a une interface aussi compliquée que son implémentation : il n'apporte rien.
- **YAGNI** : n'écris pas pour un besoin hypothétique. **Règle de trois** : abstrais à la troisième occurrence, pas à la deuxième. Une mauvaise abstraction coûte plus cher que de la duplication.
- Le code se lit dix fois plus qu'il ne s'écrit. Optimise pour le lecteur.

## 3. SOLID, sans jargon

| Principe | En clair |
|---|---|
| Responsabilité unique | Un module n'a qu'une raison de changer (un seul acteur métier le fait évoluer) |
| Ouvert/fermé | On ajoute un cas en ajoutant du code, pas en modifiant dix `if` |
| Substitution de Liskov | Une implémentation doit respecter le contrat de son interface, erreurs comprises |
| Ségrégation des interfaces | Des interfaces petites, taillées pour le consommateur |
| Inversion des dépendances | Le métier définit les interfaces ; l'infrastructure les implémente |

## 4. Couches et sens des dépendances

```
  HTTP / CLI / consommateur de file        (adaptateurs entrants)
            │
        Application     cas d'usage, orchestration, transactions
            │
          Domaine       règles métier pures : aucune dépendance technique
            ▲
  PostgreSQL / Redis / API tierces / e-mail (adaptateurs sortants)
```

**Les dépendances pointent vers le domaine.** Le domaine ne connaît ni Express, ni l'ORM, ni HTTP. C'est l'architecture hexagonale (ports et adaptateurs) : le domaine déclare un port, l'infrastructure fournit l'adaptateur.

```ts
// domaine : aucune importation technique
export interface DepotCommandes {
  parId(id: CommandeId): Promise<Commande | null>;
  enregistrer(commande: Commande): Promise<void>;
}

// application : orchestre, tient la transaction
export class AnnulerCommande {
  constructor(private depot: DepotCommandes, private tx: Transaction, private horloge: Horloge) {}

  async executer(id: CommandeId, acteur: Acteur): Promise<Result<void, 'INTROUVABLE' | 'DEJA_EXPEDIEE' | 'INTERDIT'>> {
    return this.tx.dans(async () => {
      const commande = await this.depot.parId(id);
      if (!commande) return { ok: false, erreur: 'INTROUVABLE' };
      if (!commande.appartientA(acteur)) return { ok: false, erreur: 'INTERDIT' };
      const r = commande.annuler(this.horloge.maintenant());   // la règle vit dans le domaine
      if (!r.ok) return r;
      await this.depot.enregistrer(commande);
      return { ok: true, valeur: undefined };
    });
  }
}
```

Bénéfices concrets : le métier se teste sans base ni serveur ; on change de framework ou de base sans réécrire les règles ; l'horloge et l'aléatoire sont injectés, donc les tests sont déterministes.

**Mise en garde** : ce découpage a un coût. Pour un CRUD pur, un contrôleur qui parle à la base est la bonne architecture. On introduit des couches là où il y a des règles.

## 5. Domain-Driven Design, l'essentiel

**Stratégique** (le plus rentable) :

- **Langage ubiquitaire** : le code emploie les mots du métier. Si le métier dit « dossier », la classe ne s'appelle pas `Ticket`.
- **Contexte borné** : un même mot change de sens selon le contexte (« client » pour la facturation et pour la livraison). Chaque contexte a son propre modèle. Ce sont les frontières naturelles des modules, puis éventuellement des services.
- **Couche anticorruption** : traduis le modèle d'un système externe à la frontière au lieu de le laisser contaminer le tien.

**Tactique** (à doser) :

- **Entité** : identité stable. **Objet-valeur** : défini par ses attributs, immuable, se valide à la construction (`Montant`, `Email`, `Periode`).
- **Agrégat** : grappe d'objets modifiée comme un tout, à travers une racine, qui garantit ses invariants. **Un agrégat = une frontière de transaction.** Entre agrégats : référence par identifiant et cohérence à terme.
- **Événement de domaine** : un fait passé (`CommandePayee`), nommé au passé, immuable.
- Évite le **modèle anémique** (des objets sans comportement + des services qui font tout) quand il y a de vraies règles.

## 6. Monolithe modulaire d'abord

| | Monolithe modulaire | Microservices |
|---|---|---|
| Déploiement | un | N, indépendants |
| Transactions | locales | distribuées (sagas) |
| Appels | fonction | réseau : latence, échec partiel |
| Débogage | une stack trace | traçage distribué |
| Exploitation | simple | lourde |
| Autonomie d'équipes | par discipline | par construction |

Commence par un **monolithe modulaire** : modules aux frontières strictes (API publique par module, pas d'accès aux tables d'un autre module, règles d'import vérifiées en CI). Extrais un service quand une raison concrète l'exige : équipe autonome, besoin de mise à l'échelle très différent, isolation de panne, contrainte réglementaire.

Le pire résultat est le **monolithe distribué** : des services qui partagent une base ou doivent se déployer ensemble. Tous les coûts, aucun bénéfice.

## 7. Patrons utiles en backend

| Patron | Usage |
|---|---|
| Repository | isoler la persistance derrière une interface métier |
| Unit of Work | une transaction par cas d'usage |
| Strategy | varier un algorithme (fournisseurs de paiement) |
| Adapter | envelopper une API tierce derrière ton interface |
| Factory | centraliser une construction complexe |
| Decorator | ajouter cache, retry, métriques sans toucher au cœur |
| Observer / événements | découpler les effets secondaires |
| State | machine à états explicite |
| Specification | règles composables |
| Outbox, Saga, Circuit Breaker | voir chapitre 08 |

Un patron est une réponse à un problème. Si tu n'as pas le problème, tu n'as pas besoin du patron.

## 8. Injection de dépendances

Passe les dépendances par le constructeur. C'est tout. Un conteneur (NestJS, awilix) automatise le câblage mais n'est pas requis : une « racine de composition » qui instancie tout au démarrage suffit souvent.

Signaux d'alarme : `import` d'un singleton de base au milieu du métier, `new Date()` et `Math.random()` dans les règles, module impossible à tester sans démarrer l'application.

## 9. CQRS et event sourcing

- **CQRS** : séparer le modèle d'écriture (riche, garantit les invariants) du modèle de lecture (plat, optimisé pour l'affichage). Version légère très utile : des requêtes de lecture en SQL direct qui contournent le domaine.
- **Event sourcing** : stocker la suite des événements plutôt que l'état. Audit parfait et voyage dans le temps, au prix du versionnement d'événements, des projections et de la cohérence à terme. À réserver aux domaines où l'historique **est** le métier (comptabilité, registres).

## 10. Les douze facteurs, condensés

Configuration dans l'environnement ; dépendances déclarées ; services externes interchangeables ; build, release et run séparés ; processus sans état ; arrêt rapide et propre ; parité entre développement et production ; logs sur la sortie standard ; tâches d'administration exécutées comme le reste.

## 11. Décider et écrire

- **ADR** (Architecture Decision Record) : contexte, décision, options écartées, conséquences. Dix lignes, versionnées avec le code. Dans deux ans, quelqu'un te remerciera.
- **Design doc** avant tout chantier de plus d'une semaine : problème, objectifs et non-objectifs, proposition, alternatives, risques, plan de déploiement et de retour arrière.
- Les caractéristiques de qualité (disponibilité, latence, sécurité, coût) sont des exigences à chiffrer, pas des adjectifs.

## 12. Exercices

1. Prends un service de 500 lignes mêlant HTTP, SQL et règles ; refactore-le en domaine + application + adaptateurs sans changer le comportement, tests à l'appui.
2. Modélise un agrégat `Panier` avec ses invariants, testé sans base.
3. Remplace un fournisseur de paiement par un autre en ne touchant qu'un adaptateur.
4. Découpe un monolithe en modules et fais échouer la CI sur un import interdit (dependency-cruiser ou règles ESLint).
5. Écris trois ADR sur des décisions réelles d'un de tes projets.
6. Fais un event storming sur papier d'un domaine que tu connais et dégage les contextes bornés.

## 13. Auto-évaluation

- Pourquoi le domaine ne doit-il pas importer l'ORM ?
- Qu'est-ce qui détermine la taille d'un agrégat ?
- Donne trois raisons valables d'extraire un microservice et trois mauvaises.
- Quand l'architecture en couches est-elle de la sur-ingénierie ?
- Qu'est-ce qu'un monolithe distribué et comment le reconnaît-on ?

## Ressources

- [Backend Developer Roadmap](https://roadmap.sh/backend) — EN — la carte du métier.
- [The Twelve-Factor App](https://12factor.net/fr/) — FR — court et structurant.
- [Refactoring.Guru, patrons de conception](https://refactoring.guru/fr/design-patterns) — FR — les patrons classiques avec exemples TypeScript.
- [Patterns.dev](https://www.patterns.dev/) — EN — patrons en JavaScript moderne.
- [Software Architecture Guide (Martin Fowler)](https://martinfowler.com/architecture) — EN — porte d'entrée vers les textes de fond.
- [Hexagonal Architecture (Alistair Cockburn)](https://alistair.cockburn.us/hexagonal-architecture) — EN — le texte d'origine.
- [The Clean Architecture (Robert C. Martin)](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) — EN — la règle de dépendance en un billet.
- [Architecture hexagonale, trois principes et un exemple (OCTO)](https://blog.octo.com/hexagonal-architecture-three-principles-and-an-implementation-example) — EN, original en français sur le même blog.
- [Sairyss/domain-driven-hexagon](https://github.com/Sairyss/domain-driven-hexagon) — dépôt, EN — le meilleur exemple concret pour cette pile.
- [DDD Reference (Eric Evans)](https://domainlanguage.com/?p=39) — PDF gratuit, EN — toutes les définitions condensées.
- [ddd-crew/ddd-starter-modelling-process](https://github.com/ddd-crew/ddd-starter-modelling-process) — dépôt, EN — modéliser un domaine pas à pas.
- [kgrzybek/modular-monolith-with-ddd](https://github.com/kgrzybek/modular-monolith-with-ddd) — dépôt, EN — monolithe modulaire très documenté (C#, transposable).
- [Microservices.io](https://microservices.io/patterns/index.html) — EN — les patrons avec leurs coûts.
- [Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html) et [CQRS](https://martinfowler.com/bliki/CQRS.html) (Martin Fowler) — EN.
- [oskardudycz/EventSourcing.NodeJS](https://github.com/oskardudycz/EventSourcing.NodeJS) — dépôt, EN ; blog associé [event-driven.io](https://event-driven.io/).
- [Architecture Decision Records](https://github.com/joelparkerhenderson/architecture-decision-record), [adr.github.io](https://adr.github.io) et [l'article fondateur de Michael Nygard](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) — EN.
