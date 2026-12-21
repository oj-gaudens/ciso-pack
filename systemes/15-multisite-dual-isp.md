# Système 15 — Multi-sites, double FAI, bascule automatique (SD-WAN « maison »)
[⬅ Catalogue](README.md)

**Objectif** : 3 sites, 2 FAI chacun, voix sur le meilleur lien, bascule en cas de panne.

## Schéma
```
        [SITE-B]                         [SITE-C]
           │ ISP1 ═══ ISP2                  │ ISP1 ═══ ISP2
           └────────── [SITE-A siège, double routeur HSRP] ──────────┘
```
## Étapes
**1. Double sortie Internet (site siège)**
```
interface gig0/0
 description ISP1
 ip address 198.51.100.2 255.255.255.252
interface gig0/1
 description ISP2
 ip address 203.0.113.2 255.255.255.252
ip sla 1
 icmp-echo 198.51.100.1 source-interface gig0/0
 frequency 5
ip sla schedule 1 life forever start-time now
ip sla 2
 icmp-echo 203.0.113.1 source-interface gig0/1
 frequency 5
ip sla schedule 2 life forever start-time now
track 1 ip sla 1 reachability
track 2 ip sla 2 reachability
ip route 0.0.0.0 0.0.0.0 198.51.100.1 1 track 1
ip route 0.0.0.0 0.0.0.0 203.0.113.1 10 track 2
```
**2. NAT sur les deux sorties**
```
access-list 1 permit 10.0.0.0 0.255.255.255
ip nat inside source list 1 interface gig0/0 overload
ip nat inside source route-map NAT-ISP2 interface gig0/1 overload
route-map NAT-ISP2 permit 10
 match ip address 1
 match interface gig0/1
```
**3. Politique de routage : la voix par ISP1, le reste par ISP2 (PBR)**
```
access-list 120 permit udp any any range 16384 32767
access-list 120 permit udp any any eq 5060
route-map VOIX-ISP1 permit 10
 match ip address 120
 set ip next-hop verify-availability 198.51.100.1 1 track 1
interface gig0/2
 description LAN
 ip policy route-map VOIX-ISP1
```
**4. Tunnels inter-sites sur chaque FAI** : `tunnel1` via ISP1, `tunnel2` via ISP2, chiffrés ([IPsec](../docs/07-wan-vpn.md)).
**5. Routage dynamique sur les tunnels (EIGRP/OSPF)** avec coût moindre sur `tunnel1` ; la panne d'ISP1 fait basculer sur `tunnel2`.
```
interface tunnel 1
 bandwidth 100000
 delay 10
interface tunnel 2
 bandwidth 20000
 delay 100
```
**6. Passerelle redondante (HSRP)** sur le LAN du siège : 2 routeurs, `standby 1 track 1 decrement 30`.
**7. QoS WAN** : priorité voix ([QoS](../docs/16-voip-qos.md)), shaping selon le débit réel.
**8. Supervision** : `show ip sla statistics`, `show track`, journaux de bascule.
**9. Tests** : couper ISP1 → `show ip route` montre la route ISP2, appels voix continuent (reconnexion) · remettre ISP1 → retour automatique.
