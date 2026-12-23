# Cas pratique : trier une file de 5 alertes

**Contexte (fictif) :** analyste N1 dans le SOC d'une banque de l'UEMOA. Lundi, 8 h, cinq alertes en attente.

| # | Heure | Alerte |
| --- | --- | --- |
| A1 | Dim. 22:40 | Serveur web public : 3 tentatives SSH avec des utilisateurs inexistants (`admin`, `test`, `oracle`) depuis 185.x.x.x |
| A2 | Lun. 07:52 | Antivirus : `EICAR-Test-File` détecté et mis en quarantaine sur IT-SUPPORT-03 (équipe informatique) |
| A3 | Lun. 03:12 | VPN : connexion réussie de `d.compaore` (directrice financière) depuis une IP en Russie, MFA validée après 6 notifications push refusées |
| A4 | Sam. 23:05 | Nouveau service `TeamViewer` sur SRV-COREBANKING-01, installé par `adm.sankara` (administrateur système) |
| A5 | En continu | Contrôleur de domaine : 4625 toutes les 5 minutes pour `scan_rh` depuis 10.20.5.40 (imprimante RH), mot de passe expiré |

## Analyse

| Priorité | Alerte | Qualification probable | Indices décisifs | Décision |
| --- | --- | --- | --- | --- |
| 1 | A3 | Vrai positif probable | Mot de passe déjà connu (la MFA ne se déclenche qu'après un mot de passe valide), fatigue MFA (ATT&CK T1621), pays et horaire inhabituels, compte à droits sur les virements | Escalade immédiate au N2 |
| 2 | A4 | À confirmer | Outil d'accès à distance (ATT&CK T1219) sur l'actif le plus critique, un samedi soir ; compte compromis, administrateur hors procédure ou acteur interne | Escalade dans tous les cas (violation de politique au minimum) |
| 3 | A1 | Bruit de fond d'Internet | Utilisateurs génériques, 3 essais seulement | Vérifier l'absence de connexion réussie, clôturer, ticket d'amélioration pour restreindre le SSH |
| 4 | A2 | Vrai positif bénin | Fichier de test inoffensif, poste de l'équipe informatique, quarantaine réussie | Confirmer le test auprès de l'utilisateur, clôturer |
| 5 | A5 | Vrai positif bénin (mauvaise configuration) | Compte de service, mot de passe expiré, source connue | Vérifier que l'IP est bien l'imprimante, ticket à l'équipe informatique, clôturer |

## Points clés

- A3 et A4 se défendent toutes les deux en priorité 1 : on les escalade en parallèle.
- Pour A4, on contacte l'administrateur **par téléphone** : si son compte est compromis, l'attaquant peut lire sa messagerie.
- Pour A5, le bruit permanent peut masquer une vraie attaque sur ce compte : on corrige la cause, on ne se contente pas de clôturer.
- Une conclusion s'appuie sur des faits : on écrit « compromission probable, à confirmer par… », jamais « le compte a été piraté » sans preuve.

Le ticket d'escalade de l'alerte A3 est dans [ticket-exemple.md](ticket-exemple.md).
