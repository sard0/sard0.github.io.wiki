# MGGRAPH
## AzureAD vs MgGraph

Depuis l'arrêt du support du module AzureAD, il faut désormais utiliser Graph.\
Pour se connecter à Graph : `Connect-MgGraph -Scopes "User.ReadWrite.all", "Group.Read.All"` \
Les "scopes" précisent les autorisations à attribuer à l'utilisateur qui lance la commande de connexion.

**Remarques :**\
J'ai pu rencontrer une grosse différence entre les résultats des commandes "Get-AzureADUser" et "Get-MgUser".
Si l'on prend l'exemple avec des mêmes champs pour les deux commandes, voici les commandes et leurs résultats
* Get-AzureADUser\
`get-azureADUser -all $true | ? UserPrincipalName -eq "toto.titi@formind.ma" | select *`
![image](https://github.com/user-attachments/assets/e9648303-3883-4d73-9d24-b3e25b3e78d2)

* Get-MgUser\
`get-Mguser -All | ? UserPrincipalName -eq "toto.titi@formind.ma" | select *`
![image](https://github.com/user-attachments/assets/b247ded5-871b-43b2-b07e-2da5246ac303)  
Il est recommandé d'utiliser le paramètre _-UserId_ suivi de l'adresse mail (UserPrincipalName) pour afficher les paramètres d'un utilisateur\
`get-Mguser -UserId "toto.titi@formind.ma" | select *`

On peut constater, sur une partie des résultats, que le champ _AccountEnabled_, est :\
* True pour AzureADUser
* "vide" pour MgUser
Cependant, la valeur n'est pas "vide". Pour l'afficher, il faut donc ajouter le paramètre "Property" à la commande\
`get-Mguser -UserId "toto.titi@formind.ma" -Property AccountEnabled | select *`

Pour plus de détails : [Adding support for selecting ALL properties using '*' wildcard in Mg Graph commands 'property' parameter](https://doitpshway.com/adding-support-for-selecting-all-properties-using-wildcard-in-mg-graph-commands-property-parameter)