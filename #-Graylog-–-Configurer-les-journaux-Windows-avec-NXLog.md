Avant que Graylog puisse commencer à collecter et à traiter les données du journal, vous avez besoin que les données circulent dans l'environnement.

Pour collecter les données, vous devez créer une **entrée (Input)**. Les entrées spécifient comment Graylog communique avec vos sources de données, lui permettant de recevoir des journaux provenant de divers serveurs, applications ou périphériques réseau.

# Sélectionner et ingérer des sources de journaux:

L'ingestion de journaux dans Graylog commence par savoir quels journaux apporteront le plus de valeur à votre organisation. Ce guide vous aide à évaluer la large gamme de sources de journaux potentielles et à identifier celles qui sont les plus pertinentes pour votre environnement.

## Quoi surveiller sur les points de terminaison:

Les points finaux sont des surfaces d’attaque principales. Les données de point de terminaison comprennent les journaux, les événements et la télémétrie collectés à partir d'ordinateurs de bureau, d'ordinateurs portables, de serveurs et parfois d'appareils mobiles.

* **Journaux de processus et d'exécution**: Suivi de chaque processus créé et de ses relations parent/enfant. Utilisez ces journaux pour suivre les relations suspectes ou inattendues entre les processus.

* **Journaux d'activité du système de fichiers**: Surveille la création, la modification et la suppression de fichiers. Cette activité détecte le cryptage des ransomwares, les logiciels malveillants déposés sur le disque ou la falsification de fichiers critiques.

* **Journaux de modifications du registre et de la configuration** (Spécifique à Windows) : surveille les modifications apportées aux clés de registre.

*  **Journaux des événements de connexion et d'authentification des utilisateurs**: Surveille les connexions locales, les sessions RDP et les escalades de privilèges. Ces journaux aident à repérer le vol d’informations d’identification, l’utilisation abusive des privilèges ou les tentatives de mouvement latéral.


## Quoi surveiller dans les données réseau:

* **Requêtes DNS**: Recherchez des requêtes DNS vers des domaines malveillants connus ou des domaines nouvellement enregistrés.

* **Journaux de pare-feu et de proxy**: Affiche ce qui est autorisé ou bloqué en périphérie et ce à quoi on accède sur le Web. Des blocs répétés pour le même hôte pourraient indiquer un sondage ou une attaque par force brute. Recherchez l'accès aux URL suspectes ou aux sources de téléchargement ainsi que le trafic contournant les proxys requis.

* **Journaux de trafic et de flux IP**: Révèle qui parle à qui, quelle quantité de données se déplace et sur quels ports. Recherchez des connexions sortantes vers des adresses IP sur liste noire ou des adresses IP dans des géolocalisations inattendues. Des transferts soudains et importants de données pourraient indiquer une exfiltration potentielle. Faites également attention aux protocoles ou ports anormaux, tels que RDP sur les ports non‑standard.

* **Trafic à mouvement latéral**: Une fois que les attaquants ont pénétré dans un réseau, ils se déplacent souvent latéralement via SMB, RDP, SSH, etc. Soyez attentif au trafic peer-to-peer inhabituel entre des systèmes qui ne communiquent normalement pas, ainsi qu'aux poussées soudaines de tentatives d'authentification sur le réseau.


## Mappez les données à Graylog:

Le tableau ci-dessous répertorie les sources de données de point de terminaison courantes et montre comment les ingérer dans Graylog à l'aide des entrées appropriées:

<img width="1039" height="843" alt="3492b290ed6149b6b771d3bf00402c5e" src="https://github.com/user-attachments/assets/a005f033-7f1c-4cb9-a3cd-b396b77c6bea" />
<img width="1039" height="445" alt="a82248e63bec46f695b3260bfb3b3548" src="https://github.com/user-attachments/assets/c757d0f5-eb15-454b-aa4a-9e3e02294d9f" />


## Entrées génériques:

Graylog fournit des types d’entrée génériques basés sur des protocoles et des formats de journaux courants qui permettent d’ingérer de nombreuses sources de données différentes. Les entrées suivantes peuvent être utilisées pour s'adapter à une large gamme de types de journaux :

* Beats 

* CEF (Common Event Format)

* GELF

* Raw/Plaintext

* Syslog

Chaque type d'entrée offre plusieurs options de configuration, vous permettant de sélectionner la méthode qui correspond le mieux à votre environnement et à vos exigences en matière de données.

Pour plus d'informations, vous pouvez consulter la documentation Graylog: https://go2docs.graylog.org/7-0/getting_in_log_data/inputs.htm?tocpath=Get%20in%20Logs%7CInputs%7C_____0


## Choix de l'entrée pour intégrer les logs Windows dans Graylog:

La documentation officielle précise que pour intégrer les logs d'événements sysmon, nous devons utiliser les entrées génériques Beats (winlogbeat) ou GELF (NXLog).

<img width="1039" height="122" alt="c33528ca023f42e48dd35c0f69f77240" src="https://github.com/user-attachments/assets/b653dc75-b739-4207-8682-9b7677398c80" />

