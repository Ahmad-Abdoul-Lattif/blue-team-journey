# Architecture du lab

Lab de détection isolé, construit sous VMware Workstation sur un PC Windows (32 Go de RAM, SSD).
Tout trafic entre les zones traverse le pare-feu FW01, qui peut donc le filtrer et le journaliser.

## Schéma

```mermaid
flowchart TB
    INET[Internet] --- NAT["NAT VMware (VMnet8)<br/>192.168.3.0/24"]
    NAT ---|"em0 (WAN) 192.168.3.150"| FW["FW01 · pfSense CE 2.7.0<br/>routage, filtrage, DHCP, journaux"]
    FW ---|"em1 (LAN) 10.10.10.254"| LAN
    FW ---|"em2 (OPT1) 10.10.20.254"| ATK
    subgraph LAN["LAN entreprise · VMnet10 · 10.10.10.0/24"]
        PC["PC hôte 10.10.10.1"]
        FUT1["À venir : DC01, SIEM01, WS01, LNX01"]
    end
    subgraph ATK["Zone ATTACK · VMnet11 · 10.10.20.0/24"]
        KALI["À venir : KALI"]
        BLK["Aucune règle : tout est bloqué par défaut"]
    end
```

## Réseaux

| Réseau | Type VMware | Plage | DHCP | PC hôte connecté | Rôle |
| --- | --- | --- | --- | --- | --- |
| VMnet8 | NAT | 192.168.3.0/24 | VMware | Oui | Sortie Internet (WAN de pfSense) |
| VMnet10 | Host-only | 10.10.10.0/24 | pfSense (.100 à .199) | Oui (10.10.10.1) | LAN « entreprise » |
| VMnet11 | Host-only, sans adaptateur hôte | 10.10.20.0/24 | pfSense (.100 à .150) | Non | Zone attaquant, isolée du PC |

## Machines virtuelles

| Ordre | VM | Système | RAM | Disque | Rôle | État |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | FW01 | pfSense CE 2.7.0 | 1 Go | 10 Go | Pare-feu, routeur, DHCP | En service |
| 2 | DC01 | Windows Server 2022 Core | 2,5 Go | 40 Go | Active Directory, DNS | À venir |
| 3 | SIEM01 | Ubuntu Server 24.04 + Wazuh | 8 Go | 50 Go | SIEM | À venir |
| 4 | WS01 | Windows 10 22H2 | 4 Go | 40 Go | Poste victime + Sysmon | À venir |
| 5 | LNX01 | Ubuntu Server 24.04 | 1 Go | 15 Go | Serveur Linux victime | À venir |
| 6 | KALI | Kali Linux | 3 Go | 30 Go | Attaquant | À venir |

Budget total : environ 19,5 Go de RAM pour les VM, le reste pour Windows.

## Choix de conception

- **Trois zones séparées** : l'attaquant ne peut atteindre les victimes qu'en traversant le pare-feu, ce qui produit des journaux exploitables.
- **DHCP de VMware désactivé** sur les réseaux du lab : un seul serveur DHCP (pfSense) évite les conflits d'adresses.
- **Pas d'adaptateur hôte sur VMnet11** : la zone attaquant ne peut jamais toucher le vrai PC.
- **Pare-feu en .254** : l'adresse .1 est déjà prise par le PC hôte sur VMnet10.
- **Horloges en UTC** : indispensable pour corréler les journaux de plusieurs équipements.
- **Snapshots VM éteinte** avant chaque changement : retour arrière en un clic.
