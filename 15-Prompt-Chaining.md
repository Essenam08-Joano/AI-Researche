# Prompt Chaining

## 1. Définition
Le Prompt Chaining consiste à décomposer une tâche complexe en une **séquence de sous-tâches**, où le résultat de chaque prompt sert d'entrée pour le suivant. Au lieu de demander une réponse finale en une seule fois, on guide l'IA pas à pas, en contrôlant et en validant chaque étape intermédiaire.

## 2. Origine
- **Auteur(s) :** Popularisé par la communauté des ingénieurs en IA et formalisé dans les travaux sur les agents (LangChain, Microsoft).
- **Contexte :** Les modèles ont une fenêtre de contexte limitée et peinent à résoudre des problèmes multi-étapes en un seul prompt. Le chaining permet de "diviser pour régner".
- **Source :** Documentation LangChain sur les *Chains* ; articles de blog sur les workflows d'IA.

## 3. Principe de fonctionnement
1. **Décomposition** : L'utilisateur identifie les étapes logiques du problème.
2. **Prompt 1** : L'IA réalise la première sous-tâche.
3. **Extraction** : L'utilisateur (ou un script) extrait l'information utile de la réponse.
4. **Prompt 2** : L'utilisateur injecte ce résultat dans un nouveau prompt pour l'étape suivante.
5. **Itération** : On répète jusqu'à la résolution complète.
6. **Synthèse** : Optionnellement, un dernier prompt synthétise toutes les étapes.

## 4. Structure type
`Prompt 1 : {Sous-tâche 1}` → `Prompt 2 : {Contexte de la réponse 1} + {Sous-tâche 2}` → `...`

## 5. Cas d'utilisation
- **Recherche** (rechercher des documents, puis les résumer, puis en extraire des conclusions) ;
- **Programmation** (générer une architecture, puis écrire le code, puis le déboguer) ;
- **Analyse** (nettoyer des données brutes, puis les analyser, puis produire un rapport).

## 6. Exemple complet
**Prompt 1 :**
> "Liste les 5 principaux problèmes de l'interface JoinHashCode relevés dans les logs du mois dernier."

**Réponse 1 :** [5 problèmes listés]

**Prompt 2 :**
> "Voici les 5 problèmes : [copier/coller réponse 1]. Classe-les par criticité (Bloquant / Majeur / Mineur) et propose une solution pour les 2 plus critiques."

**Réponse 2 :** [Classement + solutions]

## 7. Forces
- Permet de résoudre des tâches bien au-delà de la fenêtre de contexte unique.
- Chaque étape est vérifiable et corrigeable indépendamment.
- Idéal pour les workflows automatisés (scripts, agents).
- Réduit les hallucinations car on valide à chaque étape.

## 8. Limites
- Nécessite une intervention humaine ou un script pour faire la liaison entre les prompts.
- Plus long à mettre en place qu'un prompt unique.
- Si une étape échoue, toutes les suivantes sont faussées (effet domino).

## 9. Niveau recommandé
**Intermédiaire**

## 10. Score HashCode
- Simplicité : 3/5 (Concept simple, mais mise en œuvre manuelle)
- Polyvalence : 5/5 (S'applique à toutes les tâches complexes)
- Performance : 5/5 (Excellente pour les gros projets)
- Facilité d'apprentissage : 4/5
- **Note globale : 17/20**

## 11. Exercice suggéré
Décompose une tâche complexe (ex : analyser un rapport et rédiger un résumé) en 3 prompts chaînés. Exécute-les séquentiellement en injectant chaque réponse dans le prompt suivant.

## Sources
- Documentation LangChain – *Prompt Chaining*.
- Articles sur les workflows d'IA générative multi-étapes.