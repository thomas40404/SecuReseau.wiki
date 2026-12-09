# Projet — Concevoir l'examen pratique du cours

Travail de groupe demandé en fin de cours : concevoir l'examen pratique (2h, sans accès Internet) de ce cours de sécurité réseau. Le détail complet (images Docker, sites autorisés, scénario, déroulé minuté, énoncé, corrigé, QCM et question ouverte) vit dans le dépôt dédié du projet : [github.com/thomas40404/SecuReseau](https://github.com/thomas40404/SecuReseau).

## Consignes du projet

- Concevoir l'examen (2h, sans accès Internet), reflétant ce qui a été vu en TP, couvrant la matière de plusieurs séances (entre 3 et 6).
- Quelques questions à choix multiple (QCM) théoriques, optionnelles.
- Possibilité de se baser sur des ressources existantes (ce qui a été fait en TP).
- Le travail doit commencer par : la liste des images Docker / programmes installés dans la VM d'examen, et la liste des sites web autorisés à traverser le pare-feu (tout le reste bloqué par défaut).

## Résumé de la conception retenue

- **Scénario** : fil rouge "ACME-BE" (même entreprise fictive qu'en TP1/TP2), un test d'intrusion complet du renseignement initial jusqu'à la compromission d'un serveur interne.
- **Infrastructure** : réutilisation directe des images Docker réelles des TP1 à TP6 (`nginx:alpine`, la stack `acme_dmz`/`acme_lan` du TP2, les labos SEED du TP3, Juice Shop en mode CTF pour TP4/TP5, la chaîne ActiveMQ/Metasploit du TP6) — aucun environnement inventé.
- **Couverture** : 5 séances (TP1 → TP3, TP4+TP5 combinés, TP6), missions réduites pour tenir dans les 120 minutes.
- **Sites autorisés par le pare-feu** : aucun — liste blanche vide, cohérent avec l'esprit déjà vu en TP6 (recherche de CVE hors-ligne via Metasploit).
- **Évaluation théorique optionnelle** : un QCM de 5 questions (ARP, IDOR vs mass assignment, SYN cookies, SUID, routes Metasploit) et une question ouverte de synthèse demandant de relier chaque mission à une parade D3FEND (vu en TP7).

## Suite

- Semaine de révision : test de l'examen à blanc conçu par un autre groupe.
- Entretien individuel (10-15 min) pour discuter du travail.
