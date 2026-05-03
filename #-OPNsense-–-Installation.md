## Pré-requis:

* Télécharger OPNsense depuis le site officiel https://opnsense.org/download/. Comme je l'installe sur une VM au sein de mon Proxmox, je sélectionne **DVD** en type d'image pour obtenir une image ISO.

<img width="910" height="315" alt="fc741790ed0b495fbb67e72ed1753e6c" src="https://github.com/user-attachments/assets/f8657bb1-ed80-47f0-bb92-1fd0a4ed425a" />

Ne pas oublier de vérifier la somme de contrôle après téléchargement afin de s'assurer de l'authenticité de l'image avec les commandes **Get-FileHash** sous Windows ou **sha256sum** sous Linux.

Exemple: _**sha256sum OPNsense-26.1.6-dvd-amd64.iso.bz2**_


* Créer une VM avec les ressources minimales/recommandées suivantes:

<img width="902" height="633" alt="9e23175f5972437f85a1bec2ceff3305" src="https://github.com/user-attachments/assets/bb27e559-ca74-4a0d-8b1c-a3a15491a1c9" />



***


## Installation d'OPNsense:
