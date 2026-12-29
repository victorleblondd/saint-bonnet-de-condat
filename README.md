# Saint-Bonnet-de-Condat — site de la commune

Site officiel de la commune de Saint-Bonnet-de-Condat (Cantal, 15190), publié avec GitHub Pages :
https://saint-bonnet-de-condat.fr/

GitHub construit le site automatiquement (Jekyll) à chaque modification de la branche `main`.
Aucune installation n'est nécessaire.

## Ajouter une actualité « Infos & Alertes »

1. Déposer le PDF dans le dossier `documents/infos-alertes/`, nommé `AAAA-MM-JJ-sujet-court.pdf`
   (sans accents ni espaces).
2. Ouvrir `_data/infos_alertes.yml` et copier le modèle (en tête du fichier) **tout en haut de la liste** :
   date, type (`alerte` ou `info`), thème, titre, résumé, nom du PDF, et le texte complet de l'affiche
   dans `texte` (accessibilité : une affiche en image n'est pas lisible par les lecteurs d'écran).
3. Ajouter sous l'actualité ses traductions `en:` (anglais) et `nl:` (néerlandais) : titre, résumé et texte
   (voir « Langues » plus bas). Sans traduction, l'actualité s'affiche en français sur les pages anglaise et
   néerlandaise, avec la mention « In French » / « In het Frans ».

