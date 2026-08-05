# RGPD et confidentialité

- Pages publiques **Politique de confidentialité**, **Mentions légales** et **Registre des
  traitements** (liens en pied de page de l'application) : données collectées par catégorie,
  finalités, base légale, destinataires, durée de conservation.
- La saisie d'une **information de santé** (allergies) exige de cocher un **consentement
  explicite** (RGPD art. 9) ; sans consentement, l'enregistrement est refusé. Tout octroi ou
  **retrait de consentement** est tracé dans le journal d'audit (historique des consentements).
- Chaque licencié peut, depuis **« Mon compte »** :
  - **télécharger l'ensemble de ses données** (droit à la portabilité, export JSON : profil,
    présences, convocations, inscriptions, raquettes, demandes de cordage, adhésions et
    paiements) ;
  - **demander la suppression de son compte** (droit à l'effacement). La demande est signalée au
    bureau (badge dans la liste des licenciés), qui la traite via **« Forcer la suppression »**.
- Un responsable légal peut **télécharger les données de chacun de ses enfants** depuis « Ma
  famille ».
- **Anonymisation** (distincte de la suppression) : le bureau peut anonymiser un compte
  **désactivé** — son identité et ses données personnelles sont effacées, mais les données
  comptables liées (adhésions, paiements) sont conservées pour les obligations légales. Une
  commande planifiée (`app:rgpd:purger-comptes-inactifs`, mensuelle) anonymise automatiquement
  les comptes désactivés depuis plus de **3 ans** (durée de conservation).
- Toute consultation ou modification des données de santé, changement de responsable légal,
  suppression/anonymisation de compte est tracée dans le **journal d'audit** (menu Bureau →
  Journal d'audit).

## Journal d'audit

Trace les actions sensibles — paiement ajouté/supprimé, consultation ou modification des
informations de santé, changement de responsable légal, suppression de compte (simple ou forcée),
changement de rôle, correction de stock (inventaire), annulation de créneau, modification
d'adhésion.

Chaque entrée indique l'auteur, la date, l'objet concerné, et l'ancienne/nouvelle valeur quand
c'est pertinent — **jamais le contenu des données de santé elles-mêmes**, pour ne pas dupliquer
une donnée sensible dans le journal. Filtrable par type d'action et par auteur.
