# 🌐 Cisco Packet Tracer — Guide complet des commandes & topologies

Aide-mémoire de **toutes les commandes** routeur / switch / pare-feu et de **toutes les topologies** réseau, avec configs prêtes à copier-coller dans Packet Tracer.

> Chaque lien du sommaire est cliquable et t'amène directement à la section.

---

## 🧭 CISO PACK — base de connaissances (en construction)

[01-RESEAU](01-RESEAU/README.md) · [02-SECURITE](02-SECURITE/README.md) · [03-SYSTEMES](03-SYSTEMES/README.md) · [04-VIRTUALISATION](04-VIRTUALISATION/README.md) · [05-CLOUD](05-CLOUD/README.md) · [06-SOC](06-SOC/README.md) · [07-PENTEST](07-PENTEST/README.md) · [08-FORENSIC](08-FORENSIC/README.md) · [09-DEVSECOPS](09-DEVSECOPS/README.md) · [10-IOT-OT-SCADA](10-IOT-OT-SCADA/README.md) · [11-ARCHITECTURES](11-ARCHITECTURES/README.md) · [12-SYSTEMES-ENTREPRISE](12-SYSTEMES-ENTREPRISE/README.md) · [13-TOPOLOGIES](13-TOPOLOGIES/README.md) · [14-LABS](14-LABS/README.md) · [15-SCRIPTS](15-SCRIPTS/README.md) · [16-CONFIGURATIONS](16-CONFIGURATIONS/README.md) · [17-DOCUMENTATION](17-DOCUMENTATION/README.md) · [18-RUNBOOKS](18-RUNBOOKS/README.md) · [19-EXAMENS-ET-CERTIFICATIONS](19-EXAMENS-ET-CERTIFICATIONS/README.md)

