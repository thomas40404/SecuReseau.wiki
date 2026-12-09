# Wiki Sécurité réseau — TP

Compte-rendu des labos du cours de sécurité réseau, dans l'ordre réalisé.

| TP | Sujet | Techniques |
|---|---|---|
| [TP1 — Fiche de renseignement ACME-BE](TP01) | OSINT / reconnaissance passive | métadonnées (EXIF/Office), Google dorks, crt.sh, Wayback Machine, phishing kit (SET), mat2 |
| [TP2 — Reconnaissance active du réseau d'ACME](TP02) | Reconnaissance active | Nmap (TCP/UDP, SYN vs connect, NSE), SMB, MySQL, SNMP, capture Wireshark, CVE-2021-41773, backdoor vsftpd |
| [TP3 — Attaques réseau (MITM + DoS)](TP03) | Attaques réseau | ARP poisoning, MITM Telnet, DNS spoofing, SYN flood, SYN cookies |
| [TP4 — Sécurité web : quand une donnée devient une instruction](TP04) | Injection web | SQL injection (login bypass, UNION), sqlmap, cassage de hash, XSS (DOM + stockée), BeEF |
| [TP5 — Sécurité web : quand l'application vous croit sur parole](TP05) | Contrôle d'accès | IDOR, brute-force (ffuf), mass assignment, logique métier (quantité négative) |
| [TP6 — Exploitation, post-exploitation : entrer, pivoter, monter root](TP06) | Exploitation / post-exploitation | RCE ActiveMQ (CVE-2023-46604), pivot via Metasploit (route/autoroute), brute-force SSH, élévation SUID (find, GTFOBins), exfiltration MySQL |
| [TP7 — Défendre : lire une capture, choisir des parades D3FEND](TP07) | Blue team / détection / forensic | Analyse de capture Wireshark (scan de ports SYN furtif), tactiques ATT&CK (Reconnaissance vs Discovery), matrice D3FEND (Model/Harden/Detect/Isolate/Deceive/Evict/Restore), étude de cas Colonial Pipeline |

Chaque page détaille les missions réalisées, les preuves (captures d'écran), les pièges rencontrés et corrigés en cours de route, et la défense associée à chaque faille.

## Projet de groupe

[Projet — Concevoir l'examen pratique du cours](Projet) : conception de l'examen 2h sans Internet pour ce cours, basée sur l'infrastructure réelle des TP1-TP6.
