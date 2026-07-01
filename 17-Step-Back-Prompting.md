# Step-Back Prompting

## 1. Définition
Le Step-Back Prompting consiste à demander à l'IA de **prendre du recul** et de formuler un principe général ou une question abstraite avant de plonger dans les détails du problème spécifique. Cela permet au modèle d'activer ses connaissances générales sur le sujet, ce qui améliore la qualité du raisonnement sur le cas particulier.

## 2. Origine
- **Auteur(s) :** Huaixiu Steven Zheng, Swaroop Mishra, et al. (Google DeepMind).
- **Contexte :** Les modèles se focalisent trop sur les détails et oublient le contexte général. En forçant un "step-back", ils mobilisent leurs connaissances de haut niveau et évitent les erreurs de raisonnement.
- **Source :** *Zheng, H. S., et al. (2023). Take a Step Back: Evoking Reasoning via Abstraction in Large Language Models. arXiv:2310.06117.*

## 3. Principe de fonctionnement
1. **Abstraction** : L'utilisateur demande à l'IA de poser une question plus générale ou de définir un principe fondamental lié au problème.
2. **Raisonnement général** : L'IA répond à cette question abstraite.
3. **Application** : L'utilisateur injecte cette réponse générale dans le prompt original.
4. **Résolution** : L'IA résout le problème spécifique en s'appuyant sur le cadre général qu'elle vient d'établir.

## 4. Structure type
`{Étape 1 : "Définis le principe général de [domaine]"} + {Étape 2 : "Maintenant, applique ce principe à ce cas spécifique : [problème]"}`

## 5. Cas d'utilisation
- **Recherche** (définir d'abord les lois de la physique avant de résoudre un problème concret) ;
- **Programmation** (définir les principes d'architecture logicielle avant de coder une fonction) ;
- **Enseignement** (définir une règle grammaticale avant de corriger un texte).

## 6. Exemple complet
**Prompt 1 (Abstraction) :**
> "Quels sont les principes fondamentaux de l'UX design pour une application SaaS de QA ?"

**Réponse 1 :** [Principes : simplicité, feedback immédiat, hiérarchie visuelle...]

**Prompt 2 (Application) :**
> "En appliquant ces principes UX, analyse l'interface JoinHashCode et liste les 3 améliorations majeures à apporter."

**Réponse 2 :** [Analyse concrète basée sur les principes]

## 7. Forces
- Améliore la qualité du raisonnement en forçant la mobilisation des connaissances générales.
- Réduit les hallucinations sur les cas spécifiques.
- Particulièrement utile pour les problèmes nécessitant une expertise transversale.

## 8. Limites
- Nécessite deux prompts (ou une chaîne).
- La réponse abstraite peut être trop générique et ne pas aider le cas spécifique.
- Fonctionne mieux sur les modèles ayant déjà de bonnes connaissances générales.

## 9. Niveau recommandé
**Intermédiaire**

## 10. Score HashCode
- Simplicité : 4/5 (2 prompts enchaînés, simple à exécuter)
- Polyvalence : 5/5 (Applicable à presque tous les domaines)
- Performance : 4/5 (Très bon gain de pertinence)
- Facilité d'apprentissage : 4/5
- **Note globale : 17/20**

## 11. Exercice suggéré
Formule un principe général sur un sujet (ex : "quels sont les principes d'un bon code ?") puis applique-le à un cas concret (ex : "code cette fonction").

## Sources
- Zheng, H. S., Mishra, S., et al. (2023). *Take a Step Back: Evoking Reasoning via Abstraction in Large Language Models*. arXiv:2310.06117.