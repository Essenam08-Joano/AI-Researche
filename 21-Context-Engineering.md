# Context Engineering

## 1. Définition
Le Context Engineering est une approche holistique qui ne se limite pas au prompt lui-même, mais optimise **tout l'environnement** du modèle : le system prompt, les documents chargés (RAG), l'ordre des informations, la température, et même la personnalité du modèle. C'est l'art de préparer le "terrain de jeu" avant de poser la question.

## 2. Origine
- **Auteur(s) :** Formalisé par les équipes d'Anthropic (Claude) et popularisé par la communauté des ingénieurs RAG.
- **Contexte :** Avec des fenêtres de contexte de 1 million de tokens, on peut désormais injecter des centaines de pages. Mais l'ordre et la pertinence des informations influencent massivement la qualité de la réponse.
- **Source :** Documentation Anthropic sur les bonnes pratiques ; articles sur le RAG (Retrieval-Augmented Generation).

## 3. Principe de fonctionnement
1. **Définition du system prompt** : Poser les bases (rôle, règles, personnalité) dans le system prompt.
2. **Sélection des connaissances** : Choisir uniquement les documents les plus pertinents (RAG).
3. **Ordonnancement** : Placer les informations les plus importantes en début de contexte (primauté récencence).
4. **Nettoyage** : Supprimer les données inutiles, le bruit, les doublons.
5. **Paramétrage** : Ajuster la température, la top_p, et la longueur maximale de sortie.
6. **Formatage** : Structurer le contexte avec des balises claires (ex: `### DOCUMENT 1`).

## 4. Structure type
`{System Prompt} + {Contexte documentaire structuré} + {Question/Instruction}`

## 5. Cas d'utilisation
- **Programmation** (injecter une base de code entière dans le contexte avant de demander un debug) ;
- **Analyse** (fournir un corpus de 100 rapports avant de demander une synthèse) ;
- **Recherche** (charger des articles académiques dans le contexte avant de poser une question de recherche).

## 6. Exemple complet
**System Prompt :**
> "Tu es un assistant QA senior chez HashCode. Tu réponds uniquement en français. Tu es direct et pragmatique."

**Contexte (RAG) :** 
> [On injecte la documentation technique de JoinHashCode, les rapports de bugs des 3 derniers mois, et les logs d'erreur.]

**Prompt final :**
> "En t'appuyant uniquement sur les documents fournis, liste les 3 bugs les plus critiques non résolus."

## 7. Forces
- Maximise les capacités du modèle en lui donnant toute l'information nécessaire.
- Permet de traiter des volumes de données massifs (millions de tokens).
- Réduit drastiquement les hallucinations (l'IA s'appuie sur les documents fournis).

## 8. Limites
- Nécessite une infrastructure (RAG, vector DB, pipelines de données).
- L'ordre des documents et le formatage ont un impact énorme (difficile à maîtriser).
- Coûteux en tokens (plus on injecte de contexte, plus le coût augmente).

## 9. Niveau recommandé
**Avancé**

## 10. Score HashCode
- Simplicité : 2/5 (Infrastructure complexe)
- Polyvalence : 5/5 (S'applique à tout domaine)
- Performance : 5/5 (La plus performante sur les tâches avancées)
- Facilité d'apprentissage : 2/5
- **Note globale : 14/20**

## 11. Exercice suggéré
Conçois un system prompt + un contexte RAG (au moins 3 documents fictifs) pour une tâche d'analyse. Observe comment l'ordre des documents influence la réponse.

## Sources
- Anthropic Documentation – *Context Engineering Best Practices*.
- Articles sur le RAG (Retrieval-Augmented Generation) et les pipelines de données.