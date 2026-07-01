# Introduction au Prompt Engineering

## Qu'est-ce que le Prompt Engineering ?

Le Prompt Engineering est l'art et la science de concevoir des instructions (appelées *prompts*) pour guider un modèle d'Intelligence Artificielle générative (comme ChatGPT, Claude ou Gemini) vers la production d'un résultat précis et utile. 
Ce n'est pas de la programmation traditionnelle, mais une forme de "programmation en langage naturel" où la clarté, le contexte et la structure sont les clés de la réussite.


## Pourquoi cette compétence est-elle essentielle ?
Contrairement à une idée reçue, l'IA n'est pas un oracle. Sa performance dépend à 80 % de la qualité de la consigne.
- **Gain de temps** : Un bon prompt évite 5 itérations de correction.
- **Précision** : Elle transforme un résultat "générique" en une réponse "exploitable immédiatement" (comme vu dans la formation HashCode).
- **Économie** : Moins de tokens gaspillés = moins de coûts et de latence.


## L'évolution des modèles d'IA
Les modèles ont radicalement changé ces dernières années :
- **GPT-3 (2020)** : Fonctionnait principalement en complétion de texte. Il fallait beaucoup d'exemples (Few-Shot).

- **GPT-3.5 / Claude (2022-2023)** : Compréhension fine des instructions. Naissance du "Zero-Shot" efficace.

- **GPT-4 / Claude 3 / Gemini (2024+)** : Modèles de raisonnement. Ils "réfléchissent" avant de répondre (d'où l'importance du Chain-of-Thought).

- **Modèles o1 / DeepSeek R1 (2025+)** : Spécialisés dans le raisonnement long, où le Prompt Engineering devient un dialogue itératif.


## Bonnes pratiques générales (Avant de commencer)
Avant d'attaquer les 20 méthodologies, voici les 5 règles d'or de HashCode :

1. **Sois clair et direct** : Évite les tournures ambiguës.

2. **Donne du contexte** : L'IA ne lit pas dans tes pensées (règle CRAFT vue en formation).

3. **Itère** : Le premier prompt est rarement le bon. Enchaîne les échanges.

4. **Contraint le format** : Si tu veux du JSON, demande du JSON. Si tu veux 3 paragraphes, exige-les.

5. **Vérifie toujours** : L'IA hallucine. Relis, recoupe, source.