# 🏗️ Catalogue des systèmes complets (étape par étape)
[⬅ Sommaire du repo](../README.md)

Chaque système = un réseau complet, du schéma aux tests, avec les commandes dans l'ordre. Commence par la [méthode universelle](00-methode.md).

## Index cliquable
| # | Système | Niveau | Ce que tu apprends |
|---|---------|--------|--------------------|
| 0 | [Méthode universelle](00-methode.md) | ⭐ | Les 10 étapes pour tout construire |
| 1 | [Maison / SOHO](01-soho.md) | ⭐ | NAT, DHCP, Wi-Fi, isolation invités/IoT |
| 2 | [TPE / PME](02-pme.md) | ⭐⭐ | VLAN, router-on-a-stick, ACL, SSH |
| 3 | [PME + DMZ + pare-feu](03-pme-dmz.md) | ⭐⭐⭐ | DMZ (ACL, ZBF, ASA) |
| 4 | [École / lycée](04-ecole.md) | ⭐⭐ | Horaires (time-range), filtrage, salles |
| 5 | [Campus universitaire](05-campus.md) | ⭐⭐⭐ | OSPF multi-area, stub, 3 couches |
| 6 | [Hôpital](06-hopital.md) | ⭐⭐⭐⭐ | Haute dispo, IoMT, listes blanches |
| 7 | [Banque](07-banque.md) | ⭐⭐⭐⭐ | GRE/IPsec, EIGRP, zones PCI |
| 8 | [Datacenter spine-leaf](08-datacenter.md) | ⭐⭐⭐⭐ | L3 partout, ECMP, VXLAN (concept) |
| 9 | [FAI / opérateur](09-fai-operateur.md) | ⭐⭐⭐⭐⭐ | iBGP/eBGP, filtres, MPLS |
| 10 | [Hôtel / lieu public](10-hotel.md) | ⭐⭐ | Isolation clients, police de débit |
| 11 | [Industrie / SCADA](11-industrie-scada.md) | ⭐⭐⭐⭐ | Modèle Purdue, Modbus, DMZ industrielle |
| 12 | [Smart city / IoT](12-smart-city-iot.md) | ⭐⭐⭐ | VLAN par usage, MQTT, caméras |
| 13 | [Cloud hybride](13-cloud-hybride.md) | ⭐⭐⭐⭐ | VPN + BGP, VPC simulé |
| 14 | [SOC / MSSP multi-clients](14-soc-mssp.md) | ⭐⭐⭐⭐⭐ | VRF-lite, OOB, jump host |
| 15 | [Multi-sites + double FAI](15-multisite-dual-isp.md) | ⭐⭐⭐⭐ | IP SLA, PBR, bascule auto |
| 16 | [Cyber range attaque/défense](16-cyber-range.md) | ⭐⭐⭐⭐ | Red/Blue team, Suricata, Wazuh |

## Parcours conseillé
`1 → 2 → 4 → 3 → 10 → 5 → 12 → 15 → 6 → 7 → 11 → 13 → 8 → 9 → 14 → 16`

## Tableau de choix rapide
| Je veux apprendre… | Système |
|--------------------|---------|
| Les bases (CCNA) | 1, 2, 4, 5 |
| La sécurité / cyber | 3, 6, 7, 11, 14, 16 |
| Le WAN / opérateur | 9, 13, 15 |
| L'infra moderne | 8, 12, 13 |
| Le SOC / blue team | 14, 16 + [chapitre 15](../docs/15-supervision-soc.md) |

## Outils
- [VLSM](../scripts/vlsm.py) : `python3 scripts/vlsm.py 192.168.10.0/24 A=100 B=50 C=20`
- [Générateur de configs](../scripts/gen_config.py) + [exemple YAML](exemple-pme.yaml)
- [Templates](../templates/ip-plan.csv)
