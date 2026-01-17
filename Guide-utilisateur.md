# Guide Utilisateur - SRYEM GIFT Editor

### Installation
```bash
git clone https://github.com/beauraph/GL02_BALCKLIST_3.git
cd GL02_BALCKLIST_3
npm install
```

## Fonctionnalités
##  MENU 1 — CHOIX DU MODE (ÉCRAN INITIAL)

Après avoir lancé `npm start`, vous arrivez sur :

```
SRYEM Gift file editor

Do you want to create a new Gift file or edit an existing one?
❍ Edit an existing Gift file
❍ Create a new Gift file
❍ Export exam to GIFT file
❍ Create teacher vCard
❍ Exit
```

Sélectionner :

```
Edit an existing Gift file
```

Cela permet de charger un fichier depuis **SujetB_data/**.

---

##  MENU 2 — MENU COMPLET DES FONCTIONNALITÉS

Une fois le fichier GIFT chargé, vous accédez au menu principal :

```
What do you want to do?

❍ List all questions
❍ Search questions
❍ View question details
❍ Simulate exam           
❍ Show exam summary       
❍ Analyze exam profile
❍ Estimate Exam Duration
❍ Export Answer Key    
❍ Edit a question
❍ Add a new question
❍ Delete a question
❍ Export exam to GIFT file
❍ Create teacher vCard
❍ Exit
```

Depuis ce menu, vous pouvez :
- consulter les questions  
- rechercher par mot-clé  
- afficher les détails  
- ajouter / supprimer / éditer 
- simuler une passation  
- afficher le bilan   
- analyser le profil du test  
- exporter un examen en fichier GIFT   
- générer une vCard 
- estimer la durée de l'examen
- exporter le corrigé

---

#  Composition d’un examen à partir de la banque nationale SRYEM

---

##  1. Charger un premier fichier GIFT

Depuis le menu initial :

```
Edit an existing Gift file
```

Sélectionnez un fichier de `SujetB_data/`.
Ce premier fichier sert de **base** : ses questions remplissent initialement l’examen en cours.

Utilisez ensuite `List all questions` pour visualiser le contenu actuel.

---

##  2. Ajouter des questions depuis la banque SRYEM

Dans le menu principal :

```
Add a new question
→ Select file & questions from SujetB_data
```

Vous pouvez alors :

* parcourir les fichiers de la banque
* afficher leurs questions
* importer celles que vous souhaitez ajouter à votre examen

Les doublons sont automatiquement détectés et **ignorés**.

Vous pouvez répéter l’opération autant que nécessaire jusqu’à obtenir **15 à 20 questions**.

---

##  3. Vérifier la composition de votre examen

À tout moment, utilisez :

```
List all questions
```

pour vérifier :

* le nombre total de questions
* leur type et leur ordre
* l’absence de doublons

C’est l’outil lui-même qui garantit la conformité avec la règle **15 ≤ nombre de questions ≤ 20** lors de l’export.

---

##  4. Exporter l’examen final

Lorsque l’examen est complet :

```
Export exam to GIFT file
```

L’outil vérifie automatiquement les contraintes du SRYEM :

* examen entre 15 et 20 questions
* absence de doublons
* format conforme Moodle

Si tout est correct, un fichier `.gift` est généré (ex : `./my-exam.gift`).
Ce fichier peut ensuite être chargé à nouveau, envoyé ou déployé sur un serveur Moodle.

---

## 5. Simuler la passation d’un examen 

Pour vérifier ou tester l’examen :

```
Simulate exam
```

L’utilisateur répond de manière interactive à chaque question.
Les réponses sont enregistrées uniquement pour la session courante.

---

##  6. Afficher le bilan de passation 

Après une simulation :

```
Show exam summary
```

L’outil affiche :

* les réponses correctes / incorrectes
* le score global sur 20
* la liste des questions notées et non notées

---

##  7. Analyser le profil de l’examen 

Via :

```
Analyze exam profile
```

L’outil génère un histogramme textuel représentant la **répartition des types de questions**.

## 1 Validation des questions (NEW)
Vérifie la qualité des questions avant export. Dans le menu, choisissez "Validate exam questions". Le programme détecte les erreurs critiques (texte vide, pas de réponses, format invalide) et affiche des warnings pour les bonnes pratiques (manque de feedback, trop peu d'options). Affiche un résumé avec le nombre d'erreurs et de warnings par question.

## 2 Randomisation des réponses (NEW)
Lors de la simulation d'examen, les réponses des questions à choix multiples sont automatiquement mélangées dans un ordre aléatoire. Vous répondez par lettre (A, B, C...) et le programme convertit automatiquement en texte de réponse. Le système de notation compare le contenu (pas la position), donc l'ordre n'affecte pas le score. Évite la mémorisation de patterns et simule mieux les conditions d'examen réelles.


## 3 Export avec catégories (NEW)
Préserve les catégories GIFT ($CATEGORY:) lors de l'import/export. Avant, les catégories disparaissaient à l'export, obligeant à réorganiser manuellement dans Moodle. Maintenant, l'arborescence complète est conservée (ex: $course$/top/Unit 10/Reading). Utile pour maintenir l'organisation pédagogique et faciliter l'import direct dans Moodle sans perte de structure.


## 4 Contrôle de saisie Simulation (NEW)
Lors de la simulation d'examen (Simulate exam), le programme contrôle strictement les entrées utilisateur pour éviter les erreurs de frappe. Si une question propose les choix A, B et C, saisir une lettre invalide (ex: "Z") ou laisser le champ vide affichera un message d'erreur et redemandera la réponse, assurant une expérience de test fluide.

## 5 Sécurité de suppression (NEW)
Une étape de confirmation a été ajoutée lors de la suppression d'une question. Le système demande désormais "Are you sure?" (Oui/Non) avant de retirer définitivement une question de l'examen. Cela permet d'éviter les suppressions accidentelles lors de la composition de l'examen.

## 6 Validation stricte vCard (NEW)
Le générateur de vCard inclut maintenant une validation automatique du format de l'adresse email. Lors de la saisie des informations de l'enseignant, le système bloque et signale une erreur si l'utilisateur tente d'entrer une adresse email invalide (ne respectant pas le format standard user@domain.com), garantissant ainsi la fiabilité des fichiers .vcf générés.

## 7 Recherche Avancée et Filtres (NEW)
L'outil de recherche (Search questions) a été amélioré. Il propose désormais deux modes :

Par mot-clé : Recherche textuelle dans les titres, les énoncés et même à l'intérieur des réponses/feedbacks.

Par Type de question : Permet d'isoler rapidement toutes les questions d'un type spécifique (ex: afficher uniquement les QCM ou uniquement les Rédactions). Cela permet à l'enseignant de vérifier l'équilibre pédagogique de son sujet.

## 8 Estimation de la durée de l'examen (NEW)
Une nouvelle option Estimate Time calcule automatiquement le temps nécessaire pour qu'un élève complète l'examen. L'algorithme se base sur le type de chaque question (ex: QCM = 1.5 min, Essay = 15 min, Appariement = 3 min). Le résultat est affiché en heures/minutes, permettant au professeur de s'assurer que l'examen est faisable dans le créneau imparti.

## 9 Export du Corrigé / Answer Key (NEW)
L'option Export Answer Key génère un fichier texte séparé (ex: correction.txt) contenant la liste des questions accompagnées de leurs bonnes réponses.
Pour les QCM/Vrai-Faux : La bonne réponse est indiquée clairement.
Pour les Appariements : Les paires correctes sont listées.
Ce fichier est indispensable pour faciliter la correction manuelle ou pour l'archivage administratif.

---

###  Tests unitaires
Les tests unitaires ont été réalisés avec **Jasmine**.  
Ils sont situés dans le dossier `/spec` et couvrent les principales fonctionnalités :

- parsing GIFT
- gestion des doublons
- validation des contraintes institutionnelles (15–20 questions)
- export GIFT
- analyse statistique du profil d’examen

Les tests s’exécutent via :
```
npm run build
npm test
```