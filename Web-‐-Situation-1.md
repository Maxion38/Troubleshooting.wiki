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
- sur le lien vers le serveur www
![Image1](https://github.com/user-attachments/assets/3f71537b-a191-4463-92c1-b77841d0ce9a)
- avec wireshark on peut confirmer que la requête pour blog.woodytoys.lab renvois la page www
- mais je ne trouves pas d'autres pistes avec wireshark

### logs
- aucune erreur détectée dans `var/log/apache2` (www ou blog ou error.log)

### apache2ctl -S
![image](https://github.com/user-attachments/assets/8af951e4-755a-4fde-80ab-9c8df4f870da)
- les 2 virtuals hosts sont bien présents
- mais si on observe bien on peut voir le potentiel problème

## Erreur
### Un des 2 host sur le port 8000
- On peut voir qu'un des 2 virtuals host (blog) est configuré pour écouter sur le port 8000 au lieu de 80. Cela signifie qu'on devrait toujours préciser :8000 si on veut accèder au blog. De base le port 80 est utilisé quand on tape une adresse à atteindre.

## Solution 
- Editer le fichier `/etc/apache2/sites-enabled/blog-woodytoys-lab.conf` et modifier :8000 en :80
- Tester `links http://blog.woodytoys.lab`
![image](https://github.com/user-attachments/assets/bfc32919-9a8a-4e2e-b44f-75796d1af83b)
- ça fonctionne 

# [Suivant: situation 2](https://github.com/Maxion38/Troubleshooting/wiki/Web-%E2%80%90-Situation-2)
 