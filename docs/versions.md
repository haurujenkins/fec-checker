# Nouveautés par version

Le numéro de la version utilisée s'affiche en bas de la page. Chaque version a sa [Release](https://github.com/haurujenkins/fec-checker/releases) avec le `index.html` à télécharger.

### v1.4 « Dev note »

Quatrième version publiée (07/12/2026). Onglet « Cas d’usage » : chaque point corrigé (tout seul ou dans la page) a un repli « Dev note », destiné aux équipes qui développent l’import FEC d’Odoo :

- Dans Odoo : le message affiché par Odoo dans ce cas (texte français, texte anglais d’origine, et qui le lève), ou « Aucun message » quand l’import passe sans rien dire en faussant les données.
- Dans le code : comment la page repère le problème et ce qu’elle transforme (règle de détection, transformation, cas limites).

### v1.3 « Importable avant tout »

Troisième version publiée (07/12/2026). La page se concentre sur ce qui empêche vraiment l'import dans Odoo, et permet de le corriger sans redemander un export au client :

- Corriger ici : les dates inexistantes ou absentes, les écritures dont le débit ne vaut pas le crédit, les codes journal mal saisis et les montants illisibles se corrigent directement dans la page, avec une suggestion (dernier jour du mois, date de l'écriture, montant qui équilibre, code journal le plus courant). Les saisies vont dans le fichier de reprise, jamais dans le FEC, et restent listées dans « Vos corrections » avec un bouton pour annuler.
- Écritures déséquilibrées : une suggestion à la fois, recalculée sur l'écart restant ; bouton « Mettre les écarts sur 471000 » (libellé « Écart à régulariser ») ; « Tout annuler » par écriture et « Retirer » sur chaque ligne ajoutée.
- Au premier plan, seulement ce qui fait refuser l'import. Ce qu'Odoo importe mais qui fausse les chiffres est replié plus bas.
- Moins de texte : plus de case à cocher avant de télécharger le fichier de reprise, balance d'ouverture montrée juste en dessous, comptes à désarchiver listés sans menu à déplier.
- Nouvel onglet « Cas d'usage » : tout ce que fait la page, en trois listes dépliables, lisible par un non-comptable.
- Version en ligne avec un habillage « application » ; le fichier seul garde l'habillage sobre.
- Constats sur les journaux en tête des listes.
- FEC partiel (rien dans le mois de clôture) signalé, avec une date de coupure conseillée pour le second FEC.
- Écritures déséquilibrées qui s'équilibrent par journal et par jour : simple information, car Odoo les importe.
- Cellule écrite sur plusieurs lignes : une seule alerte, et le fichier de reprise recolle la ligne.
- Dates JJ/MM/AAAA : plusieurs exercices bien détectés, et plus de fausse alerte de numérotation non chronologique.
- Tiers écrits « 411 DUPONT » regroupés correctement ; les lignes ajoutées gardent le libellé de l'écriture.

### v1.1

Deuxième version publiée (30/10/2026), qui corrige des fausses alertes vues sur des FEC réels et clarifie l'affichage :

- Montant en devise à zéro sans code devise : plus signalé (Odoo l'ignore). Non nul, il devient une simple note « Pour information ».
- Même numéro d'écriture pour plusieurs pièces équilibrées (paquets mensuels) : passe de « Importé, mais faussé » à « À vérifier avec le client », car les montants et les soldes restent justes.
- Temps estimé plus cohérent : les vérifications après import comptent en un seul passage, plafonné à 15 minutes.
- Bulle « i » du temps estimé réparée, et bulles du fichier de reprise et de la table de correspondance réécrites.

### v1.0

Première version publiée (28/10/2026), qui reprend tout le travail fait depuis le début du projet :

- Verdict pour Odoo en quatre niveaux, avec le temps estimé du consultant et les points à régler rangés par endroit où agir.
- Fichier de reprise prêt à importer (préfixe des numéros d'écriture, retrait des à-nouveaux, tiers regroupés sur 411100 et 401100, lettrage préfixé, TVA sur encaissements), sans jamais toucher aux montants.
- Contrôle contre le plan comptable et les journaux de la base cible, à partir des exports Odoo.
- Messages d'erreur de l'assistant d'import d'Odoo repris dans les constats.
- Onglet « Lecture du FEC » relié aux constats.
- Habillage aux couleurs d'Odoo, mode sombre et affichage mobile.
- Numéro de version en bas de page.
