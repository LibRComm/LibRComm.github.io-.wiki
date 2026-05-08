Dans ce homelab, j'ai fait le choix d’utiliser des Linux bridges (vmbr) dans Proxmox plutôt que des VLAN afin de privilégier une architecture simple et lisible. Avec un nombre limité de réseaux (un LAN administratif et un LAN pour les machines virtuelles), les vmbr permettent déjà une séparation claire au niveau L2, isolant les domaines de broadcast, sans ajout de complexité.

Le routage et le contrôle des flux entre les réseaux seront assurés par OPNsense via des règles de pare-feu.


## ## Créer un nouveau Linux Bridge:

Aller sur votre nœud Proxmox, **System**, **Network** et sélectionner **Create**.

<img width="756" height="194" alt="80fa6b894b3349b6ac4d4f78b823f1b5" src="https://github.com/user-attachments/assets/79461e24-9e21-492d-bac9-95014d02b694" />

Dans la pop-up qui s'ouvre, vérifier le nom de l'interface et ajouter un commentaire si besoin.

<img width="593" height="242" alt="52edc793958b481b82ac208c72e1404f" src="https://github.com/user-attachments/assets/b2678f71-22ab-4ae1-87d9-62e66d5d79ca" />


Appliquer la configuration.

<img width="514" height="77" alt="ff47a586314d4b9f9a5a3c5d77bb5019" src="https://github.com/user-attachments/assets/25a459b4-4ba6-4a83-912e-67921d0f4978" />


Ajoutez cette nouvelle carte réseau à votre machine virtuelle OPNSense (**Hardware**, **Add**, **Network Device**).

<img width="501" height="151" alt="969067e3a9cc453db63e3e0b1883f57d" src="https://github.com/user-attachments/assets/adbcae55-802f-4d93-9d94-5f2753d8c24f" />

Sélectionner la carte nouvelle créée (vmbr2).

<img width="594" height="177" alt="1ae881e7be584e0abf0cbc0132e034ce" src="https://github.com/user-attachments/assets/082a1a7d-35cd-4209-962e-941caaac849d" />



## ## Ajouter la nouvelle interface dans OPNsense:

Connectez-vous à l'interface de votre OPNSense via votre machine d’administration. Aller dans l’onglet **Interfaces** puis **Interface Assignments**. Préciser une description si vous le souhaitez puis cliquer sur **Ajouter**.

<img width="778" height="396" alt="8e0ff8d78afc4fdfb63282fa2090f3ea" src="https://github.com/user-attachments/assets/34657e5e-6f6a-4aae-ba51-c4eccd2e2750" />


Sélectionner votre nouvelle interface pour l'activer.

<img width="849" height="233" alt="c2961b2d52ca4137af2d13d7c70c5b27" src="https://github.com/user-attachments/assets/99511962-b1c9-4016-8b10-0fe627dba47c" />


Cocher **Enable interface**. Cliquez sur **Save** en bas de page pour sauvegarder puis **Apply Changes** pour appliquer la nouvelle configuration.

<img width="573" height="335" alt="6f28fb95f73948d09b5d0d490c591154" src="https://github.com/user-attachments/assets/fcd3dfa7-e79b-4d58-ba23-1935d4f5d2a1" />



Activer le DHCP sur l'interface:

Toujours dans **Interfaces**, **[LANVms]**, dans la partie **Configuration générique**, sélectionner votre **type de configuration IPv4**.

<img width="568" height="325" alt="6156715c8a614b6b941585945763c55f" src="https://github.com/user-attachments/assets/85358b10-662e-4b43-a588-d37d93a16ec9" />


Entrer **l'adresse de votre interface**, son **CIDR** puis **Sauvegarder**.

<img width="617" height="227" alt="20d091656277420a86011107057659ab" src="https://github.com/user-attachments/assets/4d2aa462-b069-4abd-ba37-da57600b9914" />


Dans **Services**, **DNS & DHCP Dnsmasq**, **général**, cocher **Activer Dnsmasq**, sélectionner votre nouvelle interface (vous pouvez désélectionner l'interface LAN qui est en IP fixe), laisser le port d'écoute sur **"0"** afin d'utiliser le service Unbound DNS et DNS over TLS. Appliquer les changements.

<img width="806" height="507" alt="1822b32e22fc4b7fb5fb989c3976a209" src="https://github.com/user-attachments/assets/02b3afd8-13d4-496b-9d91-d4576b208c0f" />


Aller ensuite dans l'onglet **Plages DHCP** et cliquer sur **"+"**.

<img width="1069" height="338" alt="25a80d91406146989544a9a782c8ee88" src="https://github.com/user-attachments/assets/878a9d2f-cfdb-4cfb-93de-2b43580a75bd" />


Renseigner les différents champs puis **Sauvegarder** et **Appliquer**.

<img width="584" height="386" alt="10a7aaca6b3449438aad815e1682b08d" src="https://github.com/user-attachments/assets/229d288b-5ce8-4974-93e6-0b8035bb173b" />

<img width="603" height="347" alt="0fbfccacc4e44eb4b2e77422eb4c1659" src="https://github.com/user-attachments/assets/50b40ef8-4886-42f7-bd63-70928d74648f" />

<img width="757" height="435" alt="076d8e7deafd460987edeaea6f18c336" src="https://github.com/user-attachments/assets/948bb1bd-c3e5-4e12-a429-6970673153e6" />



Créer les règles de pare-feu pour cette nouvelle interface :

* Aller dans **Pare-feu** > **Règles** > **(votre interface source)**
* Cliquer sur l’icône **“clone / duplicate”** de la règle que vous souhaitez dupliquer.
* Une copie de la règle est créée.
* Modifier ensuite :
    - **Interface** → choisis la nouvelle interface
    - Ajuster source et destination.

Reproduire l'opération en fonction des règles que vous souhaitez ajouter. Dans mon cas, j'ai dupliqué et adapté les règles: http, https, domain.


Afin de bénéficier de DNS over TLS sur cette interface également, ne pas oublier de dupliquer et adapter le règle de redirection de port (**NAT Destination**).

J'ai également créé deux règles pour bloquer l'accès au réseau LAN_Admin et au pare-feu.

