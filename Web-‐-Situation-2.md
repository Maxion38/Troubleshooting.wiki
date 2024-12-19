## Identification du problème
### Sur un host : 
`links http://www.woodytoys.lab` -> 404 not found : The requested URL was not found on this server<br>
`links http://www.woodytoys.lab/index.html` -> www - Bienvenue<br> 
`links http://blog.woodytoys.lab` -> blog - Bienvenue<br>

* on a donc le problème que `www.woodytoys.lab` n'est pas accèsible sans préciser `/index.html`

## Collecte des symptômes
Liste des outils potentiellements utiles : Wireshark, ping, links, logs, apache2ctl -S, affichage de fichiers systèmes. <br>

### wireshark 
![image](https://github.com/user-attachments/assets/b026677d-057e-4156-98b5-f605c66758be)
- sur wireshark on peut juste voir que effectivement pour `www.woodytoys.lab` le serveur renvois un "not found" mais je n'ai pas trouvé d'infos supplémentaires

### logs
![image](https://github.com/user-attachments/assets/7c5d923e-bea4-46ce-9291-e4f5d4205618)
- dans les logs on peut bien voir les accès mais il n'y a pas d'erreurs dans les fichiers error.log

### apache2ctl -S
![image](https://github.com/user-attachments/assets/92394664-faf9-4ffd-a561-c6a32335e977)
- ici ça deviens intéressant : on peut voir qu'il n'y a qu'un virtual host sur le port :80 avec des entrées pour blog et www. Or il devrait y avoir un virtual host pour www et un pour blog. 

* Avec toutes ces informations on peut déduire qu'il y a un problème spécifique au www et dans ce qui touche au lien pour accèder au site, le site lui marche. On va donc checker la config du virtual host du www. 

## Erreur
### Directive problèmatique
![Image1r](https://github.com/user-attachments/assets/ae0cb022-bc95-42ce-8531-571238ff600c)
- Dans la config du virtual host www, on peut voir la directive `DirectoryIndex home.html` c'est cette directive qui pose problème voici ce qu'elle fait : elle définit le fichier qui sera automatiquement servi lorsqu'un client accède à un répertoire sans spécifier de fichier. Donc dans notre cas, si le client ne spécifie pas de fichier, le serveur va essaier de fournir home.html (qui n'existe peut-être pas d'ailleurs, d'où l'erreur)

## Solution 
- supprimer la directive `DirectoryIndex home.html`
- tester avec `links http://www.woodytoys.lab` <br>
![image](https://github.com/user-attachments/assets/65dc9b30-4d5a-4274-98d2-081343771151)
![image](https://github.com/user-attachments/assets/74c2ec4f-2768-443c-b49e-20fd170cd8c7)
- ça fonctionne 

# [Toutes les situations](https://github.com/Maxion38/Troubleshooting/wiki/Troubleshooting-WEB)
 