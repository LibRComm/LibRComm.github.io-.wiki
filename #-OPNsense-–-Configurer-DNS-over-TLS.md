Actuellement, les requêtes DNS sont envoyées en clair sur le réseau. Cela signifie qu’un tiers, comme notre FAI ou un attaquant présent sur le réseau, peut potentiellement observer ces échanges et connaître les domaines consultés.

Pour améliorer la confidentialité et l’intégrité de ces requêtes, nous pouvons utiliser le protocole DNS over TLS (DoT), qui permet de chiffrer les communications DNS entre le client et le résolveur.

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


## Configurer le DNS pour le LAN:

Pour forcer les clients du LAN à utiliser les serveurs DoT définis précédemment, vous devez configurer configurer les services DNS et DHCP sur OPNsense:

1. Accéder à Système, Paramètres, Général et dans la partie Serveurs DNS, assurez-vous que tous les champs DNS soient vides. Cela est fait pour garantir que le trafic DNS soit redirigé vers le pare-feu.

<img width="988" height="397" alt="edfcce111a8e44a9bea5e28bdb8a6928" src="https://github.com/user-attachments/assets/282f0e3e-99e7-4b86-8e8d-e63bd9e3765c" />

2. Décocher ****Autoriser la liste des serveurs DNS à être remplacée par DHCP/PPP sur WAN****. Il est nécessaire de désactiver pour empêcher l’utilisation des DNS du FAI et forcer l’utilisation de serveurs DNS-over-TLS (DoT).
 
<img width="807" height="97" alt="a21de7a614c04b1daaaa1f25bdd376ea" src="https://github.com/user-attachments/assets/4a4377a9-c313-4d59-bebd-d70acc244250" />

3. Sauvegarder.

4. Accéder ensuite à 