L'actualité apparaît alors sur la page Infos & Alertes (son titre et son bouton ouvrent le PDF, son texte s'affiche
sous le bouton) et sur l'accueil (son titre mène à ce texte, son bouton ouvre le PDF).
Une alerte récente s'affiche aussi en bandeau rouge sur l'accueil pendant 3 jours
(ou jusqu'à la date indiquée dans `bandeau_jusquau`).

**Affiche disponible en ligne (image ou PDF) :** au lieu de déposer le fichier, ajouter une ligne
`adresse  documents/infos-alertes/AAAA-MM-JJ-sujet.pdf` dans `outils/fichiers-a-recuperer.txt`.
GitHub télécharge le fichier, convertit une image en PDF A4 et l'ajoute au site
(`.github/workflows/recuperer-fichiers.yml`).

### Ajouter à mon calendrier

Pour une actualité qui annonce des dates (ramassage, manifestation…), ajouter dans l'actualité une rubrique
`calendrier` (modèle en tête de `_data/infos_alertes.yml`) : le titre des dates dans l'agenda, un lieu et une
description facultatifs, puis une ligne `- debut: "AAAA-MM-JJ HH:MM"` par date (heure de Paris ; `fin` facultative),
avec les traductions `en:` et `nl:`. L'actualité affiche alors le bouton « Ajouter à mon calendrier » : un fichier
`.ics` avec toutes les dates (agenda de l'iPhone, d'Android, d'Outlook…) et un lien Google Agenda par date. Le bouton
disparaît quand les dates sont passées (une date passée disparaît aussi de la liste).

Le fichier `.ics` : trois petites pages dans `documents/infos-alertes/` (français, anglais, néerlandais), à copier sur
celles du ramassage des encombrants (`2026-12-07-ramassage-encombrants-2027.ics`, `-en.ics` et `-nl.ics`) en changeant
`calendrier_de`, l'ancre de l'actualité (sa date et son titre français, par exemple
`2026-12-07-ramassage-des-encombrants-reglement-et-calendrier-2027`). Sans ces pages, seuls les liens Google Agenda
s'affichent. Le contenu du fichier vient de `_includes/calendrier.ics` (lignes terminées par CRLF).

## Ajouter un document à l'affichage légal

1. Déposer le PDF dans le dossier `documents/affichage-legal/`, nommé `AAAA-MM-JJ-sujet-court.pdf`.
2. Ouvrir `_data/affichage_legal.yml` et copier le modèle **en tête de la liste `documents`** :
   date, type (`arrete-municipal`, `arrete-prefectoral`, `deliberation`, `proces-verbal` ou `divers`),
   numéro (facultatif), titre, nom du PDF ; pour un arrêté de la commune, aussi la date de mise en ligne
   (`mis_en_ligne`), affichée à côté du document (article R. 2131-1 du CGCT). Si le PDF est scanné ou en image,
   recopier le texte du document dans `texte` (accessibilité).

Les années proposées dans le filtre se règlent dans le même fichier (`annees`).
Un document disponible en ligne peut aussi être récupéré par `outils/fichiers-a-recuperer.txt`.

## Publier une version (Release)

Pour marquer une version importante, ajouter un fichier `outils/versions/vX.Y.Z.md`
(par exemple `v1.1.0.md`) sur le modèle de `v1.0.0.md` : titre, commit marqué, puis les notes.
GitHub crée alors la Release correspondante (`.github/workflows/publier-version.yml`).

## Écran d'accueil et notifications

Les habitants peuvent ajouter le site à l'écran d'accueil de leur téléphone (icône dans `assets/icones/`,
réglages dans `manifest.webmanifest`) et recevoir les actualités de la mairie en notification (page `/notifications/`).

- **Encadré « Ajouter à l'écran d'accueil »** (en bas de l'écran, sur toutes les pages) : `_includes/ecran-accueil.html`,
  textes dans la rubrique `ecran_accueil` de `_data/langues.yml` (trois langues), styles dans `assets/css/site.css`,
  fonctionnement dans `assets/js/site.js`. Sur Android et sur ordinateur (Chrome, Edge…), il apparaît 4 secondes après
  que le navigateur a signalé que le site peut être installé, et « Installer » ouvre la fenêtre d'installation du
  navigateur. Sur iPhone et iPad (Safari), il apparaît après 5 secondes, et « Installer » ouvre les étapes à suivre.
  Il ne s'affiche jamais quand le site est ouvert depuis l'écran d'accueil. La croix le retire pour de bon
  (stockage local du navigateur : `sbc-ecran-accueil-ferme`) ; pendant une visite, une fois montré, il reste affiché
  d'une page à l'autre (stockage de session : `sbc-ecran-accueil-vu`). Tant qu'il est visible, le bas du pied de page
  est rallongé de sa hauteur, pour que rien ne reste caché dessous.
- **Envoi automatique** : chaque nouvelle actualité ajoutée dans `_data/infos_alertes.yml` part en notification
  (`.github/workflows/notifications.yml`, programme `outils/notifications/envoyer.mjs`).
  Pour corriger une actualité sans renvoyer de notification, écrire `[sans notification]` dans le message du commit.
- **Langue** : chaque appareil reçoit les notifications dans la langue de la page où elles ont été activées
  (français, anglais ou néerlandais). Ce réglage reste sur l'appareil ; rien n'est ajouté dans Supabase.
  Une actualité sans traduction part en français et ouvre la page Infos & Alertes dans la langue de l'appareil.
- **Envoi à la main** : onglet Actions > « Envoyer les notifications » > « Run workflow » : titre, message et page à ouvrir
  (en français pour tous les abonnés).
- **Abonnements** : base Supabase (région Paris), créée avec `outils/notifications/supabase.sql`.
  Adresse et clés publiques dans `_config.yml` (rubrique `notifications`) ; clés secrètes dans les secrets
  GitHub du dépôt : `SUPABASE_SECRET_KEY` et `VAPID_PRIVATE_KEY`.
- Deux fois par semaine, le workflow lit la liste des abonnés pour garder le projet Supabase actif
  (un projet gratuit s'arrête après 7 jours sans activité). Si le dépôt reste 60 jours sans modification,
  GitHub suspend cette tâche : la réactiver dans l'onglet Actions.

## Modifier les informations

| À modifier | Fichier |
|---|---|
| Adresse, téléphone, horaires de la mairie, page Facebook | `_data/mairie.yml` |
| Élus, permanences, personnel communal | `_data/elus.yml` |
| Menu principal (en français, anglais et néerlandais) | `_data/navigation.yml` |
| Textes communs en trois langues (en-tête, pied de page, boutons, messages) et adresses des pages | `_data/langues.yml` |
| Pages en anglais et en néerlandais | dossiers `en/` et `nl/` |
| Bandeau d'annonce temporaire de l'accueil (texte, dernier jour d'affichage) | `_data/annonce.yml` |
| Photos du diaporama de l'accueil (mairie, camping, village sous la neige, coucher de soleil) | `index.html` (rubrique `heros`), photos dans `assets/images/`, cadrage dans `assets/css/site.css` |
| Notifications : adresse Supabase et clés publiques | `_config.yml` (rubrique `notifications`) |
| Articles du bulletin municipal | `_posts/AAAA-MM-JJ-titre.html` (un fichier par article), traductions dans `_posts/en/` et `_posts/nl/`, photos dans `assets/images/gazette-2/` : voir « Bulletin municipal » |
| Mot du maire, sommaire et PDF de la Gazette | `bulletin-municipal.html`, `en/newsletter.html`, `nl/gemeentekrant.html`, PDF dans `documents/bulletin-municipal/` |
| Professionnels de santé et de bien-être | `vie-locale.html` (rubrique `sante-bien-etre`), logos dans `assets/images/vie-locale/` |
| Établissements de la page Tourisme | `tourisme.html`, logos dans `assets/images/tourisme/` |
| Liens Komoot de la page Tourisme (randonnée, course à pied, vélo…) | `tourisme.html`, `en/tourism.html`, `nl/toerisme.html` (section `itineraires`) : voir « Page Tourisme » |
| Pages | `mairie.html`, `vie-pratique.html`, `vie-locale.html`, `tourisme.html`, `decouvrir.html`… |
| Apparence | `assets/css/site.css` |
| État d'accessibilité (bas de chaque page, page Accessibilité) | `_data/accessibilite.yml` |

## Bulletin municipal

*La Gazette des Saint-Bonnetoux* paraît deux fois par an. La page `bulletin-municipal.html` (et ses versions `en/newsletter.html`,
`nl/gemeentekrant.html`) présente chaque numéro, le plus récent en haut : mot du maire, bouton du PDF, sommaire, articles.

- **Numéro d'un article** : `gazette: 2` dans l'en-tête des articles du n°2 (les articles du n°1 n'ont pas ce champ).
- **Ordre des cartes** : date et heure de l'article, le plus récent en premier. Un article daté dans le futur n'est pas publié.
- **Photo de la carte** : `image_carte` (chemin de la photo) et, au besoin, `image_cadrage` (par exemple `"center 12%"`).
- **Photos dans un article** : `<p class="photo">` pour une photo seule, `<div class="photos">` pour une rangée de photos de même
  hauteur ; `--r` est la largeur de la photo divisée par sa hauteur, et une photo en hauteur porte la classe `photo-portrait`.
- **PDF** : tout son contenu est aussi sur le site, dans les articles et les pages du sommaire (accessibilité).

## Accessibilité

Le site suit le référentiel RGAA 4.1.2. Dernière évaluation : 11 novembre 2026, en français, en anglais et en
néerlandais, **totalement conforme** (grille détaillée dans `outils/accessibilite/`). La déclaration d'accessibilité est la page `/accessibilite/`
(`accessibilite.html`) ; son état et ses chiffres, comme la mention « Accessibilité : … » en bas de chaque page,
viennent de `_data/accessibilite.yml`. Le plan du site (`plan-du-site.html`) se met à jour tout seul.

Pour garder la conformité :

- chaque affiche en PDF doit avoir son texte complet (champ `texte`) ;
- chaque image ajoutée doit avoir une alternative (`alt`), vide (`alt=""`) pour une image décorative ;
- un passage dans une autre langue que celle de la page porte l'attribut `lang` (par exemple
  `<span lang="fr">Raconte-moi Saint-Bonnet</span>` sur une page anglaise) ;
- après un changement important, refaire l'évaluation et mettre à jour `_data/accessibilite.yml`.

## Langues : français, anglais, néerlandais

Le site existe en français (langue principale, aux adresses habituelles), en anglais (`/en/`) et en néerlandais
(`/nl/`). Les drapeaux du bandeau du haut (français, britannique, néerlandais ; `_includes/drapeau.html`) ouvrent la même page dans l'autre langue
(et la même actualité). Le choix est gardé sur l'appareil. Si le navigateur du visiteur est réglé en anglais ou en
néerlandais, un bandeau lui propose la page dans sa langue (jamais de redirection automatique).

- **Lien entre les versions** : chaque page a une langue (`lang`, `fr` par défaut) et une référence (`ref`) ;
  les trois versions d'une page ont la même `ref`. Le sélecteur de langue et les liens `hreflang` s'en servent.
- **Pages** : les pages anglaises sont dans `en/`, les néerlandaises dans `nl/`. Après une modification d'une page
  française, modifier aussi ses deux versions (même `ref`). L'accueil, Infos & Alertes, le Conseil municipal,
  l'Affichage légal et le Plan du site partagent leur code dans `_includes/` (`accueil.html`, `page-….html`).
- **Articles du bulletin** : traductions dans `_posts/en/` et `_posts/nl/`, avec la même `ref` que l'article
  français et leur adresse dans `permalink`.
- **Textes communs** (en-tête, pied de page, boutons, messages des scripts, notifications, adresses des pages) :
  `_data/langues.yml`. Menu : `_data/navigation.yml`. Élus et horaires : blocs `en:` et `nl:` de `_data/elus.yml`
  et `horaires_court` de `_data/mairie.yml`.
- **Actualités et documents** : blocs `en:` et `nl:` (titre, résumé, texte) dans `_data/infos_alertes.yml` ;
  titre et texte, facultatifs, dans `_data/affichage_legal.yml`. Les affiches PDF restent en français.
  Les ancres des actualités viennent du titre français : elles sont les mêmes dans les trois langues.
- **Notifications** : voir « Écran d'accueil et notifications » ; textes de la page dans `_data/langues.yml`
  (rubrique `notifications`), manifestes dans `en/manifest.webmanifest` et `nl/manifest.webmanifest`.

## Page Tourisme : hébergements et itinéraires Komoot

La page Tourisme (et ses versions anglaise et néerlandaise) présente les hébergements de la commune (« Séjourner sur
la commune ») et des liens vers les itinéraires de Komoot dans un rayon de 5 km autour du village : randonnée
(`sport=hike`), course à pied (`jogging`), VTT (`mtb`), vélo de route (`racebike`), vélo (`touringbicycle`) et gravel
(`mtb_easy`). Adresse de départ, où seul `sport` change :
`https://www.komoot.com/discover/Saint-Bonnet-de-Condat/@45.2801230,2.7883240/tours?sport=hike&map=true&max_distance=5000&pageNumber=1`
(`max_distance` en mètres ; Komoot s'affiche dans la langue du navigateur, les trois versions de la page ont donc les
mêmes liens). Ce sont de simples liens : la page ne charge rien depuis Komoot (ni cookie, ni contenu intégré).
Styles de la liste des liens : `assets/css/tourisme.css` (appelée par `feuilles_de_style` dans l'en-tête des trois pages).

### Archives : météo, qualité de l'air et 42 randonnées

La météo, la qualité de l'air et la carte des 42 randonnées de Destination Haut Cantal ne sont plus affichées depuis
le 11 novembre 2026. La dernière version du site qui les montrait est la Release v1.11.0 (commit `4611591`), dont le
`README.md` décrit le fonctionnement (sources, mise à jour du relevé des randonnées, services interrogés). Leur code
reste dans le dépôt, sans être publié :

- `_includes/tourisme-meteo.html`, `_includes/tourisme-randonnees.html` et `_includes/tourisme-scripts.html`, que les
  pages n'incluent plus ; textes dans la rubrique `tourisme` de `_data/langues.yml` ; styles dans `assets/css/site.css` ;
- `assets/js/tourisme.js`, `assets/leaflet/` et `assets/data/`, exclus de la publication dans `_config.yml` ;
- `_data/randonnees.json`, `_data/meteo_lieux.yml` et `outils/randonnees/` (relevé et fabrication des fiches).

Pour les remettre en service, reprendre la v1.11.0 : les trois `include` en fin de page et la feuille
`/assets/leaflet/leaflet.css` dans `feuilles_de_style` des trois pages Tourisme, les lignes d'exclusion de `_config.yml`, les crédits et le paragraphe
« Page Tourisme » des mentions légales (trois langues), les contenus de tiers de la déclaration d'accessibilité ;
puis refaire l'évaluation d'accessibilité.

## Organisation

- `_layouts/` : gabarits communs (en-tête, pied de page, pages, articles)
- `_includes/` : éléments réutilisés (avis, cartes, horaires, icônes, dates et heures en trois langues)
- `en/`, `nl/` : pages en anglais et en néerlandais
- `assets/images/` : photos du site (`gazette-2/` : photos des articles du n°2 de la Gazette)
- `documents/infos-alertes/` : actualités en PDF
- `documents/affichage-legal/` : documents de l'affichage légal en PDF
- `documents/bulletin-municipal/` : La Gazette des Saint-Bonnetoux en PDF

## Nom de domaine

Le site répond à l'adresse `saint-bonnet-de-condat.fr`. Le domaine appartient à la commune et se gère chez OVHcloud
(zone DNS : quatre enregistrements A et quatre AAAA vers GitHub Pages, `www` en CNAME vers `victorleblondd.github.io`).
Le fichier `CNAME` à la racine du dépôt et `url` dans `_config.yml` doivent garder cette adresse.
L'ancienne adresse https://victorleblondd.github.io/saint-bonnet-de-condat/ redirige vers le domaine.
Si l'hébergeur change, mettre à jour la rubrique « Hébergement » des mentions légales.

## Crédits

Blason du Cantal : dessin de Gretaz et contributeurs (Wikimedia Commons), licence CC BY-SA 3.0, image adaptée.

Photo du camping (diaporama de l'accueil, `assets/images/camping.jpg`) : [Camping La Santoire](https://www.campinglasantoire.fr/en/),
photo de son site, réduite à 1 400 px. Photos de la mairie, du village sous la neige et du coucher de soleil :
fournies par Victor Leblond.

Photos des articles du n°2 de *La Gazette des Saint-Bonnetoux* (`assets/images/gazette-2/`) : reprises du PDF de la Gazette.

Archives de la page Tourisme (non publiées depuis le 11 novembre 2026, voir la v1.11.0) — randonnées : fiches, tracés
et documents de l'office de tourisme Destination Haut Cantal (base Apidae) ; niveaux de difficulté du Parc naturel
régional des Volcans d'Auvergne. Cartes : fond © les contributeurs d'OpenStreetMap, photographies aériennes © IGN
(licence ouverte Etalab 2.0), Leaflet (licence BSD-2-Clause, `assets/leaflet/LICENSE.txt`). Météo : Open-Meteo.com (CC
BY 4.0), modèles de Météo-France ; indice UV : modèle GFS de la NOAA. Qualité de l'air : indice et cartes d'Atmo
Auvergne-Rhône-Alpes. Mairies de la carte météo : geo.api.gouv.fr.

Logos de la page Tourisme (`assets/images/tourisme/`) : logos officiels du Camping La Santoire, de NaturÉpure
et de La Maison des Volcans, repris de leurs sites (campinglasantoire.fr, naturepuredetox.fr,
lamaisondesvolcanscantal.fr), réduits et sans marges transparentes.

Logo de L'Instant Libellule (page Vie locale, `assets/images/vie-locale/linstant-libellule.jpg`) : photo de profil
de sa page Facebook, réduite à 360 px. Facebook signale cette image comme « Contenu IA » ; son utilisation a été
validée par Victor Leblond.

Logo de Prestige Nails by Sonia (page Vie locale, `assets/images/vie-locale/prestige-nails-by-sonia.jpg`) : image
de sa page Facebook (959 × 960 px), réduite à 360 px. Elle porte dans son coin inférieur droit l'étoile de Gemini
(image produite avec un outil d'intelligence artificielle) ; son utilisation a été validée par Victor Leblond.
