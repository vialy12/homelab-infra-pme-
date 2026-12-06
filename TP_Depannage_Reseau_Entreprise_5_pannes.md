# Dépannage d'un réseau d'entreprise : 5 pannes

> **Note** : les sorties de commandes sont des exemples réalistes (Cisco IOS / Windows) sur la topologie décrite. Remplacez-les par vos propres captures si vous avez réalisé le scénario sur votre maquette.


| VLAN | Nom | Réseau | Passerelle (SVI sur CORE-SW1) |
| 10 | USERS | 10.10.10.0/24 | 10.10.10.1 |
| 20 | SERVERS | 10.10.20.0/24 | 10.10.20.1 |
| 30 | VOIP | 10.10.30.0/24 | 10.10.30.1 |
| 99 | MGMT | 10.10.99.0/24 | 10.10.99.1 |

Serveurs : DHCP + DNS = `10.10.20.5`. Routage : OSPF aire 0 (authentification MD5 sur le lien WAN). Sortie Internet via NAT overload sur R-EDGE.

**Méthode** : modèle OSI de bas en haut (physique, L2/VLAN, IP/routage, filtrage/services), un seul changement à la fois, vérification après chaque correction.

---

## Panne 1 : VLAN 10 retiré du trunk vers le switch d'accès

### 1) Ce qui a été cassé
Sur CORE-SW1, le trunk `Gi0/2` vers ACC-SW1 a été reconfiguré avec `switchport trunk allowed vlan 20,30,99` : le VLAN 10 n'est plus autorisé.

### 2) Symptôme
Tous les PC de l'étage 2 perdent le réseau : plus d'adresse DHCP, plus d'accès à rien. Les téléphones IP (VLAN 30) fonctionnent encore.

### 3) Diagnostic
```
C:\> ipconfig
   Adresse IPv4 autoconfiguration . : 169.254.31.77
   Masque de sous-réseau . . . . . . : 255.255.0.0

ACC-SW1# show vlan brief
VLAN Name     Status    Ports
10   USERS    active    Fa0/1, Fa0/2, Fa0/3, Fa0/4
30   VOIP     active    Fa0/10, Fa0/11

ACC-SW1# show interfaces trunk
Port     Mode  Encapsulation  Status    Native vlan
Gi0/1    on    802.1q         trunking  99

Port     Vlans allowed on trunk
Gi0/1    20,30,99

Port     Vlans in spanning tree forwarding state and not pruned
Gi0/1    20,30,99
```
Le VLAN 10 existe côté accès mais n'est ni autorisé ni actif en forwarding sur le trunk.

```
CORE-SW1# show running-config interface gi0/2
interface GigabitEthernet0/2
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 99
 switchport trunk allowed vlan 20,30,99
 switchport mode trunk
```

### 4) Correction
```
CORE-SW1(config)# interface gi0/2
CORE-SW1(config-if)# switchport trunk allowed vlan add 10
```

### 5) Preuve
```
ACC-SW1# show interfaces trunk
Port     Vlans allowed on trunk
Gi0/1    10,20,30,99
Port     Vlans in spanning tree forwarding state and not pruned
Gi0/1    10,20,30,99

C:\> ipconfig /renew
   Adresse IPv4. . . . . . . . . . . : 10.10.10.45
   Passerelle par défaut . . . . . . : 10.10.10.1

C:\> ping 10.10.10.1
Réponse de 10.10.10.1 : octets=32 temps=1 ms TTL=255
```

---

## Panne 2 : `ip helper-address` supprimé sur le SVI du VLAN 10

### 1) Ce qui a été cassé
Sur CORE-SW1, la commande `ip helper-address 10.10.20.5` a été retirée de `interface Vlan10`.

### 2) Symptôme
Les nouveaux postes du VLAN 10 n'obtiennent pas d'adresse (169.254.x.x) alors que le lien L2 est correct. Les postes avec un bail encore valide continuent de fonctionner, d'où une panne qui apparaît progressivement.

### 3) Diagnostic
```
C:\> ipconfig /renew
Une erreur s'est produite lors du renouvellement de l'interface Ethernet :
impossible de contacter votre serveur DHCP. La demande a expiré.

C:\> ping 10.10.10.1
Réponse de 10.10.10.1 : octets=32 temps=1 ms TTL=255
```
La passerelle répond : le problème n'est pas L2. Le broadcast DHCP n'est pas relayé vers le serveur.

