# TP1 — Keycloak, SSO et MFA

## Objectifs
- Déployer Keycloak.
- Créer le realm ispa et les utilisateurs.
- Configurer les rôles et la MFA.
- Protéger le portail avec OpenID Connect et oauth2-proxy.

## État
Keycloak et le realm ispa ont été configurés. Le SSO reste partiellement fonctionnel : une erreur invalid_redirect_uri a été constatée entre Keycloak et oauth2-proxy. Le parcours complet de connexion et la MFA ne sont pas encore validés.

## Vérifications restantes
1. Vérifier les rôles et utilisateurs.
2. Vérifier l'activation de la MFA.
3. Corriger l'URI de redirection du client Keycloak.
4. Valider la connexion complète jusqu'au portail.

## Sécurité
Ne jamais publier les mots de passe, secrets clients, fichiers .env, jetons ou exports contenant des données personnelles.

## Bilan
TP partiellement réalisé. La validation de bout en bout du SSO et de la MFA reste à terminer.
