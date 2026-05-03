Accéder à l'interface de votre OPNsense depuis une vm située dans le LAN.

Dans l'onglet **Pare-feu**, **NAT**, **Sortant**, on peut voir qu'OPNsense génére automatiquement la création de règles NAT sortantes. Vous pouvez modifier cette configuration, ce n'est pas nécessaire dans notre cas.

<img width="829" height="387" alt="ffe2eecf2e6d4d1db7105ff52d91a110" src="https://github.com/user-attachments/assets/620675a5-3105-4765-bf16-cbe0830353c7" />

En allant dans l'onglet **Pare-feu**, **Règles**, **LAN**, on constate que pour le moment, toutes les vms du LAN (192.168.10.0/24) peuvent accéder à Internet, sans restriction. 

<img width="1004" height="389" alt="eee40e65afad45d6a570ba80a3960fcf" src="https://github.com/user-attachments/assets/ac12b814-ac89-4222-b4b4-b1387c8933c5" />


Nous allons donc seulement autoriser l'accès vers le WAN aux protocoles HTTP, HTTPS et DNS sur l'interface LAN du pare-feu.

Cliquer sur **"+"** pour ajouter une nouvelle règle afin d'autoriser la connexion depuis le LAN vers toutes les destinations en HTTP.

<img width="816" height="435" alt="8fae2c6951bd40e1b373098d5e5b5e90" src="https://github.com/user-attachments/assets/fba54f3d-e94d-4335-bd49-4a6586a8d311" />
<img width="805" height="438" alt="570f40eb798d423093bf91496084ccb3" src="https://github.com/user-attachments/assets/d127e290-b7bd-4153-a551-f719b678c235" />
<img width="804" height="425" alt="db8d9da1162b46acbf287d9b8cdba176" src="https://github.com/user-attachments/assets/09b2bfd5-a7b2-4253-a5a2-77062a51759e" />
<img width="807" height="243" alt="db07599f813a4f3191b0ba9452e4ba9a" src="https://github.com/user-attachments/assets/03f94757-3ef2-4c38-9675-ea2a78431e68" />



