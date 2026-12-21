# Système 14 — SOC / MSSP (superviser plusieurs clients isolés)
[⬅ Catalogue](README.md)

**Objectif** : un centre de sécurité qui supervise plusieurs entreprises sans jamais mélanger leur trafic (VRF-lite).

## Schéma
```
 CLIENT-A ═GRE/IPsec═╗                          ┌ SIEM (Wazuh/ELK)
 CLIENT-B ═GRE/IPsec═╬═ [SOC-GW VRF-lite] ══════╡ Collecteurs de logs par client
 CLIENT-C ═GRE/IPsec═╝                          ├ Jump host analystes (MFA)
                                                └ Réseau de gestion hors-bande (OOB)
```
## Étapes
**1. VRF par client sur la passerelle SOC**
```
ip vrf CLIENT-A
 rd 65000:1
ip vrf CLIENT-B
 rd 65000:2
interface gig0/1.101
 encapsulation dot1Q 101
 ip vrf forwarding CLIENT-A         ! à placer AVANT l'adresse IP
 ip address 10.1.255.1 255.255.255.252
interface gig0/1.102
 encapsulation dot1Q 102
 ip vrf forwarding CLIENT-B
 ip address 10.2.255.1 255.255.255.252
ip route vrf CLIENT-A 10.1.0.0 255.255.0.0 10.1.255.2
ip route vrf CLIENT-B 10.2.0.0 255.255.0.0 10.2.255.2
show ip route vrf CLIENT-A
ping vrf CLIENT-A 10.1.255.2
```
**2. Pas de recouvrement d'adresses entre clients ?** Les VRF le permettent : A et B peuvent utiliser le même `10.0.0.0/24`.
**3. Collecteur de logs par client** : un VLAN SOC par client, un collecteur syslog dédié (`10.1.200.10`, `10.2.200.10`), qui envoie vers le SIEM (séparation par index/tenant).
**4. Routage dynamique par VRF** (si besoin)
```
router ospf 10 vrf CLIENT-A
 network 10.1.255.0 0.0.0.3 area 0
```
**5. Accès des analystes** : via jump host + MFA uniquement ; chaque action journalisée (TACACS+ accounting).
**6. Réseau de gestion hors-bande (OOB)** : un switch dédié + console server, pour réparer même si le réseau principal tombe.
**7. Détection** : cas d'usage par client ([liste](../docs/15-supervision-soc.md#detection)), tableaux de bord, SLA de réponse.
**8. Gestion d'incident** : procédures ([runbooks](../docs/23-runbooks.md)), templates ([rapport](../templates/incident-report.md)), astreinte.
**9. Contrat/confidentialité** : séparation stricte des données clients, chiffrement des sauvegardes de logs, rétention définie par contrat.

## Tests
CLIENT-A ne peut pas pinger CLIENT-B ❌ · analyste → collecteur A ✅ (jump host) · coupure d'un client n'impacte pas les autres.
