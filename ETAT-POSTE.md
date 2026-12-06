# Etat du poste de Zak (mis a jour automatiquement)

Dernier passage : 2026-12-06 03:00 (Deployer) : **A SURVEILLER**
Version en service : `9700765` (C:\ZakM)

## Ce qui s'est passe
- deja a jour (9700765)
- verification : 3 ligne(s) rouge(s)

## verifier-zak.ps1
```
Zak M · vérification du 2026-12-06 03:00 (service en lecture seule)
Pont           ROUGE  statut disconnected, depuis 1 min, pid 2232
Passerelle     ROUGE  processus ABSENT, état running, WhatsApp connected, état écrit il y a 12996 s
Plugin         VERT   installé, identique à cette copie
Cerveau        VERT   claude -p répond en 5 s (sonnet)
Plan B         VERT   pas sur ce poste (Competences)
Chrome LBC     ROUGE  non vérifié (-SansChrome)
Chrome 1688    VERT   pas sur ce poste (Competences)
Veille         ROUGE  armé : aujourd'hui vers 07:00, 16 flux ; dernier envoi 2026-12-05 ; MAIS passerelle absente
Disque         VERT   164.1 Go libres sur C:, journaux 1.6 Mo
Démarrage      VERT   AgentAMBE-POC-Zak-Garde (Running, pont + passerelle)

4 point(s) rouge(s).
```

Consignes : pousser le code sur main de comambe-sys/zak-m (tests verts). Deploiement chaque nuit a 3 h, a vide.
