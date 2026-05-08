## INTRODUCTION: 

Mon homelab est entièrement virtualisé on-premise avec l'hyperviseur Proxmox VE. 

Il a pour but de tester différents outils (systèmes, réseaux, de sécurité) mais surtout d'apprendre en pratiquant. 

Je documente entièrement ce projet afin qu'il serve à la fois de support d'apprentissage mais également de partage. 


## MATERIEL: 

Mon homelab repose sur un mini PC NiPoGi AM06 Pro, équipé de :

   * Processeur : AMD Ryzen 7 5825U (8 cœurs / 16 threads)
   * Mémoire : 32 Go de RAM DDR4
   * Stockage : 2 SSD de 500 Go


## 🌐 ARCHITECTURE: 

<img width="637" height="783" alt="0100128e3bd04275bf56ff5003e33210" src="https://github.com/user-attachments/assets/3a533553-30b2-4bce-8d25-5364575a038c" />


Afin de sécuriser et organiser mon infrastructure, j’ai choisi de la segmenter en utilisant plusieurs bridges réseau (vmbr) sur Proxmox.

Disposant d'une petite infrastructure, j'ai volontairement fait le choix d’utiliser des Linux bridges (vmbr) dans Proxmox plutôt que des VLAN afin de privilégier une architecture simple et lisible. 

Avec un nombre limité de réseaux (un LAN administratif et un LAN pour les machines virtuelles), les vmbr permettent déjà une séparation claire au niveau L2, isolant les domaines de broadcast, sans ajout de complexité.


### 🖧 Bridges réseau: 

* **vmbr0 – WAN** 

Interface reliée au réseau principal 

Accès à l’interface Proxmox UI 

* **vmbr1 – LAN_ADMIN** 

Réseau d’administration Utilisé pour OPNsense et la gestion des VMs 

* **vmbr2 – LAN_VMS** 

Réseau dédié aux machines virtuelles 

Segmentation des services et environnements de test



### 🖥️ Composants principaux:

* ⚙️ Proxmox VE (Hyperviseur)

* 🧱 OPNsense (VM Firewall)

* 💻 VM Debian (Hébergement de services internes et expérimentations)

* 💻 VM Kali (tests cyber)



## ✅ CONCLUSION:

Ce projet est en constante évolution. De nouvelles technologies, services et configurations viendront enrichir l’infrastructure au fil du temps, toujours dans une logique d’apprentissage et de documentation.
