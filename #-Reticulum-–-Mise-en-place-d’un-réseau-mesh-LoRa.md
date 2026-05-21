Dans le cadre de cette expérimentation autour de Reticulum, j’ai acheté deux cartes LoRa32 V3 afin de mettre en place un réseau mesh LoRa fonctionnel.
Ce tutoriel présente l’installation et la configuration de Reticulum sur ces équipements, ainsi que l’utilisation de l’application mobile Sideband et de MeshChat pour tester la connectivité et les échanges entre les différents nœuds du réseau.

L’objectif est de découvrir le fonctionnement des communications mesh décentralisées, résilientes et indépendantes des infrastructures réseau traditionnelles.

* **Pré-requis**

Pour réaliser ce tutoriel et mettre en place un réseau mesh LoRa avec Reticulum, le matériel suivant est nécessaire :

   1. Deux cartes LoRa32 V3 utilisées comme nœuds radio pour le réseau mesh.

   1. Un smartphone Android sur lequel sera installée l’application Sideband afin de communiquer via le réseau Reticulum.

   1. Un ordinateursur lequel sera installé MeshChat pour tester les échanges et la connectivité entre les nœuds.

   1. Deux Câbles USB-C pour l’alimentation et la configuration des cartes LoRa32.

   1. Une connexion Internet temporaire nécessaire pour télécharger les dépendances, applications et outils utilisés durant l’installation.


# Installer et configurer la carte Heltec LoRa 32 v3:

## Installation de la carte:

Attention, ne pas allumer la carte sans avoir brancher l'antenne, ça pourrait potentiellement endommager la radio.
  
* Enlever le film protecteur de l'écran.  

* Ouvrir le boitier à l'aide d'une paire de ciseaux comme ci-dessous:

<img width="870" height="392" alt="b91281c2c5a741ada14bdd5af8b1fed9" src="https://github.com/user-attachments/assets/28e6e45c-b88a-4174-bd86-4ca69e7a6f77" />

* Retirer un des côtés du ruban adhésif double-face puis le coller dans la partie basse du boitier:

<img width="527" height="275" alt="a3a4538476fb45b4a8efcc677e01ae89" src="https://github.com/user-attachments/assets/2cb51069-df8c-4a4b-96b7-673a0b9fdee4" />

* Retirer l'autre côté du ruban adhésif et coller la batterie (les câbles doivent être du côté du petit trou):

<img width="474" height="458" alt="6672d8fe19e84b2095f2e540e19ae926" src="https://github.com/user-attachments/assets/7aa19bc2-8c9d-4ed1-92fc-7de6681c7507" />

* Visser les 2 parties de l'antenne:

<img width="717" height="548" alt="3971a922234e40229c1aa672b7c39c8b" src="https://github.com/user-attachments/assets/47d5c77c-0bed-4bee-94b7-c9297aa9a1ff" />

* Clipser l'antenne sur le port comme ci-dessous:

<img width="709" height="518" alt="af959b07cdd149959fecb1239f9f78cb" src="https://github.com/user-attachments/assets/c98c448b-206c-4aeb-833c-f890d75c0d10" />

* Brancher l'alimentation:

<img width="224" height="406" alt="a86874020ab74d6a9436a202865a2ab6" src="https://github.com/user-attachments/assets/cf4e7a41-b168-4382-99d3-57790ec59bcf" />

* L'écran s'allume car la batterie est en place. Glisser la carte dans le boitier:

<img width="439" height="414" alt="388e0b968af24bcb96a74c39ac35005c" src="https://github.com/user-attachments/assets/22d748a8-0376-40ab-a6c7-4f640f4a0119" />

* Dévisser les 2 rondelles pour intégrer l'antenne au boitier puis reviser (mettre 1 rondelle de chaque côté):

<img width="751" height="246" alt="a4a14958a2e14978834dc91efd8c1c9a" src="https://github.com/user-attachments/assets/df5379d1-955c-487f-ba7c-533a9d3b1dd2" />

* S'assurer que la carte soit bien à plat dans le boitier puis le refermer en vérifiant bien le sens:

<img width="403" height="260" alt="e0693645af8f45feb4a67a40cfc12a62" src="https://github.com/user-attachments/assets/7b7667f3-63cd-428a-b9ab-5dea3fdac80c" />

* La dernière chose à faire est de coller l'écran, mettre un côté en 1er puis déposer l'écran:

<img width="338" height="209" alt="c79efd748bc94c87991fcc8f8bf6420d" src="https://github.com/user-attachments/assets/496125fb-c371-4d65-ac47-c2eba920d9e2" />

