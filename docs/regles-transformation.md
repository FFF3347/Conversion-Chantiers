# Règles de transformation

Ce que fait la page, exactement, à partir de l'export Power BI.

## Dédoublonnage

Doublons supprimés sur la clé **AI / BO / N° de chantier CKE /
Date Prog**, première occurrence conservée. L'ordre de l'export est
préservé dans l'onglet Global.

## Reclassification Ingénierie

Les chantiers de type Ingénierie sont reclassés selon leur libellé :

- `INGENIERIE - ER` si « ER » apparaît comme mot isolé dans le
  libellé (entouré d'espaces ou de tirets, ex. `PCO ER RFT`,
  `MDA-ER-EXT`) ;
- sinon `INGENIERIE - MOED` si le libellé contient « MOED » ;
- sinon `INGENIERIE - AI` si le libellé commence par « AI - » ;
- sinon `INGENIERIE`.

La reclassification est faite une seule fois, avant ventilation :
le type est donc cohérent entre Global et les onglets AI/TST.

## Bascule TST + RAC

Un chantier de l'AI « TST HTA Pyrénées et Landes » dont le numéro
d'affaire commence par `RAC` bascule en Ingénierie (avec le même
suffixe ER / MOED / AI déduit du libellé), même s'il était en
STANDARD. Hors TST, un STANDARD en affaire RAC reste STANDARD.

## Ventilation

- Un onglet par AI (Béarn, Bigorre, Landes, Pays Basque) avec
  uniquement ses chantiers Ingénierie.
- Onglet TST : son Ingénierie, puis un tableau « Autres » avec ses
  STANDARD et MAINTENANCE_RESEAU.
- Onglet Global : toutes les lignes dédoublonnées.
- Un seul jeu d'onglets pour la période, suffixé par les semaines
  (ex. `BEARN - S01-S03`), la semaine restant en colonne B.

## AMEO

- `Statut AMEO Programmation` conservé en colonne W, masquée.
- La date AMEO n'est attendue que pour les chantiers Ingénierie :
  pastille en vraie couleur sur le statut et sur la date
  `aff_dt_ameo_prev` (colonne X, visible) pour eux seuls — rouge
  « pas de date », orange « trop dans le futur / trop dépassée »,
  vert « AMEO OK ». Les autres types ne sont pas colorés et ne
  comptent pas dans les indicateurs AMEO du rapport.
- Colonnes manuelles décalées en Y:AC.
- Dates affichées en jj/mm/aaaa.

## Localisation sur la carte

- Référentiel embarqué : contours des départements 40, 64 et 65 et
  les 1 331 communes de ces trois départements (nom, département,
  centre), données publiques IGN / INSEE via le projet
  france-geojson (Licence Ouverte).
- La commune est recherchée dans le libellé du chantier et le
  libellé BI, accents et casse ignorés, variantes ST/SAINT et
  STE/SAINTE gérées, nom le plus long prioritaire.
- Si aucune commune n'est reconnue, le chantier est placé sur sa
  base opérationnelle (BO), en bulle cerclée en pointillés.
- Le taux de localisation à la commune est affiché sous la carte
  et recalculé avec les filtres AI / semaine.

## Indicateurs du rapport

- **Heures gamme et ressources avant dédoublonnage** : sommées sur
  toutes les lignes de l'export brut, doublons compris (colonne
  « Temps gamme (mn) » et « Nombre de ressource »), par agence,
  semaine et base opérationnelle. À ne pas confondre avec la
  charge des chantiers retenus après dédoublonnage.
- **Accès renseigné** : % de chantiers après doublons dont le
  N° d'accès est renseigné, global et par agence.
- **Consignation** : « consignation » présent dans le **libellé
  BI uniquement**, casse et accents ignorés (« Déconsignation »
  contient le mot et est donc comptée). Le Domaine UO n'entre pas
  dans cette définition.
- **BI de pré-réservation** : libellé BI contenant
  pré-réservation, toutes orthographes et casses
  (`PRE-RESERVATION`, `pré réservation`, `préréservation`…).
- **Chargé de projet manquant** : compté sur les seuls chantiers
  Ingénierie, seuls concernés ; idem pour les indicateurs AMEO.
- **AMEO, marges** : OK si `aff_dt_ameo_prev` est à ±7 jours de
  la Date Prog ; en retard si plus de 7 jours avant ; trop en
  avance si plus de 7 jours après ; sans date sinon.
- **Tendances** : mois déduit de la Date Prog ; la page accepte
  une liste annuelle complète comme une vague de quelques semaines.

## Filtres d'affichage

Type de chantier, « Chantier consignation » et « Chantier pré
réservé » se combinent (ET) et recalculent cartes KPI, carte,
ratios et sections du rapport. Le classeur téléchargé reste
toujours complet ; la comparaison vague précédente n'est pas
filtrée. La localisation à la commune est mise en cache par
libellé : changer de filtre ne relance pas la recherche.

## Confidentialité et modèle embarqué

Le modèle de classeur embarqué dans la page est vide : titre,
légende et en-têtes uniquement, aucune donnée de chantier.
L'export déposé est lu et transformé dans le navigateur, sans
aucun envoi réseau.
