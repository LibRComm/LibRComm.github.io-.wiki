## Prè-requis :

* CPU : au moins 4 cœurs.

* RAM : minimum 4 GiB pour l'OS, le cache du système de fichiers et les démons Proxmox Backup Server. Ajoutez au moins 1 Go par To de stockage.

* Stockage système : 32 Go minimum.

* Télécharger l’iso de proxmox Backup à l’adresse suivante : https://www.proxmox.com/en/downloads et vérifier la somme de contrôle.

* Créer votre clé usb bootable avec Rufus ou Balena Etcher par exemple.



## Installation de Proxmox Backup:

* Sélectionner **Install Proxmox Backup Server (Graphical)**.

<img width="726" height="535" alt="a732c8d8c9a6496b8c628df63e609a5e" src="https://github.com/user-attachments/assets/246a494d-3a52-4f6c-a0cc-7660ed78fed2" />

* Cliquer sur **I agree** pour accepter le contrat d'utilisation de la licence.

<img width="857" height="534" alt="78d270c64a194966b63925b1a2c7ae53" src="https://github.com/user-attachments/assets/1564ff64-63c1-4caf-b6b5-4805d7d9687d" />

* Choisissez le disque sur lequel installer le système ou cliquer sur **Options** pour choisir la taille de votre partition système si vous souhaitez la séparer des backups.

<img width="1007" height="667" alt="ed112db015eb412ab82b5fc971e47872" src="https://github.com/user-attachments/assets/046bbc20-7e62-448a-bb6f-9765344c9737" />

* Choisissez votre **pays**, votre **Time zone** et la **disposition de votre clavier**, validez en cliquant sur **Next**.

<img width="1276" height="797" alt="d5994b5dce9a499f9c1f094ab81f1e14" src="https://github.com/user-attachments/assets/7dfc495b-65ff-4ff3-bba6-316acb7a8086" />

* Choisissez votre **mot de passe root** et renseignez un **e-mail**, validez en cliquant sur **Next**.

<img width="738" height="458" alt="962e9316277542168886494fb6e792a3" src="https://github.com/user-attachments/assets/d27683ec-12ce-4312-a25e-d8673cbb782f" />

* Vérifier la configuration réseau, modifier le hostname si nécessaire puis cliquer sur **Next**.

<img width="737" height="455" alt="dde172520359488da41b8c2cd2864625" src="https://github.com/user-attachments/assets/e42e4bec-aa7b-464c-9c7c-d0f644817114" />

* Cliquer sur **Install** si vous n’avez rien à modifier.

<img width="737" height="448" alt="57c1de390a4744f2b6da31d7cc713a78" src="https://github.com/user-attachments/assets/37e87410-c587-493b-9e18-a00742258627" />

* L'installation débute, une fois terminée, le serveur va redémarrer automatiquement, n'oubliez pas de retirer votre clé USB.

<img width="738" height="460" alt="87e1925abd004d49b7e961001ca95783" src="https://github.com/user-attachments/assets/7b92e8de-a768-4a8e-a325-84e75c222804" />

* Après le redémarrage, connectez-vous à votre Proxmox Backup via son URL.

<img width="778" height="270" alt="a39fb61fbbc44fd39c40c418e832acb5" src="https://github.com/user-attachments/assets/10090e51-7dd2-48c8-8140-2e20a2abf07e" />

* Se connecter avec l’identifiant root et le mot de passe définis précédemment.

<img width="267" height="154" alt="788d4a20e8704788ac6efb834fed14ce" src="https://github.com/user-attachments/assets/e47c12e5-8a22-4f18-a450-7083a857daff" />



## Configurer les dépôts Proxmox Backup No‐Subscription:

Lors de la première connexion, cette fenêtre apparaît car nous n’avons pas de licence. Par défaut, le dépôt pbs-enterprise est activé.

<img width="393" height="108" alt="6fde717fc198499695e8a8fd249e2845" src="https://github.com/user-attachments/assets/ffbb0981-0b09-45eb-a4bc-a264101a81c7" />

* Pour désactiver le dépôt **pbs-enterprise**, allez dans le menu **Administration**.

Dans l'onglet **Repositories**, cliquez sur la ligne des **dépôts enterprise** et appuyez sur le bouton **Disable**:

