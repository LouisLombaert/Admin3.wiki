# 1.	Pré-requis

Afin de réaliser ce labo, nous devons faire quelques modification réseau sur notre sur notre infrastructure.  

* Commencez par vous rendre sur le vCenter : https://vcenter.ephec-ti.lab/
* Démarrer la console de la VM

![image](https://i.goopics.net/6m7x12.png)

* Une fois dans la console, modifiez les configuration (F2), puis changez le vlan par le 101.
![image](https://i.goopics.net/8ponue.png)
![image](https://i.goopics.net/72v9xn.png)
![image](https://i.goopics.net/ggy4g3.png)

* Dans le vCenter, modifiez les paramètres de la VM. Changez adaptateur réseaux afin d’avoir EsxStudents

![image](https://i.goopics.net/1oaxtd.png)
![image](https://i.goopics.net/pygllr.png)

* Tapez l’addresse ip de l’esx dans votre moteur de recherche. Logez-vous. Ensuite, rendez-vous dans ‘Networking’ (Mise en réseau). Cliquer sur ‘VM Network’, puis ‘edit settings’ et modifiez les paramètres comme suit (modifiez le VLAN ID par 103 et acceptez les 3 paramètres de sécurité):

![image](https://i.goopics.net/f5ecnx.png)
![image](https://i.goopics.net/oh2bno.png)
![image](https://i.goopics.net/day2u4.png)

* Modifiez également votre vSwitch afin d'accepter les trois paramètres de sécurités:

![image](https://i.goopics.net/fk1qd1.png)
![image](https://i.goopics.net/cpl467.png)

# 2. Installation d’un Domain Controller sur Windows Server

## Création de la VM

Créez une nouvelle machine virtuelle. Attribuez-lui 2 cœurs, 2Go de RAM, 60Go de disque et choisissez l’ISO disponible dans le datastore (SERVER_EVAL_x64FRE_en-us.iso). [lien pour créer une esx](https://github.com/LouisLombaert/Admin3/wiki/Rapport-labo-2).

![image](https://i.goopics.net/1bmtej.png)
![image](https://i.goopics.net/t9gavv.png)
![image](https://i.goopics.net/ualmyb.png)

* cliquez sur "finish"

## Installation

Lors de l’installation, choisissez la version standard de Windows Server avec l’option « Desktop Expérience » afin de bénéficier d’une interface graphique.

- ! Attention, afin de mettre sous tension, il faut activer la virtualisation au se invités sur l'ESX hôte 

![image](https://i.goopics.net/4lzj8b.png)
![image](https://i.goopics.net/wr3ama.png)

Il faut arrêter l'ESX afin de modifier ce paramètre, redémarrez-le un fois cette opération faite.

- Dans le vCenter, cliquez sur vôtre machine nouvellement créer, puis cliquer sur 'Instalation de VMware Tools'.

![image](https://i.goopics.net/srnrsu.png)

- Démarrez ensuite la machine virtuelle (DC-1.1). Lors de l'installation, choisissez la version standard avec "Desktop Experience"

![image](https://i.goopics.net/rflin7.png)

- Un fois l'installation terminée, nous pouvons commencer par changer le nom du serveur. Pour cela, il faut nous rendre dans "server manager" (au démarrage de la VM, nous y arrivons automatiquement).

- Dans "Local Server", cliquez sur "Computer name".

![image](https://i.goopics.net/q5rqhd.png)
![image](https://i.goopics.net/jet965.png)

- Changez ensuite le fuseau horaire

![image](https://i.goopics.net/wtprqp.png)

   Cliquer ensuite sur "change time zone"

![image](https://i.goopics.net/3cxcn8.png)

- Configurer une addresse ip statique 

![image](https://i.goopics.net/x8yy2e.png)
![image](https://i.goopics.net/riznxh.png)

Cliquer sur internet protocol v4, puis properties

![image](https://i.goopics.net/281pke.png)

- Configuration des roles

![image](https://i.goopics.net/yop13m.png)

Gardez les options par défaut

![image](https://i.goopics.net/h43214.png)
![image](https://i.goopics.net/2djklk.png)
![image](https://i.goopics.net/xfllt9.png)

Laissez le reste des options par défaut

- Promouvoir votre serveur en tant que domain controller 

![image](https://i.goopics.net/dsumtr.png)
![image](https://i.goopics.net/v11vei.png)
![image](https://i.goopics.net/3pima4.png)

Gardez les autres options par défaut, puis cliquez sur "install". Le server redémarera automatiquement après cette opération.

# 3. Gestion de l’AD avec la console ADUC

- Ouvrir la console “Active Directory Users and Computer", dans 'Tools'.

![image](https://i.goopics.net/z56ptx.png)

- Création des orginazational units (ou).

![image](https://i.goopics.net/85tpy9.png)

Créez trois OU nommées respectivement: utilisateurs, groupes, ordinateurs.

- Création d'un utilisateur

![image](https://i.goopics.net/68cmi5.png)
![image](https://i.goopics.net/6do1f5.png)

Entrez votre mot de passe, puis cliquez sur finish

- Création d'un groupe

![image](https://i.goopics.net/jpdsai.png)
![image](https://i.goopics.net/am11dp.png)

- Ajouter un utilisateur au groupe

![image](https://i.goopics.net/5sjfz5.png)
![image](https://i.goopics.net/5n4jyy.png)
![image](https://i.goopics.net/w2c7lf.png)

Cliquez sur OK, puis Apply, puis OK

## Ajout d'une VM

Ajoutez une machine virtuelle Windows (poste client) dans le même domaine que
votre AD. Configurez-lui le serveur AD comme serveur DNS.

Voir ci-dessus afin de savoir comment créer votre machine et adapter les configuration.

Vous devriez alors pouvoir le retrouver dans la console ADUC. Déplacez-le dans l’OU
“ordinateurs”.

Vérifiez que vous savez vous connecter sur ce poste client avec votre compte
d’administrateur de domaine : ce dernier est normalement administrateur sur toutes les
machines ajoutées au domaine.
