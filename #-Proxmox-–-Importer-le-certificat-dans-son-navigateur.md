Proxmox VE génère des certificats uniques et sécurisés pour assurer l'intégrité de la communication entre l'interface web et les utilisateurs.
Il est cependant nécessaire d'ajouter le certificat dans son navigateur ou système pour supprimer les avertissements de sécurité.

Le certificat TLS Proxmox se trouve sur n'importe quel PVE sous **/etc/pve/pve-root-ca.pem**. Télécharger le ou copier le dans un fichier sur votre machine et renommez le en **.pem**.

* Sur votre système (Windows), chercher **Options Internet**.

<img width="352" height="629" alt="0c77e0702603406981df2ec7eb446e3a" src="https://github.com/user-attachments/assets/e7f10e49-0b89-45bb-bb09-06449630f537" />

* Aller dans l'onglet **Contenu** et cliquer sur le bouton **Certificats**.

<img width="416" height="455" alt="713cbff3606e4a76bb6b6146bd9c5f16" src="https://github.com/user-attachments/assets/f293ec8e-01db-498c-9375-0ef2ee428490" />

* Dans la nouvelle fenêtre, déplacez vous jusqu'à l'onglet **Autorités de certification racines de confiance** puis cliquer sur **Importer**.

<img width="423" height="397" alt="b147051bcf7a4808bae28d9da90f7349" src="https://github.com/user-attachments/assets/de4447a8-881b-4ccf-8024-c401423623bc" />

* L'assistant d'importation de certification démarre. Cliquer sur **Suivant** une première fois puis sur **Parcourir** à la page suivante afin de sélectionner votre fichier. **Sélectionner le dossier** dans lequel vous avez téléchargé le certificat précédemment, choisir **Tous les fichiers** pour visualiser votre certificat, **sélectionner le** puis cliquer sur **Ouvrir** et enfin sur **Suivant**.

Comme il s’agit d’un certificat auto-signé, Windows affiche un avertissement de sécurité signalant l’ajout d’une autorité non reconnue. L’origine étant fiable puisque le certificat a été téléchargé directement depuis Proxmox, cliquer sur **Oui** pour poursuivre son installation.

<img width="1187" height="567" alt="4cc44dd613244ed994c9894747ba148f" src="https://github.com/user-attachments/assets/613e3481-60cd-43d7-91e3-9d0c301330cc" />






