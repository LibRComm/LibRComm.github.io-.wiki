Crowdsec Security Engine est une solution légère et open-source de cybersécurité qui repose sur une approche collaborative pour détecter et contrer les menaces en temps réel. Elle empêche les acteurs malveillants d'accéder à vos systèmes à différents niveaux, en utilisant l'analyse des journaux et des requêtes HTTP avec des modèles de menaces appelés scénarios.


# Comprendre Crowdsec:

## Détection des menaces:

L'objectif principal de Crowdsec est de protéger vos systèmes contre les acteurs malveillants en surveillant plusieurs sources d'informations, principalement les logs et les requêtes HTTP.
* **Analyse des journaux effectuée par le log processor**: Crowdsec analyse des logs générés par vos systèmes (serveurs web, os, pare-feu...). 
Le composant **Parser** est utilisé pour traiter et structurer les logs des systèmes ou applications.

* **Requêtes HTTP**: elles sont effectuées par la fonctionnalité Appsec qui fait partie du Log Processor.


## Modèles de menaces, les scénarios:

Les modèles de menaces dans Crowdsec sont des scénarios qui définissent des règles pour identifier des comportements malveillants. Ces scénarios sont écrits en YAML et contiennent des règles qui appliquent des analyses basées sur des comportements ou des motifs spécifiques d'attaques. Ces scénarios sont utilisés pour détecter des événements anormaux dans les logs et les requêtes.

Par défaut, Crowdsec inclut une large collection de scénarios pré-définis, comme des attaques par force brute, des scans de vulnérabilités ou des tentatives d'injection SQL... Ces scénarios sont continuellemet mis à jour par la communauté.


## Approche modulaire et détection basée sur le comportement:

Crowdsec adopte une approche modulaire, ce qui signifie que l’utilisateur peut choisir d'activer ou de désactiver des composants en fonction de ses besoins.

### Composants principaux de Crowdsec:

   * Le log processor: c'est le moteur de détection et d'analyse des comportements malveillants basé sur les logs. Il applique les scénarios.
   * Bouncer: il s'agit du composant qui effectue des actions concrètes pour bloquer les menaces détectées (action de remédiation). Un bouncer peut-être intégré à un pare-feu, un reverse proxy ou une plateforme cloud. Il peut par exemple bloquer une IP malveillante...
   * L'API locale: elle agit comme un intermédiaire entre le Log Processor, les composants de remédiation et l'API centrale (CAPI) pour partager des alertes et recevoir des liste de blocage.
   * L'API Centrale: elle sert de passerelle aux participants du réseau pour se connecter et communiquer avec le réseau de Crowdsec. Elle reçoit les signaux d'attaque de tous les moteurs de sécurité participants, puis redistribue les décisions de la communauté.
   * La console Crowdsec: c'est l'interface web qui permet de gérer les alertes, les décisions, de visualiser et utiliser les blockliste ainsi que de gérer ses clés API.


### Détection basée sur le comportement:

Crowdsec analyse le comportement des utilisateurs et des systèmes plutôt que de se baser uniquement sur des signatures connues. 

Par exemple, si un comportement anormal (tentatives de connexion multiples, requêtes inhabituelles..) est détecté par des scénarios, le moteur Crowdsec déclenche une alerte ou une action de remédiation.

Pour plus d'informations, se référer à la documentation officielle: https://doc.crowdsec.net/docs/next/concepts.

<img width="985" height="497" alt="1a06563451da411c91c7bc3f1eed944d" src="https://github.com/user-attachments/assets/43632dfc-fd81-4dbd-ae04-451e61568d22" />


# Installer et configurer Crowdsec sur OPNsense:

Sélectionner **Système**, **Firmware** puis **Greffons** (plugins). 

Cliquer sur **"+"** pour installer le plugin.

<img width="1203" height="352" alt="5a9825a816204e7087edae10313cc996" src="https://github.com/user-attachments/assets/b075c434-2d89-4656-bcb1-fe13823738dd" />


Aller ensuite dans l'onglet **Services**, **Crowdsec**, **Paramètres**.

Vérifier que les cases ci-dessous soient cochées puis cliquer sur **Appliquer** pour activer Crowdsec.

<img width="1066" height="683" alt="f292c4e4805c4ce4af574841441c6b86" src="https://github.com/user-attachments/assets/ddbda464-f8b8-4ec1-8fa3-1c024027b00f" />

Crowdsec va créer automatiquement 2 règles de pare-feu flottantes pour bloquer les adreses IPv4/IPv6 malveillantes entrantes si l'IDS est activé. Cela offre une protection à l'échelle du réseau. 

Cependant, vous pouvez également créer des règles de pare-feu pour bloquer toutes les connexions sortantes aux IP malveillantes. Si pour une raison quelconque, un utilisateur/machine de votre réseau tente d'initier une connexion à une IP malveillante, ce sera autorisé, à moins que vous ne bloquiez la connexion.

Vous pouvez donc créer 2 règles flottantes pour votre interface LAN en accédant à **Pare-feu**, **Règles**, **Flottantes**. Sélectionner votre interface, utilisez **any** comme adresse source et l'alias _crowdsec_blacklits_ comme destination. 

Vous devez créer une règle distincte pour IPv4 et IPv6.

<img width="1235" height="566" alt="c3eb1eb82f184f609c0af64eee3943db" src="https://github.com/user-attachments/assets/1a333c38-f43b-4726-99c7-eced8415f9a6" />

<img width="1230" height="654" alt="a490ecb800eb44aebeafe39cc054a944" src="https://github.com/user-attachments/assets/5e631e7f-85e7-46a8-993a-bca63eb14875" />


Enregistrez-vous sur la console Crowdsec : https://app.crowdsec.net/signup.

Ajouter votre OPNsense à la console en vous connectant à la console OPNsense ou via SSH (l'utilisateur doit pouvoir effectuer des commandes sudo) et en copiant la commande d'enrôlement transmise sur la page Engine de Crowdsec.

<img width="582" height="257" alt="a31af2b20e104c74968d0eee9cc3f328" src="https://github.com/user-attachments/assets/a1855ce3-49a4-40e3-a852-f45cdc038239" />

Accepter ensuite l'enrôlement depuis l'interface de la console Crowdsec.

Une fois l'enrôlement effectué, vous pourrez voir votre OPNsense dans la console.

<img width="741" height="309" alt="98f4aaca85fe413589945065eb8fc625" src="https://github.com/user-attachments/assets/adac4851-1bea-46be-9f18-f952fdd65162" />

Depuis la version 1.6.3, les réseaux IP privés sont mis en liste blanche par défaut. Cela signifie par exemple qu'une adresse IP d'un LAN qui est sur 192.168.x.y ne sera pas bloquée par une décision (les liste de blocage des communautés ne contiennent pas d'IP privées).


