# Tree of Thoughts (ToT)

## 1. Définition
Tree of Thoughts (ToT) généralise le Chain of Thought en explorant **plusieurs chemins de raisonnement simultanément**, comme les branches d'un arbre. Pour chaque étape, l'IA génère plusieurs "pensées" candidates, évalue lesquelles sont les plus prometteuses, et explore les branches retenues. C'est une approche "recherche arborescente" pour la résolution de problèmes complexes.

## 2. Origine
- **Auteur(s) :** Shunyu Yao, Dian Yu, Jeffrey Zhao, et al. (Princeton & Google Research - même équipe que ReAct).
- **Contexte :** CoT échoue quand un seul chemin de raisonnement mène à une impasse. ToT permet de "revenir en arrière" et d'essayer d'autres approches, comme un humain qui explore plusieurs hypothèses.
- **Source :** *Yao, S., et al. (2023). Tree of Thoughts: Deliberate Problem Solving with Large Language Models. arXiv.*

## 3. Principe de fonctionnement
1. **Décomposition** : Le problème est découpé en étapes.
2. **Génération de candidats** : Pour chaque étape, l'IA génère plusieurs pensées possibles (ex: 3 à 5).
3. **Évaluation** : L'IA évalue chaque pensée (score de pertinence, probabilité de succès).
4. **Exploration** : L'IA explore les branches les mieux notées, et répète le processus jusqu'à la solution.
5. **Backtracking** : Si une branche échoue, l'IA revient en arrière et explore une autre.

## 4. Structure type
`{Problème complexe} + {Décomposition en étapes} + {Consigne : "Génère plusieurs options pour chaque étape et évalue-les"}`

## 5. Cas d'utilisation
- **Recherche** (exploration de multiples hypothèses scientifiques) ;
- **Programmation** (recherche de la meilleure architecture logicielle parmi plusieurs options) ;
- **Cybersécurité** (exploration de différents scénarios d'attaque et de défense).

## 6. Exemple complet
**Prompt :**
> "Nous devons concevoir une stratégie de réduction des coûts pour HashCode. Décompose le problème en 3 étapes : (1) Audit des dépenses, (2) Identification des postes à réduire, (3) Plan d'action.
> 
> Pour chaque étape, génère 3 options différentes, évalue-les (score de 1 à 5) et explore seulement les 2 meilleures pour l'étape suivante. Si une piste mène à une impasse, reviens en arrière."

**Réponse (simplifiée) :**
> *Étape 1 - Audit : Option A (Audit manuel - score 3), Option B (Audit automatisé - score 5), Option C (Audit externe - score 4). Je retiens B et C.*
> *Étape 2 - Identification : Pour B → ... / Pour C → ...*
> *[... exploration arborescente ...]*
> *Solution finale : Automatisation + externalisation partielle.*

## 7. Forces
- Explore un espace de solution bien plus vaste que CoT.
- Permet de "revenir en arrière" et d'éviter les impasses.
- Idéal pour les problèmes ouverts et stratégiques.

## 8. Limites
- Extrêmement consommateur en tokens (10x plus que CoT).
- Complexe à mettre en œuvre manuellement (nécessite souvent un framework type LangChain).
- L'évaluation des branches est subjective et dépend du modèle.
- Réservé aux experts ou aux tâches de très haute importance.

## 9. Niveau recommandé
**Expert**

## 10. Score HashCode
- Simplicité : **1/5** (Très complexe à orchestrer)
- Polyvalence : **4/5** (Uniquement pour les problèmes stratégiques)
- Performance : **5/5** (La meilleure pour les problèmes ouverts)
- Facilité d'apprentissage : **1/5** (Nécessite une formation spécifique)
- **Note globale : 11/20**

## 11. Exercice suggéré
Prends une décision stratégique (ex : choix d'une architecture technique). Génére 3 branches de solution, évalue-les (score 1-5), explore les 2 meilleures.

## Sources
- Yao, S., Yu, D., Zhao, J., et al. (2023). *Tree of Thoughts: Deliberate Problem Solving with Large Language Models*. arXiv:2305.10601.
- Documentation sur les frameworks de recherche arborescente.