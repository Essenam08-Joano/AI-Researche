# Tableau Comparatif des 20 Méthodologies

Ce tableau synthétise l'ensemble des informations clés pour une consultation rapide. Les notes globales sont issues des scores HashCode attribués dans chaque fiche.

```mermaid
graph TD
    subgraph "Top 3 HashCode"
        C("🥇 CRAFT - 19/20")
        COT("🥈 CoT - 18/20")
        SOT("🥉 SoT - 18/20")
    end
    subgraph "Must-have quotidiens"
        ZS("Zero-Shot - 17/20")
        FS("Few-Shot - 17/20")
        PC("Prompt Chaining - 17/20")
    end
    C --> COT --> SOT
```

| Nom | Difficulté | Domaine idéal | Points forts | Limites | Note /20 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CRAFT** | Débutant | Documentation, Analyse, QA | Ultra-simple, format forcé, adopté chez HashCode | Manque de profondeur pour les tâches créatives | **19** |
| **Chain of Thought (CoT)** | Intermédiaire | Programmation, Recherche, Cybersécurité | Raisonnement transparent, vérifiable | Consomme des tokens, peut halluciner ses étapes | **18** |
| **Skeleton of Thought (SoT)** | Intermédiaire | Rédaction, Enseignement, Marketing | Structure claire, évite les digressions | Peut être redondant, moins fluide | **18** |
| **Zero-Shot** | Débutant | Tous domaines (tâches simples) | Ultra-rapide, zéro préparation | Résultats génériques, échoue sur le complexe | **17** |
| **Few-Shot** | Intermédiaire | Programmation, Rédaction, Analyse | Fiable, contrôle du format et du ton | Le choix des exemples est critique | **17** |
| **CO-STAR** | Intermédiaire | Marketing, Enseignement, Rédaction | Centré sur l'audience, ton adapté | Pas conçu pour la logique ou le code pur | **17** |
| **Prompt Chaining** | Intermédiaire | Recherche, Programmation, Analyse | Résout des problèmes hors contexte | Nécessite une orchestration (humain/script) | **17** |
| **Step-Back Prompting** | Intermédiaire | Recherche, Enseignement, Analyse | Mobilise les connaissances générales | Nécessite 2 prompts, parfois trop abstrait | **17** |
| **Self-Consistency** | Avancé | Analyse, Programmation, Recherche | Très fiable (vote majoritaire) | Coût x3 à x5 en tokens | **17** |
| **One-Shot** | Intermédiaire | Extraction de données, mise en forme | Économique, plus fiable que Zero-Shot | Un seul exemple ne suffit pas pour la variabilité | **17** |
| **RTF** | Débutant | Rédaction, Marketing (tâches simples) | Le plus rapide à rédiger | Manque cruel de contexte | **16** |
| **CREATE** | Intermédiaire | Rédaction, Marketing, Analyse | Expertise + Exemples = haute précision | Recherche d'exemples chronophage | **16** |
| **CRISPE** | Avancé | Rédaction, Marketing, Analyse | Très complet (6 composantes) | Lourd à rédiger, sur-engineering | **15** |
| **Generated Knowledge** | Avancé | Recherche, Enseignement, Analyse | Active toutes les connaissances du modèle | Double le coût, peut générer des erreurs | **15** |
| **RISEN** | Intermédiaire | Cybersécurité, Enseignement, Recherche | Recentrage intégré (Narrowing) | Concept de "Narrowing" peu intuitif | **14** |
| **ReAct** | Avancé | Programmation, Recherche, Analyse | Fondation des agents IA, interagit avec le monde | Complexe, nécessite des outils connectés | **14** |
| **Meta Prompting** | Expert | Programmation, Recherche, Stratégie | Délègue la stratégie à l'IA | Très abstrait, nécessite un modèle puissant | **14** |
| **Context Engineering** | Avancé | Programmation, Analyse, Recherche | Permet de traiter des millions de tokens | Infrastructure lourde (RAG, vector DB) | **14** |
| **Automatic Prompt Engineering** | Avancé | Recherche, Marketing | Optimisation automatique, gain de temps | Nécessite un dataset de validation | **13** |
| **Tree of Thoughts (ToT)** | Expert | Recherche, Programmation, Cybersécurité | Explore plusieurs chemins, backtracking | Extrêmement consommateur en tokens | **11** |