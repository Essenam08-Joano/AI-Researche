# RISEN Prompting

## 1. Définition
RISEN est un framework qui structure le prompt en 5 couches, en mettant l'accent sur le **cheminement attendu** (Steps) et le **recentrage** (Narrowing) si la réponse part en travers. C'est un cadre intermédiaire entre le simple RTF et le complexe CRISPE.

## 2. Origine
- **Auteur(s) :** Popularisé par des formateurs en IA (dont des contributeurs de la communauté LinkedIn).
- **Contexte :** Conçu pour les équipes projet qui doivent enchaîner des prompts complexes sans perdre le fil de la logique métier.
- **Source :** Articles et posts de la communauté Prompt Engineering (référence partagée).

## 3. Principe de fonctionnement
1. **R**ole : Définit qui est l'IA.
2. **I**nput : Fournit les données ou le contexte de départ.
3. **S**teps : Décrit les étapes de raisonnement ou les sous-tâches à réaliser.
4. **E**xpectation : Précise ce que l'utilisateur attend comme résultat final.
5. **N**arrowing : Indique à l'IA comment se recentrer si elle s'éloigne du sujet (ex: "si tu n'es pas sûr, demande des précisions").

## 4. Structure type
`{Role} + {Input} + {Steps} + {Expectation} + {Narrowing}`

## 5. Cas d'utilisation
- **Cybersécurité** (analyse de logs avec des étapes de vérification et un recentrage sur les alertes critiques) ;
- **Enseignement** (création d'un plan de cours avec des étapes pédagogiques précises) ;
- **Recherche** (synthèse d'articles scientifiques avec des étapes de lecture et recentrage sur la méthodologie).

## 6. Exemple complet
**Prompt :**
> **Rôle :** Agis en tant qu'analyste cybersécurité.
> **Input :** Voici un fichier de logs contenant 1000 entrées. (On colle les logs).
> **Steps :** 1. Filtre les connexions échouées. 2. Identifie les adresses IP suspectes. 3. Recherche les patterns d'attaque.
> **Expectation :** Produis un rapport de 3 pages avec les risques majeurs.
> **Narrowing :** Si tu détectes trop de faux positifs, concentre-toi uniquement sur les IP étrangères.

## 7. Forces
- Guide le raisonnement étape par étape (comme CoT, mais structuré).
- La partie "Narrowing" évite les dérives et les hallucinations.
- Bon équilibre entre cadre et flexibilité.

## 8. Limites
- Moins connu que CRAFT ou CRISPE (moins de documentation).
- La partie "Narrowing" est difficile à formuler pour un débutant.
- Peut être redondant avec la section "Steps".

## 9. Niveau recommandé
**Intermédiaire**

## 10. Score HashCode
- Simplicité : **3/5** (5 composantes, avec une subtile)
- Polyvalence : **4/5** (Bon pour l'analyse et la recherche)
- Performance : **4/5** (Réduit les erreurs grâce au Narrowing)
- Facilité d'apprentissage : **3/5** (Concept de recentrage peu intuitif)
- **Note globale : 14/20**

## 11. Exercice suggéré
Structure une analyse de logs avec RISEN en remplissant les 5 couches. La partie Narrowing doit contenir une règle de recentrage explicite.

## Sources
- Communauté LinkedIn Prompt Engineering (2023-2024).
- Guides de formation en entreprise sur les cadres structurés.