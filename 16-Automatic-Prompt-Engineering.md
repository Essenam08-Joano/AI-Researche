# Automatic Prompt Engineering (APE)

## 1. Définition
L'Automatic Prompt Engineering (APE) utilise un **modèle d'IA pour générer et optimiser automatiquement les prompts** destinés à un autre modèle. Au lieu de tâtonner manuellement, on demande à l'IA de proposer, tester et améliorer des prompts jusqu'à trouver celui qui donne les meilleurs résultats sur une tâche donnée.

## 2. Origine
- **Auteur(s) :** Yongchao Zhou, Andrei Ioan Muresanu, Ziwen Han, et al. (Université de Toronto et Vector Institute).
- **Contexte :** Le prompt engineering manuel est chronophage et dépend de l'intuition humaine. APE vise à automatiser cette optimisation, notamment pour les benchmarks de performance.
- **Source :** *Zhou, Y., et al. (2022). Large Language Models Are Human-Level Prompt Engineers. arXiv:2211.01910.*

## 3. Principe de fonctionnement
1. **Génération** : Un modèle "générateur" propose plusieurs prompts candidats pour une tâche donnée.
2. **Évaluation** : Un modèle "évaluateur" (ou le même modèle) teste chaque prompt sur des exemples de validation.
3. **Sélection** : Le prompt avec la meilleure performance est retenu.
4. **Itération** : On peut raffiner les meilleurs prompts en les mutant ou en les combinant.

## 4. Structure type
`{Tâche cible} + {Exemples d'entrée/sortie} + {Consigne : "Génère 10 prompts différents pour cette tâche"}`

## 5. Cas d'utilisation
- **Recherche** (optimiser des prompts pour des benchmarks scientifiques) ;
- **Marketing** (générer automatiquement des variantes de prompts pour la création de contenu) ;
- **Programmation** (trouver automatiquement le prompt qui génère le code le plus propre).

## 6. Exemple complet
**Prompt (pour le générateur) :**
> "Tu es un expert en prompt engineering. La tâche est : 'Classifier des emails en SPAM ou NON-SPAM'. Voici 5 exemples : [exemples]. 
> Génère 5 prompts différents pour cette tâche. Chaque prompt doit être une instruction claire adressée à un modèle de langage."

**Réponse du générateur :** [5 prompts candidats]

**Évaluation :** L'utilisateur (ou un script) teste les 5 prompts sur un jeu de données de validation. Le prompt ayant la meilleure précision est retenu.

## 7. Forces
- Fait gagner un temps considérable (pas de tâtonnement manuel).
- Peut découvrir des formulations auxquelles un humain n'aurait pas pensé.
- Idéal pour les cas d'usage où la performance est critique.

## 8. Limites
- Nécessite un jeu de données de validation pour évaluer les prompts.
- Coûteux en tokens (générer + évaluer plusieurs prompts).
- Le "meilleur prompt" peut être sur-optimisé pour le jeu de données et ne pas généraliser.

## 9. Niveau recommandé
**Avancé**

## 10. Score HashCode
- Simplicité : 2/5 (Concept avancé, mise en œuvre lourde)
- Polyvalence : 4/5 (Applicable à toute tâche évaluable)
- Performance : 5/5 (Optimisation maximale)
- Facilité d'apprentissage : 2/5
- **Note globale : 13/20**

## 11. Exercice suggéré
Demande à l'IA de générer 3 prompts différents pour une même tâche (ex : classification de texte). Évalue-les manuellement sur 5 exemples et garde le meilleur.

## Sources
- Zhou, Y., Muresanu, A. I., Han, Z., et al. (2022). *Large Language Models Are Human-Level Prompt Engineers*. arXiv:2211.01910.
- Documentation sur les techniques d'optimisation automatique.