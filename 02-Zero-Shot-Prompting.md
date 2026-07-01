# Zero-Shot Prompting

## 1. Définition
Zero-Shot Prompting consiste à donner une instruction directe à l'IA **sans lui fournir aucun exemple** dans le prompt. Le modèle doit s'appuyer uniquement sur sa connaissance pré-entraînée pour produire le résultat.

## 2. Origine
- **Auteur(s) :** Jason Wei et al. (bien que le terme soit popularisé par le papier *"Language Models are Few-Shot Learners"* - OpenAI, 2020).
- **Contexte :** Recherche académique démontrant que les grands modèles comprennent les tâches même sans exemples.
- **Source :** *Brown, T. et al. (2020). Language Models are Few-Shot Learners.*

## 3. Principe de fonctionnement
1. L'utilisateur rédige une consigne claire décrivant la tâche.
2. L'utilisateur précise le format de sortie attendu.
3. L'IA active ses connaissances internes pour répondre sans démonstration préalable.

## 4. Structure type
`{Instruction claire} + {Format de sortie}`

## 5. Cas d'utilisation
- **Rédaction** (traduction de textes, résumé de textes courts).
- **Analyse** (classification de sentiment, de sujets).
- **Marketing** (génération rapide d'idées, brainstorming).


## 6. Exemple complet
**Prompt :**
> "Traduis la phrase suivante en anglais professionnel : 'Nous devons livrer le rapport QA avant vendredi.'"

## 7. Forces
- Ultra-simple à rédiger.
- Rapide à exécuter.
- Consomme très peu de tokens.

## 8. Limites
- Échoue sur les tâches complexes ou spécifiques (ex: un format de données rare).
- Peut générer des réponses trop génériques ou hallucinées.
- Ne permet pas de guider le "style" de raisonnement de l'IA.

## 9. Niveau recommandé
**Débutant** (C'est la première porte d'entrée).

## 10. Score HashCode
- Simplicité : **5/5** (Aucune courbe d'apprentissage)
- Polyvalence : **4/5** (Marche pour 70% des tâches simples)
- Performance : **3/5** (Moyenne, dépend du modèle)
- Facilité d'apprentissage : **5/5** (On l'utilise tous sans le savoir)
- **Note globale : 17/20**

## 11. Exercice suggéré
Prends un paragraphe de ton choix et demande à l'IA de le traduire en 3 langues en un seul prompt Zero-Shot. Observe la qualité sans aucun exemple fourni.

## Sources
- *Brown, T. B., et al. (2020). Language Models are Few-Shot Learners. NeurIPS.*