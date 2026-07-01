# Generated Knowledge Prompting

## 1. Définition
Le Generated Knowledge Prompting consiste à demander à l'IA de **générer d'abord toutes les connaissances et informations pertinentes** sur un sujet avant de répondre à la question spécifique. L'IA crée un "réservoir de connaissances" qu'elle utilise ensuite pour formuler une réponse éclairée et vérifiable.

## 2. Origine
- **Auteur(s) :** Jiacheng Liu, Alisa Liu, et al. (University of Washington et Allen Institute for AI).
- **Contexte :** Les modèles ont tendance à répondre rapidement sans activer toutes leurs connaissances. En forçant une étape de "génération de connaissances", on améliore la couverture et la précision.
- **Source :** *Liu, J., et al. (2021). Generated Knowledge Prompting for Commonsense Reasoning. arXiv:2110.08387.*

## 3. Principe de fonctionnement
1. **Génération des connaissances** : L'utilisateur demande à l'IA de lister tous les faits, définitions et contextes utiles sur le sujet.
2. **Stockage** : L'IA produit une liste structurée de connaissances (souvent sous forme de bullet points).
3. **Utilisation** : L'utilisateur injecte cette liste dans un second prompt.
4. **Réponse finale** : L'IA répond à la question initiale en s'appuyant sur les connaissances qu'elle vient de générer.

## 4. Structure type
`{Étape 1 : "Génère toutes les connaissances utiles sur [sujet]"} + {Étape 2 : "En utilisant ces connaissances, réponds à [question spécifique]"}`

## 5. Cas d'utilisation
- **Recherche** (générer des connaissances sur un sujet de niche avant de rédiger un article) ;
- **Analyse** (générer des indicateurs pertinents avant d'analyser un jeu de données) ;
- **Enseignement** (générer des définitions de concepts avant de répondre à une question d'élève).

## 6. Exemple complet
**Prompt 1 (Génération de connaissances) :**
> "Génère toutes les connaissances utiles sur la méthode CRAFT de prompt engineering."

**Réponse 1 :** 
> - CRAFT = Context, Role, Action, Format, Tone.
> - Créée par HashCode en 2026.
> - Idéale pour les livrables opérationnels.
> - etc.

**Prompt 2 (Application) :**
> "En utilisant les connaissances ci-dessus, rédige un paragraphe expliquant pourquoi CRAFT est supérieure à RTF pour les QA."

## 7. Forces
- Force l'IA à "activer" tous ses neurones sur le sujet.
- Permet de vérifier les connaissances avant de les utiliser.
- Réduit les omissions et les angles morts.

## 8. Limites
- Double le nombre de tokens consommés.
- Peut générer des connaissances erronées qui polluent la réponse finale.
- Pas utile pour des questions triviales où les connaissances sont évidentes.

## 9. Niveau recommandé
**Avancé**

## 10. Score HashCode
- Simplicité : 3/5 (Deux étapes)
- Polyvalence : 5/5 (Tout sujet de fond)
- Performance : 4/5 (Très bonne couverture)
- Facilité d'apprentissage : 3/5
- **Note globale : 15/20**

## 11. Exercice suggéré
Demande à l'IA de générer toutes les connaissances utiles sur un sujet de niche, puis pose une question spécifique en utilisant ces connaissances comme base.

## Sources
- Liu, J., Liu, A., et al. (2021). *Generated Knowledge Prompting for Commonsense Reasoning*. arXiv:2110.08387.