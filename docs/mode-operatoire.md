# Mode opératoire — Conversion chantiers

De l'export Power BI à la publication Teams, en quelques minutes.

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

Dans le rapport affiché après conversion :

- Comptages par onglet et total après doublons.
- Carte : répartition géographique, taux de localisation à la
  commune, filtres par AI et par semaine.
- Ratio AMEO par AI, semaine et type (chantiers Ingénierie
  uniquement, seuls concernés par la date AMEO) ; classement des territoires en retard
  ou trop en avance.
- Comparaison avec la vague précédente, si elle a été déposée.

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
