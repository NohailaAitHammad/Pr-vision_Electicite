# ⚡ Prévision de la consommation électrique
### De l'ingestion des données à un pipeline Machine Learning end-to-end sur Microsoft Azure

<p align="center">
  <img src="https://img.shields.io/badge/Cloud-Microsoft%20Azure-0078D4?logo=microsoftazure" />
  <img src="https://img.shields.io/badge/Data%20Engineering-Azure%20Data%20Factory-blue" />
  <img src="https://img.shields.io/badge/Storage-ADLS%20Gen2-0089D6" />
  <img src="https://img.shields.io/badge/Machine%20Learning-Azure%20ML%20Designer-orange" />
  <img src="https://img.shields.io/badge/RGPD-North%20Europe-green" />
</p>

---

# 📌 1. Présentation du projet

## 1.1 Contexte

La consommation électrique est une donnée clé pour la gestion des réseaux énergétiques, l'optimisation des ressources et la planification de la production.

Ce projet, réalisé en tant que développeur IA dans une entreprise fintech, consiste à concevoir un **pipeline end-to-end de données et de Machine Learning sur Microsoft Azure** pour prévoir la consommation électrique, dans le respect du **RGPD**.

La **Phase 1** (exploration et modélisation avec Python) est documentée dans le notebook du dépôt. Ce document décrit la **Phase 2 : la mise en place du pipeline sur Azure**.

## 1.2 Objectifs

- Automatiser l'ingestion des données avec **Azure Data Factory**.
- Organiser les données dans **Azure Data Lake Storage Gen2** (zone `raw` horodatée).
- Configurer **Azure Machine Learning** (workspace, datastore, compute cluster).
- Construire dans **Azure ML Designer** un pipeline de nettoyage, de feature engineering, d'entraînement et d'évaluation.
- **Enregistrer le modèle** et créer un **pipeline d'inférence temps réel**.
- Garantir un processus reproductible, sécurisé et conforme au RGPD.

## 1.3 Technologies utilisées

| Technologie | Utilisation |
|---|---|
| Microsoft Azure (région **North Europe**) | Infrastructure Cloud |
| Azure Data Factory | Ingestion et orchestration |
| Azure Data Lake Storage Gen2 | Stockage des données |
| Azure Machine Learning + Designer | Prétraitement, entraînement, évaluation |
| Python, Pandas, Scikit-learn | Phase 1 et scripts du pipeline |
| SDK Python Azure ML v2 | Bonus |
| Git & GitHub | Gestion du code et documentation |

## 1.4 Jeu de données

Fichier CSV horaire de consommation électrique (`dataset_electric.csv`) :

| Colonne | Type | Description |
|---|---|---|
| `Datetime` | datetime | Horodatage de la mesure (pas horaire) |
| `PJME_MW` | float | Consommation électrique en mégawatts (**variable cible**) |

---

# 🏗️ 2. Architecture globale

<p align="center">
  <img src="docs/images/01-project-architecture.png" alt="Architecture globale du projet" width="900"/>
</p>
<p align="center"><em>Figure 1 — Architecture globale de la solution de prévision électrique</em></p>

## 2.1 Flux général

```text
 Dataset CSV
      |
      ▼
 Azure Data Factory (Copy Data)
      |
      ▼
 ADLS Gen2  ──►  /raw/YYYY/MM/DD/electricity_raw.csv
      |
      ▼
 Azure ML : Datastore ──► Data Asset
      |
      ▼
 Azure ML Designer (pipeline d'entraînement)
   Summarize Data
   Clean Missing Data ► Remove Duplicate Rows ► Edit Metadata
   Execute Python Script (features) ► Select Columns
   Execute Python Script (tri chronologique) ► Split Data (80/20)
   Linear Regression ► Train Model ► Score Model ► Evaluate Model
      |
      ▼
 Enregistrement du modèle (forecastingmodelv1)
      |
      ▼
 Pipeline d'inférence temps réel
```

## 2.2 Les couches de la solution

| Couche | Service | Responsabilité |
|---|---|---|
| Ingestion | Azure Data Factory | Récupérer et transférer les données |
| Stockage | ADLS Gen2 | Conserver les données brutes |
| Accès aux données | Azure ML Datastore | Connecter Azure ML au stockage |
| Gestion des données | Azure ML Data Asset | Référencer le dataset |
| Calcul | Azure ML Compute Cluster | Exécuter les traitements |
| Orchestration ML | Azure ML Designer | Enchaîner les composants |
| Modélisation | Linear Regression | Prévoir la consommation |

---

# ☁️ 3. Réalisation du projet sur Azure

# ÉTAPE 1 — Ingestion des données avec Azure Data Factory

## 🎯 Objectif

Mettre en place un processus automatisé qui récupère le fichier CSV depuis sa source et le copie dans **Azure Data Lake Storage Gen2** à l'aide de l'activité **Copy Data**.

## 1.1 Notions importantes

- **Azure Data Factory (ADF)** : service Cloud pour créer, planifier et exécuter des flux de données. Il joue ici le rôle de service d'ingestion.
- **Copy Data** : activité qui transfère des données d'une **source** vers une destination (**sink**).
- **Linked Service** : connexion vers une ressource externe (ici le compte de stockage).
- **Dataset** : description de la structure et de l'emplacement des données (il ne contient pas les données elles-mêmes).

## 1.2 Préparer le compte de stockage