```
CORE-SW1# show running-config interface vlan 10
interface Vlan10
 ip address 10.10.10.1 255.255.255.0
(pas de ip helper-address)

CORE-SW1# ping 10.10.20.5
!!!!!
Success rate is 100 percent (5/5)

CORE-SW1# show ip dhcp relay statistics
(aucun compteur pour Vlan10)
```
Le serveur est joignable, donc seul le relais manque.

### 4) Correction
```
CORE-SW1(config)# interface vlan 10
CORE-SW1(config-if)# ip helper-address 10.10.20.5
```

### 5) Preuve
```
CORE-SW1# show running-config interface vlan 10 | include helper
 ip helper-address 10.10.20.5

C:\> ipconfig /renew
   Adresse IPv4. . . . . . . . . . . : 10.10.10.52
   Masque de sous-réseau . . . . . . : 255.255.255.0
   Passerelle par défaut . . . . . . : 10.10.10.1
   Serveurs DNS. . . . . . . . . . . : 10.10.20.5
```

---

## Panne 3 : Clé d'authentification OSPF incorrecte sur le lien WAN de l'agence

### 1) Ce qui a été cassé
Sur R-BR1, la clé MD5 de l'interface WAN a été modifiée (`ip ospf message-digest-key 1 md5 Wrong2026`) et ne correspond plus à celle de CORE-SW1.

### 2) Symptôme
L'agence n'accède plus au siège (serveurs, DHCP, applications). Le lien WAN est up/up et le ping de l'adresse voisine répond, mais plus aucune route OSPF n'est échangée.

### 3) Diagnostic
```
R-BR1# ping 10.10.20.5
.....
Success rate is 0 percent (0/5)

R-BR1# ping 10.0.99.1
!!!!!
Success rate is 100 percent (5/5)

R-BR1# show ip ospf neighbor
(aucune sortie : pas de voisin)

R-BR1# show ip route ospf
(vide)

R-BR1# debug ip ospf adj
OSPF-1 ADJ  Gi0/0: Rcv pkt from 10.0.99.1 : Mismatch Authentication Key - Message Digest Key 1
```
Ping L3 correct + aucun voisin + message `Mismatch Authentication Key` : l'authentification est en cause.

```
R-BR1# show ip ospf interface gi0/0 | include authentication|digest
  Message digest authentication enabled
    Youngest key id is 1
```

### 4) Correction
```
R-BR1(config)# interface gi0/0
R-BR1(config-if)# ip ospf message-digest-key 1 md5 Corp0spf!2026
R-BR1(config-if)# end
R-BR1# undebug all
```
(la clé `Corp0spf!2026` est celle configurée sur CORE-SW1)

### 5) Preuve
```
R-BR1# show ip ospf neighbor
Neighbor ID   Pri  State    Dead Time  Address    Interface
1.1.1.1         1  FULL/DR  00:00:33   10.0.99.1  GigabitEthernet0/0

R-BR1# show ip route ospf
O    10.10.10.0/24 [110/2] via 10.0.99.1, GigabitEthernet0/0
O    10.10.20.0/24 [110/2] via 10.0.99.1, GigabitEthernet0/0
O*E2 0.0.0.0/0     [110/1] via 10.0.99.1, GigabitEthernet0/0

R-BR1# ping 10.10.20.5 source 172.16.50.1
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 8/10/14 ms
```

---

## Panne 4 : Interface `ip nat inside` manquante sur R-EDGE

### 1) Ce qui a été cassé
Sur R-EDGE, `ip nat inside` a été retiré de l'interface `Gi0/1` (côté LAN, vers CORE-SW1).

### 2) Symptôme
Tout le LAN peut joindre les ressources internes mais plus Internet : `ping 8.8.8.8` échoue depuis les PC, alors que R-EDGE lui-même atteint Internet.

