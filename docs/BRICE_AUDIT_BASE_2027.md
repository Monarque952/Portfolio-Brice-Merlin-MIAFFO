# Audit de référence

## Périmètre et limites

Analyse du code main, du CV fourni et des retours transmis. La passe précédente a observé dans le navigateur l’accueil, le parcours, les expertises, les formations, le Journal, le contact et une fiche bilingue. Le rechargement lors de la présente passe a échoué avec une erreur HTTP2 et une restriction navigateur. Refaire les contrôles sur la version déployée avant mise en œuvre. Aucun test automatique n’a été exécuté pendant cet audit documentaire.

## Constats et interventions

| Surface | Observation | Intervention |
|---|---|---|
| Accueil | Message finance et domaines d’expertise, portrait jaune sur fond vert profond | Préserver le design et rendre visibles les modalités et catégories |
| Parcours | Chronologie condensée en quatre groupes dans catalogue-fr.json, diplômes en texte statique | Structurer les fonctions et les études séparément depuis le CV |
| Expertises | Quatre domaines dans les données et le template | Organiser l’accès par cible et prestation |
| Formations | Douze programmes attribués dans les données, sélection et fiches observées en ligne | Garder le catalogue et relier les offres |
| Journal | Entretien et formations observés dans le parcours public | Donner priorité aux publications du CMS et isoler la presse |
| Contact | Sujet générique, texte mailto observé en ligne, API SMTP dans le dépôt | Vérifier le déploiement et qualifier les demandes |
| Langues | Des libellés français subsistaient sur l’accueil anglais observé | Auditer tous les textes, attributs accessibles et métadonnées |
| Administration | Strapi et portail éditorial présents dans le code | Préserver les droits, traductions et publication indépendante |

## Risques techniques à vérifier

- `src/App.tsx` intercepte les liens internes. Le rendu serveur des publications peut diverger du template client. Vérifier les parcours réels avant correction.
- `server/index.mjs` gère le rendu des publications et les routes statiques. Le code lu ne présente pas de route dédiée aux fiches de formation observées en production. Identifier la version déployée.
- Le formulaire serveur limite le débit en mémoire locale. Évaluer la configuration du proxy et le nombre d’instances avant production.
- Les variables SMTP sont côté serveur. Un succès SMTP indique l’acceptation par le serveur de messagerie, pas une garantie de réception en boîte finale.
- Le rapport QA du dépôt décrit des tests locaux antérieurs et des alertes transitives CMS. Revalider les résultats et les alertes au moment de la livraison.

## Critères d’acceptation

1. Les trois catégories et les deux modalités sont compréhensibles dès l’accueil et dans Mes offres.
2. Les responsabilités et diplômes affichés sont sourcés et relus. Les incertitudes restent hors publication.
3. Le Journal publie une étude ou un article de test dans chaque langue sans rebuild et sans exposer les brouillons.
4. Les routes historiques, les liens directs, la langue et les métadonnées sont vérifiés.
5. Le formulaire indique un état fidèle au résultat SMTP et conserve une alternative explicite en cas d’échec.
6. Le design V2 et le portrait restent cohérents sur mobile et desktop, en clair et sombre.
7. Une prévisualisation est disponible pour validation avant déploiement.

## Complément reçu — Anecdotes marquantes

Nouvelle demande de Brice pour la partie professionnelle de Mon parcours. Prévoir deux ou trois récits positifs et deux ou trois récits difficiles, à fournir et valider par Brice. La section n’est pas encore présente dans les templates examinés. Voir le positionnement et le complément au lot 2 du plan. L’acceptation exige un rendu bilingue, la confidentialité des brouillons et l’absence de récits inventés.
