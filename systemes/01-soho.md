# Système 1 — Réseau domestique / SOHO (box + Wi-Fi + IoT)
[⬅ Catalogue](README.md)

**Objectif** : une famille/petit bureau, 1 Internet, Wi-Fi principal + invités + objets connectés isolés.

## Schéma
```
Internet ── [ISP] ── [BOX : routeur 1941] ──┬── [SW] ── PC / NAS / imprimante
                                             └── [AP Wi-Fi] ── SSID MAISON · INVITES · IOT
```
## Matériel Packet Tracer
Routeur 1941 (« box »), switch 2960, point d'accès, 2 PC, 1 smartphone, 1 objet IoT, serveur « ISP ».

## Adressage
| Réseau | Plage | VLAN |
|--------|-------|------|
| Maison | 192.168.1.0/24 | 10 |
| Invités | 192.168.20.0/24 | 20 |
| IoT | 192.168.30.0/24 | 30 |
| WAN | DHCP du FAI | — |

## Étapes
**1. Le FAI (serveur ou routeur ISP)** : pool DHCP côté WAN (ex. 203.0.113.0/24) avec passerelle `203.0.113.1`.

**2. La box — interfaces et DHCP côté WAN**
```
hostname BOX
no ip domain-lookup
interface gig0/0
 description WAN
 ip address dhcp
 ip nat outside
 no shutdown
interface gig0/1
 no shutdown
interface gig0/1.10
 encapsulation dot1Q 10
 ip address 192.168.1.1 255.255.255.0
 ip nat inside
interface gig0/1.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
 ip nat inside
interface gig0/1.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
 ip nat inside
```
**3. DHCP + NAT**
```
ip dhcp excluded-address 192.168.1.1 192.168.1.20
ip dhcp excluded-address 192.168.20.1 192.168.20.20
ip dhcp excluded-address 192.168.30.1 192.168.30.20
ip dhcp pool MAISON
 network 192.168.1.0 255.255.255.0
 default-router 192.168.1.1
 dns-server 8.8.8.8
ip dhcp pool INVITES
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
 dns-server 8.8.8.8
ip dhcp pool IOT
 network 192.168.30.0 255.255.255.0
 default-router 192.168.30.1
 dns-server 8.8.8.8
access-list 1 permit 192.168.0.0 0.0.255.255
ip nat inside source list 1 interface gig0/0 overload
```
**4. Switch** (trunk vers la box et vers l'AP)
```
vlan 10
 name MAISON
vlan 20
 name INVITES
vlan 30
 name IOT
interface gig0/1
 switchport mode trunk
interface fa0/24
 description AP
 switchport mode trunk
interface range fa0/1 - 8
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
```
**5. Isolation (invités et IoT n'accèdent qu'à Internet)**
```
ip access-list extended ISOLE
 deny ip 192.168.20.0 0.0.0.255 192.168.1.0 0.0.0.255
 deny ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255
 deny ip 192.168.30.0 0.0.0.255 192.168.1.0 0.0.0.255
 deny ip 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255
 permit ip any any
interface gig0/1.20
 ip access-group ISOLE in
interface gig0/1.30
 ip access-group ISOLE in
```
**6. Wi-Fi** : sur l'AP, SSID `MAISON` (WPA2-PSK), puis `INVITES`/`IOT` si l'AP gère plusieurs SSID/VLAN ; sinon 1 AP par VLAN.
**7. Sécurité minimale** : `enable secret`, SSH (voir [hardening](../docs/14-securite-hardening.md#baseline)), `no ip http server`.

## Tests
PC maison → ping IoT ❌ · invité → `ping 8.8.8.8` ✅ · invité → PC maison ❌ · IoT → Internet ✅.
## Pièges
`ip address dhcp` ne marche que si le FAI a un serveur DHCP · oublier `ip nat inside/outside` sur une sous-interface.
