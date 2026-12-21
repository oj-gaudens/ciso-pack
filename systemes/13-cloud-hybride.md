# Système 13 — Cloud hybride (on-premise + cloud simulé)
[⬅ Catalogue](README.md)

**Objectif** : relier un site à un « cloud » (VPC simulé) en VPN, avec BGP et DNS partagé.

## Schéma
```
 [SITE ON-PREM 10.10.0.0/16] ── EDGE ═══ IPsec/GRE ═══ CLOUD-GW ── [VPC 10.200.0.0/16]
                                                                    ├ subnet public 10.200.1.0/24 (web)
                                                                    └ subnet privé  10.200.2.0/24 (appli/BDD)
```
## Étapes
**1. Simuler le cloud** : un routeur `CLOUD-GW` + 2 switchs (subnets public/privé) + serveurs. Le « FAI » entre les deux est un routeur.
**2. Tunnel IPsec/GRE** (modèle du [système 7](07-banque.md)) : `tunnel0` on-prem `10.255.255.1/30` ↔ cloud `10.255.255.2/30`.
**3. eBGP sur le tunnel**
```
! On-prem
router bgp 65001
 neighbor 10.255.255.2 remote-as 65100
 network 10.10.0.0 mask 255.255.0.0
! Cloud
router bgp 65100
 neighbor 10.255.255.1 remote-as 65001
 network 10.200.0.0 mask 255.255.0.0
```
**4. Sous-réseaux cloud** : public = web via NAT/IP publique ; privé = aucun accès Internet entrant, sortie via NAT gateway.
```
! CLOUD-GW
ip nat inside source list 1 interface gig0/0 overload
ip access-list extended PRIVE-IN
 permit tcp 10.200.1.0 0.0.0.255 10.200.2.0 0.0.0.255 eq 5432
 permit ip 10.10.0.0 0.0.255.255 10.200.2.0 0.0.0.255
 deny ip any any log
interface gig0/2
 ip access-group PRIVE-IN out
```
**5. DNS en horizon partagé (split-horizon)** : serveur DNS interne répond `app.entreprise.com → 10.200.1.10` ; DNS public répond l'IP publique.
**6. Sécurité cloud** (équivalents) : *Security Group* = ACL stateful par instance · *NACL* = ACL de sous-réseau · *Bastion* = jump host · IAM = AAA.
**7. Haute disponibilité** : 2 tunnels vers 2 passerelles cloud ; BGP choisit le meilleur (`local-preference`).
**8. Tests** : on-prem → 10.200.2.x ✅ · Internet → 10.200.2.x ❌ · coupure tunnel 1 → tunnel 2.

## En vrai
AWS Site-to-Site VPN / Direct Connect, Azure ExpressRoute, GCP Cloud VPN : mêmes concepts (IPsec/BGP). À tester gratuitement avec un VPS + WireGuard.
