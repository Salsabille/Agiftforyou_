[README](README.md) | [Accueil](accueil.md) | [Guide utilisateur](utilisateur.md) | [Technique](technique.md) | [Installation](installation.md)

# Guide d'installation et de déploiement

Le projet étant constitué de fichiers statiques, aucune installation de dépendances n'est requise.

## Structure attendue à la racine

```text
Agiftforyou_/
├── index.html
├── style.css
├── script.js
├── README.md
├── accueil.md
├── utilisateur.md
├── technique.md
└── installation.md
```

## Exécution et publication

```mermaid
flowchart LR
    A[Récupérer les fichiers du dépôt] --> B[Tester en local ou via serveur statique]
    B --> C[Envoyer les modifications sur GitHub]
    C --> D[Activer GitHub Pages sur la branche principale]
    D --> E[Site accessible en ligne]
```

### En local
1. Téléchargez ou clonez le dépôt `Agiftforyou_`.
2. Ouvrez `index.html` dans un navigateur moderne (ou lancez un serveur statique local).

### Sur GitHub Pages
1. Placez `index.html`, `style.css`, `script.js` et les fichiers `.md` à la racine du dépôt.
2. Dans **Settings > Pages**, sélectionnez la branche principale (par exemple `main`) et le dossier `/ (root)`.
3. Enregistrez pour publier le site à l'adresse `https://salsabille.github.io/Agiftforyou_/`.

---
[Précédent : Documentation technique](technique.md) | [Retour à l'accueil](accueil.md)
