# ACL étendues

[⬅ Réseau](README.md) · Statut : **configuration non testée** sur Packet Tracer ou matériel réel.

[Installation](#9-installation-étape-par-étape) · [Configuration](#12-configuration-finale-complète) · [Tests](#14-tests-fonctionnels) · [Dépannage](#17-dépannage) · [Exercices](#20-exercices)

## 1. Introduction
Une ACL filtre les paquets selon des règles lues de haut en bas. La première correspondance s'applique, et un refus implicite termine la liste.

## 2. Objectif
Autoriser seulement le web et le ping des utilisateurs vers un serveur.

## 3. Fonctionnement technique
Une ACL étendue filtre protocole, source, destination et ports. On la place de préférence près de la source. L'ACL IOS classique est sans état.

## 4. Architecture
Utilisateurs 192.168.10.0/24 (PC1 .10) sur Gi0/0, serveurs 192.168.20.0/24 (serveur .10) sur Gi0/1. Passerelles en .1.

## 5. Schéma
```mermaid
flowchart LR
  PC1 ---|Gi0/0 USERS-IN entrant| R1
  R1 ---|Gi0/1| SRV[Serveur 192.168.20.10]
```

## 6. Matériel nécessaire
Un routeur 2911, un PC, un serveur (HTTP et FTP actifs).

## 7. Logiciels nécessaires
Cisco Packet Tracer, ou un terminal série sur matériel réel.

## 8. Prérequis
Adressage IPv4, masques inverses, ports TCP.

## 9. Installation étape par étape
1. Câbler selon le schéma et adresser les postes.
2. Garder un accès console : une erreur peut couper l'accès à distance.
3. Sur matériel réel, sauvegarder avant modification : `copy running-config flash:avant-lab.cfg`.
4. Appliquer la configuration équipement par équipement, puis vérifier.

**Retour arrière** (IOS réel, selon la version) : `configure replace flash:avant-lab.cfg`. Dans Packet Tracer : `reload` sans sauvegarder, tant que rien n'a été enregistré.

## 10. Configuration étape par étape
1. Adresser et tester sans ACL.
2. Écrire la liste des autorisations.
3. Appliquer en entrée de Gi0/0.
4. Tester ce qui doit passer et ce qui doit échouer.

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
| `ip access-list extended USERS-IN` | Crée ou édite une ACL nommée |
| `permit tcp R W host S eq 80` | Autorise le web vers le serveur |
| `permit icmp R W host S echo` | Autorise les demandes de ping |
| `deny ip any any` | Refuse le reste de façon visible dans les compteurs |
| `ip access-group USERS-IN in` | Applique la liste en entrée |

## 12. Configuration finale complète
### R1
```
enable
configure terminal
hostname R1
interface gig0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
interface gig0/1
 ip address 192.168.20.1 255.255.255.0
 no shutdown
ip access-list extended USERS-IN
 permit tcp 192.168.10.0 0.0.0.255 host 192.168.20.10 eq 80
 permit icmp 192.168.10.0 0.0.0.255 host 192.168.20.10 echo
 deny ip any any
interface gig0/0
 ip access-group USERS-IN in
end
copy running-config startup-config
```

## 13. Vérification
| Commande | Résultat attendu |
|---|---|
| `show access-lists` | Trois règles avec compteurs |
| `show ip interface gig0/0` | USERS-IN appliquée en entrée |

## 14. Tests fonctionnels
Depuis PC1 : `ping 192.168.20.10` et `http://192.168.20.10` réussissent.

## 15. Tests de sécurité
Depuis PC1 : `ftp 192.168.20.10` doit échouer et le compteur du `deny` augmenter.

## 16. Simulation de panne
Dans `ip access-list extended USERS-IN`, saisir `5 deny ip any any` : tout est bloqué. Réparer avec `no 5`.

## 17. Dépannage
| Symptôme | Cause probable et contrôle |
|---|---|
| Tout est bloqué | Ordre des règles ou refus implicite : `show access-lists` |
| Rien n'est filtré | ACL non appliquée ou mauvais sens : `show ip interface` |
| Masque refusé ou faux résultat | Masque normal saisi au lieu du masque inverse |

## 18. Bonnes pratiques
ACL nommées, règles précises avant règles larges, tester les refus autant que les accès.

## 19. Limites et compatibilité
Sans état : pour du filtrage avec suivi de connexion, utiliser ZBF ou un pare-feu. Sur IOS réel, le mot-clé `log` peut journaliser les refus.

## 20. Exercices
1. Que fait une ACL sans aucune ligne `permit` ?
2. Écrire une règle autorisant DNS en UDP vers 192.168.20.10.

## 21. Corrections
1. Elle bloque tout le trafic qu'elle filtre, dès lors qu'elle contient au moins une règle.
2. `permit udp 192.168.10.0 0.0.0.255 host 192.168.20.10 eq 53`, placée avant le `deny`.

## 22. Références officielles
- Cisco, Security Configuration Guide: Access Control Lists.
