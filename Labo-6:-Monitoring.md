# SNMP

SNMP (Simple Network Management Protocol) est un protocole de couche applicatif. Il sert à la gestion et l'analyse des éléments réseaux.

## Instrallez SNMP

- Dans votre machine linux, vous pouvez installer SNMP grâce à la commande suivante: `sudo apt install snmpd`

## Récuperer les informations sur l'hôte

- snmpget -> permet de récuperer les informations d'un hôte OID (Object identifier). Un OID est une adresse unique qui identifie un périphérique.
- snmpwalk -> Récupère toutes les variables de la sous-arborescence sous l'OID donné sont interrogées et leurs valeurs présentées à l'utilisateur.

Afin de récupérer tout les OIDs afin de récupérer tous les OIDs présent dans la sous-arborescence.
Commençons par exécuter la commande suivante:

     snmpwalk -v 2c -c public 10.0.0.201 //les options -v et -2c servent respectivement à définir la version d'SNMP et le Community string

On remarque que cette commande retourne des informations pour touts les OIDs sous-jacents, ce qui n'est pas bon. Il faudrait idéalement retrouver les informations d'une OID précise. Cette OID existe et se nomme sysDescr. 

![image](https://i.goopics.net/xpqf6q.png)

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

Docker est maintenant installer sur notre machine !

Afin de réaliser de réaliser ce labo, il sera aussi nécessaire d'utiliser docker-compose. Voici comment l'installer:

Télecharger Docker Compose

     sudo curl -L "https://github.com/docker/compose/releases/download/1.26.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

Changer les autorisations pour que la commande docker-compose soit exécutable

     sudo chmod +x /usr/local/bin/docker-compose

Vous pouvez vérifier que l'installation c'est bien déroulée grâce à la commande:

     docker-compose --version

### Installation de LibreNMS

Télécharger et dézipper le fichier

    mkdir librenms //création du dossier librenms
    cd librenms //s'y déplacer
    sudo wget https://github.com/librenms/docker/archive/refs/heads/master.zip // télécharger le fichier .zip
    sudo unzip master.zip //le dézipper
    cd docker-master/examples/compose 

Définissez un nouveau mot de passe MySQL dans le fichier .env (dans le bon fichier)

    nano .env 

Lancer le Docker-compose

    docker-compose up -d


Entrez ensuite l'adresse de notre serveur dans la barre de recherche


# Approfondissement

## OID et MIB



## Authentification et community



## Les apports de SNMPv3


## SNMP Traps



