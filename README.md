# Rapport de Lab : Déploiement Kubernetes d’un système MLOps Churn

## Introduction

Ce laboratoire a pour objectif de mettre en œuvre un pipeline MLOps complet pour une API de prédiction du churn client, en s’appuyant sur Docker et Kubernetes (Minikube).  
Le travail couvre l’ensemble du cycle de vie applicatif : préparation de l’environnement, conteneurisation, déploiement Kubernetes, gestion de la configuration, des secrets, de la santé applicative, du stockage persistant et de la sécurité réseau.

---

## Étape 1 : Préparation de l’environnement Kubernetes

### Remarque personnelle sur l’environnement de travail

Au début de la réalisation de ce lab, j’ai rencontré des difficultés techniques liées à l’environnement **Windows + Docker**, notamment des erreurs d’exécution des conteneurs de type :

> `exec /usr/local/bin/entrypoint: exec format error`

Cette erreur est due à une incompatibilité entre l’architecture CPU de la machine hôte et celle des images Docker utilisées (ARM64 vs amd64).

Afin de résoudre ce blocage et de garantir un environnement stable et fonctionnel, j’ai pris la décision de **basculer vers un environnement Linux (Ubuntu)** pour la suite du lab.

Dans ce contexte, la commande de démarrage de Minikube n’a pas été exécutée strictement sous la forme :

```bash
minikube start --driver=docker --kubernetes-version=v1.28.3
```

Cependant, les paramètres essentiels ont été respectés :

* **Utilisation du driver :** Docker
* **Déploiement de Kubernetes :** version `1.28.3`
* **Conformité :** Environnement local reproductible et conforme aux objectifs du lab.

## Préparation de l’environnement Kubernetes

L’environnement Kubernetes local a été initialisé à l’aide de **Minikube** avec le driver **Docker**.

### Actions réalisées :
* **Démarrage de Minikube** avec une version contrôlée de Kubernetes.
  
<img width="945" height="443" alt="image" src="https://github.com/user-attachments/assets/8c4bf738-33d2-432b-b536-c5ae9dfb8884" />

* **Création d’un namespace** dédié : `churn-mlops`.
  
<img width="945" height="110" alt="image" src="https://github.com/user-attachments/assets/d8c627f3-e2e6-4b84-9a77-6b0b387b5fd3" />

* **Basculement du contexte** courant vers ce namespace.
  
<img width="945" height="42" alt="image" src="https://github.com/user-attachments/assets/0ec130d8-6d7a-409f-a2a1-86569305a2de" />

* **Vérification de la disponibilité** du cluster et des Pods.

<img width="945" height="240" alt="image" src="https://github.com/user-attachments/assets/5c3dd68b-7f04-4ece-b81d-3847d66e53cc" />

<img width="945" height="69" alt="image" src="https://github.com/user-attachments/assets/a35cec1f-6632-4162-a83f-a3b0c4d01038" />

> Cette étape garantit un environnement isolé et reproductible pour le déploiement de l’API.

## Étape 2 : Préparation de l’environnement Python et des dépendances

L’API Churn repose sur Python 3.12, afin de garantir la compatibilité entre l’entraînement et l’inférence du modèle.

**Actions effectuées :**

* Création d’un environnement virtuel Python 3.12
  
<img width="945" height="41" alt="image" src="https://github.com/user-attachments/assets/9a0485d5-86e4-4321-b631-ada68391de6c" />

* Mise à jour de pip
<img width="945" height="220" alt="image" src="https://github.com/user-attachments/assets/cf7d78ac-2032-4155-b0c1-68171f824e8b" />

* Définition explicite des dépendances dans requirements.txt

<img width="945" height="36" alt="image" src="https://github.com/user-attachments/assets/7fabf446-98e3-485a-9092-51ff0dce52bf" />

<img width="945" height="210" alt="image" src="https://github.com/user-attachments/assets/6310474e-32a3-4cb8-af98-aff55aeaa784" />


* Installation des dépendances

<img width="945" height="485" alt="image" src="https://github.com/user-attachments/assets/e9608481-6072-4904-9a6b-9efee2acb5d8" />

Le verrouillage des versions (scikit-learn, pandas, numpy, joblib) permet d’éviter toute incompatibilité entre le modèle entraîné et celui chargé par l’API.

## Étape 3 : Organisation du projet et des manifests Kubernetes

