# RTF Prompting

## 1. Définition
RTF (Role, Task, Format) est un framework minimaliste qui se concentre sur l'essentiel : **qui** fait l'action, **quoi** faire, et **comment** présenter le résultat. C'est la version "light" du CRAFT, idéale pour les prompts quotidiens où le contexte est implicite.

## 2. Origine
- **Auteur(s) :** Communauté des early adopters de ChatGPT (2022-2023). Popularisé par de nombreux guides de prompt engineering.
- **Contexte :** Né du besoin de gagner du temps sur les tâches répétitives sans avoir à rédiger un cadre complet à chaque fois.
- **Source :** Multiples articles de blogs spécialisés (ex : *PromptingGuide.ai*), considéré comme un standard de facto.

## 3. Principe de fonctionnement
1. **R**ole : L'utilisateur attribue un métier ou une expertise à l'IA.
2. **T**ask : L'utilisateur décrit l'action à réaliser (un verbe d'action clair).
3. **F**ormat : L'utilisateur précise la structure de la réponse (liste, paragraphe, tableau, code).

## 4. Structure type
`{Role} + {Task} + {Format}`

## 5. Cas d'utilisation
- **Rédaction** (rédiger un résumé exécutif en 3 paragraphes) ;
- **Programmation** (générer une fonction Python avec des commentaires) ;
- **Marketing** (créer 5 accroches pour un produit, au format liste à puces).

## 6. Exemple complet
**Prompt :**
> **Rôle :** Agis en tant que rédacteur technique spécialisé en SaaS.
> **Tâche :** Rédige une courte description de notre nouvelle fonctionnalité de reporting QA.
> **Format :** Un paragraphe de 50 mots maximum, sans jargon technique.

## 7. Forces
- Extrêmement rapide à rédiger (3 composantes).
- Faible consommation de tokens.
- Parfait pour les tâches simples et les premiers essais.

## 8. Limites
- Manque de contexte (l'IA doit deviner le sujet).
- Pas de contrôle sur le ton (souvent neutre par défaut).
- Trop limité pour les tâches complexes (analyse, cybersécurité fine).

## 9. Niveau recommandé
**Débutant**

## 10. Score HashCode
- Simplicité : **5/5** (Le plus simple possible)
- Polyvalence : **3/5** (Seulement pour les tâches très simples)
- Performance : **3/5** (Résultats génériques)
- Facilité d'apprentissage : **5/5**
- **Note globale : 16/20**

## 11. Exercice suggéré
Rédige un prompt RTF pour une tâche simple de ton choix, puis enrichis-le en version CRAFT. Compare la qualité des deux réponses.

## Sources
- PromptingGuide.ai – *Basic Prompting Techniques*.
- Communauté OpenAI sur les frameworks minimalistes.