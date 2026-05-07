Suite à un manque d’espace de stockage sur ma machine hôte, un SSD supplémentaire de 500 Go a été ajouté puis configuré dans Proxmox afin de créer un second stockage LVM dédié à l’hébergement des disques des futures machines virtuelles.

## Vérification du disque detecté par Proxmox:

* Connectez-vous à votre serveur Proxmox en SSH ou via le shell disponible dans l’interface web.

* Depuis votre nœud Proxmox, ouvrez le menu _**Disks**_. 

* Vous devriez voir apparaître le nouveau disque, par exemple _**/dev/sdb**_, qui sera utilisé pour la configuration du nouveau stockage.

<img width="753" height="248" alt="8b9b44f63670459a9fecf88761b85d57" src="https://github.com/user-attachments/assets/ff497cc6-668e-457c-868d-25805301aff0" />

* Vous pouvez également utiliser la commande suivante pour afficher les informations du disque: _**fdisk -l /dev/sdb**_.

<img width="753" height="279" alt="497ba772336a420db09a824da2fdfc87" src="https://github.com/user-attachments/assets/2a3263ba-17c4-43bd-a97c-fe599afb60f2" />


## Création du stockage LVM :

### Création du volume physique (Physical Volume):

* Entrer la commande _**pvcreate /dev/sdb**_ pour créer votre volume physique. Adapter la valeur **sdb** en fonction de votre configuration.

<img width="741" height="60" alt="faea5d4b913f4f7583c2f478be2aa72d" src="https://github.com/user-attachments/assets/a405be85-ca92-47aa-b962-d0038e224520" />

* Vous pouvez uiliser la commande _**pvdisplay /dev/sdb**_ pour valider la bonne création de votre volume.

<img width="750" height="297" alt="15570364ddea49f796473e7362fa67af" src="https://github.com/user-attachments/assets/eb19d144-ff5d-4eb8-8306-eb0dec688c63" />

### Création du Volume Group (VG):

* Créer ensuite votre volume Group à l'aide de la commande _**vgcreate nom_volume_group /dev/sdb**_. 

Je fais volontairement un nouveau lvm afin d’isoler ce SSD du stockage principal et d’y héberger les futures vms.

<img width="745" height="63" alt="494f4cc02d6e4a2097f63319485b484c" src="https://github.com/user-attachments/assets/84258b68-6317-4387-baba-f6b226357e19" />

### Création du volume logique (Logical Volume):

* Créer enfin un volume logique pour que l'espace disque soit utilisable par LVM avec la commande: _**lvcreate -n nom_volume_logique -L 465G nom_volume_group**_. 

L’option -L permet de définir la taille du volume logique en Go.

<img width="745" height="47" alt="83ffb57ee968491aa914b6df2737d11c" src="https://github.com/user-attachments/assets/de29964e-7fe1-4704-b723-e6813ad845c5" />

### Formatage du volume logique:

* Formater le volume avec la commande: _**mkfs.ext4 /dev/nom_volume_group/nom_volume_logique**_.

<img width="750" height="278" alt="eb62788a9a4149e1b83a5c7fca96cc7d" src="https://github.com/user-attachments/assets/fc36bffa-d053-4f7a-b1c9-f6f10ea0b716" />

### Conversion du volume en thin-pool:

* Je convertis ensuite mon volume logique au format thin-pool avec la commande: _**lvconvert --type thin-pool nom_volume_group/nom_volume_logique**_. 

Le format LVM-Thin permet une allocation dynamique de l’espace disque : l’espace est consommé uniquement lorsqu’il est réellement utilisé par les VM.

<img width="750" height="99" alt="0fec50c70dac4284ad67b52246442806" src="https://github.com/user-attachments/assets/02ffb1cb-0cab-476c-ac0a-afddcde297dc" />


## Configurer ce nouvel espace de stockage dans Proxmox:

* Aller sur votre noeud via l'interface web d'administration. Sélectionner _**Datacenter**_, _**Storage**_, cliquer sur _**Add**_ puis sélectionner _**LVM-Thin**_.

<img width="581" height="445" alt="cba521d7d3a94a738d0ddd0eca055b12" src="https://github.com/user-attachments/assets/e276cdb2-a803-46a7-b310-fc1a9e076755" />

* Renseigner les informations demandées: nom du stockage, volume group créé précédemment ainsi que le thin-pool puis cliquer sur _**Add**_ pour valider la configuration.

<img width="751" height="290" alt="95b5294efaf544648eee8f5820201a48" src="https://github.com/user-attachments/assets/3873d046-ea90-4ce7-ab71-d55935c86995" />

* Votre nouveau stockage est désormais disponible dans Proxmox et peut être utilisé pour héberger les disques des futures machines virtuelles.

<img width="329" height="147" alt="image" src="https://github.com/user-attachments/assets/d267273a-4112-44df-b693-661f225c0839" />