Le bouton du bas est un bouton de réinitialisation, si on appuie dessus une fois, il redémarre l'appareil (utile si l'on rencontre des problèmes et que l'on doit redémarrer rapidement).  

Le bouton du haut permet de changer de page et d'éteindre l'appareil si on le maintien enfoncé pendant environ 5s. Pour rallumer le Heltec, il suffit d'appuyer sur l'un des boutons.


## Flashage du firmware Rnode:

A faire avec le navigateur Google Chrome. 
 
* Se connecter à l'adresse suivante : [https://liamcottle.github.io/rnode-flasher/.  ](https://liamcottle.github.io/rnode-flasher/)

* Sélectionner votre carte et la fréquence (868 pour la France, 915 pour les US):

<img width="520" height="263" alt="ccf4b1853aa848e49d082a1232e94227" src="https://github.com/user-attachments/assets/859dd54c-7d23-4557-9e74-65df480f8a3d" />


* Sélectionner manuellement le fichier firmware : cliquer sur le lien **Official Firmware** pour accéder au dernier firmware officiel, cliquer sur le firmware correspondant à son modèle pour le télécharger :

<img width="514" height="236" alt="052af5aab0384477a774d85da7057989" src="https://github.com/user-attachments/assets/22ec9204-889b-4b69-a85d-118e9308559f" />

<img width="917" height="846" alt="68541eed6d194c6d953b48af9122aec3" src="https://github.com/user-attachments/assets/3063ac87-6d08-479a-9958-c0d8a06cdc27" />

* Vérifier le hash avec la commande : _**sha256sum rnode_firmware_heltec32v3.zip**_ sous Linux ou _**Get-Filehash**_ sous Windows.  

* Revenir sur le flasheur RNode, cliquer sur **Choisir un fichier** puis sélectionner le fichier zip téléchargé précédemment.

* Brancher son Heltec sur son pc en USB-C pour le flasher (prendre un câble qui permet la transmission de données, pas juste la charge) et Cliquer sur **Flash Now**.

Si vous avez un problème de connexion avec l'appareil (sous Linux) ajouter votre utilisateur au groupe **dialout** avec la commande : _**sudo usermod -aG dialout nomdel'utilisateur**_.

Relancer le flashage, ça devrait à présent fonctionner. Attendre qu'une pop-up s'ouvre précisant que le flashage est ok.

* Si vous avez un message d'erreur sur l'écran du Heltec comme **Hardware Failure**, lancer l'étape 3 en cliquant sur **Provision**. Attendre la pop-up précisant que l’appareil a été provisionné.  

Si vous avez ensuite le message **Firmware Corrupt**, lancer l'étape 4 en cliquant sur **Set Firmware Hash**. Attendre à nouveau la pop-up précisant que les vérifications ont fonctionnées.  

L'appareil est à présent prêt à être utilisé. Rien ne sera transmis à ce stade, l'appareil n'est qu'un simple modem radio qui a besoin de l'application **Sideband** pour fonctionner.


# Installation et configuration de l'application Sideband sur Android:

## Appairer votre Heltec avec votre téléphone en Bluetooth ou par câble USB-C:

* Activer le Bluetooth sur votre Heltec en appuyant sur le bouton programme (celui de gauche). Le symbole s'anime sur le Heltec.

* Activer le Bluetooth sur votre téléphone, associer un nouvel appareil, votre RNode devrait apparaitre dans la liste, sélectionner le.

* Un code d'appairage devrait apparaitre sur l'écran de votre Heltec.

* Si l'appairage ne fonctionne pas, installer sideband puis connecter le Heltec et votre téléphone en USB-C puis dans le menu **Hardware**, **RNode**, dans la partie **Device Bluetooth Control,** cliquer sur **Start Pairing Mode.**

* Sinon vous pouvez simplement rester en USB-C.


## Installer Sideband:

* Télécharger l'application Sideband sur votre téléphone depuis le Github de Mark Qvist: https://github.com/markqvist/Sideband 

* Aller en bas de page, vers les releases, il y en a 63 en Avril 2026, sélectionner la dernière version puis lancer le téléchargement de l'APK.

* Cliquer sur le fichier pour l'installer.

* L'ouvrir puis l’autoriser à s'exécuter en arrière plan. Fermer le guide.

**A savoir**: lorsqu'un paramètre est modifié sur Sideband, il faut redémarrer l'application en cliquant sur le menu en haut à gauche puis en sélectionnant **Shutdown**.


## Définir les paramètres de connectivité:

* Cliquer sur le menu en haut à gauche puis sélectionner **Connectivity**.

