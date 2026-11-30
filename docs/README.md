# Projet QD : résumé des pipelines

Données : input/Data.ods. Sources : S1 Paris (Population, Consommation), S2 Evry (Population,
Consommation), S3 CSP, S4 IRIS. Les pipelines de comparaison d'approches ne sont pas décrits ici
(voir le README de leur dossier).

## 1. Complétude
Chaque pipeline calcule le taux de remplissage par attribut et le taux de tuples complets
(completude_table). Résultats consultables dans Hop, sans fichier de sortie.

| Pipeline | Table | Attributs exigés pour un tuple complet |
|---|---|---|
| Completude_S1_Consommation | Consommation_Paris | Nom_Rue, Code_Postal, NB_KW_Jour |
| Completude_S2_Consommation | Consommation_Evry | Nom_Rue, Code_Postal, NB_KW_Jour |
| Completude_S1_Population | Population_Paris | Adresse, CSP |
| Completude_S2_Population | Population_Evry | Adresse, CSP |
| Completude_S3_CSP | CSP | ID_CSP, Salair_Moyen |
| Completude_S4_Iris | IRIS | ID_Rue, ID_Ville, ID_IRIS |

## 2. Conformité (exactitude syntaxique)
Résultats consultables dans Hop, sans fichier de sortie.

| Pipeline | Table | Contrôles |
|---|---|---|
| Exactitude_Syntaxique_S1_Consommation_Paris | Consommation_Paris | N entier positif, format du code postal de Paris, kWh numérique |
| Exactitude_Syntaxique_S1_Consommation_Evry | Consommation_Evry (source S2) | N entier positif, format du code postal d'Evry, kWh numérique |
| Exactitude_Syntaxique_S1_Population_Paris | Population_Paris | espaces parasites, nom et prénom alphabétiques |
| Exactitude_Syntaxique_S2_Population_Evry | Population_Evry | espaces parasites, nom et prénom alphabétiques |

## 3. Cohérence

| Pipeline | Ce qu'il vérifie | Fichier de sortie |
|---|---|---|
| Integrite_Consommation | NB_KW_Jour rempli et strictement positif (Paris et Evry) | output/Qualite_Consommation_NB_KW_Jour.txt, output/Qualite_Consommation_Table.txt |
| Integrite_CSP | Salaire_Min <= Salair_Moyen <= Salaire_Max | output/Qualite_CSP_Table.txt |
| Coherence_Referentielle_CSP | les CSP de Population_Paris existent dans la table CSP (taux_CSP_coherent) | aucun |
| Coherence_Inter_Sources | CSP des populations présentes dans la table CSP ; rues de consommation présentes dans IRIS | aucun |
| Coherence_géographique | format des codes postaux ; accord entre code postal et ville de la rue dans IRIS | aucun |

À vérifier : dans Coherence_géographique, l'étape Calculator 2 (taux des codes postaux d'Evry)
était vide dans la version du 27/11.

## 4. Doublons (données réelles)

### Contrôles exacts (métriques d'unicité)
| Pipeline | Doublon recherché |
|---|---|
| Doublons_S1_Population, Doublons_S2_Population | même (Nom, Prénom, Adresse) ; et même ID_Personne |
| Doublons_S1_Consommation, Doublons_S2_Consommation | même ID_Adr |
| Doublons_S3_CSP | même ID_CSP |
| Doublons_S4_IRIS | même (ID_Rue, ID_Ville) |
| Doublons_Inter_Population | même (nom, prénom, code CSP) entre Paris et Evry ; taux_unicite_inter |

### Recherche approchée (sortie : output/doublons/<nom du pipeline>.csv)
M : doublon retenu. P : à vérifier.

| Pipeline | Ce qu'il signale |
|---|---|
| Approx_S1_Consommation, Approx_S2_Consommation | même numéro : même rue avec même code postal (M) ou différent (P), rues proches (P) |
| Approx_S3_CSP | libellés de CSP identiques (M) ou proches (P) |
| Approx_S4_IRIS_Rues | dans une même ville : rue répétée, avec le même IRIS ou un IRIS en conflit (M), rues proches (P) |
| Detection_Doublons_Personnes | personnes en double dans Paris, dans Evry et entre les deux |

### Règle de Detection_Doublons_Personnes
La CSP doit être identique (libellé converti en code 1 à 8).

| Nom et prénom | Adresse | Dans une même ville | Entre Paris et Evry |
|---|---|---|---|
| identiques après normalisation | indifférente | M | M |
| proches (faute, phonétique) | identique | M | P |
| proches | différente ou vide | P | P |

Une adresse différente n'écarte jamais un doublon. Le motif indique la portée
(INTRA_PARIS, INTRA_EVRY, INTER). Les codes 7 (étudiant) et 8 (retraité) sont une convention :
la table CSP s'arrête à 6. Limites : des homonymes de même CSP sont signalés à tort ; un doublon
dont la CSP diffère n'est pas trouvé.

## 5. Mappings (tables cibles)

| Pipeline | Résultat | Fichier de sortie |
|---|---|---|
| Consommation_IRIS_Paris | consommation moyenne annuelle par IRIS, Paris | output/Consommation_moyenne_annuelle_Paris.csv |
| Consommation_IRIS_Evry | consommation moyenne annuelle par IRIS, Evry | output/Consommation_moyenne_annuelle_Evry.csv |
| Consommation_CSP | consommation moyenne annuelle par CSP | output/Consommation_CSP.csv |

Les lignes écartées (code postal invalide, ville invalide, rue introuvable) sont écrites dans
output/rejets/.

## 6. Workflow

| Workflow | Enchaînement |
|---|---|
| Coherence_regle_integrite | Integrite_Consommation puis Integrite_CSP |
