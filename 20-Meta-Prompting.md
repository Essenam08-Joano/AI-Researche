# Meta Prompting

## 1. Définition
Le Meta Prompting consiste à donner à l'IA des instructions sur **comment créer d'autres prompts** ou sur **comment réfléchir à son propre processus de réflexion** (métacognition). Au lieu de résoudre un problème directement, on demande à l'IA de réfléchir à la *meilleure façon d'aborder* ce problème.

## 2. Origine
- **Auteur(s) :** Popularisé par la communauté OpenAI et les chercheurs en IA (pas de papier unique, mais concept central dans les travaux sur l'auto-amélioration).
- **Contexte :** Les modèles avancés (GPT-4, Claude 3) sont capables de réflexion de second ordre. Meta Prompting exploite cette capacité pour déléguer la stratégie de résolution à l'IA elle-même.
- **Source :** Documentation OpenAI sur les techniques avancées ; articles sur la métacognition en IA.

## 3. Principe de fonctionnement
1. **Instruction méta** : L'utilisateur demande à l'IA de définir une stratégie de résolution.
2. **Génération de la stratégie** : L'IA produit un plan ou une méthodologie (ex: "Je vais décomposer en 3 étapes :...").
3. **Exécution** : L'IA (ou l'utilisateur) exécute la stratégie générée.
4. **Auto-évaluation** : Optionnellement, l'IA évalue l'efficacité de sa propre stratégie.

## 4. Structure type
`"En tant qu'expert en résolution de problèmes, définis la meilleure stratégie pour résoudre ce problème : [problème]. Puis, applique-la."`

## 5. Cas d'utilisation
- **Programmation** (demander à l'IA de décider de l'architecture avant de coder) ;
- **Recherche** (demander à l'IA de définir un protocole de recherche avant de l'exécuter) ;
- **Enseignement** (demander à l'IA de concevoir un plan pédagogique avant de créer les exercices).

## 6. Exemple complet
**Prompt :**
> "Tu es un stratège en IA. Voici un problème : 'Optimiser le temps de réponse de notre chatbot interne HashCode'.
> 
> Ne réponds pas directement au problème. Commence par définir une méthodologie en 3 étapes pour aborder ce problème. Pour chaque étape, précise les indicateurs à surveiller. Ensuite, applique ta méthodologie."

**Réponse :**
> **Stratégie définie :**
> Étape 1 : Audit des prompts actuels (mesurer la latence moyenne).
> Étape 2 : Optimisation des prompts (réduction de la longueur, utilisation de Few-Shot).
> Étape 3 : Benchmarking (comparer les performances avant/après).
> 
> **[Application de la stratégie]** : Étape 1 - La latence moyenne est de...

## 7. Forces
- Fait de l'IA un véritable "assistant stratégique", pas juste un exécutant.
- Permet de résoudre des problèmes mal définis.
- Développe une approche systématique et reproductible.

## 8. Limites
- Nécessite un modèle très avancé (capable de métacognition).
- La stratégie générée peut être trop abstraite ou inapplicable.
- Double le temps de réponse (stratégie + exécution).

## 9. Niveau recommandé
**Expert**

## 10. Score HashCode
- Simplicité : 2/5 (Concept très abstrait)
- Polyvalence : 5/5 (Applicable à tout problème complexe)
- Performance : 5/5 (Résultats de haute qualité)
- Facilité d'apprentissage : 2/5
- **Note globale : 14/20**

## 11. Exercice suggéré
Demande à l'IA de définir d'abord une stratégie de résolution pour un problème complexe, puis de l'appliquer. Évalue si la stratégie choisie était adaptée.

## Sources
- Documentation OpenAI – *Advanced Prompting Techniques*.
- Articles sur la métacognition et les LLMs (2023-2024).