### 3) Diagnostic
```
C:\> ping 8.8.8.8
Délai d'attente de la demande dépassé.

R-EDGE# ping 8.8.8.8
!!!!!
Success rate is 100 percent (5/5)

R-EDGE# ping 8.8.8.8 source 10.0.0.1
.....
Success rate is 0 percent (0/5)

R-EDGE# show ip nat translations
(vide)

R-EDGE# show ip nat statistics
Total active translations: 0 (0 static, 0 dynamic; 0 extended)
Outside interfaces:
  GigabitEthernet0/0
Inside interfaces:
(aucune)
Hits: 0  Misses: 0

R-EDGE# show running-config | section nat
ip nat inside source list NAT-LAN interface GigabitEthernet0/0 overload
```
Aucune interface « inside » : les paquets du LAN ne sont jamais traduits et sortent avec une adresse privée, que l'Internet ne route pas.

### 4) Correction
```
R-EDGE(config)# interface gi0/1
R-EDGE(config-if)# ip nat inside
```

### 5) Preuve
```
R-EDGE# show ip nat statistics
Outside interfaces:
  GigabitEthernet0/0
Inside interfaces:
  GigabitEthernet0/1
Hits: 12  Misses: 3

R-EDGE# show ip nat translations
Pro Inside global      Inside local       Outside local   Outside global
icmp 203.0.113.2:1     10.10.10.52:1      8.8.8.8:1       8.8.8.8:1

C:\> ping 8.8.8.8
Réponse de 8.8.8.8 : octets=32 temps=14 ms TTL=113
```

---

## Panne 5 : ACL bloquant le DNS (UDP/53) sur le VLAN serveurs

### 1) Ce qui a été cassé
Sur CORE-SW1, une ACL `SRV-OUT` appliquée en sortie sur `interface Vlan20` contient un `deny udp any any eq 53` placé avant le `permit ip any any`.

### 2) Symptôme
Les utilisateurs « n'ont plus Internet » : les sites ne s'ouvrent plus par leur nom, mais le ping vers les adresses IP fonctionne (y compris `8.8.8.8` et `10.10.20.5`).

### 3) Diagnostic
```
C:\> ping 8.8.8.8
Réponse de 8.8.8.8 : octets=32 temps=14 ms TTL=113

C:\> ping 10.10.20.5
Réponse de 10.10.20.5 : octets=32 temps<1ms TTL=127

C:\> nslookup www.example.com
Serveur :  UnKnown
Address:  10.10.20.5
DNS request timed out.
    timeout was 2 seconds.
*** Délai d'attente de la demande dépassé

CORE-SW1# show ip interface vlan 20 | include access list
  Outgoing access list is SRV-OUT

CORE-SW1# show access-lists SRV-OUT
Extended IP access list SRV-OUT
    10 deny udp any any eq domain (47 matches)
    20 permit ip any any (3120 matches)
```
IP OK + résolution KO + compteur de matches de la ligne `deny udp ... eq domain` qui augmente à chaque `nslookup` : filtrage du DNS.

### 4) Correction
Suppression de la ligne fautive de l'ACL :
```
CORE-SW1(config)# ip access-list extended SRV-OUT
CORE-SW1(config-ext-nacl)# no 10
```

### 5) Preuve
```
CORE-SW1# show access-lists SRV-OUT
Extended IP access list SRV-OUT
    20 permit ip any any (3158 matches)

C:\> nslookup www.example.com
Serveur :  dns.corp.local
Address:  10.10.20.5

Réponse ne faisant pas autorité :
Nom :    www.example.com
Address:  93.184.216.34

C:\> ping www.example.com
Réponse de 93.184.216.34 : octets=32 temps=96 ms TTL=52
```

---

## Récapitulatif

| # | Panne | Équipement | Couche | Commande clé de diagnostic |
|---|---|---|---|---|
| 1 | VLAN 10 absent du trunk | CORE-SW1 / ACC-SW1 | L2 | `show interfaces trunk` |
| 2 | `ip helper-address` manquant | CORE-SW1 | L3/service DHCP | `show run interface vlan 10` |
| 3 | Clé MD5 OSPF erronée | R-BR1 | L3 routage | `debug ip ospf adj` |
| 4 | `ip nat inside` manquant | R-EDGE | L3 NAT | `show ip nat statistics` |
| 5 | ACL bloquant UDP/53 | CORE-SW1 | L4/filtrage | `show access-lists` |
