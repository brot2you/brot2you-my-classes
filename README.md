# BROT2YOU — site de classe

Site pour les élèves (collège) : classes, catégories (onglets), dossiers, articles, fichiers (PDF, Word, PowerPoint, Excel, images, audio, vidéo), liens, iframes, archives, recherche. Même DA que *Be the Mini Me*.

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | Le site entier (affichage élèves + mode prof) |
| `content.json` | **Tout le contenu** (classes, onglets, éléments). C'est ce fichier que « Publier » met à jour |
| `icons/` | Bibliothèque de stickers BROT2YOU (rubriques, documents, UK & monde, Mr Brot, interface) + `banner.webp` |
| `docs/` | Créé automatiquement : les fichiers que tu déposes |

## 1. Mise en ligne (une fois, ~5 min)

1. Sur GitHub, crée un dépôt **public** (ex. `classes`) dans le compte `brot2you`.
2. Dépose `index.html`, `content.json` et le dossier `icons/` (bouton *Add file → Upload files*, glisse le dossier entier).
3. *Settings → Pages → Branch : main / (root) → Save*.
4. Le site est en ligne sur `https://brot2you.github.io/classes/` (1 à 2 min).

## 2. Dépôt privé pour les archives (une fois)

Crée un 2e dépôt **Private** (ex. `classes-archives`), vide. Les archives n'iront jamais dans le dépôt public.

## 3. Connecter le mode prof (une fois par ordinateur)

1. GitHub → *Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token*.
   - *Repository access* : **Only select repositories** → `classes` **et** `classes-archives`
   - *Permissions → Repository → Contents* : **Read and write**
   - Expiration : jusqu'à la fin de l'année scolaire
2. Ouvre `https://brot2you.github.io/classes/?admin` → bouton ✏️ → ⚙️ Réglages → *Publication GitHub* : compte, dépôt, dépôt privé des archives, branche `main`, colle le jeton → **Tester la connexion**.

Le jeton est stocké **uniquement dans ton navigateur** (jamais dans le dépôt). Sur un ordinateur partagé : « Oublier le jeton » après usage.

## 4. Au quotidien

- **Activer le mode prof** (une fois par appareil, ensuite c'est mémorisé) : ajoute `#admin` à la fin de l'adresse, ou `?admin`, ou `Ctrl+Alt+E`, ou **5 clics rapides sur le pied de page** « BROT2YOU · 2026 » (pratique sur téléphone). Le bouton ✏️ apparaît en haut à droite : clique dessus pour afficher tous les outils. `?eleve` le masque à nouveau.
- **＋ Ajouter** : Dossier, Article, Fichier (glisser-déposer → envoyé dans `docs/`), Lien, Intégration (YouTube, Genially, Canva, Wordwall, LearningApps, Google Slides, tes applis BROT2YOU…).
- Sur chaque carte : ✏️ modifier · ⧉ dupliquer · 📦 archiver · 🗑️ supprimer.
- **Archives = privées.** 📦 Archiver retire l'élément (et tout le contenu d'un dossier) du site. À la publication, son entrée part dans `archive.json` du dépôt privé et ses fichiers `docs/` y sont **déplacés**. Le bouton 🔒 Archives n'existe qu'en mode prof ; ♻️ remet en ligne (le fichier revient dans le dépôt public).
- ⚙️ Réglages : titre, message d'accueil, **classes** (emoji, niveau, couleur, ordre), **catégories/onglets**.
- Les modifications sont en **brouillon** dans ton navigateur → **🚀 Publier** pour les mettre en ligne (visible après 1–2 min).
- 🔗 *Copier le lien* sur un document → lien direct à donner aux élèves (ENT, QR code).

## Messages

