# Système 8 — Datacenter spine-leaf
[⬅ Catalogue](README.md)

**Objectif** : fabric L3 sans STP, chemins multiples (ECMP), extensible.

## Schéma
```
        [SPINE1]        [SPINE2]
        / | | \         / | | \
   [LEAF1][LEAF2][LEAF3][LEAF4]      chaque leaf relié aux 2 spines
     │       │      │      │
  serveurs  serveurs ...  [BORDER-LEAF]── pare-feu ── Internet
```
## Adressage
Loopbacks `10.255.0.x/32` · Liens spine↔leaf en /30 : `10.0.<leaf>.<0|4>/30` · Serveurs leaf N : `10.10.N.0/24`.
| Lien | Réseau | Spine | Leaf |
|------|--------|-------|------|
| SPINE1–LEAF1 | 10.0.1.0/30 | .1 | .2 |
| SPINE2–LEAF1 | 10.0.1.4/30 | .5 | .6 |
| SPINE1–LEAF2 | 10.0.2.0/30 | .1 | .2 |
| SPINE2–LEAF2 | 10.0.2.4/30 | .5 | .6 |
(même logique pour LEAF3 et 4)

## Étapes (switchs L3 3650 en mode routé)
**1. SPINE1**
```
hostname SPINE1
ip routing
interface loopback0
 ip address 10.255.0.1 255.255.255.255
interface gig1/0/1
 no switchport
 ip address 10.0.1.1 255.255.255.252
 ip ospf network point-to-point
interface gig1/0/2
 no switchport
 ip address 10.0.2.1 255.255.255.252
 ip ospf network point-to-point
router ospf 1
 router-id 10.255.0.1
 network 10.0.0.0 0.0.255.255 area 0
 network 10.255.0.1 0.0.0.0 area 0
 maximum-paths 4
```
**2. LEAF1**
```
hostname LEAF1
ip routing
interface loopback0
 ip address 10.255.0.11 255.255.255.255
interface gig1/0/47
 no switchport
 ip address 10.0.1.2 255.255.255.252
 ip ospf network point-to-point
interface gig1/0/48
 no switchport
 ip address 10.0.1.6 255.255.255.252
 ip ospf network point-to-point
vlan 101
 name SERVEURS-L1
interface vlan 101
 ip address 10.10.1.1 255.255.255.0
 ip ospf 1 area 0
 ip ospf passive-interface
interface range gig1/0/1 - 10
 switchport mode access
 switchport access vlan 101
 spanning-tree portfast
router ospf 1
 router-id 10.255.0.11
 network 10.0.0.0 0.0.255.255 area 0
 network 10.255.0.11 0.0.0.0 area 0
 maximum-paths 4
```
> Si `ip ospf 1 area 0` sous l'interface est refusé, ajoute `network 10.10.1.0 0.0.0.255 area 0` et `passive-interface vlan 101`.
**3. Leaves 2, 3, 4** : copier LEAF1 en changeant IP, loopback, VLAN.
**4. Border-leaf vers le pare-feu** : lien routé /30, route par défaut annoncée dans OSPF (`default-information originate`).
**5. Vérifier l'ECMP**
```
show ip route 10.10.2.0         ! 2 chemins (via SPINE1 et SPINE2)
show ip ospf neighbor
traceroute 10.10.2.10
```
**6. Test de panne** : couper SPINE1 → trafic continue par SPINE2.

## Dans la vraie vie (hors PT)
VXLAN/EVPN (Nexus), BGP underlay/overlay, VRF par locataire, micro-segmentation (ACI/NSX), serveurs en LACP double-attaché (vPC/MLAG). Exemple NX-OS :
```
feature ospf
feature vn-segment-vlan-based
feature nv overlay
nv overlay evpn
interface nve1
 source-interface loopback0
 host-reachability protocol bgp
```
## Atouts
Latence prévisible (2 sauts max) · pas de STP · ajout de leaf = ajout de capacité.
