# Cap Épargne

Application de budget et d'épargne (un seul fichier HTML, aucune installation).

- **Adresse** : https://quentin42qm.github.io/Immobilier-/cap-epargne/ (GitHub Pages, branche `main`)
- **Installer sur le téléphone** : ouvrir l'adresse, puis « Ajouter à l'écran d'accueil ».
- **Modifier** : éditer `app.html`, puis lancer `./build.sh` pour régénérer `index.html`.
- **Données** : stockées uniquement dans le navigateur (localStorage). Onglet *Sauvegarde* pour exporter / importer.

## Fonctions
- Revenus et dépenses avec fréquence (semaine, mois, trimestre, semestre, an) lissés au mois
- Capacité et taux d'épargne, règle 50/30/20, dépenses par poste vs repères
- Provision mensuelle pour les dépenses annuelles
- Plan d'économies chiffré (télécom, abonnements, assurances, énergie, courses, carburant, banque, sorties, vacances)
- Objectifs : épargne de précaution + projets datés, répartition conseillée par support (Livret A / LDDS / LEP / long terme)
- Projection sur 24 mois

Taux intégrés : Livret A / LDDS 1,7 %, LEP 2,5 % (du 1er août 2026 au 31 janvier 2027). À mettre à jour au 1er février 2027 (`TAUX_LIVRET` dans `app.html`).
