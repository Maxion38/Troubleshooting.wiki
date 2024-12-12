## Identification du problème
### Sur un host : 
ping 8.8.8.8 -> good <br>
ping www.google.com -> good <br>
ping 192.168.0.5 -> good <br>
ping mail.woodytoys.lab -> fail <br>

* On peut rapidement déduire que le probleme viens du coté réseau local (woodytoys) étant donné que coté extérieur tout fonctionne mais que seul le ping sur un nom de domaine ne fonctionne pas donc surement un problème de dns au niveau du soa. Ou peut être un problème au niveau du résolveur.
## Collecte des symptômes
Liste des outils potentiellements utiles : Wireshark, ping, dig/nslookup, affichage de fichiers systèmes. <br>

### dig
- depuis un host : dig mail.woodytoys.lab <br>
- fail
- problème entre le resolver et le soa mais pas de problème de résolution de la part du soa

### Visites des fichiers configs
- named.conf du soa et du résolveur
- fichiers zones du soa

## Erreur
### Manque du forward vers le soa sur le named.conf du résolver
- L'erreur se trouve dans le named.conf du résolveur
- Le named.conf ne contient pas de directive concerant le forward au soa pour la zone woodytoys.lab et la zone inverse
![Image7](https://github.com/user-attachments/assets/0ddfe1be-ce73-4fdb-9e58-ca0682817465)

## Solution 
- Ajouter les directives de forward pour nos zones
![Image8](https://github.com/user-attachments/assets/10d45ab6-771b-4db9-bfc9-a8491b9e5c57)
- Tester la résolution dns avec dig et enfin la connectivité au réseau local avec ping mail.woodytoys.lab. Et ping www.google.com fonctionne toujours
![Image6](https://github.com/user-attachments/assets/e2659672-3800-4f0e-afab-07677271e033)

# [Home](https://github.com/Maxion38/Troubleshooting-DNS/wiki/Home)
