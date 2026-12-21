# Système 5 — Campus universitaire (multi-bâtiments, OSPF multi-area)
[⬅ Catalogue](README.md)

**Objectif** : 3 bâtiments reliés à un cœur ; routage hiérarchique avec résumés de routes.

## Schéma
```
                    [CORE-R]  (area 0)
                   /        \
        [ABR-A]──────────────[ABR-B]
         area 1                area 2
       Bâtiment A            Bâtiment B
       10.1.0.0/16           10.2.0.0/16
```
## Adressage
Liens cœur : `10.0.1.0/30` (CORE–ABR-A), `10.0.2.0/30` (CORE–ABR-B) · Bât. A : `10.1.0.0/16` · Bât. B : `10.2.0.0/16` · Loopbacks `10.255.0.x`.

## Étapes
**1. Câbler et adresser les liens P2P**, puis loopbacks :
```
! CORE-R
interface loopback0
 ip address 10.255.0.1 255.255.255.255
interface gig0/0
 ip address 10.0.1.1 255.255.255.252
interface gig0/1
 ip address 10.0.2.1 255.255.255.252
```
**2. OSPF**
```
! CORE-R
router ospf 1
 router-id 10.255.0.1
 network 10.0.1.0 0.0.0.3 area 0
 network 10.0.2.0 0.0.0.3 area 0
 network 10.255.0.1 0.0.0.0 area 0
! ABR-A : interface vers le cœur en area 0, LAN du bâtiment en area 1
router ospf 1
 router-id 10.255.0.2
 network 10.0.1.0 0.0.0.3 area 0
 network 10.1.0.0 0.0.255.255 area 1
 area 1 range 10.1.0.0 255.255.0.0
! ABR-B
router ospf 1
 router-id 10.255.0.3
 network 10.0.2.0 0.0.0.3 area 0
 network 10.2.0.0 0.0.255.255 area 2
 area 2 range 10.2.0.0 255.255.0.0
```
**3. Dans chaque bâtiment : 3 couches** (distribution L3 + accès) — voir [topologie 3 couches](../docs/04-topologies.md#3-couches). Les switchs de distribution du bâtiment A sont en area 1.
**4. Zones « stub » pour alléger** (sur tous les routeurs de l'area 1) :
```
router ospf 1
 area 1 stub
! sur l'ABR : area 1 stub no-summary  (totally stubby)
```
**5. Redondance** : 2 distributions par bâtiment, HSRP ([config type](../configs/CORE-SW1.txt)), EtherChannel entre elles.
**6. Internet** : sur CORE-R `ip route 0.0.0.0 0.0.0.0 <FAI>` + `default-information originate` dans OSPF.
**7. Wi-Fi campus** : WLC + AP légers ([Wi-Fi](../docs/09-wifi.md)), SSID `eduroam`-like en WPA2-Enterprise (RADIUS), invités isolés.
**8. Services** : DHCP centralisé (relais), DNS, serveurs pédagogiques, syslog/SOC.

## Vérifier
```
show ip ospf neighbor
show ip route ospf          ! sur CORE : voir 10.1.0.0/16 (O IA) et 10.2.0.0/16 (O IA)
show ip ospf database
```
## Piège
`area 1 range` doit être configuré sur l'**ABR** (pas sur les routeurs internes). Les deux côtés d'un lien OSPF doivent avoir la même area.
