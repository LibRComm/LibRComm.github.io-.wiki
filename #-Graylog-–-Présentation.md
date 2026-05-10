Graylog est une plateforme open-source de centralisation et d’analyse de journaux (logs). Elle permet de collecter, stocker et analyser les événements générés par les serveurs, applications, équipements réseau ou outils de sécurité d’un système d’information.

Concrètement, Graylog aide les équipes informatiques et de cybersécurité à :

- surveiller l’activité du système en temps réel ;
- rechercher rapidement des erreurs ou incidents ;
- détecter des comportements anormaux ou des tentatives d’intrusion ;
- recevoir des alertes automatiques en cas de problème ;
- créer des tableaux de bord pour suivre l’état de l’infrastructure.

La documentation officielle est disponible ici :  
[Qu'est ce que Graylog](https://go2docs.graylog.org/current/what_is_graylog/what_is_graylog.htm?TocPath=What%20Is%20Graylog%3F%7C_____0)



# Les principaux composants de la stack Graylog:

Une installation Graylog repose principalement sur trois composants :

### 1. Graylog

Graylog est la couche applicative principale. Il fournit l'interface utilisateur, les capacités de recherche, les alertes, les tableaux de bord et les fonctionnalités de traitement des données.

Il assure :

- la réception des logs provenant de différentes sources ;
- le traitement et la normalisation des données ;
- l’indexation des informations pour permettre des recherches rapides ;
- l’affichage des données via une interface web.

L’interface permet notamment :

- d’effectuer des recherches dans les journaux ;
- de créer des tableaux de bord personnalisés ;
- de visualiser les événements en temps réel ;
- de configurer des alertes et notifications.

En résumé, Graylog est le “centre de pilotage” de la solution.


### 2. Graylog Data Node

Le nœud de données Graylog est responsable de l'indexation, du stockage et de la recherche des données du journal. Il est construit sur OpenSearch et garantit que les logs entrants sont organisés et rendus consultables et exploitables.

Son rôle est de :

- conserver les données collectées ;
- permettre des recherches rapides dans les journaux ;
- assurer la communication sécurisée entre les différents nœuds ;
- faciliter l’extension de l’infrastructure si le volume de logs augmente.

Il améliore également la sécurité grâce à l’utilisation de certificats pour les échanges entre composants.



### 3. MongoDB

MongoDB ne stocke pas les logs eux-mêmes. MongoDB sert de base de données de configuration système.

Il conserve les informations nécessaires au fonctionnement de Graylog, par exemple :

- les comptes utilisateurs ;
- les rôles et permissions ;
- les paramètres de configuration ;
- les tableaux de bord ;
- les alertes ;
- les règles de traitement des logs (pipelines).


<img width="744" height="302" alt="1eef1bd9d98c41f38449dd998e75b644" src="https://github.com/user-attachments/assets/56a5d1d7-dd50-492a-b856-7799dec54e33" />


### 4. Composants optionnels:

Lors de la planification de votre déploiement Graylog, le Graylog Forwarder et Graylog Sidecar sont des composants facultatifs mais très bénéfiques qui peuvent améliorer la collecte et la gestion des données.

- Graylog Forwarder:

C'est une application légère conçue pour expédier les données du journal directement vers Graylog à partir d'emplacements ou d'appareils distants. Il simplifie l'ingestion de journaux dans les configurations distribuées, garantissant un transfert de données fiable et crypté tout en réduisant le besoin de configurations complexes. Le Graylog Forwarder est particulièrement utile pour les organisations disposant de systèmes géographiquement dispersés ou d'exigences de conformité pour une transmission sécurisée des journaux.

- Graylog Sidecar:

Le Graylog Sidecar agit comme un outil de contrôle léger pour gérer les collecteurs de journaux, tels que Filebeat, Winlogbeat ou NXLog, sur vos hôtes Windows, Linux et Mac. Il comble le fossé entre les sources de journaux et le serveur Graylog en fournissant une gestion centralisée des configurations de collecteurs.


# Schéma simplifié du fonctionnement

1.  Les équipements et applications envoient leurs logs à Graylog.
2.  Graylog traite et analyse les données.
3.  Les logs sont stockés dans le Data Node.
4.  MongoDB conserve la configuration de la plateforme.
5.  Les utilisateurs consultent les informations depuis l’interface web Graylog.
