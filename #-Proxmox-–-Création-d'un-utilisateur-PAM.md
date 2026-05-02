Par défaut, Proxmox propose deux sources d’authentification (realms) : **Linux PAM standard authentication** et **Proxmox VE authentication server**.

Le realm PAM correspond à l’authentification locale basée sur le système d’exploitation de l’hôte Proxmox. Les utilisateurs PAM peuvent notamment accéder au serveur via SSH, en plus de l’interface web.

À l’inverse, les utilisateurs PVE sont définis dans la base de données interne de Proxmox et sont indépendants du système d’exploitation.

Dans le cadre de cette installation en environnement local (sans cluster), l’authentification repose par défaut sur le realm PAM, utilisé notamment par le compte root.

Afin de respecter les bonnes pratiques de sécurité et d’éviter l’utilisation directe du compte root pour les opérations courantes, un utilisateur supplémentaire est créé dans le realm PAM. Celui-ci permettra d’accéder au système Proxmox tout en limitant les risques liés à l’utilisation du compte administrateur principal.


* Afin de faciliter la gestion des utilisateurs , il faut commencer par créer un groupe. 

Aller dans _**Datacenter**_, _**Groups**_, _**Create**_.

<img width="757" height="560" alt="6d074275244d4154b69a308ac62add95" src="https://github.com/user-attachments/assets/f49692db-05e1-4cb5-8e2c-2dd198582c0b" />


* On affecte ensuite les droits nécessaires au groupe.

Aller dans _**Datacenter**_, _**Permissions**_, _**Add**_, _**Group Permission**_.

<img width="1033" height="444" alt="cbe996504c1546b2a197329c7e6d0f11" src="https://github.com/user-attachments/assets/b3d01d3b-ad47-45cd-89d8-f1568b8f6b92" />

<img width="639" height="311" alt="9f6878ca628d442584a88b50d8e48f1c" src="https://github.com/user-attachments/assets/bddf5e88-a999-41f9-afed-a6721d2eee2b" />


* Pour créer un utilisateur, il faut passer par le shell de Proxmox à l’aide de la commande _**adduser**_. Dans certains cas, l’option _**--allow-bad-names**_ peut être utilisée afin d’autoriser des noms d’utilisateur ne respectant pas strictement les conventions Linux.

Sélectionner votre serveur dans le panneau de gauche, puis cliquer sur l’onglet _**Shell**_ afin d’accéder au terminal.

<img width="762" height="720" alt="51dd8c9e5fca48f7ab19b23e41ff674a" src="https://github.com/user-attachments/assets/6a52171a-4aac-405b-b175-08b8cc4ff470" />


* Ajouter à présent votre utilisateur à la base utilisateur de Proxmox en reprenant le même username que précédémment.

Aller dans _**Datacenter**_, _**User**_, _**Add**_.

<img width="757" height="508" alt="b1d5d46a59314c599a4686264e97bc38" src="https://github.com/user-attachments/assets/11d5e764-2a6b-463d-b18b-cafd8db51d25" />

<img width="793" height="346" alt="9f029830f69248c89acbb15e897dea99" src="https://github.com/user-attachments/assets/a99ff958-3984-4323-ad10-041404c46b3c" />


* Par défaut, **Sudo** n'est pas installé sous une distribution Debian. Il est donc nécessaire de l'installer via le compte root au préalable avec la commande _**apt install sudo**_.

Ajouter votre utilisateur au groupe sudo avec la commande : _**usermod -aG sudo nomutilisateur**_.


