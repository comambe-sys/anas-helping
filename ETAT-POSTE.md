# Etat du poste de Zak (mis a jour automatiquement)

Dernier passage : 2026-12-11 08:00 (Verifier) : **A SURVEILLER**
Version en service : `9700765` (C:\ZakM)

## Ce qui s'est passe
- verification : 1 ligne(s) rouge(s)

## verifier-zak.ps1
```
Zak M · vérification du 2026-12-11 08:00 (service en lecture seule)
Pont           ROUGE  statut disconnected, depuis 329 min, pid 9868
Passerelle     VERT   processus vivant, état running, WhatsApp connected, état écrit il y a 21 s
Plugin         VERT   installé, identique à cette copie
Cerveau        ROUGE  non vérifié (-SansClaude)
Plan B         VERT   pas sur ce poste (Competences)
Chrome LBC     ROUGE  non vérifié (-SansChrome)
Chrome 1688    VERT   pas sur ce poste (Competences)
Veille         VERT   armé : 12-12 vers 07:00, 16 flux ; dernier envoi 2026-12-11
Disque         VERT   162.9 Go libres sur C:, journaux 26.7 Mo
Démarrage      VERT   AgentAMBE-POC-Zak-Garde (Running, pont + passerelle)

3 point(s) rouge(s).
```

Consignes : pousser le code sur main de comambe-sys/zak-m (tests verts). Deploiement chaque nuit a 3 h, a vide.
