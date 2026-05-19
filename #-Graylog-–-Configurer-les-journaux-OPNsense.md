## Configuration d'OPNsense:

1. Activez la journalisation à distance sur pfSense/OPNsense et configurez votre cible de journalisation.

<img width="1069" height="379" alt="502dc096ba6f476cacc3bf0c87488210" src="https://github.com/user-attachments/assets/9e127e65-9abd-474d-a421-48f831c1ba49" />

2. Définir le protocole de transport qui est UDP par défaut.

3. Sélectionnez les journaux que vous souhaitez voir (Certains services nécessitent de sélectionner un paramètre au sein de ce service pour produire des journaux).

Vous pouvez consulter la documentation officielle pour plus d'informations: https://go2docs.graylog.org/illuminate-current/content_packs/pfsense_firewall_security_content_pack.htm

4. Le **Nom d'hôte** est l'IP de votre serveur Graylog.

5. Définir un port. (Notez qu'il doit correspondre à une entrée Syslog dans Graylog et qu'il doit être supérieur à 1024 car les ports réseau de **0 à 1023** sont des **ports privilégiés** pour des processus ayant des privilèges élevés).

6. Sélectionner ou activer **syslog rfc5424** pour avoir une version **moderne et standardisée** du format Syslog.

7. Sauvegarder et appliquer les paramètres.

<img width="761" height="385" alt="3c87f19f7eef473cb508fcba4cbeea38" src="https://github.com/user-attachments/assets/12792664-4b11-4bfd-b09b-9cb6cef57624" />

<img width="761" height="240" alt="4343a78cc0a847cab7961db36eeede33" src="https://github.com/user-attachments/assets/1067fa15-80fb-4b2f-a541-0d476e02d7b6" />


## Configuration de Graylog:

1.Connectez-vous à votre serveur Graylog pour ouvrir le port 1514: __**sudo ufw allow 1514/udp**__

2.Créer un Input:

   * Ouvrez l'interface Web de Graylog et accédez à **Système > Entrées**.
   * Choisissez un type d'entrée  dans la liste déroulante, **Sélectionner l'entrée** et cliquez **Lancer une nouvelle entrée**.

<img width="563" height="127" alt="8157cdd894324ba396496d553dbcbab5" src="https://github.com/user-attachments/assets/50c57d72-0b24-4e3f-8c04-cb6f34f6b604" />


   * Renseigner les paramètres d'entrée dans la fenêtre de dialogue. Par exemple, pour créer une nouvelle entrée Syslog UDP :

     1.Sélectionnez votre noeud Graylog.

     2.Donnez un titre à votre entrée.

     3.Spécifiez l'adresse IP à laquelle l'entrée écoutera les connexions dans le champ **Bind address**. (soit l'IP de votre serveur Graylog soit 0.0.0.0 pour qu'elle soit accessible sur toutes les interfaces réseau de votre hôte Graylog).

     4.Spécifiez le numéro de port sur lequel l'entrée écoutera dans le **Port** champ. (port configuré dans OPNsense: 1514).

     5.Mettez 262144 dans le champ **Receive Buffer Size** pour correspondre à ce que nous avons configuré lors de l'installation du serveur.

<img width="507" height="503" alt="c98c1bddf49f456db2ecd070d00efab0" src="https://github.com/user-attachments/assets/5470c140-515d-4ffe-a9c4-9a6a35ffcf92" />

   * Cliquez **sur Launch Input** et vous verrez la nouvelle entrée sur la page **Input** peu de temps après. Cliquer sur **Set-up Input.**

   * Créer un Stream pour votre OPNsense:

<img width="670" height="417" alt="0070f5f8b40b48228ceb63d3b73bb6fc" src="https://github.com/user-attachments/assets/dd7f3bed-f541-4e6f-b261-3535cd5531f6" />

   * Donner un titre à votre stream.

<img width="507" height="503" alt="a4e40ce994474345aaace610b3c704e0" src="https://github.com/user-attachments/assets/9d12b2dd-cbc1-42d5-882c-87ad48e9567b" />

   * Créer un nouvel index comme recommandé. Entrer les éléments ci-dessous et laisser les autres paramètres par défaut puis cliquer sur **Create Index set**.

<img width="404" height="501" alt="9155090af30449e38bd5c943aef721c1" src="https://github.com/user-attachments/assets/7edab530-2bb4-45a4-945c-dce614fbe50e" />

   * Aller sur la page de création de votre Stream et sélectionner l'index nouvellement créé puis cliquer sur **Next**.

<img width="479" height="436" alt="bb4b2d6587b84f78a8faffb9ceca3fa0" src="https://github.com/user-attachments/assets/f3e6fd90-b539-45ac-9a07-00dab1803170" />

   * Cliquer sur **Start Input.**

<img width="506" height="232" alt="3c1b07a85f3143f08fc28e5eb53f8f17" src="https://github.com/user-attachments/assets/9384e22b-500a-4f4d-a7d6-eca3bc5f6eb2" />


<img width="512" height="396" alt="fbe3077beab448579684777a798dc89b" src="https://github.com/user-attachments/assets/4a4e532c-7a3c-4ae5-b5d8-2027242e3f79" />


   * Votre input devrait être à l'état **RUNNING**.

<img width="1051" height="433" alt="faf947b9428b4658935110afc7c0ae1f" src="https://github.com/user-attachments/assets/5d167583-38e8-4b53-9d19-6dd90307ba06" />


## Ajouter une régle de pare-feu dans votre OPNsense:

* Connectez-vous à OPNsense.

* Aller dans **Pare-feu**, Règle, sélectionner votre interface et ajouter une règle pour autoriser la connexion depuis la machine d'administration vers le serveur graylog sur le port 1514.

<img width="859" height="32" alt="004736d608a141a882c4dc8b738b421c" src="https://github.com/user-attachments/assets/a091f463-de86-455b-8306-d04bd577dcad" />

On peut à présent voir les premiers logs d'OPNsense remonter dans Graylog.

<img width="715" height="212" alt="c43694c510be40f480fc3c6ee99e8ffd" src="https://github.com/user-attachments/assets/55cb006a-2811-4b5f-a985-96eda4824242" />



