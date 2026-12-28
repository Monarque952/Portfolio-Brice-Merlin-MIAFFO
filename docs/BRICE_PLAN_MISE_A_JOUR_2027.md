# Plan de mise à jour du portfolio

Lire d’abord [le positionnement](BRICE_POSITIONNEMENT_2027.md). Ce plan concerne le dépôt du portfolio uniquement. Ne pas modifier MYM-ADVISOR ni déployer automatiquement.

## Base et méthode

Le dépôt a été renommé sous `Monarque952/Portfolio-Brice-Merlin-MIAFFO`. La PR 1 est fusionnée. Base observée lors de la rédaction : `main` au commit 9308193c9c4948efa4ebfc5b18d9ba43a9c3266a. Vérifier de nouveau les références avant exécution. La branche documentaire actuelle ne contient pas encore les changements applicatifs.

1. Lire AGENTS.md et les documents liés. Examiner git status, branches et origin sans écraser le travail existant. Créer une branche d’implémentation depuis la base validée.
2. Identifier le SHA réellement déployé et le mécanisme d’hébergement. Les fiches de formation dédiées observées en ligne et le code React de détail en dialogue sur main ne concordent pas. Le formulaire en ligne annonçait l’ouverture d’une application mail alors que le serveur du dépôt prévoit SMTP. Relever les différences et préserver les URL publiques avant toute modification.
3. Capturer la référence visuelle locale en FR/EN, clair/sombre et mobile/desktop. Préserver portrait, palette vert profond et jaune du portrait, typographie et rythme V2. Les ajustements doivent rester ciblés dans les styles existants ou enhancements.css.
4. Écrire les tests de contenu et de routes avant les changements. Implémenter par lots avec commits lisibles, vérifier chaque lot et pousser sur la branche dédiée.

## Lot 1 — Modèle éditorial et navigation

- Ajouter un modèle bilingue de catégories de clientèle et de modalités dans `src/content/`. Éviter de dupliquer les descriptions entre accueil et offres. Chaque entrée porte un identifiant stable, son audience, son type de service et ses appels à l’action.
- Mettre à jour `src/content/i18n.ts`, les dictionnaires et les templates header, mobile-nav, footer. Ajouter Mes offres et conserver Journal. Prévoir /fr/offres/ et /en/offers/ ainsi que les pages de clientèle, avec correspondance explicite entre langues.
- Préserver /fr/expertises/, /fr/formations/ et leurs équivalents EN. Garder les pages utiles comme ressources ou rediriger en 301 seulement vers un équivalent pertinent. Inventorier les fiches de formation réellement déployées et leurs liens entrants.
- Adapter `src/App.tsx`, le routeur et `server/index.mjs` ensemble. Les accès directs, rechargements et navigations internes doivent produire le même contenu. Mettre à jour le prérendu et les métadonnées.

## Lot 2 — Pages et contenus

- `src/templates/home.html` et textes FR/EN : conserver la composition V2 et le portrait, remplacer le discours générique par les deux modalités, les trois catégories et un accès direct aux offres. Vérifier les chiffres et citations avant de les conserver.
- `src/templates/expertises.html` ou nouveaux templates : créer une page d’ensemble et des pages par catégorie. Pour chacune, afficher besoins, accompagnement, formation et demande de contact. Détailler le crédit bancaire selon le document de positionnement. Garder les programmes attribués à Brice dans le catalogue existant.
- `src/templates/parcours.html` et `catalogue-*.json` : remplacer les regroupements génériques par une chronologie de fonctions et des responsabilités. Créer des structures distinctes pour études, formation continue et expérience. Ne publier les diplômes ambigus qu’après validation.
- `src/templates/formations.html` : garder la recherche et les programmes existants comme catalogue secondaire accessible depuis les offres. Vérifier filtres, durées et audience. Associer les programmes aux cibles seulement lorsque le contenu le justifie.

## Lot 3 — Journal et CMS

