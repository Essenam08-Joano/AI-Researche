# ReAct (Reasoning + Acting)

## 1. Définition
ReAct est un paradigme de prompt qui alterne **raisonnement** (Reasoning) et **action** (Acting). L'IA ne se contente pas de réfléchir dans sa tête : elle génère des pensées, exécute des actions (ex: appeler une API, chercher dans une base de connaissances, calculer), observe le résultat de l'action, puis itère. C'est le fondement des agents IA autonomes.

## 2. Origine
- **Auteur(s) :** Shunyu Yao, Jeffrey Zhao, Dian Yu, et al. (Princeton University & Google Research).
- **Contexte :** Les modèles de langage échouaient sur les tâches nécessitant des interactions avec le monde extérieur (recherche web, calculs). ReAct leur donne la capacité d'"agir" et d'"observer" comme un humain le ferait.
- **Source :** *Yao, S., et al. (2022). ReAct: Synergizing Reasoning and Acting in Language Models. ICLR 2023.*

## 3. Principe de fonctionnement
1. **Pensée (Thought)** : L'IA réfléchit à l'étape suivante.
2. **Action (Act)** : L'IA exécute une action (recherche, calcul, requête API).
3. **Observation (Obs)** : L'IA reçoit le résultat de l'action.
4. **Boucle** : L'IA répète Pensée → Action → Observation jusqu'à obtenir la réponse finale.

## 4. Structure type
`{Instruction} + {Format attendu : Thought/Action/Observation} + {Outils disponibles}`

## 5. Cas d'utilisation
- **Recherche** (rechercher des informations actualisées sur le web, les synthétiser) ;
- **Programmation** (un agent qui exécute du code, observe l'erreur, et corrige) ;
- **Analyse** (un agent qui interroge une base de données SQL, observe les résultats, et affine sa requête).

## 6. Exemple complet
**Prompt :**
> "Tu es un agent de recherche HashCode. Tu as accès à une base de connaissances interne.
> Réponds à la question suivante : 'Quelle est la méthode de prompt la plus utilisée chez HashCode en 2026 ?'
> 
> Pour chaque étape, utilise le format suivant :
> **Pensée :** [ton raisonnement]
> **Action :** [recherche dans la base]
> **Observation :** [résultat de la recherche]
> 
> Continue jusqu'à avoir la réponse finale."

**Réponse simulée de l'IA :**
> *Pensée : Je dois chercher dans la base interne.*
> *Action : Recherche "méthode prompt HashCode 2026".*
> *Observation : Le document de formation mentionne CRAFT comme la méthode officielle.*
> *Pensée : CRAFT est donc la réponse. Je vérifie s'il y a d'autres mentions.*
> *Action : Recherche "CRAFT vs CRISPE chez HashCode".*
> *Observation : Le rapport interne indique que CRAFT est adopté par 80% des équipes.*
> *Réponse finale : CRAFT.*

## 7. Forces
- Permet à l'IA d'interagir avec le monde réel (internet, fichiers, bases de données).
- Très transparent : on voit chaque étape du raisonnement.
- Fondation des **agents IA autonomes** modernes.

## 8. Limites
- Complexe à mettre en œuvre (nécessite des outils connectés).
- Peut entrer dans des boucles infinies si mal cadré.
- Consommation de tokens très élevée.
- Dépend de la qualité des outils fournis.

## 9. Niveau recommandé
**Avancé**

## 10. Score HashCode
- Simplicité : **2/5** (Nécessite de maîtriser l'outillage)
- Polyvalence : **5/5** (Applicable à presque tout, avec les bons outils)
- Performance : **5/5** (La plus performante pour les tâches complexes)
- Facilité d'apprentissage : **2/5** (Courbe d'apprentissage raide)
- **Note globale : 14/20**

## 11. Exercice suggéré
Simule un cycle complet Pensée → Action → Observation pour une question de recherche. Si tu as accès à un outil (API, recherche web), exécute-le réellement.

## Sources
- Yao, S., Zhao, J., Yu, D., et al. (2022). *ReAct: Synergizing Reasoning and Acting in Language Models*. ICLR 2023.
- Documentation LangChain sur les agents ReAct.