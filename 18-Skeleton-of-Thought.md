# Skeleton of Thought (SoT)

## 1. Définition
Le Skeleton of Thought (SoT) consiste à demander à l'IA de générer d'abord le **plan (squelette)** de sa réponse sous forme de points clés (bullet points), puis d'**étendre** chaque point en paragraphes complets. Cette approche réduit la latence perçue et améliore la cohérence globale de la réponse.

## 2. Origine
- **Auteur(s) :** Xuefei Ning, Zinan Lin, et al. (Microsoft Research).
- **Contexte :** Les modèles génèrent du texte linéairement, ce qui peut les faire "dérailler" en cours de route. SoT force une vue d'ensemble avant le développement.
- **Source :** *Ning, X., et al. (2023). Skeleton-of-Thought: Large Language Models Can Do Parallel Decoding. arXiv:2307.15337.*

## 3. Principe de fonctionnement
1. **Génération du squelette** : L'IA produit une liste structurée des points qu'elle va aborder (plan, structure).
2. **Expansion parallèle** : Chaque point du squelette est ensuite développé en un paragraphe complet.
3. **Assemblage** : L'IA (ou un script) assemble les paragraphes en une réponse cohérente.

## 4. Structure type
`{Consigne} + "Commence par générer un plan structuré en points clés, puis développe chaque point."`

## 5. Cas d'utilisation
- **Rédaction** (rédaction d'articles de blog, de rapports, de documentation) ;
- **Enseignement** (création de plans de cours détaillés avec des sous-sections) ;
- **Marketing** (création de structures de landing page avant d'écrire le contenu).

## 6. Exemple complet
**Prompt :**
> "Rédige un guide de 3 pages sur les bonnes pratiques de prompt engineering pour les développeurs HashCode.
> 
> Commence par générer un squelette en 5 points clés (le plan). 
> Puis, pour chaque point, développe un paragraphe complet."

**Réponse (extrait) :**
> **Squelette :**
> 1. Commencer par un rôle clair (CRAFT).
> 2. Utiliser des exemples (Few-Shot).
> 3. Décomposer les problèmes complexes (CoT).
> 4. Itérer et affiner.
> 5. Vérifier les hallucinations.
> 
> **[Expansion du point 1]** : Commencer par un rôle clair est essentiel car...

## 7. Forces
- Structure très claire et facile à relire.
- L'IA "voit" le plan avant d'écrire, ce qui évite les digressions.
- Permet de contrôler la longueur de chaque section.

## 8. Limites
- Peut être redondant (le squelette est répété dans l'expansion).
- Moins fluide qu'un texte rédigé directement d'un seul tenant.
- Ne s'applique pas aux tâches créatives nécessitant une prose continue et poétique.

## 9. Niveau recommandé
**Intermédiaire**

## 10. Score HashCode
- Simplicité : 5/5 (Très facile à mettre en œuvre)
- Polyvalence : 4/5 (Parfait pour les textes longs, moins pour le code)
- Performance : 4/5 (Améliore la cohérence)
- Facilité d'apprentissage : 5/5
- **Note globale : 18/20**

## 11. Exercice suggéré
Demande à l'IA de générer d'abord un squelette (plan en 5 points) pour un rapport, puis développe chaque point en paragraphe. Compare avec une rédaction directe.

## Sources
- Ning, X., Lin, Z., et al. (2023). *Skeleton-of-Thought: Large Language Models Can Do Parallel Decoding*. arXiv:2307.15337.
