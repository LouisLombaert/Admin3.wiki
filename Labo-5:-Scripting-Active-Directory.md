# Script 1: Créer des comptes utilisateurs Active Directory

Ce premier script consiste à créer un utilisateur à partir d'un fichier CSV. Voici la structure de ce fichier: userName; firstName; lastName; password.
Vous pouvez exécuter ce script avec la commande:  `powershell <chemin_vers_script.ps1> <chemin_vers_csv.csv>`

    # Import the active directory module
    Import-Module ActiveDirecctory

    # Import the data from the csv file
    $usersData = Import-CSV -Path $args[0] -Delimiter ";" -Encoding UTF8


    foreach ($user in $usersData) {
        $username =  $user.userName
        $firstname =  $user.firstName
        $lastname =  $user.lastName
        $password =  $user.password

        if (Get-ADUser -F { SamAccountName -eq $username }){
            # if the user already exists

            Write-Warning "This user ($username) already exist !"
        }
        else{
            # if the user does not exist 

            New-ADUser `
                -Name "$firstname $lastname" `
                -GivenName $firstname `
                -Surname $lastname `
                -SamAccountName $username ` # security account manager account name
                -DisplayName "$lastname, $firstname" ` # Nécessaire ?
                -Enabled $True ` # specifies if the account is enabled (an enabled account needs a password)
                -Path "OU=utilisateurs,DC=L1-1,DC=lab" ` # specifies the path of the OU where the object is created 
                -AccountPassword (convertto-securestring $password -AsPlainText -Force) `
                -ChangePasswordAtLogon $false ` # specifies if the password must be changed during the logon
                -PasswordNeverExpires $True # specifies if the password can expires

            Write-output("User $username has been succesfully added.")
            
        }
    }


# Script 2: Désactiver automatiquement des comptes utilisateurs AD

Ce second script consiste à désactiver un utilisateur à partir d'un fichier CSV. Voici la structure de ce fichier: userName (une seule colonne)
Vous pouvez exécuter ce script avec la commande:  `powershell <chemin_vers_script.ps1> <chemin_vers_csv.csv>`

    # Import the active directory module
    Import-Module ActiveDirecctory

    # Import the data from the csv file
    $usersData = Import-CSV -Path $args[0] -Delimiter ";" -Encoding UTF8


    foreach ($user in $usersData) {
        $username =  $user.userName

        if (Get-ADUser -F { SamAccountName -eq $username } -SearchBase "OU=utilisateurs,DC=L1-1,DC=lab"){ #specifies the name and the AD path
            # if the user exist

            Disable-ADAcount -Identity $username
            Write-output("This user's account ($username) has been disabled.")
        }
        else{
            # if the user does not exist
            
            Write-Warning "User $username does not exist !"
            
        }
    }

# Script 3: Déloquer un compte utilisateur

Ce troisième script consiste à débloquer le compte d'un utilisateur à partir d'un fichier CSV. Voici la structure de ce fichier: userName (une seule colonne)
Vous pouvez exécuter ce script avec la commande:  `powershell <chemin_vers_script.ps1> <chemin_vers_csv.csv>`

    # Import the active directory module
    Import-Module ActiveDirecctory

    # Import the data from the csv file
    $usersData = Import-CSV -Path $args[0] -Delimiter ";" -Encoding UTF8


    foreach ($user in $usersData) {
        $username =  $user.userName

        if (Get-ADUser -F { SamAccountName -eq $username } -SearchBase "OU=utilisateurs,DC=L1-1,DC=lab"){ #specifies the name and the AD path
            # if the user exists

            Unlock-ADAcount -Identity $username
            Write-output("This user's account ($username) has been unlocked.")
        }
        else{
            # if the user does not exist
            
            Write-Warning "User $username does not exist !"
            
        }
    }


# Script 4: Modifier automatiquement des informations sur des comptes utilisateur

Ce dernier script consiste à modifier les données d'un utilisateur à partir d'un fichier CSV. Voici la structure de ce fichier: userName; newFirstName; newLastName; newLastName.
Vous pouvez exécuter ce script avec la commande:  `powershell <chemin_vers_script.ps1> <chemin_vers_csv.csv>`

    # Import the active directory module
    Import-Module ActiveDirecctory

    # Import the data from the csv file
    $usersData = Import-CSV -Path $args[0] -Delimiter ";" -Encoding UTF8



    foreach ($user in $usersData) {
        $username =  $user.userName
        $newfirstname =  $user.newFirstName
        $newlastname =  $user.newLastName
        $newusername =  $user.newUserName

        if (Get-ADUser -F { SamAccountName -eq $username }  -SearchBase "OU=utilisateurs,DC=L1-1,DC=lab"){
            # if the user already exists

            Set-ADAcount -Identity $username -SAMAccountName $newusername -GivenName $newfirstname -Surname $newlastname
            Write-output("This user ($username) has been updated.")
        }
        else{
            # if the user does not exist 
            
            Write-Warning "User $username does not exist !"
            
        }
    }

# Sources

https://learn.microsoft.com/en-us/powershell/module/activedirectory/new-aduser?view=windowsserver2022-ps

https://learn.microsoft.com/fr-fr/powershell/module/microsoft.powershell.core/about/about_scripts?view=powershell-7.3

https://serverfault.com/questions/581383/new-aduser-path-syntax

https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-aduser?view=windowsserver2022-ps

https://learn.microsoft.com/en-us/powershell/module/activedirectory/disable-adaccount?view=windowsserver2022-ps

https://learn.microsoft.com/en-us/powershell/module/activedirectory/unlock-adaccount?view=windowsserver2022-ps

https://learn.microsoft.com/en-us/powershell/module/activedirectory/set-aduser?view=windowsserver2022-ps


