<p align="center"><a href="README.md">العربية</a> | <b>Français</b></p>

<p align="center">
  <img src="assets/zakaa-icon.png" width="160" alt="Icône de Zakaa">
</p>

<h1 align="center">Zakaa</h1>

<p align="center"><b>Logiciel de bureau pour la gestion des commerces, en arabe et en français</b></p>

<p align="center">
  <a href="https://github.com/mohamedensaadna/zakaa-download/raw/refs/heads/main/Zakaa-Setup-1.0.0.exe">
    <img src="assets/download-button-fr.svg" width="360" alt="Télécharger Zakaa pour Windows">
  </a>
  <br>
  <sub>Version 1.0.0 • environ 46 Mio</sub>
</p>

---

## ✨ Présentation

Zakaa aide les commerces à gérer leurs ventes, leurs achats, leurs stocks et leur caisse. L’application de bureau pour Windows enregistre les données dans une base locale sur l’ordinateur.

## 🚀 Fonctionnalités

### 📦 Produits et stock
- Gérez les produits, les catégories, les prix, les coûts, les codes-barres et l’état des articles.
- Définissez une unité de base et des emballages personnalisés, leur quantité d’unités et leur prix propre.
- Vendez au détail ou en gros, avec un mode par défaut modifiable pour chaque ligne. Les produits et leurs emballages peuvent avoir des codes-barres distincts.
- Autorisez les quantités fractionnaires par produit, enregistrez les stocks initiaux et les ajustements, et empêchez les stocks négatifs.
- Suivez les dates de péremption par lot et recevez des alertes pour les lots expirés ou bientôt expirés.
- Les factures et devis conservent l’unité et le prix utilisés au moment de leur création.

### 🧾 Ventes, achats et documents
- Créez des factures de vente et d’achat. Enregistrez le numéro de facture fournisseur et mettez à jour le prix de vente pendant la saisie d’un achat.
- Saisissez un paiement total, partiel ou nul à la création de la facture, puis suivez et réglez le solde dû par le client ou au fournisseur.
- Encaissez en espèces, depuis un portefeuille électronique ou un compte bancaire. L’écran de vente permet de répartir le paiement entre espèces et un compte non liquide.
- Appliquez une remise en montant ou en pourcentage et activez une TVA de vente configurable. La taxe est enregistrée et sa part est prise en compte lors des retours.
- Gérez les retours de vente et d’achat. Estimez le remboursement avant d’enregistrer un retour de vente et annulez une facture par des écritures inverses.
- Créez des devis numérotés séparément, avec une date de validité facultative. Un devis ne réserve pas le stock et peut être converti une seule fois en facture après vérification du stock et du crédit.
- Émettez un bon de livraison lié à une facture. Il indique les articles, quantités et unités, sans prix ni totaux.
- Imprimez les documents avec la boîte de dialogue d’impression Windows et enregistrez les factures et devis en PDF.
- Préparez le partage d’une facture ou d’un devis via WhatsApp. L’application ouvre la conversation et prépare le fichier ; l’utilisateur l’envoie lui-même.

### 👥 Clients, fournisseurs et employés
- Gérez les clients, les fournisseurs, leurs soldes et relevés, les encaissements, paiements, dépôts et retraits.
- Un même tiers peut être client et fournisseur ; ses opérations sont regroupées dans un registre commun.
- Définissez des plafonds de crédit pour les clients et employés. Les opérations prises en charge peuvent demander l’approbation authentifiée d’un administrateur pour dépasser le plafond.
- Gérez les dossiers des employés, les fonctions et les paies mensuelles avec salaire, primes, retenues et règlement de dette.
- Payez un salaire en une fois ou par versements. Une paie peut être annulée avant le début de son paiement.

