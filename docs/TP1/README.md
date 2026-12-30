# TP1 — Keycloak, SSO et MFA

## Objectifs

* Déployer Keycloak.
* Créer le realm ispa et les utilisateurs.
* Configurer les rôles et la MFA.
* Protéger le portail avec OpenID Connect et oauth2-proxy.

## État

Keycloak et le realm ispa ont été configurés. Le SSO reste partiellement fonctionnel : une erreur invalid\_redirect\_uri a été constatée entre Keycloak et oauth2-proxy. Le parcours complet de connexion et la MFA ne sont pas encore validés.

## Vérifications restantes

1. Vérifier les rôles et utilisateurs.
2. Vérifier l'activation de la MFA.
3. Corriger l'URI de redirection du client Keycloak.
4. Valider la connexion complète jusqu'au portail.

## Sécurité

Ne jamais publier les mots de passe, secrets clients, fichiers .env, jetons ou exports contenant des données personnelles.

## Bilan

TP partiellement réalisé. La validation de bout en bout du SSO et de la MFA reste à terminer.

## Questions de compréhension et corrections



### Q5 — Différence entre authentification et autorisation



L'authentification consiste à vérifier l'identité d'un utilisateur. Dans ce TP, elle est assurée par Keycloak, qui vérifie les identifiants et peut demander un code OTP.



L'autorisation consiste à déterminer les ressources et les actions accessibles à cet utilisateur. Elle repose sur les rôles attribués dans le realm `ispa`, transmis dans les informations du jeton et exploités par le portail.



Keycloak assure donc l'authentification et fournit les informations d'identité. Le portail applique les règles d'accès selon les rôles reçus.



### Q6 — Pourquoi Direct Access Grants échoue-t-il pour k.kouassi ?



Le compte `k.kouassi` doit effectuer une authentification multifacteur. Une demande utilisant uniquement le nom d'utilisateur et le mot de passe ne fournit pas le code OTP attendu par le parcours MFA. Elle peut donc échouer.



Ce mode est déconseillé en production car l'application collecte directement le mot de passe de l'utilisateur. Cela augmente les risques d'exposition des identifiants et ne permet pas de bénéficier correctement des mécanismes modernes d'authentification interactive.



### Q7 — Risque si le portail écoute sur 0.0.0.0:5000



Le portail fait confiance aux en-têtes `X-Forwarded-...` transmis par le proxy d'authentification.



S'il écoute sur `0.0.0.0:5000`, il peut devenir directement accessible depuis le réseau. Un attaquant pourrait alors contourner oauth2-proxy et envoyer des en-têtes falsifiés pour tenter de se faire passer pour un utilisateur autorisé.



En écoutant uniquement sur `127.0.0.1:5000`, le portail limite les connexions à la machine locale.



\*\*Test depuis admin01 : à effectuer et résultat à ajouter.\*\*



### Q8 — Pourquoi préférer TOTP au SMS ?



Une application TOTP génère localement des codes temporaires à partir d'un secret partagé et de l'heure. Elle fonctionne sans connexion Internet ni réception de SMS.



Elle évite notamment les risques liés à l'interception des SMS, au détournement de carte SIM et aux problèmes de couverture du réseau mobile.



### Q9 — Quelles informations ne doivent jamais figurer dans un JWT signé mais non chiffré ?



La charge utile d'un JWT signé reste lisible par toute personne qui possède le jeton.



Il ne faut jamais y placer :

- Un mot de passe.

- Un secret client ou une clé privée.

- Un code OTP ou un secret TOTP.

- Des informations personnelles sensibles non nécessaires.

- Des données confidentielles ou bancaires.



Le jeton doit contenir uniquement les informations nécessaires à l'identification et à l'autorisation.



## Conclusion



Le TP1 a permis de mettre en place les premiers éléments de gestion centralisée des identités avec Keycloak. Le realm `ispa` et sa configuration ont été préparés. La connexion complète entre Keycloak, oauth2-proxy et le portail reste à valider en raison d'une erreur d'URI de redirection. Le parcours MFA doit également être testé jusqu'au bout.
