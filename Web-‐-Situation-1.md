## Identification du problème
### Sur un host : 
ping `www.google.com` -> good <br>
ping `www.woodytoys.lab` -> good <br>
* Coté connexion et dns, tout va bien. 

links `http://www.woodytoys.lab` -> WWW Bienvenue<br>
links `http://blog.woodytoys.lab` -> WWW Bienvenue<br>

* problème : quand on essaie de contacter le blog, on reçoit : WWW Bienvenue. Donc la page www au lieu de celle blog.


## Collecte des symptômes
Liste des outils potentiellements utiles : Wireshark, ping, links, logs, affichage de fichiers systèmes. <br>

### wireshark 
![image](https://github.com/user-attachments/assets/2fc3ab70-7cbe-4ac1-ace7-4b08d71e447e)

![image](https://github.com/user-attachments/assets/1ffab6ba-5bc3-462b-a32b-776ca657d094)
- avec wireshark on peut confirmer que la requête pour blog.woodytoys.lab renvois la page www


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
 