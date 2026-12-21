# Système 9 — FAI / opérateur (OSPF + iBGP + eBGP clients)
[⬅ Catalogue](README.md)

**Objectif** : un opérateur AS 65000 avec 3 routeurs de cœur, 2 clients en eBGP.

## Schéma
```
 CLIENT-A (AS 65010) ──eBGP── [PE1]══[P1]══[PE2] ──eBGP── CLIENT-B (AS 65020)
                                 ╲    ║    ╱
                                  ╲ [PE3] ── Internet (transit)
```
## Adressage
| Élément | Valeur |
|---------|--------|
| Loopbacks | PE1 10.255.0.1 · P1 10.255.0.2 · PE2 10.255.0.3 (/32) |
| Cœur | 10.0.12.0/30 (PE1–P1) · 10.0.23.0/30 (P1–PE2) |
| Client A | lien 192.0.2.0/30 (PE1 .1 · CE-A .2) · préfixe 198.18.10.0/24 |
| Client B | lien 192.0.2.4/30 (PE2 .5 · CE-B .6) · préfixe 198.18.20.0/24 |

## Étapes
**1. IGP du cœur (OSPF) : joignabilité des loopbacks**
```
! PE1
interface loopback0
 ip address 10.255.0.1 255.255.255.255
interface gig0/0
 ip address 10.0.12.1 255.255.255.252
router ospf 1
 router-id 10.255.0.1
 network 10.0.12.0 0.0.0.3 area 0
 network 10.255.0.1 0.0.0.0 area 0
! P1 et PE2 : même principe
```
**2. iBGP entre loopbacks (full-mesh ; ici PE1 ↔ PE2)**
```
! PE1
router bgp 65000
 bgp router-id 10.255.0.1
 neighbor 10.255.0.3 remote-as 65000
 neighbor 10.255.0.3 update-source loopback0
 neighbor 10.255.0.3 next-hop-self
! PE2 : symétrique
```
**3. eBGP avec le client A**
```
! PE1
router bgp 65000
 neighbor 192.0.2.2 remote-as 65010
 neighbor 192.0.2.2 prefix-list CLIENT-A-IN in
 neighbor 192.0.2.2 maximum-prefix 10 80
ip prefix-list CLIENT-A-IN seq 5 permit 198.18.10.0/24
! CE-A
router bgp 65010
 neighbor 192.0.2.1 remote-as 65000
 network 198.18.10.0 mask 255.255.255.0
ip route 198.18.10.0 255.255.255.0 null0
```
**4. Client B** (PE2 ↔ CE-B) : idem avec `65020`, préfixe `198.18.20.0/24`.
**5. Vérifier**
```
show ip bgp summary
show ip bgp
show ip route bgp
ping 198.18.20.1 source 198.18.10.1     ! depuis CE-A
```
**6. Bonnes pratiques opérateur** : filtres entrants par client (prefix-list), `maximum-prefix`, pas de transit non voulu, MD5 sur les sessions (`neighbor X password ...`), BCP38 (anti-spoofing) en bordure client.
**7. Services** : DNS résolveur, NAT64/CGNAT si manque d'IPv4, DHCP/PPPoE côté accès.

## Option MPLS (si ton PT/IOS le supporte)
```
ip cef
mpls label protocol ldp
interface gig0/0
 mpls ip
show mpls ldp neighbor
show mpls forwarding-table
```
MPLS L3VPN (VRF + MP-BGP vpnv4) : voir [système 14](14-soc-mssp.md) pour les VRF.