NXLog associé au format GELF est la solution que j'ai retenu pour la remontée des logs Windows vers Graylog grâce à sa compatibilité et sa simplicité d’intégration.


# Créer une input pour intégrer les journaux d'événements Windows dans Graylog:

1. Ouvrez l'interface Web de Graylog et accédez à **Système > Entrées**.

2. Choisissez un type d'entrée  dans la liste déroulante, **Sélectionner l'entrée** et cliquez **Lancer une nouvelle entrée**.

La capture d'écran ci-dessous montre la création de l'input avec `GELF UDP` . Il est précisé dans la documentation de NXLog que le serveur Graylog doit avoir une entrée `GELF_UDP` configurée et exécutée pour accepter les journaux de NXLog. (https://docs.nxlog.co/integrate/graylog.html).

<img width="598" height="164" alt="8c94ec4361f1488c98a586fc057b77e3" src="https://github.com/user-attachments/assets/927ebdc1-da02-4ff5-a0bd-66c80280232e" />

3. Précisez les paramètres d'entrée dans la fenêtre de dialogue. Par exemple, pour créer une nouvelle entrée GELF UDP :

   * Donnez un titre à votre entrée.
   * Sélectionnez votre noeud Graylog où cette entrée doit commencer, ou activer l'option **Global** pour la démarrer sur tous les nœuds.
   * Spécifiez l'adresse IP à laquelle l'entrée écoutera les connexions dans le champ **Bind address**. (soit l'IP de votre serveur Graylog soit 0.0.0.0 pour qu'elle soit accessible sur toutes les interfaces réseau de votre hôte Graylog).
   * Spécifiez le numéro de port sur lequel l'entrée écoutera dans le **Port** champ. (12201 par défaut).
   * Mettez 262144 dans le champ **Receive Buffer Size** pour correspondre à ce que nous avons configuré lors de l'installation du serveur.

<img width="510" height="501" alt="4b244c39213d4b5ea7c19284a279171c" src="https://github.com/user-attachments/assets/9f533a0d-352b-439d-906d-38f81f2594bd" />

4. Cliquez **sur Launch Input** et vous verrez la nouvelle entrée sur la page **Input** peu de temps après. Cliquer sur **Set-up Input.**

5. Créer un Stream pour vos machines Windows:

Un stream dans Graylog sert à organiser et filtrer les logs reçus par les inputs.

   * Cliquer sur **Create Stream.**

<img width="670" height="417" alt="0cb2d3209f6a432587f8684653560ee0" src="https://github.com/user-attachments/assets/87eafa5a-c0f5-4608-9545-5dcb41381540" />

   * Donner un titre à votre stream.

<img width="510" height="508" alt="47e2bdb7d2904322ac177d817fd39597" src="https://github.com/user-attachments/assets/8f6763d0-6587-4d3a-b05a-274dcd965895" />

   * Créer un nouvel index comme recommandé.

Un **index** est l’endroit où les logs sont réellement stockés dans Opensearch, cela signifie: créer un espace de stockage dédié pour certains types de logs.

**Nommer votre Index,** ajouter une description et un **index prefix** (sert à définir le nom de base des index qui seront créés automatiquement par Graylog).

Laisser les autres paramètres par défaut et cliquer sur **Create Index set**.

<img width="636" height="496" alt="3fd8d3900bca4383a2ed84336f039489" src="https://github.com/user-attachments/assets/e439aff8-b731-4aa1-b661-1e4f86364239" />

   * Aller à nouveau dans **Input**, **Set-up input,** recréer votre stream en sélectionnant bien l'index nouvellement créé puis cliquer sur **Next**.

<img width="510" height="500" alt="66b71843790d430da7fad7cdd51ac65f" src="https://github.com/user-attachments/assets/111fc5e4-3a0f-478c-a47c-d364d845d430" />

   * Cliquer sur **Start Input.**

<img width="506" height="232" alt="698d18cd3593424788175d473a0bedbd" src="https://github.com/user-attachments/assets/e7b7ddde-9ad1-4631-a8a9-a1b4bbae1532" />


<img width="506" height="404" alt="34c4228ce07b4a7088df4458190e4a10" src="https://github.com/user-attachments/assets/b5fb2d35-5032-4af3-8783-098bc72e4f8e" />

   * Votre input devrait être à l'état **RUNNING**.

<img width="1051" height="431" alt="6b71c715853c419f9548a78e51637869" src="https://github.com/user-attachments/assets/f5bc6eb4-5a6f-4a3e-8bbf-893e2db1a8ff" />


* Connectez-vous en ssh sur votre serveur Graylog ou directement depuis la console de la vm et autoriser GELF sur le pare-feu ufw: _**sudo ufw allow 12201/udp**_.


# Installer et configurer NXLog pour envoyer les journaux à Graylog:

## Installer NXLog sur votre machine Windows:

* Télécharger NXLog:

Télécharger NXLog à l'adresse suivante: https://nxlog.co/downloads/nxlog-ce#nxlog-community-edition

Sélectionner **Windows,** cocher **Windows x86-64** puis cliquer sur **Download**.

* Cliquer sur votre fichier.msi nouvellement téléchargé pour lancer l'installation.


## Configurer NXLog:

* Editer le fichier de configuration qui se trouve dans **C:\Program Files\nxlog\conf\nxlog.conf** comme indiqué dans le readme de NXLog.

* Le modifier comme ci-dessous:

<img width="509" height="484" alt="ddb9588a06a047508bf8153202f0fe9e" src="https://github.com/user-attachments/assets/d53dd9d2-b769-4a95-bfb4-afbbbf187b60" />

* Explication des blocs:

**<Input in>**  
**Module im_msvistalog**  
**</Input>**

Cela permet de définir la source des logs. **im_msvistalog** correspond au module NXLog qui lit les journaux Windows.

**<Extension gelf>**  
**Module xm_gelf**  
**</Extension>**

Dans cette partie, on active le format GELF et le module **xm_gelf** permet de transformer les logs NXLog en format GELF pour Graylog.

**<Output graylog_udp>**  
**Module om_udp**  
**Host 192.168.10.3.**  
**Port 12201**  
**OutputType GELF_UDP**  
**</Output>**

Il s'agit de la destination des logs que nous envoyons en UDP à l'adresse du serveur Graylog via le port 12201.

**<Route 1>**  
**Path in => graylog_udp**  
**</Route>**

Cette route est la règle qui relie entrée et sortie, tous les logs récupérés sont envoyés vers Graylog.

* Enregistrer les modifications.

* Se placer dans le dossier nxlog puis se connecter à Powershell en adminstrateur pour relancer le service nxlog: ***Restart-Service nxlog***.


## Créer une règle de pare-feu OPNsense:

* Connectez-vous à OPNsense.

* Aller dans **Pare-feu**, Règle, sélectionner votre interface et ajouter une règle pour autoriser la connexion depuis la machine windows vers le serveur graylog sur le port 12201.

<img width="841" height="39" alt="a33522128bed4817884a9bb3dd7e8f18" src="https://github.com/user-attachments/assets/6b7aecdd-320c-4d05-949e-6823a40956f0" />


## Visualisation des logs dans l'interface web:

A présent, vous devriez voir vos 1ers logs apparaître dans l'interface web de Graylog. Tous **les événements de tous les journaux de Windows sont envoyés vers Graylog.**

<img width="845" height="557" alt="b6284273ec4746a49c53ba14bbb80648" src="https://github.com/user-attachments/assets/ad364693-5936-4795-b69d-927803a2c77e" />


# Adapter la collecte de logs :

Ne souhaitant pas récupérer tous les logs Windows, vous devez adapter le fichier de configuration NXLog de façon à ne recevoir que les logs que vous souhaitez.

* Pour le moment, j'ai configuré mon fichier nxlog.conf de la façon suivante:

<img width="509" height="507" alt="90dbb69ff5214a7bbc4fde54b8856a25" src="https://github.com/user-attachments/assets/f580eab7-d469-449a-9a80-fa1b14c13b9f" />

Dans cette configuration, je récupère tous les événements Security et System. En effet, "*" dans **<Select Path='Security'>*</Select>** signifie tout sélectionner sans filtrage.

* La documentation de NXLog fournit un tableau recapitulant les ID d'événements de sécurité "importants", vous pouvez les consulter à l'adresse suivante: https://docs.nxlog.co/integrate/windows-eventlog.html#windows-event-ids-to-monitor

<img width="869" height="697" alt="698c5af8ba9b420fa07710366ec4a844" src="https://github.com/user-attachments/assets/a555ca74-9d33-4fef-a2a0-32c068a0c899" />

* La documentation fournit également un exemple de configuration pour collecter les journaux de sécurité Windows et précise qu'en raison d'une limitation dans l'API Windows Event Log, les requêtes comportant plus de 22 clauses échoueront:

<img width="1360" height="426" alt="f34ca48c1a04413b80d3ac6baf5be0d3" src="https://github.com/user-attachments/assets/1bb6a559-ff09-4938-8ecb-60b97dd46b94" />

* Je vais donc modifier mon fichier nxlog.conf pour intégrer ces Event ID:

<img width="670" height="508" alt="7556f10cdfab4ed69a858d960103d3a0" src="https://github.com/user-attachments/assets/d1e2aa6d-db22-4152-b8f2-7563a8689124" />

* Pour tester le bon fonctionnement du fichier, j'ai simuler une erreur de connexion en mettant un mauvais mot de passe lors de la connexion à ma session. 

En allant dans l'interface Web de Graylog, sélectionner **Stream** pour visualiser les logs entrants, on peut constater l'échec d'ouverture de session.

<img width="1042" height="489" alt="b75a43d9ec0640a181d392dcfe4b51bf" src="https://github.com/user-attachments/assets/2acf5796-0157-457a-89b6-d0a0a59b3223" />


