# One-Shot Prompting

## 1. Définition
One-Shot Prompting est un cas particulier du Few-Shot. On ne fournit à l'IA qu'**un seul exemple** complet avant de poser la question réelle. C'est le juste milieu entre le Zero-Shot (trop vague) et le Few-Shot (parfois trop long).

## 2. Origine
- **Auteur(s) :** Popularisé par le même papier OpenAI de 2020.
- **Contexte :** Alternative économique au Few-Shot lorsque le contexte (fenêtre de tokens) est limité ou que la tâche est relativement standardisée.
- **Source :** *Brown, T. et al. (2020). Language Models are Few-Shot Learners.*

## 3. Principe de fonctionnement
1. L'utilisateur donne une instruction.
2. L'utilisateur donne exactement 1 exemple parfaitement calibré.
3. L'utilisateur pose la requête cible.
4. L'IA imite le style/logique de l'unique exemple.

## 4. Structure type
`{Instruction} + {1 unique exemple} + {Requête cible}`

## 5. Cas d'utilisation
- Extraction d'informations spécifiques (ex: de texte brut vers CSV).
- Génération de réponses email dans un ton très précis.
- Tâches où la longueur du prompt est limitée (vieilles API).

## 6. Exemple complet
**Prompt :**
> "Extrais le nom du produit et son prix de la phrase suivante.
> 
> Exemple : 'J'ai acheté le casque AudioPro pour 89€' → Produit : AudioPro, Prix : 89€
> 
> Maintenant : 'La souris sans fil ClickMaster est en promotion à 24,99$.' →"

## 7. Forces
- Très économique en tokens (moins cher que Few-Shot).
- Plus fiable que Zero-Shot pour le format.
- Idéal pour les workflows avec des contraintes de mémoire.

## 8. Limites
- Si l'exemple est trop éloigné de la requête, l'IA se trompe.
- Ne permet pas de capturer la variabilité (quand il y a beaucoup de cas différents).
- Un seul exemple ne suffit pas pour les tâches complexes.

## 9. Niveau recommandé
**Débutant** (Très accessible).

## 10. Score HashCode
- Simplicité : **5/5**
- Polyvalence : **4/5**
- Performance : **3/5** (Moins bon que Few-Shot)
- Facilité d'apprentissage : **5/5**
- **Note globale : 17/20**

## 11. Exercice suggéré
Fournis 1 seul exemple d'extraction d'informations (ex: nom, date, montant) puis applique ce même format à 3 textes différents.

## Sources
- *Brown, T. B., et al. (2020). Language Models are Few-Shot Learners. NeurIPS.*