<img width="225" height="473" alt="2f90f439f93241bf918c39ffad41716f" src="https://github.com/user-attachments/assets/9d3667d4-b8a2-4459-856b-09878b4520b7" />


* Activer la connexion via **RNode** puis fermer la page.

<img width="312" height="472" alt="3f8764b69b7549b9b5b66f5457d097f8" src="https://github.com/user-attachments/assets/3277c83b-9bd5-4338-8ca8-27e66557b506" />


* Sélectionner ensuite **Hardware** dans le menu.

<img width="241" height="481" alt="6737883b42d54de393bbf58ffa1f6a37" src="https://github.com/user-attachments/assets/21a6c0f8-cd6c-4aa9-8057-10c66f8f26ab" />


* Sélectionner **RNode** pour définir les informations liées à votre nœud (fréquence...).

<img width="272" height="500" alt="a0dc08059e2e43349c5e44a71ebe67a0" src="https://github.com/user-attachments/assets/f045c069-d790-4239-82d2-ae592a62fe5d" />


* Entrer les informations ci-dessous.

<img width="247" height="503" alt="975178285338421c99ba121175c37a78" src="https://github.com/user-attachments/assets/ca701c06-b023-4e55-93e4-9b962329a8f2" />

* Fermer l'application en sélectionnant **Shutdown** dans le menu puis la redémarrer. 

<img width="500" height="335" alt="d2dd139b242b462aa0652bbe3efa49b1" src="https://github.com/user-attachments/assets/310d378f-6caa-4aa6-b638-50f6e4dbb9b3" />

