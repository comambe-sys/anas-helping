# Etat du poste de Zak (mis a jour automatiquement)

Dernier passage : 2026-12-24 03:00 (Deployer) : **A SURVEILLER**
Version en service : `9700765` (C:\ZakM)

## Ce qui s'est passe
- deja a jour (9700765)
- verification : 1 ligne(s) rouge(s)

## verifier-zak.ps1
```
Zak M · vérification du 2026-12-24 03:00 (service en lecture seule)
Pont           VERT   statut connected, depuis 17220 min, pid 9864
Passerelle     VERT   processus vivant, état running, WhatsApp connected, état écrit il y a 44 s
Plugin         VERT   installé, identique à cette copie
Cerveau        ROUGE  claude -p code 1 : Failed to authenticate: this login reached its time limit and cannot be renewed.
Plan B         VERT   pas sur ce poste (Competences)
Chrome LBC     ROUGE  non vérifié (-SansChrome)
Chrome 1688    VERT   pas sur ce poste (Competences)
Veille         VERT   armé : aujourd'hui vers 07:00, 16 flux ; dernier envoi 2026-12-23
Disque         VERT   169.2 Go libres sur C:, journaux 48.3 Mo
Démarrage      VERT   AgentAMBE-POC-Zak-Garde (Running, pont + passerelle)

2 point(s) rouge(s).
```

Consignes : pousser le code sur main de comambe-sys/zak-m (tests verts). Deploiement chaque nuit a 3 h, a vide.
