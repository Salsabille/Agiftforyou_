[README](README.md) | [Accueil](accueil.md) | [Guide utilisateur](utilisateur.md) | [Technique](technique.md) | [Installation](installation.md)

# Documentation technique

**Agiftforyou** fonctionne entièrement côté client (HTML5, CSS3 et JavaScript vanilla), sans backend ni base de données.

## Architecture des composants

```mermaid
flowchart TB
    subgraph UI[Interface HTML et CSS]
        H[index.html]
        C[style.css]
    end

    subgraph JS[Logique script.js]
        ST[État global S]
        DR[Canvas 240x240]
        GR[Grille broderie 21x21]
        AU[Séquenceur 6x8 et Web Audio API]
        DT[Vérification de date et minuteur]
        PK[Compression GZIP / Base64 via ?c=]
    end

    H --> ST
    C --> H
    ST --> DR
    ST --> GR
    ST --> AU
    ST --> DT
    ST --> PK
