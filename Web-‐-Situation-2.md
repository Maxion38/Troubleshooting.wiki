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

* Allons alors voir la configuration des virtuals host en gardant en tête que l'accès à www n'est possible que si on ajoute `/index.html`.


## Erreur
### Problème de chemin d'accès
![Image2](https://github.com/user-attachments/assets/5dc0849e-34b3-4b1f-b856-95c998048586)
- L'erreur est qu'il manque un `/` pour le chemin de la page dans le virtual host du www. Ce qui explique pourquoi on pouvait y accèder en ajoutant `/index.html`

## Solution 
- ajouter le `/` au bon endroit
- tester avec `links http://www.woodytoys.lab`
- ah ça fonctionne pas il faut retravailler

# [Toutes les situations](https://github.com/Maxion38/Troubleshooting/wiki/Troubleshooting-WEB)
 