# Travail lourd confié à Anas (état au 01-12-2026)

Source : `zak-m/poc-v4/SUITE-DES-TRAVAUX.md`. Ordre de priorité.

## 1. Chantier 1 : moteur Claude « comme un chat » (priorité)
Remplacer le routage par mots-clés (`routage.py`, `cerveau.deplier`, `veut_recherche`) par un agent Claude par message :
mémoire de discussion, WebSearch, Gmail et Agenda en lecture, Henrri/Leboncoin délégués par un MCP local
(`zakm-taches`), écritures toujours en plan + sondage.
- Point de vigilance : un agent qui lit les mails ET cherche sur le web peut fuiter une donnée (injection). Deux passes, ou pas de WebFetch avec Gmail.
- Acceptation : rejouer les conversations réelles du 29-11 et du 30-11 (sur le poste) ; 312 tests verts.
- Le poste peut faire l'étape rapide (routeur Claude) si tu le demandes.

## 2. Chantier 3 : pont WhatsApp robuste
Coupure de 12 h (01-12, 01:17 → 13:06, code 405). Vérifier `getWAVersion` dans `bridge.js`, envisager `hermes update`,
ralentir les relances au-delà de 30 min et le signaler dans `verifier-zak.ps1`.

## 3. Agent en permanence (demandé le 01-12)
Aujourd'hui : la garde (`AgentAMBE-POC-Zak-Garde`) se lance à l'ouverture de session + déclencheur horaire, sans limite
de durée ; la mise en veille secteur est désactivée. Le pont, la passerelle et la garde tournent (vérifié 01-12 soir).

Trou restant : **après un redémarrage (ex. Windows Update), rien ne repart tant que personne n'ouvre la session**
(AutoAdminLogon = 0). La garde a besoin d'une session ouverte (Chrome / Claude in Chrome). Décision pour toi et Zak :
- ouverture de session automatique (Sysinternals Autologon, mot de passe chiffré dans LSA) + verrouillage de l'écran juste après ;
- et/ou heures d'activité Windows Update réglées pour éviter les redémarrages non prévus ;
- alerte WhatsApp à Zak quand le poste a redémarré.
Le poste n'a rien changé à ces réglages système sans ton accord.

## 4. Incident 5 : revue horaire bloquée sur les autorisations
27 passages sans rapport : chaque passage attend une autorisation PowerShell. Ouvrir la tâche « Zak M · relire les
réponses WhatsApp » dans l'appli, Run now, accepter (ou régler son mode d'autorisation).

## 5. Chantier 2 : Henrri toujours connecté
Tab Reloader sur l'onglet Henrri + `henrri.net` toujours actif (procédure dans `FICHE_ZAK.md`), puis côté code un
message unique par jour à Zak quand Henrri est déconnecté.
