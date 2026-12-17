# Calendriers events KPC 2027 : référence projet

*Mis à jour le 17 décembre 2026, Christel Carbonnel, KPC Group Marketing*

> Fonctionnement cible à partir de la bascule vers 2027. Jusque-là, le calendrier 2026 tourne selon la version d'octobre 2026, consultable dans l'historique du dépôt.

## 1. Objectif et liens

Deux calendriers des events KPC 2027, mis à jour chaque lundi depuis Notion :

- **Calendrier externe** : events business et KDD, pour les sales. Lien épinglé dans la conversation Teams « Sales & Marketing ».
- **Calendrier interne** : events internes, pour tous les collaborateurs. Lien dans l'intranet.
- **Archive 2026** : calendrier des events business 2026, figé et consultable. Il n'est plus mis à jour.

Hébergement : la maquette est sur GitHub Pages (dépôt public). Elle sera ensuite migrée sur Kaiyan, avec connexion KPC obligatoire. Après la migration, les liens seront mis à jour dans Teams et dans l'intranet.

| Élément | Lien |
|---|---|
| Calendrier externe | https://christelkpc.github.io/kpceventcalendar/externe.html (l'adresse racine y renvoie) |
| Calendrier interne | https://christelkpc.github.io/kpceventcalendar/interne.html |
| Archive 2026 | https://christelkpc.github.io/kpceventcalendar/archive-2026.html |
| Dépôt GitHub | https://github.com/ChristelKPC/kpceventcalendar |
| Base Notion projets | Projets 🌸 (Bases marketing 2027) |
| Base Notion éditeurs | Éditeurs 🌸 (Bases marketing 2027) |
| Projet Notion | Calendriers events 2027 🌸 (Projets 🌸) |

## 2. Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `index.html` | Renvoie vers `externe.html`. Il garde valable le lien épinglé chez les sales. |
| `externe.html` | Le calendrier externe. Il lit `data-externe.json`. |
| `interne.html` | Le calendrier interne. Il lit `data-interne.json`. |
| `archive-2026.html` | Le calendrier 2026 figé. Il lit `archive/data-2026.json`. |
| `data-externe.json`, `data-interne.json` | Les données des deux calendriers. Générées chaque lundi, à ne pas modifier à la main. |
| `archive/data-2026.json` | Les events business du 1er janvier au 31 décembre 2026. Figé, il n'est plus jamais régénéré. |
| `scripts/update.mjs` | Le script : lecture de Notion, règles, récap sales, alerte personnelle. |
| `.github/workflows/calendrier.yml` | La planification du lundi et le lancement manuel. |
| `state/` | La mémoire du dernier récap sales et de la dernière alerte. À ne pas modifier. |
| `KPC_Event_Calendar_Project_Reference.md` | Ce fichier. |

## 3. Source Notion 2027

Les calendriers ne lisent que la base **Projets 🌸**. La base Projets v26 et la base Partenaires ne sont plus lues : les données 2026 sont figées dans l'archive.

| Base | Ce que le script y lit |
|---|---|
| Projets 🌸 | Les events : nom, statut, date, catégorie budget, format, bureau, éditeurs, code SF |
| Éditeurs 🌸 | Le nom des éditeurs liés à un event |

**Catégorie budget → calendrier**

| Catégorie | Calendrier | Pastille |
|---|---|---|
| Events business | Externe | aucune |
| KDD | Externe | KDD |
| Events internes | Interne | aucune |

Toutes les autres catégories sont ignorées. Le script repère chaque catégorie par son identifiant Notion, pas par son nom :

- renommer une catégorie ne casse rien ;
- une nouvelle catégorie d'event doit être ajoutée dans le script (bloc `CONFIG`).

Un projet a une seule catégorie budget. S'il en a plusieurs, il n'apparaît dans aucun calendrier et une alerte personnelle le signale. La limitation de la relation à une seule catégorie dans Notion est à arbitrer avec Seb (Retours skills 🌸, 17/12/2026).

**Connexion Notion** « Calendrier events GitHub » : en lecture seule, partagée sur Projets 🌸 et Éditeurs 🌸 (fait le 17/12/2026). Elle n'a pas besoin d'accéder à la base Catégories budget 🌸.

Identifiants techniques, à ne pas modifier :

- Projets 🌸 : data source `41d81c5b-b542-81cb-af5d-000b7445e2ef` ;
- catégorie Events business : `41d81c5bb54281329a0af0e514531ee9` ;
- catégorie KDD : `41d81c5bb54281289e15c2e618e1c9a2` ;
- catégorie Events internes : `41d81c5bb542815582c2d70061d58132`.

## 4. Règles communes aux deux calendriers

**Période** : du 1er janvier au 31 décembre 2027. Un projet daté hors de 2027 n'apparaît pas.

**Inclus** : statut Validé, Actif ou Terminé.

**Exclus** :

