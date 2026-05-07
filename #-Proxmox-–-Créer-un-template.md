Un template consiste à créer un instantané d'un système configuré d'une façon précise et à partir duquel il est possible de déployer de nouvelles machines.

Notre template va se baser sur une vm créée et configurée au préalable selon nos besoins.

* Sous proxmox, il suffit de sélectionner, par le biais d'un clic-droit sur la vm que nous souhaitons convertir en template, l'option _**Convert to template**_.

Il est important de noter qu'une fois l'opération lancée, la vm en question sera convertie en template et ne sera donc plus utilisable sous la forme de vm.

<img width="117" height="163" alt="9bbaaf89b8944d6e95f0e30c41759e02" src="https://github.com/user-attachments/assets/8eec37b7-0323-4e33-90c9-7dd76502e37d" />



* Sélectionner _**Yes**_ pour confirmer la conversion.

<img width="391" height="191" alt="0d65a72e49314c89a617a5a931ba8818" src="https://github.com/user-attachments/assets/a62d6b32-22c9-4325-99ea-aabff93c34c7" />


* Une fois la conversion terminée, la machine voit son type modifié. Elle devient un template identifiable par l'icone suivant:

<img width="547" height="185" alt="999ad6049ae84e09a749ff56912f6353" src="https://github.com/user-attachments/assets/29a800a6-f2ef-4594-9309-4cd906c98b50" />


* A présent, le template peut-être utilisé pour déployer rapidement de nouvelles vms préconfigurées. Faites un clic-droit sur le template pour créer une nouvelle vm.

<img width="547" height="124" alt="46f037598d8d453c9917e449516840dd" src="https://github.com/user-attachments/assets/1a5933e3-720d-4863-b454-c2374b0edc29" />

