# Comparaison des approches de détection de doublons (personnes)

Ce dossier sert uniquement à comparer des méthodes sur un jeu synthétique dont les vrais doublons
sont connus. Les résultats sur les données réelles sont produits ailleurs (voir docs/README.md).

Entrée : input/test_france.ods, feuille FR_2000 (2000 personnes), vérité dans la feuille
Verite_2000 (100 paires).

## Les pipelines

| Pipeline | Paires candidates | Règle de décision |
|---|---|---|
| Pop_0_toutes_paires | toutes (référence sans optimisation) | M : nom et adresse proches ; P : nom proche, adresse différente |
| Pop_1_blocking_initiale | blocking sur la 1re lettre du nom | même règle que Pop_0 |
| Pop_4_multipasses | Sorted Neighborhood, 3 passes (fenêtre 10) | même règle que Pop_0 |
| Pop_5_france | Sorted Neighborhood, 6 passes (dont phonétique, particule, adresse) | normalisation française des noms et adresses ; M : nom proche et même adresse ; P : nom proche, adresse différente |
| Detection_Doublons_test_france | Sorted Neighborhood, 6 passes, clés préfixées par la CSP | règle finale du projet : CSP identique obligatoire ; M : même nom, ou nom proche et même adresse ; P : nom proche seulement |
| Evaluation_comparaison | sans objet | compare les 5 sorties à la vérité et écrit le tableau comparatif |

Chaque détection écrit output/doublons/<nom du pipeline>.csv.
Pop_5_france écrit en plus Pop_5_france_adresses (contrôle des adresses).

## Utilisation

1. Lancer les 5 pipelines de détection.
2. Lancer Evaluation_comparaison une seule fois. Il n'y a aucun paramètre à saisir.
3. Lire output/comparaison/resultats.csv (remplacé à chaque lancement).

Si l'une des 5 sorties manque, l'évaluation échoue.

## Colonnes du tableau

- vrais_doublons : paires de la vérité (100 attendu sur chaque ligne).
- paires_M : paires retenues ; paires_M_et_P : retenues et à vérifier.
- rappel : part des vrais doublons retrouvés.
- precision : part des paires proposées qui sont de vrais doublons.
- Suffixe _M : sur les paires M seules ; _MP : sur les paires M et P.

## Résultats attendus (%)

Obtenus en rejouant les scripts hors de Hop, à confirmer avec resultats.csv.

| Méthode | Paires comparées | Rappel M | Précision M | Rappel M+P | Précision M+P |
|---|---|---|---|---|---|
| Pop_0_toutes_paires | 1 999 000 | 44 | 69,8 | 98 | 42,6 |
| Pop_1_blocking_initiale | 147 281 | 32 | 62,7 | 62 | 46,3 |
| Pop_4_multipasses | 53 865 | 38 | 66,7 | 82 | 46,9 |
| Pop_5_france | 107 730 | 87 | 100 | 99 | 47,6 |
| Detection_Doublons_test_france | 107 730 | 94 | 94 | 100 | 75,2 |

## Lecture et limites

- Pop_0 contre Pop_1 et Pop_4 : ce que l'on perd en rappel quand on compare moins de paires.
- Pop_4 contre Pop_5 : apport de la normalisation française et des passes supplémentaires.
- Pop_5 contre la règle finale : Pop_5 décide sur le nom et l'adresse, la règle finale sur le nom
  et la CSP. Deux changements sont donc mesurés ensemble.
- Le jeu est synthétique : ses variantes favorisent les traitements prévus pour elles (Pop_5, CSP).
  Ces chiffres ne mesurent pas la qualité sur Data.ods.
- Changer de taille de jeu demande de modifier l'étape de lecture de chaque détection et les 5
  étapes de lecture de la vérité. Pop_0 est déconseillé sur 15000 lignes.