1. Ouvrir le [portail Azure](https://portal.azure.com).
2. Rechercher **Storage accounts** → **Create**.
3. Sélectionner l'abonnement et le **Resource Group** du projet.
4. Définir un nom unique pour le compte.
5. Région : **North Europe**.
6. Redondance : **LRS** (suffisante pour le projet).
7. Dans l'onglet **Advanced**, activer **Enable hierarchical namespace**.
8. **Review + Create**.

**Pourquoi activer Hierarchical Namespace ?** Cette option active les fonctionnalités d'**Azure Data Lake Storage Gen2** : organisation en répertoires réels et gestion des accès au niveau des dossiers.

<p align="center">
  <img src="docs/images/resource_groupe.png" alt="Création du Resource Group" width="850"/>
</p>
<p align="center"><em>Figure 2 — Création du Resource Group</em></p>

<p align="center">
  <img src="docs/images/storage_account_search.png" alt="Recherche du Storage Account" width="850"/>
</p>
<p align="center">
  <img src="docs/images/creation_st_account.png" alt="Création du Storage Account" width="850"/>
</p>
<p align="center">
  <img src="docs/images/st_account_enable_hir.png" alt="Hierarchical namespace" width="850"/>
</p>
<p align="center"><em>Figure 3 — Création du compte de stockage avec Hierarchical Namespace</em></p>

## 1.3 Créer le conteneur et charger le fichier source

1. Ouvrir le compte de stockage → **Data storage → Containers**.
2. **+ Container**, nom : `electricity-data`, accès **privé**.
3. Ouvrir le conteneur → **Upload** → sélectionner `dataset_electric.csv`.

```text
electricity-data/
└── dataset_electric.csv
```

<p align="center">
  <img src="docs/images/search_container.png" alt="Recherche du conteneur" width="850"/>
</p>
<p align="center">
  <img src="docs/images/creation_container.png" alt="Création du conteneur" width="850"/>
</p>
<p align="center">
  <img src="docs/images/upload_datasetcsv.png" alt="Chargement du CSV" width="850"/>
</p>
<p align="center"><em>Figure 4 — Conteneur electricity-data et fichier source</em></p>

## 1.4 Créer Azure Data Factory

1. Rechercher **Data factories** → **Create**.
2. Abonnement, Resource Group, nom : **dt-factory-electricity**.
3. Région : **North Europe**, version **V2**.
4. **Review + Create**, puis ouvrir la ressource et cliquer sur **Launch Studio**.

<p align="center">
  <img src="docs/images/search_dt_factory.png" alt="Recherche de Data Factory" width="850"/>
</p>
<p align="center">
  <img src="docs/images/create_dt_factory.png" alt="Création de Data Factory" width="850"/>
</p>
<p align="center"><em>Figure 5 — Création et ouverture d'Azure Data Factory</em></p>

## 1.5 Configurer le Linked Service

Dans Data Factory Studio → **Manage → Linked services → New** :

1. Choisir **Azure Data Lake Storage Gen2**.
2. Nom : `LS_ADLS_Electricity`.
3. Authentification : **identité managée (System-assigned)** de la Data Factory (recommandé, aucun secret à stocker).
4. Sélectionner le compte de stockage.
5. **Test connection** puis **Create**.

> 🔐 **Permission requise :** l'identité managée de la Data Factory doit avoir le rôle **Storage Blob Data Contributor** sur le compte de stockage (voir la section 4 « Permissions »). Sinon le test de connexion échoue en 403.

<p align="center">
  <img src="docs/images/create_linked_servic.png" alt="Configuration du Linked Service" width="850"/>
</p>
<p align="center"><em>Figure 6 — Connexion entre ADF et ADLS Gen2</em></p>

## 1.6 Créer le Dataset source

1. **Author → Datasets → New dataset** → **Azure Data Lake Storage Gen2** → **DelimitedText**.
2. Nom : `DS_Electricity_Source`, Linked Service : `LS_ADLS_Electricity`.
3. Fichier : `electricity-data/dataset_electric.csv`.
4. Activer **First row as header**, séparateur virgule `,`.

Structure attendue :

| Datetime | PJME_MW |
|---|---:|
| 2002-01-01 01:00:00 | 30393 |
| 2002-01-01 02:00:00 | 29133 |
| 2002-01-01 03:00:00 | 28290 |

**Validation du format et de la structure :** vérifier la présence des en-têtes, le séparateur, le format des dates, le format numérique et la lisibilité du fichier (bouton **Preview data** et **Import schema**).

<p align="center">
  <img src="docs/images/create_dataset_source.png" alt="Dataset source" width="850"/>
</p>
<p align="center"><em>Figure 7 — Dataset source</em></p>

## 1.7 Créer le Dataset destination

1. Nouveau Dataset **ADLS Gen2 → DelimitedText**, nom `DS_Electricity_Raw`.
2. Conteneur `electricity-data`, répertoire `raw`, fichier `electricity_raw.csv`.
3. **First row as header** activé.

<p align="center">
  <img src="docs/images/create_dataset_dest.png" alt="Dataset destination" width="850"/>
</p>
<p align="center"><em>Figure 8 — Dataset destination</em></p>

## 1.8 Créer le pipeline d'ingestion

1. **Author → + → Pipeline**, nom `PL_Electricity_Ingestion`.
2. Glisser l'activité **Copy data**.
3. Onglet **Source** : `DS_Electricity_Source`. Onglet **Sink** : `DS_Electricity_Raw`.
4. Onglet **Mapping** : **Import schemas** pour contrôler les deux colonnes.

<p align="center">
  <img src="docs/images/create_pipe_copy_data.png" alt="Activité Copy Data" width="850"/>
</p>
<p align="center">
  <img src="docs/images/source_destination.png" alt="Onglet Source" width="850"/>
</p>
<p align="center">
  <img src="docs/images/sink_destination.png" alt="Onglet Sink" width="850"/>
</p>
<p align="center"><em>Figure 9 — Configuration de l'activité Copy Data</em></p>

## 1.9 Publier et exécuter

1. **Validate** → **Publish all**.
2. **Add trigger → Trigger now**.
3. **Monitor** → vérifier le statut **Succeeded**.

<p align="center">
  <img src="docs/images/publish_pipe.png" alt="Publication du pipeline" width="850"/>
</p>
<p align="center">
  <img src="docs/images/pipe_run.png" alt="Exécution du pipeline" width="850"/>
</p>
<p align="center"><em>Figure 10 — Exécution réussie du pipeline d'ingestion</em></p>

### ✅ Critères de validation de l'étape 1

- Le compte ADLS Gen2 et le conteneur `electricity-data` existent.
- Le Linked Service et les deux Datasets sont opérationnels.
- Le pipeline Copy Data s'exécute avec le statut `Succeeded`.
- Le fichier de sortie est présent dans ADLS Gen2.

---

# ÉTAPE 2 — Organisation du Data Lake

## 🎯 Objectif

Organiser les données dans une structure claire, en séparant les données brutes (non modifiées) des données transformées, avec un horodatage par date d'ingestion.

## 2.1 Structure `raw`

```text
electricity-data/
├── dataset_electric.csv
└── raw/
    └── 2026/
        └── 11/
            └── 27/
                └── electricity_raw.csv
```

La zone `raw` conserve les données **telles que reçues** : elles ne sont jamais modifiées, ce qui garantit la traçabilité et la reproductibilité.

**Pourquoi partitionner par date ?** Conserver l'historique des ingestions, distinguer les exécutions, retrouver facilement un fichier et préparer les traitements automatisés.

## 2.2 Date d'ingestion et date métier

- **Date d'ingestion** : date du chargement dans le Data Lake → utilisée pour `/raw/YYYY/MM/DD/`.
- **Date métier** : la colonne `Datetime` des données (moment de la consommation).

## 2.3 Création des répertoires

Conteneur `electricity-data` → **Add directory** → `raw`, puis `2026`, `11`, `27`.

<p align="center">
  <img src="docs/images/raw_strucure.png" alt="Organisation des dossiers Raw" width="850"/>
</p>
<p align="center"><em>Figure 11 — Organisation des données dans la zone Raw</em></p>

## 2.4 Automatiser les partitions avec ADF

Dans l'activité Copy Data, onglet **Sink**, répertoire en **contenu dynamique** :

```text
@concat('raw/', formatDateTime(utcNow(), 'yyyy/MM/dd'))
```

| Élément | Signification |
|---|---|
| `utcNow()` | Date et heure actuelles (UTC) |
| `formatDateTime()` | Formate la date |
| `yyyy` / `MM` / `dd` | Année / mois / jour |
| `concat()` | Assemble le chemin |

Résultat : `raw/2026/11/27/`.

> ⚠️ Si deux exécutions ont lieu le même jour avec le même nom de fichier, la seconde écrase la première. Utiliser un nom unique si nécessaire :
> `@concat('electricity_raw_', formatDateTime(utcNow(),'yyyyMMddHHmm'), '.csv')`

<p align="center">
  <img src="docs/images/expression_dynamic.png" alt="Expression dynamique ADF" width="850"/>
</p>
<p align="center"><em>Figure 12 — Répertoire de destination dynamique</em></p>

### ✅ Critères de validation de l'étape 2

- Le répertoire `raw/YYYY/MM/DD/` existe et contient le CSV.
- La date utilisée est la date d'ingestion.
- L'expression dynamique renvoie le chemin attendu.

---

# ÉTAPE 3 — Configuration d'Azure Machine Learning

## 🎯 Objectif

Disposer d'un environnement Azure ML capable de lire le Data Lake et d'exécuter les traitements : **Workspace**, **Datastore**, **Compute Cluster**.

## 3.1 Créer le Workspace

1. Portail Azure → **Azure Machine Learning → Create → New workspace**.
2. Abonnement, Resource Group, nom : **Az_ML_Electricity**, région **North Europe**.
3. Laisser créer les ressources associées (stockage, Key Vault, Application Insights, Container Registry).
4. **Review + Create**, puis **Launch studio**.

<p align="center">
  <img src="docs/images/search_az_ml.png" alt="Recherche Azure ML" width="850"/>
</p>
<p align="center">
  <img src="docs/images/create_az_ml.png" alt="Création du workspace" width="850"/>
</p>
<p align="center">
  <img src="docs/images/AZ_ML_Electricity.png" alt="Workspace Azure ML" width="850"/>
</p>
<p align="center"><em>Figure 13 — Création du Workspace Azure Machine Learning</em></p>

## 3.2 Créer le Datastore

Un **Datastore** relie le workspace au stockage externe : il conserve les informations de connexion, pas les données.

Azure ML Studio → **Data → Datastores → Create** :

| Paramètre | Valeur |
|---|---|
| Nom | `ds_electricity_raw` |
| Type | **Azure Data Lake Storage Gen2** |
| Compte de stockage | celui du projet |
| Système de fichiers (conteneur) | `electricity-data` |
| Authentification | **Service Principal** (voir ci-dessous) |

> Le conteneur est la racine du datastore ; le dossier `/raw/` est précisé dans le chemin du Data Asset (`raw/AAAA/MM/JJ/…`).

### Authentification : pourquoi le Service Principal ?

Un datastore ADLS Gen2 n'accepte pas la clé de compte : seuls le **Service Principal** et l'identité (credential-less) sont proposés. Sans identifiants (« Authentication type : None »), les jobs lisent le stockage avec l'identité du cluster, qui n'a aucun droit → erreur **403 « This request is not authorized to perform this operation using this permission »**.

Création du Service Principal :

1. **Microsoft Entra ID → App registrations → New registration** : `sp-electricity-forecast`.
2. Noter le **Tenant ID** et le **Client ID**.
3. **Certificates & secrets → New client secret** : copier immédiatement la **Value**.
4. Compte de stockage → **IAM → Add role assignment** → **Storage Blob Data Reader** (ou *Contributor*) → membre : `sp-electricity-forecast`.
5. Studio → `ds_electricity_raw` → **Update authentication** → *Service principal* → saisir Tenant ID, Client ID, Client secret.
6. Attendre 5 à 10 minutes (propagation des rôles), puis tester avec l'onglet **Browse**.

<p align="center">
  <img src="docs/images/create_datastore.png" alt="Configuration du Datastore" width="850"/>
</p>
<p align="center"><em>Figure 14 — Connexion Azure ML ↔ ADLS Gen2 via le Datastore</em></p>

## 3.3 Créer le Compute Cluster

Studio → **Compute → Compute clusters → New**.

| Paramètre | Valeur (imposée par le brief) |
|---|---|
| Région | North Europe |
| Type | CPU, niveau Dedicated |
| Nom | `cpu-electricity-cluster` |
| Taille de VM | **Standard_D11_v2** (2 vCPU, 14 Go RAM) |
| Nombre minimal de nœuds | **0** |
| Nombre maximal de nœuds | **1** |
| Mise à l'échelle automatique | activée |
| Idle seconds before scale down | 120 |

> ⚠️ Si le quota de la famille `Standard D11 v2` est indisponible sur l'abonnement, demander une augmentation de quota ; si aucune alternative n'est possible, **documenter ici la taille de VM réellement utilisée** et la raison.

- **Min = 0** : le cluster s'éteint sans traitement (réduction des coûts).
- **Max = 1** : un seul nœud simultané.
- Le premier job démarre le nœud (compter 2 à 5 minutes).

<p align="center">
  <img src="docs/images/create_cluster.png" alt="Création du cluster" width="850"/>
</p>
<p align="center">
  <img src="docs/images/compute_cluster.png" alt="Compute Cluster" width="850"/>
</p>
<p align="center"><em>Figure 15 — Configuration du cluster de calcul</em></p>

### ✅ Critères de validation de l'étape 3

- Le Workspace est opérationnel (région North Europe).
- Le Datastore pointe vers le conteneur et le **Browse** affiche `raw/`.
- Le cluster respecte la configuration du brief.

---

# 🔐 4. Permissions et rôles (RBAC)

| Identité | Rôle | Portée | Raison |
|---|---|---|---|
| Moi (utilisateur) | **Owner** | Abonnement | Création des ressources et attribution des rôles |
| Moi (utilisateur) | **Storage Blob Data Contributor** | Compte de stockage | Parcourir et charger des fichiers (le rôle Owner seul ne donne pas l'accès aux données) |
| Identité managée **Data Factory** | **Storage Blob Data Contributor** | Compte de stockage | Écrire les CSV dans `raw/` |
| Identité managée **workspace Azure ML** | **Storage Blob Data Contributor / Reader** | Compte de stockage | Accès du workspace au Data Lake |
| **Service Principal** du datastore | **Storage Blob Data Reader** | Compte de stockage | Lecture des CSV par les jobs du pipeline |

**Comment attribuer un rôle :** ressource → **Access control (IAM)** → **Add → Add role assignment** → choisir le rôle → **Members** → sélectionner l'identité → **Review + assign**. Compter quelques minutes de propagation.

<p align="center">
  <img src="docs/images/iam_role_assignments.png" alt="Attributions de rôles IAM" width="850"/>
</p>
<p align="center"><em>Figure 16 — Attributions de rôles sur le compte de stockage</em></p>

---

# ÉTAPE 4 — Création du Data Asset

## 🎯 Objectif

Enregistrer le CSV stocké dans ADLS Gen2 comme **ressource de données réutilisable** dans Azure ML.

| Ressource | Rôle |
|---|---|
| Datastore | Connexion au stockage |
| Data Asset | Référence vers un fichier ou un dossier |
| Fichier CSV | Données réelles |

## 4.1 Création

Studio → **Data → Data assets → Create** :

| Paramètre | Valeur |
|---|---|
| Nom | `electricity_raw_dataset` |
| Type | **File (uri_file)** |
| Source | From Azure ML datastore |
| Datastore | `ds_electricity_raw` |
| Chemin | `raw/2026/11/27/electricity_raw.csv` |

> Si un composant du Designer refuse un `uri_file`, recréer le Data Asset en type **Tabular** (MLTable) sur le même chemin.

URI de référence (le segment `/paths/` doit être conservé) :

```text
azureml://subscriptions/<subscription-id>/resourcegroups/<resource-group>/
workspaces/Az_ML_Electricity/datastores/ds_electricity_raw/paths/raw/2026/11/27/electricity_raw.csv
```

<p align="center">
  <img src="docs/images/step-14-data-assets.png" alt="Page Data Assets" width="850"/>
</p>
<p align="center">
  <img src="docs/images/create_data_asset.png" alt="Création du Data Asset" width="850"/>
</p>
<p align="center">
  <img src="docs/images/data_asset_config.png" alt="Configuration du Data Asset" width="850"/>
</p>
<p align="center"><em>Figure 17 — Création du Data Asset</em></p>

### ✅ Critères de validation de l'étape 4

- Le Data Asset existe avec le bon datastore et le bon chemin.
- Son contenu est lisible (onglet **Explore**).

---

# ÉTAPE 5 — Création du pipeline dans Azure ML Designer

## 🎯 Objectif

Construire visuellement le pipeline d'entraînement en reliant des composants. Chaque composant représente une opération (nettoyage, transformation, entraînement…).

## 5.1 Créer le pipeline

1. Studio → **Designer → New pipeline** (composants prédéfinis / *classic prebuilt components*).
2. Nom : `PL_Electricity_Pipeline`.
3. Paramètres du pipeline : **Compute cluster** → `cpu-electricity-cluster`.

<p align="center">
  <img src="docs/images/create_pipeline.png" alt="Création du pipeline" width="850"/>
</p>
<p align="center"><em>Figure 18 — Création du pipeline</em></p>

## 5.2 Ajouter le Data Asset

Onglet **Data** (à gauche) → glisser `electricity_raw_dataset` dans le canvas.

<p align="center">
  <img src="docs/images/add_data_asset.png" alt="Ajout du Data Asset au canvas" width="850"/>
</p>
<p align="center"><em>Figure 19 — Ajout du Data Asset dans le pipeline</em></p>

## 5.3 Premier test : Summarize Data

Un premier test avec **Summarize Data** relié au Data Asset permet de vérifier que le montage des données fonctionne avant d'aller plus loin. Le message *« The pipeline looks good, you can submit or publish now »* confirme la validité du graphe.

<p align="center">
  <img src="docs/images/Capture_d_écran_2026-11-27_120343.png" alt="Validation du graphe" width="850"/>
</p>
<p align="center"><em>Figure 20 — Validation du premier graphe (Data Asset → Summarize Data)</em></p>

### ✅ Critères de validation de l'étape 5

- Le pipeline est créé et le cluster sélectionné.
- Le Data Asset est connecté à Summarize Data et le job s'exécute sans erreur d'accès.

---

# ÉTAPE 6 — Nettoyage des données

## 🎯 Objectif

Profiler le dataset, puis traiter les valeurs manquantes, les doublons et corriger les types, avant le feature engineering.

Chaîne de composants :

```text
electricity_raw_dataset ─┬─► Summarize Data
                         └─► Clean Missing Data ► Remove Duplicate Rows ► Edit Metadata
```

## 6.1 Summarize Data

Composant **Summarize Data** relié au Data Asset : il produit les statistiques descriptives (comptage, valeurs manquantes, moyenne, écart-type, min, max, quartiles).

## 6.2 Clean Missing Data

| Paramètre | Valeur |
|---|---|
| Columns to be cleaned | `PJME_MW` |
| Minimum missing value ratio | `0.0` |
| Maximum missing value ratio | `1.0` |
| Cleaning mode | **Remove entire row** |

**Justification :** il s'agit d'une série temporelle horaire. Remplacer une mesure manquante par une moyenne ou une médiane créerait une consommation artificielle qui fausserait les cycles journaliers. Supprimer la ligne conserve uniquement des mesures réelles.

<p align="center">
  <img src="docs/images/clean_data_missing.png" alt="Clean Missing Data" width="850"/>
</p>
<p align="center"><em>Figure 21 — Configuration de Clean Missing Data</em></p>

## 6.3 Remove Duplicate Rows

| Paramètre | Valeur |
|---|---|
| Key column selection | `Datetime`, `PJME_MW` |
| Retain first duplicate row | `True` |

Une ligne n'est supprimée que si l'horodatage **et** la consommation sont identiques (doublon exact). Les doublons proviennent souvent d'un chargement répété ou du changement d'heure.

<p align="center">
  <img src="docs/images/Remove_duplicate_rows.png" alt="Remove Duplicate Rows" width="850"/>
</p>
<p align="center"><em>Figure 22 — Configuration de Remove Duplicate Rows</em></p>

## 6.4 Edit Metadata

| Paramètre | Valeur |
|---|---|
| Column | `Datetime` |
| Data type | **DateTime** |
| DateTime format | `yyyy-MM-dd HH:mm:ss` |
| Categorical / Fields | Unchanged |

Le CSV est lu avec une date au format texte : cette étape la convertit en vrai type date.

<p align="center">
  <img src="docs/images/Edit_metadata.png" alt="Edit Metadata" width="850"/>
</p>
<p align="center"><em>Figure 23 — Conversion de Datetime au format DateTime</em></p>

### ✅ Critères de validation de l'étape 6

- Les statistiques descriptives sont consultables.
- Aucune valeur manquante ni doublon exact ne subsiste.
- `Datetime` est de type DateTime.

---

# ÉTAPE 7 — Feature Engineering

## 🎯 Objectif

Créer des variables temporelles qui permettent au modèle d'apprendre les cycles de consommation (heure, jour, saison).

Composant **Execute Python Script**, relié à la sortie d'**Edit Metadata** (entrée `Dataset1`) :

```python
import pandas as pd

def azureml_main(dataframe1=None, dataframe2=None):
    # Copier le dataset
    df = dataframe1.copy()

    df['Datetime'] = pd.to_datetime(df['Datetime'])

    # Extraction des variables temporelles
    df['Hour'] = df['Datetime'].dt.hour
    df['DayOfWeek'] = df['Datetime'].dt.dayofweek
    df['Month'] = df['Datetime'].dt.month
    df['Quarter'] = df['Datetime'].dt.quarter
    df['Year'] = df['Datetime'].dt.year
    df['DayOfYear'] = df['Datetime'].dt.dayofyear

    return df,
```

| Variable | Description | Valeurs |
|---|---|---|
| `Hour` | Heure de la journée | 0 à 23 |
| `DayOfWeek` | Jour de la semaine (lundi = 0) | 0 à 6 |
| `Month` | Mois | 1 à 12 |
| `Quarter` | Trimestre | 1 à 4 |
| `Year` | Année | — |
| `DayOfYear` | Jour de l'année | 1 à 366 |

> La virgule finale dans `return df,` est obligatoire : Azure ML attend une séquence de DataFrames.
> Les variables `lag_24`, `lag_168` et `roll_24` de la Phase 1 ne sont **pas** reprises ici : elles supposent l'historique des dernières valeurs, indisponible lors d'une prédiction temps réel à partir de la seule date.

<p align="center">
  <img src="docs/images/feature_extraction.png" alt="Script de feature engineering" width="850"/>
</p>
<p align="center"><em>Figure 24 — Script Python d'extraction des variables temporelles</em></p>

### ✅ Critères de validation de l'étape 7

- Les six colonnes temporelles apparaissent dans la sortie du composant (*Preview data*).

---

# ÉTAPE 8 — Préparation pour l'entraînement

## 🎯 Objectif

Sélectionner les colonnes utiles, trier chronologiquement, puis séparer 80 % entraînement / 20 % test **sans mélanger le temps**.

```text
Execute Python Script (features) ► Select Columns ► Execute Python Script (tri) ► Split Data
```

## 8.1 Select Columns in Dataset

Colonnes conservées : `Datetime, PJME_MW, Hour, DayOfWeek, Month, Quarter, Year, DayOfYear`.

<p align="center">
  <img src="docs/images/select_columns_dataset.png" alt="Select Columns in Dataset" width="850"/>
</p>
<p align="center"><em>Figure 25 — Sélection des colonnes pertinentes</em></p>

## 8.2 Tri chronologique (Execute Python Script)

Un split chronologique n'a de sens que si les lignes sont triées par date :

```python
import pandas as pd

def azureml_main(dataframe1=None, dataframe2=None):
    df = dataframe1.copy()

    # Trier les observations par date croissante
    df = df.sort_values(by='Datetime', ascending=True)

    # Réinitialiser les index
    df = df.reset_index(drop=True)

    return df,
```

<p align="center">
  <img src="docs/images/Sort_rows.png" alt="Tri chronologique" width="850"/>
</p>
<p align="center"><em>Figure 26 — Tri des observations par date croissante</em></p>

## 8.3 Split Data

| Paramètre | Valeur |
|---|---|
| Splitting mode | **Split Rows** |
| Fraction of rows in the first output dataset | **0.8** |
| Randomized split | **False** (indispensable : ordre chronologique) |
| Random seed | 0 |
| Stratified split | False |

- **Sortie 1 (80 %)** : les observations les plus anciennes → entraînement.
- **Sortie 2 (20 %)** : les observations les plus récentes → test.

**Vérification de la chronologie :** après exécution, clic droit sur chaque sortie → **Preview data**. La **date maximale** de l'ensemble d'entraînement doit être **antérieure** à la date minimale de l'ensemble de test.

<p align="center">
  <img src="docs/images/split_data.png" alt="Split Data" width="850"/>
</p>
<p align="center"><em>Figure 27 — Séparation chronologique 80 % / 20 %</em></p>

<p align="center">
  <img src="docs/images/split_check_train.png" alt="Aperçu entraînement" width="420"/>
  <img src="docs/images/split_check_test.png" alt="Aperçu test" width="420"/>
</p>
<p align="center"><em>Figure 28 — Contrôle : le test est postérieur à l'entraînement</em></p>

### ✅ Critères de validation de l'étape 8

- Les données sont triées par `Datetime`.
- Le split est non aléatoire, 80/20.
- La dernière date du train précède la première date du test.

---

# ÉTAPE 9 — Entraînement du modèle

## 🎯 Objectif

Entraîner un modèle de régression pour prédire `PJME_MW` à partir des variables temporelles, puis générer des prédictions sur le jeu de test.

## 9.1 Linear Regression + Train Model

- Composant **Linear Regression** → sortie `Untrained model` vers l'entrée gauche de **Train Model**.
- Sortie 1 de **Split Data** (80 %) → entrée `Dataset` de **Train Model**.
- **Label column** : `PJME_MW`.

> ⚠️ **Colonne `Datetime`** : une régression linéaire n'accepte que des variables numériques. Si le job échoue sur le type de `Datetime`, ajouter ce `drop` à la fin du script de tri avant `return` :
> `df = df.drop(columns=['Datetime'])`
> (en contrepartie, la date n'apparaît plus dans la sortie scorée).

<p align="center">
  <img src="docs/images/Train_model.png" alt="Train Model" width="850"/>
</p>
<p align="center"><em>Figure 29 — Configuration de Train Model</em></p>

## 9.2 Score Model

- `Trained model` (sortie de Train Model) → entrée gauche de **Score Model**.
- Sortie 2 de **Split Data** (20 %) → entrée `Dataset` de **Score Model**.
- *Append score columns to output* : **True**.

La sortie contient les colonnes d'origine et la colonne prédite **`Scored Labels`**.

<p align="center">
  <img src="docs/images/Score_mode.png" alt="Score Model" width="850"/>
</p>
<p align="center"><em>Figure 30 — Configuration de Score Model</em></p>

## 9.3 Soumettre le pipeline

1. **Configure & Submit** → créer un nouvel *experiment* (`exp_electricity_forecast`).
2. Choisir le cluster `cpu-electricity-cluster`.
3. **Submit**. Le premier démarrage du nœud prend quelques minutes.
4. Suivre l'exécution dans **Jobs** ; en cas d'erreur, ouvrir le composant → **Outputs + logs** (`std_log.txt`, `70_driver_log.txt`).

<p align="center">
  <img src="docs/images/pipeline_complete.png" alt="Pipeline complet" width="900"/>
</p>
<p align="center">
  <img src="docs/images/job_completed.png" alt="Job terminé" width="900"/>
</p>
<p align="center"><em>Figure 31 — Pipeline complet et job terminé avec succès</em></p>

### ✅ Critères de validation de l'étape 9

- Le modèle est entraîné sur les 80 % les plus anciens.
- `Score Model` produit `Scored Labels` sur le jeu de test.

---

# ÉTAPE 10 — Évaluation du modèle

## 🎯 Objectif

Mesurer la qualité des prévisions sur des données **jamais vues** (les 20 % les plus récents) et identifier les limites du modèle.

## 10.1 Evaluate Model

Relier la sortie `Scored dataset` de **Score Model** à l'entrée `Scored dataset` de **Evaluate Model**, puis resoumettre. Clic droit → **Preview evaluation results**.

Métriques fournies par le composant :

| Métrique | Interprétation |
|---|---|
| **MAE** | Erreur absolue moyenne, en MW |
| **RMSE** | Racine de l'erreur quadratique moyenne, en MW (pénalise les grosses erreurs) |
| **Relative Absolute Error / Relative Squared Error** | Erreur relative par rapport à un modèle qui prédit la moyenne |
| **Coefficient of Determination (R²)** | Part de la variance expliquée (1 = parfait) |

<p align="center">
  <img src="docs/images/evaluate_model_results.png" alt="Résultats Evaluate Model" width="850"/>
</p>
<p align="center"><em>Figure 32 — Résultats d'Evaluate Model</em></p>

## 10.2 Calcul du MAPE (Execute Python Script)

Le MAPE n'est pas fourni nativement. Ajouter un **Execute Python Script** relié à la sortie de **Score Model** :

```python
import pandas as pd

def azureml_main(dataframe1=None, dataframe2=None):
    df = dataframe1.copy()
    y_true = df['PJME_MW']
    y_pred = df['Scored Labels']

    mape = (abs((y_true - y_pred) / y_true)).mean() * 100

    return pd.DataFrame({'MAPE_percent': [mape]}),
```

## 10.3 Interprétation et limites

À compléter avec vos résultats réels :

| Métrique | Valeur obtenue |
|---|---|
| MAE | ... MW |
| RMSE | ... MW |
| R² | ... |
| MAPE | ... % |

Points d'analyse :

- Une **régression linéaire** capte mal les relations **non linéaires** (par exemple le profil en cloche de la consommation au fil de la journée), car `Hour` ou `Month` sont traités comme des nombres croissants, pas comme des cycles.
- Le modèle **ne connaît pas l'historique récent** (pas de `lag_24`, `lag_168`) : il prévoit à partir du calendrier uniquement, ce qui est moins précis que le modèle de la Phase 1.
- Les **jours fériés**, la **météo** (température) et les événements exceptionnels ne sont pas pris en compte.
- Le jeu de test, plus récent, peut présenter une **dérive** (évolution de la consommation dans le temps).
- Pistes d'amélioration : encodage cyclique (sinus/cosinus), arbres de décision boostés (*Boosted Decision Tree Regression*), ajout de variables météo et de jours fériés.

### ✅ Critères de validation de l'étape 10

- Les métriques sont consultables et reportées dans le tableau.
- L'analyse des limites est rédigée.

---

# ÉTAPE 11 — Enregistrement du modèle

## 🎯 Objectif

Enregistrer le modèle entraîné dans le registre Azure ML pour pouvoir le versionner, le retrouver et le déployer.

1. Ouvrir le job terminé.
2. Cliquer sur le composant **Train Model**.
3. Panneau de droite → **Outputs + logs** → **Trained model** → **Register model** (selon la version du Studio).
4. Nom : **`forecastingmodelv1`**.
5. Valider, puis vérifier dans **Assets → Models** que `forecastingmodelv1` apparaît en **version 1**.

<p align="center">
  <img src="docs/images/register_model.png" alt="Enregistrement du modèle" width="850"/>
</p>
<p align="center">
  <img src="docs/images/models_list.png" alt="Liste des modèles" width="850"/>
</p>
<p align="center"><em>Figure 33 — Modèle forecastingmodelv1 enregistré</em></p>

### ✅ Critères de validation de l'étape 11

- Le modèle `forecastingmodelv1` figure dans **Assets → Models**.

---

# ÉTAPE 12 — Pipeline d'inférence temps réel

## 🎯 Objectif

Transformer le pipeline d'entraînement en pipeline d'inférence : un service qui reçoit de nouvelles données et renvoie des prédictions, sans ré-entraîner le modèle.

## 12.1 Création

Dans le job d'entraînement terminé : **Create inference pipeline → Real-time inference pipeline**.

Le Designer génère un pipeline simplifié contenant un **Web Service Input** et un **Web Service Output**.

## 12.2 Simplification du pipeline

À **conserver** :

- **Web Service Input** (données reçues) puis **Edit Metadata** (type DateTime) ;
- **Execute Python Script** de feature engineering (Hour, DayOfWeek, Month, Quarter, Year, DayOfYear) ;
- **Select Columns in Dataset** (sans la colonne cible `PJME_MW`, inconnue lors de la prédiction) ;
- le **modèle entraîné** (`forecastingmodelv1`) connecté à **Score Model** ;
- **Web Service Output**.

À **supprimer** :

- Split Data, Train Model, Linear Regression, Evaluate Model ;
- **Clean Missing Data**, **Remove Duplicate Rows** et le script de tri, qui n'ont de sens que pour l'entraînement.

## 12.3 Validation

**Submit** le pipeline d'inférence avec un exemple de données et vérifier que `Scored Labels` est produit. Le déploiement sur un *endpoint* en ligne est facultatif : il consomme un quota de machine virtuelle supplémentaire et doit être **supprimé** après les tests pour éviter des coûts.

> Si l'option *Real-time inference pipeline* n'est pas disponible dans la version du Designer utilisée, documenter ici cette limite et décrire l'architecture attendue (schéma ci-dessus).

<p align="center">
  <img src="docs/images/inference_pipeline.png" alt="Pipeline d'inférence temps réel" width="900"/>
</p>
<p align="center"><em>Figure 34 — Pipeline d'inférence temps réel</em></p>

### ✅ Critères de validation de l'étape 12

- Le pipeline d'inférence est généré et simplifié.
- Les étapes d'entraînement sont retirées.
- Une exécution de validation produit des prédictions.

---

# 🎁 BONUS — Interaction avec Azure ML via le SDK Python

```python
# pip install azure-ai-ml azure-identity
from azure.ai.ml import MLClient
from azure.identity import DefaultAzureCredential

ml_client = MLClient(
    DefaultAzureCredential(),
    subscription_id="<SUBSCRIPTION_ID>",
    resource_group_name="<RESOURCE_GROUP>",
    workspace_name="Az_ML_Electricity",
)

# Lister les data assets
for d in ml_client.data.list():
    print("DATA :", d.name, d.version)

# Lister les modèles et récupérer forecastingmodelv1
for m in ml_client.models.list():
    print("MODEL:", m.name)

model = ml_client.models.get(name="forecastingmodelv1", version="1")
print(model.id)

# Lister les clusters de calcul
for c in ml_client.compute.list():
    print("COMPUTE:", c.name, c.type)
```

**Authentification :** exécuter `az login` avant le script, ou lancer le code depuis une *Compute Instance* du workspace. Le rôle **Contributor** (ou **AzureML Data Scientist**) sur le workspace est nécessaire.

---

# 🛡️ 5. Conformité RGPD

- **Nature des données :** consommation électrique agrégée horaire, sans identifiant personnel. Avec des compteurs individuels, ce seraient des données personnelles (base légale, minimisation, pseudonymisation, durée de conservation, droits d'accès et de suppression).
- **Localisation UE :** toutes les ressources sont en **North Europe**.
- **Chiffrement :** au repos (par défaut sur Azure) et en transit (HTTPS / TLS 1.2).
- **Contrôle d'accès :** RBAC avec le principe du **moindre privilège**, identités managées, accès anonyme désactivé, secret du Service Principal avec expiration.
- **Traçabilité :** zone `raw` non modifiée et horodatée, journaux Data Factory et Azure ML, étiquettes (*tags*) sur les ressources.
- **Pistes en production :** points de terminaison privés, Azure Policy, Microsoft Purview, règles de cycle de vie pour la rétention.

---

# 📊 6. Suivi global de l'avancement

| Travail | Statut |
|---|---|
| Storage Account + conteneur ADLS Gen2 | ✅ Terminé |
| Azure Data Factory + ingestion du CSV | ✅ Terminé |
| Organisation `/raw/YYYY/MM/DD/` | ✅ Terminé |
| Workspace, Datastore, Compute Cluster | ✅ Terminé |
| Data Asset | ✅ Terminé |
| Nettoyage (Clean Missing, Remove Duplicates, Edit Metadata) | ✅ Configuré |
| Feature Engineering (Execute Python Script) | ✅ Configuré |
| Select Columns, tri, Split Data 80/20 | ✅ Configuré |
| Linear Regression, Train Model, Score Model | ✅ Configuré |
| Exécution complète du pipeline | 🔄 En cours |
| Evaluate Model + MAPE | ⏳ À faire |
| Enregistrement `forecastingmodelv1` | ⏳ À faire |
| Pipeline d'inférence temps réel | ⏳ À faire |
| Bonus SDK | ⏳ Optionnel |

---

# 🧯 7. Problèmes rencontrés et solutions

| Problème | Cause | Solution |
|---|---|---|
| `PermissionDenied` au montage du Data Asset | Datastore sans identifiants | Service Principal + rôle *Storage Blob Data Reader* |
| Pas de « Account key » pour le datastore | Type ADLS Gen2 | Utiliser le Service Principal |
| Erreur 403 juste après l'attribution du rôle | Propagation RBAC | Attendre 5 à 10 minutes |
| Split non chronologique | Randomized split activé | Le mettre à `False` et trier avant |
| `Datetime` mal interprété | Type texte | Edit Metadata (DateTime) |
| `Datetime` refusé par le modèle | Colonne non numérique | La supprimer avant l'entraînement |

---

# 📚 8. Ressources

- [Azure Data Factory](https://learn.microsoft.com/azure/data-factory/)
- [Azure Data Lake Storage Gen2](https://learn.microsoft.com/azure/storage/blobs/data-lake-storage-introduction)
- [Azure Machine Learning](https://learn.microsoft.com/azure/machine-learning/)
- [Azure ML Designer](https://learn.microsoft.com/azure/machine-learning/concept-designer)
- [Pandas](https://pandas.pydata.org/docs/) · [Scikit-learn](https://scikit-learn.org/stable/)

---

# 👩‍💻 9. À propos

Projet individuel réalisé dans le cadre d'un apprentissage pratique autour de l'ingénierie des données, du Machine Learning, du Cloud Computing et du MLOps.

**Objectif final :** concevoir une solution complète, reproductible et conforme au RGPD pour prévoir la consommation électrique à partir de données historiques.

<p align="center">
  <strong>⚡ De la donnée brute à la prévision intelligente.</strong>
</p>
