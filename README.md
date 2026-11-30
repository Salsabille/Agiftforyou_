# Agiftforyou

Application web interactive permettant de composer et de partager une attention personnalisée sous forme d'enveloppe virtuelle. Elle réunit une lettre, un sticker dessiné à main levée, une grille de broderie de 21x21 cases avec motifs prédéfinis, une mélodie composée sur une grille de 6x8 notes, un choix de couleur d'enveloppe et une date d'ouverture optionnelle.

Lien du site : https://salsabille.github.io/Agiftforyou_/

## Documentation du projet

* [Accueil de la documentation](accueil.md) — Vue d'ensemble, objectifs et architecture générale.
* [Guide utilisateur](utilisateur.md) — Parcours de création, scellement, ouverture et déverrouillage par date.
* [Documentation technique](technique.md) — Fonctionnement interne, encodage des données et diagrammes Mermaid.
* [Guide d'installation](installation.md) — Déploiement en local et publication sur GitHub Pages.

## Évolution et démarche

Le projet a évolué de manière itérative autour de plusieurs briques :
* Structuration du parcours en étapes : *Lettre*, *Sticker*, *Broderie* et *Mélodie*, suivies du scellement de l'enveloppe.
* Ajout de la personnalisation visuelle de l'enveloppe (8 couleurs avec variantes d'ombrage) et de la date d'ouverture sans heure.
* Mise en place de la compression et de l'encodage dans le paramètre d'URL `?c=` afin de fonctionner sans base de données ni serveur dédié.

## Analyse critique

* **Points forts :** Expérience ludique et expressive sans inscription, rendu visuel soigné et chargement rapide grâce à une architecture statique.
* **Limites actuelles :** La vérification de la date d'ouverture repose sur l'horloge de l'appareil de la personne qui ouvre le lien, et les données étant encodées dans l'URL, un cadeau très volumineux produit un lien long.
* **Pistes d'amélioration :** Ajouter davantage de motifs de broderie et d'options sonores, renforcer la validation des liens et enrichir les tests sur différents navigateurs et formats d'écran.