<img width="1016" height="468" alt="22ad373513ab437fb512f81a327d3c7a" src="https://github.com/user-attachments/assets/907002c6-60e4-4a09-87d6-27a958156323" />

* Pour activer le dépôt sans-souscription, cliquez sur le bouton **Ajouter**:

<img width="1016" height="461" alt="587b262c5fea41c5b4e94db3bb4f41f2" src="https://github.com/user-attachments/assets/ca711cfe-3826-44f6-b986-5a32ddfcd2d6" />

Sélectionnez **No-Subscription** puis cliquez sur **Ajouter**:

<img width="477" height="168" alt="19c5fe335e854609a2a7d151910d475a" src="https://github.com/user-attachments/assets/aaae82e5-46e7-4a08-b4cc-9aa2db95bee4" />

Depuis le **Shell**, lancez une mise à jour:

<img width="925" height="415" alt="3d4c75bb378149f1b2fcf383ace69ce7" src="https://github.com/user-attachments/assets/a44c7b07-bfa1-4816-85e5-949a491b6fcf" />



## Ajouter le Datastore:

Nous devons maintenant déclarer un datastore afin d’indiquer à Proxmox Backup Server où stocker les données.


### Créer une partition avec l’espace libre restant:

Comme je n’utilise qu’un seul disque et que lors de l’installation j’ai alloué 80Go d’espace disque pour le système, je dois à présent créer une nouvelle partition avec l’espace libre restant.

* Entrer les commandes _**gdisk /dev/sda**_ puis _**p**_ pour visualiser l’espace disque restant et les partitions :

<img width="467" height="372" alt="6f084a8d2c74466e840a60225047a256" src="https://github.com/user-attachments/assets/d9f467d5-e3e0-4f27-8c77-d2597693293c" />

* Entrer la commande _**n**_ pour créer une nouvelle partition :

1. Appuyer sur Entrée pour sélectionner par défaut le numéro de la partition, 4.
1. Appuyer sur Entrée pour valider le premier secteur par défaut de la partition.
1. Appuyer sur Entrée à nouveau pour valider le secteur de fin.
1. Appuyer sur Entrée pour valider le type de partition par défaut, 8300, partition Linux standard.

<img width="566" height="132" alt="92980bff9921482b8bb9483efba8c5ac" src="https://github.com/user-attachments/assets/086ccfc2-707c-4e18-81eb-2aa3bb1822f5" />

* Vérifier que la nouvelle partition ait bien été créée avec la commande _**p**_:

<img width="566" height="110" alt="e1ee7c6c0d974b58bc55d028639b7f3a" src="https://github.com/user-attachments/assets/5a0d108b-4873-40e9-b348-cb506c0c0166" />

* Enregistrer les modifications sur le disque avec la commande _**w**_ puis _**y**_ pour valider et redémarrer le serveur :

<img width="596" height="174" alt="90e0761d51304990b50ed692f560dbb5" src="https://github.com/user-attachments/assets/a2185d4c-c018-4406-b811-979eabd87388" />


### Ajouter cette nouvelle partition à LVM (Logical Volume Manager) en créant un volume physique (PV) et en l'ajoutant au volume group existant pbs:

* Pour créer un volume physique (PV) sur la nouvelle partition, entrer la commande _**pvcreate /dev/sda4**_:

<img width="377" height="57" alt="6bd8f7ac8d0d468d9c36f7e5edd474bd" src="https://github.com/user-attachments/assets/5d35e498-2a95-4d38-bf84-f07768630cc0" />

* Ajouter ce PV dans le pool de stockage (volume group) **pbs** avec la commande _**vgextend pbs /dev/sda4**_:

<img width="332" height="46" alt="8b56d07e3f0f4f26a7677b5232ffcea8" src="https://github.com/user-attachments/assets/a701358b-3db9-45e2-ab1a-ead1cb535e5d" />

* Vérifiez que l'espace a bien été ajouté au volume group avec la commande _**vgs**_:

<img width="332" height="60" alt="149b8ea1ab094eebb44c203618100adc" src="https://github.com/user-attachments/assets/4fb22ae7-5442-4c7f-89a5-3b7336e85bd8" />


### Créer un nouveau volume logique pour les sauvegardes:

* Pour utiliser tout l'espace libre disponible, vous pouvez exécuter la commande _**lvcreate -l 100%FREE -n backup pbs**_:

<img width="371" height="43" alt="9f686dba292c4461974b10062e254461" src="https://github.com/user-attachments/assets/0e391cc1-6434-4f9f-9824-f5fc7b748da3" />

* Formater le volume logique avec la commande _**mkfs.ext4 /dev/pbs/backup**_:

<img width="585" height="193" alt="27c85525ac9444de9d38df79473f0d20" src="https://github.com/user-attachments/assets/5c1456f7-09ef-4126-a6cd-b7d8f94d529f" />

* Monter le volume logique avec les commandes _**mkdir /mnt/backup**_ et _**mount /dev/pbs/backup /mnt/backup**_:

<img width="393" height="49" alt="c12cfa6091334a688179050eb11019f2" src="https://github.com/user-attachments/assets/6cb03385-5c02-4dd9-922e-4883953d679a" />

* Ajoutez la ligne suivante au fichier _**/etc/fstab**_ pour un montage automatique :

<img width="214" height="18" alt="44209f3d355f4840bc4925d468757725" src="https://github.com/user-attachments/assets/8fc9caa1-459f-478e-b3b2-9cdec36f1341" />

* Pour vérifier que le volume logique soit bien monté, vous pouvez utiliser la commande : _**df -h**_.

<img width="445" height="36" alt="44b89284bef24a528d8443beb89322f4" src="https://github.com/user-attachments/assets/ee029549-0cff-4b14-a065-ecb0fd8de43a" />


### Ajouter le nouveau volume comme datastore dans Proxmox Backup:

* Cliquez sur **Ajouter un entrepôt de données**:

<img width="791" height="467" alt="70011b3eb7f0474e92c1acd3bbd9b7d6" src="https://github.com/user-attachments/assets/6f27bd04-ebd6-4f98-8d71-c8701edcd578" />


* Attribuez un **nom** au **datastore** et spécifiez le chemin, ici _**/mnt/backup**_ pour correspondre à notre dossier **backup** créé précédemment.

Déterminer la planification du nettoyage (fréquence de nettoyage automatique des fragments inutilisés des sauvegardes) et la planification des purges (fréquence de rétention des sauvegardes). Cliquer sur _**Add**_.

<img width="476" height="274" alt="202a78241d06454ba664c970ddd141f1" src="https://github.com/user-attachments/assets/28cf2213-5afb-4114-83d3-bdff4a54a6cf" />

* On peut voir que le Datastore a bien été créé.

<img width="1000" height="466" alt="43c93dfe380c45c38b0abdaba5c499cb" src="https://github.com/user-attachments/assets/0cc9ae17-a532-4d95-bc6e-58cb6dc9f846" />

* Pour modifier et ajouter des options au GC Schedule et/ou Prune Schedule, aller sur votre **Datastore**, sélectionner l’onglet **Tâches de purge et nettoyage** puis cliquer sur **Edit**. Dans cet exemple, je précise que je ne veux conserver que les 2 dernières sauvegardes.

<img width="1000" height="466" alt="69628b396b094cac906fe7c438a4b698" src="https://github.com/user-attachments/assets/d1941d31-ff5e-440c-841b-34bae2d6da35" />



## Configurer les accès utilisateurs et les permissions:

Pour des raisons de sécurité, nous ne voulons pas utiliser l’utilisateur **root** pour effectuer les sauvegardes. Nous allons donc créer un utilisateur avec des droits restreints dédié à cette tâche.

* Allez dans le menu **Configuration** puis **Access Control** et cliquez sur **Ajouter**:

<img width="683" height="185" alt="f3039c5d050b4de3b06f9fe17322dea5" src="https://github.com/user-attachments/assets/46149961-acdd-4365-8dfd-a41ea9922efc" />

* Saisissez un **nom d'utilisateur**, définissez un **mot de passe complexe** puis cliquez sur **Ajouter**:

<img width="509" height="257" alt="531b5d32a7c74a9fb4511267b16adcab" src="https://github.com/user-attachments/assets/cd5a97a7-5d43-487c-a3fa-742be1ecc860" />

