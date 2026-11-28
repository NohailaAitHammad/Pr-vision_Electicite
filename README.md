# ⚡ Prévision de la consommation électrique
### De l'ingestion des données à la création d'un pipeline Machine Learning sur Microsoft Azure

<p align="center">
  <img src="https://img.shields.io/badge/Cloud-Microsoft%20Azure-0078D4?logo=microsoftazure" />
  <img src="https://img.shields.io/badge/Data%20Engineering-Azure%20Data%20Factory-blue" />
  <img src="https://img.shields.io/badge/Storage-ADLS%20Gen2-0089D6" />
  <img src="https://img.shields.io/badge/Machine%20Learning-Azure%20ML-orange" />
  <img src="https://img.shields.io/badge/Status-En%20cours-yellow" />
</p>

---

# 📌 1. Présentation du projet

## 1.1 Contexte

La consommation électrique est une donnée importante pour la gestion des réseaux énergétiques, l'optimisation des ressources et la planification de la production d'électricité.

L'objectif de ce projet est de développer une solution de prévision de la consommation électrique en utilisant des techniques de Machine Learning et les services Cloud de Microsoft Azure.

Le projet suit une approche **End-to-End**, depuis l'ingestion des données jusqu'à la préparation d'un pipeline de traitement et au développement des modèles prédictifs.

## 1.2 Objectifs

- Automatiser l'ingestion des données avec Azure Data Factory.
- Organiser les données dans Azure Data Lake Storage Gen2.
- Configurer un environnement de travail avec Azure Machine Learning.
- Préparer les données pour leur exploitation par les modèles de Machine Learning.
- Construire un pipeline de traitement dans Azure ML Designer.
- Développer et évaluer des modèles de prévision de séries temporelles.
- Mettre en place un processus reproductible et évolutif.

## 1.3 Technologies utilisées

| Technologie | Utilisation |
|---|---|
| Microsoft Azure | Infrastructure Cloud |
| Azure Data Factory | Ingestion et orchestration des données |
| Azure Data Lake Storage Gen2 | Stockage des données |
| Azure Machine Learning | Développement et exécution des pipelines ML |
| Python | Traitement et analyse des données |
| Pandas | Manipulation des données |
| Scikit-learn | Préparation et modélisation |
| Git & GitHub | Gestion du code et documentation |

---

# 🏗️ 2. Architecture globale

Le projet est organisé autour de plusieurs services Azure qui interviennent à différentes étapes du cycle de vie des données.

<p align="center">
  <img src="docs/images/01-project-architecture.png" alt="Architecture globale du projet" width="900"/>
</p>

<p align="center"><em>Figure 1 — Architecture globale de la solution de prévision électrique</em></p>

## 2.1 Flux général

```text
              Dataset CSV
                   |
                   ▼
          Azure Data Factory
             Copy Data
                   |
                   ▼
        Azure Data Lake Storage
                Gen2
                   |
                   ▼
              /raw/
           YYYY/MM/DD/
                   |
                   ▼
       Azure Machine Learning
                   |
          ┌────────┴────────┐
          ▼                 ▼
       Datastore          Data Asset
          │                 │
          └────────┬────────┘
                   ▼
           Azure ML Designer
                   |
                   ▼
             Data Profiling
                   |
                   ▼
          Data Cleaning
                   |
                   ▼
         Data Validation
                   |
                   ▼
        Feature Engineering
                   |
                   ▼
        Machine Learning
                   |
                   ▼
        Model Evaluation
                   |
                   ▼
       Electricity Forecasting
```

## 2.2 Comprendre les différentes couches

| Couche | Service | Responsabilité |
|---|---|---|
| Ingestion | Azure Data Factory | Récupérer et transférer les données |
| Stockage | ADLS Gen2 | Conserver les données brutes |
| Accès aux données | Azure ML Datastore | Connecter Azure ML au stockage |
| Gestion des données | Azure ML Data Asset | Référencer les datasets |
| Calcul | Azure ML Compute | Exécuter les traitements |
| Orchestration ML | Azure ML Designer | Organiser les composants |
| Modélisation | Scikit-learn | Entraîner et évaluer les modèles |

---

# ☁️ 3. Réalisation du projet sur Azure

# ÉTAPE 1 — Ingestion des données avec Azure Data Factory

## 🎯 Objectif

L'objectif de cette étape est de mettre en place un processus automatisé permettant de récupérer les fichiers CSV depuis leur emplacement source et de les transférer vers Azure Data Lake Storage Gen2.

Pour cela, nous allons utiliser Azure Data Factory et son activité **Copy Data**.

## 1.1 Comprendre les notions importantes

### Qu'est-ce qu'Azure Data Factory ?

Azure Data Factory (ADF) est un service Cloud permettant de créer, planifier et exécuter des flux de déplacement et de transformation de données.

Dans ce projet, ADF joue le rôle de service d'ingestion.

### Qu'est-ce qu'une activité Copy Data ?

Copy Data est une activité qui permet de transférer des données d'une source vers une destination.

Elle possède deux éléments essentiels :

- **Source :** emplacement depuis lequel les données sont récupérées.
- **Sink :** emplacement vers lequel les données sont transférées.

