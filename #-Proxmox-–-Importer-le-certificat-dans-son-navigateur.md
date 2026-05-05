Proxmox VE génère des certificats uniques et sécurisés pour assurer l'intégrité de la communication entre l'interface web et les utilisateurs.
Il est cependant nécessaire d'ajouter le certificat dans son navigateur ou système pour supprimer les avertissements de sécurité.

Le certificat TLS Proxmox se trouve sur n'importe quel PVE sous **/etc/pve/pve-root-ca.pem**. Télécharger le ou copier le dans un fichier sur votre machine et renommez le en **.pem**.

