# Système 10 — Hôtel / lieu public
[⬅ Catalogue](README.md)

**Objectif** : chambres isolées entre elles, Wi-Fi client avec débit limité, réseau de gestion séparé.

## VLAN
| VLAN | Usage | Réseau |
|------|-------|--------|
| 10 | Réception / back-office | 10.50.10.0/24 |
| 20 | Wi-Fi clients (par étage via isolation) | 10.50.20.0/22 |
| 30 | Téléphonie chambres | 10.50.30.0/24 |
| 40 | Serveurs (PMS, caisse) | 10.50.40.0/24 |
| 50 | Vidéosurveillance | 10.50.50.0/24 |
| 99 | MGMT | 10.50.99.0/24 |

## Étapes
**1. Cœur + accès par étage** : 1 switch d'accès par étage, uplink en trunk vers le cœur ([étoile étendue](../docs/04-topologies.md#etoile-etendue)).
**2. Isolation des clients entre eux** (aucun client ne voit un autre client) :
```
interface range fa0/1 - 24
 switchport mode access
 switchport access vlan 20
 switchport protected              ! ports protégés : pas de trafic entre eux
```
Ou Private VLAN ([config](../docs/14-securite-hardening.md#segmentation)).
**3. DHCP clients** : bail court + large pool
```
ip dhcp pool CLIENTS
 network 10.50.20.0 255.255.252.0
 default-router 10.50.20.1
 dns-server 8.8.8.8
 lease 0 4
```
**4. Limiter le débit par client (police par VLAN, 20 Mb/s total ici)**
```
class-map match-all CLIENTS
 match access-group 101
access-list 101 permit ip 10.50.20.0 0.0.3.255 any
policy-map LIMITE
 class CLIENTS
  police 20000000 conform-action transmit exceed-action drop
interface gig0/0
 service-policy input LIMITE
```
**5. Accès internet seulement** : ACL VLAN 20 — deny vers `10.0.0.0/8`, autoriser web/DNS (voir [ACL invités](../configs/CORE-SW1.txt)).
**6. Portail captif (hors PT)** : pfSense + captive portal, ou contrôleur Wi-Fi (voucher/code chambre). Conserver les logs (obligation légale de conservation).
**7. Wi-Fi** : 1 AP par zone, SSID `Hotel-Guest`, bande 5 GHz préférée, canaux non chevauchants (1/6/11).
**8. Téléphones chambres** : VLAN voix + CME ([VoIP](../docs/16-voip-qos.md)).
**9. Back-office** : VLAN séparé, accès au PMS (serveur) seulement.

## Tests
Chambre 1 → ping chambre 2 ❌ · client → Internet ✅ · client → PMS ❌ · débit limité.