- Section **📢 Messages** sur l'accueil (tous les messages) et en haut de chaque classe (messages de la classe + « Toutes »).
- Mode prof → **＋ Nouveau message** : titre, texte, type (Info, Rappel, Important, Bravo !), classes visées, date, date de fin d'affichage (le message disparaît ensuite pour les élèves), épinglage, image.
- **Sens unique, pour protéger les élèves** : pas de compte, pas de réponse, pas de commentaire, aucune donnée envoyée. Le bouton « 👍 Lu » est mémorisé uniquement sur l'appareil de l'élève.
- Le site étant public : jamais de nom d'élève, de note ou d'info personnelle (le site avertit s'il repère une note sur 20).
- Pour que les élèves puissent te répondre : ⚙️ Réglages → lien « Écrire au prof » vers la messagerie ENT / Pronote.

## Password of the week

- Bandeau **🔑 Password of the week** sur l'accueil et en haut de chaque classe : le password en grand, 🔊 prononciation (voix anglaise du navigateur), exemple, traduction floutée à révéler d'un clic, et les anciens passwords à réécouter.
- Page « Tous les passwords » pour réviser (cartes avec 🔊 et traduction cachée).
- Mode prof → **＋ Nouveau password** : password, traduction, exemple, image, classes, semaine. La semaine proposée est automatiquement la suivante libre : tu peux **programmer toute une période à l'avance**. Un password apparaît le lundi de sa semaine.
- Les passwords programmés sont cachés sur le site mais présents dans `content.json` (public) : un élève très curieux pourrait les trouver.

## Icônes

- Chaque élément, classe et catégorie : clique sur son icône (éditeur ou ⚙️ Réglages) → choisis parmi 52 stickers (Rubriques, Documents, UK & monde, Mr Brot, Applis BROT2YOU, Interface), un emoji, ou « automatique ».
- ⚙️ Réglages → 🎨 Apparence : icônes automatiques en stickers ou en emojis, en-tête bannière illustrée ou logo animé, mascotte Mr Brot on/off, autre image de bannière.
- Ajouter tes propres stickers : dépose un `.webp` (fond transparent, ~192 px) dans `icons/<catégorie>/` et ajoute son nom dans `ICONSET` en haut du script de `index.html`.

## Écrire un article (éditeur visuel)

- Barre d'outils : style (titre, sous-titre, encadré), **police** (dont Atkinson Hyperlegible, très lisible pour les élèves DYS), taille, gras/italique/souligné/barré, **couleurs** et surlignage, alignement, listes, tableau, ligne.
- **😀 Sticker** : insère un des stickers Mr Brot (émotions, en classe…) ou une icône. Clique sur un sticker ou une image dans l'article pour choisir sa taille et sa position.
- **🖼️ Image**, **📎 Pièce jointe** (PDF, Word, PowerPoint… déposés dans `docs/`, ou lien Drive/ENT), **🧩 Iframe** (YouTube, Genially, Canva, Wordwall, applis BROT2YOU…), **🔗 Lien**.
- **Copier-coller depuis Word ou Pronote** : polices, tailles, couleurs, surlignages, listes, tableaux et liens sont conservés ; tout le code dangereux est retiré automatiquement. Une capture d'écran se colle directement (Ctrl+V). Les images insérées dans Word ne suivent pas toujours le collage : ajoute-les avec 🖼️. Les pièces jointes de Pronote nécessitent une connexion Pronote : redépose les fichiers avec 📎.
- Une police que l'élève n'a pas sur son appareil est remplacée par la plus proche (ex. Calibri → Carlito/Arial, Comic Sans → Comic Neue).

## Mémo mise en forme (messages)

`## Titre` · `### Sous-titre` · `**gras**` · `*italique*` · `==surligné==` · `- liste` · `1. liste` · `> encadré` · `[texte](https://…)` · `![image](https://…)` · `@embed https://… 4/3` (iframe dans l'article) · tableaux `| A | B |`

## Limites à connaître

- **Tout ce qui est en ligne est public** : dépôt GitHub public = documents accessibles à qui a le lien. Aucune donnée personnelle d'élève (noms, notes, photos).
- **Historique Git** : un document archivé disparaît du site et du dépôt public, mais une version déjà publiée reste dans l'historique des commits du dépôt public (consultable sur github.com par quelqu'un qui fouille). Pour effacer cet historique : en fin d'année, crée un nouveau dépôt public propre avec seulement `index.html` + `content.json` + `docs/`.
- Sans dépôt privé configuré, les archives sont retirées du site mais gardées **seulement dans ton navigateur** (pense à *Exporter archive.json*).
- Fichiers : **< 25 Mo** conseillé, 100 Mo maximum (limite GitHub). Vidéos lourdes → YouTube non répertorié / Drive / Peertube, puis Intégration.
- Aperçu Word/PowerPoint/Excel via la visionneuse Microsoft : fonctionne seulement une fois le site en ligne.
- Certains sites refusent d'être intégrés en iframe : utiliser alors un **Lien**.
- Sans jeton GitHub : *Exporter content.json* puis le remplacer à la main dans le dépôt ; les fichiers se déposent dans `docs/`.