**Chapitres complets** : [VLAN](01-RESEAU/01-vlan-trunk-inter-vlan.md) · [Spanning Tree (Rapid PVST+)](01-RESEAU/02-stp.md) · [EtherChannel LACP](01-RESEAU/03-etherchannel.md) · [OSPFv2 à une seule zone](01-RESEAU/04-ospf.md) · [NAT, PAT et publication d'un serveur](01-RESEAU/05-nat.md) · [ACL étendues](01-RESEAU/06-acl.md)

**Parcours** : débutant ([CLI](docs/01-bases-cli.md) → [VLAN](01-RESEAU/01-vlan-trunk-inter-vlan.md) → [Lab 01](14-LABS/lab-01-vlan.md)) · intermédiaire ([Routeur](docs/03-routeur.md) → [DMZ](docs/05-dmz-firewall.md)) · avancé ([Architecture](docs/12-architecture-entreprise.md) → [SOC](docs/15-supervision-soc.md)) · ingénieur ([Multi-sites](systemes/15-multisite-dual-isp.md) → [Automatisation](docs/18-automatisation.md))

[Audit](17-DOCUMENTATION/AUDIT.md) · [Feuille de route](17-DOCUMENTATION/ROADMAP.md) · [Journal](17-DOCUMENTATION/CHANGELOG.md)

---

## 📑 Sommaire principal

| # | Chapitre | Contenu |
|---|----------|---------|
| 1 | [Bases du CLI Cisco](docs/01-bases-cli.md) | Modes, navigation, sauvegarde, mots de passe |
| 2 | [Commandes Switch](docs/02-switch.md) | VLAN, trunk, STP, EtherChannel, sécurité des ports |
| 3 | [Commandes Routeur](docs/03-routeur.md) | Interfaces, routage statique/dynamique, DHCP, NAT, HSRP |
| 4 | [Toutes les topologies](docs/04-topologies.md) | Bus, étoile, anneau, maillée, arbre, hybride… |
| 5 | [DMZ & Pare-feu](docs/05-dmz-firewall.md) | ACL, DMZ, ZBF, ASA |
| 6 | [Web & Internet](docs/06-web-internet.md) | Serveurs HTTP/DNS/DHCP/FTP/Mail, simulation FAI, NAT |
| 7 | [WAN & VPN](docs/07-wan-vpn.md) | PPP, GRE, IPsec, BGP |
| 8 | [IPv6](docs/08-ipv6.md) | Adressage, routage, DHCPv6 |
| 9 | [Wi-Fi](docs/09-wifi.md) | WLC, AP, WPA2 |
| 10 | [Dépannage](docs/10-depannage.md) | show / debug / ping / traceroute |
| 11 | [Aide-mémoire express](docs/11-cheatsheet.md) | Les 60 commandes essentielles |
| 12 | [Architecture d'entreprise CYBERCORP](docs/12-architecture-entreprise.md) | Schéma, VLAN, adressage, flux, tests |
| 13 | [Configs par équipement](docs/13-configs-equipements.md) | 9 configs prêtes à coller |
| 14 | [Sécurité & hardening](docs/14-securite-hardening.md) | Baseline, AAA, SNMPv3, attaques/défenses, 802.1X |
| 15 | [Supervision & SOC](docs/15-supervision-soc.md) | Syslog, NTP, NetFlow, SPAN, IDS/IPS |
| 16 | [VoIP & QoS](docs/16-voip-qos.md) | Téléphonie CME, DSCP |
| 17 | [Services & serveurs](docs/17-services-serveurs.md) | DHCP/DNS/AAA/Mail, équivalent Linux, AD |
| 18 | [Automatisation](docs/18-automatisation.md) | Scripts Python, Ansible, sauvegardes |
| 19 | [Labs & exercices](docs/19-labs-exercices.md) | 12 labs progressifs |
| 20 | [Sous-réseaux & VLSM](docs/20-sous-reseaux.md) | Calcul IP |
| 21 | [Références](docs/21-references.md) | Ports, distances admin, câbles |
| 22 | [Glossaire](docs/22-glossaire.md) | Termes réseau/cyber |
| 23 | [Runbooks & incidents](docs/23-runbooks.md) | Réponse à incident, changements, DR |
| 24 | [Catalogue des 16 systèmes complets](systemes/README.md) | Maison, PME, école, campus, hôpital, banque, datacenter, FAI, hôtel, SCADA, IoT, cloud, SOC, multi-sites, cyber range |

---

## 🗺️ Sommaire détaillé — accès direct

### Topologies ([chapitre 4](docs/04-topologies.md))
- [Bus](docs/04-topologies.md#bus)
- [Étoile (Star)](docs/04-topologies.md#etoile)
- [Étoile étendue (Extended Star)](docs/04-topologies.md#etoile-etendue)
- [Anneau (Ring)](docs/04-topologies.md#anneau)
- [Double anneau (Dual Ring)](docs/04-topologies.md#double-anneau)
- [Maillée complète (Full Mesh)](docs/04-topologies.md#full-mesh)
- [Maillée partielle (Partial Mesh)](docs/04-topologies.md#partial-mesh)
- [Arbre (Tree)](docs/04-topologies.md#arbre)
- [Point à point](docs/04-topologies.md#point-a-point)
- [Hub-and-Spoke](docs/04-topologies.md#hub-spoke)
- [Daisy chain (en guirlande)](docs/04-topologies.md#daisy-chain)
- [Hybride](docs/04-topologies.md#hybride)
- [Hiérarchique 3 couches (Core/Distribution/Access)](docs/04-topologies.md#3-couches)
- [Collapsed Core (2 couches)](docs/04-topologies.md#collapsed-core)
- [Spine-Leaf](docs/04-topologies.md#spine-leaf)
- [Router-on-a-stick](docs/04-topologies.md#router-on-a-stick)
- [Switch multicouche (SVI)](docs/04-topologies.md#svi)
- [Dual-homed / Redondance FAI](docs/04-topologies.md#dual-homed)
- [Campus multi-sites](docs/04-topologies.md#multi-sites)
- [Bus logique / Ligne (Line)](docs/04-topologies.md#ligne)
- [Cellulaire / Sans fil (Wi-Fi)](docs/04-topologies.md#sans-fil)
- [Topologies imaginaires / exotiques](docs/04-topologies.md#exotiques)
- [Tableau comparatif](docs/04-topologies.md#comparatif)

### Switch ([chapitre 2](docs/02-switch.md))
- [Config de base](docs/02-switch.md#base) · [VLAN](docs/02-switch.md#vlan) · [Trunk](docs/02-switch.md#trunk) · [VTP](docs/02-switch.md#vtp) · [STP](docs/02-switch.md#stp) · [EtherChannel](docs/02-switch.md#etherchannel) · [Port-security](docs/02-switch.md#port-security) · [DHCP snooping / DAI](docs/02-switch.md#snooping) · [Switch L3](docs/02-switch.md#l3)

### Routeur ([chapitre 3](docs/03-routeur.md))
- [Config de base](docs/03-routeur.md#base) · [Routes statiques](docs/03-routeur.md#statique) · [RIP](docs/03-routeur.md#rip) · [EIGRP](docs/03-routeur.md#eigrp) · [OSPF](docs/03-routeur.md#ospf) · [DHCP](docs/03-routeur.md#dhcp) · [NAT/PAT](docs/03-routeur.md#nat) · [HSRP](docs/03-routeur.md#hsrp) · [SSH](docs/03-routeur.md#ssh) · [ACL](docs/03-routeur.md#acl)

### DMZ & pare-feu ([chapitre 5](docs/05-dmz-firewall.md))
- [Schéma DMZ](docs/05-dmz-firewall.md#schema) · [DMZ avec ACL sur routeur](docs/05-dmz-firewall.md#dmz-acl) · [Zone-Based Firewall](docs/05-dmz-firewall.md#zbf) · [Cisco ASA](docs/05-dmz-firewall.md#asa) · [Double pare-feu](docs/05-dmz-firewall.md#double-fw)

### Web & Internet ([chapitre 6](docs/06-web-internet.md))
- [Serveurs](docs/06-web-internet.md#serveurs) · [Simuler Internet](docs/06-web-internet.md#internet) · [NAT vers Internet](docs/06-web-internet.md#nat-internet) · [Publier un site (port forwarding)](docs/06-web-internet.md#publier)

---

## 🏢 Entreprise complète — accès direct (v2)

### Architecture ([chapitre 12](docs/12-architecture-entreprise.md))
[Schéma](docs/12-architecture-entreprise.md#schema) · [Équipements](docs/12-architecture-entreprise.md#equipements) · [Plan de VLAN](docs/12-architecture-entreprise.md#vlan) · [Adressage](docs/12-architecture-entreprise.md#adressage) · [Matrice de flux](docs/12-architecture-entreprise.md#flux) · [Ordre de construction](docs/12-architecture-entreprise.md#ordre) · [Tests](docs/12-architecture-entreprise.md#tests)

### Configs prêtes à coller ([dossier configs](configs/README.md))
[ISP-R](configs/ISP-R.txt) · [EDGE-R1](configs/EDGE-R1.txt) · [FW-ASA](configs/FW-ASA.txt) · [CORE-SW1](configs/CORE-SW1.txt) · [CORE-SW2](configs/CORE-SW2.txt) · [ACC-SW1](configs/ACC-SW1.txt) · [DMZ-SW](configs/DMZ-SW.txt) · [BR-R1](configs/BR-R1.txt) · [BR-SW1](configs/BR-SW1.txt)

### Sécurité ([chapitre 14](docs/14-securite-hardening.md))
[Baseline](docs/14-securite-hardening.md#baseline) · [AAA](docs/14-securite-hardening.md#aaa) · [SNMPv3](docs/14-securite-hardening.md#snmp) · [Attaques & défenses](docs/14-securite-hardening.md#attaques) · [802.1X](docs/14-securite-hardening.md#dot1x) · [Segmentation](docs/14-securite-hardening.md#segmentation) · [Checklist d'audit](docs/14-securite-hardening.md#audit)

### SOC ([chapitre 15](docs/15-supervision-soc.md))
[Syslog](docs/15-supervision-soc.md#syslog) · [NTP](docs/15-supervision-soc.md#ntp) · [NetFlow](docs/15-supervision-soc.md#netflow) · [SPAN](docs/15-supervision-soc.md#span) · [IP SLA](docs/15-supervision-soc.md#ipsla) · [IDS/IPS](docs/15-supervision-soc.md#ids) · [Détection](docs/15-supervision-soc.md#detection) · [Rôles](docs/15-supervision-soc.md#roles)

### Serveurs ([chapitre 17](docs/17-services-serveurs.md))
[Plan](docs/17-services-serveurs.md#plan) · [Packet Tracer](docs/17-services-serveurs.md#pt) · [Linux réel](docs/17-services-serveurs.md#linux) · [Active Directory](docs/17-services-serveurs.md#ad)

### Labs ([chapitre 19](docs/19-labs-exercices.md))
[Lab 1](docs/19-labs-exercices.md#lab1) · [2](docs/19-labs-exercices.md#lab2) · [3](docs/19-labs-exercices.md#lab3) · [4](docs/19-labs-exercices.md#lab4) · [5](docs/19-labs-exercices.md#lab5) · [6](docs/19-labs-exercices.md#lab6) · [7](docs/19-labs-exercices.md#lab7) · [8](docs/19-labs-exercices.md#lab8) · [9](docs/19-labs-exercices.md#lab9) · [10](docs/19-labs-exercices.md#lab10) · [11](docs/19-labs-exercices.md#lab11) · [12](docs/19-labs-exercices.md#lab12)

### Outils & modèles
- Scripts : [backup_configs.py](scripts/backup_configs.py) · [push_config.py](scripts/push_config.py) · [audit.py](scripts/audit.py) · [backup.yml](scripts/backup.yml) · [inventory.yaml](scripts/inventory.yaml)
- Templates : [change-request](templates/change-request.md) · [incident-report](templates/incident-report.md) · [ip-plan.csv](templates/ip-plan.csv) · [vlan-plan.csv](templates/vlan-plan.csv) · [inventory.csv](templates/inventory.csv)

---

## 🏗️ Systèmes complets étape par étape (v3) — accès direct
[Catalogue](systemes/README.md) · [Méthode universelle](systemes/00-methode.md)

1. [Maison / SOHO](systemes/01-soho.md) · 2. [TPE/PME](systemes/02-pme.md) · 3. [PME + DMZ](systemes/03-pme-dmz.md) · 4. [École](systemes/04-ecole.md) · 5. [Campus](systemes/05-campus.md) · 6. [Hôpital](systemes/06-hopital.md) · 7. [Banque](systemes/07-banque.md) · 8. [Datacenter](systemes/08-datacenter.md) · 9. [FAI](systemes/09-fai-operateur.md) · 10. [Hôtel](systemes/10-hotel.md) · 11. [Industrie/SCADA](systemes/11-industrie-scada.md) · 12. [Smart city/IoT](systemes/12-smart-city-iot.md) · 13. [Cloud hybride](systemes/13-cloud-hybride.md) · 14. [SOC/MSSP](systemes/14-soc-mssp.md) · 15. [Multi-sites double FAI](systemes/15-multisite-dual-isp.md) · 16. [Cyber range](systemes/16-cyber-range.md)

Outils : [vlsm.py](scripts/vlsm.py) · [gen_config.py](scripts/gen_config.py) · [exemple YAML](systemes/exemple-pme.yaml)

## 🗂️ Arborescence du repo
```
cisco-packet-tracer-guide/
├── README.md              ← sommaire cliquable
├── docs/                  ← 23 chapitres
├── systemes/              ← 16 systèmes complets étape par étape
├── configs/               ← configs par équipement (CYBERCORP)
├── scripts/               ← Python (Netmiko) + Ansible
├── templates/             ← CSV + modèles de documents
└── LICENSE
```

---

## 🚀 Utilisation
1. Ouvre Packet Tracer, construis la topologie voulue.
2. Va dans l'onglet **CLI** de l'équipement.
3. Copie-colle les blocs de commandes (adapte IP / noms).

## 📌 Conventions
- `R1#` = mode privilégié · `R1(config)#` = mode config global · `<...>` = à remplacer.
- Plan d'adressage type : `192.168.X.0/24`, DMZ `172.16.0.0/24`, FAI `203.0.113.0/30`.

## 📜 Licence
MIT — libre d'utilisation.
