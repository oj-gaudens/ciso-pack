# OSPFv2 à une seule zone

[⬅ Réseau](README.md) · Statut : **configuration non testée** sur Packet Tracer ou matériel réel.

[Installation](#9-installation-étape-par-étape) · [Configuration](#12-configuration-finale-complète) · [Tests](#14-tests-fonctionnels) · [Dépannage](#17-dépannage) · [Exercices](#20-exercices)

## 1. Introduction
OSPF est un protocole de routage à état de liens, standard et utilisé à l'intérieur d'une organisation.

## 2. Objectif
Échanger les routes entre trois routeurs et basculer automatiquement en cas de coupure.

## 3. Fonctionnement technique
Les routeurs deviennent voisins avec des paquets Hello, synchronisent leurs bases d'états de liens, puis calculent les plus courts chemins (algorithme de Dijkstra). Le coût dépend de la bande passante.

## 4. Architecture
Triangle en zone 0. R1 : LAN 192.168.1.0/24. R2 : LAN 192.168.2.0/24. PC1 192.168.1.10 et PC2 192.168.2.10, passerelle en .1.

## 5. Schéma
```mermaid
flowchart TB
  PC1 --- R1
  R2 --- PC2
  R1 ---|Gi0/1 - Gi0/1 10.0.12.0/30| R2
  R1 ---|Gi0/2 - Gi0/1 10.0.13.0/30| R3
  R2 ---|Gi0/2 - Gi0/2 10.0.23.0/30| R3
```

## 6. Matériel nécessaire
Trois routeurs 2911, deux PC, câbles croisés.

## 7. Logiciels nécessaires
Cisco Packet Tracer, ou un terminal série sur matériel réel.

## 8. Prérequis
Adressage IPv4, masques inverses, [commandes routeur](../docs/03-routeur.md).

## 9. Installation étape par étape
1. Câbler selon le schéma et adresser les postes.
2. Garder un accès console : une erreur peut couper l'accès à distance.
3. Sur matériel réel, sauvegarder avant modification : `copy running-config flash:avant-lab.cfg`.
4. Appliquer la configuration équipement par équipement, puis vérifier.

**Retour arrière** (IOS réel, selon la version) : `configure replace flash:avant-lab.cfg`. Dans Packet Tracer : `reload` sans sauvegarder, tant que rien n'a été enregistré.

## 10. Configuration étape par étape
1. Adresser les interfaces.
2. Tester chaque lien par ping.
3. Activer OSPF avec un router-id unique.
4. Rendre les interfaces LAN passives.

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
| `router ospf 1` | Lance le processus 1 (numéro local) |
| `router-id X` | Identifie le routeur |
| `network R W area 0` | Active OSPF sur les interfaces correspondant au réseau et au masque inverse |
| `passive-interface gig0/0` | Annonce le LAN sans y envoyer de Hello |

## 12. Configuration finale complète
### R1
```
enable
configure terminal
hostname R1
interface gig0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
interface gig0/1
 ip address 10.0.12.1 255.255.255.252
 no shutdown
interface gig0/2
 ip address 10.0.13.1 255.255.255.252
 no shutdown
router ospf 1
 router-id 1.1.1.1
 passive-interface gig0/0
 network 192.168.1.0 0.0.0.255 area 0
 network 10.0.12.0 0.0.0.3 area 0
 network 10.0.13.0 0.0.0.3 area 0
end
copy running-config startup-config
```
### R2
```
enable
configure terminal
hostname R2
interface gig0/0
 ip address 192.168.2.1 255.255.255.0
 no shutdown
interface gig0/1
 ip address 10.0.12.2 255.255.255.252
 no shutdown
interface gig0/2
 ip address 10.0.23.1 255.255.255.252
 no shutdown
router ospf 1
 router-id 2.2.2.2
 passive-interface gig0/0
 network 192.168.2.0 0.0.0.255 area 0
 network 10.0.12.0 0.0.0.3 area 0
 network 10.0.23.0 0.0.0.3 area 0
end
copy running-config startup-config
```
### R3
```
enable
configure terminal
hostname R3
interface gig0/1
 ip address 10.0.13.2 255.255.255.252
 no shutdown
interface gig0/2
 ip address 10.0.23.2 255.255.255.252
 no shutdown
router ospf 1
 router-id 3.3.3.3
 network 10.0.13.0 0.0.0.3 area 0
 network 10.0.23.0 0.0.0.3 area 0
end
copy running-config startup-config
```

## 13. Vérification
| Commande | Résultat attendu |
|---|---|
| `show ip ospf neighbor` | Deux voisins FULL par routeur |
| `show ip route ospf` sur R1 | 192.168.2.0/24 via 10.0.12.2 |
| `show ip protocols` | Gi0/0 passive sur R1 et R2 |

## 14. Tests fonctionnels
`ping 192.168.2.10` et `tracert 192.168.2.10` depuis PC1.

## 15. Tests de sécurité
Sans authentification, un routeur pirate peut injecter des routes. Sur chaque lien entre routeurs, avec la même clé aux deux bouts : `ip ospf message-digest-key 1 md5 CleLab123` (définit la clé) puis `ip ospf authentication message-digest` (l'exige). Clé de laboratoire uniquement.

## 16. Simulation de panne
Sur R1 : `interface gig0/1` puis `shutdown`. La route vers 192.168.2.0/24 passe par 10.0.13.2. Réparer avec `no shutdown`.

## 17. Dépannage
| Symptôme | Cause probable et contrôle |
|---|---|
| Aucun voisin | Masque, zone, temporisateurs ou authentification différents : `show ip ospf interface` |
| Voisin bloqué en EXSTART | MTU différente : `show interfaces` |
| Route absente | Instruction `network` manquante : `show ip protocols` |

## 18. Bonnes pratiques
Router-id fixés, interfaces utilisateurs passives, authentification sur les liens.

## 19. Limites et compatibilité
Une seule zone convient à un petit réseau. OSPFv3, pour IPv6, n'est pas traité.

## 20. Exercices
1. Quel masque inverse correspond à /30 ?
2. Pourquoi rendre un LAN passif ?

## 21. Corrections
1. 0.0.0.3.
2. Pour ne pas former de voisinage avec un équipement du LAN.

## 22. Références officielles
- RFC 2328, OSPF Version 2.
- Cisco, IP Routing: OSPF Configuration Guide.
