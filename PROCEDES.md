# Procédés ChatGPT

## Veille hebdomadaire

Chaque lundi, la tâche locale de Codex examine les sources officielles OpenAI et les documents de ce dossier. Les tendances GitHub sont des pistes, non une autorité. La veille vérifie à la fois l’évolution du produit, les frictions d’usage et l’économie d’effort et de tokens.

### Ordre de travail

1. Lire `CHATGPT.md`, `BONNES-PRATIQUES.md`, `frictions.md`, les dernières entrées de `JOURNAL.md` et le rapport précédent.
2. Rechercher les changements officiels depuis la dernière veille : modèles et limites d’usage, Chat/Work/Codex, recherche Web et Deep Research, projets, instructions, mémoire, fichiers et multimodal, données personnelles, applications connectées, tâches planifiées et sécurité. Vérifier les sources d’origine et leur date.
3. Parcourir les dépôts GitHub en tendance liés à ChatGPT/OpenAI. Confirmer le propriétaire, le but, l’activité et la documentation du dépôt lui-même. Une hausse d’étoiles ne justifie jamais une règle ou une installation. Les conseils de communauté demeurent des pistes jusqu’à confirmation officielle ou essai fiable.
4. Séparer produit ChatGPT, API OpenAI, Codex et logiciels tiers. Ne pas appliquer au ChatGPT grand public les règles de cache, les métriques et les prix de tokens de l’API.
5. Examiner l’économie : nombre et longueur des consignes, contexte répété, mode ou outil choisi, recherches nécessaires, niveau de détail. Vérifier que la réduction ne retire pas une preuve, une réserve ou un contrôle utile. Les quotas de l’application ne sont pas un coût exact par message ; relever leur évolution depuis les pages officielles et suggérer de vérifier Settings > Usage avant les travaux lourds.
6. Examiner la couverture par la grille de `BONNES-PRATIQUES.md` : demande, efficacité, surface/outils, preuves, entrées fichiers et multimodales, personnalisation, confidentialité, applications/actions, sécurité et évaluation. Pour chaque lacune, noter son effet et la preuve.
7. Évaluer les règles d’efficacité avec le registre des frictions et des demandes représentatives. La popularité d’une règle, d’un modèle ou d’un dépôt n’est pas une mesure de résultat. En l’absence de preuves ou si le conseil dépend d’une préférence à valider, faire une proposition sans l’appliquer.
8. Mettre à jour uniquement `CHATGPT.md` et `BONNES-PRATIQUES.md` quand une source officielle claire ou un essai d’usage documenté justifie un changement. Si une fonction a disparu ou qu’une consigne est directement contredite, remplacer ou retirer la consigne et ajouter une entrée au `JOURNAL.md`.
9. Écrire `rapports/veille-AAAA-MM-JJ.md` avec les sources et dates, constats, changements exacts, raisons, limites, angles examinés et points non vérifiés. Si aucun changement ne s’impose, l’indiquer.

### Limites et contrôle

- La tâche ne lit ni ne modifie `claude-config`, les paramètres du compte, les tâches ChatGPT, les applications connectées ou les dossiers externes.
- Elle ne supprime aucun fichier ; seules des règles devenues obsolètes peuvent être retirées des fichiers actifs, avec trace au journal et dans le rapport.
- Ne clone, n’installe ni n’exécute aucun dépôt externe.
- Les fonctions, limites, quotas et réglages changent et varient selon le plan, l’application, la région et l’espace de travail. Quand la disponibilité compte, vérifier la page officielle et ne pas supposer que l’option est visible chez Anthony.
- Si une source est inaccessible, contradictoire ou ambiguë, ne pas modifier la règle correspondante ; expliquer la limite dans le rapport.
- Relire les deux premiers rapports et changements. Chaque résultat de tâche est à vérifier dans son historique : un horaire planifié ne prouve pas que le travail a abouti.

## Message de la tâche planifiée

« Chaque lundi à 9 h, dans le projet local ChatGPT-config, applique la veille de PROCEDES.md à ce dossier seulement. Lis CHATGPT.md, BONNES-PRATIQUES.md, frictions.md, JOURNAL.md et le rapport précédent. Vérifie les changements officiels OpenAI et les dépôts GitHub en tendance pertinents ; les tendances ne sont que des pistes. Vérifie les angles de couverture listés dans BONNES-PRATIQUES.md, dont l’économie d’usage et de tokens, les sources et les citations, la mémoire, les fichiers, la confidentialité, les applications, les permissions et les limites. Distingue ChatGPT, API, Codex et logiciels tiers. Ne clone, n’installe ni n’exécute aucun dépôt. Maintiens automatiquement uniquement CHATGPT.md et BONNES-PRATIQUES.md lorsqu’une preuve officielle claire ou un essai d’usage documenté justifie un changement ; date et source chaque ajout, consigne toute modification au JOURNAL.md, et écris un rapport détaillé dans rapports/veille-AAAA-MM-JJ.md. Pour toute preuve faible ou conclusion incertaine, ne modifie pas les règles : formule la proposition dans le rapport. Ne lis ni ne modifie aucun fichier hors de ChatGPT-config, en particulier claude-config. Continue chaque lundi jusqu’à ce qu’Anthony demande l’arrêt. »
