# TP5 — Conteneurs et Kubernetes

## Objectifs
- Construire et sécuriser une image Docker.
- Analyser les vulnérabilités avec Trivy.
- Déployer une application sur Kubernetes avec k3s.
- Contrôler les accès réseau avec NetworkPolicies.
- Appliquer une politique de sécurité avec Kyverno.

## Travaux réalisés
- Construction de l'image portail avec Python 3.12-slim.
- Exécution du conteneur avec un utilisateur non privilégié (UID 10001).
- Analyse des images et du système de fichiers avec Trivy.
- Génération d'un SBOM.
- Déploiement du portail et de PostgreSQL sur k3s.
- Mise en place et test des NetworkPolicies.
- Installation de Kyverno et validation de la politique interdisant les pods sans runAsNonRoot: true.

## Résultats
- Pods portail et PostgreSQL : Running au dernier contrôle.
- Test d'accès PostgreSQL : autorisé avec le label attendu et refusé sans ce label.
- Politique Kyverno : test de refus d'un pod non conforme réussi.
- Trivy : aucune vulnérabilité CRITICAL détectée dans l'image portail lors du dernier contrôle.
- Analyse des secrets du dossier applicatif : aucun secret détecté.

## Sécurité
Ne jamais publier les mots de passe PostgreSQL, secrets Kubernetes, jetons, fichiers .env ou données confidentielles.

## Captures
Ajouter les captures anonymisées de Docker, Trivy, Kubernetes, NetworkPolicies et Kyverno.

## Bilan
TP réalisé avec les contrôles Docker, Trivy et Kubernetes documentés.
