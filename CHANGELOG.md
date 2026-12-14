# Changelog — maxcode/language-fr_fr

Format : [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/), versions : [SemVer](https://semver.org/lang/fr/).

## [2.1.4] — 2026-12-14

### Ajouté
- `core.csv` : « (%1 record) » → « (%1 élément) » et « (%1 records) » → « (%1 éléments) », fin de la question de
  confirmation des actions de masse du BO. Magento écrit ce texte en dur : les deux chaînes ne sont prises en
  compte qu'avec `maxcode/module-translation-fixes` ≥ 1.4.0.

## [2.1.3] — 2026-12-10

### Modifié
- `core.csv` : « One or more input exceptions have occurred. » → « Votre saisie comporte une ou plusieurs
  erreurs. » (au lieu de « exceptions de saisie »), message affiché en tête des erreurs de formulaire.
- `corrections-communautaire.csv` : « "%fieldName" is required. Enter and try again. » → « Le champ
  « %fieldName » est obligatoire. » (accord faux avec les libellés féminins : « "Adresse" est requis »).
  Avec `maxcode/module-translation-fixes` ≥ 1.3.0, %fieldName est le libellé du champ et non son code.

## [2.1.2] — 2026-12-07

### Ajouté
- `core.csv` : « Order Placed by Store Administrator » → « Commande passée par notre service client »,
  commentaire visible du client sur toute commande passée depuis l'administration. Magento l'enregistre
  sans traduction : la chaîne n'est prise en compte qu'avec `maxcode/module-translation-fixes` ≥ 1.2.0,
  qui la traduit à l'affichage.

## [2.1.1] — 2026-12-04

### Modifié
- `amasty.csv` : dans Amasty Sales Reps and Dealers, « Dealer » se traduit désormais « agent commercial »
  et non plus « revendeur » (39 chaînes : libellés de la boutique, du compte client, des commandes, des
  utilisateurs et de la configuration). Dans ce module, un « dealer » est un commercial rattaché à des
  clients ; « revendeur » prêtait à confusion avec les points de vente des localisateurs de magasins.

## [2.1.0] — 2026-11-30

### Ajouté
- `core.csv` : 121 chaînes du cœur que Magento traduit à l'exécution mais que son collecteur de phrases
  (`i18n:collect-phrases`, base de l'extraction du pack) ignore, faute d'attribut `translate` dans le XML
  qui les déclare. Aucun pack ne les contenait ; relevées par un audit de l'administration (122 pages).
  - types de produit du bouton « Add Product » (`product_types.xml`) ;
  - modèles d'e-mail proposés par « Load default template » (`email_templates.xml`) ;
  - entités d'import / export (`import.xml`, `export.xml`) ;
  - formulaires CAPTCHA (`config.xml`) ;
  - ressources de l'arbre des droits (`acl.xml`) ;
  - libellés, commentaires et infobulles de la configuration (`system.xml`) : inventaire, ventes,
    sécurité, CSP, 2FA, reCAPTCHA, Page Builder, Payment Services, médias…

  Les clés reprennent le texte source à l'identique, retours à la ligne et indentation compris : Magento
  ne les rogne pas (c'est pourquoi « Handles params size… » et « We will disable this feature… »,
  terminées par une espace dans la source, restaient en anglais malgré une traduction existante).
  Les chaînes identiques en français (Marketing, Options, Sources…) et les noms propres (DHL, OAuth,
  Google Pay…) ne sont pas ajoutés.
- `core.csv` : « Active filters: » (« Filtres actifs : »), titre de la barre des filtres actifs des grilles
  de l'administration. Le gabarit de `Magento_Ui` échappe les deux-points (`Active filters\\:`) ; la page
  cherche la phrase sans antislash.
- `core.csv` : « Add new value », « Enter new option », « Click to edit », « Select month », « Select year ».

Certaines de ces chaînes ne s'affichent en français qu'avec `maxcode/module-translation-fixes` 1.1.0 ou
plus, Magento les écrivant en dur ou sans `__()` : « Active filters: », les cinq dernières ci-dessus, les
formulaires CAPTCHA, ainsi que la pagination (« of %1 »), la page de démarrage et les dispositions de page,
dont la traduction existait déjà.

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
