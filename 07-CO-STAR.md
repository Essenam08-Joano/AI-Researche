# CO-STAR Prompting

## 1. Définition
CO-STAR est un framework qui recentre le prompt sur **l'audience et l'objectif métier**. Il est particulièrement efficace lorsque la réponse doit être adaptée à un public spécifique (clients, managers, équipes techniques).

## 2. Origine
- **Auteur(s) :** Popularisé par les équipes de formation de Singapore Government Technology Agency (GovTech) et Sheila Teo.
- **Contexte :** Conçu pour optimiser les prompts dans les services publics où la clarté et l'adaptation au citoyen sont primordiales.
- **Source :** Articles de Sheila Teo sur les meilleures pratiques d'IA générative.

## 3. Principe de fonctionnement
1. **C**ontext : Quel est le sujet général ?
2. **O**bjective : Quel est le but final de la réponse ?
3. **S**tyle : Quel style d'écriture (formel, décontracté, technique) ?
4. **T**one : Quel ton émotionnel (persuasif, neutre, urgent) ?
5. **A**udience : À qui s'adresse la réponse ?
6. **R**esponse : Quel est le format attendu ?

## 4. Structure type
`{Context} + {Objective} + {Style} + {Tone} + {Audience} + {Response format}`

## 5. Cas d'utilisation
- **Marketing** (création de contenu pour différentes cibles clients) ;
- **Enseignement** (adaptation d'explications pour des élèves de niveaux variés) ;
- **Rédaction** (rédaction d'emails professionnels avec un ton adapté au destinataire).

## 6. Exemple complet
**Prompt :**
> **Context :** Nous lançons une nouvelle fonctionnalité de sécurité chez HashCode.
> **Objective :** Expliquer son utilité pour rassurer les clients.
> **Style :** Pédagogique, mais pas trop technique.
> **Tone :** Rassurant et professionnel.
> **Audience :** Directeurs techniques (CTO) d'entreprises clientes.
> **Response :** Un email de 3 paragraphes avec une accroche et une FAQ en fin de mail.

## 7. Forces
- Met l'humain et l'audience au centre du prompt.
- Évite les réponses génériques en forçant l'adaptation du ton.
- Idéal pour les métiers de la communication et du produit.

## 8. Limites
- Pas conçu pour les tâches purement logiques ou mathématiques.
- Peut négliger le contenu brut si on se concentre trop sur le style.
- Moins pertinent pour les prompts techniques (code, debug).

## 9. Niveau recommandé
**Intermédiaire**

## 10. Score HashCode
- Simplicité : **4/5** (6 lettres faciles à retenir)
- Polyvalence : **4/5** (Top pour l'humain, moyen pour le technique)
- Performance : **4/5**
- Facilité d'apprentissage : **5/5** (Très intuitif)
- **Note globale : 17/20**

## 11. Exercice suggéré
Rédige un prompt CO-STAR pour une campagne email. Exécute-le une fois pour des managers techniques, une fois pour des commerciaux. Compare les résultats.

## Sources
- Teo, S. (2024). *Mastering CO-STAR Prompting.* GovTech Singapore.
- Articles sur les frameworks centrés sur l'audience.