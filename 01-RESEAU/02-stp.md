# Spanning Tree (Rapid PVST+)

[⬅ Réseau](README.md) · Statut : **configuration non testée** sur Packet Tracer ou matériel réel.

[Installation](#9-installation-étape-par-étape) · [Configuration](#12-configuration-finale-complète) · [Tests](#14-tests-fonctionnels) · [Dépannage](#17-dépannage) · [Exercices](#20-exercices)

## 1. Introduction
STP évite les boucles de niveau 2 en bloquant des liens redondants. Sans lui, une boucle provoque une tempête de diffusion.

## 2. Objectif
Choisir la racine d'un triangle de switchs et vérifier la bascule en cas de coupure.

## 3. Fonctionnement technique
Les switchs échangent des BPDU. Celui qui a le plus petit identifiant (priorité puis adresse MAC) devient la racine. Chaque autre switch garde un port racine, son meilleur chemin vers elle. RSTP (IEEE 802.1w) converge bien plus vite que STP historique. Rapid PVST+ calcule un arbre par VLAN.

## 4. Architecture
SW1 racine principale, SW2 racine secondaire, SW3 accès. Postes : PC1 192.168.10.11/24 sur SW2 Fa0/1, PC2 192.168.10.12/24 sur SW3 Fa0/1.

## 5. Schéma
```mermaid
flowchart TB
  SW1 ---|Fa0/23 - Fa0/23| SW2
  SW1 ---|Fa0/24 - Fa0/24| SW3
  SW2 ---|Fa0/24 - Fa0/23| SW3
  SW2 --- PC1
  SW3 --- PC2
```

## 6. Matériel nécessaire
Trois switchs 2960, deux PC, câbles croisés entre switchs et droits vers les PC.

## 7. Logiciels nécessaires
Cisco Packet Tracer, ou un terminal série sur matériel réel.

## 8. Prérequis
[VLAN et trunk](01-vlan-trunk-inter-vlan.md).

## 9. Installation étape par étape
1. Câbler selon le schéma et adresser les postes.
2. Garder un accès console : une erreur peut couper l'accès à distance.
3. Sur matériel réel, sauvegarder avant modification : `copy running-config flash:avant-lab.cfg`.
4. Appliquer la configuration équipement par équipement, puis vérifier.

**Retour arrière** (IOS réel, selon la version) : `configure replace flash:avant-lab.cfg`. Dans Packet Tracer : `reload` sans sauvegarder, tant que rien n'a été enregistré.

## 10. Configuration étape par étape
1. Créer le VLAN 10.
2. Passer les liens entre switchs en trunk.
3. Activer Rapid PVST+ partout.
4. Fixer la racine et la secondaire.
5. Protéger les ports des PC.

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
| `vlan 10` / `name USERS` | Crée et nomme le VLAN |
| `switchport mode trunk` | Transporte les VLAN entre switchs |
| `switchport trunk allowed vlan 10` | Limite le trunk au VLAN 10 |
| `switchport mode access` | Port destiné à un poste |
| `switchport access vlan 10` | Place le port dans le VLAN 10 |
| `spanning-tree mode rapid-pvst` | Active RSTP par VLAN |
| `spanning-tree vlan 10 root primary` | Abaisse la priorité pour devenir racine |
| `spanning-tree vlan 10 root secondary` | Prépare le remplaçant |
| `spanning-tree portfast` | Met le port d'un poste en service immédiatement |
| `spanning-tree bpduguard enable` | Désactive le port s'il reçoit une BPDU |

## 12. Configuration finale complète
### SW1
```
enable
configure terminal
hostname SW1
vlan 10
 name USERS
spanning-tree mode rapid-pvst
spanning-tree vlan 10 root primary
interface range fa0/23 - 24
 switchport mode trunk
 switchport trunk allowed vlan 10
end
copy running-config startup-config
```
### SW2
```
enable
configure terminal
hostname SW2
vlan 10
 name USERS
spanning-tree mode rapid-pvst
spanning-tree vlan 10 root secondary
interface range fa0/23 - 24
 switchport mode trunk
 switchport trunk allowed vlan 10
interface fa0/1
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
end
copy running-config startup-config
```
### SW3
```
enable
configure terminal
hostname SW3
vlan 10
 name USERS
spanning-tree mode rapid-pvst
interface range fa0/23 - 24
 switchport mode trunk
 switchport trunk allowed vlan 10
interface fa0/1
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
end
copy running-config startup-config
```

## 13. Vérification
| Commande | Résultat attendu |
|---|---|
| `show spanning-tree vlan 10` sur SW1 | Indique que ce switch est la racine |
| `show spanning-tree vlan 10` sur SW3 | Fa0/24 en Root, Fa0/23 en Alternate bloqué |
| `show interfaces trunk` | Fa0/23 et Fa0/24 en trunk |

## 14. Tests fonctionnels
`ping 192.168.10.12` depuis PC1 doit répondre.

## 15. Tests de sécurité
Brancher un switch de test sur SW3 Fa0/1 : BPDU Guard doit placer le port en err-disabled. Rétablir : retirer le switch, puis `shutdown` et `no shutdown` sur le port.

## 16. Simulation de panne
Sur SW3 : `interface fa0/24` puis `shutdown`. Fa0/23 devient Root et le ping reprend. Réparer avec `no shutdown`.

## 17. Dépannage
| Symptôme | Cause probable et contrôle |
|---|---|
| Mauvaise racine | Priorités non fixées : `show spanning-tree vlan 10` |
| Port err-disabled | BPDU reçue : `show interfaces status` |
| Ping impossible | VLAN ou trunk incorrect : `show vlan brief`, `show interfaces trunk` |

## 18. Bonnes pratiques
Choisir explicitement la racine au cœur du réseau. Ne jamais désactiver STP. PortFast uniquement vers des postes.

## 19. Limites et compatibilité
Les liens bloqués n'apportent pas de débit sur le VLAN concerné. MSTP, non traité ici, regroupe plusieurs VLAN par instance.

## 20. Exercices
1. Quel switch devient racine si toutes les priorités sont égales ?
2. Quelle commande fixe la priorité 4096 au VLAN 10 ?

## 21. Corrections
1. Celui qui a la plus petite adresse MAC.
2. `spanning-tree vlan 10 priority 4096`.

## 22. Références officielles
- IEEE 802.1D et 802.1Q (RSTP et MSTP y sont intégrés).
- Cisco, Spanning Tree Protocol Configuration Guide de la version IOS utilisée.
