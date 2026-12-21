# Méthode universelle pour construire N'IMPORTE QUEL système
[⬅ Catalogue](README.md) · [⬅ Sommaire](../README.md)

Chaque système du catalogue suit **les mêmes 10 étapes**. Apprends-les une fois, tu sais tout construire.

| # | Étape | Question à se poser | Livrable |
|---|-------|---------------------|----------|
| 1 | **Besoins** | Combien d'utilisateurs ? Quels services ? Quelle disponibilité ? | Cahier des charges |
| 2 | **Topologie** | Étoile, 3 couches, hub-and-spoke… ? ([topologies](../docs/04-topologies.md)) | Schéma |
| 3 | **Matériel** | Quels routeurs/switchs/pare-feu ? | Liste (inventory.csv) |
| 4 | **Adressage** | Combien de sous-réseaux ? VLSM ? ([calcul](../docs/20-sous-reseaux.md)) | ip-plan.csv |
| 5 | **VLAN / segmentation** | Qui doit être séparé de qui ? | vlan-plan.csv |
| 6 | **Couche 2** | Trunks, STP, EtherChannel, port-security | Configs switch |
| 7 | **Couche 3** | Routage statique/OSPF/BGP, HSRP, NAT | Configs routeur |
| 8 | **Services** | DHCP, DNS, web, mail, AAA, syslog | Serveurs |
| 9 | **Sécurité** | ACL, pare-feu, DMZ, hardening ([14](../docs/14-securite-hardening.md)) | Règles + checklist |
| 10 | **Tests & doc** | Ping, traceroute, pannes simulées, sauvegarde | Rapport |

## Outils du repo pour aller plus vite
```bash
python3 scripts/vlsm.py 192.168.10.0/24 A=100 B=50 C=20 P2P1=2 P2P2=2   # plan d'adressage VLSM
python3 scripts/gen_config.py systemes/exemple-pme.yaml                  # génère les configs switch + routeur
```

## Règles d'or
1. Une seule chose à la fois, puis `ping` pour vérifier.
2. Toujours : **L1 → L2 → L3 → services → sécurité**.
3. `copy run start` après chaque étape qui marche.
4. Noter chaque IP dans le plan **avant** de la taper.
5. Sécuriser **pendant** la construction, pas après.
