## Identification du problème
### Sur un host : 
ping www.google.com -> good <br>
ping www.woodytoys.lab -> good <br>
* Coté connexion et dns, tout va bien. 

## Collecte des symptômes
Liste des outils potentiellements utiles : Wireshark, ping, links, logs, affichage de fichiers systèmes. <br>

### links
- sur un host : links http://www.woodytoys.lab/www/index.html
- error loading http://www.woodytoys.lab/www/index.html : Connexion refused

### wireshark
- sur le liens du résolver
![Image6](https://github.com/user-attachments/assets/23a721cf-facc-4d56-8575-e8563a26d610)
- on peut voir un "refused" de A www.woodytoys.lab ce qui veut peut être dire qu'on a un problème de configuration au niveau du résolveur qui refuse ce genre de requête donc il faut aller voir dans les fichier de configuration du résolveur

### logs
- du résolveur
![Image8](https://github.com/user-attachments/assets/a6b6bbe1-7729-44f3-9077-146f0d014d5e)
- bingo on peut voir "... denied (allow-query did not match)" donc il faut aller check notre allow-query ou allow-recursion dans le fichier config du résolveur

## Erreur
### Mauvais réseau dans allow-recursion 
- L'erreur se trouve dans le named.conf du résolveur
- Le allow-recursion n'acceptais pas la récursions pour notre réseau 192.168.0.0 mais pour 192.168.1.0 
![Image9](https://github.com/user-attachments/assets/a30a961d-3ad2-40c3-a28e-952fe82a4982)
## Solution 
- Remplacer 192.168.1.0 par 192.168.0.0 au bon endroit
- Tester la résolution dns avec dig et enfin la connectivité au réseau avec ping www.woodytoys.lab 
![Image11](https://github.com/user-attachments/assets/c239fadd-48df-420b-b9ba-50d9a29e8b13)
![Image10](https://github.com/user-attachments/assets/9d08211d-3b73-4ab5-b32e-2f30c0c0ff07)

# [Suivant: situation 2](https://github.com/Maxion38/Troubleshooting/wiki/Situation-2-%E2%80%90-2024)
 