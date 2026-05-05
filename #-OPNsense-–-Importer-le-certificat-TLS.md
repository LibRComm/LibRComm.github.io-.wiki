Par défaut, la connexion à l'interface web d'OPNsense est en HTTPS. 

Afin de ne plus avoir le message d'avertissement de sécurité à chaque connexion, je vais créer une nouvelle autorité de certification ainsi qu'un nouveau certificat.


## Créer une nouvelle autorité de certification (CA):

(si l’ancienne est expirée ou absente).

1. **Système** → **Gestion des Certificats** → **Autorités**

2. Cliquer sur le **"+"**

3. Remplis :
    - **Description**: OPNsense-CA
    - **Méthode** : Créer une autorité de certification interne
    - **Durée de vie** : 1095 (3 ans)
    - **Type de clé** : 4096
    - **Algorithme** : SHA256

4. **Sauvegarder**.

<img width="756" height="479" alt="f47017f96c2a4a708ec3eb93f9311ca6" src="https://github.com/user-attachments/assets/950de655-b7ed-4545-9488-a74f56dc3f01" />



## Créer le certificat pour le Web UI:

1. **Système** → **Gestion des Certificats** → **Certificats**

2. Cliquer sur le **"+"**

3. Paramètres :
    - **Méthode**: Créer un certificat interne
    - **Description** : OPNsense-WebUI
    - **Émetteur** : OPNsense-CA
    - **Type** : Certificat serveur
    - **Type de clé**: 4096
    - **Algorithme**: SHA256
    - **Durée de vie**: 1095 
    - **Nom Commun (CN)** :  
        👉 FQDN utilisé pour accéder au firewall  
        ex : opnsense.internal
    - **Noms alternatifs** (IMPORTANT) :
        - Type DNS → opnsense.lan
        - Adresses IP → 192.168.10.1  
            (IP OPNsense)

4. **Sauvegarder**.

<img width="749" height="472" alt="ca72b59f43814370b282abc98df38073" src="https://github.com/user-attachments/assets/f3244131-7145-4412-bff7-fa9ead732304" />

<img width="754" height="476" alt="e6e69c89af054acca1427d957187ad35" src="https://github.com/user-attachments/assets/1f899153-c38c-4ce0-a2dd-b3d2464be9c7" />



## Appliquer le certificat au Web UI:

1. **Système** → **Paramètres** → **Administration**

2. Section **Interface graphique web**

3. Certificat SSL → sélectionne OPNsense-WebUI

4. Sauvegarder

5. Clique sur Appliquer les changements.

<img width="725" height="271" alt="61831a49499c48d5b658d2d01566570a" src="https://github.com/user-attachments/assets/f9576b1f-91ce-4552-b5ef-0eb7d2727623" />

🔄 Le navigateur va peut-être demander de recharger la page HTTPS.


## Importer la CA dans son PC:

Exporter la CA et le certificat serveur :

* System → Gestion des Certificats → Autorités
* icône Export

<img width="876" height="262" alt="f9cf65f9d0ad4388a0bfd611865c9ee9" src="https://github.com/user-attachments/assets/320f2855-420a-41d5-99da-f7088dfced2c" />


Sur votre système (Windows), chercher **Options Internet**.

<img width="352" height="629" alt="6819ac34b7944d048cb651f4c4ca7785" src="https://github.com/user-attachments/assets/9f9aee84-9ed6-45e6-b1d2-93d531efd1a0" />

Aller dans l'onglet **Contenu** et cliquer sur le bouton **Certificats**.

<img width="416" height="455" alt="3864da4536c34bc7b32210e6ec661d1c" src="https://github.com/user-attachments/assets/c3aa55eb-e991-408c-9eeb-d4b27a584c47" />


Dans la nouvelle fenêtre, déplacez vous jusqu'à l'onglet **Autorités de certification racines de confiance** puis cliquer sur **Importer**.

<img width="423" height="397" alt="27f394cb09344549a14b8805a7063588" src="https://github.com/user-attachments/assets/39a3fba2-0f1e-4b37-aa9e-5f96c453d186" />


L'assistant d'importation de certification démarre. Cliquer sur **Suivant** une première fois puis sur **Parcourir** à la page suivante afin de sélectionner votre fichier. **Sélectionner le dossier** dans lequel vous avez téléchargé le certificat précédemment, choisir **Tous les fichiers** pour visualiser votre certificat, **sélectionner le** puis cliquer sur **Ouvrir**et enfin sur **Suivant**.

<img width="980" height="439" alt="04c776669bf848b1963d0b04c8a20283" src="https://github.com/user-attachments/assets/021eb3f5-83b4-480a-83a3-dd5dadb38567" />

Laisser le choix par défaut puis cliquer à nouveau sur **Suivant**.

<img width="446" height="438" alt="1fe9da0b9019486a9c86f6779ee73d56" src="https://github.com/user-attachments/assets/ea1d5810-90bb-485b-b5d6-78a1311476df" />

Cliquer sur **Terminer** pour finaliser l'importation.

<img width="446" height="438" alt="181e172c205e446fac1e7e2dc3ec87fa" src="https://github.com/user-attachments/assets/86a1bb60-bc62-4647-9c83-4a03487c3268" />

Comme il s’agit d’un certificat auto-signé, Windows affiche un avertissement de sécurité signalant l’ajout d’une autorité non reconnue. L’origine étant fiable puisque le certificat a été téléchargé directement depuis OPNsense, cliquer sur **Oui** pour poursuivre son installation.

<img width="348" height="331" alt="f96a34b417f841caa903e43e0f189d20" src="https://github.com/user-attachments/assets/2fd65122-fe66-40ff-8ba6-eb5935ad41cc" />


Déconnectez vous de votre OPNsense, fermez votre navigateur puis reconnectez vous, le message d'avertissement ne devrait plus apparaître.

