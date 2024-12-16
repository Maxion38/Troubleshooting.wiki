## Identification du problème
### Sur un host : 
ping 8.8.8.8 -> good <br>
ping www.google.com -> good <br>
ping 192.168.0.5 -> good <br>
ping mail.woodytoys.lab -> fail <br>
fail -> mail.woodytoys.lab: Name or service not known

* Aucun problème au niveau de la connexion à l'extérieur, les machines internes sont accesibles mais par contre elles ne sont pas accesibles via leurs nom de domaine. Donc logiquement un problème de dns qui pourrait venir du résolveur ou du soa.
## Collecte des symptômes
Liste des outils potentiellements utiles : Wireshark, ping, dig/nslookup, affichage de fichiers systèmes. <br>

### dig
- depuis un host : dig mail.woodytoys.lab <br> -> fail
![Image333333](https://github.com/user-attachments/assets/93753243-0899-45fb-8ba3-6a5ca8af99dd)

- depuis le resolver -> fail

- depuis le soa -> good
![Image111](https://github.com/user-attachments/assets/845b9302-574b-4ee1-85bf-15c8c891fe17)

- On peut en déduire qu'il y a un problème entre le resolver et le soa mais pas de problème de résolution de la part du soa

### wireshark
- sur le liens vers le résolver
![Imdfage4](https://github.com/user-attachments/assets/70dfc856-d2db-45e0-baaf-d9b3bde520ad)
- Le resolver renvois "No such name" ce qui s'ignifie que le server ne trouve pas d'entrée correspondant au domaine demandé dans ses fichiers, donc il va effectuer des requêtes itérative et remonter jusqu'aux root servers (comme on peut le voir) au lieu de contacter notre zone, et donc évidemment il ne va rien trouver. La conclusion est que notre resolver ne semble pas rediriger les requêtes destinées à notre zone woodytoys.lab. On peut donc en déduire qu'il pouurait y avoir un problème de frowarding sur le resolver. 

### Visites des fichiers configs liés au forwarding
- named.conf du résolveur

## Erreur
### Forward manquant vers le soa sur le named.conf du resolver
- L'erreur se trouve dans le named.conf du resolver
- Le named.conf ne contient pas de directive concerant le forward au soa pour la zone woodytoys.lab et la zone inverse
![Image7](https://github.com/user-attachments/assets/0ddfe1be-ce73-4fdb-9e58-ca0682817465)

## Solution 
- Ajouter les directives de forward pour nos zones
![Image8](https://github.com/user-attachments/assets/10d45ab6-771b-4db9-bfc9-a8491b9e5c57)
- Tester la résolution dns avec dig et enfin la connectivité au réseau local avec ping mail.woodytoys.lab par exemple.
![Image6](https://github.com/user-attachments/assets/e2659672-3800-4f0e-afab-07677271e033)
- Tout fonctionne !


# [Toutes les situations](https://github.com/Maxion38/Troubleshooting/wiki/Troubleshooting-DNS)
