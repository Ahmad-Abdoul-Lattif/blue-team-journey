# Blue Team Journey

Mon parcours pour devenir analyste SOC et spécialiste de la détection et de la réponse aux incidents.
Ce dépôt rassemble mes labs, mes règles de détection, mes analyses de cas et mes rapports, du niveau débutant jusqu'au niveau expert.

**Auteur :** Ahmad SAWADOGO, consultant en cybersécurité, Ouagadougou (Burkina Faso)
**Objectif :** analyste SOC et ingénieur détection, d'abord en Afrique de l'Ouest (banques, fintech, paiement mobile), puis à l'international.

## Progression

| Niveau | Thème | Statut |
| --- | --- | --- |
| 1 | Fondations : métier SOC, réseau, journaux Windows et Linux | En cours |
| 2 | Monitoring et SIEM : Wazuh, Splunk, KQL, Suricata, Zeek | À venir |
| 3 | Détection : MITRE ATT&CK, Sigma, YARA, Atomic Red Team | À venir |
| 4 | Threat intelligence et threat hunting : MISP, OpenCTI, phishing | À venir |
| 5 | Réponse aux incidents et forensique : Velociraptor, Volatility | À venir |
| 6 | Automatisation et architecture : SOAR, SOC multi-tenant, cloud | À venir |
| 7 | Expert : gestion de crise, purple teaming, direction d'équipe | À venir |

## Contenu

```
blue-team-journey/
├── README.md
├── lab/
│   ├── architecture.md        Réseaux, VM et schéma du lab
│   └── fw01-pfsense.md        Installation et configuration du pare-feu
└── niveau-1/
    └── 1.1-triage/
        ├── procedure-triage-N1.md   Fiche de triage d'un analyste N1
        ├── cas-file-alertes.md      Analyse d'une file de 5 alertes
        └── ticket-exemple.md        Ticket d'escalade complet
```

## Le lab

Un lab isolé sous VMware Workstation (32 Go de RAM), découpé en trois zones reliées par un pare-feu pfSense.
Détails dans [lab/architecture.md](lab/architecture.md).

## Règles de ce dépôt

- Toutes les données (noms, IP, entreprises) sont **fictives**.
- Tous les tests d'attaque sont réalisés uniquement dans mon lab isolé, jamais sur un système réel.
