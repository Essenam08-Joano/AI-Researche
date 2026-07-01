# Glossaire des termes techniques

## B
- **Brainstorming** : Génération rapide et non filtrée d'idées créatives par l'IA.

## C
- **Contexte (fenêtre de contexte)** : Quantité maximale de texte (en tokens) qu'un modèle peut traiter en une seule fois. Ex : GPT-4 = 8k à 128k tokens, Claude = 200k tokens.

## F
- **Fenêtre de contexte** → voir *Contexte*

## H
- **Hallucination** : Phénomène où l'IA génère des informations fausses, inventées ou non factuelles, avec une apparence de crédibilité. Cause principale : manque de connaissances spécifiques ou pression de produire une réponse cohérente.

## M
- **Modèle de langage (LLM)** : IA entraînée sur d'immenses corpus de textes pour comprendre et générer du langage naturel. Ex : GPT-4, Claude, Gemini.

## R
- **RAG (Retrieval-Augmented Generation)** : Technique qui consiste à injecter des documents externes pertinents dans le contexte du modèle avant de lui poser une question, pour améliorer la précision et réduire les hallucinations.

## S
- **System Prompt** : Instruction placée en début de contexte (souvent invisible pour l'utilisateur final) qui définit le comportement général, le rôle et les règles du modèle.

## T
- **Température** : Paramètre qui contrôle la créativité du modèle. Plus basse (0.0) = réponse déterministe et reproductible. Plus haute (1.0+) = réponse variée et créative.
- **Token** : Unité de base du texte pour un LLM. ~1 token ≈ 0.75 mot en anglais, ~1 token ≈ 0.5 mot en français. Toutes les entrées et sorties sont mesurées en tokens.
- **Top-p (nucleus sampling)** : Paramètre qui limite la sélection des mots suivants aux options dont la probabilité cumulée atteint le seuil p. Alternative à la température.

## Z
- **Zero-Shot / Few-Shot / One-Shot** : Méthodes de prompt engineering qui se distinguent par le nombre d'exemples fournis au modèle (0, plusieurs ou 1 seul).
