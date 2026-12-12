# Réseau d'entreprise multi-sites : VLAN, DMZ, pare-feu, NAT/ACL et site distant

Projet réalisé avec **Cisco Packet Tracer** pendant ma formation en Infrastructure Digitale (option Systèmes et Réseaux).

Le réseau simule une entreprise avec un site principal à Fès (LAN segmenté en VLAN, serveurs internes, DMZ, pare-feu de bordure), un site distant à Rabat et un accès Internet.

## Topologie

![Topologie](images/topologie.png)

## Objectifs

- Segmenter le réseau en VLAN (ALTEN, LOGISTIQUE, SUEZ, IAN, VOIP, WIFI, MANAGEMENT, SERVEURS)
- Assurer le routage inter-VLAN sur le switch cœur Layer 3
- Distribuer les adresses IP avec un **serveur DHCP centralisé** (relais DHCP sur les interfaces VLAN)
- Relier le site de Rabat et l'accès Internet à travers le routeur central
- Publier les serveurs de la **DMZ** par NAT statique et filtrer les flux avec des ACL
- Sécuriser les ports d'accès (port security, PortFast, BPDU Guard)

## Équipements

| Équipement | Modèle | Rôle |
|---|---|---|
| FW-FES | Routeur 2911 | Pare-feu de bordure : NAT/PAT, ACL, accès Internet |
| R-FES | 2911 | Routeur central du site de Fès |
| Router0 | 2911 | Routeur de la DMZ (DNS, WEB, MAIL) |
| R-RABAT | 2911 | Routeur du site distant |
| S-CORE | Switch 3560 (Layer 3) | Cœur de réseau, routage inter-VLAN |
| SW-ALTEN, SW-LOGISTIQUE, SW-SUEZ, SW-IAN | 2960-24TT | Switchs d'accès |
| Serveurs | Server-PT | DHCP, NTP, Syslog (VLAN 100) ; DNS, WEB, MAIL (DMZ) |
| WRT300N | Routeur Wi-Fi | Accès sans fil (VLAN 60) |
| IP Phone 7960 | Téléphone IP | VoIP (VLAN 50) |

## Plan d'adressage

| VLAN | Nom | Réseau | Passerelle |
|---|---|---|---|
| 10 | ALTEN | 192.168.10.0/24 | 192.168.10.1 |
| 20 | LOGISTIQUE | 192.168.20.0/24 | 192.168.20.1 |
| 30 | SUEZ | 192.168.30.0/24 | 192.168.30.1 |
| 40 | IAN | 192.168.40.0/24 | 192.168.40.1 |
| 50 | VOIP | 192.168.50.0/24 | 192.168.50.1 |
| 60 | WIFI | 192.168.60.0/24 | 192.168.60.1 |
| 99 | MANAGEMENT | 192.168.99.0/24 | 192.168.99.1 |
| 100 | SERVEURS | 192.168.100.0/24 | 192.168.100.1 |

Autres réseaux : DMZ `172.16.0.0/16`, site de Rabat `10.20.0.0/24`, simulation d'Internet `203.0.113.0/28`.

## Ce qui est configuré

- **VLAN, trunks 802.1Q** et routage inter-VLAN sur `S-CORE`
- **DHCP centralisé** avec `ip helper-address` sur chaque VLAN
- **Routage statique** entre le LAN, la DMZ, le site de Rabat et Internet
- **NAT/PAT** sur le pare-feu pour la sortie Internet
- **NAT statique** pour publier les serveurs DNS, WEB et MAIL de la DMZ
- **ACL entrante** (`OUTSIDE-IN`) pour limiter les flux depuis Internet
- **ACL `DMZ-IN`** : la DMZ ne peut pas initier de connexion vers le LAN
- **Port security**, PortFast et BPDU Guard sur les ports d'accès
- **Voice VLAN** pour les téléphones IP
- **NTP et Syslog** centralisés
- **VPN IPsec site-à-site** entre Fès et Rabat *(optionnel, nécessite la licence securityk9)*

## Tests prévus

| Test | Résultat attendu |
|---|---|
| Un PC reçoit une adresse par DHCP | IP du VLAN + passerelle |
| Ping entre VLAN | Réussi |
| PC vers DMZ, vers Rabat, vers Internet (PAT) | Réussi |
| Internet vers serveur WEB publié (NAT statique) | Réussi |
| Internet vers adresse privée | Échec (normal) |
| DMZ vers LAN | Bloqué par l'ACL |
| Branchement d'un PC non autorisé | Port en err-disabled |

## Contenu du dépôt

```
.
├── README.md
├── images/topologie.png
├── projet/reseau-entreprise-complet.pkt     # fichier Packet Tracer
├── configuration/configuration-complete.txt # commandes de tous les équipements
└── rapport/Rapport_Reseau_Entreprise.pdf    # rapport détaillé
```

## Outils

Cisco Packet Tracer, Cisco IOS

## Note

Les mots de passe et la clé VPN de laboratoire ont été remplacés par des valeurs génériques. Il s'agit d'un projet pédagogique.

## Auteur

**Tariq Filali**, étudiant en Infrastructure Digitale (Systèmes & Réseaux), Fès, Maroc
[LinkedIn](https://www.linkedin.com/in/tariq-filali)
