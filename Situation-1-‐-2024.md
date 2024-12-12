## Identification du problème
### Sur un host : 
ping www.google.com -> fail <br>
ping 8.8.8.8 -> good <br>
ping soa.woodytoys.lab -> fail <br>
ping 192.168.0.3 -> good <br>
fail -> Temporary failure in name résolution <br>
* Etant donné que les ping sur l'ip passent mais que ceux sur les noms de domaines ne passent pas et au vu du message d'erreur, je suspecte un problème de résolution DNS donc soit au niveau du soa ou du resolver ou autre.
## Collecte des symptômes
### dig
- sur un host : dig www.woodytoys.lab <br>
-> on ne reçoit pas d'ip dans answer section 

## Nommez-le
Indiquez sur quelle machine (ou lien) vous l'utilisez, et avec quels paramètres 
Donnez un screenshot de l'output obtenu 
Indiquez ce que vous déduisez de cet output
Liste des outils potentiellements utiles : Wireshark, ping, dig/nslookup, affichage de fichiers systèmes.

## Description du problème 
Où se trouve l'erreur?   
Quel est le lien entre les symptômes et cette erreur? 
Proposition de solution 
Que faire pour régler le problème? 
Comment valider que le problème est effectivement résolu? Donnez les commandes à utiliser et prouver que le bug est résolu en montrant l'output obtenu. 