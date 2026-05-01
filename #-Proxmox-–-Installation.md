Installation de Proxmox sur un serveur dédié.

Objectif : mettre en place un environnement de virtualisation pour le homelab.

* Télécharger l'ISO sur le site: (https://www.proxmox.com/en/downloads)
* Créer une clé bootable avec Rufus ou Balena Etcher par exemple.
* Démarrer sur la clé bootable.
* Installer Proxmox en mode graphique.

<img width="490" height="181" alt="902cd52d0d6842629350ab06c13222e6" src="https://github.com/user-attachments/assets/8a411f2b-04f6-4f86-bbd0-ef09e0afde7b" /> 



* Cliquer sur _**I agree**_ pour accepter les termes du contrat de licence.
<img width="514" height="278" alt="bc8e77302f034ab38ca9cc4de36173a5" src="https://github.com/user-attachments/assets/05b559ef-a84d-4468-8572-4eab639e5d74" />



* Sélectionner le disque sur lequel le système sera installé.
<img width="514" height="270" alt="fd78e34499104bf5864310902cfa6ccd" src="https://github.com/user-attachments/assets/edde6398-bb59-45a4-91df-cf3cfa394914" />



* Configuré l'espace que vous souhaitez attribuer au système.
<img width="338" height="252" alt="d374cac0d060427cb781993b46ff07be" src="https://github.com/user-attachments/assets/a536085c-40ce-41a6-aad6-db4e65f899b1" />



* Sélectionner le pays, le fuseau horaire et la disposition du clavier.
<img width="512" height="278" alt="bc450597132d401f9e00d340096b7156" src="https://github.com/user-attachments/assets/ffdc3332-c667-4a0e-a54d-a11730fee8c0" />



* Saisir le mot de passe administrateur (root) de Proxmox et une adresse mail.
<img width="511" height="290" alt="8558bef2b89742b2aad3cf2ab8bca251" src="https://github.com/user-attachments/assets/a9a65581-70d9-45d2-bf27-d548e1724339" />



* Choisir la carte réseau correspondante. Saisir le FQDN et laisser l'adresse IP proposée par le DHCP (il faudra mettre une adresse fixe par la suite).
<img width="510" height="274" alt="3e2fc888e60643e3a51bcf41531c564f" src="https://github.com/user-attachments/assets/2b840933-f6d7-49c4-a4e1-f689e7611b03" />



* Vérifier l'ensemble des éléments configurés précédemment puis cliquer sur _**Install**_.
<img width="510" height="272" alt="823cbc792b7c48d1ba82930292d17cb1" src="https://github.com/user-attachments/assets/ec7eb00d-6d7a-4ef0-b1d7-c4289f957793" />



* Une fois l'installation terminée, retirer la clé et redémarrer Proxmox.
* Se connecter à l'interface web via L’URL indiquée.
<img width="510" height="288" alt="1f310692-af23-4e82-b255-0875e523bac8" src="https://github.com/user-attachments/assets/eb59a106-552f-4e3d-aaf6-eaf7dd4d0b9c" />


