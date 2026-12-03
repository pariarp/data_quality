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
| output/mesures/<axe>/apres/ | mesures de contrôle après amélioration (conformité, unicité) |
| output/amelioration/<axe>/<table>.csv | tables améliorées, un dossier par axe |
| output/paires_doublons/ | paires signalées par la recherche approchée |
| output/comparaison/ | comparaison des approches de détection de doublons |
| output/mappings/ (+ rejets/) | sorties des pipelines Mappings |
| output/historique/historique_qualite.csv | historique (Historiser) |
| input/propre/<axe>/ , input/archive/<date>/<axe>/ | versions promues et archivées |

## Exécution
- Workflow_Mesure_Globale : appelle les 5 Workflow_Mesure_<Axe> puis un seul Historiser (alimente l'historique).
- Workflow_Amelioration_Globale : appelle les 4 Workflow_Amelioration_<Axe> (tables améliorées, et contrôles pour conformité et unicité).
- Workflow_Promouvoir_Versions_Ameliorees : archive input/propre/<axe> puis y copie output/amelioration/<axe> (à lancer après l'amélioration).
- Les workflows par axe restent utilisables seuls ; aucun ne lance Historiser.

## Cohérence
Les CSP sont comparées par code : libellé de Population_Paris/Evry converti en code (agricult→1, artisan/commer→2,
cadre→3, professions interm→4, employ→5, ouvrier→6), vérifié dans la table CSP ; comparaison inter-sources
seulement pour les personnes présentes dans les deux sources (clé nom|prénom) ; valeurs vides exclues des dénominateurs.

Non exécuté dans Hop : à tester après import.

## Lecture des données
Dans les pipelines de détection et d'amélioration, toutes les colonnes lues dans Data.ods sont de type String
(un texte parasite dans une colonne numérique ne bloque plus la lecture). Les contrôles numériques (kWh > 0,
Salaire_Min <= Salair_Moyen <= Salaire_Max) convertissent la valeur dans une étape JavaScript. Les pipelines
Mappings lisent encore des colonnes numériques (elles servent à des jointures et à des moyennes).