- Conserver Strapi, PostgreSQL, le portail éditorial et les brouillons. Mettre les publications au premier plan. L’entretien de presse est une référence externe à attribuer, pas un article rédigé par Brice. Retirer la répétition du catalogue de formations dans le corps du Journal.
- Vérifier l’interception des liens dans App.tsx. Les pages rendues par `server/editorial-pages.mjs` et `server/publications.mjs` doivent rester accessibles depuis le menu et en accès direct. Éviter le retour au template statique lorsque le CMS est disponible.
- Valider les listes, détails, sources, PDF, traduction, recherche, pagination, états vides et panne CMS. Aucun brouillon public. Les publications doivent apparaître sans rebuild.
- Conserver canonical, hreflang des seules traductions publiées, sitemap, RSS et données structurées. Vérifier les médias publics et privés.

## Lot 4 — Contact

- Ajouter au formulaire la catégorie du demandeur, le type de prestation, et un message libre. Valeurs stables indépendantes de la langue, libellés traduits. Préremplir depuis les appels à l’action et permettre une demande autre.
- Pour les cabinets de formation, proposer le sujet partenariat. Pour les banques et entreprises, distinguer formation et accompagnement. Ne pas demander de données financières confidentielles dans le formulaire.
- Adapter `server/index.mjs` et `server/mail.mjs` à la validation côté serveur, au routage et aux limites existantes. Aucun secret SMTP dans le frontend. Vérifier l’adresse de réception et la cohérence du fallback. Confirmer l’envoi uniquement après acceptation SMTP par le serveur. Conserver la configuration Hostinger et tester avec Mailpit localement.

## Lot 5 — Qualité et livraison

- Exécuter npm ci, npm test, npm run build et la compilation CMS selon le README. Exécuter les scénarios éditoriaux et SMTP locaux avec environnement de test isolé. Consigner les commandes et résultats réels.
- Vérifier FR/EN, navigation directe et interne, retour navigateur, langues sur les fiches, clavier, focus, contrastes, portrait et thèmes à plusieurs largeurs. Tester recherche, erreurs formulaire et CMS indisponible.
- Vérifier SEO et redirections, hreflang, sitemap et absence de contenu privé. Contrôler les dépendances et les alertes de sécurité avant mise en ligne.
- Fournir une prévisualisation à Brice pour validation éditoriale. Objectif proposé première ou deuxième semaine de janvier 2027, sous réserve des validations et de la disponibilité du déploiement. Préparer sauvegarde, rollback et contrôle après livraison.
- Ouvrir une PR de revue avec résultats et points en attente. Aucune fusion ou modification de production automatique dans cette mission documentaire.

## Complément au lot 2 — Anecdotes marquantes

- Ajouter une section « Anecdotes marquantes » dans Mon parcours, après la chronologie professionnelle. Prévoir deux groupes, expériences positives et expériences difficiles, avec deux ou trois récits par groupe lorsque Brice les aura fournis.
- Pour chaque récit prévoir un identifiant stable, un titre, une période facultative, le contexte, le récit et l’enseignement si Brice souhaite le formuler. Ne pas inventer de dates ni de noms. Afficher uniquement les récits validés et publiés. Masquer la section lorsqu’aucun récit n’est disponible.
- Recommandation technique à évaluer selon le portail existant : une collection Strapi dédiée aux anecdotes avec statut brouillon/publication, catégorie et champs localisés. Réutiliser les règles de sécurité, le portail et les composants de lecture existants lorsque possible. Éviter de publier ces récits automatiquement dans le Journal. Si une première livraison statique est retenue pour respecter le calendrier, isoler les données bilingues dans un fichier dédié et documenter la migration vers le CMS.
- Faire relire chaque récit par Brice, particulièrement les événements difficiles. Anonymiser les tiers si nécessaire, vérifier les autorisations et ne jamais exposer les brouillons.
- Tester l’ordre, les catégories, le rendu sans récit, le texte long, les deux langues, le mobile et les droits de publication. Les données fictives de test restent locales.