* Sélectionnez le **datastore** que vous venez d’ajouter. Dans l’onglet **Permissions**, cliquez sur **Ajouter** puis sélectionner **Permissions de l'utilisateur**:

<img width="1194" height="569" alt="8fb13914b8f04a0198df5cc26e83782d" src="https://github.com/user-attachments/assets/562df5bd-b2df-44ec-bbc3-02d42b282b71" />

* Sélectionnez l’utilisateur nouvellement précédemment. Pour le rôle, choisissez **DatastorePowerUser** afin de limiter les droits au strict nécessaire :

<img width="462" height="215" alt="6edea4ce2cae4983ae947e21c8703d99" src="https://github.com/user-attachments/assets/0746d2df-5484-4e28-b9c2-644c6a2ce94c" />


## Connecter Proxmox Backup Server à votre PVE:

* Sélectionner votre **Datastore** et cliquez sur **Afficher les informations de connexion**. Cela va permettre d’obtenir les informations nécessaires notamment le fingerprint à la connexion entre le PBS et Proxmox VE.

<img width="456" height="435" alt="c9d679ec26884c2cb2418f2ba56865cb" src="https://github.com/user-attachments/assets/2bc606dc-68e6-4058-936d-21897b7caa20" />

* Sur votre PVE, sélectionner **Datacenter**,**Storage**, puis **Add**. Sélectionner **Proxmox Backup Server** dans le menu déroulant.

<img width="494" height="289" alt="8de3cbf04d024b9589e44ead9adf4bc3" src="https://github.com/user-attachments/assets/3dafba0c-9380-4e35-b52e-8860cc02d06a" />

* Entrer les différentes informations demandées : donner un nom au nouveau Datastore, son ip, le nom d’un utilisateur avec les droits suffisants pour autoriser la connexion et son mot de passe, le nom du Datastore utilisé sur PBS et le fingerprint.

<img width="595" height="311" alt="fb5e222de39c4a5f8d50bf4207070475" src="https://github.com/user-attachments/assets/3fab1abb-e116-4728-9e21-f66ef466b321" />



## Configurer une tâche de sauvegarde:

### Pour réaliser une sauvegarde immédiate: 

* Sélectionner la vm que vous souhaitez sauvegarder, aller dans la partie **Backup** puis cliquer sur **Backup now**.

* Dans la pop-up, vérifier le storage puis lancer le backup.

<img width="1276" height="530" alt="71fdd017e61543fb9db4c53ed3f4337b" src="https://github.com/user-attachments/assets/d98c67b3-adc4-4b52-912b-9d53521e92d2" />


### Planifier une sauvegarde:

* Allez dans **Datacenter**, **Backup** puis cliquez sur **Add**.

<img width="668" height="347" alt="5b659fca125b45c3aa02562f0a43b13e" src="https://github.com/user-attachments/assets/5c9a5461-8a8f-4e08-929b-df79eb055665" />

* Créez une **tâche de sauvegarde** avec les paramètres suivants:

   * **Storage** : le **Proxmox Backup Server** que vous avez configuré précédemment.
   * **Schedule** : ici par exemple, chaque jour à **20h30**.
   * **Selection mode** : Inclure les VMs sélectionnées.

<img width="716" height="580" alt="81aa85c0943947528912a233fcde7809" src="https://github.com/user-attachments/assets/0ec30dfa-6d07-47bf-89a9-71656f67764f" />


## Activer la vérification des sauvegardes:

* Sur votre Proxmox Backup Server, sélectionner votre datastore, accédez à l’onglet **Vérifier les tâches** et cliquez sur **Ajouter** pour créer une nouvelle tâche de vérification.

<img width="1025" height="607" alt="ab55ded49fd14462917053a3a43c7776" src="https://github.com/user-attachments/assets/86b69dad-f936-4582-97fe-7a7bee91910f" />

* Dans cet exemple, je choisis d'exécuter une tâche de vérification **quotidiennement** et de revérifier les sauvegardes le lendemain (ne les gardant que 2 jours). Une fois les paramètres définis, cliquez sur **OK** pour appliquer les changements.

<img width="639" height="249" alt="253385b9c4744ab7b86b0c56a1d7108a" src="https://github.com/user-attachments/assets/efe2bc84-4bfc-40e8-b56f-7feb08a05874" />



