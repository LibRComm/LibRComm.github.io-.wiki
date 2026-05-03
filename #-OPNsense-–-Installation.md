## Pré-requis:

* Télécharger OPNsense depuis le site officiel https://opnsense.org/download/. Comme je l'installe sur une VM au sein de mon Proxmox, je sélectionne **DVD** en type d'image pour obtenir une image ISO.

<img width="910" height="315" alt="fc741790ed0b495fbb67e72ed1753e6c" src="https://github.com/user-attachments/assets/f8657bb1-ed80-47f0-bb92-1fd0a4ed425a" />

Ne pas oublier de vérifier la somme de contrôle après téléchargement afin de s'assurer de l'authenticité de l'image avec les commandes **Get-FileHash** sous Windows ou **sha256sum** sous Linux.

Exemple: _**sha256sum OPNsense-26.1.6-dvd-amd64.iso.bz2**_


* Créer une VM avec les ressources minimales/recommandées suivantes:

<img width="902" height="633" alt="9e23175f5972437f85a1bec2ceff3305" src="https://github.com/user-attachments/assets/bb27e559-ca74-4a0d-8b1c-a3a15491a1c9" />


* Créer un nouveau Linux Bridge dans Proxmox:

Cliquez sur **Network** puis sur **Create**, sélectionner **Linux Bridge** pour créer votre interface.

<img width="946" height="219" alt="c76d48b011a24e619ab5740a7aac322f" src="https://github.com/user-attachments/assets/b1e3d5ef-4dfe-407d-a55d-3fde3a6f967f" />

Donner un nom à votre interface et ajouter un commentaire si vous le souhaitez puis cliquer sur **Create**.

<img width="597" height="249" alt="8ac6f57a97174126a7e5ec2129ae050c" src="https://github.com/user-attachments/assets/e3c6d1f7-bff9-4746-8f12-56c33c1ac513" />


Appliquer les changements:

<img width="630" height="189" alt="1ea81cdf7d1643fd8f0822215c2781cc" src="https://github.com/user-attachments/assets/dd09d089-4c4b-439a-9bcb-1e314f981855" />


Ajouter cette nouvelle interface à votre VM OPNsense:

Sélectionner votre machine virtuelle OPNense, cliquez sur **Hardware**, sur **Add**, sélectionner **Network Device** puis renseigner la nouvelle interface bridge (vmbr1).

<img width="486" height="114" alt="e26ce94247244022bedef3a830d1aea9" src="https://github.com/user-attachments/assets/ce5099fa-6b03-4d94-ab45-e4c10e84cdae" />

<img width="596" height="179" alt="d1ff4cc5799e4a04a82c0328a23dbc45" src="https://github.com/user-attachments/assets/3d992318-3d6b-4f21-a1dd-93458b8b8053" />



***



## Installation d'OPNsense:


Démarrer votre vm. laisser le processus d'installation se faire puis Puis, arrivé sur une interface similaire à celle ci-dessous. Connectez-vous à l'aide du login **installer** et du mot de passe **opnsense**. Attention, le clavier est en QWERTY pour le moment. 

L'assistant d'installation s'affiche désormais à l'écran. Sélectionner la disposition du clavier **French (accent keys)** en appuyant sur Entrée ou barre d'espace deux fois.

<img width="940" height="499" alt="d9a041cae0014ccdb7e8c0b411c7afb6" src="https://github.com/user-attachments/assets/45b9aea4-f434-4de5-95ba-5d382c351ffa" />

Se positionner sur **Continue with fr.acc.kdb keymap** puis appuyer sur **Entrée** (si nécessaire).

<img width="940" height="510" alt="525fcb6e95c24c33a8b30bb7d908749b" src="https://github.com/user-attachments/assets/d2ec022a-efec-4337-9d0b-0232d4185aba" />


Laisser le choix par défaut **Install (ZFS)** puis appuyer sur **Entrée**.

<img width="696" height="429" alt="31b5a65bdd73460e9ff0851ab22bc679" src="https://github.com/user-attachments/assets/5e582810-cda9-475a-a9ea-22580ab4823c" />

Si vous n'avez qu'un disque donc pas de redondance, laisser à nouveau le choix par défaut **stripe**.

<img width="669" height="329" alt="65cfddd450254b48800492412cc586ec" src="https://github.com/user-attachments/assets/1d42d60a-616b-42f1-8de4-0fe20dea9a77" />


Sélectionner votre disque en appuyant sur la barre d'espace puis sur Entrée.

