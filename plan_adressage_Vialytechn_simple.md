# Plan d'adressage IP - Vialytechn (version simple)

Petite entreprise fictive, environ 30 utilisateurs, un seul site. Domaine : `vialytechn.local`.

## 1. VLAN et sous-réseaux

| VLAN | Nom | Réseau | Masque | Passerelle | Plage DHCP |
|---|---|---|---|---|---|
| 10 | Serveurs | 192.168.10.0/24 | 255.255.255.0 | 192.168.10.1 | aucune (IP fixes) |
| 20 | Employés | 192.168.20.0/24 | 255.255.255.0 | 192.168.20.1 | 192.168.20.100 - 192.168.20.200 |
| 30 | Direction | 192.168.30.0/24 | 255.255.255.0 | 192.168.30.1 | 192.168.30.100 - 192.168.30.150 |
| 40 | Invités (Wi-Fi) | 192.168.40.0/24 | 255.255.255.0 | 192.168.40.1 | 192.168.40.50 - 192.168.40.200 |

Les passerelles sont les sous-interfaces du routeur (une par VLAN). Le switch est relié au routeur par un seul câble en trunk.

## 2. Adresses fixes

| Équipement | Rôle | IP |
|---|---|---|
| Routeur (WAN) | Sortie Internet | 203.0.113.2/30 (FAI : 203.0.113.1) |
| SRV01 | Active Directory + DNS | 192.168.10.10 |
| SRV02 | Serveur de fichiers | 192.168.10.11 |
| Imprimante | Imprimante réseau | 192.168.20.10 |

## 3. DHCP (sur le routeur)

| VLAN | Passerelle | DNS donné aux clients |
|---|---|---|
| 20 Employés | 192.168.20.1 | 192.168.10.10 |
| 30 Direction | 192.168.30.1 | 192.168.10.10 |
| 40 Invités | 192.168.40.1 | 8.8.8.8 |

## 4. Wi-Fi

| SSID | VLAN |
|---|---|
| Vialytechn-Corp | 20 |
| Vialytechn-Invites | 40 |

## 5. Règles de base

- Les employés et la direction accèdent aux serveurs (VLAN 10) et à Internet.
- Les invités accèdent à Internet uniquement, jamais aux autres VLAN.

Note : 203.0.113.0/30 est une plage réservée à la documentation, utilisée à la place d'une vraie IP publique.
