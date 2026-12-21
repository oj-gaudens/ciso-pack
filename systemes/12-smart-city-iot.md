# Système 12 — Smart city / IoT (éclairage, caméras, capteurs, parking)
[⬅ Catalogue](README.md)

**Objectif** : des milliers d'objets, un VLAN par usage, un broker central, aucun objet qui parle au LAN.

## VLAN
| VLAN | Usage | Réseau | Autorisé vers |
|------|-------|--------|---------------|
| 110 | ÉCLAIRAGE | 10.70.110.0/24 | Broker MQTT |
| 120 | CAMÉRAS | 10.70.120.0/24 | NVR (RTSP/HTTPS) |
| 130 | CAPTEURS (air, bruit…) | 10.70.130.0/24 | Broker MQTT |
| 140 | PARKING | 10.70.140.0/24 | Serveur parking |
| 200 | SERVEURS | 10.70.200.0/24 | — |
| 99 | MGMT | 10.70.99.0/24 | — |

Serveurs : Broker MQTT `10.70.200.10` · NVR `10.70.200.20` · Plateforme `10.70.200.30`.

## Étapes
**1. Architecture** : distribution par quartier (étoile étendue), fibre vers le cœur, PoE sur les accès (caméras/AP).
**2. VLAN + SVI + DHCP** (même modèle que [le campus](05-campus.md)), pools par VLAN, baux longs.
**3. Liste blanche IoT**
```
ip access-list extended IOT-SENSORS-IN
 permit udp any eq 68 any eq 67
 permit udp 10.70.0.0 0.0.255.255 host 10.70.200.10 eq 123
 permit tcp 10.70.110.0 0.0.0.255 host 10.70.200.10 eq 8883    ! MQTT chiffré
 permit tcp 10.70.130.0 0.0.0.255 host 10.70.200.10 eq 8883
 deny ip any any log
interface vlan 110
 ip access-group IOT-SENSORS-IN in
interface vlan 130
 ip access-group IOT-SENSORS-IN in
ip access-list extended CAM-IN
 permit udp any eq 68 any eq 67
 permit tcp 10.70.120.0 0.0.0.255 host 10.70.200.20 eq 554
 permit tcp 10.70.120.0 0.0.0.255 host 10.70.200.20 eq 443
 deny ip any any log
interface vlan 120
 ip access-group CAM-IN in
```
**4. Packet Tracer** : utiliser *Home Gateway* / *IoT Server* (onglet Services > IoT) pour enregistrer des objets (capteurs, lampes) et créer des conditions (« si mouvement alors allumer »).
**5. Qualité de service** : vidéo en AF41, capteurs en best-effort ([QoS](../docs/16-voip-qos.md)).
**6. Sécurité** : mots de passe d'usine changés, MAC bloqués si inconnus (port-security / 802.1X MAB), pas d'accès Internet direct pour les objets, mises à jour via serveur interne.
**7. Supervision** : NetFlow par VLAN, alertes sur objet qui contacte une destination inconnue.
**8. Réseaux radio longue portée** (LoRaWAN, NB-IoT) : passerelles → serveur réseau → broker, hors Packet Tracer.

## Tests
Capteur → broker:8883 ✅ · capteur → PC mairie ❌ · caméra → Internet ❌ · caméra → NVR ✅.