le RNode devrait démarrer et vous devriez voir un AirTime (temps d'antenne) ainsi qu'un affiche qui défile au milieu de votre carte Heltec (le rectangle au centre).

Si le Heltec n'indique que la version du firmware, c'est que le RNode ne fonctionne pas.

* En appuyant sur le symbole Nœud en haut de l'écran, on peut voir le statut du RNode:

<img width="294" height="405" alt="eb7f620a8b054a27af13c61f90e19ff8" src="https://github.com/user-attachments/assets/9786787b-76dc-47f2-ba8f-90e6f909542e" />


## Modifier le nom de votre noeud:

Aller dans le menu, sélectionner **préférences** puis modifier le **Display Name**.

Fermer l'application depuis le menu puis la redémarrer pour que les changements prennent effet.


## S'annoncer sur le réseau:

* Appuyer sur le symbole qui ressemble à un symbole wifi en haut de l'écran pour envoyer votre annonce sur le réseau.

<img width="273" height="400" alt="05ff49e3d9984c27b246afed8b8814a3" src="https://github.com/user-attachments/assets/0bc4cb8b-7e1c-473a-a781-85371da2da2e" />

* L'annonce a été envoyée.

<img width="220" height="333" alt="66492f6419f34284bd0a7057b1018116" src="https://github.com/user-attachments/assets/689c2c08-59e5-4327-8207-df962e3fb57d" />


## Comment voir les noeuds qui sont visibles sur le réseau:

Dans le menu, sélectionner **Annonce Stream**.

Chaque fois qu'une annonce sera reçue, elle s'affichera dans le flux d'annonce.

<img width="257" height="332" alt="2b0ae5eeb3f84be08803ee2734c160fe" src="https://github.com/user-attachments/assets/f1f987a2-9646-4c5d-abfb-a66bee90bb63" />


## Activer les métriques avancées:

Aller dans la partie **Préférences**, cela affichera le RSSI (**Received Signal Strength Indicator** = Indicateur de Puissance du Signal Reçu) et le SNR (**Signal-to-Noise Ratio** = Rapport Signal/Bruit) sur le RNode.

<img width="232" height="301" alt="b4a2d85e22544ece84f5e4c72c8e3a6b" src="https://github.com/user-attachments/assets/e2ed0eb8-01ed-4e11-9c0e-894955cc8382" />


# Installation et configuration de Reticulum:

## Préparation du PC:

* Mettre à jour les paquets : _**sudo apt update && sudo apt upgrade -y**_

* Installer les dépendances nécessaires : _**sudo apt install python3 python3-pip python3-cryptography python3-serial**_

* Installer Reticulum : _**pip install rns --break-system-packages**_ puis _**pip install -U pip rns --break-system-packages**_

* Ajouter la variable d'environnement : _**sudo nano /etc/environment**_ puis ajouter _**:/home/harold.local/bin/rnsd**_ à la fin de la liste. 

* Actualiser les variables d’environnement avec la commande : _**source /etc/environment**_

* Vérifier que la modification a bien été prise en compte: _**echo $PATH**_.

* Vérifier l'installation : _**rnsd --version**_
 
* Exécutez _**rnsd**_ si rien ne se passe lancer _**pipx install rns**_ puis _**pipx ensurepath**_

* Entrer **rnsd --version**, si toujours rien, c'est un pb de PATH, entrer alors **echo 'export PATH=$PATH:$HOME/.local/bin' >> ~/.bashrc** puis **source ~/.bashrc** pour appliquer les changements.

* Réessayer la commande _**rnsd --version**_.

<img width="1121" height="64" alt="8eec74ea-cc37-4d64-a875-3ef6d200586e" src="https://github.com/user-attachments/assets/3198f8d9-d550-4c8a-a082-200ea1cf9ff0" />

<img width="607" height="87" alt="9f7057023cd145bba19b769d81c09e3c" src="https://github.com/user-attachments/assets/54a85e2f-5f92-4acc-80fc-fd944736296a" />


## Identifier le port du Heltec:

* Ajouter votre utilisateur au groupe dialout pour que Reticulum puisse parler avec le Heltec : _**sudo usermod -aG dialout $USER**_ puis se déconnecter pour appliquer les changements.

* Voir les ports disponibles AVANT de brancher : ****ls -l /dev/tty****

* Branchez l'Heltec V3 et voir les ports disponibles APRÈS branchement : _**ls -l /dev/tty**_

Si vous voyez `/dev/ttyUSB0` apparaître, il s'agit de votre port. Notez le.

* Vérifier que le firmware RNode est bien présent : _**rnodeconf -i /dev/ttyUSB0**_. 

Si besoin de reflasher, entrer _**rnodeconf /dev/ttyUSB0 --autoinstall**_.


## Créer ou modifier le fichier de configuration:

* Le fichier de configuration est situé dans **/home/utilisateur/.reticulum**.

* Editer le avec la commande _**nano /home/utilisateur/.reticulum/config**_.

* Entrer ou modifier les éléments de configuration comme ci-dessous (adapter les paramètres de fréquence ...à votre réseau):

<img width="514" height="608" alt="0b5fd54571a0490c941122c834cdc686" src="https://github.com/user-attachments/assets/ba8dad68-0b21-4807-9074-879bd8bef96c" />

* Sauvegarder puis quitter.

* Redémarrer le daemon en mode verbeux: _**rnsd -vvv**_

* S'il y a des messages d'erreur comme **invalid bandwith** et **spreading factor,** vérifier qu'il n'y ait pas de faute de frappe dans le fichier de configuration.

* Sinon Assurez-vous de voir **"Started rnsd version x.x.x"**:

<img width="833" height="215" alt="c04c3ff2-1619-4d3a-aae3-88eb12ec654f" src="https://github.com/user-attachments/assets/2593c726-34ad-40dc-8293-045050df7a18" />

* Si tout est bon, fermer rnsd avec **ctrl+C** puis lancer _**rnsd &**_ pour que Reticulum tourne en arrière plan, cela permet notamment de pouvoir lancer d'autres commandes comme _**rnstatus**_.

* Pour fermer le processus en arrière plan : entrer _**pgrep rnsd**_ puis _**kill 12345**_.


# Installation de Meshchat:

* Sur votre PC, télécharger l'AppImage depuis le github de Liam Cottle : https://github.com/liamcottle/reticulum-meshchat/releases

* Rendre l'application exécutable : **chmod +x ReticulumMeshchat-v2.3.0-linux.AppImage**

* Lancer l'application en double-cliquant dessus ou en lançant la commande **./ReticulumMeshchat-v2.3.0-linux.AppImage**

* Si ça ne fonctionne pas, ouvrez un terminal depuis le dossier où se situe l'application et lancer l'application sans sandbox avec la commande : **./ReticulumMeshchat-v2.3.0-linux.AppImage --no-sandbox**

* Dans la partie **Interfaces**, on peut voir que l'interface RNode est déjà activée et connectée.

* Dans la partie **My Identity, **peer-anonymous** est indiqué par défaut, vous pouvez modifier le nom.

* En dessous, il y a la partie **Announce** qui est désactivée par défaut, vous pouvez le modifier et lancer une annonce à tout moment en cliquant sur **Announce Now**.

* Depuis l'aplication Sideband, vous devriez votre l'annonce que vous venez d'envoyer depuis Meshchat. 

Vous pouvez désormais envoyer des messages entre les deux applications (sideband et Meshchat) sans dépendre du Wi-Fi, d’un réseau Ethernet ou des données mobiles.


