# FEC it until you make it

Un checker de FEC avant l'import dans Odoo.

Une page web autonome (`index.html`) qui contrôle un Fichier des Écritures Comptables avant de lancer l'assistant d'import FEC d'Odoo (`l10n_fr_fec_import`). Elle reprend les contrôles de Test Compta Démat (DGFiP) et ajoute ceux qui font échouer, ou fausser sans message, l'import dans Odoo. Chaque règle Odoo a été vérifiée par un import réel dans Odoo 20 (détail : [`docs/import_fec_odoo.md`](docs/import_fec_odoo.md)).

**Aucune donnée ne sort du poste** : le fichier est lu et analysé dans le navigateur.

**En ligne : https://haurujenkins.github.io/fec-checker/**

## Utilisation

1. Ouvrir la page en ligne, ou `index.html` en local (téléchargé depuis la dernière Release).
2. Déposer le FEC (`.txt` à tabulation ou `|`, ou l'Excel dans lequel il a été collé).
3. Recommandé : dans l'encart 2 « Plan comptable de la base Odoo cible », déposer trois exports de la base, pour contrôler contre le plan comptable et les journaux réels du client :
   - Comptabilité → Configuration → Plan comptable → tout sélectionner → Actions → Exporter, avec les champs **Code, Nom du compte, Type, Actif** ;
   - le même export avec le filtre **Comptes inactifs** (Odoo masque les comptes archivés, et ce sont eux qui bloquent ; le champ Actif n'est pas mémorisé d'un export à l'autre) ;
   - Configuration → Journaux → tout sélectionner → Exporter (les champs par défaut suffisent).

   La page reconnaît ces exports toute seule (.xlsx ou .csv, en-têtes français ou techniques), en un ou plusieurs dépôts, avant ou après le FEC : le contrôle est relancé à chaque ajout. Un fichier déposé dans le mauvais encart est rangé automatiquement. Sans ces exports, elle contrôle contre le plan comptable par défaut d'Odoo 20 France.
4. Plusieurs exercices : déposer tous les FEC ensemble pour le contrôle croisé (à-nouveaux en double, numéros de pièces communs, chevauchement de périodes).
5. Après l'import : comparer le tableau « Contrôle après import » (par code de journal) avec Comptabilité → Révision → Écritures comptables, en tableau croisé par journal.

## Captures d'Odoo au survol

Chaque chemin de menu Odoo cité par la page (« Comptabilité › Configuration › Plan comptable », « Action › Désarchiver »…) est affiché comme une étiquette. Si la capture correspondante est présente dans `captures/`, elle s'affiche au survol (au toucher sur mobile). Onze captures sont fournies (Odoo 20), avec un encadré rouge sur l'endroit où cliquer ; liste : `captures/LISEZMOI.md`. Pour garder les captures hors ligne, télécharger le dépôt complet plutôt que `index.html` seul.

## Deux présentations

- **Le fichier seul** (`index.html` téléchargé depuis la dernière [Release](https://github.com/haurujenkins/fec-checker/releases/latest)) : habillage sobre, fonctionne hors ligne, sans aucun autre fichier.
- **La version en ligne** : habillage « application » (barre latérale, lecture du FEC en pleine largeur). Ajouter `?sobre` à l'adresse pour retrouver l'habillage sobre.

Les deux font exactement les mêmes contrôles et produisent le même fichier de reprise. Le FEC et les exports Odoo restent dans le navigateur et ne sont jamais envoyés ; la page charge seulement la bibliothèque de lecture Excel (cdnjs) et les polices (Google Fonts).

Le numéro de version s'affiche en bas de la page ; les nouveautés de chaque version sont dans [`docs/versions.md`](docs/versions.md).

## Ce que la page rend

- **Un verdict fiscal** : accepté ou refusé par le testeur officiel de la DGFiP (Test Compta Démat 1.00.10b), dont les contrôles sont repris fidèlement depuis son code source (en-tête, nombre de champs, champs obligatoires, montants, dates, alertes), avec les écarts à l'arrêté que ce testeur ne contrôle pas (nom du fichier, séparateur, dates inexistantes au calendrier).
- **Un verdict pour l'import Odoo** : importable tel quel, importable avec le fichier de reprise, à corriger avant import, ou FEC déconseillé en l'état. Avec un temps estimé (indicatif) et le délai client quand une correction dépend du logiciel d'origine.
- **Un parcours en étapes** et les points regroupés par endroit où agir : corrigé automatiquement, dans Odoo avant l'import, à la source, dans Odoo après l'import. Chaque point est expliqué simplement, avec la marche à suivre.
- **Un fichier de reprise pour Odoo** (pas un FEC : le FEC d'origine reste la seule pièce légale, à conserver). Il ne change ni montant, ni sens, ni date d'écriture, ni devise, n'ajoute ni ne retire aucune ligne : seulement l'écriture technique (encodage, séparateur, en-tête, guillemets, espaces, virgule décimale, dates AAAAMMJJ) et des correspondances de reprise listées ligne à ligne (codes de compte, tiers rangés dans CompteNum, code journal en collision, numéros d'écriture reconstituables, libellés vides). Contrôle d'intégrité au centime. Le fichier est réanalysé : la page affiche ce qui reste.
- **Un onglet « Lecture du FEC »** : le fichier en tableau (colonnes nommées, dates JJ/MM/AAAA, montants alignés, écritures regroupées avec leur équilibre). Les lignes et les cellules concernées par un constat sont colorées selon leur effet (bloque l'import, importé mais faussé ou à vérifier, norme DGFiP ou information). Filtres : seulement les lignes en erreur, un constat, un journal, une recherche. Chaque constat du rapport a un lien « Voir dans le FEC », et chaque ligne renvoie à l'explication dans le rapport. Tableau virtualisé (pagination au-delà de 200 000 lignes) : il reste fluide sur de gros fichiers. L'onglet ne recalcule rien : il relie chaque constat aux lignes qu'il cite.
- **Une balance d'ouverture** au format import Odoo (pièce comptable + fichier des tiers, clients et fournisseurs repris pièce par pièce) quand le FEC ne vaut pas la peine d'être corrigé. À faire valider : elle doit reprendre exactement la balance de clôture.

## Ce que la page détecte

- **Bloquant DGFiP** : en-tête, séparateur, nombre de champs, dates, montants (virgule décimale), champs obligatoires vides, écritures déséquilibrées, lignes vides.
- **Bloquant Odoo** (vérifié) : guillemet dans un champ ; compte archivé dans la base ; compte qui sera créé archivé (copié d'un voisin archivé) ; code journal déjà pris par un journal d'un autre type ; pièces déséquilibrées une fois regroupées par PieceRef quand EcritureNum est vide ; Montantdevise en EUR différent du débit/crédit (le montant est remplacé) ; à-nouveaux d'un exercice non initial ; numéros de pièces communs entre exercices ; codes de compte non réductibles à 6 chiffres ; fichier Excel.
- **À vérifier** : comportements silencieux d'Odoo (montant négatif inversé, débit+crédit compensés, lignes en double importées deux fois, devise inconnue ignorée, espaces dans JournalCode/EcritureNum, journaux de banque créés automatiquement pour les comptes 512/519/53…).

## Limites

- Comportements relevés sur Odoo 20 (SaaS, plan comptable français). Une autre version peut différer : faire un premier import sur une base de test.
- L'import FEC d'Odoo n'est pas atomique : toujours importer d'abord sur un staging ou après un backup.
- Ne remplace pas le rapport officiel de Test Compta Démat.
