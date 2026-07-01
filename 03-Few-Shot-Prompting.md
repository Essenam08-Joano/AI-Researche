# Few-Shot Prompting

## 1. Définition
Few-Shot Prompting consiste à fournir à l'IA **2 à 5 exemples concrets** (entrée → sortie attendue) dans le prompt avant de lui poser la vraie question. L'IA apprend le "pattern" directement dans le contexte.

## 2. Origine
- **Auteur(s) :** OpenAI (papier fondateur de 2020).
- **Contexte :** Les premiers GPT ne comprenaient pas les instructions abstraites. Il fallait leur "montrer" pour qu'ils comprennent.
- **Source :** *Brown, T. et al. (2020). Language Models are Few-Shot Learners.*

## 3. Principe de fonctionnement
1. L'utilisateur décrit brièvement la tâche.
2. L'utilisateur colle 2 à 5 paires (Exemple 1, Exemple 2, Exemple 3).
3. L'utilisateur pose sa requête finale.
4. L'IA identifie le pattern des exemples et l'applique à la requête.

## 4. Structure type
`{Instruction} + {Exemple 1} + {Exemple 2} + ... + {Requête cible}`

## 5. Cas d'utilisation
- Mise en forme de données (SQL, JSON à partir de texte).
- Correction orthographique ou stylistique.
- Génération de descriptions produit dans un ton spécifique.
- Classification fine (ex: tons de voix).

## 6. Exemple complet
**Prompt :**
> "Classe le sentiment des avis clients (Positif / Négatif / Neutre).
> 
> Avis : 'Le produit est incroyable !' → Positif
> Avis : 'Je n'ai jamais reçu ma commande.' → Négatif
> Avis : 'La livraison était correcte.' → Neutre
> 
> Avis : 'Le service client m'a rappelé sous 5 minutes.' →"

## 7. Forces
- Bien plus fiable que le Zero-Shot pour les formats stricts.
- Permet de contrôler le "ton" et la "structure" de sortie.
- Réduit les hallucinations liées au format.

## 8. Limites
- Consomme plus de tokens (donc plus cher et plus lent).
- Le choix des exemples est critique (si l'exemple est mauvais, le résultat l'est aussi).
- Ne résout pas les problèmes de raisonnement complexe (ça, c'est le rôle du CoT).

## 9. Niveau recommandé
**Intermédiaire** (Nécessite de préparer des exemples pertinents).

## 10. Score HashCode
- Simplicité : **4/5** (Coller des exemples est simple)
- Polyvalence : **5/5** (Applicable à presque tout)
- Performance : **4/5** (Très bon sur les tâches structurées)
- Facilité d'apprentissage : **4/5** (Il faut apprendre à choisir les bons exemples)
- **Note globale : 17/20**

## 11. Exercice suggéré
Donne 3 exemples de classification d'emails (SPAM / NON-SPAM) puis demande à l'IA de classer 5 nouveaux emails sans lui donner la réponse.

## Sources
- *Brown, T. B., et al. (2020). Language Models are Few-Shot Learners. NeurIPS.*
- *Documentation OpenAI (Best practices for few-shot).*