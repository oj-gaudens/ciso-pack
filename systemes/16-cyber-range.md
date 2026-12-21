# Système 16 — Cyber range : labo attaque / défense (Red Team vs Blue Team)
[⬅ Catalogue](README.md)

**Objectif** : t'entraîner à attaquer ET détecter, **dans un réseau isolé à toi**. Idéal pour Security+, CEH, SOC.

> ⚠️ **Règle absolue** : uniquement tes propres machines/VM, réseau **host-only/isolé**, jamais d'Internet branché sur les cibles vulnérables, jamais un réseau qui n'est pas le tien.

## Schéma
```
[Kali (Red)] ── VLAN 66 RED ──┐
                               [FW] ── VLAN 10 BLUE-USERS ── PC victimes
                               │   ── VLAN 20 BLUE-SERVEURS ── Web vulnérable / AD lab / DB
                               │   ── VLAN 80 SOC ── Suricata + Wazuh/ELK + Grafana
                               └── SPAN : copie du trafic vers la sonde IDS
```
## Étape 1 — Dans Packet Tracer (le réseau)
- Reproduire le schéma avec 1 switch L3 et des ACL ; **SPAN** vers la sonde ([config](../docs/15-supervision-soc.md#span)).
- Exercices **défensifs** sur le simulateur : MAC flooding bloqué par port-security, faux DHCP bloqué par snooping, ARP spoofing bloqué par DAI ([tableau](../docs/14-securite-hardening.md#attaques)).
## Étape 2 — Le même labo en réel (VirtualBox, Proxmox, GNS3 ou EVE-NG)
| VM | Rôle | Réseau |
|----|------|--------|
| Kali Linux | Attaquant | RED |
| Ubuntu + DVWA / Juice Shop (Docker) | Cible web | SERVEURS |
| Metasploitable 2 / VulnHub | Cible système (isolée) | SERVEURS |
| Windows 10 + AD lab | Cible entreprise | USERS |
| pfSense / OPNsense | Pare-feu entre zones | toutes |
| Ubuntu + Suricata | IDS (miroir) | SOC |
| Wazuh ou Security Onion | SIEM / détection | SOC |
```bash
# Cibles web en Docker (réseau isolé)
docker run -d -p 8080:80 vulnerables/web-dvwa
docker run -d -p 3000:3000 bkimminich/juice-shop
# IDS
sudo apt install suricata && sudo suricata-update && sudo suricata -c /etc/suricata/suricata.yaml -i eth1
# SIEM (Wazuh, all-in-one)
curl -sO https://packages.wazuh.com/4.x/wazuh-install.sh && sudo bash wazuh-install.sh -a
```
## Étape 3 — Scénarios d'entraînement (méthode PICERL + MITRE ATT&CK)
| # | Scénario | Red (dans le labo) | Blue : quoi détecter / corriger |
|---|----------|--------------------|---------------------------------|
| 1 | Reconnaissance | `nmap -sV` sur ta cible | Alerte scan (Suricata), logs pare-feu |
| 2 | Force brute SSH | `hydra` sur ta VM | `fail2ban`, `login block-for`, alertes Wazuh |
| 3 | Injection web | tests sur DVWA | Règles WAF, logs web, correction du code |
| 4 | Mouvement latéral | accès depuis une VM compromise | Segmentation, ACL, alertes de flux |
| 5 | Exfiltration DNS/HTTP | transfert de gros volume vers l'extérieur | NetFlow, seuils d'alerte |
| 6 | Ransomware simulé | script de chiffrement sur dossier test | Sauvegardes, détection d'activité fichiers |
| 7 | Phishing (interne) | campagne de test sur tes comptes | Passerelle mail, sensibilisation |
## Étape 4 — Rapport (comme un vrai pentest / incident)
Utiliser le [template d'incident](../templates/incident-report.md) : constats, preuves, impact, correctifs, détection ajoutée.
## Étape 5 — Progression
Hack The Box, TryHackMe, root-me.org, Cyberdefenders (Blue Team) · certifications : Security+, CEH, eJPT, BTL1, CCNA Security.
