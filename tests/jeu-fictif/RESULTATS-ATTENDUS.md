# Jeu de test fictif — résultats attendus

> Données **entièrement fictives** (numéros `FIC-*` / `RAC-FIC-*`, bases
> « BO FICTIVE », libellés inventés). Aucun chantier réel, aucun agent,
> aucun chiffre de dossier. Colonnes simplifiées : seuls les champs
> utilisés par les règles de `docs/regles-transformation.md`.

## Procédure de rejeu (manuelle, navigateur)

Le code est embarqué dans `index.html` (fonctions non exportées,
modèle de classeur en base64) : pas de rejeu headless en l'état.
Rejeu de référence :

1. Fabriquer un export `.xlsx` de test reprenant les **en-têtes exacts**
   de l'export Power BI « Détails chantiers Programmés » (dont
   « Date programmée »), et y reporter les 10 lignes de
   `export-fictif.csv` dans les colonnes correspondantes, **sans
   adapter aucun libellé** : reprendre exactement les valeurs fictives
   du CSV, y compris les AI et les « BO FICTIVE A » à « BO FICTIVE E ».
   C'est ce qui rend les attendus ci-dessous déterministes. Ne jamais
   utiliser un export réel pour ce test.
2. Ouvrir la page Conversion (locale ou GitHub Pages), déposer
   l'export fictif, convertir.
3. Comparer le rapport et le classeur téléchargé aux attendus ci-dessous.
4. Noter date, version/commit de la page et écarts éventuels dans la PR
   ou le changelog. Tout écart = régression ou règle à redocumenter.

Automatisation proposée (lot séparé, décision Fred) : extraire les
fonctions pures (dédoublonnage, reclassification, AMEO, consignation /
pré-réservation, filtres) dans un module testable, générer l'export
fictif par script, comparer automatiquement.

## Résultats attendus

- **Volume** : 10 lignes brutes → **9 après dédoublonnage**
  (ligne 2 = doublon exact de la ligne 1 sur AI / BO / N° / Date Prog,
  première occurrence conservée). Taux de doublons : 1/10.
- **Reclassification Ingénierie** :
  - ligne 1 → `INGENIERIE - ER` (« ER » mot isolé) ;
  - ligne 3 → `INGENIERIE - MOED` ;
  - ligne 4 → `INGENIERIE - AI` (libellé commençant par « AI - ») ;
  - ligne 10 → `INGENIERIE` (aucun marqueur).
- **Bascule TST + RAC** : ligne 5 (TST, affaire `RAC-FIC-004`,
  STANDARD) → Ingénierie TST. Ligne 6 (hors TST, affaire RAC,
  STANDARD) → **reste STANDARD**.
- **Ventilation** (suffixe semaine déduit : S05) :
  - BEARN : lignes 1 et 10 (Ingénierie) ; ligne 6 absente (STANDARD,
    Global seulement) ;
  - BIGORRE : ligne 3 ; LANDES : ligne 4 (ligne 8 MAINTENANCE absente,
    Global seulement) ; PAYS BASQUE : ligne 7 ;
  - TST : ligne 5 en Ingénierie, ligne 9 dans le tableau « Autres » ;
  - Global : les 9 lignes dédoublonnées.
- **AMEO** (Ingénierie seulement : lignes 1, 3, 4, 5, 7, 10 = 6) :
  OK = 2 (lignes 1, 7), sans date = 2 (lignes 3, 5),
  trop en avance = 1 (ligne 4), en retard = 1 (ligne 10).
  Les lignes 6, 8, 9 ne comptent pas dans les indicateurs AMEO.
- **Consignation / pré-réservation** (libellé BI uniquement) :
  consignation = 1 (ligne 7), pré-réservation = 1 (ligne 8,
  orthographe `PRE-RESERVATION` reconnue).
- **Localisation carte** : aucun libellé ne nomme de commune réelle
  et les bases « BO FICTIVE A » à « BO FICTIVE E » ne sont pas des
  bases opérationnelles reconnues par la page → **aucun chantier
  n'est placé : la carte reste vide** (aucune bulle, ni à la commune
  ni sur une base), taux de localisation à la commune = **0 %**.
  C'est l'attendu exact du jeu fictif, pas un défaut : ne pas
  renommer les BO pour « faire apparaître » la carte, cela changerait
  le jeu et ses attendus.
- **Filtres d'affichage** : filtre type `INGENIERIE - ER` → 1 chantier
  affiché ; case consignation → 1 ; case pré-réservé → 1 ;
  combinés consignation + pré-réservé → 0. Le classeur téléchargé
  reste complet (9 lignes Global) quel que soit le filtre.
