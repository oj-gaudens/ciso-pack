# Système 6 — Hôpital (haute disponibilité + segmentation médicale)
[⬅ Catalogue](README.md)

**Objectif** : disponibilité 24/7, isolation des dispositifs médicaux (IoMT), dossier patient protégé.

## Zones
| VLAN | Zone | Réseau | Politique |
|------|------|--------|-----------|
| 10 | ADMIN | 10.30.10.0/24 | Bureautique |
| 20 | SOIGNANTS | 10.30.20.0/24 | Postes soins → dossier patient |
| 30 | IMAGERIE | 10.30.30.0/24 | Scanners/IRM ↔ PACS uniquement |
| 40 | IOMT | 10.30.40.0/24 | Pompes, moniteurs : **seulement** vers leur serveur |
| 50 | SERVEURS-DPI | 10.30.50.0/24 | Dossier patient, PACS |
| 60 | WIFI-SOIGNANTS | 10.30.60.0/24 | WPA2-Enterprise |
| 70 | WIFI-PATIENTS | 10.30.70.0/24 | Internet seul |
| 80 | SOC | 10.30.80.0/24 | Supervision |
| 99 | MGMT | 10.30.99.0/24 | Admin |

## Étapes
**1. Architecture** : 2 cœurs L3 + EtherChannel entre eux, chaque switch d'accès en double uplink, 2 routeurs/pare-feu vers 2 FAI. Copier la base de [CYBERCORP](../docs/12-architecture-entreprise.md) (HSRP, RSTP).
**2. Double uplink agrégé (accès ↔ cœurs)**
```
interface range gig0/1 - 2
 channel-group 1 mode active
interface port-channel 1
 switchport mode trunk
```
**3. Isolation IoMT (ACL sur la SVI du VLAN 40)**
```
ip access-list extended IOMT-IN
 permit udp any eq 68 any eq 67
 permit tcp 10.30.40.0 0.0.0.255 host 10.30.50.30 eq 2575    ! HL7 vers le serveur d'intégration
 permit tcp 10.30.40.0 0.0.0.255 host 10.30.50.30 eq 443
 permit udp 10.30.40.0 0.0.0.255 host 10.30.50.12 eq 123     ! NTP
 permit udp 10.30.40.0 0.0.0.255 host 10.30.50.10 eq 53
 deny ip any any log
interface vlan 40
 ip access-group IOMT-IN in
```
**4. Imagerie ↔ PACS**
```
ip access-list extended IMAGERIE-IN
 permit tcp 10.30.30.0 0.0.0.255 host 10.30.50.40 eq 104     ! DICOM
 permit tcp 10.30.30.0 0.0.0.255 host 10.30.50.40 eq 11112
 permit udp any eq 68 any eq 67
 deny ip any any log
interface vlan 30
 ip access-group IMAGERIE-IN in
```
**5. Dossier patient accessible seulement par les soignants**
```
ip access-list extended SERVEURS-DPI-IN
 permit tcp 10.30.20.0 0.0.0.255 host 10.30.50.20 eq 443
 permit tcp 10.30.60.0 0.0.0.255 host 10.30.50.20 eq 443
 permit tcp 10.30.99.0 0.0.0.255 any eq 22
 permit tcp 10.30.50.0 0.0.0.255 10.30.50.0 0.0.0.255 established
 deny ip any any log
interface vlan 50
 ip access-group SERVEURS-DPI-IN out
```
**6. Contrôle d'accès au port** : port-security + 802.1X/MAB pour les équipements (voir [802.1X](../docs/14-securite-hardening.md#dot1x)) ; désactiver tous les ports libres.
**7. Journalisation et SOC** : syslog + NetFlow ([SOC](../docs/15-supervision-soc.md)), alerte sur tout flux inattendu depuis VLAN 40.
**8. Continuité** : onduleurs, alimentation double, sauvegarde hors site, plan de reprise ([DR](../docs/23-runbooks.md)), mode dégradé papier.
**9. Tests de panne** : couper un cœur (HSRP), un lien (EtherChannel), un FAI (IP SLA) → les soins ne doivent pas être interrompus.

## À retenir
Le vrai risque : un dispositif ancien non patchable. Solution = **segmentation stricte + flux listés** (liste blanche), jamais de « permit any ».
