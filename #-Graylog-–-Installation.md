# Avant l'installation:


## Choix d'architecture:

Dans le cadre de mon homelab, j’ai choisi de déployer Graylog en architecture *single node*. Bien que la documentation officielle recommande une infrastructure multi-nœuds afin d’assurer la haute disponibilité et une meilleure résilience, ce choix était plus adapté aux ressources matérielles disponibles dans mon environnement de test.

J’ai également privilégié une installation native sur Ubuntu plutôt qu’un déploiement conteneurisé avec Docker. Cette approche me permet de mieux comprendre l’architecture de la stack Graylog, ses dépendances ainsi que l’administration des différents services associés.

Une installation via Docker reste néanmoins possible et est officiellement documentée par Graylog.


## Environnement utilisé:

Le déploiement de Graylog a été réalisé sur une machine virtuelle Ubuntu hébergée sur Proxmox avec les caractéristiques suivantes:

* Système: Ubuntu Server 24.04

* RAM: 10 Go

* Stockage: 250 Go

* CPU: 4vCPU


## Points importants avant installation:

* Vérifier que tous les ports requis soient ouverts.

<img width="947" height="263" alt="image" src="https://github.com/user-attachments/assets/9b904598-92e5-46d1-a8fd-e479abf0e873" />

* La documentation officielle recommande l'utilisation du système de fichiers XFS pour le stockage car il offre des performances plus élevées et une gestion efficace de grands volumes de journaux notamment. Dans mon homelab, j'ai fais le choix de garder les système de fichiers ext4 par défaut qui reste adapté à l'installation de Graylog.

* Définir le fuseau horaire spécifique à votre localisation: _**sudo timedatectl set-timezone Europe/Paris**_.

* Attribuer une IP fixe à votre serveur.

* Mettre à jour le système et le cache des paquets.


# Etapes d'installation de Graylog:

## Installation de MongoDB:

* Installez gnupg et curl: _**sudo apt-get install gnupg curl**_

* Importer la clé publique MongoDB: _**curl -fsSL https://www.mongodb.org/static/pgp/server-7.0.asc | sudo gpg -o /usr/share/keyrings/mongodb-server-7.0.gpg --dearmor**_

* Ajouter le dépôt MongoDB 7.0: _**echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/7.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list**_


> [IMPORTANT!]

> Lors de l’installation, j'ai rencontré un problème de compatibilité avec MongoDB 8. 

> Graylog nécessite ici MongoDB 7.0, cependant aucun dépôt officiel MongoDB 7.0 n’était disponible pour Ubuntu Noble au moment de l’installation. Après plusieurs vérifications, la solution retenue a consisté à utiliser le dépôt MongoDB prévu pour Ubuntu 22.04 (Jammy), compatible avec l’environnement de mon homelab. 


* Recharger la base de données des packages locaux : _**sudo apt-get update**_

* Installer MongoDB : _**sudo apt-get install -y mongodb-org**_

* Maintenir la version actuellement installée du package MongoDB pour éviter qu'elle ne soit automatiquement mise à niveau vers une version plus récente lorsque des mises à jour sont installées : _**sudo apt-mark hold mongodb-org**_

* Ouvrez le fichier de configuration MongoDB : _**sudo nano /etc/mongod.conf**_

Vérifier si **bindIP** est positionné en **localhost (127.0.0.1)**. En effet, étant dans une architecture mono-serveur (non distribuée) dans laquelle l’ensemble des composants Graylog sont installés sur la même machine, il n’est pas nécessaire de modifier ce paramètre. Celui-ci permet de définir sur quelles interfaces réseau MongoDB écoute (localhost, adresse IP spécifique ou toutes les interfaces).


<img width="196" height="69" alt="2cc53bebe945436badcc8805c12b4409" src="https://github.com/user-attachments/assets/f629c71b-a56c-4532-a10f-493973d025eb" />

* Activez MongoDB et démarrez le service : 
_**sudo systemctl daemon-reload** _ 

_**sudo systemctl enable mongod.service**_  

_**sudo systemctl start mongod.service**_

* Vérifier que MongoDB est actif: _**sudo systemctl status mongod.service**_



