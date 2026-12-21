# Système 3 — PME avec DMZ et pare-feu
[⬅ Catalogue](README.md)

**Objectif** : publier un site web/mail tout en protégeant le LAN.

Deux versions, du plus simple au plus pro :

| Niveau | Solution | Où trouver les commandes |
|--------|----------|--------------------------|
| A | Routeur 3 interfaces + ACL | [DMZ ACL](../docs/05-dmz-firewall.md#dmz-acl) |
| B | Zone-Based Firewall | [ZBF](../docs/05-dmz-firewall.md#zbf) |
| C | Cisco ASA 3 zones | [ASA](../docs/05-dmz-firewall.md#asa) |
| D | Entreprise complète + ASA + redondance | [CYBERCORP](../docs/12-architecture-entreprise.md) · [configs](../configs/README.md) |

## Étapes (niveau C, résumé)
1. Construire le [système 2](02-pme.md) (LAN fonctionnel).
2. Insérer l'ASA entre le routeur et le LAN : `outside` (public), `inside` (LAN), `dmz`.
3. Poser un switch DMZ + serveurs WEB (172.16.100.10), DNS (.11), MAIL (.12).
4. NAT : PAT pour le LAN, NAT statique pour chaque serveur DMZ.
5. ACL `outside` : seuls 80/443 (web), 53 (DNS), 25 (mail) vers la DMZ.
6. ACL `dmz` : interdire DMZ → LAN, autoriser syslog vers le SOC.
7. Serveur « Internet » public pour tester depuis l'extérieur.

## Tests
Internet → `http://203.0.113.3` ✅ · Internet → LAN ❌ · DMZ → LAN ❌ · LAN → DMZ ✅ · LAN → Internet ✅.
## Piège classique
Sur l'ASA les ACL s'écrivent avec l'**IP réelle** du serveur (ASA 9.x) ; sur un routeur avec NAT, on filtre selon la direction d'application de l'ACL.
