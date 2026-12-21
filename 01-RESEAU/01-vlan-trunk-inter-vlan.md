# VLAN, trunk 802.1Q et routage inter-VLAN

[⬅ Réseau](README.md) · Statut : **configuration non testée** sur Packet Tracer ou matériel réel.

[Introduction](#1-introduction) · [Installation](#9-installation-étape-par-étape) · [Configuration](#10-configuration-étape-par-étape) · [Tests](#14-tests-fonctionnels) · [Dépannage](#17-dépannage) · [Exercices](#20-exercices)

## 1. Introduction
Un VLAN découpe un switch physique en plusieurs réseaux logiques, chacun formant son propre domaine de diffusion.

## 2. Objectif
Isoler ADMIN (VLAN 10) et PROD (VLAN 20), puis les faire communiquer via un routeur.

## 3. Fonctionnement technique
Un port d'accès appartient à un seul VLAN. Un trunk transporte plusieurs VLAN : la norme IEEE 802.1Q ajoute à la trame une étiquette contenant le numéro de VLAN. Les trames du VLAN natif circulent sans étiquette.

## 4. Architecture
Router-on-a-stick : un seul lien physique vers le routeur, avec une sous-interface par VLAN.

| VLAN | Nom | Réseau | Passerelle | Poste de test |
|---|---|---|---|---|
| 10 | ADMIN | 192.168.10.0/24 | 192.168.10.1 | PC1 192.168.10.10 |
| 20 | PROD | 192.168.20.0/24 | 192.168.20.1 | PC2 192.168.20.10 |
| 999 | NATIF-INUTILISE | aucun | aucune | aucun |

## 5. Schéma
```mermaid
flowchart TB
  R1[R1 Gi0/0] ---|trunk 802.1Q| SW1[SW1 Gi0/1]
  SW1 ---|Fa0/1 VLAN 10| PC1
  SW1 ---|Fa0/2 VLAN 20| PC2
```

## 6. Matériel nécessaire
Un routeur 2911, un switch 2960, deux PC, câbles droits, un câble console.

## 7. Logiciels nécessaires
Cisco Packet Tracer, ou un terminal série (PuTTY, screen) sur matériel réel.

## 8. Prérequis
Connaître les [modes du CLI](../docs/01-bases-cli.md) et un masque /24.

## 9. Installation étape par étape
1. Câbler R1 Gi0/0 vers SW1 Gi0/1.
2. Câbler PC1 sur Fa0/1 et PC2 sur Fa0/2.
3. Saisir l'IP, le masque et la passerelle de chaque PC.
4. Sur matériel réel, sauvegarder avant toute modification : `copy running-config flash:avant-vlan.cfg`.

**Risque** : modifier un trunk à distance peut couper l'accès d'administration. Garder un accès console.

**Retour arrière** (IOS réel, selon la version) : `configure replace flash:avant-vlan.cfg`. Dans Packet Tracer : recharger sans sauvegarder avec `reload`. Les VLAN sont stockés à part (`vlan.dat`) : les retirer avec `no vlan 10`.

## 10. Configuration étape par étape
Créer les VLAN, affecter les ports d'accès, configurer le trunk, puis créer les sous-interfaces.

## 11. Explication de chaque commande

| Commande | Utilité |
|---|---|
| `enable` | Passe en mode privilégié |
| `configure terminal` | Entre en configuration globale |
| `hostname X` | Nomme l'équipement |
| `vlan 10` | Crée le VLAN ou l'ouvre |
| `name ADMIN` | Nomme le VLAN |
| `interface X` | Sélectionne une interface |
| `switchport mode access` | Force le port en mode accès |
| `switchport access vlan 10` | Place le port dans le VLAN 10 |
| `spanning-tree portfast` | Active vite un port relié à un poste (jamais vers un switch) |
| `switchport mode trunk` | Force le trunk |
| `switchport trunk native vlan 999` | Déplace le VLAN natif vers un VLAN inutilisé |
| `switchport trunk allowed vlan 10,20` | Limite les VLAN transportés |
| `no shutdown` | Active l'interface |
| `interface gig0/0.10` | Crée la sous-interface |
| `encapsulation dot1Q 10` | Associe la sous-interface à l'étiquette 10 |
| `ip address A M` | Définit la passerelle du VLAN |
| `end` | Revient au mode privilégié |
| `copy running-config startup-config` | Conserve la configuration au redémarrage |

## 12. Configuration finale complète
### SW1
```
enable
configure terminal
hostname SW1
vlan 10
 name ADMIN
vlan 20
 name PROD
vlan 999
 name NATIF-INUTILISE
interface fa0/1
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
interface fa0/2
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
interface gig0/1
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20
end
copy running-config startup-config
```
### R1
```
enable
configure terminal
hostname R1
interface gig0/0
 no shutdown
interface gig0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface gig0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
end
copy running-config startup-config
```

## 13. Vérification
| Commande | Résultat attendu |
|---|---|
| `show vlan brief` | Fa0/1 dans 10, Fa0/2 dans 20 |
| `show interfaces trunk` | Gi0/1 en trunk, natif 999, VLAN 10 et 20 |
| `show ip interface brief` | Les deux sous-interfaces up/up |
| `show ip route` | Deux réseaux connectés |

## 14. Tests fonctionnels
Depuis PC1 : `ping 192.168.10.1` (passerelle) puis `ping 192.168.20.10` (routage). Les deux doivent répondre ; le premier paquet peut être perdu pendant la résolution ARP.

## 15. Tests de sécurité
Le routage inter-VLAN autorise tout par défaut : les VLAN séparent la diffusion, ils ne filtrent pas. Pour interdire à PROD de joindre ADMIN, sur R1 :
```
configure terminal
ip access-list extended PROD-IN
 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
 permit ip any any
interface gig0/0.20
 ip access-group PROD-IN in
end
```
`ip access-list extended` crée la liste, `deny` bloque PROD vers ADMIN, `permit ip any any` laisse le reste, `ip access-group ... in` applique la liste en entrée. Le ping entre PC1 et PC2 doit alors échouer dans les deux sens (la réponse de PC2 est aussi bloquée). Retrait : `no ip access-group PROD-IN in`.

## 16. Simulation de panne
Sur SW1, `interface gig0/1` puis `switchport trunk allowed vlan 10` : PC2 perd sa passerelle. Réparer avec `switchport trunk allowed vlan add 20` (le mot `add` évite d'écraser la liste).

## 17. Dépannage
| Symptôme | Cause probable | Contrôle |
|---|---|---|
| Passerelle injoignable | Mauvais VLAN sur le port | `show vlan brief` |
| Un seul VLAN passe | VLAN non autorisé sur le trunk | `show interfaces trunk` |
| Sous-interfaces down | Interface physique éteinte | `show ip interface brief` |
| Message native VLAN mismatch | Natif différent entre deux switchs | `show interfaces trunk` |

## 18. Bonnes pratiques
Trunk explicite, liste de VLAN autorisés, VLAN natif inutilisé, ports libres désactivés.

## 19. Limites et compatibilité
Le lien unique limite le débit et constitue un point de panne ; un switch de niveau 3 avec SVI est préférable à plus grande échelle. Certains switchs demandent `switchport trunk encapsulation dot1q` avant le mode trunk ; le 2960 ne connaît pas cette commande.

## 20. Exercices
1. Ajouter le VLAN 30 INVITES (192.168.30.0/24) sur Fa0/3.
2. Expliquer pourquoi PC1 et PC2 ne communiquent pas sans routeur.

## 21. Corrections
1. SW1 : `vlan 30`, `name INVITES`, puis sur Fa0/3 `switchport mode access` et `switchport access vlan 30`, puis sur Gi0/1 `switchport trunk allowed vlan add 30`. R1 : `interface gig0/0.30`, `encapsulation dot1Q 30`, `ip address 192.168.30.1 255.255.255.0`.
2. Ils sont dans deux domaines de diffusion et deux réseaux IP : il faut un équipement de niveau 3.

## 22. Références officielles
- IEEE 802.1Q, Bridges and Bridged Networks.
- Cisco, VLAN Configuration Guide de la gamme et de la version IOS utilisées.
