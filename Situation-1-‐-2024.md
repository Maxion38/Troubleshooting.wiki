## Identification du problème
### Sur un host : 
- ping www.google.com -> fail <br>
- ping 8.8.8.8 -> good <br>
- ping soa.woodytoys.lab -> fail 
- ping 192.168.0.3 -> good <br>
Etant donné que les ping sur l'ip passent mais que ceux sur les noms de domaines ne passent pas, je suspecte un problème de résolution DNS.
## Collecte des symptômes
Quels outils d'investigation sont intéressants dans cette situation ? Pour chacun d'eux : 

## Nommez-le
Indiquez sur quelle machine (ou lien) vous l'utilisez, et avec quels paramètres 
Donnez un screenshot de l'output obtenu 
Indiquez ce que vous déduisez de cet output
Liste des outils : Wireshark, ping, traceroute, ip a, dig/nslookup, netstat, affichage de fichiers systèmes, affichage de logs, nmap, ... 

## Description du problème 
Où se trouve l'erreur?   
Quel est le lien entre les symptômes et cette erreur? 
Proposition de solution 
Que faire pour régler le problème? 
Comment valider que le problème est effectivement résolu? Donnez les commandes à utiliser et prouver que le bug est résolu en montrant l'output obtenu. 