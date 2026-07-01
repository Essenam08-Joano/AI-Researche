# CRAFT Prompting

## 1. Définition
CRAFT est la méthode officielle promue par HashCode, apprise lors de la formation interne. Elle se concentre sur l'action et le résultat immédiat en structurant le prompt autour du rôle et du format de sortie. C'est le couteau suisse du prompt engineering en entreprise.

## 2. Origine
- **Auteur(s) :** Issue des pratiques internes de HashCode, formalisée par l'équipe Founder Lab.
- **Contexte :** Créée pour répondre à un besoin opérationnel : transformer rapidement une consigne floue en un prompt opérationnel pour les QA, devs et managers.
- **Source :** Formation HashCode Founder Lab – IA (2026).

## 3. Principe de fonctionnement
1. **C**ontext : Plante le décor (le sujet, le projet).
2. **R**ole : Donne un métier ou une expertise à l'IA.
3. **A**ction : Décrit ce que l'IA doit faire (verbe d'action).
4. **F**ormat : Précise la structure de la réponse (liste, tableau, JSON, paragraphe).
5. **T**one : Indique l'attitude (direct, constructif, neutre, critique).

## 4. Structure type
`{Context} + {Role} + {Action} + {Format} + {Tone}`

```mermaid
graph LR
    A[Contexte] --> B[Rôle]
    B --> C[Action]
    C --> D[Format]
    D --> E[Ton]
    E --> F[Réponse]
    style F fill:#9f9,stroke:#333,stroke-width:2px
```

## 5. Cas d'utilisation
- **Programmation** (analyse et débogage de code par un QA Senior) ;
- **Cybersécurité** (recherche de vulnérabilités par un expert sécurité) ;
- **Documentation** (rédaction de comptes rendus par un operations manager) ;
- **Analyse** (analyse de données avec un format tableau strict).

## 6. Exemple complet
**Prompt :**
> **Contexte :** Interface d'administration de JoinHashCode.
> **Rôle :** Agis en tant que QA Senior spécialisé en accessibilité.
> **Action :** Liste les bugs bloquants liés aux contrastes de couleurs.
> **Format :** Un tableau Markdown avec 4 colonnes (Bug / Criticité / Page concernée / Solution rapide).
> **Ton :** Direct et pragmatique, sans jargon inutile.

## 7. Forces
- Ultra-rapide à rédiger (5 champs seulement).
- Parfait pour les livrables quotidiens (tickets, rapports, checklists).
- Le format forcé évite les réponses bavardes.
- Directement opérationnel grâce au couple Action + Format.

## 8. Limites
- Moins complet que CRISPE pour les tâches créatives complexes.
- Nécessite que l'utilisateur ait déjà une idée précise du format souhaité.
- Ne gère pas l'itération ou l'expérimentation.

## 9. Niveau recommandé
**Débutant** (Conçu pour être adopté immédiatement par les nouveaux arrivants chez HashCode).

## 10. Score HashCode
- Simplicité : **5/5** (Le plus simple de la liste)
- Polyvalence : **5/5** (S'adapte à 90% des besoins pro)
- Performance : **4/5** (Excellent, mais moins puissant que CoT en logique)
- Facilité d'apprentissage : **5/5** (1 seul acronyme à retenir)
- **Note globale : 19/20**

## 11. Exercice suggéré
Prends une consigne floue (ex : "analyse ce bug") et transforme-la en un prompt CRAFT complet avec les 5 champs. Compare les deux résultats.

## Sources
- HashCode Founder Lab – Formation IA (2026).
- Documentation interne HashCode sur les bonnes pratiques de prompt.