Un dossier `k8s/` a été créé pour centraliser l’ensemble des manifests Kubernetes.

<img width="945" height="36" alt="image" src="https://github.com/user-attachments/assets/323f3309-ab86-4f2c-9101-eb40449d7042" />

**Structure du projet :**
#### Vérification :
```text
mlops-lab-01/
 ├── src/
 ├── data/
 ├── models/
 ├── logs/
 ├── registry/
 ├── k8s/
 └── ...
```
<img width="945" height="456" alt="image" src="https://github.com/user-attachments/assets/27e0fa33-94f5-49d9-a6b4-03ad76619122" />

## Étape 4 : Construction de l’image Docker versionnée

L’image Docker de l’API a été construite avec un tag versionné (v1), évitant l’utilisation du tag latest.

**Actions réalisées :**

* Construction de l’image churn-api:v1

<img width="945" height="425" alt="image" src="https://github.com/user-attachments/assets/c585f65b-0fd3-43be-9ece-17d7b326f3e8" />

* Vérification de l’image dans le registre Docker local

<img width="945" height="46" alt="image" src="https://github.com/user-attachments/assets/65c61d99-9bd6-4b08-b613-e6c732f49004" />

La version explicite est essentielle pour la traçabilité et les mises à jour contrôlées.

## Étape 5 : Chargement explicite de l’image dans Minikube

Minikube utilisant son propre démon Docker, l’image a été chargée manuellement :

* Export de l’image Docker au format .tar
  
<img width="1494" height="35" alt="image" src="https://github.com/user-attachments/assets/5d863966-252c-4598-9aca-ca20696e6ef9" />

* Chargement de l’image dans Minikube
  
<img width="1366" height="31" alt="image" src="https://github.com/user-attachments/assets/b78f2298-b856-4805-9311-ae15851dcbdb" />

* Vérification de sa disponibilité
  
<img width="945" height="46" alt="image" src="https://github.com/user-attachments/assets/1e269b49-0e56-4fe3-8414-02ae093d2bca" />


Cette étape garantit que Kubernetes utilise bien la bonne version de l’image.

## Étape 6 : Déploiement Kubernetes pour l’API churn

Cette étape consiste à créer un Deployment Kubernetes pour déployer l’API churn avec haute disponibilité et suivi du rollout.

### Actions réalisées

1. **Création du dossier `k8s/` et du fichier `deployment.yaml`**
   
<img width="945" height="29" alt="image" src="https://github.com/user-attachments/assets/beea10b5-9637-4895-9e55-ad7b22f3b9b8" />

<img width="945" height="32" alt="image" src="https://github.com/user-attachments/assets/97ab6550-3e92-496b-8195-801af28dd47b" />

2. **Application du manifest dans le cluster Kubernetes**
   
<img width="945" height="49" alt="image" src="https://github.com/user-attachments/assets/516343ec-12dd-486a-98af-e74cb578a6f5" />

3. **Suivi du rollout pour s’assurer que les Pods démarrent correctement**

<img width="945" height="42" alt="image" src="https://github.com/user-attachments/assets/f05ab437-5759-4852-9deb-2717b99eb4de" />

4. **Vérification de l’état des Pods**
   
<img width="945" height="64" alt="image" src="https://github.com/user-attachments/assets/3a6a1e1f-0488-448d-abc4-ec594194c3ad" />

Cette série d’actions a permis de :

* Déployer l’API churn avec 2 réplicas pour la haute disponibilité
* S’assurer que chaque Pod est correctement lancé et prêt à recevoir du trafic
* Garantir une gestion reproductible du déploiement grâce au manifest YAML

## Étape 7 : Exposer l’API via un Service NodePort

Cette étape consiste à créer un Service Kubernetes de type **NodePort** afin d’exposer l’API churn vers l’extérieur et permettre les tests.

### Actions réalisées

1. **Création du fichier `service.yaml`**

<img width="945" height="31" alt="image" src="https://github.com/user-attachments/assets/1d20cd59-4651-4a3a-9a10-3f1726887c2c" />

2. **Application du Service dans le cluster**
  
<img width="945" height="49" alt="image" src="https://github.com/user-attachments/assets/486974b9-5f5a-4510-8f37-7e4290fed262" />

3. **Vérification de la création du Service**

<img width="945" height="64" alt="image" src="https://github.com/user-attachments/assets/fd2d82de-581d-4302-b1f0-80ec7b9b3381" />

