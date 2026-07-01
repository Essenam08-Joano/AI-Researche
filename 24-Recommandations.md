# Recommandations – Parcours d'apprentissage et cas d'usage

Cette section répond aux questions clés que tout collaborateur HashCode se pose avant d'adopter ces méthodologies.

---

## 1. Quelle méthode apprendre en premier ?

👉 **CRAFT** (et dans la foulée **Zero-Shot**).

CRAFT est la méthode officielle HashCode. Elle est simple (5 champs), ultra-rapide à rédiger et couvre 80% des besoins quotidiens (comptes rendus, analyses de bugs, checklists). Zero-Shot est la base universelle qui complète CRAFT pour les questions simples.

---

## 2. Quelle méthode est idéale pour un débutant ?

👉 **CRAFT** et **RTF**.

Si le débutant est chez HashCode, on lui impose CRAFT. Si c'est un débutant externe, RTF (Role, Task, Format) est la porte d'entrée la plus simple, mais on le basculera rapidement vers CRAFT pour gagner en contexte.

---

## 3. Quelle méthode convient aux développeurs ?

👉 **Few-Shot**, **Chain of Thought (CoT)** et **ReAct**.

- **Few-Shot** : Pour générer des fonctions, des classes ou des requêtes SQL en donnant des exemples de code.
- **CoT** : Pour déboguer un algorithme complexe ou analyser une stack trace.
- **ReAct** : Pour les développeurs qui construisent des agents autonomes interagissant avec des APIs, des bases de données ou des environnements de test.

---

## 4. Quelle méthode utiliser pour la recherche ?

👉 **Generated Knowledge**, **Step-Back Prompting** et **Meta Prompting**.

- **Generated Knowledge** : Idéal pour explorer un sujet de niche avant de formuler une hypothèse.
- **Step-Back** : Parfait pour définir un cadre théorique avant d'analyser des données empiriques.
- **Meta Prompting** : Pour déléguer la définition du protocole de recherche à l'IA elle-même.

---

## 5. Quelle méthode est la plus adaptée aux agents IA ?

👉 **ReAct**, **Prompt Chaining** et **Context Engineering**.

- **ReAct** : C'est le paradigme de base de tout agent (Pensée → Action → Observation).
- **Prompt Chaining** : Permet d'orchestrer des séquences d'actions complexes (ex: agent qui lit un PDF, puis extrait des données, puis les envoie dans une base).
- **Context Engineering** : Indispensable pour nourrir l'agent avec les bonnes connaissances (RAG) avant qu'il n'agisse.

---

## 6. Quelles méthodes peuvent être combinées ?

C'est là que la puissance opérationnelle opère. Voici 3 combinaisons gagnantes chez HashCode :

| Combinaison | Usage typique | Résultat |
| :--- | :--- | :--- |
| **CRAFT + Few-Shot** | Génération de tickets GitHub | CRAFT structure la réponse, Few-Shot impose le format des tickets via des exemples. |
| **Step-Back + CoT** | Analyse de risque stratégique | Step-Back définit les principes de sécurité, CoT les applique étape par étape sur un cas concret. |
| **CRISPE + Self-Consistency** | Décision d'investissement majeure | CRISPE fournit le cadre complet, Self-Consistency exécute le calcul 3 fois pour valider le montant. |
| **ReAct + Prompt Chaining** | Agent de veille concurrentielle | L'agent ReAct recherche des infos, le chaining enchaîne les requêtes et synthétise le tout. |

---

## Règle d'or HashCode

**Ne cherchez pas la méthode parfaite. Commencez par CRAFT. Si la réponse est trop vague, ajoutez un exemple (Few-Shot). Si elle est illogique, ajoutez une instruction CoT. Si elle manque de contexte, utilisez le Context Engineering. L'itération est votre meilleure alliée.**