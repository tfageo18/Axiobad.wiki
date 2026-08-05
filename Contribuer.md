# Contribuer

Axiobad n'est **pas un projet open source** : il est développé et maintenu par une seule personne,
et le code n'est pas destiné à être réutilisé ou redistribué librement.

En revanche, **les issues et les pull requests sont les bienvenues** :

- **Issue** : pour signaler un bug, proposer une amélioration ou poser une question sur le
  fonctionnement.
- **Pull request** : pour proposer une correction ou une petite évolution. Toute PR reste soumise
  à relecture et validation avant d'être fusionnée — il n'y a pas d'engagement à accepter une
  contribution telle quelle.

## Avant d'ouvrir une PR

1. Lire [Démarrage en local](Démarrage-en-local) pour faire tourner le projet.
2. Vérifier que le code passe les vérifications de base :
   ```bash
   docker compose exec php bin/console lint:twig templates/
   docker compose exec php bin/console lint:container
   ```
3. Décrire clairement le problème résolu ou la fonctionnalité ajoutée dans la description de la PR.

## Ce que ce n'est pas

- Pas de licence open source associée à ce dépôt : merci de ne pas réutiliser tout ou partie du
  code en dehors de contributions faites directement sur ce projet.
- Pas de garantie de maintenance à long terme des évolutions proposées par des tiers.
