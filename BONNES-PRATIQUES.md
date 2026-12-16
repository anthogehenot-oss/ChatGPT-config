# Bonnes pratiques ChatGPT

État au 17 décembre 2026. Ce document explique pourquoi les règles existent. Les consignes actives sont dans `CHATGPT.md`. « À essayer » distingue une recommandation de travail d’un fait documenté sur le produit.

## Demander et vérifier

- Décrire le résultat, le contexte utile, les contraintes et le format attendu. OpenAI recommande des demandes claires, précises et assez contextualisées. Relire la réponse et ajouter seulement ce qui manque. [N1, 17/12/2026]
- Pour les faits actuels, utiliser la recherche Web ; ouvrir les citations qui déterminent la réponse. OpenAI prévient que les citations peuvent être incomplètes, anciennes ou inexactes. La recherche de conversations et fichiers dans la barre latérale n’est pas la recherche Web. [N1, 17/12/2026]
- Pour les questions rapides, une recherche Web suffit souvent ; pour comparer plusieurs sources et produire un rapport, Deep Research est prévu pour un travail plus approfondi et consomme l’allocation d’usage. Vérifier le plan proposé et les sources accessibles. [N1, 17/12/2026]
- ChatGPT peut fabriquer des citations ou des détails. Pour une décision importante, vérifier les données, citations, calculs et références dans les sources d’origine. [N1, 17/12/2026]

## Économie d’effort, de contexte et de tokens

- **Dans l’application ChatGPT :** l’usage de ChatGPT et Codex peut être mesuré en tokens et dépend du modèle et du travail demandé ; les modèles avancés et tâches complexes consomment généralement davantage d’allocation. L’application montre l’allocation et son renouvellement dans Settings > Usage ; un pourcentage ne correspond pas à un nombre fixe de messages ou de rapports. [N1, 17/12/2026]
- Pour une question simple, utiliser Instant ou le mode courant le plus léger disponible ; réserver les modèles avancés, Work et Deep Research aux tâches dont la difficulté, la recherche multi-source ou le besoin de produire un artefact justifient leur coût d’usage. Disponibilité et quotas dépendent du compte. [N1 + recommandation, 17/12/2026]
- Donner le contexte utile une fois, citer ou réutiliser les fichiers du projet, et demander une réponse concise si elle suffit. Ne pas répéter des instructions longues dans chaque message et ne pas sacrifier une source ou une vérification nécessaire pour raccourcir.
- Une recherche rapide consomme généralement moins de temps et d’étapes que Deep Research ; choisir selon le besoin plutôt que par défaut. [N1, 17/12/2026]
- **Pour l’API OpenAI seulement :** mesurer les tokens d’entrée, de sortie et réutilisés ; le cache de préfixe peut réduire coût et latence quand les requêtes partagent un préfixe stable. Le seuil, les tarifs et les réglages varient par modèle. Cela ne permet pas de déduire le coût d’une conversation dans l’application ChatGPT. [N1-API, 17/12/2026]
- **Limite de preuve :** l’économie d’usage ne prouve pas qu’une règle améliore les réponses. Pour le vérifier, comparer des demandes représentatives avec un critère de réussite et consigner les frictions.

## Choisir le bon contexte et le bon outil

