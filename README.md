# Lab Cisco Packet Tracer 9.2 : réseau redondant, sécurisé et supervisé


**Auteur :** LO Pape  

Document technique : nouveautés de la version 9.2, architecture du lab, configuration pas à pas et validation (contexte CCNA v8).
<img width="1497" height="677" alt="image" src="https://github.com/user-attachments/assets/47f36327-359d-42e4-bf37-1eaa1a787ca2" />



## Sommaire

1. [Présentation du projet](#1-présentation-du-projet)
2. [Nouveautés de Packet Tracer 9.2](#2-nouveautés-de-packet-tracer-92)
3. [Prérequis](#3-prérequis)
4. [Architecture et adressage](#4-architecture-et-adressage)
5. [Notions clés](#5-notions-clés)
6. [Configuration pas à pas](#6-configuration-pas-à-pas)
7. [Validation](#7-validation)
8. [Scénarios de démonstration](#8-scénarios-de-démonstration)
9. [Dépannage](#9-dépannage)
10. [Sécurité, limites et évolutions](#10-sécurité-limites-et-évolutions)
11. [Référence des commandes](#11-référence-des-commandes)
12. [Explications détaillées de chaque étape](#12-explications-détaillées-de-chaque-étape)
13. [Questions de révision](#13-questions-de-révision)
14. [Glossaire](#14-glossaire)
15. [Ressources](#15-ressources)


---

## 1. Présentation du projet

### 1.1 Contexte

Le lab simule le réseau d'un petit site : un poste utilisateur, un serveur d'administration, un commutateur central et deux routeurs qui se relaient pour servir de passerelle.

### 1.2 Objectif général

Mettre en pratique les nouveautés de Packet Tracer 9.2 dans un scénario unique et cohérent.

### 1.3 Objectifs pédagogiques

À la fin du lab, vous saurez :

- segmenter un réseau avec des VLAN et des trunks ;
- fournir une passerelle redondante en IPv4 et IPv6 ;
- distribuer des adresses avec DHCPv4 et SLAAC ;
- configurer OSPFv3 ;
- protéger un port d'accès ;
- centraliser journaux et authentification ;
- diagnostiquer une panne physique.

### 1.4 Périmètre

| Inclus dans le lab | Hors périmètre |
|---|---|
| VLAN, trunks, HSRP, OSPFv3, DHCPv4, SLAAC | Accès Internet et NAT |
| RA Guard, Storm Control, ACL journalisée | Pare-feu et VPN |
| Syslog, SNMPv3, AAA, SFTP | Fonctions industrielles (OT) |

### 1.5 Livrables attendus

- Le fichier `.pkt` du lab configuré.
- La sauvegarde `R1-backup.cfg` sur le serveur.
- Les captures des commandes de la recette (section 7).
- Un court compte rendu de la bascule HSRP et du diagnostic de câble.

### 1.6 Déroulement conseillé

| Phase | Contenu | Durée indicative |
|---|---|---|
| 1 | Câblage et adressage | 20 min |
| 2 | Commutateur (étapes 1 à 6) | 40 min |
| 3 | Routeurs (étapes 7 à 11) | 50 min |
| 4 | Serveur, poste, sauvegarde (étapes 12 à 14) | 20 min |
| 5 | Validation et scénarios | 40 min |

---

## 2. Nouveautés de Packet Tracer 9.2

Cette partie résume la page d'aide officielle *What's New*.

### 2.1 Nouveaux équipements

Le routeur **PT8200** et le commutateur **C9200L** sont des modèles aux fonctions de style IOS XE. De nombreuses nouveautés s'appuient sur eux.

### 2.2 Diagnostic et câblage

- Informations plus complètes sur les interfaces : état, erreurs, transceivers, capacités.
- Test **TDR**, limité au C9200L.
- Les auteurs d'activités peuvent placer des câbles défectueux :

| Code | Panne | Comportement observé |
|---|---|---|
| `CopperOpen` | Câble cuivre coupé | Lien inactif |
| `FiberBreak` | Fibre coupée | Lien inactif |
| `TwoPair` | Deux paires seulement | 100 Mbit/s en auto-négociation, inactif si la vitesse est forcée à 1000 |
| `OverLengthCopper` | Cuivre trop long | Lien actif avec pertes et erreurs (C9200L et PT8200, option *Enable Cable Length Effects*) |

### 2.3 Découverte et services

- **LLDP :** configuration et vérification par interface améliorées.
- **DHCPv4 :** configuration des baux, statistiques, conflits et débogage.

### 2.4 IPv6 et redondance

- Routes statiques IPv6 et commandes d'interface et OSPFv3 supplémentaires.
- Prise en charge étendue de **VRRP** et **HSRP**.

### 2.5 Sécurité

- **AAA, RADIUS, TACACS+ :** définition et regroupement des serveurs avec une syntaxe plus actuelle.
- **Journalisation ACL :** sur les ACL IPv4 étendues nommées.
- **Storm Control :** protection contre les excès de trafic.
- **IPv6 RA Guard :** blocage des annonces de routeur non autorisées.

### 2.6 Administration

- **SFTP :** copie de fichiers en une commande depuis un routeur ou un commutateur. Aucun chiffrement réel.
- **SNMP / SNMPv3 :** nouvelles commandes ; aucun serveur ne reçoit les traps.
- **Syslog :** commandes de configuration et de gestion des journaux étendues.

### 2.7 Autres changements

- Dossier **Miscellaneous** : équipements prêts à l'emploi (PT8200 et C9200L équipés de modules, PC Gigabit, portable sans fil, serveur à deux interfaces).
- Nouveau style d'icônes, améliorations de protocoles existants comme REP, correctifs de bogues et de sécurité.

### 2.8 Rappel de la version 9.0

La 9.0 avait notamment apporté les fonctions industrielles (OT), le routeur C8200, une fibre plus réaliste, une meilleure accessibilité et une connexion simplifiée.

### 2.9 Fiches détaillées

La page Cisco décrit les fonctions, mais ne fournit pas la plupart des commandes. Celles ci-dessous suivent la syntaxe IOS XE habituelle : confirmez leur disponibilité avec `?`.

#### 2.9.1 Diagnostic des interfaces et TDR

**Objectif :** localiser une panne de la couche physique.

**Ce qu’apporte la 9.2 :** état, erreurs, transceivers et capacités plus détaillés ; test TDR sur C9200L.

```text
show interfaces status
show interfaces gigabitEthernet 1/0/10
show interfaces counters errors
show interfaces transceiver
test cable-diagnostics tdr interface gigabitEthernet 1/0/10
show cable-diagnostics tdr interface gigabitEthernet 1/0/10
```

**Dans le lab :** étape 5 et scénarios 8.2 et 8.3.

**Limite :** le TDR n’existe que sur le C9200L ; la distance d’une paire ouverte est fixe.

#### 2.9.2 LLDP

**Objectif :** découvrir les voisins et vérifier le câblage.

**Ce qu’apporte la 9.2 :** configuration et vérification par interface améliorées.

```text
lldp run
interface gigabitEthernet 1/0/1
 lldp transmit
 lldp receive
show lldp interface
show lldp neighbors detail
```

**Dans le lab :** étapes 1, 5 et 6.

#### 2.9.3 Serveur DHCPv4

**Objectif :** distribuer et contrôler les adresses.

**Ce qu’apporte la 9.2 :** baux, statistiques, conflits et événements de débogage.

```text
show ip dhcp binding
show ip dhcp pool
show ip dhcp server statistics
show ip dhcp conflict
debug ip dhcp server events
undebug all
```

**Dans le lab :** étape 9.

#### 2.9.4 IPv6 et routage

**Objectif :** vérifier les routes et le voisinage IPv6.

**Ce qu’apporte la 9.2 :** davantage de routes statiques et de commandes d’interface et OSPFv3.

```text
show ipv6 route
show ipv6 route static
show ipv6 interface brief
show ipv6 ospf interface brief
show ipv6 ospf neighbor
```

**Dans le lab :** étapes 2, 7, 10 et 11.

#### 2.9.5 HSRP et VRRP

**Objectif :** garder une passerelle disponible si un routeur tombe.

**Ce qu’apporte la 9.2 :** prise en charge de VRRP et HSRP enrichi.

```text
show standby brief
show standby
show vrrp brief
```

**Dans le lab :** étapes 10 et 11, scénarios 8.1 et 8.4.

#### 2.9.6 AAA, RADIUS et TACACS+

**Objectif :** centraliser l’authentification.

**Ce qu’apporte la 9.2 :** définition et regroupement des serveurs avec une syntaxe de style IOS XE.

```text
aaa new-model
radius server SRV-RAD
tacacs server SRV-TAC
aaa group server radius GRP-RAD
show running-config | section aaa
```

**Dans le lab :** étape 8.

#### 2.9.7 SFTP

**Objectif :** sauvegarder ou restaurer un fichier.

**Ce qu’apporte la 9.2 :** copie en une seule commande, visible en mode Simulation.

```text
copy flash:R1-backup.cfg sftp://10.99.0.10/R1-backup.cfg
copy sftp://10.99.0.10/R1-backup.cfg flash:R1-restore.cfg
ip sftp username labsftp
ip sftp password ChangeMeSftp
```

**Dans le lab :** étape 14.

**Limite :** aucun chiffrement réel ; les droits List, Delete et Rename n’influencent pas ces copies.

#### 2.9.8 Journalisation ACL

**Objectif :** voir quel trafic correspond à une règle.

**Ce qu’apporte la 9.2 :** option `log` sur les ACL IPv4 étendues nommées.

```text
ip access-list extended ACL-LAN-LOG
 permit ip 10.10.0.0 0.0.0.255 any log
show access-lists ACL-LAN-LOG
show logging
```

**Dans le lab :** étapes 4 et 5.

**Limite :** ni ACL numérotées, ni ACL standard, ni ACL IPv6.

#### 2.9.9 Storm Control

**Objectif :** protéger le réseau contre un excès de trafic.

**Ce qu’apporte la 9.2 :** nouvelles options contre les tempêtes unicast ou multicast ; le lab règle aussi un seuil broadcast.

```text
storm-control broadcast level 5.00
storm-control multicast level 10.00
storm-control action trap
show storm-control
```

**Dans le lab :** étape 5.

#### 2.9.10 IPv6 RA Guard

**Objectif :** empêcher un poste de se faire passer pour un routeur.

**Ce qu’apporte la 9.2 :** prise en charge de la politique RA Guard.

```text
ipv6 nd raguard policy RA-GUARD-HOST
 device-role host
ipv6 nd raguard attach-policy RA-GUARD-HOST
show ipv6 nd raguard policy
```

**Dans le lab :** étapes 4 et 5.

#### 2.9.11 SNMP et SNMPv3

**Objectif :** superviser les équipements de façon sécurisée.

**Ce qu’apporte la 9.2 :** commandes supplémentaires pour les informations, groupes et utilisateurs.

```text
snmp-server location Salle-Lab
snmp-server contact admin
show snmp group
show snmp user
```

**Dans le lab :** étape 3.

**Limite :** aucun serveur de Packet Tracer 9.2 ne reçoit les traps.

#### 2.9.12 Syslog

**Objectif :** conserver une trace horodatée des événements.

**Ce qu’apporte la 9.2 :** commandes de configuration et de gestion des journaux étendues.

```text
service timestamps log datetime msec
logging host 10.99.0.10
logging trap informational
show logging
clear logging
```

**Dans le lab :** étapes 3, 7 et 11.

---

## 3. Prérequis

| Élément | Exigence |
|---|---|
| Logiciel | Cisco Packet Tracer 9.2 et un compte NetAcad |
| Matériel simulé | 2 PT8200, 1 C9200L, 1 PC, 1 serveur |
| Connaissances | Adressage IPv4/IPv6, VLAN, bases du routage, CLI IOS |

---

## 4. Architecture et adressage

### 4.1 Câblage

| Équipement | Port | Voisin | Port voisin | Rôle |
|---|---|---|---|---|
| R1-EDGE | Gi0/0/0 | R2-EDGE | Gi0/0/0 | Liaison inter-routeurs |
| R1-EDGE | Gi0/0/1 | SW-CORE | Gi1/0/1 | Trunk |
| R2-EDGE | Gi0/0/1 | SW-CORE | Gi1/0/2 | Trunk |
| PC-Admin | Fa0 | SW-CORE | Gi1/0/10 | VLAN 10 |
| SRV-Admin | Fa0 | SW-CORE | Gi1/0/20 | VLAN 99 |

### 4.2 Plan d'adressage

| Équipement | Interface | IPv4 | IPv6 |
|---|---|---|---|
| R1-EDGE | Gi0/0/0 | 10.0.12.1/30 | 2001:db8:12::1/64 |
| R2-EDGE | Gi0/0/0 | 10.0.12.2/30 | 2001:db8:12::2/64 |
| R1-EDGE | Gi0/0/1 | 10.10.0.2/24 | 2001:db8:10::2/64 |
| R2-EDGE | Gi0/0/1 | 10.10.0.3/24 | 2001:db8:10::3/64 |
| VIP VLAN 10 | HSRP | 10.10.0.1 | 2001:db8:10::1 |
| R1-EDGE | Gi0/0/1.99 | 10.99.0.251/24 | 2001:db8:99::251/64 |
| R2-EDGE | Gi0/0/1.99 | 10.99.0.252/24 | 2001:db8:99::252/64 |
| VIP VLAN 99 | HSRP | 10.99.0.1 | 2001:db8:99::1 |
| SW-CORE | Vlan99 | 10.99.0.2/24 | 2001:db8:99::2/64 |
| SRV-Admin | Fa0 | 10.99.0.10/24 | 2001:db8:99::10/64 |
| PC-Admin | Fa0 | DHCP | SLAAC |

---

## 5. Notions clés

| Notion | À retenir |
|---|---|
| VLAN | Réseau logique qui sépare le trafic sur un même commutateur |
| Trunk 802.1Q | Lien transportant plusieurs VLAN grâce à une étiquette |
| HSRP | Deux routeurs partagent une passerelle virtuelle |
| SLAAC | Un hôte construit son adresse IPv6 à partir des annonces de routeur |
| OSPFv3 | Routage à état de liens pour IPv6 |
| AAA | Authentification, autorisation, traçabilité |
| LLDP | Protocole standard de découverte des voisins |
| RA Guard | Filtre les annonces de routeur IPv6 reçues sur un port |
| Storm Control | Limite le trafic excessif sur un port |
| SNMPv3 | Supervision avec authentification et chiffrement |
| Syslog | Envoi centralisé des messages d’événements |

---

## 6. Configuration pas à pas

Ordre conseillé : commutateur, routeurs, serveur, poste client.

### Étape 1 : initialiser SW-CORE

**Objectif :** identifier le commutateur et activer les fonctions globales.

```text
enable
configure terminal
hostname SW-CORE
ipv6 unicast-routing
lldp run
```

**Explications**

- `enable` : accède au mode privilégié.
- `configure terminal` : ouvre la configuration globale.
- `hostname SW-CORE` : nom affiché dans l'invite, les journaux et LLDP.
- `ipv6 unicast-routing` : active le routage IPv6.
- `lldp run` : active LLDP sur l'équipement.

**Vérification :** `show lldp`

### Étape 2 : créer les VLAN et l'interface de gestion

**Objectif :** séparer utilisateurs et administration, et rendre le commutateur gérable.

```text
vlan 10
 name LAN_USERS
vlan 99
 name MGMT
exit
interface vlan 99
 ip address 10.99.0.2 255.255.255.0
 ipv6 address 2001:db8:99::2/64
 no shutdown
exit
ip default-gateway 10.99.0.1
ipv6 route ::/0 2001:db8:99::1
```

**Explications**

- `vlan 10` / `vlan 99` puis `name` : crée et nomme les VLAN.
- `interface vlan 99` : interface virtuelle de gestion (SVI).
- `ip address` / `ipv6 address` : adresses d'administration.
- `no shutdown` : active l'interface.
- `ip default-gateway` **[Ajout]** : sortie IPv4 du commutateur vers les autres réseaux.
- `ipv6 route ::/0` **[Ajout]** : route statique IPv6 par défaut.

**Vérification :** `show vlan brief`, `show ipv6 route`

### Étape 3 : activer la supervision

**Objectif :** centraliser les journaux et préparer un accès SNMP sécurisé.

```text
logging host 10.99.0.10
logging trap informational
snmp-server group GRP-SEC v3 priv
snmp-server user ADMIN-SNMP GRP-SEC v3 auth sha ChangeMeAuth123 priv aes 128 ChangeMePriv123
```

**Explications**

- `logging host` : destination des messages Syslog.
- `logging trap informational` : transmet les niveaux 0 à 6.
- `snmp-server group ... v3 priv` : groupe exigeant authentification et chiffrement.
- `snmp-server user` : utilisateur avec SHA (intégrité) et AES-128 (confidentialité).

| Niveau | Nom | Niveau | Nom |
|---|---|---|---|
| 0 | emergencies | 4 | warnings |
| 1 | alerts | 5 | notifications |
| 2 | critical | 6 | informational |
| 3 | errors | 7 | debugging |

**Vérification :** `show logging`, `show snmp group`, `show snmp user`

### Étape 4 : préparer la sécurité du port utilisateur

**Objectif :** définir le filtrage IPv4 et la protection IPv6 avant de les appliquer.

```text
ip access-list extended ACL-LAN-LOG
 permit udp any eq bootpc any eq bootps
 permit ip 10.10.0.0 0.0.0.255 any log
exit
ipv6 nd raguard policy RA-GUARD-HOST
 device-role host
exit
```

**Explications**

- `ip access-list extended` : crée une ACL nommée, condition de la journalisation.
- `permit udp ... bootpc ... bootps` : laisse passer les requêtes DHCP (port 68 vers 67).
- `permit ip 10.10.0.0 0.0.0.255 any log` : autorise le LAN et journalise les correspondances. `0.0.0.255` est le masque générique.
- Refus implicite : tout autre trafic IPv4 est rejeté.
- `ipv6 nd raguard policy` : crée la politique RA Guard.
- `device-role host` : le port ne doit pas émettre d'annonces de routeur.

**Vérification :** `show access-lists ACL-LAN-LOG`, `show ipv6 nd raguard policy`

### Étape 5 : configurer le port du PC

**Objectif :** raccorder l'utilisateur et appliquer les protections.

```text
interface gigabitEthernet 1/0/10
 switchport mode access
 switchport access vlan 10
 lldp transmit
 lldp receive
 storm-control broadcast level 5.00
 storm-control multicast level 10.00
 storm-control action trap
 ip access-group ACL-LAN-LOG in
 ipv6 nd raguard attach-policy RA-GUARD-HOST
 no shutdown
exit
```

**Explications**

- `switchport mode access` : port d'accès, un seul VLAN.
- `switchport access vlan 10` : rattachement au LAN utilisateurs.
- `lldp transmit` / `receive` : émission et réception LLDP.
- `storm-control broadcast level 5.00` : seuil de diffusion à 5 %.
- `storm-control multicast level 10.00` : seuil multicast à 10 %.
- `storm-control action trap` : signale le dépassement par trap SNMP.
- `ip access-group ... in` : filtre le trafic entrant.
- `ipv6 nd raguard attach-policy` : applique RA Guard.
- `no shutdown` : active le port.

**Vérification :** `show storm-control`, `show interfaces status`

### Étape 6 : configurer les trunks et le port serveur

**Objectif :** transporter les deux VLAN vers les routeurs et raccorder le serveur.

```text
interface range gigabitEthernet 1/0/1 - 2
 switchport mode trunk
 switchport trunk native vlan 10
 switchport trunk allowed vlan 10,99
 lldp transmit
 lldp receive
 no shutdown
exit
interface gigabitEthernet 1/0/20
 switchport mode access
 switchport access vlan 99
 no shutdown
exit
end
copy running-config startup-config
```

**Explications**

- `interface range` : configure deux ports à la fois.
- `switchport mode trunk` : lien multi-VLAN.
- `native vlan 10` : le VLAN 10 circule sans étiquette.
- `allowed vlan 10,99` : limite le trunk aux VLAN nécessaires.
- `switchport access vlan 99` : place le serveur dans le VLAN de gestion.
- `end` : retour au mode privilégié.
- `copy running-config startup-config` : sauvegarde.

**Vérification :** `show interfaces trunk`

### Étape 7 : initialiser R1-EDGE et OSPFv3

**Objectif :** préparer le routeur principal et le processus de routage IPv6.

```text
enable
configure terminal
hostname R1-EDGE
ipv6 unicast-routing
lldp run
logging host 10.99.0.10
ipv6 router ospf 1
 router-id 1.1.1.1
exit
```

**Explications**

- `ipv6 unicast-routing` : active le routage IPv6 et les annonces de routeur.
- `lldp run` **[Ajout]** : rend le routeur visible du commutateur.
- `logging host` **[Ajout]** : envoie aussi les journaux du routeur au serveur.
- `ipv6 router ospf 1` : crée le processus, de numéro local.
- `router-id 1.1.1.1` : identifiant unique du routeur.

**Vérification :** `show ipv6 ospf`

### Étape 8 : configurer AAA, RADIUS et TACACS+

**Objectif :** centraliser l'authentification avec un compte de secours.

```text
username admin secret ChangeMeLocal
aaa new-model
radius server SRV-RAD
 address ipv4 10.99.0.10 auth-port 1812 acct-port 1813
 key ChangeMeRad
exit
tacacs server SRV-TAC
 address ipv4 10.99.0.10
 key ChangeMeTac
exit
aaa group server radius GRP-RAD
 server name SRV-RAD
exit
aaa authentication login default group GRP-RAD local
```

**Explications**

- `username ... secret` **[Ajout]** : compte local, à créer avant d'activer l'authentification.
- `aaa new-model` : active AAA.
- `radius server` : déclare RADIUS (ports 1812 et 1813).
- `tacacs server` : déclare TACACS+ (TCP 49).
- `key` : secret partagé avec le serveur.
- `aaa group server radius` et `server name` **[Ajout]** : regroupent les serveurs.
- `aaa authentication login default group GRP-RAD local` **[Ajout]** : RADIUS d'abord, base locale si le serveur ne répond pas.

TACACS+ est déclaré mais non utilisé par cette méthode de connexion.

**Vérification :** `show running-config | include aaa|radius|tacacs`. Gardez une session ouverte pendant le test de connexion.

### Étape 9 : configurer DHCPv4

**Objectif :** attribuer automatiquement l'adressage aux utilisateurs.

```text
ip dhcp excluded-address 10.10.0.1 10.10.0.10
ip dhcp pool POOL-LAN10
 network 10.10.0.0 255.255.255.0
 default-router 10.10.0.1
 dns-server 10.99.0.10
exit
```

**Explications**

- `excluded-address` : réserve les adresses des passerelles et équipements.
- `ip dhcp pool` : crée l'étendue.
- `network` : réseau distribué.
- `default-router` : passerelle virtuelle HSRP.
- `dns-server` : adresse DNS fournie (le service DNS doit être activé sur le serveur pour résoudre des noms).

La durée de bail peut être ajustée avec `lease` dans le pool ; vérifiez sa syntaxe avec `?`.

**Vérification :** `show ip dhcp binding`, `show ip dhcp server statistics`, `show ip dhcp conflict`

### Étape 10 : configurer les interfaces de R1

**Objectif :** relier les réseaux et faire de R1 la passerelle active.

```text
interface gigabitEthernet 0/0/0
 ip address 10.0.12.1 255.255.255.252
 ipv6 address 2001:db8:12::1/64
 ipv6 ospf 1 area 0
 no shutdown
exit
interface gigabitEthernet 0/0/1
 ip address 10.10.0.2 255.255.255.0
 ipv6 address 2001:db8:10::2/64
 standby version 2
 standby 10 ip 10.10.0.1
 standby 10 priority 110
 standby 10 preempt
 standby 16 ipv6 2001:db8:10::1/64
 standby 16 priority 110
 standby 16 preempt
 ipv6 ospf 1 area 0
 no shutdown
exit
interface gigabitEthernet 0/0/1.99
 encapsulation dot1Q 99
 ip address 10.99.0.251 255.255.255.0
 ipv6 address 2001:db8:99::251/64
 standby version 2
 standby 99 ip 10.99.0.1
 standby 99 priority 110
 standby 99 preempt
 standby 100 ipv6 2001:db8:99::1/64
 standby 100 priority 110
 standby 100 preempt
 ipv6 ospf 1 area 0
exit
end
copy running-config startup-config
```

**Explications**

- `255.255.255.252` : masque /30, deux hôtes, adapté au lien entre routeurs.
- `ipv6 ospf 1 area 0` : annonce l'interface dans l'aire 0.
- `standby version 2` : HSRPv2, nécessaire pour IPv6.
- `standby N ip` / `ipv6` : passerelle virtuelle du groupe N.
- `priority 110` : supérieure à 100, R1 est préféré.
- `preempt` : R1 reprend le rôle actif à son retour.
- `interface ...1.99` **[Ajout]** : sous-interface du VLAN 99.
- `encapsulation dot1Q 99` : traite les trames étiquetées 99.
- Les groupes `16`, `99` et `100` sont des **[Ajouts]**.

**Vérification :** `show standby brief`, `show ip interface brief`, `show ipv6 interface brief`

### Étape 11 : configurer R2-EDGE

**Objectif :** disposer d'une passerelle de secours.

```text
enable
configure terminal
hostname R2-EDGE
ipv6 unicast-routing
lldp run
logging host 10.99.0.10
ipv6 router ospf 1
 router-id 2.2.2.2
exit
interface gigabitEthernet 0/0/0
 ip address 10.0.12.2 255.255.255.252
 ipv6 address 2001:db8:12::2/64
 ipv6 ospf 1 area 0
 no shutdown
exit
interface gigabitEthernet 0/0/1
 ip address 10.10.0.3 255.255.255.0
 ipv6 address 2001:db8:10::3/64
 standby version 2
 standby 10 ip 10.10.0.1
 standby 10 priority 100
 standby 10 preempt
 standby 16 ipv6 2001:db8:10::1/64
 standby 16 preempt
 ipv6 ospf 1 area 0
 no shutdown
exit
interface gigabitEthernet 0/0/1.99
 encapsulation dot1Q 99
 ip address 10.99.0.252 255.255.255.0
 ipv6 address 2001:db8:99::252/64
 standby version 2
 standby 99 ip 10.99.0.1
 standby 99 preempt
 standby 100 ipv6 2001:db8:99::1/64
 standby 100 preempt
 ipv6 ospf 1 area 0
exit
end
copy running-config startup-config
```

**Explications**

- `router-id 2.2.2.2` : identifiant différent de R1.
- Adresses réelles en `.3` et `.252` : propres à R2.
- `priority 100` : valeur par défaut, R2 reste en attente.
- Mêmes groupes et adresses virtuelles que R1 : condition de la redondance.
- `lldp run`, `logging host`, la sous-interface et les groupes 16, 99, 100 sont des **[Ajouts]**.

**Vérification :** `show standby brief`, `show ipv6 ospf neighbor`

### Étape 12 : configurer SRV-Admin

**Objectif :** héberger Syslog, AAA et SFTP.

| Menu | Réglage |
|---|---|
| Desktop > IP Configuration | 10.99.0.10/24, passerelle 10.99.0.1 ; 2001:db8:99::10/64, passerelle 2001:db8:99::1 |
| Services > SYSLOG | Service actif |
| Services > AAA | *Client Name* R1-EDGE, *Client IP* 10.99.0.251, *Secret* ChangeMeRad, *Type* Radius, plus un utilisateur |
| Services > SFTP | *On*, compte `labsftp` avec droits *Read* et *Write* |

**Explications :** l'adresse cliente AAA est celle que R1 utilise pour joindre le serveur. Le secret doit être identique des deux côtés.

### Étape 13 : configurer PC-Admin

**Objectif :** valider l'adressage automatique.

Dans **Desktop > IP Configuration**, choisissez **DHCP** en IPv4 et **Automatic** en IPv6.

**Vérification :** `ipconfig /all`

### Étape 14 : sauvegarder la configuration par SFTP

**Objectif :** exporter un fichier vers le serveur (depuis R1). **[Ajout]**

```text
copy running-config flash:R1-backup.cfg
copy flash:R1-backup.cfg sftp://labsftp:ChangeMeSftp@10.99.0.10/R1-backup.cfg
```

**Explications**

- La première commande crée un fichier local (à vérifier avec `?`).
- La seconde l'envoie au serveur ; `labsftp:ChangeMeSftp` correspond au compte SFTP.
- Pour télécharger, inversez source et destination.
- `ip sftp username` et `ip sftp password` permettent d'éviter les identifiants dans l'URL.

**Vérification :** le fichier apparaît dans **Services > SFTP**.

---

## 7. Validation

### 7.1 Recette

| # | Test | Commande | Résultat attendu |
|---|---|---|---|
| 1 | VLAN | `show vlan brief` | Ports bien affectés |
| 2 | Trunks | `show interfaces trunk` | VLAN 10 et 99 |
| 3 | Voisinage | `show lldp neighbors detail` | R1 et R2 |
| 4 | HSRP | `show standby brief` | R1 Active, R2 Standby |
| 5 | OSPFv3 | `show ipv6 ospf neighbor` | Voisins FULL |
| 6 | DHCP | `show ip dhcp binding` | Bail du PC |
| 7 | ACL | `show access-lists ACL-LAN-LOG` | Compteurs |
| 8 | Syslog | Services > SYSLOG | Messages reçus |

### 7.2 Connectivité depuis PC-Admin

```text
ping 10.10.0.1
ping 10.99.0.2
ping 10.99.0.10
ping 2001:db8:10::1
ping 2001:db8:99::10
```

Ces tests vérifient successivement la passerelle, le commutateur et le serveur, en IPv4 puis en IPv6.

---

## 8. Scénarios de démonstration

### 8.1 Bascule HSRP

**Objectif :** prouver la continuité de service.

1. PC-Admin : `ping -t 10.10.0.1`
2. R1 : passez `Gi0/0/1` en `shutdown`.
3. R2 : `show standby brief` doit afficher **Active**.
4. R1 : `no shutdown`.
5. Vérifiez le retour de R1 en **Active**, puis `Ctrl+C`.

Le DHCP n'est pas redondant : seul R1 distribue des baux.

### 8.2 Diagnostic TDR

**Objectif :** contrôler le câble de Gi1/0/10.

```text
test cable-diagnostics tdr interface gigabitEthernet 1/0/10
show cable-diagnostics tdr interface gigabitEthernet 1/0/10
```

La première commande lance la mesure, la seconde affiche le dernier résultat enregistré. Relancez le test après tout changement de câble.

### 8.3 Câble défectueux

**Objectif :** diagnostiquer une panne physique dans une activité.

1. Ouvrez **Activity Wizard > Initial Network Setup > Cable Connections**.
2. Choisissez le câble PC-Admin vers Gi1/0/10.
3. Saisissez `CopperOpen` dans **Cable Fault** et cochez la case.
4. Côté apprenant : `show interfaces status`, puis le test TDR. Les quatre paires doivent apparaître **Open**.
5. Supprimez le câble et tracez-en un neuf : le rebrancher ne répare pas la panne.

La distance affichée pour une paire ouverte est fixe (0 ± 1 m) et ne localise pas la coupure.

### 8.4 Variante VRRP

**Objectif :** comparer avec HSRP. À réaliser sur une copie du lab, après suppression des groupes HSRP du VLAN 10.

```text
interface gigabitEthernet 0/0/1
 vrrp 10 ip 10.10.0.1
 vrrp 10 priority 110
```

La syntaxe VRRP varie selon la version d'IOS XE : confirmez-la avec `?`. VRRP est un standard ouvert, HSRP un protocole Cisco.

---

## 9. Dépannage

| Symptôme | Causes à vérifier | Commande |
|---|---|---|
| PC sans adresse | VLAN, ACL, pool | `show ip dhcp binding` |
| Serveur injoignable | Sous-interfaces, trunk, passerelle | `show interfaces trunk` |
| Aucun voisin LLDP | `lldp run` absent | `show lldp neighbors` |
| Deux routeurs Active | VLAN natif, trunk, groupe | `show standby brief` |
| Pas de voisin OSPFv3 | Router-id, aire, interface | `show ipv6 ospf interface brief` |
| Échec AAA | Secret, adresse cliente, utilisateur | `show running-config` |
| Échec SFTP | Service, compte, route | `ping 10.99.0.10` |

---

## 10. Sécurité, limites et évolutions

### 10.1 Bonnes pratiques

- Remplacez tous les secrets `ChangeMe...` et ne publiez jamais de vrais mots de passe.
- Désactivez les ports inutilisés et placez-les dans un VLAN isolé.
- Préférez SSH, SNMPv3 et SFTP aux protocoles en clair sur un réseau réel.

### 10.2 Limites

- TDR réservé au C9200L.
- SFTP sans chiffrement réel.
- Aucun récepteur de traps SNMP.
- Journalisation ACL limitée aux ACL IPv4 étendues nommées.
- Le port Fa0 du PC limite le lien à 100 Mbit/s : pour démontrer `TwoPair`, utilisez le PC Gigabit du dossier Miscellaneous.

### 10.3 Évolutions

- DHCP redondant.
- Suivi d'interface HSRP lorsqu'une liaison amont sera ajoutée.
- Activité notée `.pka` avec pannes variables.

---

## 11. Référence des commandes

| Commande | Mode | Rôle |
|---|---|---|
| `enable` | Utilisateur | Passer en mode privilégié |
| `configure terminal` | Privilégié | Entrer en configuration globale |
| `show running-config` | Privilégié | Afficher la configuration active |
| `show startup-config` | Privilégié | Afficher la configuration sauvegardée |
| `copy running-config startup-config` | Privilégié | Sauvegarder |
| `show ip interface brief` | Privilégié | État et adresses IPv4 |
| `show ipv6 interface brief` | Privilégié | État et adresses IPv6 |
| `show vlan brief` | Privilégié | VLAN et ports |
| `show interfaces trunk` | Privilégié | Trunks et VLAN autorisés |
| `show mac address-table` | Privilégié | Adresses MAC apprises |
| `show lldp neighbors` | Privilégié | Voisins découverts |
| `show standby brief` | Privilégié | État HSRP |
| `show ip route` | Privilégié | Table de routage IPv4 |
| `show ipv6 route` | Privilégié | Table de routage IPv6 |
| `no <commande>` | Configuration | Annuler une commande |
| `do <commande>` | Configuration | Lancer une commande privilégiée |

---

## 12. Explications détaillées de chaque étape

Cette section complète les commandes de la section 6 : but, raison, résultat et piège à éviter.

### 12.1 Étape 1 : SW-CORE : initialisation

- **Objectif :** Disposer d’un commutateur identifiable et prêt pour IPv6.
- **Pourquoi :** Un nom clair évite de configurer le mauvais équipement et rend les journaux lisibles.
- **Résultat attendu :** L’invite affiche `SW-CORE` et LLDP est actif.
- **Erreur fréquente :** Oublier `lldp run` : aucun voisin n’apparaît.

### 12.2 Étape 2 : VLAN et gestion

- **Objectif :** Isoler l’administration des utilisateurs.
- **Pourquoi :** Le VLAN 99 porte le serveur et l’adresse de gestion ; la passerelle permet de répondre aux autres réseaux.
- **Résultat attendu :** Les VLAN 10 et 99 existent. L’interface Vlan99 passera active dès qu’un port du VLAN 99 sera actif (étape 6).
- **Erreur fréquente :** Croire à une panne parce que Vlan99 est encore inactive à ce stade.

### 12.3 Étape 3 : Supervision

- **Objectif :** Garder une trace des événements et préparer SNMPv3.
- **Pourquoi :** Sans journal central, les messages restent dispersés sur chaque équipement.
- **Résultat attendu :** Le groupe et l’utilisateur apparaissent ; les messages arriveront au serveur après les étapes 6 et 12.
- **Erreur fréquente :** Attendre des traps : aucun serveur ne les reçoit.

### 12.4 Étape 4 : Règles de sécurité

- **Objectif :** Définir les politiques avant de les appliquer.
- **Pourquoi :** Une ACL ou une politique non attachée à un port ne filtre rien.
- **Résultat attendu :** L’ACL et la politique RA Guard sont listées.
- **Erreur fréquente :** Oublier la ligne DHCP : le PC n’obtient plus d’adresse.

### 12.5 Étape 5 : Port du PC

- **Objectif :** Appliquer la sécurité au plus près de l’utilisateur.
- **Pourquoi :** Le trafic indésirable est arrêté dès son entrée dans le réseau.
- **Résultat attendu :** Le port est connecté, en VLAN 10, avec ses protections.
- **Erreur fréquente :** Se tromper de port ou de sens d’ACL (`in`).

### 12.6 Étape 6 : Trunks et port serveur

- **Objectif :** Acheminer les deux VLAN jusqu’aux routeurs.
- **Pourquoi :** Le VLAN 10 est natif, car les routeurs le traitent sans étiquette sur l’interface physique ; le VLAN 99 est étiqueté.
- **Résultat attendu :** `show interfaces trunk` liste les VLAN 10 et 99 une fois les routeurs actifs.
- **Erreur fréquente :** VLAN natif différent de celui attendu par le routeur.

### 12.7 Étape 7 : R1 : OSPFv3

- **Objectif :** Préparer le routage dynamique IPv6.
- **Pourquoi :** Le router-id identifie le routeur dans OSPF ; il doit être unique.
- **Résultat attendu :** Le processus 1 existe avec l’identifiant 1.1.1.1.
- **Erreur fréquente :** Omettre le router-id sur un routeur sans adresse IPv4 active.

### 12.8 Étape 8 : AAA

- **Objectif :** Authentifier les administrateurs de façon centralisée.
- **Pourquoi :** Le compte local évite de perdre l’accès si le serveur est injoignable ; il ne sert pas si le serveur refuse le mot de passe.
- **Résultat attendu :** La connexion fonctionne avec l’utilisateur du serveur.
- **Erreur fréquente :** Activer `aaa new-model` sans compte local.

### 12.9 Étape 9 : DHCPv4

- **Objectif :** Éviter la saisie manuelle des adresses.
- **Pourquoi :** La passerelle distribuée est l’adresse virtuelle : le PC n’a rien à changer lors d’une bascule.
- **Résultat attendu :** Après l’étape 13, un bail apparaît dans `show ip dhcp binding`.
- **Erreur fréquente :** Distribuer l’adresse réelle de R1 comme passerelle.

### 12.10 Étape 10 : Interfaces de R1

- **Objectif :** Faire de R1 la passerelle principale.
- **Pourquoi :** La priorité 110 et `preempt` rendent le choix prévisible.
- **Résultat attendu :** R1 est Active pour les groupes 10, 16, 99 et 100 ; OSPFv3 devient FULL après l’étape 11.
- **Erreur fréquente :** Oublier `standby version 2` avant les groupes IPv6.

### 12.11 Étape 11 : R2

- **Objectif :** Assurer le relais en cas de panne de R1.
- **Pourquoi :** Les deux routeurs doivent partager groupes et adresses virtuelles.
- **Résultat attendu :** R2 est Standby et voisin OSPFv3 de R1.
- **Erreur fréquente :** Réutiliser le router-id ou les adresses réelles de R1.

### 12.12 Étape 12 : Serveur

- **Objectif :** Fournir Syslog, AAA et SFTP.
- **Pourquoi :** Un seul serveur simplifie le lab, mais constitue un point unique de panne.
- **Résultat attendu :** Les trois services sont actifs.
- **Erreur fréquente :** Secret RADIUS différent entre R1 et le serveur.

### 12.13 Étape 13 : Poste client

- **Objectif :** Vérifier que l’adressage automatique fonctionne.
- **Pourquoi :** IPv4 vient du serveur DHCP de R1 ; IPv6 est construite à partir des annonces des routeurs.
- **Résultat attendu :** Adresse en 10.10.0.x (à partir de .11) et préfixe 2001:db8:10::/64.
- **Erreur fréquente :** Une adresse 169.254.x.x signale un échec DHCP.

### 12.14 Étape 14 : Sauvegarde SFTP

- **Objectif :** Conserver une copie hors du routeur.
- **Pourquoi :** En cas d’erreur ou de remplacement, la configuration peut être récupérée.
- **Résultat attendu :** `R1-backup.cfg` est visible sur le serveur.
- **Erreur fréquente :** Compte sans droit Write ou service désactivé.

---

## 13. Questions de révision

1. Pourquoi autoriser le DHCP avant la règle `permit ip 10.10.0.0` dans l’ACL ?
2. Que se passe-t-il si R1 revient en ligne sans `preempt` ?
3. Quelle différence entre HSRP et VRRP ?
4. Pourquoi le DHCP reste-t-il un point unique de panne ?
5. Comment reconnaître un câble `TwoPair` ?

**Réponses**

1. La requête initiale part de l’adresse 0.0.0.0, qui ne correspond pas au réseau 10.10.0.0/24.
2. R2 reste Active tant qu’il fonctionne.
3. HSRP est un protocole Cisco, VRRP un standard ouvert.
4. Seul R1 possède le pool.
5. Le lien négocie à 100 Mbit/s au plus ; le TDR du C9200L montre les paires C et D ouvertes.

---

## 14. Glossaire

| Sigle | Signification |
|---|---|
| ACL | Access Control List |
| LLDP | Link Layer Discovery Protocol |
| RA | Router Advertisement |
| SVI | Switch Virtual Interface |
| TDR | Time Domain Reflectometry |
| VIP | Adresse IP virtuelle |
| AAA | Authentication, Authorization, Accounting |
| HSRP | Hot Standby Router Protocol |
| VRRP | Virtual Router Redundancy Protocol |
| SLAAC | Stateless Address Autoconfiguration |
| SFTP | SSH File Transfer Protocol |

## 15. Ressources

- [What's New](https://tutorials.ptnetacad.net/help/default/whatsNew.htm)
- [Câbles défectueux et TDR](https://tutorials.ptnetacad.net/help/default/activityWizard_initialNetwork.htm#Faulty-Cables)
- [Services du serveur et SFTP](https://tutorials.ptnetacad.net/help/default/config_servers.htm#SFTP)
- [Packet Tracer sur NetAcad](https://www.netacad.com/courses/packet-tracer)

---

*Document non officiel. Cisco et Packet Tracer sont des marques de Cisco Systems, Inc.*
