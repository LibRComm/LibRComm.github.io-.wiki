Actuellement, les requêtes DNS sont envoyées en clair sur le réseau. Cela signifie qu’un tiers, comme notre FAI ou un attaquant présent sur le réseau, peut potentiellement observer ces échanges et connaître les domaines consultés.

Pour améliorer la confidentialité et l’intégrité de ces requêtes, nous pouvons utiliser le protocole DNS over TLS (DoT), qui permet de chiffrer les communications DNS entre le client et le résolveur.

***

## Activer DNS over TLS:

Aller dans l'onglet **Services**, **Unbound**, sélectionner **DNS sur TLS** puis cliquer sur **"+"**.

<img width="991" height="522" alt="84731d0fd91a44689b2c1dadd6d0c232" src="https://github.com/user-attachments/assets/551eaa7a-4148-43bf-bf6a-dd4ded620e99" />

* Vous pouvez laisser le champ Domaine vide, de cette façon toutes les requêtes seront redirigées vers le serveur désigné, ici Quad9.
* Entrer l'IP du serveur DNS.
* Définissez le port. Pour DoT, il faut utiliser le port 853.
* Entrer le Common Name du serveur DNS dans le champ **Vérifier le CN**, ça permettra la vérification du certificat TLS.
* Ajouter une description.
* Cliquer sur Sauvegarder.
* Appliquer les changements.

<img width="709" height="407" alt="72170e471104499fb337d9a8dcb44291" src="https://github.com/user-attachments/assets/c31c09ab-2ffe-4687-959a-73286c477a5f" />
<img width="701" height="402" alt="2fadab001d954a59a9a4eb20f21c6795" src="https://github.com/user-attachments/assets/7b1f936a-98d5-4a1d-afdf-c5bbc570ea88" />
<img width="811" height="348" alt="813e9396e6074de78722b2bf4b467947" src="https://github.com/user-attachments/assets/5f66b447-a03c-48a2-90b6-e21e025fccf5" />

Dupliquer la règle puis modifier la afin d'y ajouter l'adresse IPv6 du serveur DNS.

<img width="812" height="203" alt="fe0ae5a58bbb40b5ad111a64942464c9" src="https://github.com/user-attachments/assets/bae2e202-13cf-430e-a5bf-333de3482e06" />

Exemple de résolveurs publics:

<img width="933" height="618" alt="dceec96354094b908160ac76beb2f01f" src="https://github.com/user-attachments/assets/bee06aa5-69e8-46d6-a153-92695b781e30" />

***

## Configurer le DNS pour le LAN:

Pour forcer les clients du LAN à utiliser les serveurs DoT définis précédemment, vous devez configurer configurer les services DNS et DHCP sur OPNsense:

1. Accéder à Système, Paramètres, Général et dans la partie Serveurs DNS, assurez-vous que tous les champs DNS soient vides. Cela est fait pour garantir que le trafic DNS soit redirigé vers le pare-feu.

<img width="988" height="397" alt="edfcce111a8e44a9bea5e28bdb8a6928" src="https://github.com/user-attachments/assets/282f0e3e-99e7-4b86-8e8d-e63bd9e3765c" />

2. Décocher ****Autoriser la liste des serveurs DNS à être remplacée par DHCP/PPP sur WAN****. Il est nécessaire de désactiver pour empêcher l’utilisation des DNS du FAI et forcer l’utilisation de serveurs DNS-over-TLS (DoT).
 
<img width="807" height="97" alt="a21de7a614c04b1daaaa1f25bdd376ea" src="https://github.com/user-attachments/assets/4a4377a9-c313-4d59-bebd-d70acc244250" />

3. Sauvegarder.

4. Accéder ensuite à **Services**, **DNS et DHCP Dnsmasq**, **Général** afin de désactiver Dnsmasq. Mettez également la **valeur zéro** en port d'écoute pour désactiver totalement la fonction DNS. Cela permettra d'éviter tout conflit avec Unbound sur le port 53 et permettre le bon fonctionnement du DNS-over-TLS, qui repose sur Unbound comme resolver principal. 

Appliquer les changements.

<img width="762" height="429" alt="00c61c8a4cf14173819e01e3a1516e9f" src="https://github.com/user-attachments/assets/21f1ec86-1ed1-4494-9db7-00fd85c6fdd3" />

