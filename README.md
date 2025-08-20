# Guide CloudNativePG - Déploiement et Réplication PostgreSQL sur Kubernetes

Ce guide vous accompagne dans la mise en place d'une architecture PostgreSQL distribuée avec CloudNativePG, incluant la réplication entre clusters et la promotion d'un replica en primary.

## Table des Matières

1. [Prérequis](#prérequis)
2. [Installation des Composants](#installation-des-composants)
3. [Configuration de l'Object Store](#configuration-de-lobject-store)
4. [Déploiement du Cluster Primary](#déploiement-du-cluster-primary)
5. [Déploiement du Cluster Replica](#déploiement-du-cluster-replica)
6. [Vérification de la Réplication](#vérification-de-la-réplication)
7. [Promotion du Replica en Primary](#promotion-du-replica-en-primary)
8. [Dépannage](#dépannage)

---
## Prérequis

- Cluster Kubernetes fonctionnel (version 1.25+)
- `kubectl` configuré pour accéder à votre cluster
- `helm` installé (version 3.8+)
- Accès à un stockage objet S3-compatible (Scaleway, AWS, MinIO, etc.)
- Namespace `production` créé dans Kubernetes

```bash
kubectl create namespace production
```

---

## Installation des Composants

### 1. Installation de cert-manager

cert-manager est requis pour gérer les certificats TLS utilisés par CloudNativePG.

```bash
# Ajouter le repository Helm
helm repo add jetstack https://charts.jetstack.io
helm repo update

# Installer cert-manager
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --version v1.13.0 \
  --set installCRDs=true

# Vérifier l'installation
kubectl get pods -n cert-manager
```

### 2. Installation de CloudNativePG

```bash
# Ajouter le repository CloudNativePG
helm repo add cnpg https://cloudnative-pg.github.io/charts
helm repo update

# Installer CloudNativePG operator
helm install cnpg cnpg/cloudnative-pg \
  --namespace cnpg-system \
  --create-namespace

# Vérifier l'installation
kubectl get pods -n cnpg-system
```

### 3. Installation du Plugin Barman Cloud

```bash
# Installer le plugin Barman Cloud pour la gestion des backups
helm install barman-cloud-plugin cnpg/barman-cloud \
  --namespace cnpg-system

# Vérifier l'installation
kubectl get pods -n cnpg-system -l app.kubernetes.io/name=barman-cloud
```

### 4. Installation du Plugin CNPG-I (optionnel)

```bash
# Pour les fonctionnalités avancées de gestion des plugins
kubectl apply -f https://raw.githubusercontent.com/cloudnative-pg/cnpg-i/main/releases/cnpg-i-1.0.0.yaml
```

---

## Configuration de l'Object Store

### Architecture de Stockage

```
┌─────────────────┐    WAL Archive    ┌─────────────────┐
│   Cluster       │ ─────────────────▶│   Object Store  │
│   Primary       │                   │   (Scaleway S3) │
│                 │ ◀─────────────────│                 │
└─────────────────┘    Backups        └─────────────────┘
         │                                       ▲
         │ Streaming                             │
         │ Replication                           │ WAL Restore
         ▼                                       │
┌─────────────────┐                              │
│   Cluster       │ ───────────────────────────-─┘
│   Replica       │
│                 │
└─────────────────┘
```

### 1. Création des Secrets

Créez d'abord les secrets contenant les credentials pour accéder au stockage objet :

```yaml
# 0-Secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: prod-secret
  namespace: production
data:
  AWS_ACCESS_KEY_ID: xxxxxxxxxxxxxxxxxxxxxx
  AWS_SECRET_ACCESS_KEY: xxxxxxxxxxxxxxxxxxxxxx
  AWS_DEFAULT_REGION: xxxxxxxxxx
```

```bash
kubectl apply -f 0-Secret.yaml
```

### 2. Configuration de l'Object Store

```yaml
# 1-ObjectStore.yaml
apiVersion: barmancloud.cnpg.io/v1
kind: ObjectStore
metadata:
  name: minio-store
  namespace: production
spec:
  configuration:
    destinationPath: s3://cnpg-prod/
    endpointURL: https://s3.fr-par.scw.cloud
    s3Credentials:
        accessKeyId:
          name: prod-secret
          key: AWS_ACCESS_KEY_ID
        secretAccessKey:
          name: prod-secret
          key: AWS_SECRET_ACCESS_KEY
        region:
          name: prod-secret
          key: AWS_DEFAULT_REGION 
    wal:
      compression: gzip
  retentionPolicy: "30d"
```

```bash
kubectl apply -f 1-ObjectStore.yaml
```

---

## Déploiement du Cluster Primary

### Configuration du Cluster Primary

```yaml
# 2-Cluster.yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: cluster-prod
  namespace: production
spec:
  instances: 2
  imagePullPolicy: Always
  
  # Configuration du plugin Barman Cloud
  plugins:
  - name: barman-cloud.cloudnative-pg.io
    isWALArchiver: true
    parameters:
      barmanObjectName: minio-store
  
  # Configuration pour topologie distribuée
  replica:
    primary: cluster-prod      # Ce cluster est le primary
    source: cluster-restore    # Peut basculer vers cluster-restore
  
  storage:
    size: 4Gi
  
  # Paramètres PostgreSQL pour archivage fréquent
  postgresql:
    parameters:
      archive_timeout: "60s"   # Archive WAL toutes les minutes
  
  # Définition des clusters externes
  externalClusters:
  - name: cluster-prod
    plugin:
      name: barman-cloud.cloudnative-pg.io
      parameters:
        barmanObjectName: minio-store
        serverName: cluster-prod
  - name: cluster-restore
    plugin:
      name: barman-cloud.cloudnative-pg.io
      parameters:
        barmanObjectName: minio-store
        serverName: cluster-restore

---
# Configuration des backups
apiVersion: postgresql.cnpg.io/v1
kind: Backup
metadata:
  name: backup-prod
  namespace: production
spec:
  cluster:
    name: cluster-prod
  method: plugin
  pluginConfiguration:
    name: barman-cloud.cloudnative-pg.io

---
# Backup planifié (lundi-vendredi à 15h26)
apiVersion: postgresql.cnpg.io/v1
kind: ScheduledBackup
metadata:
  name: scheduled-backup-prod
  namespace: production
spec:
  schedule: "0 26 15 * * 1-5"
  backupOwnerReference: self
  cluster:
    name: cluster-prod
  method: plugin
  pluginConfiguration:
    name: barman-cloud.cloudnative-pg.io
```

### Déploiement

```bash
kubectl apply -f 2-Cluster.yaml
```

### Vérification du Déploiement

```bash
# Vérifier le statut du cluster
kubectl get cluster -n production cluster-prod

# Vérifier les pods
kubectl get pods -n production -l cnpg.io/cluster=cluster-prod

# Obtenir des informations détaillées
kubectl cnpg status cluster-prod -n production
```

---

## Déploiement du Cluster Replica

### Configuration du Cluster Replica

```yaml
# 4-replica.yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: cluster-restore
  namespace: production
spec:
  instances: 2
  
  # Bootstrap depuis le cluster primary
  bootstrap:
    recovery:
      source: cluster-prod
  
  storage:
    size: 4Gi
  
  # Configuration du plugin Barman Cloud
  plugins:
  - name: barman-cloud.cloudnative-pg.io
    isWALArchiver: true
    parameters:
      barmanObjectName: minio-store
  
  # Configuration replica
  replica:
    primary: cluster-prod     # cluster-prod est le primary actuel
    source: cluster-prod      # Réplique depuis cluster-prod
  
  # Paramètres PostgreSQL
  postgresql:
    parameters:
      archive_timeout: "60s"  # Cohérence avec le primary
  
  # Définition des clusters externes
  externalClusters:
  - name: cluster-prod
    plugin:
      name: barman-cloud.cloudnative-pg.io
      parameters:
        barmanObjectName: minio-store
        serverName: cluster-prod
  - name: cluster-restore
    plugin:
      name: barman-cloud.cloudnative-pg.io
      parameters:
        barmanObjectName: minio-store
        serverName: cluster-restore

---
# Backup du cluster replica
apiVersion: postgresql.cnpg.io/v1
kind: Backup
metadata:
  name: backup-restore
  namespace: production
spec:
  cluster:
    name: cluster-restore
  method: plugin
  pluginConfiguration:
    name: barman-cloud.cloudnative-pg.io

---
# Backup planifié du replica
apiVersion: postgresql.cnpg.io/v1
kind: ScheduledBackup
metadata:
  name: scheduled-backup-restore
  namespace: production
spec:
  schedule: "0 26 15 * * 1-5"
  backupOwnerReference: self
  cluster:
    name: cluster-restore
  method: plugin
  pluginConfiguration:
    name: barman-cloud.cloudnative-pg.io
```

### Déploiement

```bash
kubectl apply -f 4-replica.yaml
```

### Vérification du Déploiement

```bash
# Vérifier le statut du replica
kubectl get cluster -n production cluster-restore

# Vérifier les pods
kubectl get pods -n production -l cnpg.io/cluster=cluster-restore

# Statut détaillé
kubectl cnpg status cluster-restore -n production
```

---

## Vérification de la Réplication

### 1. Tester la Réplication des Données

```bash
# Connectez-vous au primary
kubectl exec -it -n production cluster-prod-1 -- psql -U postgres

# Créer une base de données de test
CREATE DATABASE test_replication;
\c test_replication
CREATE TABLE test_table (id SERIAL PRIMARY KEY, data TEXT, created_at TIMESTAMP DEFAULT NOW());
INSERT INTO test_table (data) VALUES ('Test de réplication'), ('Données synchronisées');
SELECT * FROM test_table;
\q
```

```bash
# Vérifier sur le replica (lecture seule)
kubectl exec -it -n production cluster-restore-1 -- psql -U postgres

\c test_replication
SELECT * FROM test_table;
-- Les données doivent apparaître (avec un délai maximum de 60s)
\q
```

### 2. Monitoring de la Réplication

```bash
# Vérifier le lag de réplication
kubectl cnpg status cluster-restore -n production

# Vérifier les logs
kubectl logs -n production -l cnpg.io/cluster=cluster-restore -f
```

### 3. Architecture Actuelle

```
┌─────────────────────────────┐
│     CLUSTER PRIMARY         │
│    (cluster-prod)           │
│                             │
│  ┌─────────┐ ┌─────────┐    │
│  │ Pod-1   │ │ Pod-2   │    │
│  │(Primary)│ │(Standby)│    │
│  └─────────┘ └─────────┘    │
└─────────────┬───────────────┘
              │ WAL Archive
              │ (60s interval)
              ▼
    ┌─────────────────────┐
    │   Object Store      │
    │   (Scaleway S3)     │
    └─────────┬───────────┘
              │ WAL Restore
              ▼
┌─────────────────────────────┐
│     CLUSTER REPLICA         │
│   (cluster-restore)         │
│                             │
│  ┌─────────┐ ┌─────────┐    │
│  │ Pod-1   │ │ Pod-2   │    │
│  │(Replica)│ │(Replica)│    │
│  └─────────┘ └─────────┘    │
└─────────────────────────────┘
```

---

## Promotion du Replica en Primary

La promotion d'un replica en primary dans une topologie distribuée CloudNativePG se fait en deux étapes : la rétrogradation du primary actuel, puis la promotion du replica.

### Étape 1 : Rétrogradation du Primary Actuel

#### 1.1 Modifier la Configuration du Primary

Éditez le cluster primary pour le rétrograder en replica :

```bash
kubectl edit cluster cluster-prod -n production
```

Modifiez la section `replica` comme suit :

```yaml
replica:
  primary: cluster-restore    # Nouveau primary
  source: cluster-restore     # Source pour la réplication
```

#### 1.2 Récupérer le Token de Rétrogradation

Une fois la modification appliquée, CloudNativePG génère un `demotionToken` :

```bash
# Attendre que le token soit généré
kubectl get cluster cluster-prod -n production -o jsonpath='{.status.demotionToken}'
```

Exemple de sortie :
```
eyJzeXN0ZW1JZCI6IjcwNjcyNzYzNjU0MTk4NDI5NzIiLCJ0aW1lbGluZSI6MiwidGltZXN0YW1wIjoiMjAyNC0wMS0xNVQxMDozMDowMFoiLCJyZWRvTFNOIjoiMC8xNjAwMDAwIiwicmVkb1dhbEZpbGUiOiIwMDAwMDAwMTAwMDAwMDAwIn0=
```

### Étape 2 : Promotion du Replica

#### 2.1 Modifier la Configuration du Replica

Éditez le cluster replica pour le promouvoir :

```bash
kubectl edit cluster cluster-restore -n production
```

Modifiez la section `replica` en ajoutant le `promotionToken` :

```yaml
replica:
  primary: cluster-restore                          # Ce cluster devient primary
  promotionToken: <TOKEN_DE_RETROGRADATION>        # Token récupéré à l'étape 1.2
  source: cluster-prod                              # Ancien primary devient source
```

⚠️ **Important** : Les champs `primary` et `promotionToken` doivent être modifiés **simultanément** pour éviter un failover non contrôlé.

#### 2.2 Vérifier la Promotion

```bash
# Vérifier le statut du nouveau primary
kubectl cnpg status cluster-restore -n production

# Vérifier que l'ancien primary est maintenant replica
kubectl cnpg status cluster-prod -n production
```

### Étape 3 : Validation Post-Promotion

#### 3.1 Tester l'Écriture sur le Nouveau Primary

```bash
# Connectez-vous au nouveau primary
kubectl exec -it -n production cluster-restore-1 -- psql -U postgres

\c test_replication
INSERT INTO test_table (data) VALUES ('Test après promotion');
SELECT * FROM test_table ORDER BY id DESC LIMIT 3;
\q
```

#### 3.2 Vérifier la Réplication Inverse

```bash
# Vérifier sur l'ancien primary (maintenant replica)
kubectl exec -it -n production cluster-prod-1 -- psql -U postgres

\c test_replication
SELECT * FROM test_table ORDER BY id DESC LIMIT 3;
-- Les nouvelles données doivent apparaître
\q
```

### Architecture Après Promotion

```
┌─────────────────────────────┐
│     CLUSTER REPLICA         │
│   (cluster-prod)            │
│   [ANCIEN PRIMARY]          │
│                             │
│  ┌─────────┐ ┌─────────┐    │
│  │ Pod-1   │ │ Pod-2   │    │
│  │(Replica)│ │(Replica)│    │
│  └─────────┘ └─────────┘    │
└─────────────▲───────────────┘
              │ WAL Restore
              │
    ┌─────────────────────┐
    │   Object Store      │
    │   (Scaleway S3)     │
    └─────────▲───────────┘
              │ WAL Archive
              │ (60s interval)
┌─────────────┴───────────────┐
│     CLUSTER PRIMARY         │
│   (cluster-restore)         │
│   [NOUVEAU PRIMARY]         │
│                             │
│  ┌─────────┐ ┌─────────┐    │
│  │ Pod-1   │ │ Pod-2   │    │
│  │(Primary)│ │(Standby)│    │
│  └─────────┘ └─────────┘    │
└─────────────────────────────┘
```

---

## Dépannage

### Problèmes Courants

#### 1. Cluster en Cours de Bootstrap

```bash
# Si le cluster reste en statut "Setting up"
kubectl describe cluster cluster-restore -n production

# Vérifier les logs des pods
kubectl logs -n production -l cnpg.io/cluster=cluster-restore
```

#### 2. Problèmes de Connexion à l'Object Store

```bash
# Vérifier la configuration des secrets
kubectl get secret prod-secret -n production -o yaml

# Tester la connectivité
kubectl exec -it cluster-prod-1 -n production -- curl -I https://s3.fr-par.scw.cloud
```

#### 3. Réplication en Retard

```bash
# Vérifier le lag de réplication
kubectl cnpg status cluster-restore -n production

# Forcer un checkpoint sur le primary
kubectl exec -it cluster-prod-1 -n production -- psql -U postgres -c "CHECKPOINT;"
```

#### 4. Échec de Promotion

```bash
# Vérifier les événements Kubernetes
kubectl get events -n production --sort-by='.lastTimestamp'

# Vérifier les logs de l'opérateur
kubectl logs -n cnpg-system -l app.kubernetes.io/name=cloudnative-pg
```

### Commandes de Diagnostic

```bash
# État général des clusters
kubectl get cluster -n production

# Informations détaillées
kubectl cnpg status -n production

# Vérifier les backups
kubectl get backup -n production

# Vérifier les pods PostgreSQL
kubectl get pods -n production -l cnpg.io/cluster

# Logs en temps réel
kubectl logs -f -n production -l cnpg.io/cluster=cluster-prod
```

### Restauration d'Urgence

En cas de problème majeur, vous pouvez restaurer depuis un backup :

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: cluster-emergency
  namespace: production
spec:
  instances: 2
  bootstrap:
    recovery:
      source: cluster-prod
      recoveryTarget:
        targetTime: "2024-01-15 10:00:00"  # Point de restauration
  # ... reste de la configuration
```

---