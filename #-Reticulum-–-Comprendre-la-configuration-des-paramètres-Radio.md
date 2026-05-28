# I. Concepts Techniques Radio :

## **Fréquence (Frequency) = "la station radio"**

La fréquence correspond à la bande de radio (ou "station radio) utilisée pour communiquer, mesurée en Hertz (Hz).

Pour LoRa en Europe, la fréquence standard est **868 MHz** (bande ISM - Industrial, Scientific, Medical).

C'est comme choisir une "station radio" spécifique. Le module doit être réglé sur la bonne fréquence pour communiquer avec les autres appareils.



## **Largeur de bande (Bandwidth) = "la taille du véhicule"**

La **Bandwidth** (BW) définit l'espace occupé par votre signal, exprimée en kHz (typiquement 125 kHz, 250 kHz ou 500 kHz).

- **Plus la bandwidth est large** = transmission plus rapide mais portée réduite

- **Plus la bandwidth est étroite** = transmission plus lente mais meilleure portée et sensibilité


Imaginez une autoroute. Votre **Bandwidth** est la **largeur de votre véhicule**.

- Une voiture de 125 kHz prend peu de place.

- Un camion de 500 kHz prend beaucoup de place.

Les largeurs de bande sont standardisées dans les modules LoRa (125, 250 et 500). La norme européenne impose une **largeur de canal minimale** pour la bande 868 MHz de 125 kHz.

<img width="742" height="214" alt="099f95fd5fa046a3af627089a1a44901" src="https://github.com/user-attachments/assets/c8c100db-e931-4dbc-aa3b-8f640ee43df3" />


## **Facteur d'étalement (Spreading Factor - SF) = "Vitesse de parole"**

Le SF détermine combien de fois un bit d'information est répété dans le signal (valeurs typiques : SF7 à SF12).

- **SF7** : débit élevé, portée courte

- **SF12** : débit faible, portée maximale (jusqu'à plusieurs kilomètres)

Chaque valeur de SF crée une "couche" différente qui permet aux appareils de coexister sans interférence. C'est comme parler plus lentement pour être compris de plus loin.

*Analogie :* C'est comme parler. SF7 = parler rapidement à voix normale (portée courte). SF12 = parler très lentement et fort (portée maximale). Chaque SF crée une "couche" différente qui permet à plusieurs appareils de coexister sans interférence.

<img width="722" height="213" alt="cd134d2ac1c048dcbf339b5f21b78613" src="https://github.com/user-attachments/assets/43d7d709-959e-4aaa-948d-deb27060be21" />


## **Taux de codage (Coding Rate) = "Les sous-titres"**

Le coding rate ajoute des bits de correction d'erreur pour protéger les données contre les perturbations (valeurs : 4/5, 4/6, 4/7, 4/8).

- **Ratio plus élevé** (ex: 4/5) = moins de redondance, débit meilleur

- **Ratio plus bas** (ex: 4/8) = plus de protection, plus fiable dans des conditions difficiles

C'est similaire aux sous-titres d'un film : ils aident à comprendre même si le son est mauvais.

<img width="705" height="207" alt="ec48d88c870c4738921ea18b9bfdeab7" src="https://github.com/user-attachments/assets/87001674-c16e-4d5e-8945-bab945abd4e3" />


## **Puissance d'émission (TX Power) = "Le volume"**

La puissance de transmission, mesurée en dBm (2 à 22 dBm pour LoRa).

- **Plus la puissance est élevée** = meilleure portée mais consommation batterie plus importante

- **Réglementé** par la loi pour éviter les interférences

<img width="557" height="200" alt="image" src="https://github.com/user-attachments/assets/14e73db3-3799-4a67-b72a-7d9773360b32" />



# II. Législation Française pour LoRa :

On ne choisit pas librement quelle fréquence utiliser pour émettre.

La loi désigne d'abord une **bande de fréquence "libre"** (appelée bande ISM : *Industrial, Scientific, Medical*) où l'utilisation est autorisée sans licence individuelle, mais sous conditions.

En Europe, cette zone libre est centrée sur **868 MHz**. C'est pourquoi LoRa, conçu pour l'Internet des Objets (IoT) longue portée, s'est naturellement installé sur cette fréquence : elle offre le meilleur compromis physique (portée et pénétration) tout en étant légalement accessible à tous.

Cependant, une fois dans cette zone libre de 868 MHz, **la loi divise le spectre** en plusieurs "sous-zones" (sous-bandes G, H, P...) avec des règles strictes (puissance maximale, temps d'émission) pour éviter que tout le monde ne se brouille mutuellement.

En France, l'utilisation de LoRa est encadrée par l'**ARCEP** (Autorité de Régulation des Communications Électroniques) selon la norme européenne **EN 300 220**. 

<img width="994" height="202" alt="image" src="https://github.com/user-attachments/assets/207febed-ec53-4fcb-8434-ee2c9ed5ef86" />

**La sous-bande P (869.4-869.65 MHz)** est celle qui permet la **puissance maximale** (donc meilleure portée) et est souvent utilisée pour les projets communaitaires comme Reticulum, Meshtastic ou Meshcore.


**🔑 Points Importants :**

1.  **Pas de licence requise** : La bande 868 MHz est une bande ISM (Industrial, Scientific, Medical) libre d'accès
2.  **Duty Cycle** : Tu ne peux pas émettre en continu. Par exemple, avec 1% de duty cycle, tu peux transmettre 36 secondes maximum par heure
3.  **Largeur de canal** : 125 kHz recommandée pour LoRa (compatible avec toutes les sous-bandes)
4.  **Interférences** : La bande P est moins utilisée que la G, donc moins de risques de collision



# III. Choix de la bande et de la fréquence utilisée:

Dans le cadre de ce projet Reticulum via interface Rnode (radio), j'ai fait le choix d'utiliser la **bande P** car elle permet un duty cycle de 10% par heure, contrairement aux autres sous-bandes (cela signifie qu’un nœud ne peut pas passer plus de 360 secondes par heure à envoyer des messages). 

Concernant la fréquence, il y a 3 positions possibles si l'on veut éviter les interférences : 

- **869,4625** (Slot 1 - Rare)
- **869,525** (Slot 2 - **Le Standard**)
- **869,5875** (Slot 3 - Rare)

En reprenant l'analogie de l'autoroute: 
- la bande P = 250 kHz de large.
- Le début de la route est à **869,400 MHz**.
- La fin de la route est à **869,650 MHz**.

Ma bandwith (taille de mon véhicule), que je dois positionner sur cette autoroute, est de 125 kHz.

Pour positionner ma voiture correctement, je dois connaître son **centre** afin de ne pas déborder sur les autres sous-bandes. Etant donné qu'elle fait 125 kHz de long, son centre est à **62,5 kHz**.


* Position 1 : Tout à gauche (Le minimum): 869,400 + 0,0625 = **869,4625 MHz**

* Position 2 : Au milieu (Le standard): 869,400 + 0,125 = **869,525 MHz**

* Position 3 : Tout à droite (Le maximum): 869,65 - 0.0625 = **869,5875 MHz**

<img width="679" height="142" alt="image" src="https://github.com/user-attachments/assets/528ecfe8-b842-4cb0-8c51-e0a243c9aa21" />


Le projet Gaulix (https://gaulix.fr/) utilisant la fréquence 869,4625 MHz (Position 1), j'ai fait le choix de me positionner sur la partie droite de la bande, soit 869,5875 MHz (Position 3), pour minimiser les risques d'interférences.

Des tests comparatifs doivent encore être effectués afin de confirmer ce choix.

Pour le moment, j'ai donc configuré mon fichier de configuration Reticulum de la façon suivante:

<img width="210" height="128" alt="image" src="https://github.com/user-attachments/assets/1b5ea085-8063-40c1-bd1b-76e9c16abed0" />