4. **Affichage des détails du Service**

<img width="945" height="392" alt="image" src="https://github.com/user-attachments/assets/36225ae5-b5c5-492d-b18a-0dc5ef59db4c" />

5. **Ouvrir l’accès à la communication avec le cluster**

<img width="945" height="129" alt="image" src="https://github.com/user-attachments/assets/54b9b3a3-b47a-4bdd-8dcb-12a919220cf8" />

6. **Tester l’API**

<img width="945" height="483" alt="image" src="https://github.com/user-attachments/assets/dce6aff1-7652-4e7d-be16-7394b804f584" />

## Étape 8 : Injection de la configuration MLOps via ConfigMap

Cette étape vise à externaliser la configuration de l’API churn à l’aide d’un **ConfigMap Kubernetes**, afin d’éviter toute modification de l’image Docker lors d’un changement de configuration.

### Actions réalisées

1. **Création du fichier `configmap.yaml`**

<img width="945" height="35" alt="image" src="https://github.com/user-attachments/assets/49431208-e62e-4e8e-8b10-77631d5062ca" />

<img width="945" height="192" alt="image" src="https://github.com/user-attachments/assets/3b7b48ae-a52c-4f53-9636-78e75d559291" />

2. **Appliquer :**

<img width="945" height="47" alt="image" src="https://github.com/user-attachments/assets/8aed8901-9978-4b1f-bc85-0b93dc14a32f" />

3. **Visualiser la création du ConfigMap :**
   
<img width="945" height="71" alt="image" src="https://github.com/user-attachments/assets/d0e7ec02-b029-45ed-9578-b9de76e5c2d8" />

4. **Afficher le contenu du ConfigMap :**

<img width="945" height="398" alt="image" src="https://github.com/user-attachments/assets/9e380e2c-fed8-4a9e-a6be-a06656cde2e2" />

5. **Injection des variables d’environnement dans le Deployment :**

Le fichier k8s/deployment.yaml a été modifié pour injecter les variables du ConfigMap dans le conteneur.

<img width="1591" height="892" alt="image" src="https://github.com/user-attachments/assets/3c600fa0-aadc-48b3-962e-ef428d2e3b58" />

6. **Réappliquer le Deployment :**

<img width="945" height="50" alt="image" src="https://github.com/user-attachments/assets/5920bf78-0181-47e3-81a0-9f255d8e70b7" />

7. **Suivre le rollout et vérifier que les variables sont bien injectées dans un Pod :**

<img width="945" height="109" alt="image" src="https://github.com/user-attachments/assets/ab314eef-52d7-4051-84b9-891632ad936a" />

<img width="945" height="66" alt="image" src="https://github.com/user-attachments/assets/17624dc7-bfe9-4c45-a29e-ecc7f72a7152" />

Cette étape a permis de :

* Séparer la configuration applicative du code
* Modifier dynamiquement les paramètres MLOps sans rebuild de l’image Docker
* Respecter les bonnes pratiques Kubernetes en matière de configuration

## Étape 9 : Gestion des secrets Kubernetes (MONITORING_TOKEN)

Cette étape consiste à gérer de manière sécurisée une information sensible (token de monitoring) à l’aide d’un **Secret Kubernetes**, afin d’éviter toute exposition directe dans le code ou les images Docker.

### Actions réalisées

1. **Encodage d’une valeur sensible en Base64**

<img width="912" height="45" alt="image" src="https://github.com/user-attachments/assets/27fb8905-0a38-46c4-92d2-dc95fa26f9e3" />

2. **Création du fichier secret.yaml et application du Secret dans le cluster**

<img width="856" height="46" alt="image" src="https://github.com/user-attachments/assets/e43c7e0a-81f6-4c5d-b1ab-41ab965ec5a0" />

3. **Vérification de la création du Secret et affichage des détails du Secret**

<img width="856" height="216" alt="image" src="https://github.com/user-attachments/assets/c26dbc57-1423-41e2-a275-416805b5f5a0" />

4. **Injection du Secret dans le Deployment et Réapplication :**

<img width="1048" height="50" alt="image" src="https://github.com/user-attachments/assets/ed577829-d902-4cbc-acac-1ac21356c7df" />

5. **Vérification du redémarrage, l’état des Pods ainsi que la variable d’environnement est bien injectée dans un Pod :**

