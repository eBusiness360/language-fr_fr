# Changelog — maxcode/language-fr_fr

Format : [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/), versions : [SemVer](https://semver.org/lang/fr/).

## [2.0.4] — 2026-11-30

### Ajouté
- `core.csv` : « Active filters: » (« Filtres actifs : »), titre de la barre des filtres actifs des grilles
  de l'administration. Le gabarit de `Magento_Ui` échappe les deux-points (`Active filters\\:`) ; la page
  cherche la phrase sans antislash. Affiché en français avec `maxcode/module-translation-fixes` 1.1.0 ou
  plus, qui la fait entrer dans le dictionnaire JavaScript.

### Corrigé
- `corrections-communautaire.csv` : « Selected Attributes: » devient « Attributs sélectionnés : » ; le pack
  communautaire donnait « Sélectionnez les attributs: » (sens inversé, espace insécable manquante).

## [2.0.3] — 2026-11-20

### Modifié
- Documentation : README harmonisé avec les autres modules Maxcode (bandeau centré, badges), README anglais ajouté (`README.md`) ; le français passe dans `README.fr.md`. Aucun fichier de traduction modifié.

## [2.0.2] — 2026-11-20

### Corrigé
- `corrections-communautaire.csv` : « Mettre à jour la liste d’achats » et « Partager la liste d’achats »
  (boutons de la liste d'achats, `Magento_Wishlist`) ; le pack communautaire omet l'article « la ».

### Ajouté
- `magepal.csv` : « Link Guest Order » (« Rattacher une commande invité »), libellé du lien du compte client
  déclaré dans un layout XML (`customer_account.xml` de `magepal/magento2-guest-to-customer`), donc absent de
  l'extraction des appels `__()`.

### Modifié
- Documentation : badge de version Packagist dans le README.

## [2.0.1] — 2026-10-07

### Modifié
- `composer.json` : description bilingue anglais / français (affichée telle quelle sur
  Packagist), « Magento 2 » cité dans les deux langues. Aucun fichier de traduction modifié.

## [2.0.0] — 2026-10-01

Première version publique. Elle remplace les paquets maison précédents (pack local
`app/i18n/maxcode/fr_fr`, modules `Maxcode_CoreTranslation`, `Maxcode_AmastyTranslation` et
`Maxcode_MageplazaTranslation`) : d'où la version 2.

### Ajouté
- 10 454 traductions, un fichier par éditeur, qui complètent le pack communautaire
  `community-engineering/language-fr_fr` (0.0.64 et suivantes) sans jamais l'écraser :
  - cœur Magento : `core.csv` (2 760) ;
  - Amasty (1 706), MageWorx (1 666), Magezon (745), Mageplaza (572), Anowave (440),
    Smartwave Porto (424), Xtento (414), Magefan (344), Webkul (251), PayPal Braintree (224),
    Swissup Breeze (194), Mirasvit (127), Fooman (111), Smile ElasticSuite (86), BSS (75),
    Payplug (65), Mageprince (54), MagePal (50), Aregowe (33), Baldwin (29), Yireo (21),
    Nukium GLS (18), Lyra Systempay (16), Bold (12), Fintecture (7), AVS (5), Blackbird (4).
- `corrections-communautaire.csv` : seules surcharges admises du pack communautaire, ses
  fautes avérées, chacune proposée en amont (`docs/corrections-communautaire.md`).
- Typographie française contrôlée : apostrophe `’`, espace insécable avant `: ; ! ?` et dans
  `« »`, points de suspension `…`, paramètres et balises conservés.
- Outillage de contrôle et CI : une clé déjà traduite par le pack communautaire, ou par le
  module qui l'utilise (son propre `i18n/fr_FR.csv`), reste hors du pack ; les chaînes
  comparées en dur dans du JavaScript et toute forme de secret sont refusées.

### Prérequis
- Magento 2.4 (`magento/framework` ^103.0) et `community-engineering/language-fr_fr` >= 0.0.64.
- Recommandé : `maxcode/module-translation-fixes`, pour les chaînes que Magento n'expose pas
  à la traduction.
