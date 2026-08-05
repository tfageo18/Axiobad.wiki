# Déploiement en production (AWS)

L'application est déployée sur **https://axiobad.thomas-fageol.fr** :
- HTTPS via Let's Encrypt (renouvellement automatique par cron).
- Hébergée sur une seule instance EC2 (Elastic IP, DNS Route53).
- Démarrage garanti au boot de l'instance via un service systemd (`axiobad.service`) qui relance
  la stack Docker, en plus du `restart: unless-stopped` des conteneurs.
- Emails transactionnels envoyés via Amazon SES (domaine vérifié avec DKIM).

## Pourquoi cette architecture (option la moins chère)

La base de données PostgreSQL tourne dans un conteneur (pas de RDS), sur une **seule instance EC2**
(architecture ARM Graviton). C'est l'option la moins chère pour un usage 24/7 léger : quelques
euros par mois (instance + volume EBS), contre un coût bien plus élevé avec ECS Fargate ou RDS.

## Mise en place

1. Créer une instance EC2 (Amazon Linux 2023, ARM Graviton), avec :
   - un Security Group ouvrant le port 22 (SSH, restreint), 80 (HTTP) et 443 (HTTPS) ;
   - le script `deploy/aws/ec2-user-data.sh` en "user data" au lancement (installe Docker, clone
     le dépôt dans `/opt/axiobad`, obtient le certificat Let's Encrypt, démarre l'application, et
     installe le service systemd `axiobad.service` pour un démarrage garanti au boot).
2. Configurer `.env.prod.local` sur le serveur (généré automatiquement au premier boot avec des
   secrets aléatoires ; éditer `MAILER_DSN`/`MAILER_FROM` pour un vrai envoi d'emails — voir la
   page [Notifications](Notifications)).
3. Générer une paire de clés VAPID (`php bin/console app:push:generer-cles-vapid` dans le
   conteneur `app`) et renseigner `VAPID_PUBLIC_KEY`/`VAPID_PRIVATE_KEY`/`VAPID_SUBJECT` dans
   `.env.prod.local` pour activer les notifications push navigateur (sinon la fonctionnalité est
   simplement absente, sans erreur).

Le fichier `compose.prod.yaml` est un overlay du `compose.yaml` de dev : pas de bind-mount du code,
`APP_ENV=prod`, redémarrage automatique des conteneurs, port PostgreSQL non exposé publiquement.

## Mises à jour

Après un `git push`, sur le serveur :

```bash
bash deploy/aws/redeploy.sh
```

## Sauvegarde

La base de données étant dans un conteneur avec un volume Docker (donc sur l'EBS de l'instance),
il n'y a pas de sauvegarde automatique gérée par AWS. Il est recommandé de planifier :
- un snapshot EBS régulier de l'instance (via AWS Backup, quelques centimes par Go/mois), et/ou
- un `pg_dump` régulier (cron) vers un bucket S3 (stockage très peu coûteux).
