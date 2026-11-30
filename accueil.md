[README](README.md) | [Accueil](accueil.md) | [Guide utilisateur](utilisateur.md) | [Technique](technique.md) | [Installation](installation.md)

# Accueil — Agiftforyou

**Agiftforyou** est une application web statique conçue pour créer une enveloppe numérique personnalisée à envoyer via un lien unique.

## Vue d'ensemble

L'application s'articule autour de trois fichiers principaux :
* `index.html` : structure de l'interface (création, scellement, enveloppe de réception et affichage final).
* `style.css` : mise en page, variables CSS (couleurs, polices, teintes d'enveloppe) et animations.
* `script.js` : logique interactive (dessin, broderie, séquenceur audio, verrouillage par date et encodage du lien).

```mermaid
flowchart LR
    A[Création du cadeau] --> B[Scellement et génération du lien]
    B --> C[Partage de l'URL]
    C --> D{Date future ?}
    D -- Oui --> E[Écran verrouillé et compte à rebours]
    D -- Non --> F[Enveloppe de réception]
    F --> G[Ouverture et lecture du cadeau]
