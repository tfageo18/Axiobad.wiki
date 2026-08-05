# Notifications

## Notifications automatiques (email)

Axiobad envoie des emails automatiquement, sans action du bureau :

- **Immédiatement** : quand une raquette est marquée prête (cordage), et quand une place se
  libère sur un créneau à capacité limitée (promotion depuis la liste d'attente, à confirmer sous
  24h).
- **Une fois par jour** (8h du matin) : rappel de réponse à un créneau dans 2 jours si vous n'avez
  pas encore répondu, rappel si votre promotion de liste d'attente expire bientôt, rappel si votre
  invitation de compte expire bientôt, rappel d'un évènement auquel vous êtes inscrit dans 2 jours,
  rappel d'une convocation interclubs dans 3 jours si vous n'avez pas répondu, et — chaque lundi —
  rappel des adhésions impayées de la saison en cours.

Ces notifications sont **désactivées par défaut** pour tout nouveau licencié. Pour les activer,
cocher **« Recevoir les notifications automatiques par email »** sur la page **Mon compte**. Le
**bureau peut aussi changer ce réglage** pour n'importe quel licencié depuis sa fiche (page
Licenciés → Modifier). Cela n'affecte pas l'email d'activation de compte (essentiel), ni les
communications ciblées envoyées manuellement par le bureau — seulement ces rappels automatiques.

Il n'y a pas encore d'historique des notifications reçues, ni de réglage plus fin (choisir quels
types de rappels recevoir).

## Notifications push sur un appareil

En complément de l'email, chaque licencié peut activer les **notifications push navigateur** sur
un ou plusieurs de ses appareils (téléphone, ordinateur), depuis la page **Mon compte** → section
« Notifications push sur cet appareil » → bouton **« Activer les notifications push sur cet
appareil »**. Le navigateur demande alors l'autorisation d'afficher des notifications ; une fois
accordée, cet appareil reçoit désormais les mêmes évènements que ceux envoyés par email (raquette
prête, rappels quotidiens...), même quand Axiobad n'est pas ouvert. Le bouton se transforme en
**« Désactiver »** pour couper les notifications sur cet appareil précis — les autres appareils
éventuellement abonnés ne sont pas affectés.

Cette activation est **par appareil et par navigateur**, indépendante de la préférence email
ci-dessus : un licencié peut par exemple ne recevoir que du push sur son téléphone et couper les
emails, ou l'inverse. Si le serveur n'a pas de clé VAPID configurée, la section l'indique et le
push reste simplement indisponible.

Côté serveur, les clés VAPID se génèrent avec :

```bash
docker compose exec php bin/console app:push:generer-cles-vapid
```

Puis `VAPID_PUBLIC_KEY` / `VAPID_PRIVATE_KEY` / `VAPID_SUBJECT` (une adresse `mailto:`) dans
`.env.local` (dev) ou `.env.prod.local` (production) — voir
[Déploiement en production](Déploiement-en-production).

## Configuration email (production)

Pour que les emails d'invitation partent réellement en production, la variable d'environnement
`MAILER_DSN` doit pointer vers un vrai service d'envoi SMTP dans `.env.prod.local` sur le serveur,
par exemple avec **Amazon SES** (utilisé en production pour Axiobad, 62 000 emails/mois gratuits
depuis une instance EC2) :

```
MAILER_DSN=smtp://IDENTIFIANT:MOT_DE_PASSE@email-smtp.RÉGION.amazonaws.com:587
MAILER_FROM=noreply@votre-domaine.fr
```

Un compte SES neuf démarre en mode **sandbox** (envoi limité aux adresses vérifiées manuellement) :
il faut demander la sortie du sandbox (« production access ») dans la console SES pour pouvoir
envoyer à n'importe quelle adresse de licencié. Le domaine d'envoi doit aussi être vérifié (DKIM).

En développement local (sans serveur mail configuré), l'email n'est pas réellement envoyé
(DSN `null://null`) — c'est le comportement par défaut si `MAILER_DSN` n'est pas renseigné.

Puis redémarrer les conteneurs (`docker compose -f compose.yaml -f compose.prod.yaml
--env-file .env.prod.local up -d`).