<img width="769" height="203" alt="6b887745ce5b4138bf9d492698e8cc49" src="https://github.com/user-attachments/assets/a0bc1fa7-5bb3-486c-8b23-b1081b9bfa6b" />

Déplacez vous avec les flèches de votre clavier pour sélectionner YES puis appuyer sur Entrée.

<img width="707" height="226" alt="1622ae9fba2a4701b4e9705f89beb1a2" src="https://github.com/user-attachments/assets/2b839e13-ecfa-4fc1-9279-0b0f64bb4b6d" />

OPNsense s'installe.

<img width="886" height="250" alt="04a0b5b6f68245328573b9e44318a4b4" src="https://github.com/user-attachments/assets/0d2fcf5a-d223-47ea-bb74-87986d184ab6" />

Changer à présent le mot de passe root par défaut par un mot de passe sécurisé.

<img width="566" height="228" alt="c8c2804ff72e412489d219302d7fda67" src="https://github.com/user-attachments/assets/510c44d9-a790-454e-8265-6dcf0ec34510" />

Sélectionner enfin **Complete Install** puis valider en cliquant sur **OK**.

<img width="711" height="302" alt="4e96000f922c4a4baa564f1417e42784" src="https://github.com/user-attachments/assets/b2281f17-0c7b-4bec-aa53-0a4467e1ca3a" />

Retirer le média d'installation dans les paramètres Hardware de votre vm puis sélectionner **Reboot now**.

<img width="581" height="325" alt="94bff017616b4e77b7f8051d73f458d1" src="https://github.com/user-attachments/assets/218dbca4-4fca-4cf3-9000-63b0e1993076" />


<img width="843" height="353" alt="e57aa4aa30654692bf79a9f493c281c0" src="https://github.com/user-attachments/assets/5c9f8150-372b-46c3-918f-aca0c40b4d6e" />



***


## Associer les interfaces réseau:

Se connecter avec votre l'identifiant root et le mot de passe créé précédemment.

Faites ensuite le choix **1** et appuyer sur **Entrée** pour associer les cartes réseau de la vm aux interfaces d'OPNsense.

<img width="1020" height="635" alt="4e1b780104e64ad8974b7128c8c4c40a" src="https://github.com/user-attachments/assets/873422bc-2a91-429d-b5f3-707221c71725" />

Dans un 1er temps, l'assistant propose de configurer une agrégation de liens et des VLANs, indiquez **n** pour refuser, et à chaque fois, valider votre réponse avec **Entrée**. 

<img width="1013" height="638" alt="e4cb2a4effdb43048822b7abe1942207" src="https://github.com/user-attachments/assets/efbd09c7-e582-40ff-b991-34d617139326" />

Il faut à présent, associer les interfaces (vtnet 0 et vtnet 1) aux interfaces Wan et Lan. Vous pouvez vérifier les adresses MAC des cartes dans la partie **Hardware** de votre vm ou choisir l'auto-détection. 
Dans mon cas, la vtnet 0 correspond bien à mon vmbr0, je peux donc entrer directement le nom de mon interface **vtnet 0** comme interface **WAN** dans le shell d'OPNsense et appuyer sur **Entrée**.

<img width="1065" height="271" alt="06aa977f2a264f31b3e72876ce4496b1" src="https://github.com/user-attachments/assets/f4e2c25b-aecb-4131-b793-ee1a9e2c32dd" />

Puis **vtnet1** comme interface LAN.

<img width="1030" height="368" alt="a43ea1f55ff8410681641857d99be5ba" src="https://github.com/user-attachments/assets/dfffb78c-96f3-4ad9-b40e-6fbd6b16d845" />

Appliquer les changements.

<img width="926" height="248" alt="e341b17ef2ab4783a9c5bf223da5cdc7" src="https://github.com/user-attachments/assets/b7a3e605-0fa1-4a06-ada2-c24af206d024" />

Définissez une adresse IP pour votre interface WAN:

Pour le moment notre interface WAN n'a pas d'adresse IP. Pour en definir une, il faut sélectionner l'option **2** _**Set interface IP address**_ et suivre les étapes comme ci-dessous. Vous pouvez configurer votre interface en DHCP ou la fixer (ce qui est recommandé).

<img width="897" height="569" alt="f383ba0178a049a298e74ffc69eb5e76" src="https://github.com/user-attachments/assets/5d77a832-7d80-4604-a67a-24b3e4bd1760" />


