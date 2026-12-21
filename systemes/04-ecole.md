# Système 4 — École / lycée
[⬅ Catalogue](README.md)

**Objectif** : salles info, administration, Wi-Fi élèves restreint aux heures de cours, ENT interne, filtrage.

## Schéma
```
Internet ── [ISP] ── [ECOLE-R1] ── [CORE-SW L3]──┬ [SW-ADMIN] ── PC admin
                                                  ├ [SW-INFO1] ── 30 PC salle info 1
                                                  ├ [SW-INFO2] ── 30 PC salle info 2
                                                  ├ [SW-SERV]  ── ENT / DHCP / DNS
                                                  └ [AP]×N ──── Wi-Fi élèves / profs / invités
```
## VLAN & adressage
| VLAN | Nom | Réseau | Règle |
|------|-----|--------|-------|
| 10 | ADMIN | 10.1.10.0/24 | accès total |
| 20 | PROFS | 10.1.20.0/24 | Internet + ENT |
| 30 | INFO1 | 10.1.30.0/24 | Internet filtré + ENT |
| 31 | INFO2 | 10.1.31.0/24 | idem |
| 40 | SERVEURS | 10.1.40.0/24 | ENT, DHCP, DNS |
| 50 | WIFI-ELEVES | 10.1.50.0/24 | Internet **aux heures de cours** |
| 60 | WIFI-INVITES | 10.1.60.0/24 | Internet seul |
| 99 | MGMT | 10.1.99.0/24 | admin réseau |

## Étapes
**1. Cœur L3 : VLAN + SVI + DHCP relais**
```
ip routing
vlan 10
 name ADMIN
vlan 20
 name PROFS
vlan 30
 name INFO1
vlan 31
 name INFO2
vlan 40
 name SERVEURS
vlan 50
 name WIFI-ELEVES
vlan 60
 name WIFI-INVITES
vlan 99
 name MGMT
interface vlan 10
 ip address 10.1.10.1 255.255.255.0
 ip helper-address 10.1.40.10
interface vlan 20
 ip address 10.1.20.1 255.255.255.0
 ip helper-address 10.1.40.10
interface vlan 30
 ip address 10.1.30.1 255.255.255.0
 ip helper-address 10.1.40.10
interface vlan 31
 ip address 10.1.31.1 255.255.255.0
 ip helper-address 10.1.40.10
interface vlan 40
 ip address 10.1.40.1 255.255.255.0
interface vlan 50
 ip address 10.1.50.1 255.255.255.0
 ip helper-address 10.1.40.10
interface vlan 60
 ip address 10.1.60.1 255.255.255.0
 ip helper-address 10.1.40.10
interface vlan 99
 ip address 10.1.99.1 255.255.255.0
ip route 0.0.0.0 0.0.0.0 10.1.0.1
```
**2. Liaison cœur ↔ routeur**
```
interface gig1/0/24
 no switchport
 ip address 10.1.0.2 255.255.255.252
! ECOLE-R1
interface gig0/1
 ip address 10.1.0.1 255.255.255.252
 ip nat inside
interface gig0/0
 ip address 203.0.113.2 255.255.255.252
 ip nat outside
ip route 0.0.0.0 0.0.0.0 203.0.113.1
ip route 10.1.0.0 255.255.0.0 10.1.0.2
access-list 1 permit 10.1.0.0 0.0.255.255
ip nat inside source list 1 interface gig0/0 overload
```
**3. Wi-Fi élèves : Internet seulement du lundi au vendredi 8h-17h** (sur le routeur ou le cœur)
```
clock timezone CET 1
ntp server 10.1.40.12
time-range COURS
 periodic weekdays 8:00 to 17:00
ip access-list extended WIFI-ELEVES-IN
 permit udp any host 10.1.40.10 eq 53
 permit udp any eq 68 any eq 67
 permit tcp 10.1.50.0 0.0.0.255 host 10.1.40.20 eq 443        ! ENT toujours accessible
 deny ip 10.1.50.0 0.0.0.255 10.0.0.0 0.255.255.255
 permit tcp 10.1.50.0 0.0.0.255 any eq 80 time-range COURS
 permit tcp 10.1.50.0 0.0.0.255 any eq 443 time-range COURS
 deny ip any any log
interface vlan 50
 ip access-group WIFI-ELEVES-IN in
```
**4. Invités : Internet seul** (même modèle, sans ENT).
**5. Salles info : ENT + Internet, pas d'accès à ADMIN/MGMT**
```
ip access-list extended INFO-IN
 deny ip 10.1.30.0 0.0.1.255 10.1.10.0 0.0.0.255
 deny ip 10.1.30.0 0.0.1.255 10.1.99.0 0.0.0.255
 permit ip any any
interface vlan 30
 ip access-group INFO-IN in
interface vlan 31
 ip access-group INFO-IN in
```
**6. Switchs d'accès des salles** : `spanning-tree portfast`, `bpduguard`, port-security (1 MAC fixe pour les postes de salle), `storm-control broadcast level 10`.
**7. Serveurs** : DHCP (pools par VLAN, DNS `10.1.40.10`), ENT web `10.1.40.20`, filtrage DNS en amont (liste de blocage), syslog.
**8. Filtrage web réel (hors PT)** : proxy Squid + SquidGuard / pfSense + pfBlockerNG, ou DNS filtrant.
**9. Sécurité & logs** : [hardening](../docs/14-securite-hardening.md), SSH, NTP, syslog.

## Tests
Élève Wi-Fi hors horaire (changer `clock set`) → web ❌, ENT ✅ · salle info → ping ADMIN ❌ · prof → Internet ✅.
