# Système 11 — Industrie / SCADA (modèle Purdue)
[⬅ Catalogue](README.md)

**Objectif** : séparer l'informatique (IT) de la production (OT), ne laisser passer que les protocoles industriels nécessaires.

## Modèle Purdue
```
Niveau 5  Internet
Niveau 4  Réseau d'entreprise (IT)           10.0.0.0/16
          ────────── pare-feu IT/OT ──────────
Niveau 3.5 DMZ industrielle (jump host, historian miroir)   172.20.35.0/24
          ────────── pare-feu OT ─────────────
Niveau 3  Opérations (historian, MES)         10.200.30.0/24
Niveau 2  Supervision (SCADA, HMI)            10.200.20.0/24
Niveau 1  Contrôle (automates PLC)            10.200.10.0/24
Niveau 0  Terrain (capteurs, actionneurs)
```
## Étapes
**1. Zones OT (switch L3 OT)**
```
vlan 10
 name PLC
vlan 20
 name SCADA-HMI
vlan 30
 name HISTORIAN-MES
vlan 99
 name MGMT-OT
ip routing
interface vlan 10
 ip address 10.200.10.1 255.255.255.0
interface vlan 20
 ip address 10.200.20.1 255.255.255.0
interface vlan 30
 ip address 10.200.30.1 255.255.255.0
```
**2. Seuls les flux industriels (liste blanche)**
```
ip access-list extended PLC-IN
 permit tcp 10.200.20.0 0.0.0.255 10.200.10.0 0.0.0.255 eq 502     ! Modbus/TCP depuis HMI
 permit tcp 10.200.20.0 0.0.0.255 10.200.10.0 0.0.0.255 eq 4840    ! OPC UA
 permit tcp 10.200.20.0 0.0.0.255 10.200.10.0 0.0.0.255 eq 44818   ! EtherNet/IP
 deny ip any any log
interface vlan 10
 ip access-group PLC-IN out
```
**3. Pare-feu IT/OT (ASA)** : aucun flux direct IT→OT. L'IT n'accède qu'à la DMZ 3.5 (historian miroir en lecture), l'OT ne peut **pas** initier de connexion vers l'IT.
```
access-list IT-TO-DMZ extended permit tcp 10.0.0.0 255.255.0.0 host 172.20.35.10 eq 443
access-list IT-TO-DMZ extended deny ip any any log
access-list OT-TO-DMZ extended permit tcp host 10.200.30.10 host 172.20.35.10 eq 5432
access-list OT-TO-DMZ extended deny ip any any log
```
**4. Accès distant** : uniquement via **jump host** en DMZ 3.5 (MFA), jamais de VPN direct vers l'automate.
**5. Maintenance** : laptop de maintenance sur VLAN dédié, scanné avant connexion, ports USB désactivés.
**6. Supervision passive** : sonde IDS industrielle (Zeek/Suricata avec règles Modbus) sur un port SPAN ([SPAN](../docs/15-supervision-soc.md#span)).
**7. Redondance** : anneau de switchs industriels (RSTP/ring), alimentation double.
**8. Tests** : IT → PLC ❌ · HMI → PLC:502 ✅ · HMI → PLC:22 ❌ · jump host → HMI ✅.

## Règles d'or OT
Disponibilité > confidentialité · patcher rarement mais segmenter fort · aucun accès Internet direct côté OT · inventaire de tous les automates.
