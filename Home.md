## Collecte des symptômes
Quels outils sont intéressants dans cette situation ? Pour chacun d'eux : 

Nommez-le
Indiquez sur quelle machine (ou lien) vous l'utilisez, et avec quels paramètres 
Donnez un screenshot de l'output obtenu 
Indiquez ce que vous déduisez de cet output
Liste des outils : ping, traceroute, ip a, dig/nslookup, nmap, netstat, links, mutt, affichage de fichiers systèmes, affichage de logs, ... 

[client1] ping: www.google.com<br>
Temporary failure in name resolution<br>
[client1] ping 8.8.8.8<br>
ok
[client1] ping: formation.lab<br>
Temporary failure in name resolution<br>
[client1] ping 192.168.0.4 pour voir si le serveur dhcp fonctionne<br>
ok<br>
[www] ping google.com<br> 
fail<br>
[client1] nslookup www.google.com<br>
;; connection timed out; no servers could be reached<br>

## Description du problème 
Le client ne peut paas navigeur sur google. Or nous pouvons ping internet (8.8.8.8) donc il y a un problème au niveau de la résolution dns. On test la résolution avec nslookup mais fail donc le serveur dns n'est peut être pas définis pour le client.

## Proposition de solution 
[client1] nano etc/resolv.conf<br>
ajout de la ligne:<br>
nameserver 192.168.0.1<br>
on reseigne le resolver pour le client.<br>
[client1] ping www.google.com<br>
ok