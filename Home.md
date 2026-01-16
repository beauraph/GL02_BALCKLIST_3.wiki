# Bienvenue sur le Wiki du projet SRYEM GIFT Editor

## Documentation

- [Guide Utilisateur](Guide-Utilisateur) - Comment utiliser le logiciel
- [Guide Développeur](Guide-Développeur) - Architecture et maintenance du code
- [**Plan de Test complet**](https://docs.google.com/document/d/1fTAkk_3WrVphQOQ0q9Ai2DcbRyU-kcJa/edit?usp=sharing&ouid=109909358849167051272&rtpof=true&sd=true)


## 1. INSTALLER NODE.JS ET NPM

Si vous n’avez pas encore Node.js :

--> Télécharger et installer depuis : https://nodejs.org/

Cela installe automatiquement :
- **node**
- **npm** (gestionnaire de paquets)

Vérifier l’installation :

```bash
node -v
npm -v
```

---

## 2. INSTALLER LES DÉPENDANCES

Dans un terminal, placez-vous dans le dossier du projet :

```bash
cd GL02_Xx_Master_Coder_10000_xX
npm install
```

---

## 3. COMPILER LE PROJET TYPESCRIPT

Le projet utilise TypeScript, il doit donc être **compilé avant chaque exécution**.

```bash
npm run build
```

 **IMPORTANT :**  
À chaque fois que vous modifiez un fichier dans `src/`, vous devez refaire :

```bash
npm run build
```

afin de mettre à jour les fichiers compilés dans `dist/`.

---

## 4. DÉMARRER L’APPLICATION

Une fois compilé :

```bash
npm start
```

Cela lance le programme et affiche le **menu principal**.
