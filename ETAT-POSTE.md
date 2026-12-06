# Etat du poste de Zak (mis a jour automatiquement)

Dernier passage : 2026-12-06 13:00 (Verifier) : **A SURVEILLER**
Version en service : `9700765` (C:\ZakM)

## Ce qui s'est passe
- verification : 3 ligne(s) rouge(s)

## verifier-zak.ps1
```
Zak M · vérification du 2026-12-06 13:00 (service en lecture seule)
Pont           ROUGE  statut disconnected, depuis 4 min, pid 17336
Passerelle     ROUGE  processus ABSENT, état running, WhatsApp connected, état écrit il y a 48993 s
Plugin         VERT   installé, identique à cette copie
Cerveau        ROUGE  non vérifié (-SansClaude)
Plan B         VERT   pas sur ce poste (Competences)
Chrome LBC     ROUGE  non vérifié (-SansChrome)
Chrome 1688    VERT   pas sur ce poste (Competences)
Veille         ROUGE  pas parti à 07:00 aujourd'hui (dernier envoi 2026-12-05) : passerelle à voir ; MAIS passerelle absente
Disque         VERT   163.9 Go libres sur C:, journaux 2.2 Mo
Démarrage      VERT   AgentAMBE-POC-Zak-Garde (Running, pont + passerelle)

5 point(s) rouge(s).
```

Consignes : pousser le code sur main de comambe-sys/zak-m (tests verts). Deploiement chaque nuit a 3 h, a vide.