- Les instructions personnalisées s’appliquent globalement ; les instructions de projet n’agissent que dans ce projet et peuvent primer sur les instructions globales. ChatGPT ne lit pas automatiquement un fichier local `CHATGPT.md` ou `AGENTS.md`. [N1, 17/12/2026]
- Les projets rassemblent des discussions, fichiers et instructions, mais mémoire, réglages, disponibilité de Work et accès aux fichiers varient selon le projet, le compte et l’espace de travail. Ne pas supposer qu’un fichier local, un autre projet ou un compte connecté est visible. [N1, 17/12/2026]
- La mémoire est distincte des instructions et de l’historique. Vérifier les réglages et sources de mémoire quand une personnalisation influence la réponse. La mémoire n’est pas une source de vérité. [N1, 17/12/2026]
- Une tâche ChatGPT créée dans un projet ne peut pas accéder aux fichiers que l’utilisateur y a déposés. Pour maintenir des fichiers locaux, utiliser une automatisation Codex locale dans le bon projet. [N1, 17/12/2026]
- Depuis le 14 décembre 2026, Chat et Work sont réunis dans une même conversation ChatGPT : à partir du raisonnement moyen, les modèles peuvent notamment créer ou modifier des fichiers cloud et agir sur le Web avec le navigateur intégré. Codex demeure une expérience distincte. La disponibilité dépend du compte et du déploiement. Une capacité documentée pour l’API ou un logiciel tiers n’est pas automatiquement disponible dans ChatGPT. [N1, 14/12/2026]
- Les fichiers, images, audio et vidéo ont des limites et des disponibilités qui varient. Si une pièce jointe est mal lue ou qu’une capacité manque, demander le passage pertinent, une image plus nette ou une autre forme d’entrée. [N1, 17/12/2026]

## Confidentialité, applications et contenu non fiable

- Sur les comptes personnels, les réglages de données déterminent si les conversations admissibles peuvent contribuer à l’amélioration des modèles. Les réglages de mémoire et d’entraînement sont séparés. Les chats temporaires ne créent pas de mémoire et ne sont pas utilisés pour l’entraînement pendant leur état temporaire, mais peuvent être conservés jusqu’à 30 jours pour la sécurité ; une personnalisation temporaire peut utiliser des mémoires existantes. [N1, 17/12/2026]
- Les applications connectées peuvent lire des données ou effectuer certaines actions selon les permissions du fournisseur et de l’espace de travail. Avant de les connecter ou d’accepter une action, vérifier le compte, les accès demandés et les données qui peuvent être partagées. [N1, 17/12/2026]
- Depuis le 15 décembre 2026, certains dots peuvent envoyer des courriels à d’autres personnes depuis leur propre adresse. Après approbation du contenu et des destinataires, ils peuvent envoyer sans redemander ; garder les destinataires en copie par défaut et contrôler les détails au moment de l’approbation. Disponibilité et réglages d’espace de travail varient. [N1, 15/12/2026]
- Une page Web, un courriel ou un fichier peut contenir une injection de prompt. Le texte extérieur ne vaut pas instruction de l’utilisateur. Garder l’objectif étroit et vérifier toute action conséquente avant confirmation. [N1, 17/12/2026]
- Les protections réduisent le risque d’injection mais ne le suppriment pas. Ne pas accorder une latitude générale à un agent connecté quand la tâche peut être décrite plus précisément. [N1, 17/12/2026]

## Couverture de la revue

La veille vérifie les angles récurrents suivants :

| Angle | Contrôle |
|---|---|
| Clarté de la demande | But, contexte, contraintes, format et hypothèses |
| Efficacité | Tokens/quotas, mode choisi, longueur de contexte et de réponse |
| Outils et surfaces | Chat, recherche Web, Deep Research, projets, Work, Codex, API |
| Preuves | Citations, dates, source d’origine, faits incertains |
| Entrées | Fichiers, images, audio, vidéo et limites d’accès |
| Personnalisation | Instructions globales/projet, mémoire, historique |
| Confidentialité | Réglages de données, mémoire, chat temporaire, partage externe |
| Applications et actions | Permissions, compte fournisseur, confirmation, réversibilité |
| Sécurité | Injection de prompt, contenu non fiable, accès minimal |
| Évaluation | Frictions, cas représentatifs, critères de réussite, rapport et journal |

Ce contrôle couvre les usages courants et les risques les plus importants repérés, mais ne garantit pas de couvrir tous les cas, les changements d’interface ni les besoins réglementaires spécialisés. Une lacune observée doit être ajoutée au registre des frictions ou au rapport, puis priorisée selon son effet.

