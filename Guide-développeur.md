# Guide Développeur - SRYEM GIFT Editor

### Structure des fichiers
src/
├── index.ts          # Point d'entrée, CLI, menu principal
├── classes.ts        # Modèles de données (Question, Exam, Category)
├── parser.ts         # Parsing des fichiers GIFT
├── writer.ts         # Export GIFT
├── vcard.ts          # Génération vCard (RFC 6350)
---

## Modèles de données

### Question
- **Propriétés** : title, text, type, answers, format, category
- **Méthodes** : 
  - `toGift()` : Export au format GIFT
  - `validate()` : Validation de la qualité
  - `getBonnes()` / `getMauvaises()` : Sélecteurs
  - `equals()` : Comparaison

### Exam
- **Propriétés** : questions[]
- **Méthodes** :
  - `addQuestion()` : Ajoute avec vérification doublon (EF04)
  - `isValid()` : Vérifie 15-20 questions (EF05)
  - `card()` : Cardinalité

### QuestionType (enum)
- MC (Multiple Choice)
- TF (True/False)
- SA (Short Answer)
- MATCH (Matching)
- NUM (Numerical)
- ESSAY (Essay)
- DESC (Description)

---
## Comment ajouter une nouvelle feature

### Exemple : Ajouter un nouveau type de question

1. **Modifier `classes.ts`** :
```typescript
   export enum QuestionType {
       // ...
       NewType = "NEW"
   }
```

2. **Modifier `parser.ts`** pour parser le nouveau type

3. **Modifier `toGift()`** dans Question pour l'export

4. **Ajouter la gestion dans le menu** (`index.ts`)

5. **Tester**

---

## Conventions de code

### Git workflow
- Branches : `feature/nom-feature`, `fix/nom-bug`
- Commits : Convention Conventional Commits
  - `feat:` nouvelle fonctionnalité
  - `fix:` correction de bug
  - `docs:` documentation
  - `refactor:` refactoring

### TypeScript
- Classes en PascalCase : `Question`, `Exam`
- Fonctions en camelCase : `parseGiftFile()`
- Constantes en UPPER_CASE : `MAX_QUESTIONS`

### Tests
- Tester chaque nouvelle feature manuellement
- Créer des fichiers GIFT de test dans `SujetB_data/`

---
## Debugging

### Problèmes courants

**TypeScript non installé**
```bash
npm install --save-dev typescript
npx tsc --version
```

**Erreur de parsing**
- Vérifier le format GIFT
- Utiliser `console.log()` dans `parser.ts`
- Tester avec un fichier minimal

---