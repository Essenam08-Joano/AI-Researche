# Self-Consistency Prompting

## 1. Définition
Self-Consistency consiste à demander à l'IA de résoudre le même problème plusieurs fois (généralement 3 à 5 fois) en utilisant le Chain of Thought (CoT), puis à **prendre la réponse la plus fréquente** comme résultat final. L'idée est que, pour un problème de raisonnement, la réponse correcte émerge statistiquement plus souvent que les erreurs hallucinées.

## 2. Origine
- **Auteur(s) :** Xuezhi Wang, Jason Wei, Dale Schuurmans, et al. (Google Research).
- **Contexte :** CoT améliore le raisonnement, mais il arrive que l'IA fasse une erreur de calcul ou de logique. En répétant l'opération et en votant, la fiabilité explose (jusqu'à +20% sur des benchmarks mathématiques).
- **Source :** *Wang, X., et al. (2022). Self-Consistency Improves Chain of Thought Reasoning in Language Models. ICLR 2023.*

## 3. Principe de fonctionnement
1. L'utilisateur pose un problème de raisonnement avec une instruction CoT.
2. L'utilisateur exécute le prompt **3 à 5 fois** (avec un paramètre de température > 0 pour avoir des variations).
3. L'utilisateur collecte toutes les réponses finales.
4. L'utilisateur sélectionne la réponse la plus fréquente (vote majoritaire).
5. Si la réponse n'est pas une valeur unique, on prend la réponse qui revient le plus souvent parmi les cheminements.

## 4. Structure type
`{Problème} + {CoT Instruction ("Step by step")} + {Exécuter plusieurs fois}`

## 5. Cas d'utilisation
- **Analyse** (analyse de données financières complexes où un calcul erroné serait coûteux) ;
- **Programmation** (vérification d'algorithme en comparant plusieurs résolutions) ;
- **Recherche** (validation de résultats scientifiques par recoupement).

## 6. Exemple complet
**Prompt (exécuté 3 fois) :**
> "Un projet HashCode dure 120 jours. Il est retardé de 15%, puis de 10% supplémentaires. Calcule la durée finale du projet. Raisonne étape par étape."

**Résultat des 3 exécutions :**
- Exécution 1 : *120 × 1.15 × 1.10 = 151.8 jours*
- Exécution 2 : *120 × 1.15 × 1.10 = 151.8 jours*
- Exécution 3 : *120 × 1.25 = 150 jours* (erreur de calcul sur le second pourcentage)

**Vote majoritaire :** 151.8 jours (2 voix contre 1) → Résultat retenu.

## 7. Forces
- Très fiable sur les tâches de raisonnement numérique et logique.
- Simple à mettre en œuvre (pas de nouvelle architecture, juste une répétition).
- Réduit les hallucinations de type "faute de calcul".

## 8. Limites
- Multiplie le coût en tokens par le nombre d'exécutions (x3 à x5).
- Ne fonctionne que si le modèle est capable de raisonner (nécessite un modèle de taille suffisante).
- Ne s'applique pas aux tâches créatives (où la "bonne" réponse est subjective).

## 9. Niveau recommandé
**Avancé**

## 10. Score HashCode
- Simplicité : 4/5 (Facile à comprendre, mais demande de l'outillage pour automatiser)
- Polyvalence : 4/5 (Top pour le raisonnement, inutile pour la création)
- Performance : 5/5 (Très haute fiabilité)
- Facilité d'apprentissage : 4/5
- **Note globale : 17/20**

## 11. Exercice suggéré
Exécute 3 fois le même problème de calcul avec une instruction CoT. Collecte les réponses et applique le vote majoritaire. Compare avec un seul passage.

## Sources
- Wang, X., Wei, J., Schuurmans, D., et al. (2022). *Self-Consistency Improves Chain of Thought Reasoning in Language Models*. ICLR 2023.
- Documentation OpenAI sur les paramètres de température et d'échantillonnage.