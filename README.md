# Mode d'emploi — Yoann's French Bakery

Ce document explique comment utiliser les trois outils au quotidien. Il ne couvre pas le fonctionnement interne — seulement ce qu'il faut faire, cliquer, et pourquoi. Les règles techniques sont dans le `CLAUDE.md` de chaque dépôt.

---

## Les trois outils, en un coup d'œil

- **La boutique** (`yoannthebaker`) : ce que les clients voient. Vous n'y touchez jamais directement, sauf pour vérifier que tout s'affiche bien.
- **L'admin** (`Bakertool`) : votre outil de gestion quotidienne — commandes, clients, crédit, catalogue.
- **L'ERP** (`Bakerytools`) : recettes, ingrédients, coûts, production.

---

## Se connecter

Sur toutes les pages admin et sur l'ERP : bouton **"Connexion admin"** ou **"Se connecter avec Google"**, en haut de la page. Utilisez le même compte Google partout — c'est lui qui vous identifie comme administrateur. Une fois connecté sur un appareil, vous le restez (pas besoin de vous reconnecter à chaque ouverture, sauf déconnexion volontaire ou changement de navigateur).

Si un message dit que votre compte n'a pas accès : ce n'est pas un bug, c'est la sécurité qui fonctionne — vérifiez que vous utilisez le bon compte Google.

---

## L'ERP au quotidien

### Onglet Ingrédients

- **Consultation** (par défaut) : liste des ingrédients, prix, stock, seuil bas — tout est déjà modifiable sans passer en édition (le prix ne l'est pas, mais le stock, le seuil et l'alerte le sont).
- **Recherche** : tapez un nom en haut pour filtrer la liste — utile passé une vingtaine d'ingrédients.
- **Seuil bas** : indiquez une quantité (dans l'unité de l'ingrédient, kg ou pièces). Dès qu'un seuil est renseigné, la case "Alerte" devient automatique : elle se coche toute seule quand le stock tombe en dessous, et n'est plus cliquable. Laissez le champ vide pour revenir à un signalement manuel.
- **Mode édition** : bouton en haut ("🔒 Consultation" devient "✏️ Édition"). Permet d'ajouter, supprimer, modifier en profondeur. N'oubliez pas de cliquer **"☁️ Enregistrer sur Firebase"** — rien n'est sauvegardé automatiquement en édition.

### Onglet Coûts

- Une fiche par produit, groupées par catégorie (Pains, Viennoiseries, Autres, Recette de Base).
- **Recherche** : par nom **ou par code produit** (BUT-CRO, PAI-BAG…) — tapez le code si c'est ce que vous retenez.
- **Une fiche "Recette de Base"** (catégorie au choix, case "Vendable" décochée) sert à factoriser une pâte partagée entre plusieurs produits (ex. une même pâte pour une baguette et une version plus petite vendue séparément). Dans les fiches qui l'utilisent, ajoutez une ligne d'ingrédient de type **"Composite"** et choisissez la base dans la liste — tapez pour filtrer, pas besoin de faire défiler.
- **Choix d'un ingrédient dans une ligne** : tapez dans le champ, une liste filtrée apparaît en dessous (fonctionne comme un moteur de recherche, pas une liste déroulante classique).
- Bouton 📋 sur une fiche : la duplique — pratique pour créer une variante proche d'un produit existant.
- N'oubliez pas **"☁️ Enregistrer les fiches"** après une modification.

### Onglet Commandes

C'est ici que se passe le travail quotidien de suivi de production.

- **Recherche** en haut : filtre les cartes affichées par nom ou code — ne touche jamais aux totaux financiers, qui restent toujours calculés sur la journée entière.
- Chaque carte : quantité "Boutique" (commandes en ligne), compteur "Ajouts" (+/-) pour ce que vous ajoutez à la main, et le stock si le produit est "limité" (affichage seul).
- **📦 Mouvements de stock** : un seul panneau pour tous les produits "limités" (croissants, viennoiseries — pas le pain).
  - **➕ Fabrication** : la quantité sortie du four. Le stock visible par les clients augmente, et les ingrédients sont déduits.
  - **🛒 Sortie marché** : ce que vous emportez vendre sur place. Le stock diminue, et la quantité s'ajoute aux "Ajouts".
  - Remplissez les cases, puis validez une fois : un récapitulatif s'affiche avant l'enregistrement. Il faut être connecté en admin.

### Onglet Recettes (façonnage et pesées)

- La grille "Commandes boutique" en haut montre, pour chaque pain, ce qui est commandé pour la prochaine livraison.
- **Ajouts** : ce que vous produisez en plus. À saisir avant la pesée : ils se figent avec elle.
- **"⚖️ Pâte pesée — déduire ses ingrédients"** : à cliquer une fois la pesée faite. Ce qui arrive ensuite s'affiche à part, dans **Tardif**. "Reprendre les pesées" annule ce geste.
- **"🌾 Pâte tardive faite"** : déduit les ingrédients du tardif.
- **"✅ Clôturer la journée"** (en bas) : une fois par jour. Enregistre l'historique (CA, marge) et remet à zéro les ajouts, le tardif et les pesées. **Ne déduit aucun ingrédient** : c'est déjà fait à la pesée, au tardif et à la fabrication.

