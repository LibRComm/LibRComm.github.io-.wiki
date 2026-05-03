Pour mettre à jour Proxmox sans licence, il est nécessaire d’adapter les dépôts afin d’utiliser le dépôt **no-subscription**.

Par défaut, Proxmox utilise un dépôt **enterprise** nécessitant une souscription. Celui-ci doit être désactivé.

* Désactiver le dépôt enterprise en éditant le fichier : _**/etc/apt/sources.list.d/pve-enterprise.list**_

Puis commenter la ligne existante en ajoutant un "#" en début de ligne.

<img width="872" height="82" alt="36068b244828450ea3ade13ef5e302db" src="https://github.com/user-attachments/assets/892e6fef-45c7-4d48-9485-85da58299a65" />


* Ajouter le dépôt no-subscription en éditant le fichier : _**/etc/apt/sources.list.d/pve-no-subscription.list**_

Puis ajouter : _**deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription**_

* Vérifier les dépôts Debian : 
 
Le fichier _**/etc/apt/sources.list**_ doit contenir :

**deb http://deb.debian.org/debian bookworm main contrib**

**deb http://deb.debian.org/debian bookworm-updates main contrib**

* Mettez à jour le système en exécutant ensuite : _**apt-get update && apt get-upgrade**_