### 💰 Caisse, comptes et rapports
- Gérez la caisse, les portefeuilles électroniques et les comptes bancaires, leurs relevés et les transferts entre comptes.
- Enregistrez les dépenses, apports et retraits de capital, encaissements, règlements, prêts, dépôts, retraits et virements.
- Saisissez les commissions et taxes de portefeuille pour les opérations prises en charge. Elles sont comptabilisées en charge du commerce ou ajoutées à la dette du bénéficiaire selon le réglage choisi.
- Effectuez le rapprochement quotidien de caisse en comparant le solde attendu au montant compté ; l’écart positif ou négatif est enregistré.
- Consultez le tableau de bord quotidien : ventes, bénéfice net et nombre de factures. Le nombre de produits en stock faible est affiché selon les droits de l’utilisateur.
- Consultez les rapports de ventes, achats, stocks, bénéfices, dépenses, soldes et relevés des tiers. Un résumé de taxe est disponible au niveau du service de rapport.
- Verrouillez des périodes opérationnelles et gérez la clôture de l’exercice avec les outils réservés à l’administrateur.
- Utilisez les fonctions de comptabilité manuelle facultatives et l’outil d’aide au calcul de la zakat commerciale réservé à l’administrateur.
- Préparez un résumé quotidien textuel pour WhatsApp : factures, ventes, encaissements, dépenses, dettes et produits en stock faible, avec option d’inclure le bénéfice net.

### 🔄 Import, export et sauvegardes
- Importez produits, clients et fournisseurs depuis Excel ou CSV. Les colonnes peuvent être reconnues en arabe, français ou anglais.
- Prévisualisez l’import, choisissez les champs et la gestion des doublons, puis examinez les erreurs et avertissements avant l’enregistrement.
- Exportez les listes de produits et de stocks en CSV ou Excel. Le coût est masqué aux utilisateurs qui n’ont pas le droit de consulter le bénéfice.
- Créez des sauvegardes locales et restaurez une base SQLite, GZip ou une sauvegarde chiffrée après vérification de son intégrité.
- Une sauvegarde quotidienne est lancée au démarrage officiel et une autre est tentée à la fermeture. La sauvegarde manuelle reste disponible.

### 🔐 Langue, sécurité et licence
- Interface en arabe et en français avec prise en charge des dispositions RTL et LTR. La langue se modifie dans les paramètres du commerce.
- Comptes utilisateurs, rôles et permissions personnalisables, avec journal d’audit pour les opérations sensibles.
- Configurez le nom du commerce, ses téléphones, son adresse, l’en-tête des factures et son logo.
- Récupérez le compte administrateur avec le code de récupération affiché lors de sa création ; conservez ce code en lieu sûr hors de l’ordinateur.
- Base SQLite locale, contrôles d’intégrité et sauvegarde avant la mise à niveau du schéma.
- Essai de 30 jours, puis passage en lecture seule. L’activation utilise un fichier de licence signé, lié à l’identifiant de l’appareil et utilisable hors ligne.

## 💱 Devises et quantités

Zakaa prend en charge l’ouguiya mauritanienne nouvelle (MRU) et ancienne (MRO), avec affichage simultané facultatif. Les montants sont stockés avec une précision interne qui permet la conversion entre les deux devises. Les prix et paiements saisis doivent être des nombres entiers dans la devise choisie ; les fractions sont refusées au lieu d’être arrondies silencieusement. Les quantités fractionnaires peuvent être autorisées produit par produit. Certaines commissions et taxes opérationnelles de portefeuille gardent leur précision fractionnaire.

## ⬇️ Installation

1. Cliquez sur le bouton de téléchargement ci-dessus.
2. Ouvrez `Zakaa-Setup-1.0.0.exe`.
3. Suivez les étapes d’installation.

<details>
<summary>Vérifier l’intégrité du fichier (facultatif)</summary>

Exécutez cette commande dans PowerShell, depuis le dossier des téléchargements :

```powershell
Get-FileHash .\Zakaa-Setup-1.0.0.exe -Algorithm SHA256
```

Le résultat doit correspondre à cette empreinte (la casse n’a pas d’importance) :

```
58369655c2494ad55855e86ed52a899c5b3826552703c7a5db2558169d82a8d1
```
</details>

## ℹ️ Limites actuelles

- Le partage WhatsApp prépare le document ou le texte ; l’application ne les envoie pas automatiquement.
- L’export des produits et du stock fournit une liste de données, pas une feuille d’inventaire des écarts réimportable.
- L’affectation des paiements généraux à des factures précises et le rapport d’ancienneté des dettes ne sont pas encore disponibles.
- Utilisez la fonction de sauvegarde intégrée ; ne copiez pas uniquement le fichier de base de données pendant que l’application est ouverte.
