Proxmox utilise une autorité de certification interne (CA) pour signer les certificats utilisés par l’interface web. Par défaut, ces certificats ne sont pas reconnus comme fiables par les navigateurs, ce qui entraîne des avertissements de sécurité TLS.

Afin de supprimer ces avertissements, il est possible d’ajouter le certificat de l’autorité de certification de Proxmox dans son navigateur.

Le certificat de la CA se trouve généralement dans : _**/etc/pve/local/pve-root-ca.pem**_

Import du certificat sur le système client :

1. Rechercher **Options Internet**
1. Aller dans l’onglet **Contenu**
1. Cliquer sur **Certificats**
1. Dans **Autorités de certification racines de confiance**, cliquer sur **Importer**
1. Sélectionner le certificat précédemment copié (sélectionnez **Tous les fichiers** dans le filtre si vous ne voyez pas votre certificat).

<img width="632" height="362" alt="de46b2f367b94001ab2d0f0cee186013" src="https://github.com/user-attachments/assets/3219cfdc-1eaa-4c90-8c5c-4c0c12d2b3e1" />