### Qu'est-ce qu'un Linked Service ?

Un Linked Service représente une connexion vers une ressource externe.

Exemple : connexion entre Azure Data Factory et un compte de stockage Azure.

### Qu'est-ce qu'un Dataset ?

Dans Azure Data Factory, un Dataset décrit la structure et l'emplacement des données utilisées par une activité.

Il ne contient pas nécessairement les données elles-mêmes.

## 1.2 Préparer le compte de stockage

Avant de créer le pipeline, il faut disposer d'un compte de stockage Azure compatible avec ADLS Gen2.

Si le compte n'existe pas encore :

1. Ouvrir le [portail Azure](https://portal.azure.com).
2. Rechercher **Storage accounts**.
3. Cliquer sur **Create**.
4. Sélectionner l'abonnement Azure.
5. Choisir le Resource Group du projet.
6. Définir un nom unique pour le compte.
7. Sélectionner une région autorisée par l'abonnement.
8. Choisir les paramètres de redondance adaptés au projet.
9. Dans l'onglet **Advanced**, activer **Enable hierarchical namespace**.
10. Vérifier la configuration puis cliquer sur **Review + Create**.

**Pourquoi activer Hierarchical Namespace ?**

Cette option active les fonctionnalités d'Azure Data Lake Storage Gen2, notamment l'organisation des fichiers sous forme de répertoires et la gestion des accès au niveau des répertoires.

<p align="center">
  <img src="docs/images/resource_groupe.png" alt="Création du   Resource Group" width="850"/>
</p>
<p align="center"><em>Figure 2 — Création du Resource Group</em></p>

<p align="center">
  <img src="docs/images/storage_account_search.png" alt="Création du Storage Account" width="850"/>
</p>
<p align="center">
  <img src="docs/images/creation_st_account.png" alt="Création du Storage Account" width="850"/>
</p>
<p align="center">
  <img src="docs/images/st_account_enable_hir.png" alt="Création du Storage Account" width="850"/>
</p>
<p align="center"><em>Figure 2 — Création du compte de stockage avec Hierarchical Namespace</em></p>

## 1.3 Créer le conteneur de stockage

Après la création du Storage Account :

1. Ouvrir le compte de stockage.
2. Accéder à **Data storage → Containers**.
3. Cliquer sur **+ Container**.
4. Définir le nom : `electricity-data`.
5. Conserver le niveau d'accès privé.
6. Valider la création.

Le conteneur représente l'espace principal dans lequel seront organisées les données du projet.

### Charger le fichier source

1. Ouvrir le conteneur `electricity-data`.
2. Cliquer sur **Upload**.
3. Sélectionner le fichier CSV source.
4. Vérifier que le fichier apparaît dans le conteneur.

Exemple :

```text
electricity-data/
│
└── dataset_electric.csv
```

<p align="center">
  <img src="docs/images/search_container.png" alt="Création du conteneur et chargement du CSV" width="850"/>
</p>
<p align="center">
  <img src="docs/images/creation_container.png" alt="Création du conteneur et chargement du CSV" width="850"/>
</p>

<p align="center">
  <img src="docs/images/upload_datasetcsv.png" alt="Création du conteneur et chargement du CSV" width="850"/>
</p>
<p align="center"><em>Figure 3 — Conteneur electricity-data et fichier source</em></p>

## 1.4 Créer Azure Data Factory

1. Dans le portail Azure, rechercher **Data factories**.
2. Cliquer sur **Create**.
3. Sélectionner l'abonnement.
4. Choisir le Resource Group.
5. Donner un nom à la Data Factory : **dt-factory-electricity**.
6. Choisir une région compatible avec les contraintes de l'abonnement.
7. Cliquer sur **Review + Create**.
8. Attendre la fin du déploiement.
9. Ouvrir la ressource et cliquer sur **Launch Studio**.

<p align="center">
  <img src="docs/images/search_dt_factory.png" alt="Recherche de Data Factory" width="850"/>
</p>
<p align="center">
  <img src="docs/images/create_dt_factory.png" alt="Création de Data Factory" width="850"/>
</p>
<p align="center"><em>Figure 4 — Création et ouverture d'Azure Data Factory</em></p>

## 1.5 Configurer le Linked Service

Le Linked Service permet à Data Factory de communiquer avec le compte de stockage.

Dans Azure Data Factory Studio :
0. Ouvrir Resource  **Launch studio**.
1. Ouvrir **Manage**.
2. Sélectionner **Linked services**.
3. Cliquer sur **New**.
4. Rechercher **Azure Data Lake Storage Gen2**.
5. Sélectionner le connecteur.
6. Donner le nom `LS_ADLS_Electricity`.
7. Sélectionner le compte de stockage.
8. Choisir une méthode d'authentification adaptée.
9. Configurer les informations d'authentification.
10. Cliquer sur **Test connection**.
11. Si le test réussit, cliquer sur **Create**.

**Pourquoi tester la connexion ?**

Cette vérification permet de s'assurer que Data Factory peut accéder au compte de stockage avant de configurer le transfert des données.

<p align="center">
  <img src="docs/images/create_linked_servic.png" alt="Configuration du Linked Service" width="850"/>
</p>
<p align="center"><em>Figure 5 — Configuration de la connexion entre ADF et ADLS Gen2</em></p>

## 1.6 Créer le Dataset source

Le Dataset source décrit le fichier CSV à lire.

1. Dans **Author**, ouvrir **Datasets**.
2. Cliquer sur **New dataset**.
3. Choisir **Azure Data Lake Storage Gen2**.
4. Sélectionner le format **DelimitedText**.
5. Cliquer sur Continue.
6. Sélectionner le Linked Service `LS_ADLS_Electricity`.
7. Choisir le conteneur `electricity-data`.
8. Sélectionner le fichier `dataset_electric.csv`.
9. Activer **First row as header**.
10. Vérifier le séparateur de colonnes, par exemple la virgule `,`.
11. Cliquer sur **OK**.

Nom du Dataset :

`DS_Electricity_Source`

### Vérifier la structure du CSV

Le fichier doit être lisible et présenter les colonnes attendues.

Exemple :

| Datetime | PJME_MW |
|---|---:|
| 2002-01-01 01:00:00 | 30393 |
| 2002-01-01 02:00:00 | 29133 |
| 2002-01-01 03:00:00 | 28290 |

Les valeurs ci-dessus illustrent uniquement la structure attendue.

Il faut notamment vérifier :

- La présence des en-têtes.
- Le séparateur utilisé.
- Le format des dates.
- Le format des valeurs numériques.
- La possibilité de lire le fichier sans erreur.

<p align="center">
  <img src="docs/images/create_dataset_source.png" alt="Dataset source" width="850"/>
</p>
<p align="center"><em>Figure 6 — Configuration du Dataset source</em></p>

## 1.7 Créer le Dataset destination

Le Dataset destination représente l'emplacement dans lequel les données copiées seront enregistrées.

1. Créer un nouveau Dataset.
2. Choisir **Azure Data Lake Storage Gen2**.
3. Sélectionner **DelimitedText**.
4. Utiliser le Linked Service `LS_ADLS_Electricity`.
5. Sélectionner le conteneur `electricity-data`.
6. Configurer le répertoire de destination : `raw`.
7. Définir le nom du fichier : `electricity_raw.csv`.
8. Vérifier le séparateur et les paramètres du fichier.

Nom du Dataset :

`DS_Electricity_Raw`

<p align="center">
  <img src="docs/images/create_dataset_dest.png" alt="Dataset destination" width="850"/>
</p>
<p align="center"><em>Figure 7 — Configuration du Dataset destination</em></p>

## 1.8 Créer le pipeline d'ingestion

Nous allons maintenant relier la source à la destination.

1. Dans **Author**, cliquer sur **+**.
2. Sélectionner **Pipeline**.
3. Donner le nom `PL_Electricity_Ingestion`.
4. Rechercher l'activité **Copy Data**.
5. Glisser cette activité dans le canvas.
6. Ouvrir l'activité.
7. Dans l'onglet **Source**, sélectionner `DS_Electricity_Source`.
8. Dans l'onglet **Sink**, sélectionner `DS_Electricity_Raw`.
9. Vérifier les paramètres de lecture et d'écriture.

Le pipeline doit contenir une activité Copy Data qui relie les deux datasets.
<p align="center">
  <img src="docs/images/create_pipe_copy_data.png" alt="Activité Copy Data" width="850"/>
</p>
<p align="center">
  <img src="docs/images/source_destination.png" alt="Activité Copy Data" width="850"/>
</p>
<p align="center">
  <img src="docs/images/sink_destination.png" alt="Activité Copy Data" width="850"/>
</p>

<p align="center"><em>Figure 8 — Configuration de l'activité Copy Data</em></p>

## 1.9 Publier et exécuter le pipeline

Avant l'exécution :

1. Cliquer sur **Validate** pour vérifier la configuration.
2. Corriger les erreurs éventuelles.
3. Cliquer sur **Publish All**.
4. Cliquer sur **Add Trigger → Trigger Now** pour lancer le pipeline immédiatement.
5. Accéder à **Monitor**.
6. Vérifier le statut de l'exécution.

Le statut `Succeeded` indique que l'exécution s'est terminée avec succès.

**Résultat attendu :** le fichier `electricity_raw.csv` doit être présent dans le stockage de destination.

<p align="center">
  <img src="docs/images/publish_pipe.png" alt="Activité Copy Data" width="850"/>
</p>
<p align="center">
  <img src="docs/images/pipe_run.png" alt="Activité Copy Data" width="850"/>
</p>
<p align="center"><em>Figure 9 — Résultat de l'exécution du pipeline d'ingestion</em></p>

### ✅ Critères de validation de l'étape 1

- Le compte de stockage est créé.
- Le conteneur `electricity-data` existe.
- Le fichier CSV source est accessible.
- Le Linked Service est opérationnel.
- Les deux Datasets sont correctement configurés.
- Le pipeline contient l'activité Copy Data.
- L'exécution du pipeline est réussie.
- Le fichier de sortie est présent dans ADLS Gen2.

---

# ÉTAPE 2 — Organisation du Data Lake

## 🎯 Objectif

L'objectif est d'organiser les données dans une structure claire et évolutive, en séparant les données brutes des données qui seront transformées ultérieurement.

Nous allons utiliser une organisation basée sur la date d'ingestion.

## 2.1 Comprendre la structure Raw

Dans une architecture Data Lake, le dossier `raw` représente la zone de conservation des données originales.

Les données de cette zone doivent être conservées sans modification afin de préserver une référence fiable aux fichiers reçus.

La structure demandée est :

```text
electricity-data/
│
├── dataset_electric.csv
│
└── raw/
    └── 2026/
        └── 11/
            └── 27/
                └── electricity_raw.csv
```

### Pourquoi organiser les données par date ?

Cette organisation permet :

- De conserver l'historique des ingestions.
- De distinguer les différentes exécutions.
- De faciliter la recherche des fichiers.
- De préparer une architecture adaptée aux traitements automatisés.
- D'éviter de mélanger les données provenant de différentes périodes d'ingestion.

## 2.2 Distinguer date d'ingestion et date métier

Il est important de ne pas confondre deux notions.

**Date d'ingestion :** date à laquelle le fichier est chargé dans le Data Lake.

**Date métier :** date contenue dans les données, ici la colonne `Datetime`, qui représente le moment de consommation électrique.

Par exemple, un fichier peut être ingéré le 27 novembre alors qu'il contient des mesures datant de plusieurs années.

La partition `/raw/YYYY/MM/DD/` doit ici représenter la date d'ingestion.

## 2.3 Créer la structure des répertoires

Dans Azure Storage :

1. Ouvrir le conteneur `electricity-data`.
2. Cliquer sur **Add directory**.
3. Créer le dossier `raw`.
4. Ouvrir `raw`.
5. Créer le dossier correspondant à l'année.
6. Créer le sous-dossier correspondant au mois.
7. Créer le sous-dossier correspondant au jour.

Exemple :

```text
raw/2026/11/27/
```

Le fichier CSV sera ensuite stocké dans ce répertoire.

<p align="center">
  <img src="docs/images/raw_strucure.png" alt="Organisation des dossiers Raw" width="850"/>
</p>
<p align="center"><em>Figure 10 — Organisation des données dans la zone Raw</em></p>

## 2.4 Automatiser la création des partitions avec ADF

Au lieu de créer manuellement les dossiers à chaque exécution, nous pouvons utiliser une expression dynamique dans Azure Data Factory.

Dans le Dataset destination :

1. Ouvrir le pipeline `PL_Electricity_Ingestion`.
2. Sélectionner l'activité Copy Data.
3. Accéder à la configuration du Sink.
4. Modifier le chemin du répertoire de destination en mode dynamique.
5. Utiliser l'expression suivante :

```text
@concat('raw/', formatDateTime(utcNow(), 'yyyy/MM/dd'))
```

### Comprendre l'expression

| Élément | Signification |
|---|---|
| `utcNow()` | Récupère la date et l'heure actuelles en UTC |
| `formatDateTime()` | Formate la date |
| `yyyy` | Année |
| `MM` | Mois |
| `dd` | Jour |
| `concat()` | Assemble les différentes parties du chemin |

Exemple de résultat :

```text
raw/2026/11/27/
```

Le nom du fichier peut être conservé séparément dans le Dataset destination.

**Attention :** si le même nom de fichier est utilisé pour plusieurs exécutions le même jour, il faut définir une politique d'écrasement ou utiliser un nom de fichier unique pour éviter de perdre une ingestion précédente.

<p align="center">
  <img src="docs/images/expression_dynamic.png" alt="Expression dynamique ADF" width="850"/>
</p>
<p align="center"><em>Figure 11 — Configuration dynamique du répertoire de destination</em></p>

### ✅ Critères de validation de l'étape 2

- Le répertoire `raw` existe.
- Les partitions année, mois et jour sont créées.
- La date utilisée correspond à la date d'ingestion.
- L'expression dynamique retourne le chemin attendu.
- Le fichier CSV est enregistré dans la bonne partition.

---

# ÉTAPE 3 — Configuration d'Azure Machine Learning

## 🎯 Objectif

Configurer l'environnement Azure Machine Learning pour permettre l'accès aux données stockées dans ADLS Gen2 et exécuter les futurs traitements.

Cette étape nécessite trois ressources principales :

1. Azure Machine Learning Workspace.
2. Datastore.
3. Compute Cluster.

## 3.1 Créer un Workspace Azure Machine Learning

Un Workspace est l'espace central permettant de gérer les ressources d'un projet Machine Learning.

Il permet notamment de gérer :

- Les Data Assets.
- Les Datastores.
- Les environnements.
- Les ressources de calcul.
- Les expériences et les pipelines.

### Procédure de création

1. Ouvrir le portail Azure.
2. Rechercher **Azure Machine Learning**.
3. Cliquer sur **Create**.
4. Sélectionner l'abonnement.
5. Choisir le Resource Group.
6. Donner un nom au Workspace : **Az_ML_Electricity** .
7. Sélectionner une région compatible.
8. Vérifier les ressources associées.
9. Cliquer sur **Review + Create**.
10. Attendre la fin du déploiement.
11. Ouvrir le Workspace dans Azure ML Studio.

<p align="center">
  <img src="docs/images/search_az_ml.png" alt="Workspace Azure ML" width="850"/>
</p>
<p align="center">
  <img src="docs/images/create_az_ml.png" alt="Workspace Azure ML" width="850"/>
</p>
<p align="center">
  <img src="docs/images/AZ_ML_Electricity.png" alt="Workspace Azure ML" width="850"/>
</p>
<p align="center"><em>Figure 12 — Création du Workspace Azure Machine Learning</em></p>

## 3.2 Comprendre le Datastore

Un Datastore est une ressource qui permet à Azure Machine Learning de se connecter à un emplacement de stockage externe.

Dans ce projet, le Datastore sert de pont entre le Workspace Azure ML et le compte ADLS Gen2 contenant les fichiers CSV.

Il ne copie pas nécessairement les données : il conserve les informations de connexion et de localisation.

### Création du Datastore

1. Ouvrir Azure ML Studio.
2. Sélectionner le Workspace.
3. Accéder à **Data → Datastores**.
4. Cliquer sur **Create**.
5. Donner un nom au Datastore :

`ds_electricity_raw`

6. Sélectionner le type de stockage correspondant à Azure Data Lake Storage Gen2.
7. Sélectionner le compte de stockage.
8. Sélectionner le conteneur `electricity-data`.
9. Configurer le chemin de base si nécessaire.
10. Choisir la méthode d'authentification.
11. Enregistrer la configuration.

### Authentification

Selon la configuration, le Datastore peut utiliser différentes méthodes d'authentification, notamment :

- Account Key.
- SAS Token.
- Service Principal.
- Identité managée, lorsque prise en charge et correctement configurée.

Pour une authentification avec Service Principal, il faut notamment disposer de :

- Tenant ID.
- Client ID.
- Client Secret.

Le Service Principal doit également disposer des autorisations nécessaires sur le compte de stockage.

Pour un accès en lecture aux fichiers, le rôle Azure RBAC `Storage Blob Data Reader` peut être attribué au niveau du Storage Account ou à un niveau de ressource approprié.

**Important :** le rôle attribué doit correspondre à l'identité réellement utilisée par le Datastore. Il faut également vérifier les éventuelles restrictions réseau et les autorisations de l'espace de noms hiérarchique.

<p align="center">
  <img src="docs/images/create_datastore.png" alt="Configuration du Datastore" width="850"/>
</p>
<p align="center"><em>Figure 13 — Connexion entre Azure ML et ADLS Gen2 via le Datastore</em></p>

## 3.3 Créer le Compute Cluster

Un Compute Cluster est une ressource de calcul permettant d'exécuter les traitements de Machine Learning.

Il est utilisé pour lancer les composants et les tâches du pipeline sans dépendre de la machine locale.

### Procédure de création

1. Dans Azure ML Studio, ouvrir **Compute**.
2. Sélectionner l'onglet **Compute clusters**.
3. Cliquer sur **New**.
4. Choisir une région compatible.
5. Sélectionner la taille de la machine virtuelle demandée.
6. Définir les paramètres du cluster.
7. Valider la création.

### Configuration utilisée dans le projet

| Paramètre | Valeur |
|---|---|
| Nom | `cpu-electricity-cluster` |
| Taille de VM | `Standard_DS3_v2` |
| Nombre de cœurs | 4 |
| Mémoire | 8 Go |
| Minimum de nœuds | 0 |
| Maximum de nœuds | 1 |
| Délai d'arrêt automatique | 120 secondes |

### Comprendre les paramètres

**Minimum Nodes = 0**

Le cluster peut être arrêté lorsqu'aucun traitement n'est en cours.

Cela permet de réduire les coûts de calcul.

**Maximum Nodes = 1**

Le cluster ne pourra pas dépasser un nœud de calcul dans cette configuration.

**Idle Scale-down = 120 secondes**

Après une période d'inactivité de 120 secondes, le cluster peut redescendre à zéro nœud.

**Pourquoi utiliser un Compute Cluster ?**

Il permet d'exécuter les traitements sur une ressource Cloud dédiée et de séparer l'environnement de calcul de l'environnement de développement local.

<p align="center">
  <img src="docs/images/create_cluster.png" alt="Compute Cluster" width="850"/>
</p>
<p align="center">
  <img src="docs/images/compute_cluster.png" alt="Compute Cluster" width="850"/>
</p>
<p align="center"><em>Figure 14 — Configuration du cluster de calcul Azure ML</em></p>

### ✅ Critères de validation de l'étape 3

- Le Workspace Azure ML est opérationnel.
- Le Datastore pointe vers le bon compte de stockage.
- L'accès aux données est autorisé.
- Le test de connexion du Datastore est réussi, lorsqu'il est disponible.
- Le Compute Cluster est créé.
- La configuration du calcul respecte les exigences du projet.

---

# ÉTAPE 4 — Création du Data Asset

## 🎯 Objectif

Enregistrer le fichier CSV stocké dans ADLS Gen2 comme une ressource de données réutilisable dans Azure Machine Learning.

## 4.1 Comprendre le Data Asset

Un Data Asset est une ressource enregistrée dans Azure ML qui permet de référencer un fichier ou un ensemble de données.

Il facilite la gestion et la réutilisation des données dans différents traitements et pipelines.

Il est important de distinguer :

| Ressource | Rôle |
|---|---|
| Datastore | Définit la connexion au stockage |
| Data Asset | Référence un fichier ou un ensemble de données |
| Fichier CSV | Contient les données réelles |

## 4.2 Accéder à la création du Data Asset

1. Ouvrir Azure ML Studio.
2. Sélectionner le Workspace.
3. Accéder à **Data**.
4. Ouvrir l'onglet **Data assets**.
5. Cliquer sur **Create**.

<p align="center">
  <img src="docs/images/step-14-data-assets.png" alt="Page Data Assets" width="850"/>
</p>
<p align="center"><em>Figure 15 — Accès à la gestion des Data Assets</em></p>

## 4.3 Configurer le Data Asset

Sélectionner les paramètres suivants :

**Name :**

`electricity_raw_datasett`

**Type :**

`URI_FILE`

Le type URI_FILE est adapté lorsque l'on souhaite référencer un fichier individuel.

**Source :**

Sélectionner l'option permettant d'utiliser un Datastore existant.

**Datastore :**

`ds_electricity_raw`

**Path :**

Sélectionner le fichier présent dans le Data Lake.

Exemple :

```text
raw/2026/11/27/electricity_raw.csv
```

Le chemin doit correspondre à l'emplacement réel du fichier.

## 4.4 Vérifier la ressource créée

Après la création :

1. Retourner dans **Data → Data assets**.
2. Rechercher `electricity_raw_datasett`.
3. Ouvrir la ressource.
4. Vérifier son type.
5. Vérifier le Datastore et le chemin du fichier.

Une URI Azure ML peut prendre cette forme :

```text
azureml://subscriptions/<subscription-id>/
resourcegroups/<resource-group>/
workspaces/<workspace>/
datastores/ds_electricity_raw/
paths/raw/2026/11/27/electricity_raw.csv
```

**Attention :** il faut conserver le segment `/paths/` dans l'URI. Il ne faut pas le supprimer.

Le Data Asset doit pointer vers le Datastore et le fichier réellement utilisés dans le projet.

<p align="center">
  <img src="docs/images/create_data_asset.png" alt="Détails du Data Asset" width="850"/>
</p>
<p align="center">
  <img src="docs/images/data_asset_config.png" alt="Détails du Data Asset" width="850"/>
</p>
<p align="center"><em>Figure 16 — Détails et emplacement du Data Asset enregistré</em></p>

### Vérification de l'accès aux données

La création du Data Asset ne garantit pas nécessairement que tous les traitements pourront lire le fichier.

Il faut vérifier :

- L'existence du fichier dans ADLS Gen2.
- L'exactitude du chemin.
- La configuration du Datastore.
- Les autorisations de l'identité utilisée.
- L'accès au stockage depuis le contexte d'exécution Azure ML.

### ✅ Critères de validation de l'étape 4

- Le Data Asset est créé.
- Le type URI_FILE est sélectionné.
- Le Datastore utilisé est correct.
- Le chemin du fichier est exact.
- Le fichier existe dans le conteneur.
- L'accès au fichier est correctement configuré.

---

# ÉTAPE 5 — Création du pipeline dans Azure ML Designer

## 🎯 Objectif

Créer un pipeline dans Azure Machine Learning Designer afin d'organiser les traitements de données sous forme de composants connectés.

Le pipeline permettra de construire progressivement un processus de préparation des données avant leur utilisation dans les modèles de Machine Learning.

## 5.1 Comprendre Azure ML Designer

Azure ML Designer est un outil visuel qui permet de construire des pipelines en reliant des composants.

Chaque composant représente une opération particulière.

Exemples :

- Chargement des données.
- Nettoyage des données.
- Transformation des variables.
- Entraînement d'un modèle.
- Évaluation d'un modèle.

Un pipeline permet donc d'organiser les différentes opérations et de gérer leur ordre d'exécution.

## 5.2 Créer un nouveau pipeline

1. Ouvrir Azure ML Studio.
2. Accéder à **Designer**.
3. Cliquer sur **New pipeline**.
4. Choisir le type de pipeline adapté.

Dans ce projet, le pipeline utilisé est un pipeline **Custom (v2)**.

Il est important de distinguer Designer classique et les pipelines personnalisés v2 : leurs composants et leurs modes de gestion des données ne sont pas identiques.

<p align="center">
  <img src="docs/images/create_pipeline.png" alt="Création du pipeline" width="850"/>
</p>
<p align="center"><em>Figure 17 — Création d'un nouveau pipeline Azure ML</em></p>

## 5.3 Ajouter le Data Asset au pipeline

Le Data Asset créé à l'étape précédente constitue la source de données du pipeline.

1. Ouvrir le canvas du pipeline.
2. Accéder aux ressources de données disponibles.
3. Ajouter le Data Asset `electricity_raw_datasett`.
4. Vérifier que la ressource est bien présente dans le canvas.

Le Data Asset permet de fournir le fichier CSV aux composants qui vont effectuer les traitements.

<p align="center">
  <img src="docs/images/add_data_asset.png" alt="Ajout du Data Asset" width="850"/>
</p>
<p align="center"><em>Figure 18 — Ajout du Data Asset dans le pipeline</em></p>

## 5.4 Comprendre le fonctionnement des composants personnalisés

Dans un pipeline personnalisé v2, il est possible de créer ses propres composants Python.

Un composant possède généralement :

- Des entrées (*Inputs*).
- Des sorties (*Outputs*).
- Un script Python.
- Un environnement d'exécution.
- Une commande permettant de lancer le script.

Cette approche permet de développer des traitements adaptés aux besoins du projet.

## 5.5 Créer le composant Data Profiling

Un premier composant personnalisé nommé `data_profiling` est développé pour analyser le dataset brut.

### Objectif du composant

Avant de nettoyer les données, il faut comprendre leur structure et identifier les problèmes éventuels.

Le profilage permet de répondre à plusieurs questions :

- Combien de lignes contient le dataset ?
- Combien de colonnes sont disponibles ?
- Quels sont les types des variables ?
- Existe-t-il des valeurs manquantes ?
- Existe-t-il des lignes dupliquées ?
- Quelles sont les statistiques des variables numériques ?
- Les dates sont-elles correctement interprétées ?

### Structure du composant

```text
data_profiling/
│
├── component.yaml
│
└── data_profiling.py
```

**Fichier `data_profiling.py`**

Ce script contient la logique Python qui lit le fichier CSV, analyse les données et génère un rapport JSON.

**Fichier `component.yaml`**

Ce fichier décrit le composant pour Azure ML :

- Son nom.
- Sa version.
- Ses entrées.
- Ses sorties.
- Son environnement.
- Sa commande d'exécution.

### Entrée du composant

```text
input_data
```

Type : `uri_file`

Il représente le fichier CSV à analyser.

### Sortie du composant

```text
output_report
```

Type : `uri_file`

Elle représente le rapport JSON généré par le script.

### Exemple de résultat attendu

```json
{
  "dataset_info": {
    "rows": 145366,
    "columns": 2
  },
  "columns": {
    "Datetime": {
      "dtype": "object",
      "missing_values": 0
    },
    "PJME_MW": {
      "dtype": "float64",
      "missing_values": 0
    }
  },
  "duplicates": 4
}
```

Ces valeurs sont illustratives : les résultats réels doivent être ceux obtenus lors de l'exécution sur le dataset.

## 5.6 Enregistrer le composant dans Azure ML

1. Ouvrir Azure ML Studio.
2. Accéder à **Assets → Components**.
3. Cliquer sur **New component**.
4. Choisir l'option permettant d'importer un composant depuis un fichier ZIP ou un dossier.
5. Sélectionner le package contenant `component.yaml` et `data_profiling.py`.
6. Vérifier les informations du composant.
7. Enregistrer le composant.

Après l'enregistrement, il doit apparaître dans la liste des composants disponibles.

<p align="center">
  <img src="docs/images/step-18-custom-component.png" alt="Composant Data Profiling" width="850"/>
</p>
<p align="center"><em>Figure 19 — Enregistrement du composant personnalisé Data Profiling</em></p>

## 5.7 Ajouter le composant au pipeline

1. Ouvrir le pipeline Custom v2.
2. Ajouter le composant `data_profiling`.
3. Sélectionner le composant dans le canvas.
4. Connecter le Data Asset à l'entrée `input_data`.
5. Sélectionner le Compute Cluster `cpu-electricity-cluster`.
6. Vérifier que la sortie `output_report` est configurée.

Le flux logique devient :

```text
electricity_raw_datasett
          |
          ▼
    data_profiling
          |
          ▼
     output_report
       (JSON)
```

<p align="center">
  <img src="docs/images/step-19-designer-pipeline.png" alt="Pipeline Data Profiling" width="900"/>
</p>
<p align="center"><em>Figure 20 — Connexion du Data Asset au composant Data Profiling</em></p>

## 5.8 Exécuter et vérifier le pipeline

Avant de lancer l'exécution :

1. Vérifier la connexion entre le Data Asset et le composant.
2. Vérifier les paramètres d'entrée.
3. Vérifier le Compute Cluster sélectionné.
4. Soumettre le pipeline.
5. Accéder aux détails du Job.
6. Vérifier son statut.

Les statuts possibles incluent notamment :

| Statut | Signification |
|---|---|
| Preparing | Préparation de l'exécution |
| Running | Traitement en cours |
| Completed | Exécution terminée avec succès |
| Failed | Échec de l'exécution |

Lorsque le Job est terminé avec succès :

1. Ouvrir les détails du composant.
2. Consulter ses sorties.
3. Accéder à `output_report`.
4. Vérifier la génération du fichier JSON.
5. Examiner les statistiques obtenues.

<p align="center">
  <img src="docs/images/step-20-pipeline-execution.png" alt="Exécution du pipeline" width="850"/>
</p>
<p align="center"><em>Figure 21 — Exécution du pipeline et vérification des résultats</em></p>

### ⚠️ Problèmes possibles lors du montage des données

Une erreur `Failed to mount URI` indique qu'Azure ML n'arrive pas à rendre la ressource de données accessible au composant.

Les vérifications principales sont :

1. Vérifier que le fichier existe réellement dans ADLS Gen2.
2. Vérifier le chemin du Data Asset.
3. Vérifier le Datastore associé.
4. Vérifier les autorisations de l'identité utilisée par le Datastore.
5. Vérifier les éventuelles restrictions réseau.
6. Vérifier que le Data Asset utilisé dans le pipeline est bien celui qui a été configuré.

Il faut notamment s'assurer que l'URI référence le bon Datastore :

```text
.../datastores/ds_electricity_raw/paths/raw/...
```

La présence du bon nom dans l'URI ne suffit pas à garantir que le montage fonctionnera : les permissions et l'existence du fichier doivent également être vérifiées.

### ✅ Critères de validation de l'étape 5

- Le pipeline Custom v2 est créé.
- Le Data Asset est ajouté au canvas.
- Le composant `data_profiling` est enregistré.
- Le Data Asset est connecté à `input_data`.
- Le Compute Cluster est sélectionné.
- Le pipeline est soumis.
- Le Job se termine avec le statut Completed.
- Le rapport JSON est généré et consultable.

---

# 📈 4. Étapes suivantes du projet

Après la mise en place de l'ingestion, du stockage et du premier composant de profilage, le projet continuera avec les étapes suivantes.

| Étape | Objectif |
|---|---|
| 06 — Data Cleaning | Traiter les valeurs manquantes, les doublons et les anomalies |
| 07 — Data Validation | Vérifier la qualité et la cohérence des données |
| 08 — Feature Engineering | Créer les variables temporelles et les variables retardées |
| 09 — Model Training | Entraîner plusieurs modèles de prévision |
| 10 — Model Evaluation | Comparer les performances des modèles |
| 11 — Pipeline End-to-End | Organiser et automatiser le processus complet |

## 4.1 Nettoyage des données

Le nettoyage consistera à traiter les problèmes identifiés lors du profilage.

Les opérations pourront inclure :

- Gestion des valeurs manquantes.
- Suppression des doublons.
- Vérification des dates.
- Traitement des anomalies.
- Préparation des colonnes pour la modélisation.

## 4.2 Ingénierie des variables

Pour une série temporelle, les variables pourront inclure :

- Heure.
- Jour de la semaine.
- Mois.
- Année.
- Retards de consommation (`lag_24`, `lag_168`).
- Moyennes mobiles.

## 4.3 Entraînement et évaluation

Plusieurs modèles seront étudiés et comparés à l'aide de métriques adaptées à la régression :

- MAE.
- RMSE.
- R².
- MAPE, lorsque son utilisation est pertinente.

---

# 📊 5. Suivi global de l'avancement

| Travail | Statut |
|---|---|
| Création du Storage Account | ✅ Terminé |
| Création du conteneur ADLS Gen2 | ✅ Terminé |
| Configuration d'Azure Data Factory | ✅ Terminé |
| Ingestion du fichier CSV | ✅ Terminé |
| Organisation du dossier Raw | ✅ Configuré |
| Création du Workspace Azure ML | ✅ Terminé |
| Configuration du Datastore | ✅ Configuré |
| Création du Data Asset | ✅ Terminé |
| Création du Compute Cluster | ✅ Terminé |
| Développement du Data Profiling | ✅ Terminé |
| Enregistrement du composant | ✅ Terminé |
| Exécution réussie du Data Profiling | 🔄 En cours |
| Data Cleaning | ⏳ À venir |
| Data Validation | ⏳ À venir |
| Feature Engineering | ⏳ À venir |
| Entraînement des modèles | ⏳ À venir |
| Évaluation des modèles | ⏳ À venir |
| Pipeline End-to-End | ⏳ À venir |

---

# 📚 6. Ressources et documentation

- [Documentation Azure Data Factory](https://learn.microsoft.com/azure/data-factory/)
- [Documentation Azure Data Lake Storage Gen2](https://learn.microsoft.com/azure/storage/blobs/data-lake-storage-introduction)
- [Documentation Azure Machine Learning](https://learn.microsoft.com/azure/machine-learning/)
- [Documentation Azure ML Components](https://learn.microsoft.com/azure/machine-learning/how-to-create-component-pipeline-python)
- [Documentation Pandas](https://pandas.pydata.org/docs/)
- [Documentation Scikit-learn](https://scikit-learn.org/stable/)

---

# 👩‍💻 7. À propos du projet

Projet individuel réalisé dans le cadre d'un apprentissage pratique autour de l'ingénierie des données, du Machine Learning, du Cloud Computing et du MLOps.

**Objectif final :** concevoir une solution complète, reproductible et évolutive permettant de prévoir la consommation électrique à partir de données historiques.

<p align="center">
  <strong>⚡ De la donnée brute à la prévision intelligente.</strong>
</p>