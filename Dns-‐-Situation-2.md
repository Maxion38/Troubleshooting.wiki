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
![Image2](https://github.com/user-attachments/assets/b83f0290-3a0e-49ba-8bb4-2b3c28400952)
- fail : communication error to 192.168.0.3 et connexion refused 
- donc un problème pour atteindre le soa 
- depuis le soa : <br>
![Image1](https://github.com/user-attachments/assets/444ddd8c-688a-41d6-ad5a-70820f1e072a)
- good
- donc problème entre le resolver et le soa mais pas de problème de résolution de la part du soa

### wireshark
- sur le liens du résolver
![Image6](https://github.com/user-attachments/assets/c9fe2f1a-65af-40c7-8ae9-a305782823a1)
![Image8](https://github.com/user-attachments/assets/2302aa6f-1c3b-4948-ae86-58c28e164b74)
- on peut voir mail.woodytoys.lab.woodytoys.lab ce qui ne semble pas normal

### logs
- du résolveur
![Image10](https://github.com/user-attachments/assets/f8b93cdd-e3f7-4d78-8ce7-9876726615e2)
- même chose on peut voir mail.woodytoys.lab.woodytoys.lab ce qui ne semble pas normal

## Erreur
### Oubli d'une ip dans le listen-on du soa
- L'erreur se trouve dans le named.conf du soa
- Le listen-on n'est pas configuré pour écouter sur son interface
![Image9](https://github.com/user-attachments/assets/4e1ba1cf-635f-4ba3-b51a-6999df2da240)

## Solution 
- Ajouter l'ip 192.168.0.3 dans le listen-on du soa
- Tester la résolution dns avec dig et enfin la connectivité au réseau local avec ping www.woodytoys.lab. Et ping www.google.com fonctionne toujours
![Image13](https://github.com/user-attachments/assets/5e98114a-62a4-40d4-8da6-dd9d1beb7d09)

# [Suivant: situation 3](https://github.com/Maxion38/Troubleshooting/wiki/Situation-3-%E2%80%90-2024)