<img width="940" height="112" alt="image" src="https://github.com/user-attachments/assets/492af996-4238-4ce7-a395-a9812351642a" />

Cette étape a permis de :

* Stocker les informations sensibles de manière sécurisée
* Éviter l’exposition des secrets dans les manifests ou le code
* Respecter les bonnes pratiques de sécurité Kubernetes

## Étape 10 : Mise en place des endpoints de santé et préparation des probes Kubernetes

Cette étape consiste à ajouter des **endpoints de santé** dans l’API FastAPI afin de permettre à Kubernetes de surveiller correctement l’état de l’application via les probes (startup, readiness, liveness).

### Actions réalisées

1. **Ajout des endpoints de santé dans l’API FastAPI**

<img width="1686" height="898" alt="image" src="https://github.com/user-attachments/assets/bb4954f0-6564-42d6-a52b-ecbbcaa19bda" />

2. **Reconstruction de l’image Docker de l’API**

<img width="945" height="352" alt="image" src="https://github.com/user-attachments/assets/f4071fea-6fc9-4656-9f3e-8edf655a74bd" />

3. **Exporter l’image Docker et la charger dans Minikube**

<img width="962" height="43" alt="image" src="https://github.com/user-attachments/assets/6e2b1872-350b-45db-b3e0-a749d392c917" />

Cette étape a permis de :

* Pournir à Kubernetes des endpoints dédiés pour surveiller l’état de l’API
* Distinguer clairement les phases de démarrage, de disponibilité et de santé
* Préparer l’intégration correcte des probes Kubernetes dans le Deployment
* Garantir une supervision fiable de l’API churn en environnement MLOps

## Étape 11 : Configuration des probes Kubernetes (Liveness, Readiness et Startup)

Cette étape consiste à configurer les **probes Kubernetes** afin d’assurer la résilience, la disponibilité et le bon cycle de vie de l’API churn déployée.

### Actions réalisées

1. **Modification du Deployment pour ajouter les probes**

<img width="1494" height="896" alt="image" src="https://github.com/user-attachments/assets/60ed3ee0-c830-4b7c-880b-0c686175f6e3" />

2. **Réapplication du Deployment et vérification détaillée des Pods :**

<img width="931" height="398" alt="image" src="https://github.com/user-attachments/assets/6a2e7097-4b3d-4b37-9d77-937e0a98d932" />

3. Redéploiment de l’application dans le cluster Kubernetes et vérification des pods :

<img width="945" height="150" alt="image" src="https://github.com/user-attachments/assets/aa5d53b4-91d5-40e5-8be1-a34951a041e5" />

Cette étape a permis de :

* détecter automatiquement les défaillances de l’API grâce à la liveness probe ;
* contrôler la disponibilité réelle des Pods avant l’acheminement du trafic via la readiness probe ;
* valider le démarrage complet de l’application à l’aide de la startup probe ;
* renforcer la résilience du système par le redémarrage automatique des Pods défaillants.

## Étape 12 : Mise en place d’un volume persistant pour le registry et les logs

Cette étape vise à assurer la **persistance des données critiques** (modèles entraînés, registry et logs applicatifs) à l’aide d’un **PersistentVolumeClaim (PVC)**, afin que ces données soient conservées même en cas de redémarrage ou de recréation des Pods.

### Actions réalisées

### 1. Création du PersistentVolumeClaim (PVC)

Le PVC permet de stocker durablement les modèles et les logs de l’API churn.

#### Création du fichier `pvc.yaml`

<img width="982" height="34" alt="image" src="https://github.com/user-attachments/assets/12dffcea-b389-4ec5-aa31-3d9ec6a2ce40" />

#### Application du PVC

<img width="899" height="47" alt="image" src="https://github.com/user-attachments/assets/fbd8288d-7ed8-49de-986f-47ee6e98d4df" />

#### Vérification de la création du PVC

<img width="917" height="70" alt="image" src="https://github.com/user-attachments/assets/c708085c-2167-4f6c-999e-8601ffdc121e" />

### 2. Création et exécution du Job d’entraînement

#### Création et application du Job

<img width="945" height="52" alt="image" src="https://github.com/user-attachments/assets/48a9b234-249d-482e-951c-4ec80d13efa6" />

### Attente de la fin du Job

<img width="945" height="55" alt="image" src="https://github.com/user-attachments/assets/25eaf123-d271-44b5-b226-d21b544ce3b0" />