5. Pour garantir un environnement sécurisé, la documentation d'OPNsense préconise de créer une règle de redirection de port vers 127.0.0.1:53 (le service local Unbound) pour forcer les requêtes via TLS et de créer une règle de pare-feu afin de bloquer tous les flux sortants DNS sur le port 53 lors de l'utilisation du DNS sur TLS.


Aller dans l'onglet **Pare-feu**, **NAT**, **Destination NAT** puis cliquer sur **"+"** pour créer une nouvelle règle de redirection de port.

<img width="992" height="315" alt="486faef5bb604987a03fb7364c4283ab" src="https://github.com/user-attachments/assets/aaf403e9-9ff8-464b-9d4f-528aced3976b" />

Rediriger le trafic de LAN Network port 53 vers l'interface LAN port 53. Le chiffrement DNS-over-TLS (port 853) sera ensuite effectué par Unbound.

<img width="705" height="324" alt="a74ad3f9fc8747d7b7a9d22662197fe4" src="https://github.com/user-attachments/assets/a3e62ec8-1abd-4956-a835-75ca3267861b" />
<img width="708" height="292" alt="72578f110cf14f19ba3d45fe279f41fa" src="https://github.com/user-attachments/assets/de5509e0-aa34-4a6a-ab1b-fb27f08fbcb7" />
<img width="707" height="285" alt="31cc1798ceb9407d807f13a6d990a1fb" src="https://github.com/user-attachments/assets/86768282-8097-4d9e-bad2-f8aeefb0e38d" />
<img width="707" height="365" alt="42b980640a2047efb2dc28896f08b9c4" src="https://github.com/user-attachments/assets/c7b44f46-ad0f-4733-8bcd-7a910fec94ee" />


Toujours dans l'onglet **Pare-feu** mais cette fois dans la partie **Règles**, **LAN**, modifier la règle créée précédemment qui autorise le DNS depuis le LAN vers toutes les destinations, mettez LAN Adresse en destination afin de n'autoriser que le résolveur Unbound. 

<img width="987" height="313" alt="8662317bf7da4a3cb6225dbe0dde7e89" src="https://github.com/user-attachments/assets/7c00d42e-9cc6-47ea-805c-f6784ea319cb" />

Créer ensuite une nouvelle règle pour bloquer le DNS port 53 vers toutes les destinations. Il est important de placer cette règle après la règle que l'on vient de modifier (autorisant le LAN Network vers Unbound port 53).

<img width="809" height="42" alt="6b67bc30cd0d4eec884be34deb9bcca4" src="https://github.com/user-attachments/assets/c02457e2-89c8-4038-b6dd-c7faa3ad4f57" />

***

## Vérifier la configuration DoT:

1. Vous pouvez vérifier votre configuration via les logs Unbound:

* Accéder à **Services**, **Unbound DNS**, **Avancé**.
* Descendre jusqu'au volet Paramètres de journalisation.
* Activer l'option Log Queries.
* Sélectionner le Niveau 2 pour l'option Log Level Verbosity.
* Appliquer les changements.

<img width="713" height="449" alt="9c1dba8225d9462ead161b4dff5fd6db" src="https://github.com/user-attachments/assets/507f6606-c19c-4157-81e7-391dc0453db9" />
<img width="647" height="143" alt="e9c29e1f8ece47f69bc481d8e239f895" src="https://github.com/user-attachments/assets/8d4b42f6-2072-4147-8d7a-85966a7f6521" />

* Toujours dans **Services**, **Unbound DNS**, sélectionner **Fichier journal**. Vous pouvez entrer 853 dans la zone de recherche. Vous devriez voir les réponses du résolveur DoT port 853.

<img width="769" height="518" alt="b27cfa7f06514695b495a5694d822028" src="https://github.com/user-attachments/assets/39ae52b3-33a8-4224-ba61-da8b2c2b8942" />


2. Vous avez également la possibilité de vous connecter à la page de test DoT de Cloudfare:

* Accéder au portail Cloudflare: (https://1.1.1.1/help)
* Vérifier que Using DNS over TLS = YES.

<img width="450" height="271" alt="c9c734c4aa8843b6918685fc4f88e0a0" src="https://github.com/user-attachments/assets/49d07458-599d-4282-9c0a-79bde2ab24f9" />

