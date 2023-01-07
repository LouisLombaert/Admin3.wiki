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

![image](https://irp.nain-t.net/lib/exe/fetch.php/215snmp:mib.png?w=250&tok=2cf431)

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



