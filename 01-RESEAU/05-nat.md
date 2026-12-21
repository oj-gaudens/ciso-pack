# NAT, PAT et publication d'un serveur

[⬅ Réseau](README.md) · Statut : **configuration non testée** sur Packet Tracer ou matériel réel.

[Installation](#9-installation-étape-par-étape) · [Configuration](#12-configuration-finale-complète) · [Tests](#14-tests-fonctionnels) · [Dépannage](#17-dépannage) · [Exercices](#20-exercices)

## 1. Introduction
Le NAT traduit des adresses. Le PAT permet à plusieurs machines de partager une adresse grâce aux numéros de port.

## 2. Objectif
Donner accès à l'extérieur aux postes et publier un serveur web interne.

## 3. Fonctionnement technique
Le routeur distingue une interface inside et une interface outside, et garde une table de traductions. Les réponses sont rétablies grâce à cette table.

## 4. Architecture
LAN 192.168.1.0/24 : PC1 .20, serveur web .10, passerelle .1. Lien R1-FAI 203.0.113.0/30. Réseau externe 198.51.100.0/24 : PC externe .10, passerelle .1. Ces plages sont réservées à la documentation.

## 5. Schéma
```mermaid
flowchart LR
  LAN[PC1 et serveur web] ---|Gi0/0 inside| R1
  R1 ---|Gi0/1 outside| FAI
  FAI --- EXT[PC externe]
```

## 6. Matériel nécessaire
Deux routeurs 2911, un switch, deux PC, un serveur.

## 7. Logiciels nécessaires
Cisco Packet Tracer, ou un terminal série sur matériel réel.

## 8. Prérequis
Adressage IPv4 et route par défaut.

## 9. Installation étape par étape
1. Câbler selon le schéma et adresser les postes.
2. Garder un accès console : une erreur peut couper l'accès à distance.
3. Sur matériel réel, sauvegarder avant modification : `copy running-config flash:avant-lab.cfg`.
4. Appliquer la configuration équipement par équipement, puis vérifier.

**Retour arrière** (IOS réel, selon la version) : `configure replace flash:avant-lab.cfg`. Dans Packet Tracer : `reload` sans sauvegarder, tant que rien n'a été enregistré.

## 10. Configuration étape par étape
1. Adresser R1 et le FAI.
2. Marquer inside et outside.
3. Définir les adresses à traduire.
4. Activer le PAT puis la redirection du port 80.
5. Ajouter la route par défaut.

## 11. Explication de chaque commande
| Commande | Utilité |
|---|---|
| `enable` | Passe en mode privilégié |
| `configure terminal` | Entre en configuration globale |
| `hostname X` | Nomme l'équipement |
| `interface X` / `interface range X` | Sélectionne une ou plusieurs interfaces |
| `no shutdown` | Active l'interface |
| `end` | Revient au mode privilégié |
| `copy running-config startup-config` | Conserve la configuration au redémarrage |
| `ip address A M` | Adresse l'interface |
| `ip nat inside` / `ip nat outside` | Indique le côté de l'interface |
| `access-list 1 permit R W` | Sélectionne les adresses à traduire |
| `ip nat inside source list 1 interface gig0/1 overload` | Active le PAT sur l'adresse externe |
| `ip nat inside source static tcp A 80 B 80` | Redirige le port 80 public vers le serveur |
| `ip route 0.0.0.0 0.0.0.0 X` | Route par défaut |

## 12. Configuration finale complète
### R1
```
enable
configure terminal
hostname R1
interface gig0/0
 ip address 192.168.1.1 255.255.255.0
 ip nat inside
 no shutdown
interface gig0/1
 ip address 203.0.113.2 255.255.255.252
 ip nat outside
 no shutdown
access-list 1 permit 192.168.1.0 0.0.0.255
ip nat inside source list 1 interface gig0/1 overload
ip nat inside source static tcp 192.168.1.10 80 203.0.113.2 80
ip route 0.0.0.0 0.0.0.0 203.0.113.1
end
copy running-config startup-config
```
### FAI
```
enable
configure terminal
hostname FAI
interface gig0/1
 ip address 203.0.113.1 255.255.255.252
 no shutdown
interface gig0/0
 ip address 198.51.100.1 255.255.255.0
 no shutdown
end
copy running-config startup-config
```

## 13. Vérification
| Commande | Résultat attendu |
|---|---|
| `show ip nat translations` | Entrée statique, puis entrées dynamiques après du trafic |
| `show ip nat statistics` | Interfaces inside et outside correctes, compteurs en hausse |

## 14. Tests fonctionnels
Depuis PC1 : `ping 198.51.100.10`. Depuis le PC externe : navigateur sur `http://203.0.113.2`.

## 15. Tests de sécurité
Depuis le PC externe, `ping 192.168.1.20` doit échouer ici car le FAI n'a pas de route privée. Ce n'est pas une protection : le NAT ne remplace pas un pare-feu.

## 16. Simulation de panne
`no ip nat outside` sur Gi0/1 : les traductions cessent. Réparer avec `ip nat outside`, après `clear ip nat translation *` (vide la table) si des entrées restent.

## 17. Dépannage
| Symptôme | Cause probable et contrôle |
|---|---|
| Aucune traduction | inside/outside inversés ou ACL fausse : `show ip nat statistics`, `show access-lists` |
| Ping sortant sans réponse | Route par défaut absente : `show ip route` |
| Site externe inaccessible | Service HTTP du serveur ou passerelle du serveur à vérifier |

## 18. Bonnes pratiques
Publier uniquement les ports nécessaires, ACL de NAT précise, serveurs publiés en DMZ ([chapitre DMZ](../docs/05-dmz-firewall.md)).

## 19. Limites et compatibilité
Le NAT complique certains protocoles. Ce lab ne filtre pas le trafic.

## 20. Exercices
1. Quelle différence entre NAT statique et PAT ?
2. Quelle adresse le PC externe voit-il pour PC1 ?

## 21. Corrections
1. Le statique fixe une correspondance ; le PAT multiplexe plusieurs adresses par les ports.
2. 203.0.113.2.

## 22. Références officielles
- RFC 3022, Traditional NAT.
- Cisco, IP Addressing: NAT Configuration Guide.
