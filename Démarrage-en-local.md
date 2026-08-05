# Démarrage en local

```bash
docker compose build
docker compose up -d
docker compose exec php bin/console doctrine:database:create
docker compose exec php bin/console doctrine:migrations:migrate
```

L'application est accessible sur http://localhost:8080.

## Notifications push en local

Pour tester les notifications push navigateur en local, générer une paire de clés VAPID et les
placer dans `.env.local` :

```bash
docker compose exec php bin/console app:push:generer-cles-vapid
```

Puis copier `VAPID_PUBLIC_KEY` / `VAPID_PRIVATE_KEY` affichées dans `.env.local`. Sans ces clés,
la fonctionnalité est simplement absente (pas d'erreur).
