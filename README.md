# CAPTAIN-QRCodeBarre

Crée des QR codes (lien, Wi-Fi, carte de visite, paiement SEPA) et des codes-barres EAN-13 ou Code 128, en PNG ou en SVG. Un outil gratuit de [Captain Soluce](https://www.captainsoluce.fr).

Sur le site : https://www.captainsoluce.fr/captain-qrcodebarre

## Fichiers

- `index.html` : l’outil complet (style, structure et script).
- `integration-odoo.html` : le code à coller dans un bloc « Embed Code » d’Odoo.

## Mise à jour

À chaque chargement, la page du site lit `index.html` sur la branche `main` et l’affiche dans un cadre isolé. Une modification de ce fichier apparaît donc sur le site en quelques minutes, sans toucher à Odoo.

## Données

Les données saisies restent dans le navigateur. Le code étant chargé depuis GitHub, GitHub reçoit l’adresse IP des visiteurs.

## Droits

Code publié pour consultation. Aucune licence de réutilisation n’est accordée à ce jour.
