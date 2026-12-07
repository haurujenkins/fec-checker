# L'import FEC d'Odoo 20 : ce qui bloque, ce qui passe sans rien dire

Ce que fait l'assistant d'import FEC d'Odoo 20 (module `l10n_fr_fec_import`, plan comptable français) face aux défauts courants d'un FEC. Chaque point a été vérifié par un import réel. La page signale tous ces cas ; ce document sert à comprendre ses messages.

## Avant de commencer

- Installer le module **FEC Import** (Applications). L'import standard des pièces comptables refuse les fichiers `.txt`.
- **L'import n'est pas atomique** : en cas d'erreur, les paquets déjà traités restent dans Odoo. Importer sur une base de test ou après une sauvegarde. Après un échec, supprimer ce qui a été importé avant de relancer.
- Ne pas compter sur l'option de doublons **« Mettre à jour »** : elle ajoute les lignes aux pièces existantes au lieu de les remplacer (montants doublés).
- Les pièces arrivent en brouillon ; certaines erreurs n'apparaissent qu'à la comptabilisation.

## Ce qui fait échouer l'import

**Structure du fichier** (refus immédiat) :

- séparateur autre que la tabulation ou `|` (y compris `;`, `,` et un fichier Excel) ;
- en-tête qui n'a pas exactement les noms attendus (la casse compte) ; fichier en UTF-16 ;
- ligne qui n'a pas le même nombre de champs que l'en-tête, en particulier à cause d'un **guillemet dans un libellé** (`Achat "exemple`). Message : « Certaines lignes n'ont pas le même nombre de champs que l'en-tête ».

**Valeurs** :

- date autre que AAAAMMJJ (`07/01/2025`, `2025-01-07`, fichier repassé par Excel) ou impossible (30 février, mois 00 ou 13) ;
- montant non numérique : séparateur de milliers (`1 035,46`), symbole (`35,46€`), signe en fin (`120,00-`) ;
- écriture déséquilibrée, y compris après arrondi des montants à 3 décimales. Message : « Soldes incorrects… » ;
- **EcritureNum vide** : Odoo regroupe alors les lignes par journal et PieceRef, ce qui donne souvent des pièces déséquilibrées ;
- CompteNum vide ou entouré d'espaces ; JournalCode vide ; compte à créer sans libellé ;
- **compte archivé** dans le plan comptable d'Odoo (608000, 609100, 649000…). Message : « Account codes must be unique ». Désarchiver ces comptes avant l'import.

**À la comptabilisation** :

- **compte créé archivé** : pour un code inconnu, Odoo copie le compte voisin du plan ; si ce voisin est archivé, le nouveau compte l'est aussi (608100, 649500…). Message : « Le compte … est archivé ». Désarchiver ces comptes juste après l'import, puis comptabiliser ;
- ligne à zéro portant une lettre de lettrage.

## Ce qui passe sans message, mais fausse les données

- **Montantdevise en EUR différent du débit/crédit** : la ligne est importée au montant de Montantdevise.
- **Ligne vide** dans le fichier : « Aucune donnée importée », sans erreur.
- Montant négatif : inversé (un débit de −35,46 devient un crédit de 35,46).
- Débit et crédit sur la même ligne : compensés.
- Lignes en double : toutes importées.
- Plusieurs dates dans une même écriture : seule la première est gardée.
- Devise inconnue ou inactive : ignorée, la ligne reste en EUR. Activer les devises avant l'import.
- `€` dans un fichier Windows-1252 : perdu.
- Espaces : retirés autour de JournalCode (`OD ` fusionne avec `OD`), gardés dans EcritureNum (`1 ` et `1` font deux pièces).
- Code journal déjà pris dans la base par un journal d'un autre type : les écritures y sont rattachées (par exemple un journal d'inventaire INV dans le journal de ventes INV).

## Ce qu'Odoo déduit tout seul

- **Codes de compte** : complétés ou réduits à 6 chiffres quand c'est possible (6012 → 601200, 60120000 → 601200) ; sinon créés tels quels (601A00, 401DUPONT, 512ABC001), avec le type du compte voisin.
- **Libellé des comptes créés** : enregistré en anglais seulement. En français, on voit le libellé du compte voisin du plan, parfois de sens opposé. À renommer après l'import.
- **Type des journaux créés** : déduit des écritures du premier paquet de 1 000 lignes où le journal apparaît (environ 70 % d'écritures sur 41x → Ventes, 40x → Achats, banque → Banque, sinon Divers), pas du code ni du libellé. Un journal d'achats peut donc arriver en Divers : le corriger après l'import, il le faut pour y saisir des factures.
- **Comptes de banque créés** : tout compte créé de type « Banque et caisse » (512…, 517…, 53…, 58…) ouvre un journal BNK2, BNK3…, en plus du journal de banque du FEC. Archiver les doublons.
- **Tiers** : un partenaire par CompAuxNum (premier libellé gardé, le code sert de nom si le libellé est vide). Des tiers rangés directement dans CompteNum (0XXX, 9XXX, 401DUPONT) donnent des comptes sans partenaire.
- **Lettrage** : lettre soldée → lettrage complet ; non soldée → lettrage partiel ; lettre sur une seule ligne → rien. Odoo lettre par compte et par lettre, pas par tiers : deux tiers d'un même compte avec la même lettre sont lettrés ensemble.
- **Nom des pièces** : EcritureNum brut (« 1 », « 224 »), unique par journal. Le préfixe de document de l'assistant les rend lisibles.

## Plusieurs exercices

- Sans préfixe, deux pièces de même journal et même numéro dans deux exercices sont **fusionnées**. Mettre un préfixe différent par exercice (dans l'assistant, ou par le fichier de reprise).
- Les à-nouveaux d'un exercice suivant **doublent les soldes de bilan** déjà importés. Ne garder les à-nouveaux que pour le premier exercice importé. Le résultat est reporté automatiquement par Odoo : ne pas importer de 120/129 d'ouverture en plus.
- Importer les exercices dans l'ordre chronologique.

## Le fichier de reprise n'est pas un FEC

Le FEC est la copie des écritures produite par le logiciel de l'entreprise (art. L47 A du LPF) : un fichier retouché n'est plus un FEC. La page produit donc un **fichier de reprise pour Odoo** (`…_reprise_odoo.txt`), à ne jamais remettre à l'administration.

- Il ne change ni montant, ni sens, ni date d'écriture, ni devise, et n'ajoute ni ne retire aucune ligne (sauf les lignes entièrement vides) : seulement l'écriture technique (encodage, séparateur, en-tête, guillemets, espaces, virgule décimale, dates) et des correspondances listées ligne à ligne (codes de compte, tiers, code journal, numéros d'écriture, libellés vides).
- Nombre de lignes, total débit et total crédit sont contrôlés au centime avant le téléchargement.
- Le FEC d'origine reste la pièce légale : le conserver 6 ans (L102 B LPF) et 10 ans (L123-22 du Code de commerce). Après la reprise, poser une date de verrouillage dans Odoo sur les périodes reprises.

## Testeur officiel de la DGFiP

Le verdict « Exigences fiscales » reprend les contrôles de Test Compta Démat 1.00.10b. Certains écarts passent dans Odoo mais pas chez la DGFiP (point décimal, colonnes ValidDate, DateLet, CompAuxLib ou Idevise absentes, colonnes dans le désordre), et inversement le testeur ne contrôle ni l'équilibre des écritures ni les dates impossibles : la page les signale comme « écarts à l'arrêté ». Elle ne remplace pas le rapport officiel.
