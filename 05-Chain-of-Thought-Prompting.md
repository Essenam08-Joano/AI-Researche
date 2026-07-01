# Chain of Thought (CoT) Prompting

## 1. Définition
Le Chain of Thought (Chaîne de Raisonnement) invite l'IA à **décomposer son raisonnement étape par étape** avant de donner la réponse finale. Au lieu de sortir directement le résultat, elle écrit son "brouillon" logique, ce qui améliore drastiquement les performances en mathématiques, logique et prise de décision.

## 2. Origine
- **Auteur(s) :** Jason Wei, Xuezhi Wang, et al. (Google Research).
- **Contexte :** Les modèles échouaient sur les problèmes à plusieurs étapes. En 2022, cette méthode a fait un bond de 30% de performance sur les benchmarks de raisonnement.
- **Source :** *Wei, J., et al. (2022). Chain-of-Thought Prompting Elicits Reasoning in Large Language Models. NeurIPS.*

## 3. Principe de fonctionnement
1. L'utilisateur pose un problème complexe.
2. L'utilisateur ajoute l'injonction magique : *"Prenons une profonde respiration et raisonnons étape par étape"* ou *"Décompose ton raisonnement"*.
3. L'IA génère une séquence d'inférences intermédiaires menant à la conclusion.
4. L'utilisateur peut lire le raisonnement et détecter d'éventuelles erreurs logiques.

## 4. Structure type
`{Problème complexe} + {Instruction de raisonnement : "Step-by-step"}`

```mermaid
graph LR
    A[Problème complexe] --> B[Étape 1]
    B --> C[Étape 2]
    C --> D[Étape 3]
    D --> E[Réponse finale]
    style A fill:#f9f,stroke:#333,stroke-width:2px
    style E fill:#9f9,stroke:#333,stroke-width:2px
```

## 5. Cas d'utilisation
- Résolution de problèmes mathématiques (calculs).
- Logique juridique ou contractuelle.
- Débogage de code (trouver la faille logique).
- Planification de projet.
- Analyse de risques (comme l'Agent Security HashCode).

## 6. Exemple complet
**Prompt :**
> "Un client achète 3 licences HashCode à 150€ chacune. Il bénéficie d'une réduction de 10% sur le total. Il paie avec un bon de réduction de 20€. Quel est le montant final payé ?
> 
> Prenons le temps de raisonner étape par étape."

**Réponse de l'IA (extrait) :** 
> *Étape 1 : 3 licences × 150€ = 450€.* 
> *Étape 2 : 10% de 450€ = 45€. Total après réduc = 450 - 45 = 405€.* 
> *Étape 3 : 405 - 20 (bon) = 385€.* 
> *Réponse finale : 385€.*

## 7. Forces
- Rend le processus de l'IA transparent et vérifiable.
- Permet de repérer où l'IA s'est trompée (on corrige l'étape).
- Excellente performance sur les tâches de "raisonnement fort".

## 8. Limites
- L'IA peut "halluciner" ses étapes (produire un raisonnement faux mais bien écrit).
- Consomme plus de tokens (réponse longue).
- Ne fonctionne pas sur les modèles trop petits (ils ne savent pas raisonner).

## 9. Niveau recommandé
**Intermédiaire** (Nécessite de savoir analyser le raisonnement produit).

## 10. Score HashCode
- Simplicité : **4/5** (Facile à ajouter, dur à maîtriser)
- Polyvalence : **5/5** (Tout problème logique)
- Performance : **5/5** (Top performance)
- Facilité d'apprentissage : **4/5**
- **Note globale : 18/20**

## 11. Exercice suggéré
Prends un problème à plusieurs étapes (ex : calcul d'un budget avec taxes et réductions) et demande à l'IA de raisonner étape par étape. Vérifie chaque étape.

## Sources
- *Wei, J., Wang, X., Schuurmans, D., et al. (2022). Chain-of-Thought Prompting Elicits Reasoning in Large Language Models. NeurIPS.*