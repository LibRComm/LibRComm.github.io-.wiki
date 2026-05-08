## Configurer l'instance Wireguard:

* Aller dans l'onglet **VPN**, sélectionner **Wireguard**, **Instances** et cliquer sur **"+"**.

<img width="1070" height="367" alt="image" src="https://github.com/user-attachments/assets/714361d5-047d-4f6a-a155-3c615f37a88c" />

* L'instance devrait être activée par défaut. Renseigner les champs suivants:
   * Nom de votre instance.
   * Générer une paire de clé en cliquant sur la roue crantée.
   * Définissez le port d'écoute. Bien que le port UDP 51820 soit utilisé par défaut, il est recommandé d’en choisir un autre afin de réduire l’exposition aux scans automatisés (scan de ports connus).
   * Préciser l'adresse du tunnel Wireguard et son cidr.

* Sauvegarder et appliquer les changements.

<img width="1216" height="623" alt="cb2b453edf68408395661ae150a45d0f" src="https://github.com/user-attachments/assets/f4daa64b-4aed-4129-b159-eb08d5b756eb" />

<img width="1210" height="623" alt="image" src="https://github.com/user-attachments/assets/decddf5f-7072-4e18-852f-84d26fa8db2c" />

* Ne pas oublier de cocher Activer Wireguard.

<img width="874" height="400" alt="image" src="https://github.com/user-attachments/assets/267850ec-09b3-47f5-a036-bf8c8156dc51" />



## Configurer l'interface réseau Wireguard:

* Aller dans **Interfaces**, **Assignations**. Dans la partie **+ Assigner une nouvelle interface**, vous devriez voir l'interface que vous venez de créer en activant Wireguard, ajouter une description si besoin puis cliquer sur **Ajouter** puis **Sauvegarder**.

<img width="788" height="431" alt="image" src="https://github.com/user-attachments/assets/08bc555b-06e3-4ce5-ae29-4386ec9a7083" />

* Sélectionner ensuite cette nouvelle interface puis cocher **Activer l'interface** et **Empêcher la suppression de l'interface**.

Il n'est pas nécessaire de configurer d'adresse IP sur l'interface. L'adresse du tunnel spécifiée lors de la configuration de l'instance sera automatiquement affectée à l'interface au redémarrage de Wireguard. 

**Sauvegarder** et **appliquer** la configuration.

<img width="866" height="277" alt="image" src="https://github.com/user-attachments/assets/763982b9-6d06-4d74-9b0d-8485bf9b92f5" />


## Configurer Unbound DNS pour la nouvelle interface:

* Si Unbound DNS est configuré pour toutes les interfaces comme c'est mon cas, il est simplement nécessaire de le redémarrer. Cela est necéssaire pour que le DNS fonctionne via le tunnel VPN.

* Sinon vous pouvez ajouter votre interface en allant dans **Services**, **Unbound DNS**, **Général** et en la sélectionnant dans la liste déroulante. 

Appliquer les changements. 

<img width="1160" height="535" alt="image" src="https://github.com/user-attachments/assets/45caaf90-6a51-49a1-914d-029c170ae8f2" />

* Votre réseau VPN devrait être ajouté automatiquement dans **Pare-feu**, **NAT**, **Sortant**, si vos règles NAT sont générées automatiquement.

<img width="1065" height="424" alt="image" src="https://github.com/user-attachments/assets/be617713-7cad-4d25-a3f5-fa2cd9480ead" />


## Créer les règles de pare-feu:

Cela implique deux étapes:
1. Créer une règle de pare-feu sur l'interface WAN pour permettre aux clients Wireguard de se connecter au serveur Wireguard sur OPNsense.

Aller dans l'onglet **Pare-feu**, **Règles**, **WAN **et cliquez sur **"+"** pour ajouter votre règle.

Configurez la comme ci-dessous et comme le précise la documentation d'OPNsense. 

Sauvegarder votre règle et Appliquer les changements.

<img width="870" height="646" alt="image" src="https://github.com/user-attachments/assets/9e5a85cb-c30c-42a3-a374-7f4c88a5922c" />



2. Créer une règle de pare-feu pour permettre aux clients d'accéder au réseau interne.

Aller dans l'onglet **Pare-feu**, **Règles**, **Wireguard Interface **et cliquez sur **"+"** pour ajouter votre règle.

Sauvegarder votre règle et Appliquer les changements.

<img width="871" height="711" alt="image" src="https://github.com/user-attachments/assets/7332eead-82b8-4f21-a937-da7e92bd0746" />


## Configurer le client via l'application Wireguard:

* Installer le client Wireguard puis configurer une nouvelle connexion en ajoutant un tunnel.

<img width="868" height="601" alt="image" src="https://github.com/user-attachments/assets/9b952deb-6a04-4b47-9edb-a73a9dcf49d3" />

* Attribuer un nom à votre connexion VPN. Enregistrer la clé publique générée par l'application cliente car elle devra être saisie sur le serveur Wireguard. 

Renseigner les différents éléments comme dans l'exemple ci-dessous :

<img width="724" height="236" alt="image" src="https://github.com/user-attachments/assets/70fcadd0-7a08-4710-a49b-355dc82de0a4" />

   * **PrivateKey**: est générée automatiquement par l'application cliente Wireguard.
   * **Address**: correspond à l'ip que vous voulez attribuer au pc en fonction du réseau défini dans le serveur.
   * **DNS**: IP de votre serveur DNS ou de Cloudfare par exemple.
   * **PublicKey**: clé publique du serveur Wireguard que vous pouvez retrouver dans votre instance.
   * **AllowedIPs**: adresses IP des sous_réseaux accessibles via le tunnel VPN. 0.0.0.0/0 permet d'être en full tunnel, ça signifie que tout le trafic passe par le tunnel même pour accéder à internet.
   * **Endpoint**: adresse IP du serveur, il faut préciser l'IP publique et le port utilisé.


## Configurer le pair client via le serveur Wireguard:
  
* Aller dans l'onglet **VPN**, **Wireguard**, **Pairs** puis cliquer sur **"+"** pour ajouter un pair. 

* Renseigner les éléments demandés:
   * Nom de la machine.
   * Insérer la clé publique générée depuis l'application cliente.
   * Entrer l'IP de votre machine (/32).
   * Sélectionner l'instance Wireguard que vous avez créée.
   * Sauvegarder et appliquer.

* Tester la connexion. N'oubliez pas de configurer une règle de redirection de port sur la box de votre FAI pour rediriger les flux vers votre OPNsense.

* Une fois la connexion établie entre le serveur et le client, vous devriez voir le nom de votre machine dans l'onglet Instances.

<img width="874" height="280" alt="image" src="https://github.com/user-attachments/assets/fd6356be-6132-4ff4-966d-89f0f7dc0287" />

* Lors de la connexion, si la valeur des données reçues et envoyées reste à 0, alors la poignée de main (handshake) ne doit pas fonctionner. 

Vérifier si les clés publiques échangées entre le serveur et l'application sont correctes, si la redirection de port est fonctionnelle et si vos règles de pare-feu sont configurées correctement.
