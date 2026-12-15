# Gabari
# Mise en page Moodle

**Gabarits HTML pour Moodle**

Application web qui produit, sans écrire une ligne de HTML, des blocs pédagogiques soignés, accessibles et prêts à coller dans un cours Moodle : calendrier des séances, modalités d’évaluation, grille d’évaluation, foire aux questions, glossaire, et plus encore.

L’application tient dans un seul fichier HTML. Elle ne nécessite ni installation, ni serveur, ni compte.

![Accueil de l’application](docs/apercu-accueil.png)

---

## Sommaire

- [Fonctionnalités](#fonctionnalités)
- [Démarrage rapide](#démarrage-rapide)
- [Intégrer un bloc dans Moodle](#intégrer-un-bloc-dans-moodle)
- [Les 15 outils](#les-15-outils)
- [Bonnes pratiques appliquées](#bonnes-pratiques-appliquées)
- [Données et confidentialité](#données-et-confidentialité)
- [Compatibilité](#compatibilité)
- [Structure du dépôt](#structure-du-dépôt)
- [Crédits](#crédits)
- [Contact](#contact)

---

## Fonctionnalités

- **15 outils** regroupés en quatre familles : structure du cours, évaluation, accompagnement, ressources et contenus.
- **5 modèles visuels par outil** : Classique, Institutionnel, Épuré, Bandeaux et Compact. Les couleurs restent personnalisables dans chaque modèle.
- **Aperçu en direct** à chaque frappe, en format ordinateur, tablette ou téléphone, avec une simulation de page de cours Moodle.
- **Contrôle qualité** avant chaque copie : score sur 100 et liste des points à revoir (liens, contraste, textes de remplacement, fichiers en brouillon, taille du bloc).
- **Charte du cours** : couleurs, arrondi et modèle visuel définis une seule fois, puis appliqués à un outil ou aux 15 d’un coup.
- **Données liées entre outils** : une évaluation saisie une fois alimente les consignes de travail et le calendrier.
- **Outils de calendrier** : décalage de toutes les dates pour une nouvelle session, import d’un tableau copié depuis Word ou Excel, ajout automatique des remises d’évaluation.
- **Bibliothèque de blocs** : enregistrer un bloc nommé, le retrouver et le réutiliser d’une session à l’autre.
- **Projets** : sauvegarde de versions nommées, export et import au format JSON.
- **Blocs en français ou en anglais** pour les libellés fixes (« À faire », en-têtes de tableaux, mentions d’accessibilité).
- **Balises d’utilisation de l’IA générative** : cadre de l’Université de Sherbrooke par défaut, cadre personnalisé ou aucune balise.
- **Mode sombre**, choix de la couleur de l’interface, recherche d’outils (Ctrl+K) et annulation de chaque action (Ctrl+Z).

---

## Démarrage rapide

### Utilisation locale

1. Télécharger le fichier `Mise-en-page-Moodle-v2.0.html`.
2. L’ouvrir dans un navigateur récent (Chrome, Edge, Firefox ou Safari).
3. Choisir un outil dans le menu de gauche et remplir les champs.

Une connexion Internet est recommandée : l’application charge ses polices et les icônes Font Awesome depuis Internet. Hors ligne, elle fonctionne, mais avec des polices de remplacement et sans icônes dans l’aperçu.

### Publication avec GitHub Pages

1. Dans le dépôt, ouvrir **Settings**, puis **Pages**.
2. Sous **Source**, choisir la branche `main` et le dossier racine, puis enregistrer.
3. Renommer le fichier `Mise-en-page-Moodle-v2.0.html` en `index.html` pour qu’il s’ouvre à l’adresse du site.

L’application est alors accessible à l’adresse `https://<nom-utilisateur>.github.io/<nom-du-depot>/`.

---

## Intégrer un bloc dans Moodle

1. Dans l’outil, cliquer sur **Copier**.
2. Dans le cours Moodle, activer le mode édition, puis ajouter ou modifier une **Zone de texte et média** ou une **Page**.
3. Dans la barre d’outils de l’éditeur, cliquer sur le bouton **Code source** `</>`. Coller dans la zone de texte normale ne fonctionne pas.
4. Coller avec Ctrl+V, refermer la fenêtre de code source, puis enregistrer.

Les images doivent d’abord être déposées dans Moodle. Leur adresse doit commencer par `pluginfile.php` : une adresse `draftfile.php` reste invisible pour les personnes étudiantes.

L’option **Accordéon Generico** de la ligne du temps nécessite que le filtre Generico soit activé sur la plateforme Moodle.

---

## Les 15 outils

| Famille | Outil | Usage |
|---|---|---|
| Structure du cours | Bannière de section | En-tête de section : numéro, titre, durée, période |
| | Aperçu du module | Durée, modalité, objectifs et thèmes |
| | Contexte et objectifs | Objectifs, contenus et activités théoriques et pratiques |
| | Ligne du temps | Calendrier des séances, regroupées par module |
| | Démarche en étapes | Parcours numéroté avec durées et livrables |
| Évaluation | Modalités d’évaluation | Cartes d’évaluation, pondérations et boîtes de dépôt |
| | Consignes de travail | Contexte, livrable, critères, remise et balise IA |
| | Grille d’évaluation | Critères, niveaux de performance et pondérations |
| Accompagnement | Présentation du cours | Équipe enseignante et engagements |
| | Disponibilités | Plages de rencontre, contact et rendez-vous |
| | Foire aux questions | Questions et réponses dépliables, par thème |
| Ressources et contenus | Ressources | Lectures, vidéos et outils, obligatoires ou complémentaires |
| | Glossaire | Termes, définitions, exemples et sources |
| | Liste de lecture | Lecteur vidéo avec liste cliquable |
| | Bloc d’encadré | Encadré coloré pour une consigne, une alerte ou un rappel |

---

## Bonnes pratiques appliquées

### Accessibilité des blocs

- Langue déclarée (`lang`) pour une lecture correcte par les lecteurs d’écran.
- Contraste du texte vérifié selon le seuil AA des WCAG 2.2 (4,5:1).
- Texte de remplacement exigé pour chaque image ; icônes décoratives masquées aux lecteurs d’écran.
- Liens qui s’ouvrent dans un nouvel onglet annoncés comme tels.
- Tableaux avec en-têtes de lignes et de colonnes ; contenus dépliables accessibles au clavier.
- Information jamais transmise par la couleur seule : chaque pastille porte un libellé.

### Lisibilité des blocs

- Taille de texte minimale de 0,8 em, soit environ 12 px dans Moodle.
- Hiérarchie des titres continue, à partir du niveau 3, sous le titre de section Moodle.
- Interligne d’au moins 1,5 pour le texte courant.
- Mises en page qui se réorganisent sur téléphone et tablette.

### Compatibilité avec Moodle

- Styles intégrés à chaque élément, conservés par l’éditeur de Moodle.
- Aucun script dans les blocs produits.
- Contrôle des fichiers en brouillon (`draftfile.php`).
- Alerte au-delà de 60 ko, taille à partir de laquelle une zone de texte et média peut être tronquée.

### Ergonomie de l’application

- Annulation proposée après chaque suppression ou remplacement, plutôt qu’une confirmation préalable.
- Confirmation demandée seulement pour les actions irréversibles.
- Enregistrement automatique signalé en permanence.
- Validation des liens et des courriels pendant la saisie.
- Navigation complète au clavier, recherche d’outils (Ctrl+K) et lien d’évitement vers le contenu principal.

Références : Règles pour l’accessibilité des contenus Web (WCAG) 2.2, niveau AA ; heuristiques d’utilisabilité de Jakob Nielsen.

---

## Données et confidentialité

- Aucune donnée n’est envoyée à un serveur. Tout le travail reste dans le navigateur de la personne qui utilise l’application (stockage local).
- Le contenu est conservé automatiquement d’une visite à l’autre, dans le même navigateur et sur le même ordinateur.
- Pour changer d’ordinateur ou garder une copie de sûreté, utiliser **Exporter** (fichier JSON), puis **Importer** sur l’autre poste.
- Vider les données du navigateur efface le travail non exporté.

---

## Compatibilité

| Navigateur | Version minimale conseillée |
|---|---|
| Chrome, Edge | 111 |
| Firefox | 113 |
| Safari | 16.2 |

Les blocs produits sont conçus pour Moodle 4.x (thème Boost et thèmes dérivés).

---

## Structure du dépôt

```
.
├── Mise-en-page-Moodle-v2.0.html   Application complète (un seul fichier)
├── README.md                       Ce document
└── docs/
    └── *.png                       Captures d’écran
```

---

## Crédits

- Cadre des balises d’utilisation des IAg : Service de soutien à la formation, Université de Sherbrooke.
- Icônes de l’interface : [Lucide](https://lucide.dev) (licence ISC).
- Icônes des blocs : [Font Awesome 4.7](https://fontawesome.com/v4/) (licence SIL OFL 1.1 pour la police, MIT pour le code).
- Interface construite avec [React](https://react.dev) et [Tailwind CSS](https://tailwindcss.com).

Moodle est une marque déposée de Moodle Pty Ltd. Ce projet est indépendant et n’est ni affilié à Moodle ni approuvé par Moodle.

---

## Licence

À préciser.

---

## Contact

Questions, suggestions ou signalement d’un problème : [alexandra.lez@usherbrooke.ca](mailto:alexandra.lez@usherbrooke.ca)

Les signalements peuvent aussi être déposés dans l’onglet **Issues** du dépôt.
