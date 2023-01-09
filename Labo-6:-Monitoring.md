# SNMP

SNMP (Simple Network Management Protocol) est un protocole de couche applicatif. Il sert à la gestion et l'analyse des éléments réseaux.

## Instrallez SNMP

- Dans votre machine linux, vous pouvez installer SNMP grâce à la commande suivante: `sudo apt install snmpd`

## Récuperer les informations sur l'hôte

- snmpget -> permet de récuperer les informations d'un hôte OID (Object identifier). Un OID est une adresse unique qui identifie une ressource (voir ci-dessous).
- snmpwalk -> Récupère toutes les variables de la sous-arborescence sous l'OID donné sont interrogées et leurs valeurs présentées à l'utilisateur.

Afin de récupérer tout les OIDs afin de récupérer tous les OIDs présent dans la sous-arborescence.
Commençons par exécuter la commande suivante:

     snmpwalk -v 2c -c public 10.0.0.201 //les options -v et -2c servent respectivement à définir la version d'SNMP et le Community string

On remarque que cette commande retourne des informations pour touts les OIDs sous-jacents, ce qui n'est pas bon. Il faudrait idéalement retrouver les informations d'une OID précise. Cette OID existe et se nomme sysDescr. 

![image](https://i.goopics.net/gbqw7d.png)

source: https://sitelec.org/cours/caleca/snmp/la_mib.htm

En remontant chaque index dans la hiérarchie jusqu'à sysDescr, on obtient l'OID: .1.3.6.1.2.1.1.1. 

Il nous suffit donc d'exécuter cette commande:

     snmpwalk -v 2c -c public 10.0.0.201 .1.3.6.1.2.1.1.1 //afin de cibler la bonne OD

Voici ce qu'elle nous retourne:

![image](https://i.goopics.net/9jmldn.png)

# LibreNMS

LibreNMS est un logiciel de supervision open source. 

## Instalation
Il existe plusieurs méthodes pour installer LibreNMS sur notre machine. Nous avons choisi de l'installer à l'aide de Docker. C'est la méthode qui nous semblait la plus simple. 

### Installation de Docker
Nous devons donc commencer par l'installation de Docker. 

Si d'anciennes versions de Docker sont installer, il est nécessaire de les désinstaller avec la commande suivante:

     sudo apt-get remove docker docker-engine docker.io containerd runc

Installez les dépendances

     sudo apt-get update  // mettre à jour les packages

     sudo apt upgrade   // mise à jour

     sudo apt-get install  curl apt-transport-https ca-certificates software-properties-common


Ajouter la clé GPG 

     sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

Ajouter le dépôt 

     sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"

Mettre ensuite à jour les informations du dépot

     sudo apt update

Installer ensuite Docker

     sudo apt install docker-ce

Vérifier le statut

     sudo systemctl status docker

Docker est maintenant installé sur notre machine !

Afin de réaliser de réaliser ce labo, il sera aussi nécessaire d'utiliser docker-compose. Voici comment l'installer:

Télécharger Docker Compose

     sudo curl -L "https://github.com/docker/compose/releases/download/1.26.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

Changer les autorisations pour que la commande docker-compose soit exécutable

     sudo chmod +x /usr/local/bin/docker-compose

Vous pouvez vérifier que l'installation c'est bien déroulée grâce à la commande:

     docker-compose --version

### Installation de LibreNMS

Télécharger et dézippez le fichier

    mkdir librenms //création du dossier librenms
    cd librenms //s'y déplacer
    sudo wget https://github.com/librenms/docker/archive/refs/heads/master.zip // téléchargez le fichier .zip
    sudo unzip master.zip //le dézipper
    cd docker-master/examples/compose 

Définisser un nouveau mot de passe MySQL dans le fichier .env (dans le bon fichier)

    nano .env 

Lancer le Docker-compose

    docker-compose up -d


Entrer ensuite l'adresse de notre serveur dans la barre de recherche

- Commencer par vous créer un compte avec un username, mot de passe et adresse email

- Ajouter l'addresse ip du périphérique à gérer

- Ajouter et paramétrer ensuite une alerte pour ce même périphérique 


# Approfondissement

## OID et MIB

Un OID (Object Identifier) identifie de manière unique une ressource (un "morceau d'information"). Il se présente comme une suite de chiffre (par exemple: .1.3.6.1.2.1.1.1). La longueur de cette suit est variable. Cette suit est alloué de manière hiérarchique. Ainsi, l'unicité est garantie. Une OID peut être composé d'une valeur scalaire ou d'un tableau de valeurs.

Une MIB (Management Information Base) représente une collection d'OIDs qui sont apparentés. Cette collection est normalisé et permet la lecture et l'écriture sur de éléments distant. Comme précisé ci-dessus, les OIDs sont organisé de manière hiérarchique dans une MIB. Chaque agent SNMP possède sa MIB. 

![image](https://i.goopics.net/vwrsfb.png)

source: https://www.dpstele.com/snmp/what-does-oid-network-elements.php

## Authentification et community

Pour SNMPv1 et SNMPv2, la seule méthode d'authentification existante est la community (voir ci-après), ce qui pose un gros problème de sécurité (pas de chiffrage, ...). SMPv3 a voulu corriger cette faille (voir apport de SNMPv3).

Une community contient les informations d'identification de l'utilisateur (soit un ID, soit un mot de passe). Elle permet l'accès aux statistiques stockés dans un périphérique (router, ...). Voici les 3 types de commities:

- **Lecture seule**: extraire des données en lecture d'un appareil distant
- **lecture-écriture**: extraire des données en lecture et modifier les données d'un appareil distant
- **Interruption SNMP**: envoyé lorsqu'un périphérique créé une interruption SNMP

## Les apports de SNMPv3

L'objectif principal de cette nouvelle de cette nouvelle version est de corrigé les failles de sécurité de deux versions précédentes. Elle est basée sur deux concepts: 

- USM (User-based Security Model): Afin d'éviter les attaques, l'authentification (du côté de l'utilisateur), permet d'éviter la corruption des paquets en cours de transmission. Elle oblige également l'expéditeur de valider son mot de passe. Le chiffrement empêche la lecture des informations transmises. Enfin, l’estampillage du temps empêche la duplication d'un paquet. 

- VACM (View- based Access Control Model): Celui-ci permet de contrôler l'accès en lecture et en écriture aux MIB.


 
## SNMP Traps

Les traps SNMP sont les messages envoyés par l'agent SNMP vers le manager quand un problème doit être signalé. Il s'agit du type de messages SNMP le plus fréquent. Contrairement aux autres messages, les traps SNMP sont directement envoyé par l'agent sans être initiés par le manager. 

![image](https://i.goopics.net/vasht6.png)

source: https://www.noction.com/blog/snmp-traps-expliques

Voici les deux méthodes d'envoi de traps SNMP:

- Utilisation des “granular traps”. Ceux-ci possèdent chacun un OID, ce qui permet de les identifier. Les informations sur l'alerte peuvent donc être retrouvé dans le MIB grâce à cet OID.

- Incorporer les données d’alerte dans les traps. Toutes les informations sont contenues dans le trap, sous le format "clé:valeur" (comme du JSON, par exemple).


# Sources

https://www.manageengine.com/fr/network-monitoring/what-is-snmp.html

https://rdr-it.com/ubuntu-installer-configurer-service-snmp/

https://www.dpstele.com/snmp/what-does-oid-network-elements.php

https://linux.die.net/man/1/snmpcmd

https://fr.wikipedia.org/wiki/Simple_Network_Management_Protocol

https://www.paessler.com/fr/it-explained/snmp

https://www.frameip.com/snmp/

https://irp.nain-t.net/doku.php/215snmp:40_les_mibs

https://docs.librenms.org/Installation/Install-LibreNMS/#closing

https://www.hostinger.fr/tutoriels/installer-docker-sur-ubuntu

https://www.digitalocean.com/community/tutorials/how-to-install-docker-compose-on-ubuntu-20-04-quickstart-fr

https://nsrc.org/workshops/2017/afnog-nmf/presentations/snmp-nm-fr-2017.pdf

https://www.dnsstuff.com/snmp-community-string#:~:text=Started%20SNMP%20Monitoring-,What%20Is%20an%20SNMP%20Community%20String%3F,delivered%20alongside%20a%20GET%20request.

https://www.frameip.com/snmp/