- statuts À valider, Non retenu, Annulé ;
- nom contenant « Template » ;
- projet sans date (signalé dans l'alerte) ;
- projet avec plusieurs catégories budget (signalé dans l'alerte).

**Date** : champ `Date`, le jour de l'event. Pour un event sur plusieurs jours, c'est le premier jour. Seul le début de la date est lu.

**Nom** : affiché tel que saisi dans Notion, sans la 🌸 qui est retirée automatiquement. Une faute dans Notion se retrouve dans le calendrier.

**Date à confirmer** : badge ⚠ si le nom contient `date à confirmer`, `date à définir`, `date à identifier`, `date à voir`, `idée à voir`, `à arbitrer` ou `??`. Les majuscules et les accents ne comptent pas.

**Statut affiché** :

- date à venir → **Actif** ;
- date passée → **Terminé**, carte grisée ;
- exception : un event « à confirmer » reste **Actif** avec ⚠, même si sa date est passée, et ne compte pas comme réalisé.

**Jauge** : « X / Y événements réalisés en 2027 ».

**Mois** : les 12 mois de 2027. La vue par défaut commence au mois en cours. Les mois passés restent accessibles par le filtre.

## 5. Calendrier externe

**Public** : les sales. Lien épinglé dans la conversation Teams « Sales & Marketing ».

**Contenu** : projets des catégories budget Events business et KDD.

**Sur chaque carte** : date avec le jour de la semaine, nom, pastilles, éditeurs, bureau, code SF, statut.

**Pastilles**

- **KDD** : projet de la catégorie KDD.
- **Format** : la valeur Notion telle quelle (Salon, Event présentiel, Webinaire ou Podcast). Sans format, aucune pastille, et le projet est signalé dans l'alerte.
- **Podcast** : affiché pour que les sales puissent relayer la diffusion. Il n'est pas compté dans la jauge.

**Éditeurs** : nom lu dans Éditeurs 🌸, plusieurs possibles. « KPC » signifie qu'il n'y a pas d'éditeur partenaire : il est masqué partout. Un éditeur que le script n'arrive pas à lire s'affiche « ? » et il est signalé dans l'alerte.

**Bureau** : tous les bureaux du projet, National compris.

**Code SF** : espaces retirés, « Sans objet » traité comme vide. Il est affiché « Code SF : … », et rien n'est affiché s'il est vide. Pas d'alerte : le contrôle passe par la vue Notion « Contrôle : events externes et KDD sans Code SF ».

**Filtres** : mois, éditeur, format, bureau, statut. Il y a aussi un bouton « À confirmer » et un bouton « Aujourd'hui ».

## 6. Calendrier interne

**Public** : tous les collaborateurs. Lien dans l'intranet. Pas de récap Teams.

**Contenu** : projets de la catégorie budget Events internes.

**Sur chaque carte** : date avec le jour de la semaine, nom, bureau, statut. Pas d'éditeur, pas de format, pas de code SF.

**Bureau** : tous les bureaux du projet, National compris. Un event interne sans bureau reste affiché, mais il est signalé dans l'alerte.

**Filtres** : mois, bureau, statut, et les boutons « À confirmer » et « Aujourd'hui ».

**Jauge** : même règle que le calendrier externe, « X / Y événements réalisés en 2027 ».

## 7. Fonctionnement automatique

**Chaque lundi**, vers 6h30 en hiver et 7h30 en été, avec un second passage de secours environ 2h30 plus tard :

- le script lit Projets 🌸 ;
- il met à jour `data-externe.json` et `data-interne.json`, et les deux calendriers en ligne suivent.

GitHub peut retarder une tâche planifiée de quelques dizaines de minutes. Un message n'est jamais envoyé deux fois le même jour.

**Récap sales, les 1er et 3e lundis du mois**, dans la conversation Teams « Sales & Marketing ». Il ne porte que sur le calendrier externe.

1. Titre : « Calendrier events KPC, mise à jour du [date] ».
2. Nouveautés depuis le dernier envoi : nouvel event, date modifiée, date confirmée, event annulé ou retiré. Cette partie est masquée s'il n'y a rien de nouveau.
3. À venir sur 2 mois glissants, groupés par mois, avec les pastilles KDD et Podcast.
4. Rappel sur les codes Salesforce et bouton « Voir le calendrier », qui ouvre `externe.html`.

Le premier récap après la bascule ne contient que la partie « À venir ». Il n'y a pas encore d'envoi 2027 auquel comparer.

**Pas de récap pour le calendrier interne** : le lien est dans l'intranet.

**Alerte personnelle, chaque lundi si besoin**, dans la conversation Teams « Flux de travail ». Chaque ligne indique le calendrier concerné et renvoie vers le projet Notion :

- date dépassée, toujours « à confirmer » ;
- projet sans date, donc absent du calendrier ;
- projet avec plusieurs catégories budget, donc absent des calendriers ;
- event externe ou KDD sans format ;
- event interne sans bureau ;
- éditeur illisible.

**En cas d'échec** (clé Notion expirée, base non partagée…) : un message d'erreur arrive dans « Flux de travail ».

Seule action à faire : tenir Notion à jour.

## 8. Secrets et connexions

Les valeurs ne sont jamais écrites dans un document ni dans une conversation. Elles sont stockées uniquement dans GitHub, menu Settings → Secrets and variables → Actions.

| Secret GitHub | Contenu | Où le récupérer |
|---|---|---|
| `NOTION_TOKEN` | Clé de la connexion Notion « Calendrier events GitHub » | Notion → Paramètres → Développeur → Connexions |
| `TEAMS_WEBHOOK_URL` | Adresse du flux Teams vers « Sales & Marketing » | Teams → app Workflows → flux du récap → Copier le lien du webhook |
| `TEAMS_ALERT_WEBHOOK_URL` | Adresse du flux « Alertes calendrier events » | Teams → app Workflows → « Alertes calendrier events » → Copier le lien du webhook |

Il n'y a pas de secret propre au calendrier interne : il n'envoie aucun récap.

**Connexion Notion « Calendrier events GitHub »** : lecture seule, aucune information sur les utilisateurs. Elle est partagée sur deux bases seulement, Projets 🌸 et Éditeurs 🌸. Après la bascule, on la retire de Projets v26 et de Partenaires, qui ne sont plus lues.

**Flux Teams**

- Récap sales → conversation « Sales & Marketing ».
- « Alertes calendrier events » → conversation privée « Flux de travail ».

## 9. Actions manuelles

**Tester ou envoyer à la demande**

GitHub → Actions → « Calendrier events, mise à jour et récap » → Run workflow, puis choisir le mode :

- `test` : met à jour les deux calendriers et envoie l'aperçu du récap, et l'alerte s'il y a lieu, seulement dans « Flux de travail ». Rien n'est posté aux sales.
- `envoi-sales` : poste le récap aux sales tout de suite.
- `envoi-alerte` : poste l'alerte tout de suite, si quelque chose est à signaler.

**Bascule vers 2027 (une seule fois)**

1. Les events 2027 sont saisis dans Projets 🌸, et les projets à cheval sur 2026 et 2027 sont scindés.
2. Les trois projets « TEST calendrier » passent en Annulé.
3. L'archive 2026 est figée : `archive-2026.html` ne contient que les events du 1er janvier au 31 décembre 2026.
4. `index.html` renvoie vers `externe.html`. L'ancien script est retiré. La mémoire du récap est remise à zéro.
5. Un passage en mode `test` pour vérifier les deux calendriers, puis une vérification en ligne.
6. La connexion Notion est retirée de Projets v26 et de Partenaires.
7. Le lien du calendrier interne est ajouté dans l'intranet. L'onglet des sales ne change pas.

**Migration sur Kaiyan**

- Les pages, le script et les secrets sont repris sur Kaiyan, avec connexion KPC obligatoire.
- Les liens sont mis à jour dans l'onglet Teams des sales et dans l'intranet.
- Le dépôt GitHub public est ensuite rendu privé ou supprimé. Son historique contient les données publiées jusque-là.

**Passage à 2028**

En fin d'année, l'archive 2027 est figée comme l'archive 2026, puis l'année est changée dans le bloc `CONFIG` du script.

**Remplacer une clé ou un webhook**

- Webhook : supprimer le flux dans Teams, le recréer, puis mettre à jour le secret GitHub correspondant.
- Clé Notion : la régénérer dans la connexion, puis mettre à jour `NOTION_TOKEN`.

**Alerte d'échec reçue**

Lire le message, puis GitHub → Actions → dernière exécution en rouge → étape en erreur. Causes fréquentes : base non partagée avec la connexion, clé révoquée, secret manquant.

**Modifier un fichier du dépôt**

Ouvrir le dossier concerné → Add file → Upload files → déposer le fichier, qui remplace l'ancien du même nom → Commit changes.

**Confidentialité, en attendant Kaiyan**

- Les calendriers ne sont pas indexés par les moteurs de recherche (balise `noindex`), mais restent accessibles à toute personne qui a le lien.
- Les journaux GitHub n'affichent que des chiffres, jamais de noms d'events.

**Si le site affiche une erreur 404**

Settings → Pages → vérifier que la branche `main` est sélectionnée → Save.

## 10. Historique des versions

| Date | Changements |
|---|---|
| Juin 2026 | Création du calendrier, synchronisation Notion, codes SF depuis la propriété dédiée. |
| Juin 2026 | Ajout de Semarchy, Oracle Rex Compass, Salon Data Nantes, Pigment Catalyst, SUG Lyon. |
| Octobre 2026 | Automatisation complète : mise à jour hebdomadaire depuis Notion, récap Teams aux sales les 1er et 3e lundis, alerte personnelle. Éditeurs lus dans Notion, KPC masqué. Statut selon la date, badge ⚠, calendrier sur deux années. Page non indexée, journaux sans noms d'events. |
| Décembre 2026 | Refonte 2027 : source Projets 🌸, tri par catégorie budget, deux calendriers (externe pour les sales, interne pour les collaborateurs), période 2027, archive 2026 figée. Pastilles KDD et Podcast, filtre par bureau, 🌸 retirée des noms, marqueur « à arbitrer ». Nouvelles alertes : sans format, sans bureau, plusieurs catégories. |
