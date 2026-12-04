# Projet QD : organisation des pipelines, workflows et sorties

Données : input/Data.ods. Sources : S1 Paris, S2 Evry (Population, Consommation), S3 CSP, S4 IRIS.

## Convention de noms
- Mesure : `<Axe>_S<n>_<Table>` (ex. Conformite_S2_Consommation). Unicité : `Unicite_Exacte_*` / `Unicite_Approchee_*`.
- Amélioration : `Ameliorer_<Axe>_S<n>_<Table>` ; contrôle après amélioration : `Controle_apres_<Axe>_S<n>_<Table>`.
- Workflows : `Workflow_Mesure_<Axe>`, `Workflow_Mesure_Globale`, `Workflow_Amelioration_<Axe>`, `Workflow_Promouvoir_Versions_Ameliorees`.
- Le nom interne d'un pipeline = nom de son fichier.

## Dossiers de pipelines
- pipelines/Detection/{Completude, Conformite, Coherence, Unicite/Exacte, Unicite/Approchee, Historiser}
- pipelines/Amelioration/{Completude, Conformite(+Controle), Coherence, Unicite(+Controle)}
- pipelines/Mappings, pipelines/Promotion

## Dossiers de sortie
| Dossier | Contenu |
|---|---|
| output/mesures/<axe>/<table>.csv | mesures (axe;table;attribut;metrique;nb_ok;nb_total;niveau) |
| output/mesures/<axe>/apres/ | mesures de contrôle après amélioration (complétude, conformité, cohérence, unicité) |
| output/amelioration/<axe>/<table>.csv | tables améliorées, un dossier par axe |
| output/paires_doublons/ | paires signalées par la recherche approchée |
| output/comparaison/ | comparaison des approches de détection de doublons |
| output/mappings/ (+ rejets/) | sorties des pipelines Mappings |
| output/audit_mappings/ | lignes de consommation par état (utilisées, écartées) |
| output/valeurs_suspectes/ | détail et rapport des valeurs de kWh suspectes |
| output/historique/historique_qualite.csv | historique (Historiser) |
| input/propre/<axe>/ , input/archive/<date>/<axe>/ | versions promues et archivées |

