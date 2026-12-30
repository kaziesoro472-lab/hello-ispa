# TP0 — Montage du laboratoire

## 1. Objectifs

- Créer trois machines virtuelles Ubuntu Server 24.04.
- Configurer deux réseaux isolés : NAT et Host-only.
- Définir les adresses IP fixes avec Netplan.
- Sécuriser les accès SSH avec des clés.
- Créer un snapshot de référence.

## 2. Topologie

| Machine | Rôle | NAT | Host-only |
|---|---|---|---|
| gw01 | Passerelle | 10.10.10.10 | 192.168.56.10 |
| app01 | Applications | 10.10.10.20 | 192.168.56.20 |
| admin01 | Bastion et outils | 10.10.10.30 | 192.168.56.30 |

## 3. Rôle des commandes

- ip -br a : afficher les interfaces et leurs adresses IP.
- ping : vérifier la connectivité réseau.
- ssh-keygen : générer une paire de clés SSH.
- ssh-copy-id : installer la clé publique sur une machine distante.
- ssh : vérifier l'accès distant par clé.


## 4. Correction des questions

**Q1 — Pourquoi deux réseaux ?**

Le NAT permet aux VM de communiquer entre elles et d'accéder à Internet. Le réseau Host-only permet l'administration depuis le PC. Un réseau pont exposerait directement les VM au réseau du campus et augmenterait les risques.

**Q2 — Pourquoi régénérer machine-id et les clés SSH après clonage ?**

Chaque VM doit avoir une identité propre. Des clés SSH identiques peuvent entraîner une confusion d'identité et faciliter une usurpation de serveur.

**Q3 — Différence entre clé privée et clé publique ?**

La clé privée reste secrète sur son propriétaire. La clé publique peut être transmise pour permettre l'authentification SSH.

**Q4 — À quoi sert un snapshot ?**

Il permet de revenir rapidement à un état antérieur de la VM. Il ne remplace pas une sauvegarde indépendante, notamment en cas de perte ou de corruption du disque virtuel.


## 5. État et preuves

Le laboratoire utilise les trois machines et les adresses indiquées ci-dessus. Les preuves réseau à joindre sont : ip -br a sur chaque VM, les tests ping depuis admin01 et une connexion SSH sans mot de passe vers app01.

Ne pas ajouter de clé privée ni de fichier d'identité SSH au dépôt.
