# 00 — État d'esprit : penser comme un ingénieur de 40 ans d'expérience

L'expérience n'est pas du temps passé. C'est un stock de **modèles mentaux** et de **cicatrices**. Quelqu'un qui répète la même année quarante fois n'a qu'un an d'expérience. Ce chapitre décrit ce qu'on cherche à installer dans la tête ; les autres chapitres fournissent la matière.

## 1. Ce qui distingue réellement un senior

| Junior | Senior |
|---|---|
| « Comment je fais marcher ça ? » | « Comment ça casse, et que se passe-t-il quand ça casse ? » |
| Ajoute du code | Supprime du code, refuse des fonctionnalités |
| Connaît son framework | Connaît ce qu'il y a sous le framework |
| Devine puis essaie | Formule une hypothèse, la mesure, conclut |
| Optimise ce qui lui semble lent | Profile, puis optimise le goulot réel |
| Cherche la bonne solution | Cherche le bon compromis et sait l'expliquer |
| Livre une fonctionnalité | Livre un système exploitable (logs, métriques, rollback) |

## 2. Les dix lois à connaître par cœur

1. **Tout échoue, tout le temps.** Réseau, disque, horloge, dépendance, toi. Un design qui ne dit pas ce qui arrive en cas d'échec n'est pas un design.
2. **Les données survivent au code.** Le code se réécrit en une semaine ; un schéma mal conçu se traîne dix ans. Soigne le modèle de données avant tout.
3. **La complexité est l'ennemi.** Chaque abstraction, dépendance, service a un coût permanent. La solution la plus simple qui répond au besoin gagne.
4. **Tu ne peux pas améliorer ce que tu ne mesures pas.** Pas de mesure, pas d'opinion sur la performance.
5. **Les frontières coûtent cher.** Réseau, processus, équipe, transaction : chaque frontière traversée ajoute latence, échec partiel et incohérence.
6. **Rends les états invalides irreprésentables.** Types, contraintes de base, machines à états : le compilateur et la base défendent mieux que la discipline.
7. **Idempotence partout où il y a un retry.** Et il y a des retries partout.
8. **Explicite vaut mieux qu'implicite.** La magie économise cinq minutes aujourd'hui et coûte cinq heures au débogage.
9. **Loi de Conway.** L'architecture finit par ressembler à l'organisation qui la produit. On conçoit les deux ensemble.
10. **Loi de Hyrum.** Tout comportement observable de ton API sera utilisé par quelqu'un. Changer un détail « interne » peut casser un client.

## 3. La méthode de résolution de problème

Devant n'importe quel problème, dans cet ordre :

1. **Reformule.** Écris le problème en une phrase. Si tu n'y arrives pas, tu ne l'as pas compris.
2. **Délimite.** Entrées, sorties, contraintes, volumes (combien de requêtes/s, quelle taille de données, quelle latence acceptable).
3. **Cherche les invariants.** Qu'est-ce qui doit rester vrai quoi qu'il arrive ? (« le solde n'est jamais négatif », « une commande est payée au plus une fois »).
4. **Énumère les modes d'échec.** Timeout, doublon, ordre inversé, exécution concurrente, crash au milieu.
5. **Propose deux ou trois solutions**, pas une. Compare-les sur des critères nommés.
6. **Choisis, écris pourquoi** (un ADR de dix lignes suffit).
7. **Livre petit, observe, itère.**

### Calcul de coin de table

Un senior estime avant de construire. Ordres de grandeur à connaître :

| Opération | Temps approximatif |
|---|---|
| Accès cache L1 | ~1 ns |
| Accès mémoire principale | ~100 ns |
| Lecture SSD aléatoire | ~100 µs |
| Aller-retour même datacenter | ~0,5 ms |
| Requête SQL indexée simple | ~1 ms |
| Aller-retour intercontinental | ~150 ms |

- 1 jour ≈ 86 400 s ≈ 10⁵ s. Un million de requêtes par jour ≈ 12 req/s en moyenne.
- Pic ≈ 3 à 10 fois la moyenne.
- 99,9 % de disponibilité = 43 minutes d'arrêt par mois. 99,99 % = 4 minutes.

## 4. La méthode de débogage

Le débogage est une démarche scientifique, pas une loterie.

1. **Reproduis.** Sans reproduction, tu ne sauras jamais si c'est corrigé.
2. **Lis le message d'erreur en entier**, y compris la stack trace, y compris la cause chaînée.
3. **Réduis.** Coupe le problème en deux (bissection : `git bisect`, commenter la moitié, isoler une requête).
4. **Une hypothèse à la fois**, une modification à la fois.
5. **Vérifie tes certitudes.** Le bug est presque toujours dans ce que tu « sais » être correct.
6. **Corrige la cause, pas le symptôme**, puis écris le test qui aurait attrapé le bug.
7. **Note ce que tu as appris.** Tiens un journal de bugs ; c'est ton vrai capital d'expérience.

## 5. Apprendre vite et durablement

- **Un niveau en dessous.** Tu utilises Express ? Lis `http` de Node. Tu utilises un ORM ? Lis le SQL généré. Tu utilises Redis ? Écris un mini Redis.
- **Construire bat lire.** Chaque chapitre de cette bible a des exercices. Lire sans faire donne l'illusion de savoir.
- **Lis du code de production.** Trente minutes par jour dans une codebase reconnue (voir chapitre 14) valent plus qu'un tutoriel.
- **Technique de Feynman.** Explique le concept à voix haute ou par écrit, simplement. Là où tu bloques, tu ne sais pas.
- **Répétition espacée.** Reviens sur les questions d'auto-évaluation à J+1, J+7, J+30.
- **Écris.** Design docs, post-mortems, notes. Écrire clairement, c'est penser clairement.
- **Fais-toi relire** par meilleur que toi et relis le code des autres.

## 6. Les compromis récurrents

Il n'y a presque jamais de bonne réponse, seulement des compromis. Les plus fréquents :

| Tension | Question à se poser |
|---|---|
| Cohérence ↔ disponibilité | Que préfère le métier : refuser l'opération ou risquer une donnée périmée ? |
| Latence ↔ débit | Optimise-t-on la requête individuelle ou le volume total ? |
| Lecture ↔ écriture | Un index accélère les lectures et ralentit les écritures. Quel est le ratio ? |
| Simplicité ↔ flexibilité | Ce besoin de flexibilité est-il réel ou imaginé ? |
| Construire ↔ acheter | Est-ce notre cœur de métier ? |
| Maintenant ↔ plus tard | Quel est le coût de revenir sur cette décision ? |

**Décisions réversibles : va vite. Décisions irréversibles (schéma public, choix de base, contrat d'API) : ralentis.**

## 7. Auto-évaluation

- Explique la différence entre latence moyenne, p50, p95 et p99, et pourquoi la moyenne ment.
- Donne trois façons dont un appel HTTP à un service tiers peut échouer, et ce que ton code fait dans chaque cas.
- Estime la taille de stockage de 100 millions de lignes de 200 octets, index compris.
- Raconte le dernier bug difficile que tu as résolu : hypothèse, mesure, cause racine, prévention.
- Cite une décision technique que tu regrettes et ce que tu ferais différemment.
