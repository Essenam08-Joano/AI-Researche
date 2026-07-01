# Bonus – HashCode Prompt Framework (HPF)

## Création originale HashCode – Version 1.0

Le **HashCode Prompt Framework (HPF)** est une méthodologie originale, conçue par l'équipe Founder Lab en s'inspirant des 20 méthodologies étudiées. Elle vise à combiner la **simplicité de CRAFT**, la **puissance de raisonnement de CoT**, et l'**exigence de vérification de Self-Consistency**, le tout en un seul prompt structuré.

---

## 1. Définition
HPF est un framework en 6 couches qui guide l'IA depuis la définition du problème jusqu'à l'auto-vérification de la réponse, en passant par le raisonnement explicite et la gestion des contraintes.

---

## 2. Structure HPF (6 couches)

| Couche | Signification | Question à se poser |
| :--- | :--- | :--- |
| **H**ierarchy | Priorité / Gravité | Quel est le niveau d'urgence ou d'importance ? |
| **A**udience | Public cible | À qui s'adresse cette réponse ? |
| **S**cope | Périmètre | Quelles sont les limites de la tâche ? |
| **H**euristics | Raisonnement | Quelles sont les étapes de raisonnement ? |
| **C**onstraints | Contraintes | Quelles sont les règles de format, de temps, de budget ? |
| **O**utput | Livrable | Quel est le format exact attendu ? |
| **D**ecision | Décision | Quelle est la réponse finale ? |
| **E**valuation | Auto-vérification | Comment l'IA valide-t-elle sa propre réponse ? |

*(Note : L'acronyme HPF correspond aux 8 couches : Hierarchy, Audience, Scope, Heuristics, Constraints, Output, Decision, Evaluation.).*

---

## 3. Principe de fonctionnement
1. L'utilisateur remplit les 8 champs (de H à E).
2. L'IA traite d'abord le **Scope** et l'**Audience** pour cadrer le problème.
3. L'IA applique les **Heuristics** (raisonnement étape par étape, comme CoT).
4. L'IA produit le livrable (**Output**) en respectant les **Constraints**.
5. L'IA exécute une étape d'**auto-évaluation (Evaluation)** : elle relit sa réponse, cherche les incohérences, et propose une correction si nécessaire.

---

## 4. Cas d'utilisation
- **Programmation** (développement de features critiques avec validation automatique) ;
- **Analyse** (rapports financiers avec double vérification des calculs) ;
- **Rédaction** (production de documentation technique nécessitant une relecture intégrée).

---

## 5. Exemple complet

**Prompt HPF :**
> **Hierarchy :** Critique – impact sur la sécurité des données.
> **Audience :** Équipe technique HashCode (développeurs et QA).
> **Scope :** Analyser uniquement les endpoints de l'API JoinHashCode exposés au public.
> **Heuristics :** 1. Liste tous les endpoints. 2. Identifie ceux qui n'ont pas d'authentification. 3. Vérifie les logs d'accès suspects.
> **Constraints :** Format en tableau Markdown. Maximum 10 lignes.
> **Output :** Un tableau avec les colonnes : Endpoint / Risque / Action recommandée.
> **Decision :** La réponse finale est le tableau complété.
> **Evaluation :** Relis le tableau. Vérifie que chaque endpoint listé est bien public. Si un doute persiste, indique "À vérifier manuellement".

---

## 6. Forces
- Intègre une **boucle de vérification** directement dans le prompt (l'IA se relit).
- Combine le meilleur de CRAFT (Structure) et de CoT (Raisonnement).
- Adapté aux enjeux HashCode (sécurité, qualité, documentation).

## 7. Limites
- Plus long à rédiger qu'un CRAFT standard.
- L'auto-évaluation peut parfois être trop indulgente (l'IA rate ses propres erreurs).
- Nécessite un modèle avec une bonne capacité de raisonnement (GPT-4o, Claude 3.5+).

## 8. Niveau recommandé
**Avancé**

## 9. Score HashCode (estimé)
- Simplicité : **3/5**
- Polyvalence : **5/5**
- Performance : **5/5**
- Facilité d'apprentissage : **3/5**
- **Note globale : 16/20**

## 10. Origine
- **Auteur(s) :** HashCode Founder Lab – Joanice ALOTCHO & équipe.
- **Contexte :** Création originale pour la HashCode AI Academy, basée sur l'analyse des 20 méthodologies de Prompt Engineering.
- **Source :** Document interne HashCode – "Mission Founder Lab – Recherche & Rédaction" (2026).

---

## Conclusion du Bonus
HPF n'a pas vocation à remplacer CRAFT, qui reste la méthode quotidienne. HPF est un **framework lourd**, à sortir uniquement pour les décisions critiques ou les livrables stratégiques où l'erreur n'est pas permise.