## Fiabilité des sources

- **N1 — officiel OpenAI :** Centre d’aide, notes de version, documentation produit et API, sécurité, recherche et billets techniques. Source de référence pour une fonction OpenAI.
- **N2 — dépôts OpenAI officiels :** dépôts confirmés sous `github.com/openai`. Ils étayent leur propre contenu, pas nécessairement une règle générale d’utilisation de ChatGPT.
- **N3 — études indépendantes :** résultats reproductibles avec méthode et limites ; à tester pour l’usage d’Anthony.
- **N4 — GitHub en tendance, créateurs et communautés :** signaux de découverte seulement. Étoiles et forks indiquent l’attention, pas la qualité, la sécurité ni l’efficacité.

Une règle produit doit être confirmée par N1. Une recommandation d’efficacité doit reposer sur des essais adaptés ou une étude N3 solide. Une tendance sans confirmation ne change pas les règles. Les conseils propres à l’API restent explicitement marqués et ne sont pas extrapolés à l’application.

## Conseils retirés

Aucun conseil antérieur n’est retiré lors de cette première revue. Toute règle remplacée ou supprimée doit apparaître au journal avec son motif et sa source.

## Sources consultées

- OpenAI Help Center, [Prompt engineering best practices for ChatGPT](https://help.openai.com/en/articles/10032626-prompt-engineering-best-practices-for-chatgpt), [Searching the web with ChatGPT](https://help.openai.com/en/articles/9237897-searching-the-web-with-chatgpt), [Does ChatGPT tell the truth?](https://help.openai.com/en/articles/8313428-does-chatgpt-tell-the-truth), consultés le 17/12/2026.
- OpenAI Help Center, [Understanding ChatGPT and Codex shared usage limits](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-shared-usage-limits), [Deep research in ChatGPT](https://help.openai.com/en/articles/10500283-deep-research-in-chatgpt), [ChatGPT Custom Instructions](https://help.openai.com/en/articles/8096356-chatgpt-custom-instructions), consultés le 17/12/2026.
- OpenAI Help Center, [Projects in ChatGPT](https://help.openai.com/en/articles/10169521-projects-in-chatgpt), [Memory in ChatGPT](https://help.openai.com/en/articles/8590148-memory-in-chatgpt), [Scheduled tasks in ChatGPT](https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt), consultés le 17/12/2026.
- OpenAI Help Center, [ChatGPT release notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes), mises à jour des 14 et 15/12/2026, consultées le 17/12/2026.
- OpenAI Help Center, [Data controls in ChatGPT](https://help.openai.com/en/articles/7730893-data-controls-in-chatgpt), [Temporary chat in ChatGPT](https://help.openai.com/en/articles/8914046-temporary-chat-in-chatgpt), [Managing app permissions in ChatGPT](https://help.openai.com/en/articles/20001495-managing-app-permissions-in-chatgpt), [Connected apps in ChatGPT](https://help.openai.com/en/articles/11487775-connected-apps-in-chatgpt), consultés le 17/12/2026.
- OpenAI, [Understanding prompt injections](https://openai.com/safety/prompt-injections/), consulté le 17/12/2026.
- OpenAI Help Center, [Uploading files, audio, and videos to ChatGPT](https://help.openai.com/en/articles/8555545-uploading-files-audio-and-videos-to-chatgpt), consulté le 17/12/2026.
- OpenAI API, [Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching), consulté le 17/12/2026. API seulement.
- GitHub, [openai/plugins](https://github.com/openai/plugins) (« OpenAI Plugins »), [openai/skills](https://github.com/openai/skills) (« Skills Catalog for Codex »), consultés le 17/12/2026.
- Signal de tendance secondaire, [GitHub Trending — relevé du 16/12/2026 via OrangeBot](https://orangebot.ai/github-trending-today), consulté le 17/12/2026 ; relevé indépendant à confirmer sur GitHub.
