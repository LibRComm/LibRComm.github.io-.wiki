Pour mettre à jour Proxmox sans licence, il est nécessaire d’adapter les dépôts afin d’utiliser le dépôt **no-subscription**.

Par défaut, Proxmox utilise un dépôt **enterprise** nécessitant une souscription. Celui-ci doit être désactivé.

* Désactiver le dépôt enterprise en éditant le fichier : _**/etc/apt/sources.list.d/pve-enterprise.list**_

Puis commenter la ligne existante en ajoutant un "#" en début de ligne.

* Ajouter le dépôt no-subscription en éditant le fichier : _**/etc/apt/sources.list.d/pve-no-subscription.list**_

Puis ajouter : _**deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription**_

* Vérifier les dépôts Debian : 
 
Le fichier _**/etc/apt/sources.list**_ doit contenir :

**deb http://deb.debian.org/debian bookworm main contrib**

**deb http://deb.debian.org/debian bookworm-updates main contrib**

* Mettez à jour le système en exécutant ensuite : _**apt-get update && apt get-upgrade**_