# Système 2 — TPE/PME (50 personnes)
[⬅ Catalogue](README.md)

**Objectif** : 1 site, 4 services, serveur interne, Internet, sécurité de base.

## Schéma
```
Internet ── [ISP] ── [PME-R1] ══ trunk ══ [SW1] ── PC Admin / Prod / Serveur
                         (router-on-a-stick, NAT, DHCP, ACL)
```
## Adressage
| VLAN | Nom | Réseau | GW |
|------|-----|--------|----|
| 10 | ADMIN | 192.168.10.0/24 | .1 |
| 20 | PROD | 192.168.20.0/24 | .1 |
| 30 | SERVEURS | 192.168.30.0/24 | .1 |
| 99 | MGMT | 192.168.99.0/24 | .1 |
WAN : `203.0.113.0/30` (FAI .1 · PME .2). Serveur : `192.168.30.10`.

## Étapes
**1. Switch SW1**
```
hostname SW1
vlan 10
 name ADMIN
vlan 20
 name PROD
vlan 30
 name SERVEURS
vlan 99
 name MGMT
vlan 999
 name BLACKHOLE
interface gig0/1
 description TRUNK-ROUTEUR
 switchport mode trunk
 switchport trunk native vlan 999
interface range fa0/1 - 8
 switchport mode access
 switchport access vlan 10
interface range fa0/9 - 16
 switchport mode access
 switchport access vlan 20
interface range fa0/17 - 18
 switchport mode access
 switchport access vlan 30
interface range fa0/1 - 18
 spanning-tree portfast
 spanning-tree bpduguard enable
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
interface range fa0/19 - 24
 shutdown
 switchport access vlan 999
interface vlan 99
 ip address 192.168.99.2 255.255.255.0
 no shutdown
ip default-gateway 192.168.99.1
```
**2. Routeur PME-R1 — sous-interfaces**
```
hostname PME-R1
interface gig0/1
 no shutdown
interface gig0/1.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
 ip nat inside
interface gig0/1.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
 ip nat inside
interface gig0/1.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
 ip nat inside
interface gig0/1.99
 encapsulation dot1Q 99
 ip address 192.168.99.1 255.255.255.0
 ip nat inside
interface gig0/0
 ip address 203.0.113.2 255.255.255.252
 ip nat outside
 no shutdown
ip route 0.0.0.0 0.0.0.0 203.0.113.1
```
**3. DHCP, NAT**
```
ip dhcp excluded-address 192.168.10.1 192.168.10.20
ip dhcp excluded-address 192.168.20.1 192.168.20.20
ip dhcp pool ADMIN
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 192.168.30.10
ip dhcp pool PROD
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
 dns-server 192.168.30.10
access-list 1 permit 192.168.0.0 0.0.255.255
ip nat inside source list 1 interface gig0/0 overload
```
**4. Serveur interne** : IP 192.168.30.10, passerelle .1 ; services DNS (`intranet.pme.local → 192.168.30.10`), HTTP, FTP.
**5. ACL de segmentation**
```
ip access-list extended PROD-IN
 permit tcp 192.168.20.0 0.0.0.255 host 192.168.30.10 eq 80
 permit udp 192.168.20.0 0.0.0.255 host 192.168.30.10 eq 53
 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
 deny ip 192.168.20.0 0.0.0.255 192.168.99.0 0.0.0.255
 permit ip any any
interface gig0/1.20
 ip access-group PROD-IN in
```
**6. Admin sécurisée**
```
ip domain-name pme.local
username admin privilege 15 secret Pme#2026
crypto key generate rsa modulus 2048
ip ssh version 2
line vty 0 4
 login local
 transport input ssh
 access-class 5 in
access-list 5 permit 192.168.10.0 0.0.0.255
access-list 5 permit 192.168.99.0 0.0.0.255
```
**7. Sauvegarde** : `copy run tftp:` vers le serveur ; versionner (voir [automatisation](../docs/18-automatisation.md)).

## Tests
Admin → serveur web ✅ · Prod → Admin ❌ · tous → `ping 8.8.8.8` ✅ · `show ip nat translations` · `show port-security`.
## Évolutions
DMZ (voir [système 3](03-pme-dmz.md)) · VPN agence · Wi-Fi (VLAN 60) · double FAI ([système 15](15-multisite-dual-isp.md)).
