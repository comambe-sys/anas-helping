# Etat du poste de Zak (mis a jour automatiquement)

Dernier passage : 2026-12-25 13:00 (Verifier) : **OK**
Version en service : `9700765` (C:\ZakM)

## Ce qui s'est passe
- verification : 0 ligne(s) rouge(s)

## verifier-zak.ps1
```
Zak M · vérification du 2026-12-25 13:00 (service en lecture seule)
Pont           VERT   statut connected, depuis 19260 min, pid 9864
Passerelle     VERT   processus vivant, état running, WhatsApp connected, état écrit il y a 60 s
Plugin         VERT   installé, identique à cette copie
Cerveau        ROUGE  non vérifié (-SansClaude)
Plan B         VERT   pas sur ce poste (Competences)
Chrome LBC     ROUGE  non vérifié (-SansChrome)
Chrome 1688    VERT   pas sur ce poste (Competences)
Veille         VERT   armé : 26-12 vers 07:00, 16 flux ; dernier envoi 2026-12-25
Disque         VERT   169.1 Go libres sur C:, journaux 48.3 Mo
Démarrage      VERT   AgentAMBE-POC-Zak-Garde (Running, pont + passerelle)

2 point(s) rouge(s).
```

Consignes : pousser le code sur main de comambe-sys/zak-m (tests verts). Deploiement chaque nuit a 3 h, a vide.