#### 3. Montage du volume persistant dans le Deployment de l’API

#### Après Ajout du volume dans spec.template.spec du Deployment, Montage du volume dans le conteneur api nous passons à la réapplication

<img width="920" height="44" alt="image" src="https://github.com/user-attachments/assets/1e917e1e-57bc-4212-a6a2-8ee8381c4a75" />

#### Vérificationque du redéarrage correcte  des Pods  :

<img width="907" height="99" alt="image" src="https://github.com/user-attachments/assets/8bfd65e7-c66d-4f0b-bc3e-911154ac7ffe" />

#### Vérification que les dossiers sont bien accessibles depuis un Pod :

<img width="945" height="66" alt="image" src="https://github.com/user-attachments/assets/db10e530-562e-4755-9705-fcdd5060a52e" />

Cette étape a permis de :

* garantir la persistance des modèles et des logs indépendamment du cycle de vie des Pods ;
* initialiser le stockage avec un premier modèle via un Job Kubernetes ;
* partager de manière fiable les artefacts entre les phases d’entraînement et d’inférence ;
* renforcer la robustesse et la traçabilité du système MLOps.

## Étape 12 : Sécurisation réseau avec NetworkPolicy

Cette étape consiste à renforcer la **sécurité réseau du cluster Kubernetes** en limitant explicitement les communications entrantes vers les Pods de l’API churn à l’aide d’une **NetworkPolicy**.

### Actions réalisées

1. **Application de la NetworkPolicy**

<img width="978" height="45" alt="image" src="https://github.com/user-attachments/assets/6ba32ae5-ef49-465e-9254-8e78e66eb4c8" />
  
3. **Vérification de la NetworkPolicy**

<img width="945" height="63" alt="image" src="https://github.com/user-attachments/assets/a5159ddf-2829-412e-91d3-ff29b07e02bb" />

Cette étape a permis de :

* restreindre l’accès réseau aux Pods de l’API churn ;
* autoriser uniquement les communications internes nécessaires au fonctionnement du service ;
* réduire la surface d’attaque du cluster Kubernetes ;
* renforcer la sécurité globale de l’architecture MLOps.

## Étape 14 : Vérifications finales du système MLOps

Cette étape vise à valider le **bon fonctionnement global** du système MLOps déployé sur Kubernetes, en vérifiant l’état des composants, l’accessibilité de l’API et l’exécution des mécanismes de monitoring.

1. **Vérification de l’état des Pods de l’API churn**

<img width="880" height="82" alt="image" src="https://github.com/user-attachments/assets/73c821d6-1914-4edd-aef5-abdef25b619d" />

2. **Vérification des Services Kubernetes**

<img width="942" height="66" alt="image" src="https://github.com/user-attachments/assets/cf8cae83-392d-45e2-84fb-3f85c01adc67" />

3. **Test de l’endpoint de santé /health**

<img width="945" height="140" alt="image" src="https://github.com/user-attachments/assets/4e916517-83ae-4305-88a3-5f83aafc07ef" />

<img width="945" height="484" alt="image" src="https://github.com/user-attachments/assets/8a8b9b6a-4f0e-4954-80f1-34142c4b7679" />

4. **Envoi de requêtes de prédiction /predict**

Plusieurs requêtes de prédiction ont été envoyées afin de valider le fonctionnement du pipeline d’inférence et la stabilité du service sous charge légère.

<img width="945" height="622" alt="image" src="https://github.com/user-attachments/assets/9e050eec-0083-4508-a61a-94972c7235fb" />

<img width="945" height="448" alt="image" src="https://github.com/user-attachments/assets/01a0bda8-47bf-422e-bd11-3349a759ab3b" />

5. **Exécution de la détection de drift dans un Pod**

<img width="945" height="230" alt="image" src="https://github.com/user-attachments/assets/d3aaa2c1-e383-4b53-a0f2-67c67a19e345" />

<img width="945" height="237" alt="image" src="https://github.com/user-attachments/assets/f8b376b5-563d-490d-abf0-73aef2f85603" />

Cette étape a permis de :

* valider le bon état de l’ensemble des composants Kubernetes ;
* confirmer l’accessibilité et la stabilité de l’API churn ;
* vérifier le fonctionnement des endpoints de santé et de prédiction ;
* s’assurer que le monitoring du drift est opérationnel dans le cluster.
