# Mode opératoire — Conversion chantiers

De l'export Power BI à la publication Teams, en quelques minutes.
Outil prévu pour un poste de travail (écran de bureau).

## 1. Exporter depuis Power BI

- Rapport « Détails chantiers Programmés ».
- Période : les semaines visées, par exemple S+1 / S+2 / S+3.
- Exclure l'UO « Préparation de chantiers ».
- Exporter en Excel (.xlsx). Ne pas retoucher le fichier exporté :
  la page sait lire sa structure (lignes de filtres comprises).

## 2. Convertir

- Ouvrir https://fff3347.github.io/Conversion-Chantiers/
- Déposer l'export, cliquer **Convertir**.
- Optionnel : déposer aussi l'export de la vague précédente pour
  obtenir la comparaison, et/ou forcer le suffixe des onglets
  (sinon il est déduit des semaines, ex. `S01-S03`).
- Le classeur `Chantiers <semaines>.xlsx` est téléchargé.

## 3. Contrôler

Dans le rapport affiché après conversion (cartes KPI en tête,
sommaire avec ancres, sections repliables — les principales sont
ouvertes par défaut, à l'impression tout est déplié) :

- **Filtres d'affichage** : type de chantier, case « Chantier
  consignation », case « Chantier pré réservé », combinables,
  avec compteur « X affichés / Y ». Ils recalculent tout le
  rapport affiché, mais **le fichier téléchargé reste complet**
  et la comparaison vague précédente n'est pas filtrée.
- Comptages par onglet et total après doublons.
- Carte : répartition géographique, taux de localisation à la
  commune, filtres par AI et par semaine, fonds de carte et zoom.
- Ratio qualité AMEO des chantiers type Ingénierie (seuls
  concernés par la date AMEO), par agence, semaine et type ;
  classement des territoires en retard ou trop en avance
  (marges : OK à ±7 jours de la Date Prog).
- **Charge — heures gamme avant dédoublonnage** : total et barres
  par agence, semaine et base opérationnelle. C'est la charge de
  l'export brut, doublons compris, pas celle des chantiers retenus.
- **Accès renseigné** : % global et par agence.
- **Consignation et pré-réservation** : cartes KPI et section en
  relief, par agence, semaine et mois (définitions dans les
  règles de transformation).
- **Charge et capacité** : ressources mobilisées avant
  dédoublonnage, pic journalier, chantiers par jour, top bases.
- **Qualité des données** : chargé de projet manquant
  (Ingénierie uniquement), préparateur manquant, Agence Prog
  vide, accès renseigné, statut Signée, taux de doublons.
- **Lecture métier** : alerte AMEO ER sans date, part Ingénierie,
  répartition par Domaine UO.
- **Tendances par mois et par semaine** : avec une liste annuelle,
  courbes de charge, % AMEO OK, écart médian AMEO, accès,
  manquants, top communes, chantiers récurrents.
- Comparaison avec la vague précédente, si elle a été déposée.
- Export de la carte en PNG, impression / PDF du rapport.

Dans le classeur téléchargé :

- 6 onglets : Béarn, Bigorre, Landes, Pays Basque, TST (avec son
  tableau « Autres ») et Global.
- Colonne W « Statut AMEO Programmation » masquée, pastille colorée
  sur la date `aff_dt_ameo_prev` en colonne X.
- Colonnes manuelles Y:AC vides : Priorisation, Date de reprog,
  Commentaires, Prépa OK ?, Client prêt ?

## 4. Publier

- Renseigner les colonnes manuelles si besoin, dans l'onglet
  concerné (elles ne se recopient pas dans Global).
- Publier le classeur sur Teams Crises, comme d'habitude.

## Confidentialité

Tout se passe dans le navigateur : l'export n'est envoyé nulle
part. La page peut être utilisée hors ligne en enregistrant
`index.html` en un seul fichier.
