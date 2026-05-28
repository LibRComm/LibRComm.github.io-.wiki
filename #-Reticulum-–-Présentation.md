# Qu'est ce que Reticulum ?

Reticulum Network Stack (RNS) est un protocole de communication moderne, sécurisé et décentralisé créé par Mark Qvist ([markqvist.github.io/Reticulum](https://markqvist.github.io/Reticulum)). Contrairement aux réseaux traditionnels basés sur TCP/IP, qui reposent sur des infrastructures centralisées (FAI, serveurs, relais cellulaires), Reticulum permet de créer des réseaux directs, chiffrés et résilients entre différents appareils, sans infrastructure préalable. On parle alors de réseau mesh.

L’objectif est de pouvoir maintenir des communications même dans des environnements isolés ou dégradés : absence d’accès Internet, coupure électrique, indisponibilité des réseaux mobiles, etc. Tant que des appareils compatibles peuvent communiquer entre eux (LoRa, Wi-Fi, Ethernet, Bluetooth…), le réseau peut continuer à fonctionner.

En résumé, Reticulum agit comme une couche réseau capable de transformer différents moyens de communication en un réseau auto-organisé, distribué et sécurisé.

<img width="482" height="328" alt="image" src="https://github.com/user-attachments/assets/558f2c58-2095-404b-9183-a5bf88c8ffb6" />


# Principaux objectifs:

Reticulum a été conçu pour répondre à des besoins que TCP/IP ne peut pas satisfaire :

* **Autonomie & Résilience**: Fonctionner sans Internet, sans électricité stable, et sans autorité centrale. Idéal pour les situations d'urgence, l'exploration, ou les zones isolées.

* **Confidentialité Totale**: Tout est chiffré de bout en bout par défaut. Personne (ni les fournisseurs d'accès, ni les gouvernements) ne peut lire vos messages ou tracer votre activité.

* **Efficacité Énergétique**: Conçu pour fonctionner sur des appareils à faible consommation (microcontrôleurs, batteries solaires), contrairement à Internet qui consomme énormément.

* **Interopérabilité**: Permet à des technologies très différentes (LoRa, Wi-Fi, Ethernet, Bluetooth, Satellite) de communiquer ensemble sur le même réseau logique.

<img width="432" height="432" alt="image" src="https://github.com/user-attachments/assets/78300c0e-da18-4b18-ba89-c240c4b7ecf6" />


# Avantages et inconvénients:

## ✅ Les Avantages:

* **Décentralisation**: Aucun point de défaillance unique. Le réseau se reconstruit tout seul si un nœud tombe.

* **Sécurité Native**: Chiffrement fort (Elliptic Curve Cryptography) intégré dès la conception. Pas de configuration complexe à faire.

* **Faible Bande Passante**: Fonctionne parfaitement sur des liens très lents (comme la radio LoRa qui envoie quelques octets par seconde).

* **Anonymat**: Les adresses sont cryptographiques (hashes) et ne révèlent pas l'identité ou la localisation physique de l'utilisateur.

* **Auto-configuration**: Les nœuds se découvrent et s'organisent automatiquement (routage maillé).


## ❌ Les Inconvénients / Limites:

* **Courbe d'apprentissage**: Moins intuitif que "cliquer sur une icône Wi-Fi". Nécessite une petite configuration initiale (choix de la fréquence, des paramètres radio).

* **Débit limité**: Sur des liens radio comme LoRa, le débit est très faible (quelques octets/seconde). Ce n'est pas fait pour streaming vidéo ou téléchargement de gros fichiers. C'est fait pour du texte, des capteurs, et du contrôle.

* **Écosystème jeune**: Moins d'applications grand public disponibles comparé à Internet (bien que cela évolue vite avec des outils comme MeshChat, Sideband...).

* **Portée physique**: La portée dépend du matériel radio utilisé (quelques centaines de mètres en ville, plusieurs kilomètres en campagne avec LoRa).


# Reticulum vs TCP/IP:

<img width="740" height="500" alt="image" src="https://github.com/user-attachments/assets/1b133029-c636-4ff3-9ed9-59140c4d1a02" />


* TCP/IP est comme le système postal national : il faut des bureaux de poste, des camions, et des codes postaux fixes. Si le bureau central ferme, tout s'arrête.

* Reticulum est comme un groupe de personnes qui se passent des messages de main en main dans une foule. Pas de bureau central, pas de code postal, juste une confiance directe entre les gens.


<img width="597" height="379" alt="image" src="https://github.com/user-attachments/assets/d1484269-c1f0-4f0a-83f0-f4fb1b69aef4" />


# Fonctionnalités clés:

### 🔒 Chiffrement de Bout en Bout:

Toutes les communications sont chiffrées avec des clés publiques/privées. Seul le destinataire prévu peut déchiffrer le message. Même si quelqu'un intercepte les ondes radio, il ne verra que du bruit illisible.

### 🕸️ Routage Maillé (Mesh Routing):

Si deux appareils ne sont pas à portée directe l'un de l'autre, Reticulum utilise les appareils intermédiaires pour acheminer le message. Le réseau "sait" automatiquement quel chemin est le meilleur.

### 📡 Support Multi-Interfaces:

Reticulum ne se soucie pas du support physique utilisé. Il peut utiliser :

* LoRa (Radio longue portée, basse vitesse)

* Wi-Fi / Ethernet (Haute vitesse, courte portée)

* Bluetooth / USB

* Satellite Tout cela peut coexister sur le même réseau logique.

      
### 📱Applications Décentralisées:

Reticulum permet de créer des applications qui tournent directement sur les appareils des utilisateurs :

* Messagerie instantanée (type SMS, mais hors ligne).

* Partage de fichiers (adapté au débit du lien utilisé).

* Échange de données sur des réseaux résilients et auto-organisés.

