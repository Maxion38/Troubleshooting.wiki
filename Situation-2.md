## Collecte des symptômes
[client1] ping: www.formation.lab<br>
ping: www.formation.lab: Name or service not known<br>
[client1] nslookup www.formation.lab 192.168.0.2<br>
Server:		192.168.0.2<br>
Address:	192.168.0.2#53<br>

Name:	www.formation.lab<br>
Address: 192.168.0.4<br>
donc pas de forwarding du resolver au soa

## Description du problème 
[resolver/etc/bind] cat named.conf<br>
Aucune zone définie pour forwarder au soa.<br>
Le client ne peut pas acceder à www.formation.lab. Dans la conf du resolver, il n'y a pas de zone définie pour forwarder des requêtes au soa pour formation.lab.

## Proposition de solution 
[resolver] ajout de la zone forward formation.lab <br>
zone "formation.lab." IN {<br>
	    type forward;<br>
	    forwarders { 192.168.0.2; };<br>
	    forward only;<br>
};<br>
[client1] ping www.formation.lab<br>
ok