## Exécution
- Workflow_Mesure_Globale : appelle les 5 Workflow_Mesure_<Axe> puis un seul Historiser (alimente l'historique).
- Workflow_Amelioration_Globale : appelle les 4 Workflow_Amelioration_<Axe> (tables améliorées, et contrôles après amélioration pour les quatre axes).
- Mappings : les 3 pipelines de pipelines/Mappings se lancent séparément.
- Avant une démonstration : mettre le jeu voulu dans input/Data.ods et vider output/ (historique compris).
- Workflow_Promouvoir_Versions_Ameliorees : archive input/propre/<axe> puis y copie output/amelioration/<axe> (à lancer après l'amélioration).
- Les workflows par axe restent utilisables seuls ; aucun ne lance Historiser.

## Cohérence
Les CSP sont comparées par code : libellé de Population_Paris/Evry converti en code (agricult→1, artisan/commer→2,
cadre→3, professions interm→4, employ→5, ouvrier→6), vérifié dans la table CSP. Deux personnes de même nom avec des CSP différentes ne sont pas comptées comme incohérentes (homonymes possibles) ;
valeurs vides exclues des dénominateurs.

## Lecture des données
Dans les pipelines de détection et d'amélioration, toutes les colonnes lues dans Data.ods sont de type String
(un texte parasite dans une colonne numérique ne bloque plus la lecture). Les contrôles numériques (kWh > 0,
Salaire_Min <= Salair_Moyen <= Salaire_Max) convertissent la valeur dans une étape JavaScript. Dans les Mappings,
NB_KW_Jour est lu en texte puis converti ; Salair_Moyen reste numérique.

## Valeurs suspectes (kWh)
Detection_Valeurs_Suspectes_Consommation : médiane et MAD par source sur les valeurs > 0 ; suspect si |z modifié| > 3,5 ;
INVALIDE si <= 0. Détail dans output/valeurs_suspectes/, mesures dans output/mesures/coherence/.

## Tables cibles (Mappings)
Consommation_IRIS_Paris, Consommation_IRIS_Evry, Consommation_CSP. Les consommations absentes, non numériques, <= 0 ou
suspectes (|z modifié| > 3,5 par source) sont exclues des moyennes. Les codes postaux suivis de zéros ou de lettres en trop sont corrigés.

## Conformité complémentaire
Conformite_Complement (sortie output/mesures/conformite/complement.csv). Valeurs admises, à valider :
CSP Paris = Agriculteur, Artisan / Commerçant, Cadre, Professions intermédiaires, Employé, Ouvrier, Etudiant, Retraité ; CSP Evry = 1 à 6.

## Unicité entre sources
Ameliorer_Unicite_Inter_Population signale (A_VERIFIER) les personnes de même nom, prénom et CSP connue présentes à Paris et à Evry. Aucune suppression.

## Complétude
Une consommation absente est estimée par la médiane de la rue ; à Evry, à défaut, par la médiane de la commune (statut ESTIME).
Aucune adresse fictive n'est ajoutée.

## Limites
- Les pipelines modifiés le 4/12/2026 n'ont pas été exécutés dans Hop au moment de la rédaction : à vérifier, puis retirer cette ligne.
- Les améliorations ne sont pas chaînées entre elles ; les Mappings n'utilisent ni la déduplication ni les imputations.
- L'écart d'échelle des kWh entre Paris et Evry n'est pas converti (unité inconnue).
- Le salaire moyen manquant n'est pas imputé dans Consommation_CSP.
- L'historique n'indique pas le jeu de données utilisé.
- Les données ne contiennent pas de date : la fraîcheur n'est pas mesurée.

## Comparaison des approches de détection de doublons (personnes)

Ce dossier sert uniquement à comparer des méthodes sur un jeu synthétique dont les vrais doublons
sont connus. Les résultats sur les données réelles sont produits ailleurs (voir plus haut).

Entrée : input/test_france.ods, feuille FR_2000 (2000 personnes), vérité dans la feuille
Verite_2000 (100 paires).

### Les pipelines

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

### Utilisation

1. Lancer les 5 pipelines de détection.
2. Lancer Evaluation_comparaison une seule fois. Il n'y a aucun paramètre à saisir.
3. Lire output/comparaison/resultats.csv (remplacé à chaque lancement).

Si l'une des 5 sorties manque, l'évaluation échoue.

### Colonnes du tableau

- vrais_doublons : paires de la vérité (100 attendu sur chaque ligne).
- paires_M : paires retenues ; paires_M_et_P : retenues et à vérifier.
- rappel : part des vrais doublons retrouvés.
- precision : part des paires proposées qui sont de vrais doublons.
- Suffixe _M : sur les paires M seules ; _MP : sur les paires M et P.

### Résultats attendus (%)

Obtenus en rejouant les scripts hors de Hop, à confirmer avec resultats.csv.

| Méthode | Paires comparées | Rappel M | Précision M | Rappel M+P | Précision M+P |
|---|---|---|---|---|---|
| Pop_0_toutes_paires | 1 999 000 | 44 | 69,8 | 98 | 42,6 |
| Pop_1_blocking_initiale | 147 281 | 32 | 62,7 | 62 | 46,3 |
| Pop_4_multipasses | 53 865 | 38 | 66,7 | 82 | 46,9 |
| Pop_5_france | 107 730 | 87 | 100 | 99 | 47,6 |
| Detection_Doublons_test_france | 107 730 | 94 | 94 | 100 | 75,2 |

### Lecture et limites

- Pop_0 contre Pop_1 et Pop_4 : ce que l'on perd en rappel quand on compare moins de paires.
- Pop_4 contre Pop_5 : apport de la normalisation française et des passes supplémentaires.
- Pop_5 contre la règle finale : Pop_5 décide sur le nom et l'adresse, la règle finale sur le nom
  et la CSP. Deux changements sont donc mesurés ensemble.
- Le jeu est synthétique : ses variantes favorisent les traitements prévus pour elles (Pop_5, CSP).
  Ces chiffres ne mesurent pas la qualité sur Data.ods.
- Changer de taille de jeu demande de modifier l'étape de lecture de chaque détection et les 5
  étapes de lecture de la vérité. Pop_0 est déconseillé sur 15000 lignes.

## Journal des changements (4/12/2026)

Non exécuté dans Hop. Vérifié : XML et liaisons, syntaxe des scripts JS, règles rejouées hors Hop sur input/Data_bulk4.ods.

### 1. Homonymes et CSP : Detection/Coherence/Coherence_S1_Population.hpl
- Avant : métrique coherence_inter_sources, clé nom|prénom, CSP Paris comparée à la CSP Evry (25/238 dans vos mesures).
- Après : métrique supprimée avec ses 8 étapes : S2_Population_Evry, Cles Evry, Personnes Evry, Meme personne cote Evry,
  Evaluer inter-sources, Totaux inter-sources, Mesure inter-sources, Colonnes inter-sources.
- Pourquoi : nom + prénom n'identifient pas une personne.
- Conservé : CSP dans le référentiel, adresse présente dans la consommation.

### 2. Mesure des rues : Coherence_S1_Consommation.hpl et Coherence_S2_Consommation.hpl
- Avant : le type de voie était retiré côté consommation mais pas côté IRIS.
- Après : même expression des deux côtés : ^\s*(rue|r\.|boulevard|bd\.?|place|square|all[eé]e|avenue)(?=\s)
  (S1, étape "Replace in string 2 2" : \s+ à la fin au lieu de (?=\s), pour ne pas laisser d'espace en tête).
- Étapes touchées : Replace in string, Replace in string 2, et les remplacements sur rue_cle (S1 : 2 2 ; S2 : 4 et 5).
- "r." est maintenant reconnu et le type n'est retiré qu'en début de nom.
- Rue trouvée, Evry : 725 -> 1739 sur 1818. Paris : 1779 inchangé.
- Le taux par tuple (code postal / ville) peut aussi changer en S2 : non recalculé.

### 3. Amélioration : Ameliorer_Coherence_S1_Consommation.hpl et S2
- Avant : liste des rues IRIS écrite en dur dans le script.
- Après : étapes ajoutées Lire IRIS, Cle IRIS, Cle rue, Chercher la rue dans IRIS ; la variable IRIS_PARIS / IRIS_EVRY est supprimée.
- Rues trouvées attendues : Paris 1779, Evry 1739 (vos sorties actuelles : 429 et 1030).

### 4. Detection_Valeurs_Suspectes_Consommation.hpl
| Point | Avant | Après |
|---|---|---|
| Lecture de NB_KW_Jour | Number | String puis conversion (virgule acceptée), statut NON_NUMERIQUE |
| Valeurs <= 0 | dans la médiane ; 175 notées OK | statut INVALIDE, exclues de la médiane et de la MAD |
| NON_EVALUABLE | compté comme correct | exclu du numérateur et du dénominateur |
| Dénominateur | toutes les valeurs remplies | OK + SUSPECT |
| Gros volumes | risque de blocage (flux séparé puis rejoint) | étapes Attendre la mediane / Attendre la MAD |
| Mesures | output/mesures/ , sans niveau | output/mesures/coherence/ , avec niveau |
| Détail et rapport | output/coherence/ | output/valeurs_suspectes/ |
| Emplacement | hors de l'archive reçue | Detection/Coherence, ajouté à Workflow_Mesure_Coherence |

Étapes ajoutées : Lire la valeur, Garder les positives, Attendre la mediane, Positives pour la MAD, Attendre la MAD.

Résultats rejoués :
| Source | OK | SUSPECT | INVALIDE | Médiane | MAD |
|---|---|---|---|---|---|
| Paris | 1029 | 130 | 126 | 15103,8 | 6839,97 |
| Evry | 788 | 102 | 51 | 18,83 | 7,25 |

Une échelle logarithmique a été essayée et non retenue : à Paris elle accepte des valeurs jusqu'à 152 000.

### 5. Documentation
docs/README.md : règle des homonymes et paragraphe sur les valeurs suspectes.

### Avant de relancer
1. Supprimer les anciens fichiers output/mesures/coherence_*.csv s'ils existent (sinon lus deux fois par Historiser).
2. L'historique garde les anciennes lignes coherence_inter_sources : les filtrer ou repartir d'un historique vide.


Non exécuté dans Hop. Les chiffres sont rejoués hors Hop sur Data_bulk4.

### 6. Mappings (Consommation_IRIS_Paris, Consommation_IRIS_Evry, Consommation_CSP)
- Avant : toutes les valeurs de kWh entraient dans la moyenne, y compris négatives et aberrantes.
- Après, pour chaque lecture de consommation : NB_KW_Jour lu en texte ; valeurs absentes, non numériques, <= 0 ou suspectes
  (|z modifié| > 3,5, médiane et MAD par source) mises à vide avant la moyenne ; les lignes sont conservées.
- Code postal : 5 chiffres valides suivis de zéros ou de lettres sont corrigés avant le filtre.
- Étapes ajoutées (suffixe Paris / Evry) : Nettoyer, Positives, Mediane, Attendre mediane, Ajouter mediane, Ecart, Ecarts, MAD,
  Attendre MAD, Ajouter MAD, Exclure suspects, Retirer colonnes de travail, Compter etats, Ecrire audit.
- Consommation_CSP : regex du code postal de Paris, "||" remplacé par "|".
- Nouveau : output/audit_mappings/ (nombre de lignes par état, avant les rejets code postal et rue).
- Effet sur la moyenne annuelle globale par source (pas par IRIS) : Paris environ 200 millions -> environ 5,0 millions.
- Reste vrai : l'écart d'échelle entre Paris et Evry n'est pas converti (unité inconnue).

### 7. Conformité : nouveau Detection/Conformite/Conformite_Complement.hpl
- Mesure CSP (Population), Adresse (Population), N, Nom_Rue, Code_Postal, NB_KW_Jour (sur valeurs renseignées) et salaires (CSP).
- Les mesures existantes ne sont pas modifiées. Sortie : output/mesures/conformite/complement.csv ; ajouté à Workflow_Mesure_Conformite.
- Hypothèses à valider : libellés Paris admis = Agriculteur, Artisan / Commerçant, Cadre, Professions intermédiaires, Employé,
  Ouvrier, Etudiant, Retraité ; codes Evry admis = 1 à 6.
- Nom_Rue : contrôle de syntaxe seulement (chiffre, _ ou ?) ; les noms tronqués ne sont pas détectés ici.

### 8. Contrôles après amélioration
- Nouveaux : Amelioration/Completude/Controle_apres_Completude.hpl et Amelioration/Coherence/Controle_apres_Coherence.hpl.
- Sorties : output/mesures/<axe>/apres/controle.csv ; ajoutés aux deux workflows d'amélioration.
- Cohérence : part des lignes sans anomalie après amélioration (à comparer avec prudence aux mesures avant, la métrique diffère).

### Non fait
- Chaînage des améliorations entre elles : les mappings appliquent seulement leur propre nettoyage (kWh, code postal),
  pas la déduplication ni les imputations.
- Salaire moyen manquant (Ouvriers) non imputé dans Consommation_CSP.
- Colonne jeu_de_donnees dans l'historique : repartir d'un historique vide pour la démonstration.
- Fraîcheur : aucune date dans les données ; à traiter dans le rapport.
- Les règles de conformité existantes comptent toujours les vides comme non conformes.


### 9. Unicité entre sources
- Nouveaux : Ameliorer_Unicite_Inter_Population et Controle_apres_Unicite_Inter_Population, ajoutés à Workflow_Amelioration_Unicite.
- Corrigé : les personnes à CSP inconnue ne sont plus marquées A_VERIFIER ; table du contrôle renommée Population_Paris_Evry_unicite_ameliore.
- Signalement seulement : aucune ligne n'est supprimée.

### 10. Complétude
- Repris : Ameliorer_Completude_S2_Consommation (médiane de la commune quand la rue n'a aucune référence ; valeur marquée ESTIME).
- Écarté : l'adresse "Evry-Courcouronnes, 91000" ajoutée dans Ameliorer_Completude_S2_Population (ancienne version conservée).

## Dernières modifications (04/12)

### Cohérence intertable des consommations
Pipeline `pipelines/Detection/Coherence/Coherence_Intertable_Echelle.hpl`, lancé par `Workflow_Mesure_Coherence`.

| Contrôle | Règle |
|---|---|
| Par adresse | NB_KW_Jour > 1000 kWh/jour = invraisemblable |
| Entre tables | médiane la plus haute / la plus basse > 10 = incohérent |

Justification des seuils (choix du projet, ajustables dans les scripts) :
- EDF indique une moyenne de 4 100 kWh par an et par foyer, soit environ 11 kWh/jour.
- 1000 kWh/jour correspond à environ 90 foyers moyens pour une seule adresse.

Valeurs calculées sur les fichiers d'entrée (hors Hop), valeurs > 0 :

| Jeu | Médiane Paris | Médiane Évry | Rapport | Paris > 1000 | Évry > 1000 |
|---|---|---|---|---|---|
| Data | 14000,8 | 8,8 | 1590 | 100 % | 0 % |
| Data_bulk1 | 14113,3 | 16,7 | 843 | 100 % | 0 % |
| Data_bulk2 | 14681,7 | 17,4 | 842 | 100 % | 0 % |
| Data_bulk3 | 14768,1 | 16,8 | 877 | 100 % | 0 % |
| Data_bulk4 | 15103,8 | 18,8 | 802 | 100 % | 0 % |

Le contrôle constate l'incohérence sans en déterminer la cause (unité, périmètre d'une adresse, erreur de la source). Aucune valeur n'est convertie.
Conséquence : `Consommation_CSP` fait la moyenne de deux sources non comparables.

Sorties : `output/coherence_intertable/` et `output/mesures/coherence/echelle_*.csv` (reprises par l'historique, niveau `intertable`).

### Historique
- Colonne `jeu_de_donnees`, remplie par le paramètre `JEU_DONNEES`.
- `Workflow_Mesure_Globale` efface les anciennes mesures avant de mesurer.
- `Workflow_Complet` : mesure, amélioration, puis historisation.
- Pour changer de jeu : renommer le fichier en `input/Data.ods` et saisir son vrai nom dans `JEU_DONNEES`.
- Historique reconstitué pour Data, Data_bulk1, Data_bulk2 (avant et après) et Data_bulk4 (avant). Data_bulk3 est à relancer.
- Tableau de bord : filtre « Jeu de données ».

### Mapping Consommation_CSP
Rejets ville S1 corrigés, étapes réorganisées, doublon du code CSP 2 supprimé.

Ces modifications n'ont pas été exécutées dans Hop.
