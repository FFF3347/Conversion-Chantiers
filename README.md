# Conversion chantiers

**Page d'accès : https://fff3347.github.io/Conversion-Chantiers/**

Outil d'aide non officiel : transforme un export Power BI
« Détails chantiers Programmés » (.xlsx) en classeur Chantiers
ventilé par AI (Béarn, Bigorre, Landes, Pays Basque, TST, Global),
dédoublonné et reclassé, prêt à publier sur Teams.

## Utilisation

1. Ouvrir la [page d'accès](https://fff3347.github.io/Conversion-Chantiers/).
2. Déposer l'export Power BI (.xlsx), par glisser-déposer ou clic.
3. Cliquer **Convertir** : le classeur `Chantiers <semaines>.xlsx`
   est téléchargé, avec le rapport de conversion à l'écran.

Le suffixe des onglets est déduit des semaines de l'export
(ex. `S01-S03`), sauf saisie manuelle dans le champ prévu.
Un export de la vague précédente peut être déposé en option pour
comparer les deux vagues.

## Rapport de conversion

Après conversion, la page affiche un rapport pensé pour un poste
de travail : cartes KPI en tête, sommaire avec ancres, sections
repliables (principales ouvertes par défaut, tout déplié à
l'impression) :

- **Carte des 3 départements** (Landes 40, Pyrénées-Atlantiques 64,
  Hautes-Pyrénées 65) : bulles par commune quand elle est reconnue
  dans le libellé du chantier, sinon par base opérationnelle
  (bulles cerclées en pointillés). Filtres par AI (clic dans la
  légende) et par semaine. Le taux de localisation à la commune
  est affiché sous la carte.
- **Territoires en retard ou trop en avance AMEO** : classement des territoires
  (AI) par chantiers Ingénierie sans date AMEO ou à surveiller.
- **Comparaison vague précédente** (si l'ancien export est déposé) :
  écarts de chantiers, de statuts AMEO et par AI.
- **Ratio AMEO par catégorie** : barres rouge / orange / vert avec
  pourcentages, pour l'ensemble, par AI, par semaine et par type.
  La date AMEO n'étant attendue que pour les chantiers Ingénierie,
  seuls ils sont comptés dans les indicateurs AMEO.
- **Consignation et pré-réservation** : cartes KPI et section en
  relief, total et % des chantiers après doublons, détail par
  agence, par semaine et par mois. Consignation = « consignation »
  dans le libellé BI uniquement (casse et accents ignorés,
  déconsignation incluse) ; pré-réservation = libellé BI contenant
  pré-réservation, toutes orthographes et casses.
- **Filtres d'affichage** : type de chantier (liste déroulante),
  case « Chantier consignation », case « Chantier pré réservé »,
  combinables (ET), avec compteur « X chantiers affichés / Y » et
  bouton Réinitialiser. Ils recalculent cartes KPI, carte, ratios
  et sections du rapport ; le fichier téléchargé reste complet et
  la comparaison vague précédente n'est pas filtrée.
- **Charge et capacité** : ressources mobilisées et heures gamme
  avant dédoublonnage, pic journalier, chantiers par jour, top
  bases opérationnelles en charge.
- **Qualité des données** : chargé de projet manquant (ingénierie
  uniquement), préparateur manquant, Agence Prog vide, accès
  renseigné, statut Signée, taux de doublons de l'export.
- **Lecture métier** : alerte AMEO ER sans date, part Ingénierie
  globale et par semaine, répartition par Domaine UO.
- **Tendances par mois et par semaine** (liste annuelle bienvenue) :
  chantiers, heures gamme avant dédoublonnage, % AMEO OK ingénierie
  et détail sans date / en retard / trop en avance, écart médian
  AMEO − Date Prog, % accès renseigné, manquants qualité, part
  Ingénierie, top communes, chantiers récurrents.
- **Répartition par type de chantier**, export de la carte en PNG
  et impression / PDF du rapport.

## Confidentialité

Traitement **100 % local dans le navigateur** : aucun envoi réseau
de l'export, aucun compte, aucune clé. Le modèle de classeur
embarqué dans la page est vide de données. Ce dépôt public ne
contient donc aucune donnée de chantier.

## Documentation

- [Mode opératoire](docs/mode-operatoire.md) ([PDF](docs/Mode-operatoire-Conversion-chantiers.pdf)) : de l'export Power BI
  à la publication Teams, pas à pas.
- [Règles de transformation](docs/regles-transformation.md) :
  dédoublonnage, reclassification Ingénierie, bascule TST+RAC,
  pastille AMEO, localisation à la commune.

## Hors ligne

`index.html` est autonome (bibliothèque, modèle vide, contours des
départements et communes embarqués) : enregistré en un seul fichier,
il fonctionne sans réseau.

## Limites connues

- La localisation à la commune repose sur le libellé : un chantier
  dont le libellé ne nomme aucune commune est placé sur sa base.
- Les colonnes manuelles remplies dans un onglet AI ne mettent pas
  l'onglet Global à jour : ce sont des copies séparées, comme dans
  le processus manuel d'origine.
- Outil d'aide non officiel : vérifier les comptages affichés avant
  publication.

## Licence

© 2026-2027 Frédéric LALANNE, titulaire des droits sur les éléments originaux de ce dépôt.

- **Code** (code source et éléments logiciels originaux) : [PolyForm Noncommercial 1.0.0](LICENSE) — utilisation, modification et redistribution à des fins **non commerciales uniquement**, dans les conditions du texte officiel reproduit dans `LICENSE`.
- **Contenus** (textes, documentation, contenus éditoriaux et visuels originaux) : [CC BY-NC-SA 4.0](LICENSE-CONTENTS.md) — attribution, usage non commercial, partage des adaptations dans les mêmes conditions (ShareAlike), texte juridique complet reproduit dans `LICENSE-CONTENTS.md`.
- Dans les fichiers mixtes (HTML), le code relève de la première licence et les contenus de la seconde.
- **Permission additionnelle du titulaire : l'usage métier interne au sein d'Enedis est autorisé**, y compris l'utilisation, la copie interne, la modification et la redistribution interne dans le cadre des missions Enedis, pour les seuls éléments originaux de Frédéric LALANNE.
- Cette permission ne couvre ni la vente, ni la prestation pour un tiers, ni l'exploitation commerciale, ni la diffusion hors Enedis. **Tout autre usage commercial est interdit sans autorisation écrite préalable de Frédéric LALANNE.**
- **Non-rétroactivité** : cette licence vaudra pour les versions diffusées à compter de la fusion de la PR qui l'introduit ; elle ne prétend pas régir rétroactivement les copies antérieures.
- Les éléments de tiers, notamment JSZip et pako embarqués dans `index.html`, ainsi que les données géographiques IGN/INSEE via france-geojson, restent soumis à leurs licences et droits respectifs, inchangés ; ils ne sont pas couverts par les licences ci-dessus.
