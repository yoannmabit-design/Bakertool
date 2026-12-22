# Bakertool — admin de la boulangerie

Mode d'emploi : `README.md`. Interface en français.

## Règles critiques (communes aux dépôts de la boulangerie)

- Quatre dépôts partagent le même projet Firebase `bakertools-ae124`, région `asia-southeast1` : `yoannthebaker` (boutique), `Bakertool` (admin), `Bakerytools` (ERP), `bakery-functions` (fonctions Cloud). Toute modification de la base peut toucher les autres.
- Vérifier le dépôt et le nom du fichier avant d'enregistrer.
- Avant d'écrire dans Firestore : relire le document et conserver les champs que la page ne gère pas.
- Un produit s'identifie par son code (`BUT-CRO`, `PAI-BAG`), jamais par son nom.
- Ne jamais lancer `firebase deploy` sans `--only`. Les règles Firestore et Storage se publient à la main dans la console Firebase.
- Aucune clé secrète ni donnée client dans ce dépôt : il est public.
- Signaler un problème de structure avant de le contourner.

## Propre à ce dépôt

- Firebase modulaire 10.12.0. Ne pas y mélanger la syntaxe `db.collection()` de l'ERP.
- `promo.js`, `abo.js` et `qr.js` existent aussi dans `yoannthebaker` : toute modification se fait dans les deux dépôts. `promo.js` a aussi une copie dans `Bakerytools`.
- Après une modification de `admin-nav.js` ou d'un fichier mis en cache, augmenter `VERSION` dans `sw-admin.js`.
- `admin-nav.js` vérifie que chaque page porte le bon nom de fichier. Ne pas retirer ce contrôle.
- Le statut d'une commande ne change que par un geste explicite.
- Absence du boulanger : reporter une commande d'abonnement déjà générée, ne jamais l'annuler.

## Style de code

- HTML et JavaScript simples : pas de framework, de TypeScript ni de bundler.
- Code lisible et modifiable par Yoann seul, avec des commentaires qui expliquent le pourquoi.
- Livrer des fichiers complets, une modification testable à la fois.
- Répondre en français.
