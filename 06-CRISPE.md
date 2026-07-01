# CRISPE Prompting

## 1. Définition
CRISPE est un framework structuré en 6 composantes qui guide l'IA vers une réponse précise en définissant non seulement la tâche, mais aussi le rôle, le contexte, la personnalité et les paramètres de sortie. C'est un des cadres les plus complets pour les prompts complexes.

## 2. Origine
- **Auteur(s) :** Popularisé par Matt Nigh (entrepreneur et consultant en IA).
- **Contexte :** Créé pour améliorer la fiabilité des réponses d'IA dans les environnements professionnels exigeants (business, conseil).
- **Source :** Blog et publications de Matt Nigh sur les "Advanced Prompt Frameworks".

## 3. Principe de fonctionnement
1. **C**ontext : Plante le décor (le sujet, l'environnement).
2. **R**ole : Attribue un rôle spécifique à l'IA.
3. **I**nsight : Donne des informations de fond ou des données brutes à intégrer.
4. **S**tatement : Décrit clairement la tâche à accomplir.
5. **P**arameters : Fixe les règles de format, de longueur et de style.
6. **E**xperiment : Demande à l'IA de tester plusieurs approches ou de fournir des alternatives.

## 4. Structure type
`{Context} + {Role} + {Insight} + {Statement} + {Parameters} + {Experiment}`

## 5. Cas d'utilisation
- **Rédaction** (rédaction de rapports annuels complexes) ;
- **Marketing** (création de stratégies de contenu avec plusieurs variantes) ;
- **Analyse** (étude de données financières avec contraintes de format strictes).

## 6. Exemple complet
**Prompt :**
> **Contexte :** HashCode est une entreprise de QA et de développement qui forme ses collaborateurs à l'IA.
> **Rôle :** Agis en tant qu'expert en pédagogie numérique.
> **Insight :** Nos équipes sont mixtes (développeurs juniors et seniors QA).
> **Statement :** Propose un plan de formation de 3 jours sur le Prompt Engineering.
> **Parameters :** Format en tableau, durée de 3 jours, 7 heures par jour.
> **Experiment :** Propose 3 versions différentes (intensif, modulaire, mixte).

## 7. Forces
- Extrêmement complet et couvre tous les angles.
- Idéal pour les tâches nécessitant une grande précision.
- La partie "Experiment" force l'IA à sortir des sentiers battus.

## 8. Limites
- Très long à rédiger (consommation de tokens élevée).
- Trop lourd pour des tâches simples (effet de sur-engineering).
- Si un champ est mal renseigné, tout le prompt est faussé.

## 9. Niveau recommandé
**Avancé**

## 10. Score HashCode
- Simplicité : **2/5** (6 composantes à gérer)
- Polyvalence : **5/5** (Adaptable à tout)
- Performance : **5/5** (Excellente précision)
- Facilité d'apprentissage : **3/5** (Demande de la pratique)
- **Note globale : 15/20**

## 11. Exercice suggéré
Rédige un prompt CRISPE complet pour concevoir un plan de formation de 2 jours sur un sujet de ton choix. Utilise les 6 composantes.

## Sources
- Nigh, M. (2023). *Advanced Prompt Engineering Frameworks.*
- Communauté OpenAI sur les framework structurés.