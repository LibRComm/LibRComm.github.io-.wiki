## Créer un utilisateur:

Pour créer, ajouter des utilisateurs dans la console d'OPNsense, aller dans la partie **Système**, **Utilisateurs** et cliquer sur **"+"**.

<img width="1004" height="258" alt="9b773832dc6642d19f15f28a0cb36307" src="https://github.com/user-attachments/assets/d72176ba-3cb7-4ac0-b406-f772a22b050b" />

Renseigner les différents champs notamment le **Nom de l'utilisateur**, son **mot de passe**, le **groupe** auquel il appartient et les **privilèges** auquel il a accès. 

Le but de cette démarche étant de ne plus se connecter avec l'utilisateur root, préciser le **shell de connexion** à utiliser pour votre nouvel utilisateur (/bin/sh est celui utilisé par défaut par root) pour avoir accès à la console d'OPNsense.

Vous pouvez définir différents groupes avec des privilèges particuliers (accès qu'à certaines pages...). Vous pouvez également configurer la double authentification via clé OTP. 

Cliquer sur **Sauvegarder** pour enregistrer le nouvel utilisateur.

<img width="709" height="364" alt="ec925b2f10ad4ea5a776ec48c8437468" src="https://github.com/user-attachments/assets/866eedda-f622-4d51-a89b-fb443fbe125e" />
<img width="758" height="438" alt="8e484e7bdb8b4075bc0276d0a8de51c1" src="https://github.com/user-attachments/assets/3297ea02-39ac-4014-88ae-e96daca53e64" />

## Autoriser et sécuriser l'accès à la console:

Pour que votre utilisateur ait des droits équivalents à root et pouvoir lancer le menu OPNsense, il faut activer **Sudo** en allant dans **Système**, **Paramètres** puis dans la partie **Authentification**, sélectionner **Demander un mot de passe pour Sudo**. 

<img width="865" height="338" alt="6f09bf9867e94f48806d6e6639968f1e" src="https://github.com/user-attachments/assets/9f519226-9a7d-4e35-9229-5ee958abb938" />

Dans la partie Console, cocher **Protéger le menu de la console avec un mot de passe**.

<img width="866" height="366" alt="d95817994c9343d89791eacc5606d42e" src="https://github.com/user-attachments/assets/88af50f2-6450-47ab-9c0c-a26e21941dc7" />

**Sauvegarder** la configuration.

## Désactiver l'utilisateur root:

Se déconnecter puis se reconnecter avec son nouvel utilisateur afin de désactiver l'utilisateur root. 

Editer la fiche de l'utilisateur comme ci-dessous.

<img width="833" height="266" alt="24daaaa5483c44c7bd879284485bd875" src="https://github.com/user-attachments/assets/78662cf6-23fd-4b59-87a1-7840ab061297" />

Cocher la case **Désactivé** puis **Sauvegarder**.

<img width="712" height="415" alt="eb6be58704714a5b840368bd08a51e98" src="https://github.com/user-attachments/assets/c5d5e55e-57aa-4fbf-837c-6e2ce276ea42" />


