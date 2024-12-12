## Collecte des symptômes
[client1] nslookup www.formation.lab 192.168.0.2<br>
Server:		192.168.0.2<br>
Address:	192.168.0.2#53<br>

** server can't find www.formation.lab: SERVFAIL<br>

Lorsqu'on démarre le serveur soa on peut voir dans les logs ceci: <br>
12-Jan-2024 21:18:29.975 zone formation.lab/IN: NS 'soa.formation.lab.formation.lab' has no address records (A or AAAA)<br>
12-Jan-2024 21:18:29.975 zone formation.lab/IN: not loaded due to errors.<br>
[soa] cat /etc/bind/formation.lab<br>

## Description du problème 
Il y a un problème au niveau de l'écriture de notre fichier formation.lab sur notre soa. Il manque un point dans une adresse et on renseigne mal notre adresse formation.lab.

## Proposition de solution 
[soa/etc/bind] nano formation.lab 
changer cette ligne :<br>
@       IN      NS      soa.formation.lab<br>
en cette ligne<br>
@       IN      NS      soa<br>
Et remplacer celle ci<br>
@	IN	SOA	soa.formation.lab	vvds.ephec.be. (<br>
Par celle-ci<br>
@	IN	SOA	soa.formation.lab.	vvds.ephec.be. (<br>
[client1] ping www.formation.lab<br>
ok

