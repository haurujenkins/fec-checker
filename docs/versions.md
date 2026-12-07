# Nouveautés par version

Le numéro de la version utilisée s'affiche en bas de la page. Chaque version a sa [Release](https://github.com/haurujenkins/fec-checker/releases) avec le `index.html` à télécharger.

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
