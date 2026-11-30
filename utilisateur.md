[README](README.md) | [Accueil](accueil.md) | [Guide utilisateur](utilisateur.md) | [Technique](technique.md) | [Installation](installation.md)

# Guide utilisateur

Ce guide explique comment composer un cadeau numérique, générer son lien et l'ouvrir côté destinataire.

## 1. Préparer l'enveloppe

1. Renseignez les champs **Pour** et **De**.
2. Choisissez une **Couleur de l'enveloppe** dans la palette proposée.
3. Si vous souhaitez bloquer l'ouverture jusqu'à un jour précis, sélectionnez une date dans **Ouvrir à partir du (Optionnel)** (sans heure).

## 2. Personnaliser le contenu

Naviguez entre les quatre onglets :
* **Lettre** : saisissez votre message texte.
* **Sticker** : dessinez sur la zone de `240x240` pixels, choisissez la couleur d'encre et l'épaisseur du trait, ou utilisez **annuler**.
* **Broderie** : cliquez ou glissez sur la grille de `21x21` cases pour placer des points de couleur, effacer ou charger un motif (*fleur*, *nœud*, *étoile*, *style libre*).
* **Mélodie** : activez des cases sur la grille `6x8`, réglez le tempo, écoutez avec **Écouter** ou videz la grille avec **Vider**.

## 3. Sceller et partager

Cliquez sur **Suivant →** jusqu'à **Sceller l'enveloppe →**, puis cliquez sur **Copier le lien** pour envoyer l'adresse générée.

## 4. Réception et ouverture

```mermaid
sequenceDiagram
    participant R as Destinataire
    participant S as Application Agiftforyou
    R->>S: Ouvre le lien contenant le paramètre ?c=
    S->>S: Décode les données du cadeau
    alt Une date future est définie
        S-->>R: Affiche l'écran verrouillé et le compte à rebours
    else Date atteinte ou absente
        S-->>R: Affiche l'enveloppe à ouvrir
        R->>S: Clique sur l'enveloppe
        S-->>R: Ouvre l'enveloppe, affiche le contenu et joue la mélodie
    end
