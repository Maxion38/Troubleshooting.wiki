## Identification du problème
### Sur un host : 
ping www.google.com -> good <br>
ping www.woodytoys.lab -> good <br>
* Coté connexion et dns, tout va bien. 
<br>
links http://www.woodytoys.lab -> ça marche on reçoit : WWW Bienvenue<br>
links http://blog.woodytoys.lab -> problème <br>

* problème : quand on essaie de contacer le blog, on reçoit : WWW Bienvenue. Donc la page www au lieu de celle blog.


## Collecte des symptômes
Liste des outils potentiellements utiles : Wireshark, ping, links, logs, affichage de fichiers systèmes. <br>


#screens
![image](https://github.com/user-attachments/assets/204620ea-d4d7-45c5-bf9d-4bd723167d5b)


### links
- sur un host : links http://www.woodytoys.lab/www/index.html
- error : The requested URL was not found on this server.
> ce qui sugère que les fichiers du sites ne sont pas aux bons emplacements ou pas présents 
- links http://www.woodytoys.lab/index.html
- WWW Bienvenue 
- Ce qui est bizzare et qui veut peut être dire qu'il n'y a pas les dossiers www et blog

### wireshark
- sur le liens du 

### logs
- aucunes erreurs détectées dans var/log/apache2 (www ou blog ou error.log)

### apache2ctl -S
![image](https://github.com/user-attachments/assets/8af951e4-755a-4fde-80ab-9c8df4f870da)
- les 2 virtuals hosts sont bien présents.

## Erreur
### Dire l'erreur
- L'erreur se trouve dans

## Solution 

# [Suivant: situation 2](https://github.com/Maxion38/Troubleshooting/wiki/Web-%E2%80%90-Situation-2)
 