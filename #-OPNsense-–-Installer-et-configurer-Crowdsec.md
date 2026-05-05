CrowdSec est une solution open-source de cybersécurité légère qui adopte une approche collaborative pour détecter et contrer les menaces en temps réel.
Son rôle principal est d’analyser des événements (principalement des logs) afin d’identifier des comportements malveillants, puis de déléguer les actions de blocage à des composants dédiés.


# Comprendre Crowdsec:

## Détection des menaces:

CrowdSec repose avant tout sur l’analyse de données issues de vos systèmes.

### Analyse des logs:

Le cœur de CrowdSec est le **log processor**, qui analyse les journaux générés par vos services (serveurs web, système, pare-feu, etc.).

Le traitement suit plusieurs étapes :

1. Collecte des logs
1. Parsers : ils transforment les logs bruts en données structurées
1. Scénarios : ils analysent ces données pour détecter des comportements suspects

### Analyse des requêtes HTTP:

Les requêtes HTTP peuvent être analysées de deux façons :

* Indirectement via les logs (ex : logs Nginx ou Apache)
* Directement via AppSec, le module WAF (Web Application Firewall) de CrowdSec

AppSec est un composant complémentaire, distinct du log processor, qui permet une analyse en temps réel des requêtes HTTP et le blocage immédiat de certaines attaques.


## les scénarios (détection comportementale):

Les scénarios sont au cœur de la détection dans CrowdSec.

Ce sont des règles définies en YAML qui permettent d’identifier des comportements malveillants à partir des événements analysés.

Contrairement à une approche basée uniquement sur des signatures, CrowdSec privilégie une analyse comportementale.
Par exemple :

* Multiples tentatives de connexion → brute force
* Scan de nombreuses URLs → reconnaissance
* Requêtes suspectes → tentative d’injection

Lorsqu’un scénario est déclenché, CrowdSec génère une alerte, qui peut ensuite mener à une décision (ex : bannissement d’une IP).


## Approche modulaire et détection basée sur le comportement:

Crowdsec adopte une approche modulaire, ce qui signifie que l’utilisateur peut choisir d'activer ou de désactiver des composants en fonction de ses besoins.

### Composants principaux de Crowdsec:

   * Le log processor: c'est le moteur de détection et d'analyse des comportements malveillants basé sur les logs. Il applique les scénarios.
   * Bouncer: il s'agit du composant qui effectue des actions concrètes pour bloquer les menaces détectées (action de remédiation). Un bouncer peut-être intégré à un pare-feu, un reverse proxy ou une plateforme cloud. Il peut par exemple bloquer une IP malveillante...
   * L'API locale: elle agit comme un intermédiaire entre le Log Processor, les bouncers et l'API centrale (CAPI). Elle stocke les alertes et décisions localement et permet aux bouncers de les consulter.
   * L'API Centrale: elle sert de passerelle aux participants du réseau pour se connecter et communiquer avec le réseau de Crowdsec. Elle reçoit les signaux d'attaque de tous les moteurs de sécurité participants, puis redistribue les décisions de la communauté.
   * La console Crowdsec: c'est l'interface web qui permet de gérer les alertes, les décisions, de visualiser et utiliser les blocklists ainsi que de gérer ses clés API.


### Une approche collaborative:

Chaque instance Crowdsec contribue à un système de défense global en partageant des informations anonymisées sur les attaques détectées.
En retour, elle bénéficie d’une base de données enrichie d’attaquants connus.

Pour plus d'informations, se référer à la documentation officielle: https://doc.crowdsec.net/docs/next/concepts.

<img width="985" height="497" alt="1a06563451da411c91c7bc3f1eed944d" src="https://github.com/user-attachments/assets/43632dfc-fd81-4dbd-ae04-451e61568d22" />


***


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


