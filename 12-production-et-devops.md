# 12 — Production et DevOps

Du code qui ne tourne pas en production ne vaut rien. Un ingénieur complet sait amener son code jusqu'à l'utilisateur, le surveiller et le réparer à trois heures du matin.

## 1. Socle : Linux, shell, Git

À savoir faire sans chercher :

- Fichiers et texte : `ls`, `find`, `grep`/`rg`, `sed`, `awk`, `jq`, `sort | uniq -c | sort -rn`, `tail -f`, `less`.
- Processus et ressources : `ps`, `top`/`htop`, `kill`, `free`, `df`, `du`, `lsof`, `ulimit`.
- Réseau : `curl -v`, `dig`, `ss -tlnp`, `nc`, `tcpdump`, `openssl s_client`.
- Diagnostic : `strace`, `dmesg`, `journalctl`.
- Git au-delà de `commit` : `rebase -i`, `bisect`, `reflog` (rien n'est perdu), `cherry-pick`, `stash`, `blame`, `log -S`.

Pratiques Git : commits petits et atomiques, messages qui expliquent le **pourquoi**, branches courtes, intégration fréquente dans la branche principale (trunk-based), revue obligatoire.

## 2. Conteneurs

```dockerfile
# syntax=docker/dockerfile:1
FROM node:22-slim AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build && npm prune --omit=dev

FROM node:22-slim
ENV NODE_ENV=production
WORKDIR /app
COPY --from=build --chown=node:node /app/node_modules ./node_modules
COPY --from=build --chown=node:node /app/dist ./dist
COPY --from=build --chown=node:node /app/package.json ./
USER node
EXPOSE 3000
CMD ["node", "dist/main.js"]
```

Règles :

- Construction en plusieurs étapes ; image finale minimale.
- Copier `package*.json` avant le code pour profiter du cache des couches.
- **Utilisateur non root.**
- `CMD ["node", ...]` en forme tableau, **pas `npm start`** : npm n'achemine pas correctement `SIGTERM`, l'arrêt propre ne se déclenche pas.
- Node en PID 1 ne récolte pas les processus zombies : `--init` ou `tini` si tu lances des sous-processus.
- Version de l'image épinglée, `.dockerignore`, aucun secret dans l'image, analyse de vulnérabilités en CI.
- Limites mémoire du conteneur et `--max-old-space-size` cohérentes (environ 75 % de la limite).

## 3. Intégration et déploiement continus

- Une seule chaîne mène à la production. Pas de déploiement manuel depuis un poste.
- **Construire une fois, promouvoir le même artefact** d'un environnement à l'autre ; seule la configuration change.
- **Déployer ≠ activer.** Les drapeaux de fonctionnalité permettent de livrer du code éteint, de l'activer pour 1 % des utilisateurs, et de l'éteindre sans redéployer.

| Stratégie | Principe | Retour arrière |
|---|---|---|
| Progressif (rolling) | remplacement instance par instance | redéployer l'ancienne version |
| Bleu/vert | deux environnements, bascule du trafic | bascule inverse immédiate |
| Canari | 1 % → 10 % → 100 % avec surveillance | couper le canari |

Conditions d'un déploiement sans interruption : arrêt propre, sondes de disponibilité, migrations rétrocompatibles (chapitre 06), compatibilité de l'API et des messages entre versions N et N+1.

Le retour arrière doit être **une commande**, testée. Les quatre mesures qui résument la santé d'une équipe (DORA) : fréquence de déploiement, délai de mise en production, taux d'échec des changements, temps de restauration.

## 4. Configuration et secrets

- Configuration par l'environnement, **validée au démarrage** par un schéma ; le processus refuse de démarrer si elle est invalide.
- Aucune valeur par défaut dangereuse en production.
- Secrets dans un gestionnaire dédié, injectés à l'exécution, rotation possible sans redéploiement de code.

## 5. Infrastructure

- **Infrastructure as code** (Terraform, OpenTofu, Pulumi) : tout ce qui existe est décrit dans Git, relu, reproductible. Aucun changement à la main dans la console.
- **Kubernetes**, les notions utiles : Pod, Deployment, Service, Ingress, ConfigMap, Secret, HPA, requêtes et limites de ressources, sondes, `PodDisruptionBudget`, `terminationGracePeriodSeconds`. C'est puissant et coûteux à exploiter : une plateforme gérée (PaaS, conteneurs managés) suffit à la plupart des équipes pendant longtemps.
- **Répartiteur de charge et proxy inverse** : terminaison TLS, délais d'attente, limites de taille, en-têtes `X-Forwarded-*` (à ne croire que venant de ton propre proxy).
- **CDN** pour ce qui est cacheable.
- Base de données managée, sauvegardes automatiques et **restauration testée**.
- Coût : c'est une contrainte d'architecture. Connais le prix de ton système par mois et par requête.

## 6. Environnements

- Le poste de développement doit se lancer en une commande (`docker compose up`).
- Un environnement de préproduction qui ressemble à la production (mêmes versions, données réalistes anonymisées).
- Les environnements éphémères par demande de fusion valent l'investissement.

## 7. Incidents

Pendant :

1. **Rétablir d'abord, comprendre ensuite.** Retour arrière, désactivation du drapeau, bascule.
2. Un pilote d'incident, un canal, un journal horodaté.
3. Communiquer tôt et régulièrement.

Après : **post-mortem sans blâme**.

- Chronologie factuelle.
- Impact chiffré.
- Causes : pas « l'erreur humaine », mais ce qui dans le système a rendu l'erreur possible et non détectée.
- Ce qui a bien fonctionné.
- Actions correctives, avec responsable et échéance.

Lis les post-mortems publics des autres : c'est de l'expérience gratuite.

## 8. Astreinte et exploitation

- Chaque alerte renvoie à une fiche de conduite : symptôme, vérifications, remèdes.
- Ce qui se répète s'automatise.
- Exercices de panne (jour de chaos) : couper une dépendance en préproduction et observer.
- Tu construis, tu exploites : celui qui porte l'astreinte écrit du code plus exploitable.

## 9. Exercices

1. Écris un Dockerfile multi-étapes de moins de 200 Mo, non root, et prouve que `SIGTERM` déclenche l'arrêt propre.
2. Monte une CI complète (lint, types, tests avec vraie base, build, analyse) en moins de dix minutes.
3. Déploie un service avec un canari et un retour arrière automatique sur taux d'erreur.
4. Décris toute l'infrastructure d'un projet en Terraform ; détruis-la et recrée-la.
5. Déploie sous charge continue (k6) et prouve zéro requête perdue.
6. Supprime la base de préproduction et restaure-la à un instant précis ; chronomètre.
7. Rédige le post-mortem d'un incident réel ou provoqué.

## 10. Auto-évaluation

- Pourquoi `CMD ["npm", "start"]` casse-t-il l'arrêt propre ?
- Que doit garantir le code pour qu'un déploiement progressif soit sûr ?
- Différence entre déployer et activer ?
- Que se passe-t-il entre le `SIGTERM` de Kubernetes et le `SIGKILL`, et que doit faire ton processus ?
- Pourquoi « erreur humaine » n'est-elle pas une cause racine ?

## Ressources

- [The Missing Semester (MIT)](https://missing.csail.mit.edu/) — cours, EN — shell, Git, outillage.
- [Linux Journey](https://labex.io/Linuxjourney) — cours, EN — ligne de commande et système.
- [Pro Git](https://git-scm.com/book/fr/v2) — livre gratuit, FR — la référence.
- [Docker, Get started](https://docs.docker.com/get-started/) — doc, EN.
- [Docker and Node.js Best Practices](https://github.com/nodejs/docker-node/blob/main/docs/BestPractices.md) — doc, EN — non root, signaux, mémoire.
- [Documentation GitHub Actions](https://docs.github.com/fr/enterprise-cloud@latest/actions/about-github-actions/understanding-github-actions) — doc, FR partiel.
- [NGINX Beginner's Guide](https://nginx.org/docs/beginners_guide.html) — doc, EN.
- [Kubernetes, apprendre les bases](https://kubernetes.io/docs/tutorials/kubernetes-basics/) — tutoriel officiel, EN.
- [Terraform Tutorials](https://developer.hashicorp.com/terraform/tutorials) — EN.
- [Blog de Stéphane Robert](https://blog.stephane-robert.info/) — FR — Docker, Kubernetes, Terraform, Ansible, CI/CD.
- [AWS Skill Builder](https://skillbuilder.aws) et [Google Cloud, formations gratuites](https://cloud.google.com/training/free-labs/) — cours, en partie payants pour les laboratoires.
- [bregman-arie/devops-exercises](https://github.com/bregman-arie/devops-exercises) — dépôt, EN — des milliers de questions pour s'évaluer.
- [danluu/post-mortems](https://github.com/danluu/post-mortems) — dépôt, EN — de l'expérience gratuite.
- [Google SRE Books](https://sre.google/books/) — livres gratuits, EN.
