# Système 7 — Banque (siège + agences, hub-and-spoke chiffré)
[⬅ Catalogue](README.md)

**Objectif** : agences reliées au siège par VPN, segmentation des données sensibles (cartes), traçabilité totale.

## Schéma
```
        [AGENCE1]──┐                 ┌──[DC-PRINCIPAL]
        [AGENCE2]──┼── INTERNET/WAN ─┤        │ HUB1
        [AGENCE3]──┘                 └──[DC-SECOURS]  HUB2
```
## Adressage
Siège `10.100.0.0/16` · Agence N `10.N.0.0/16` (N=1..) · Tunnels `10.255.N.0/30` (HUB1) et `10.254.N.0/30` (HUB2).

## Zones du siège
| Zone | Réseau | Contenu |
|------|--------|---------|
| USERS | 10.100.10.0/24 | Employés |
| CARD-DATA | 10.100.50.0/24 | Systèmes données de cartes (périmètre PCI) |
| DMZ | 172.16.10.0/24 | Banque en ligne (frontal) |
| MGMT | 10.100.99.0/24 | Administration |
| ATM | 10.100.60.0/24 | Distributeurs |

## Étapes
**1. Underlay** : chaque agence a un routeur avec accès WAN ; le siège a 2 routeurs hub (2 FAI).
**2. Tunnel GRE chiffré IPsec agence → HUB1 (principal)**
```
! HUB1
crypto isakmp policy 10
 encryption aes 256
 hash sha256
 authentication pre-share
 group 14
crypto isakmp key <CLE-LONGUE> address 0.0.0.0 0.0.0.0
crypto ipsec transform-set TS esp-aes 256 esp-sha256-hmac
 mode transport
crypto ipsec profile PROF
 set transform-set TS
interface tunnel 1
 ip address 10.255.1.1 255.255.255.252
 tunnel source gig0/0
 tunnel destination 198.51.100.11
 tunnel protection ipsec profile PROF
! AGENCE1 (miroir)
interface tunnel 1
 ip address 10.255.1.2 255.255.255.252
 tunnel source gig0/0
 tunnel destination 203.0.113.1
 tunnel protection ipsec profile PROF
```
> Si `sha256`/`group 14` sont refusés en Packet Tracer, utiliser `hash sha` et `group 5` (version lab).
**3. Routage dynamique sur les tunnels (EIGRP)**
```
router eigrp 100
 network 10.255.1.0 0.0.0.3
 network 10.1.0.0 0.0.255.255
 no auto-summary
 passive-interface default
 no passive-interface tunnel 1
```
**4. Second tunnel vers HUB2 (secours)** : même principe sur `tunnel 2`, avec une métrique moins bonne :
```
interface tunnel 2
 delay 2000
```
**5. Segmentation du siège (pare-feu interne)** : USERS → CARD-DATA seulement sur les ports applicatifs précis ; ATM → CARD-DATA seulement le port transactionnel ; DMZ → CARD-DATA via 1 flux ; **rien** de CARD-DATA vers Internet.
```
ip access-list extended CARD-IN
 permit tcp 10.100.60.0 0.0.0.255 host 10.100.50.10 eq 8583
 permit tcp 172.16.10.0 0.0.0.255 host 10.100.50.10 eq 443
 permit tcp 10.100.99.0 0.0.0.255 10.100.50.0 0.0.0.255 eq 22
 deny ip any any log
interface vlan 50
 ip access-group CARD-IN out
```
**6. AAA fort** : TACACS+ (commandes journalisées par utilisateur), MFA pour l'admin ([AAA](../docs/14-securite-hardening.md#aaa)).
**7. Journalisation** : syslog + NTP + archive des configs ; rétention longue, intégrité des logs ; SOC 24/7 ([SOC](../docs/15-supervision-soc.md)).
**8. Accès agences** : 802.1X, port-security, VLAN guichet / back-office / DAB séparés, Wi-Fi clients isolé.
**9. Tests** : couper HUB1 → bascule HUB2 · agence → CARD-DATA ❌ (sauf flux autorisés) · `show crypto ipsec sa`.

## Rappels de conformité
PCI-DSS (cartes), RGPD (données personnelles), DORA/NIS2 (résilience) : segmentation, chiffrement, journaux, tests réguliers.