---

## L'admin au quotidien

### Commandes

- Liste filtrable par statut (**Nouvelles** / À traiter / Impayées / Toutes) et par recherche libre. Le compteur rouge indique les commandes pas encore confirmées.
- **Modifier une commande** : ouvre un panneau avec le panier, permet d'ajouter/retirer des articles, changer la date — le prix se recalcule automatiquement (même règle que la boutique).
- **➕ Nouvelle commande** : pour un client au téléphone ou en personne.
  1. Tapez son téléphone — si un compte existe, son nom/adresse se pré-remplissent, sa remise de groupe s'applique, et un champ code promo apparaît.
  2. Sans compte trouvé : tarif plein, pas de code promo — comme une commande anonyme sur le site.
  3. Ajoutez les articles, choisissez la livraison et la date.
  4. "Créer la commande" l'enregistre directement en statut **Confirmée**.
  - Le crédit client n'est pas géré depuis cet écran — passez par la page Crédit si besoin.
- **Étiquettes** : impression groupée depuis la sélection multiple de commandes.

### Clients

- Fiche par client, indexée par téléphone.
- **"Recalculer les statistiques"** : crée ou met à jour les fiches à partir des commandes, et relie à un compte celles dont le numéro de téléphone correspond.
- **"Groupes tarifaires"** : ajoute ou retire un groupe de la liste. Le groupe d'un client et sa remise se règlent dans Crédit (ci-dessous).

### Crédit

- Liste des comptes clients.
- **Groupe tarifaire** : menu déroulant (la liste vient de la page Clients), avec la remise associée. Cliquez "Appliquer" pour enregistrer les deux ensemble.
- **"Appliquer à tout le groupe"** : réapplique le même taux de remise à tous les comptes déjà dans ce groupe.

### Boutique

- Décocher « Publier » masque le produit sans effacer sa fiche ; le recocher la remet telle quelle.
- Catalogue : prix, publication, **mode de stock**.
- **`mode_stock`** : "Illimité" pour le pain (pas de stock, capacité de production uniquement) ; "Limité" pour tout ce qui a un stock réel (croissants, viennoiseries). Le champ "Stock" n'apparaît que pour les produits en mode limité.
- **Menu du marché** (en haut des paramètres) : la page ouverte par le QR code et la puce NFC du stand. Avant chaque marché, décochez ce que vous n'avez pas apporté : le produit reste affiché, grisé, avec « Not today ». Chaque case s'enregistre aussitôt. Vous pouvez y ajouter des produits vendus au stand seulement (nom et description en anglais).
- **Produit à l'honneur** (dans les paramètres) : affiche un produit en grand en haut de la boutique (nouveauté, durée limitée, précommande). Choisissez le produit, le type d'annonce, un texte en anglais et, si besoin, des dates, puis « Enregistrer ». « Programmer la suite » ajoute une annonce qui prendra le relais à sa date de début, par exemple une précommande qui passe en durée limitée. L'annonce disparaît seule après la date de fin, ou si le produit est épuisé ; le produit, lui, reste en vente dans son rayon.
- **Codes promo** (carte dans les paramètres) : active ou désactive le champ de saisie, séparément sur les commandes et sur les abonnements.
- Codes promo (onglet) : création, portée par rayon, dates de validité, limite d'usage par client (automatique, pas besoin d'y penser).

### Abonnements

- Validation des nouvelles souscriptions, suivi des échéances et des reports.

---

## Foire aux questions

**Je ne trouve pas un produit dans "Mouvements de stock".**
Il n'apparaît que pour un produit en `mode_stock: "limite"` (réglé dans Boutique). Le pain n'en a jamais.

**Le groupe tarifaire d'un client ne s'applique pas à sa commande.**
Vérifiez qu'il a bien un compte (pas juste une fiche client) — le tarif de groupe vit sur le compte, pas sur la fiche client. Si son numéro de téléphone manque sur le compte, demandez-lui de l'ajouter dans « My account » sur la boutique, puis relancez "Recalculer les statistiques" dans Clients.

**Un produit affiche un stock qui ne correspond pas à ce que j'ai en réalité.**
Le stock est partagé entre trois écrans (Boutique, Commandes admin, ERP) — un seul chiffre, jamais désynchronisé entre eux. Si le chiffre est faux, corrigez-le directement dans Boutique-admin (saisie du chiffre exact), plutôt que de chercher à comprendre quel écran "a raison".

**Je ne trouve plus la fiche "Dejeunette" (ou un produit similaire) dans l'ERP.**
Si vous avez décoché "Vendable" ou supprimé la fiche, c'est normal qu'elle disparaisse des onglets Commandes et Recettes — elle reste toujours modifiable depuis l'onglet Coûts.

**Une commande a un statut bizarre après une modification.**
Le statut ne change jamais automatiquement lors d'une modification de panier ou de date — seul un geste explicite (bouton de statut) le change.

**Le menu de l'admin affiche une bannière rouge "ce fichier ne contient pas la page attendue".**
C'est le garde-fou intégré (`admin-nav.js`) qui vous prévient qu'une page a été enregistrée par erreur sous le mauvais nom. Ne réenregistrez rien tant que ce n'est pas éclairci — l'historique GitHub du fichier permet de retrouver la bonne version.
