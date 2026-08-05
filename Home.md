# Axiobad

Application de gestion de club de badminton, développée en **Symfony** + **Twig**, exécutée dans **Docker**.

Fournit aux clubs de badminton un outil pour gérer leurs licenciés, leurs adhésions, leurs créneaux
(badminton, mais aussi d'autres activités type footing ou musculation), leurs gymnases, leurs
équipes et interclubs, leur vie associative (évènements), leur cordage, leur stock (vêtements,
volants), et donner à chaque licencié une page personnelle ainsi qu'un tableau de bord au bureau.

Ce projet est maintenu par une seule personne. Les **issues** et **pull requests** sont les
bienvenues (bugs, suggestions, corrections), mais ce n'est pas un projet ouvert à la réutilisation
libre — voir la page [Contribuer](Contribuer).

## Sommaire

- [Fonctionnalités](Fonctionnalités) — description détaillée de chaque module
- [Démarrage en local](Démarrage-en-local)
- [Déploiement en production (AWS)](Déploiement-en-production)
- [Notifications (email et push)](Notifications)
- [RGPD et confidentialité](RGPD-et-confidentialité)
- [Contribuer (issues / PR)](Contribuer)

## Documentation utilisateur

Pour l'utilisation au quotidien de l'application (pas le code), voir le
[guide d'utilisation](https://github.com/tfageo18/Axiobad/blob/main/docs/guide-utilisation.md),
aussi consultable en ligne une fois connecté, via le menu du compte → **Documentation**.

## Stack technique

- [Symfony](https://symfony.com/) 8.1 (PHP 8.4)
- [Twig](https://twig.symfony.com/)
- [Doctrine](https://www.doctrine-project.org/) ORM + Migrations
- [league/commonmark](https://commonmark.thephpleague.com/) pour le rendu de la documentation
- [PostgreSQL](https://www.postgresql.org/) 16
- [Docker](https://www.docker.com/) / Docker Compose
- Envoi d'emails via [Amazon SES](https://aws.amazon.com/ses/) en production (SMTP)

## Production

L'application est déployée sur **https://axiobad.thomas-fageol.fr**.
