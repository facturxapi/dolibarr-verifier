# Vérification facture électronique pour Dolibarr

[English below](#e-invoice-check-for-dolibarr)

Sur la fiche d’une facture client validée, **Vérifier avant transmission** envoie le fichier choisi
(PDF Factur-X, XML CII ou XML UBL) à FacturX API pour contrôle. Le module affiche les erreurs
et peut proposer une réparation pour un XML CII. Il ne transmet rien à votre plateforme agréée.

![Bouton sur la fiche facture](docs/screenshots/2-invoice-card-button-fr.png)

| Fichier conforme | Points bloquants | Réparation proposée |
|---|---|---|
| ![](docs/screenshots/3-check-ready-fr.png) | ![](docs/screenshots/4-check-blocking-fr.png) | ![](docs/screenshots/5-repair-preview-fr.png) |

## Installation depuis les sources

**Aucun ZIP installable n’est encore publié.** L’installation nécessite un accès aux fichiers
du serveur Dolibarr et l’extension PHP cURL.

1. Copiez le dossier [facturxverify](facturxverify/) du dépôt dans `htdocs/custom/` de Dolibarr.
   Vérifiez que le fichier `htdocs/custom/facturxverify/tab.php` existe.
2. Dans Dolibarr, activez le module de facturation, puis **Vérification facture électronique (FacturX API)**.
3. Dans la configuration du module, saisissez et enregistrez votre [clé FacturX API](https://facturxapi.com/api-key).
4. Accordez aux utilisateurs concernés les droits de lire les vérifications et de lancer un contrôle ou une réparation.

![Configuration du module](docs/screenshots/1-setup-fr.png)

Les contrôles et les réparations utilisent votre quota FacturX API.
Les captures illustrent des exemples avec une API de test.

## Tests unitaires

À la racine du dépôt, exécutez `php tests/unit/run.php`.

## Licence

GPL-3.0-or-later

---

# E-invoice check for Dolibarr

On a validated customer invoice, **Check before sending** sends the selected file (Factur-X PDF, CII XML
or UBL XML) to FacturX API for validation. The module displays errors and can suggest a repair
for CII XML. It sends nothing to your certified platform.

![Button on the invoice card](docs/screenshots/2-invoice-card-button-en.png)

| Ready | Blocking points | Proposed repair |
|---|---|---|
| ![](docs/screenshots/3-check-ready-en.png) | ![](docs/screenshots/4-check-blocking-en.png) | ![](docs/screenshots/5-repair-preview-en.png) |

## Install from source

**No installable ZIP has been published yet.** You need access to the Dolibarr server files
and the PHP cURL extension.

1. Copy the [facturxverify](facturxverify/) folder from this repository into Dolibarr’s `htdocs/custom/`.
   Check that `htdocs/custom/facturxverify/tab.php` exists.
2. In Dolibarr, enable the invoicing module, then **E-invoice check (FacturX API)**.
3. In the module settings, enter and save your [FacturX API key](https://facturxapi.com/api-key).
4. Give the relevant users permission to read checks and run a check or repair.

![Module settings](docs/screenshots/1-setup-en.png)

Checks and repairs count towards your FacturX API quota.
The screenshots show examples using a test API.

## Unit tests

Run `php tests/unit/run.php` from the repository root.

## License

GPL-3.0-or-later
