<p align="center">
  <a href="README.md"><img src="https://img.shields.io/badge/العربية-disponible-0052cc?style=for-the-badge" alt="العربية"></a>
  <a href="README.fr.md"><img src="https://img.shields.io/badge/Français-actif-2ea44f?style=for-the-badge" alt="Français"></a>
</p>

<p align="center"><img src="assets/zakaa-icon.png" width="160" alt="Icône de Zakaa"></p>
<h1 align="center">Zakaa</h1>
<p align="center"><b>Logiciel de gestion pour les commerces, en arabe et en français</b></p>

<p align="center">
  <a href="https://github.com/mohamedensaadna/zakaa-download/raw/refs/heads/main/Zakaa-Setup-1.0.0.exe">
    <img src="assets/download-button-fr.svg" width="360" alt="Télécharger Zakaa pour Windows">
  </a><br>
  <sub>Version 1.0.0 • environ 46 Mio</sub>
</p>

---

## ✨ Fonctionnalités

- 📦 **Produits et stock :** unités, emballages, prix et codes-barres, vente au détail ou en gros, alertes de stock et de péremption, ajustements.

- 🧾 **Ventes et achats :** factures, paiements complets ou partiels, remises, TVA de vente facultative, retours, annulations, devis, bons de livraison, impression et PDF.

- 👥 **Tiers et employés :** clients, fournisseurs, relevés et soldes, plafonds de crédit, dossiers employés et paies.

- 💰 **Caisse et comptes :** espèces, portefeuilles et banques, dépenses, encaissements, règlements, virements et clôture quotidienne.

- 📊 **Rapports :** indicateurs quotidiens, ventes, achats, stock, bénéfices, dépenses et soldes ; outils facultatifs de comptabilité et de zakat.

- 🔄 **Transfert de données :** import Excel et CSV avec aperçu, export des listes de produits et de stock.

- 💾 **Sauvegarde et restauration :** copies locales manuelles et automatiques, restauration SQLite, GZip ou chiffrée.

- 🔐 **Administration :** utilisateurs et permissions, journal d’audit, profil du commerce et récupération du compte administrateur.

- 🌐 **Arabe et français :** interface disponible dans les deux langues, avec l’ouguiya nouvelle (MRU) et l’ouguiya ancienne (MRO), affichables ensemble.

- 📱 **WhatsApp :** préparation d’un PDF ou d’un résumé quotidien ; l’envoi est effectué par l’utilisateur.

## 💳 Portefeuilles et comptes bancaires

Zakaa permet d’enregistrer les comptes de portefeuilles électroniques comme **Bankily**, **Masrivi**, **SEDAD**, **BIMBANK** et d’autres, ainsi que les comptes bancaires. Chaque compte possède un solde et un historique consultables dans le logiciel.

**À noter :** Zakaa n’effectue pas de paiement ni de virement dans les applications de portefeuille ou de banque. L’utilisateur réalise l’opération dans l’application du fournisseur, puis l’enregistre dans Zakaa pour suivre ses comptes.

## 📥 Passer à Zakaa depuis Excel

Si les données de votre commerce sont déjà dans Excel ou CSV, vous pouvez importer les produits, les clients et les fournisseurs pour démarrer plus facilement avec Zakaa. Selon les colonnes disponibles, l’import peut reprendre les prix et quantités actuels des produits, les coordonnées et les soldes des tiers. Le logiciel reconnaît les en-têtes en arabe, en français ou en anglais et permet de vérifier les données avant leur enregistrement. L’import est disponible pendant la configuration initiale ; l’historique des anciennes factures de vente et d’achat n’est pas importé.

## ⬇️ Installation

1. Téléchargez et ouvrez `Zakaa-Setup-1.0.0.exe`.
2. Suivez les étapes d’installation. Zakaa fonctionne sous Windows et conserve les données localement.

<details>
<summary>Vérifier l’intégrité du fichier (facultatif)</summary>

```powershell
Get-FileHash .\Zakaa-Setup-1.0.0.exe -Algorithm SHA256
```

Empreinte attendue :

```
58369655c2494ad55855e86ed52a899c5b3826552703c7a5db2558169d82a8d1
```
</details>

## 🚀 Évolutions prévues

Des versions futures sont envisagées pour un réseau local ou le cloud, avec prise en charge des téléphones mobiles. Ces options ne sont pas disponibles dans la version actuelle.

## ℹ️ À savoir

- L’essai dure 30 jours ; ensuite, l’application passe en lecture seule jusqu’à son activation.

- L’export du stock est une liste de données, pas un outil de comptage des écarts réimportable. L’affectation des paiements à des factures précises et le rapport d’ancienneté des dettes ne sont pas encore disponibles.

- Ne copiez pas uniquement le fichier de base de données pendant que l’application est ouverte ; utilisez la sauvegarde intégrée.
