
Ce labo consiste en la création d’un LUN iSCSI ainsi qu’en la liaison de celui-ci aux ESX préalablement créé (lors du labo 2).

# Désactiver HA et DRS 
Pour commencer, il faut désactiver les fonctionnalités HA et DRS de notre cluster. Pour faire cela il faut se rendre sur le vCenter, puis cliquer sur notre cluster, puis il faut cliquer sur configurer.
![image](https://i.goopics.net/sw3vpk.png)

Un fois dans l’onglet « vSphere DRS », cliquer sur modifier, puis désactiver le vSphere DRS.

![image](https://i.goopics.net/l2e0t7.png)
 
Rendez-vous ensuite dans Disponibilité vSphere. 

![image](https://i.goopics.net/z0bvit.png)
 
Désactiver vSphere HA

![image](https://i.goopics.net/205jnt.png)
 
# Création du LUN iSCSI

## Connection à TrueNAS
Rendez-vous ensuite sur l’interface TrueNas : 	https://truenas.ephec-ti.labo/ 
Créer un volume. 
Allez dans storage -> pool

![image](https://i.goopics.net/4vboet.png) 
 
Sur SAN Students -> cliquez sur add Zvol

![image](https://i.goopics.net/thtrpo.png) 
 
- Nom : datastore-1.1
- Taille : 250GiB

![image](https://i.goopics.net/7oo1ep.png) 	 

## Paramètres d’authentification CHAP
Rendez-vous dans sharing, puis Block Shares (iSCSI), puis Authorized Access

![image](https://i.goopics.net/do3o6z.png) 
 
Cliquez sur ADD, remplissez tous les champs comme suit (excepter les champs Peer User)

![image](https://i.goopics.net/p758dk.png) 
 

Liez vos paramètre d’authentification avec les objets commun aux autres groupes

Rendez-vous ensuite dans l’onglet Targets (toujours dans Block Shares (iSCSI)) 

![image](https://i.goopics.net/gdrk7c.png)
  
Cliquez sur ADD, puis entrez les information comme suit, avec le groupe précédemment créé.

![image](https://i.goopics.net/hawj67.png)
 
Cliquez sur SUBMIT

## Ajoutez le Volume à partager
Rendez-vous ensuite dans Extents (toujours dans Block Shares (iSCSI))
![image](https://i.goopics.net/snlqj1.png)
 
Cliquez sur ADD, paramétrer comme suit (avec le device précédemment créé)

![image](https://i.goopics.net/3um2aa.png)
 
Cliquer sur Submit

Liez ce volume au point d’entrée et paramètres d’authentification via votre target
Rendez-vous ensuite dans Associated Targets

![image](https://i.goopics.net/77ot55.png)
 
Cliquez sur ADD, remplissez les champs comme suit, avec le target que nous avons créé et notre extent. Puis cliquez sur submit.

![image](https://i.goopics.net/umkpih.png)
 

# Configurez vos hôtes
Après cela, vous pouvez revenir sur le vCenter (https://vcenter.ephec-ti.lab) .
Sélectionnez votre cluster, puis l’hôte à configurer.
Cliquez sur configurer, puis sur stockage, puis sur adaptateur de stockage.

![image](https://i.goopics.net/kv1ups.png)
 
Cliquez sur ajouter un adaptateur logiciel.
Ajoutez un adaptateur ISCSI

Cliquez sur ACTIONS en bas à côté de authentification, puis cliquez sur modifier

![image](https://i.goopics.net/ggfez2.png)

![image](https://i.goopics.net/8fslu5.png)
 
Rendez-vous ensuite dans l’onglet Découvert dynamique, cliquez sur Ajouter et taper le fqdn du serveur truenas

![image](https://i.goopics.net/bdfsq3.png)
 

## Créer les datastores
Toujours sur votre hôte, dans action, cliquez sur stockage -> nouvelles banque de données

![image](https://i.goopics.net/ws2ngj.png)

Sélectionnez le type VMFS

![image](https://i.goopics.net/6e1jiq.png)
 
Puis sélectionnez le bon disque (le vôtre), puis gardez les autres options par défaut.

## Configuration de vMotion (pour tous les hôtes)
Pour chaque hôtes, cliquez sur Adaptateurs VMkernel

![image](https://i.goopics.net/50b9ef.png)
 

Cliquez ensuite sur modifier

![image](https://i.goopics.net/2tyrpq.png)
Cochez vMotion 

![image](https://i.goopics.net/g3im4e.png) 

Cliquez ensuite sur OK
# Validation 
Créez une nouvelle machine virtuelle sur un des hôtes
Cliquez sur actions -> nouvelles machine virtuelle
Dans « sélectionner l’espace de stockage », il faut choisir le datastore que nous avons précédemment créé.
Installez ensuite CentOS8 sur la machine 
Dans l’onglet VM sur votre hôte, faites un clic droit sur la VM que vous venez de créer et cliquer sur ‘migrer’

![image](https://i.goopics.net/rgcskv.png) 
 

Cliquez sur ‘modifier uniquement la ressource de calcul

![image](https://i.goopics.net/kkxl8h.png)

Sélectionnez ensuite l’hôte vers lequel vous voulez migrer la VM
Gardez les autres options par défaut 

# Bibliographie :
