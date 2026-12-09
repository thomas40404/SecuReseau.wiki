# Projet — Concevoir l'examen pratique du cours

Travail de groupe demandé en fin de cours : concevoir l'examen pratique (2h, sans accès Internet) de ce cours de sécurité réseau. Le détail complet (images Docker, sites autorisés, scénario, déroulé minuté, énoncé, corrigé, QCM et question ouverte) vit dans le dépôt dédié du projet : [github.com/thomas40404/SecuReseau](https://github.com/thomas40404/SecuReseau).

## Consignes du projet

- Concevoir l'examen (2h, sans accès Internet), de A à Z, avec nos propres exercices (pas une reprise de ceux du cours), couvrant des compétences similaires à celles vues en TP.
- Quelques questions à choix multiple (QCM) théoriques, optionnelles.
- Le travail doit commencer par : la liste des images Docker / programmes installés dans la VM d'examen, et la liste des sites web autorisés à traverser le pare-feu (tout le reste bloqué par défaut).

## Résumé de la conception retenue

- **Scénario** : "NovaCorp", une entreprise fictive **100% inventée pour ce projet** — aucune réutilisation du dépôt de TP du cours (`xavierdubruille/secu_tp`). Les étudiants mènent un test d'intrusion complet contre une infrastructure construite spécifiquement pour l'examen.
- **Infrastructure** : un seul `docker-compose.yml` avec 4 services originaux (`novacorp-files`, `novacorp-infra`, `novacorp-client`, `novacorp-web`), construits une fois avant la coupure réseau.
- **Format** : 5 missions qui s'enchaînent sur la même infrastructure, pour une durée totale d'environ 2h — OSINT/analyse de métadonnées, reconnaissance réseau (`nmap`), attaque réseau (ARP spoofing + sniffing), brute-force (SSH/FTP), sécurité web (SQLi, IDOR, injection de commande).
- **7 flags** (`FLAG{...}`) à trouver, un par sous-mission, qui servent de preuve de réussite en plus des captures/commandes dans le rapport.
- **Sites autorisés par le pare-feu** : aucun — liste blanche vide, tout nécessaire est local (pas de recherche externe requise pour résoudre l'examen).
- **Évaluation théorique optionnelle** : un QCM de 5 questions et une question ouverte de synthèse demandant de relier chaque mission à une parade D3FEND.

## Suite

- Semaine de révision : test de l'examen à blanc conçu par un autre groupe.
- Entretien individuel (10-15 min) pour discuter du travail.