Modifier l'adresse IP de votre interface LAN et activer le DHCP en sélectionnant à nouveau l'option **2** puis l'interface **LAN**. Entrer votre range DHCP et n'activer pas de gateway sur cette interface, ce sera l'interface par WAN par défaut.

<img width="887" height="574" alt="7b0b21351fa54259988d655c962123ef" src="https://github.com/user-attachments/assets/7c9b366c-6b8a-45e2-a937-6dbac96a3370" />



***


## Accéder à l'interface Web d'administration:

* Par défaut et pour des raisons de sécurité, l'interface d'administration d'OPNsense est accessible uniquement depuis l'interface LAN. Cependant, ne pouvant administrer le pare-feu depuis cette interface pour le moment, j'y accéderai temporairement via l'interface Wan en désactivant le firewall. 

Depuis la vm ONPsense, entrer l'option **8** puis la commande : _**pfctl -d**_.

<img width="926" height="345" alt="b4ac2982-f137-4316-a700-869c7bc0a47b" src="https://github.com/user-attachments/assets/2353363c-a387-4de4-9f41-0c31380708be" />



* Connectez-vous avec le compte **root** et le mot de passe créé précédemment.

<img width="398" height="305" alt="239f0470d3814e91938910cdb323fddc" src="https://github.com/user-attachments/assets/b531e15e-e45a-4fdc-932c-be7ad6fb78a1" />


* Suivre les étapes de l'assistant d'installation:

Cliquer sur **Next**.

<img width="1584" height="261" alt="03bf36f5d1524638a42d5487c9958cef" src="https://github.com/user-attachments/assets/e4d3133b-6252-4b45-8fa1-4449de557c0b" />

Entrer les différentes informations demandées (exemple ci-dessous) et conserver les options **Override DNS** et **Enable Resolver** actives afin que le pare-feu soit le résolveur DNS pour les vms du LAN puis cliquer sur **Next**.

<img width="1014" height="672" alt="9cd423c35dac465f8b1298d02baf3deb" src="https://github.com/user-attachments/assets/08564fb9-882d-48a3-8213-e90bff1e75e5" />

L'interface WAN ayant déjà été configuré, il n'y a qu'à ajouter la passerelle (celle de votre routeur) et décocher l'option **Block RFC1918 Private Network** pour que nos vms puissent accéder à Internet.

<img width="820" height="622" alt="4c409e5d85a740c59d3ebcab05eb1800" src="https://github.com/user-attachments/assets/690d72e6-f5e1-4bd0-b0b0-30157f97cb9d" />

Nous arrivons ensuite à la configuration du LAN qui a déjà été faite également, cliquer sur **Next**.

<img width="884" height="333" alt="5a1e1509f333467689eb5d1f2b27b0e2" src="https://github.com/user-attachments/assets/f986a0ff-2f15-4e2f-b226-97291e39a304" />

Pour la configuration suivante, je décoche l'option Multiwan car je ne suis pas concernée et je laisse l'option **Automatic DHCP/DNS registration** afin que pour que Unbound (résolveur DNS d'OPNsense) délègue le DNS local à Dnsmasq. Ainsi, les machines du réseau sont résolues automatiquement via le DHCP, sans configuration manuelle.
Je ne coche pas l'option IPsec, je vais configurer Wireguard par la suite.

<img width="1041" height="541" alt="50e4e8d51c9b488c880edd3a11c2a249" src="https://github.com/user-attachments/assets/a4e2a9d9-680d-41a7-b660-58c8903ef4a5" />

Enfin, il est proposé de changer le mot de passe root, ce qui a déjà été fait. Cliquer sur **Next**.

<img width="856" height="331" alt="83d3e046f09647ba894d61bb5d8fc4f8" src="https://github.com/user-attachments/assets/9e4e8e63-35f6-42e0-8f8b-36d75ab4ab1f" />

Cliquer sur **Apply** pour appliquer la configuration.

<img width="928" height="245" alt="7d272f39c596413989b623b44f285d59" src="https://github.com/user-attachments/assets/78ed74fd-7e7e-47f0-91bc-0458ba2f4334" />


<img width="1107" height="311" alt="9d793a3651f54731bdb649c04e64b21d" src="https://github.com/user-attachments/assets/c6cc6457-6bb6-4ba5-8f6a-fdd454e75bf5" />

Vous pouvez à présent créer une autre vm en utilisant le **vmbr1**, de cette façon pour pourrait accéder à l'interface web de votre pare-feu via le LAN.
