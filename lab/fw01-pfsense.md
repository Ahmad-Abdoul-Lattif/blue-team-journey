# FW01 : installation et configuration de pfSense

## Résumé

| Élément | Valeur |
| --- | --- |
| Version | pfSense CE 2.6.0, mise à jour en 2.7.0 |
| Ressources | 1 vCPU, 1 Go de RAM, 10 Go de disque (ZFS) |
| WAN (em0) | DHCP via le NAT VMware (192.168.3.150) |
| LAN (em1) | 10.10.10.254/24, DHCP .100 à .199 |
| OPT1 (em2) | 10.10.20.254/24, DHCP .100 à .150, aucune règle (tout bloqué) |
| Nom | FW01.lab.internal |
| Fuseau | Etc/UTC, NTP par défaut |

## Étapes

1. Création de deux réseaux Host-only dans le Virtual Network Editor (VMnet10 et VMnet11, DHCP VMware désactivé).
2. Création de la VM : FreeBSD 64-bit, BIOS, 3 cartes réseau dans l'ordre NAT, VMnet10, VMnet11 ; carte son et USB supprimées.
3. Installation : clavier français, partitionnement Auto (ZFS), stripe sur un disque.
4. Console : attribution des interfaces (option 1) puis adressage du LAN et d'OPT1 (option 2).
5. Assistant web : nom, domaine `lab.internal`, UTC, RFC1918 non bloqué sur le WAN (WAN privé dans le lab), bogons bloqués, mot de passe administrateur changé.
6. Snapshot de référence VM éteinte, puis mise à jour en 2.7.0 et nouveau snapshot.

## Vérifications

| Test | Résultat |
| --- | --- |
| Ping de pfSense vers 8.8.8.8 | 0 % de perte, environ 38 ms |
| Ping du PC vers 10.10.10.254 | 0 % de perte, TTL 64 (FreeBSD) |
| Interface web `https://10.10.10.254` | Accessible (certificat auto-signé) |

## Incidents rencontrés et résolution

| Problème | Diagnostic | Résolution |
| --- | --- | --- |
| Ping vers Internet de 6 à 8 secondes depuis pfSense | Comparaison : 35 ms depuis Windows, donc le service NAT de VMware est en cause | Redémarrage de « VMware NAT Service » |
| Échec de la mise à jour vers 2.8.1 (« Unable to check for updates ») | DNS fonctionnel (test sur www.netgate.com) ; le dépôt pfSense est trouvé par enregistrement SRV | Diagnostic limité dans le temps ; version 2.7.0 conservée pour le lab |

## Ce que j'en retiens pour le SOC

- Le **TTL** donne une indication sur le système distant (64 : Linux/FreeBSD, 128 : Windows), mais un NAT ou un proxy peut le modifier.
- Le préfixe MAC `00:0c:29` signale une machine virtuelle VMware.
- Un **mot de passe par défaut** sur un pare-feu est une non-conformité grave (PCI DSS, ISO 27001).
- On **sauvegarde avant chaque changement** et on vérifie après.
