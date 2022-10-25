
# 1ère étape : installer un vpn openvpn :
Afin de réaliser ce labo, nous devons installer un VPN OpenVPN (pour se connecter au Vcenter). Nous avons pour cela besoins du fichier de configuration (.ovpn).
* Aller sur le site OpenVPN : https://openvpn.net/community-downloads/
* Installer la bonne version. 

![](https://i.goopics.net/hv4jme.png)
 
Une fois l’installation achevée, il faut déplacer le fichier de configuration dans C:/Program Files/OpenVPN/config. Dès que cette opération terminée, le VPN est fonctionnel et nous pouvons accéder au Vcenter.
# Se connecter au Vcenter :
Afin d’aller sur le site du Vcenter, nous devons d’abord activer le vpn. Pour cela, il faut faire un clic droit sur OpenVpn GUI -> connecter -> entrer le bon login et le bon mot de passe.

![](https://i.goopics.net/qryqan.png)
 
Après, aller sur le vcenter -> se connecter avec le même login et mot de passe que pour le vpn.
# Créer les ESXs :
Maintenant que nous avons accès au Vcenter, nous allons pouvoir créer les deux ESXs.
Pour cela, il faut faire un Clic droit sur ‘Infra-Stu’, puis sur nouvelle machine virtuelle -> nommer l’ESX, utiliser le nommage suivant : ESX-(classe).(groupe)-(num de l’esx) -> dossier Students -> cluster Infra-Stu Datastore : VsanStore

![](https://i.goopics.net/78os9w.png)
![](https://i.goopics.net/hatdcf.png)
 
Il faut faire cette opération une deuxième fois pour la deuxième esx. 
Ensuite, nous pouvons modifier les infos de cette VM, pour ce faire il fait la démarrer, puis lancer la console (lancer Remote console).

![](https://i.goopics.net/0mfenr.png)
 
Une fois dans cette console, on peut configurer Ipv4. Pour cela: Ipv4 configuration -> mettre la bonne adresse ip, le bon masque ainsi que la passerelle par défaut.
# Créer le cluster :
Pour créer un nouveau cluster -> clique droit (sur DC-Stu)-> nouveau cluster -> changer nom cluster-(classe).(groupe). Il faut aussi activer DRS et HA ! On peut aussi rajouter les hôtes (par leurs adresses ips lors de la création). 

![](https://i.goopics.net/8yxddk.png)
 


