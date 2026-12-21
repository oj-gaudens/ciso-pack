# EtherChannel LACP

[⬅ Réseau](README.md) · Statut : **configuration non testée** sur Packet Tracer ou matériel réel.

[Installation](#9-installation-étape-par-étape) · [Configuration](#12-configuration-finale-complète) · [Tests](#14-tests-fonctionnels) · [Dépannage](#17-dépannage) · [Exercices](#20-exercices)

## 1. Introduction
EtherChannel réunit plusieurs liens physiques en un lien logique, vu par STP comme un seul.

## 2. Objectif
Agréger deux liens Gigabit entre deux switchs avec LACP.

## 3. Fonctionnement technique
LACP (IEEE 802.1AX, à l'origine 802.3ad) négocie l'agrégat. Au moins un côté doit être en `active`. La charge est répartie par flux selon des adresses : un flux unique ne dépasse pas le débit d'un lien.

## 4. Architecture
SW1 et SW2 reliés par Gi0/1 et Gi0/2. PC1 192.168.10.11/24 sur SW1 Fa0/1, PC2 192.168.10.12/24 sur SW2 Fa0/1.

## 5. Schéma
```mermaid
flowchart LR
  PC1 --- SW1
  SW1 ---|Gi0/1| SW2
  SW1 ---|Gi0/2| SW2
  SW2 --- PC2
```

## 6. Matériel nécessaire
Deux switchs 2960 avec deux ports Gigabit, deux PC.

## 7. Logiciels nécessaires
Cisco Packet Tracer, ou un terminal série sur matériel réel.

## 8. Prérequis
[VLAN et trunk](01-vlan-trunk-inter-vlan.md), [STP](02-stp.md).

## 9. Installation étape par étape
1. Câbler selon le schéma et adresser les postes.
2. Garder un accès console : une erreur peut couper l'accès à distance.
3. Sur matériel réel, sauvegarder avant modification : `copy running-config flash:avant-lab.cfg`.
4. Appliquer la configuration équipement par équipement, puis vérifier.

**Retour arrière** (IOS réel, selon la version) : `configure replace flash:avant-lab.cfg`. Dans Packet Tracer : `reload` sans sauvegarder, tant que rien n'a été enregistré.

## 10. Configuration étape par étape
1. Créer le VLAN 10.
2. Éteindre les deux ports pendant la configuration.
3. Les placer dans le groupe 1.
4. Configurer le trunk sur le Port-channel.
5. Rallumer des deux côtés.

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
| `shutdown` | Évite une boucle pendant la configuration |
| `channel-group 1 mode active` | Ajoute le port à l'agrégat avec LACP |
| `interface port-channel 1` | Configure l'interface logique |
| `switchport mode trunk` | Transporte les VLAN |
| `switchport trunk allowed vlan 10` | Limite les VLAN |
| `switchport mode access` / `switchport access vlan 10` | Raccorde le poste au VLAN 10 |

## 12. Configuration finale complète
### SW1
```
enable
configure terminal
hostname SW1
vlan 10
 name USERS
interface range gig0/1 - 2
 shutdown
 channel-group 1 mode active
interface port-channel 1
 switchport mode trunk
 switchport trunk allowed vlan 10
interface range gig0/1 - 2
 no shutdown
interface fa0/1
 switchport mode access
 switchport access vlan 10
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
interface range gig0/1 - 2
 shutdown
 channel-group 1 mode active
interface port-channel 1
 switchport mode trunk
 switchport trunk allowed vlan 10
interface range gig0/1 - 2
 no shutdown
interface fa0/1
 switchport mode access
 switchport access vlan 10
end
copy running-config startup-config
```

## 13. Vérification
| Commande | Résultat attendu |
|---|---|
| `show etherchannel summary` | Po1 marqué SU, Gi0/1 et Gi0/2 marqués P |
| `show interfaces trunk` | Po1 en trunk, VLAN 10 |
| `show spanning-tree vlan 10` | Po1 apparaît comme un seul port |

## 14. Tests fonctionnels
`ping 192.168.10.12` depuis PC1 doit répondre.

## 15. Tests de sécurité
Vérifier avec `show interfaces trunk` que seul le VLAN 10 est autorisé. LACP n'authentifie pas le voisin : désactiver les ports libres.

## 16. Simulation de panne
`interface gig0/1` puis `shutdown` sur SW1 : le trafic continue par Gi0/2. Réparer avec `no shutdown`.

## 17. Dépannage
| Symptôme | Cause probable et contrôle |
|---|---|
| Po1 en SD | Les deux côtés en passive ou ports éteints : `show etherchannel summary` |
| Port marqué s ou I | Paramètres différents (vitesse, duplex, VLAN) : `show running-config` |
| Port err-disabled | Un seul côté forcé en `on` : harmoniser les modes |

## 18. Bonnes pratiques
Configurer les VLAN sur le Port-channel, préférer LACP au mode `on`, garder des membres identiques.

## 19. Limites et compatibilité
Les deux liens doivent relier la même paire de switchs (sauf technologies d'empilage ou multi-châssis).

## 20. Exercices
1. Les modes passive et passive forment-ils un agrégat ?
2. Quel protocole propriétaire Cisco fait un travail proche ?

## 21. Corrections
1. Non, aucun côté n'initie la négociation.
2. PAgP.

## 22. Références officielles
- IEEE 802.1AX, Link Aggregation.
- Cisco, EtherChannel Configuration Guide de la version IOS utilisée.