## Installation de Data Node:

* Installez le package Data Node :

wget https://packages.graylog2.org/repo/packages/graylog-7.0-repository_latest.deb
  
sudo dpkg -i graylog-7.0-repository_latest.deb  

sudo apt-get update  

sudo apt-get install graylog-datanode


* Assurez-vous que le paramètre Linux `vm.max_map_count` est réglé sur au moins `262144`. Pour vérifier la valeur actuelle : _**cat /proc/sys/vm/max_map_count**_

* Si la valeur est différente, entrer la commande: _**sudo sysctl -w vm.max_map_count=262144**_

* Créez votre `password_secret`. Il s'agit d'une chaîne sécurisée générée aléatoirement utilisée pour crypter les données sensibles au sein du système : _**openssl rand -hex 32**_

* Ouvrez le fichier de configuration du Data Node : _**sudo nano /etc/graylog/datanode/datanode.conf**_ 

* Ajouter la valeur de votre `password_secret` dans le fichier de configuration du Data Node. Notez que vous **devrez ajouter cette même valeur au fichier de configuration du serveur Graylog** dans une étape ultérieure car il est crucial que cette valeur soit la même pour le nœud Graylog.

* Ajouter la propriété de configuration suivante à votre fichier de configuration Data Node: _**opensearch_heap = 8g**_ (il s'agit de la valeur de la mémoire ram qui doit être de la moitié de la mémoire du système donc si vous avez 16 Go de RAM, vous la réglerez à 8 Go).

* Configurez la chaîne de connexion MongoDB dans le fichier de configuration du Data Node. Dans l'exemple de commande suivant, `graylog01` représente le nom d'hôte du nœud MongoDB : _**mongodb_uri = mongodb://graylog01:27017/graylog**_

Dans le cadre d"un serveur single node, laisser la valeur localhost et ajouter le port:

<img width="332" height="23" alt="de0493ea-fe3a-4273-8924-7b45002a1c38" src="https://github.com/user-attachments/assets/53aa251c-f03c-450b-8f0d-8fef3ca6e6bf" />

* Activez Data Node et démarrez le service :

_**sudo systemctl daemon-reload**_
  
_**sudo systemctl enable graylog-datanode.service**_
 
_**sudo systemctl start graylog-datanode**_


* Vérifier le service datanode: _**sudo systemctl status graylog-datanode.service**_



## Installation de Graylog-server:

* Installez le package Graylog: _**sudo apt-get install graylog-server**_

* Utilisez la commande suivante pour créer votre `root_password_sha2`: _**echo -n "Enter Password: " && head -1 </dev/stdin | tr -d '\n' | sha256sum | cut -d" " -f1**_

Il s'agit du mot de passe du compte administrateur root pour l'interface Graylog. Assurez-vous d'enregistrer ce mot de passe car vous en aurez besoin pour vous connecter à l'interface Graylog après l'installation.

* Ouvrez le fichier de configuration du serveur Graylog : _**sudo nano /etc/graylog/server/server.conf**_ et entrez la valeur que vous avez créée pour le root_password_sha2 à l'étape précédente dans le fichier de configuration Graylog.

* Récupérez le **password_secret** du fichier de configuration du Data Node comme indiqué précédemment et ajoutez-le au `password_secret` dans le fichier de configuration Graylog.

* Réglez la valeur `http_bind_address` dans le fichier de configuration Graylog et décommenter la ligne: _**http_bind_address = 0.0.0.0:9000.**_

(Cette propriété est commentée par défaut et répertoriée sous le `# HTTP settings` section du fichier de configuration).

* Ajustez les paramètres de votre journal. La documentation recommande de configurer le message journal max age à 72 heures et la taille en fonction du volume total de journaux attendu sur une période de 72 heures. 

Ainsi, si votre volume journal quotidien attendu est de 30 Go, votre taille maximale doit être ajustée à 90 Go, comme dans l'exemple suivant :

<img width="333" height="65" alt="4b7202052da8430ba1f60b47721887a9" src="https://github.com/user-attachments/assets/dfd14b72-067e-4dba-b94d-72ad8428f9a3" />

* Ouvrir le fichier `graylog-server` : _**sudo nano /etc/default/graylog-server.**_

Ajustez la mémoire à la moitié de celle de votre système, comme recommandé dans la configuration précédente. 

Il est recommandé de définir les valeurs minimales et maximales pour qu'elles soient identiques, donc si vous définissez votre minimum à 2 Go, comme indiqué dans `-Xms2g`, et votre maximum à 2 Go, comme indiqué dans `-Xmx2g`, le paramètre peut ressembler à:

<img width="694" height="54" alt="2bb3f359a182493186170f070c8ffeb1" src="https://github.com/user-attachments/assets/b6035554-6dc1-4415-86e1-95c0239612ee" />

* Activez Graylog et démarrez le service :

_**sudo systemctl daemon-reload**_  

_**sudo systemctl enable graylog-server.service**_  

_**sudo systemctl start graylog-server.service**_


* Vérifier le service graylog: _**sudo systemctl status graylog-server.service**_


## Configuration du pare-feu UFW:

* Autoriser SSH si nécessaire et pas déjà fait: _**sudo ufw allow 22/tcp**_.

* Autoriser l'interface Graylog: _**sudo ufw allow 9000/tcp**_.

* Interdire toutes les connexions entrantes: _**sudo ufw default deny incoming**_.

* Autoriser les connexions sortantes: _**sudo ufw default allow outgoing**_.

* Activer le pare-feu: _**sudo ufw enable**_.



# Se connecter à l'interface web:

Lorsque vous vous connecterez pour la 1ère fois à l'interface web de Graylog, vous ne pourrez pas entrer le mot de passe que vous aviez défini lors de l'installation. 

vous devez utiliser les informations d'identification initiales qui se trouvent dans le fichier journal après le premier démarrage du service Graylog.

Entrer la commande suivante pour visualiser ces informations d'identification: _**tail /var/log/graylog-server/server.log**_

Vous verrez ceci:

<img width="1014" height="337" alt="1f64ed079cb74384b30648a36a294508" src="https://github.com/user-attachments/assets/0b972622-7c56-4d27-bdc4-4364dfaf5c25" />

Vous devez utiliser ces informations d'identification pour le contrôle en amont plutôt que le mot de passe administrateur que vous avez choisi ! Cette étape garantit que, si vous n’avez pas encore configuré HTTPS pour vous connecter à Graylog, votre mot de passe administrateur n’est pas compromis.

Pour les signatures ultérieures, vous pourrez utiliser le `password_secret` vous avez sélectionné lors de l'installation.


# Configurer le certificat d'autorité pour sécuriser les nœuds de données:

* Cliquer sur **Create CA**.

<img width="1040" height="442" alt="3f4bdb99dadb42bfbaed0f958c936c2d" src="https://github.com/user-attachments/assets/8f0a74af-d216-42c1-a638-0ddb18a2a8df" />

* Définissez la duré de vie de votre certificat puis cliquer sur **Create policy**.

<img width="1040" height="442" alt="751171eeea8e4d3caa55af33e8c5af43" src="https://github.com/user-attachments/assets/58faf003-4f45-4dd3-8123-11675f1cd260" />

* Cliquer sur **Provision Certificate and continue**.

<img width="1040" height="345" alt="0510a21f28b14b75b0185aeb80c48087" src="https://github.com/user-attachments/assets/176fbe75-0c72-41f9-9eaf-ffa2f12a9e78" />

* La configuration des certificats est terminée. Cliquer sur **Resume startup**.

<img width="1040" height="345" alt="11c50c03d33044ada1cf8b494cea0c1a" src="https://github.com/user-attachments/assets/1e7f218a-f702-40ab-85c6-2de17e000429" />

* Vous pouvez à présent vous reconnecter avec le mot de passe que vous aviez créédéfini lors de l'installation de Graylog server.

<img width="1040" height="505" alt="6a1e82aa52ed4c7783d7ad04fb475e34" src="https://github.com/user-attachments/assets/d63de033-41d0-4bb2-b36a-a6eff2a5f91f" />




