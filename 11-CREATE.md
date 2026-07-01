# CREATE Prompting

## 1. Définition
CREATE est un framework complet qui ajoute une couche d'**expertise** et d'**exemples** au modèle CRAFT. Il est conçu pour les tâches créatives et techniques où le style et la précision sont essentiels, en s'assurant que l'IA produit une réponse "calibrée" sur des références précises.

## 2. Origine
- **Auteur(s) :** Popularisé par des consultants en IA (Josh S., entre autres) et adapté dans de nombreux cursus de formation.
- **Contexte :** Né du constat que le simple rôle ne suffit pas ; il faut aussi définir *l'expertise* (ex: "expert en régulation européenne" vs simple "juriste").
- **Source :** Blogs et formations sur les frameworks avancés.

## 3. Principe de fonctionnement
1. **C**ontext : Plante le décor (le sujet, l'environnement).
2. **R**ole : Attribue un métier ou une posture.
3. **E**xpertise : Précise la sous-spécialité ou le domaine exact.
4. **A**ction : Décrit la tâche à réaliser.
5. **T**one : Indique le ton (persuasif, neutre, critique).
6. **E**xamples : Donne 1 ou 2 exemples de sorties attendues pour calibrer l'IA.

## 4. Structure type
`{Context} + {Role} + {Expertise} + {Action} + {Tone} + {Examples}`

## 5. Cas d'utilisation
- **Rédaction** (rédaction de clauses juridiques avec une expertise en droit européen) ;
- **Marketing** (création de posts LinkedIn avec un ton persuasif, sur le modèle de posts qui ont bien performé) ;
- **Analyse** (analyse de données financières avec une expertise en analyse prédictive).

## 6. Exemple complet
**Prompt :**
> **Contexte :** HashCode prépare un lancement produit.
> **Rôle :** Agis en tant que rédacteur web spécialisé en B2B.
> **Expertise :** Expert en SEO et en rédaction de landing pages.
> **Action :** Rédige une landing page pour notre nouvelle offre "IA Academy".
> **Ton :** Persuasive et orientée résultats, avec des chiffres.
> **Exemples :** Voici 2 landing pages qui convertissent bien : [Liens]. Inspire-toi de leur structure.

## 7. Forces
- La mention de l'**Expertise** affine le résultat bien plus que le simple Rôle.
- L'intégration d'**Exemples** garantit un alignement parfait avec les attentes.
- Idéal pour les livrables marketing ou éditoriaux.

## 8. Limites
- La recherche des "exemples" peut être chronophage.
- Peut surcharger le prompt si l'expertise est mal définie.
- Moins pertinent pour les tâches logiques (maths, debug pur) où l'expertise est moins critique.

## 9. Niveau recommandé
**Intermédiaire**

## 10. Score HashCode
- Simplicité : **3/5** (6 composantes, dont "Expertise" qui demande de la réflexion)
- Polyvalence : **4/5** (Top pour le texte, moyen pour le code)
- Performance : **5/5** (Très haute performance grâce aux exemples)
- Facilité d'apprentissage : **4/5**
- **Note globale : 16/20**

## 11. Exercice suggéré
Crée un prompt CREATE pour un article de blog : définis une expertise précise et joins un exemple de ton attendu. Exécute et évalue la fidélité au style.

## Sources
- Articles de Josh S. sur les frameworks de prompt (2023).
- Formations en ligne sur le *Creative Prompt Engineering*.