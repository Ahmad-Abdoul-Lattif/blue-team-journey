# Ticket d'escalade : compromission probable par fatigue MFA

Exemple de ticket N1 pour l'alerte A3 du [cas pratique](cas-file-alertes.md). Toutes les données sont fictives.

```
TICKET SOC-2026-1221-0042            Priorité : P1 (critique)
Analyste : Ahmad SAWADOGO (N1)       Statut : escaladé au N2
Ouvert le : 2026-12-21 08:04 UTC

1. RÉSUMÉ
Connexion VPN réussie au compte de la directrice financière depuis la
Russie à 03:12 UTC, après 6 notifications MFA refusées. Compromission
de compte probable par fatigue MFA (MITRE ATT&CK T1621).

2. FAITS
- Compte : d.compaore (directrice financière, droits sur les virements)
- Événement : connexion VPN réussie, 2026-12-21 03:12:47 UTC
- IP source : 185.x.x.x, géolocalisée en Russie (fournisseur : à préciser)
- MFA : 6 notifications push refusées entre 03:05 et 03:11 UTC,
  7e acceptée à 03:12 UTC
- Appareil : inconnu (aucun historique pour ce compte)
- Source : alerte Wazuh, règle VPN / MFA
- Session : [active / terminée à HH:MM UTC] (à confirmer)

3. VÉRIFICATIONS
- Journaux VPN : aucune connexion de ce compte depuis l'étranger
  sur les 90 derniers jours
- Journaux MFA : séquence de refus puis acceptation confirmée
- Horaires habituels de l'utilisatrice : 07:30 à 18:30 UTC
- Déplacement déclaré à l'étranger : non (vérifié avec les RH)

4. ANALYSE
Le mot de passe était connu de l'attaquant : la MFA ne se déclenche
qu'après un mot de passe valide. La série de refus suivie d'une
acceptation correspond à une attaque par fatigue MFA. Pays, horaire
et appareil inhabituels. Compte à forte valeur (virements).
Qualification : vrai positif probable.

5. ACTIONS
Réalisées :
- Escalade au N2 par téléphone à 08:06 UTC, puis par ticket
- Préservation des journaux VPN et MFA (export joint)
Recommandées (selon playbook, à valider par le N2) :
- Couper immédiatement la session VPN
- Réinitialiser le mot de passe et révoquer les sessions et jetons MFA
- Bloquer l'IP 185.x.x.x sur le VPN
- Joindre l'utilisatrice par téléphone (pas par e-mail)
- Vérifier avec les opérations financières les virements émis
  depuis 03:12 UTC
- Rechercher les règles de transfert créées dans sa messagerie

6. INDICATEURS (IOC)
- IP : 185.x.x.x
- Compte : d.compaore
```

## Pourquoi ces choix

- **Date complète en UTC** : le ticket reste exploitable dans six mois et dans un SOC qui sert plusieurs pays.
- **Faits séparés de l'analyse** : le N2 sait ce qui est prouvé et ce qui est supposé.
- **Contact par téléphone** : si le compte est compromis, l'attaquant peut lire la messagerie de la victime.
- **Règles de messagerie** : après une prise de compte, les attaquants cachent souvent les e-mails liés aux virements pour préparer une fraude.
