# Procédure de triage d'un analyste SOC N1

## 1. Lire l'alerte
Quoi, qui (compte), où (machine, IP), quand (date et heure **en UTC**), quelle source (SIEM, antivirus, VPN…).

## 2. Prioriser avec trois questions
1. **Gravité** : si c'est réel, que peut faire l'attaquant ?
2. **Criticité de l'actif** : poste bureautique ou serveur critique ? Utilisateur standard ou compte à privilèges (direction, finances, administrateurs) ?
3. **Confiance** : la règle est-elle fiable ou connue pour faire du bruit ?

## 3. Vérifier et enrichir
- Historique du compte et de la machine (habitudes, horaires, localisations).
- Réputation de l'IP, du domaine ou du fichier.
- Autres événements liés dans le SIEM (avant et après l'alerte).
- Changements planifiés ou tests autorisés en cours.

## 4. Qualifier

| Qualification | Définition | Action |
| --- | --- | --- |
| Vrai positif | Attaque réelle | Escalade selon le playbook |
| Vrai positif bénin | Activité réelle mais autorisée (test, scan d'audit) | Documenter l'exception, clôturer |
| Faux positif | La règle s'est trompée | Clôturer, proposer un ajustement de la règle |
| Faux négatif | Attaque sans alerte | Découvert plus tard : retour d'expérience obligatoire |

Règle : on distingue toujours le **fait** (« connexion depuis 185.x.x.x à 03:12 UTC ») de l'**hypothèse** (« compromission probable, à confirmer par… »).

## 5. Décider
- **Escalader au N2** : vrai positif ou doute sérieux sur un actif critique. Par téléphone en plus du ticket si c'est critique.
- **Clôturer** : vrai positif bénin ou faux positif, avec une justification.
- **Ouvrir un ticket d'amélioration** : mauvaise configuration à corriger, service exposé inutilement.
- Ne pas sur-escalader : chaque alerte inutile prend du temps au N2.

## 6. Rédiger le ticket
1. Résumé en deux phrases.
2. Faits vérifiés (compte, machine, IP, horodatage UTC, source).
3. Vérifications effectuées et résultats.
4. Analyse et qualification justifiée.
5. Actions réalisées et actions recommandées.
6. Indicateurs de compromission (IOC).

Un bon ticket permet au N2 de reprendre l'alerte sans poser une seule question.
