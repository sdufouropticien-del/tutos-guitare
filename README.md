# Mes tutos de guitare

Ma vidéothèque de leçons de guitare. Quand on survole une carte (ou qu'on y arrive au clavier), la vedette joue **la leçon, sans son**. Quand la bande s'agrandit (page de la leçon), **le tuto part du début avec son propre son**; le bouton « Vidéo de l'artiste » fait jouer la chanson de l'artiste à sa place. Un tuto Facebook jamais touché demande d'abord un clic dans la vidéo (règle de Facebook). Si la leçon ne peut pas jouer dans la page, c'est la chanson de l'artiste qui joue. Les lecteurs sont ceux de YouTube (API IFrame officielle, adresse youtube-nocookie.com) et de Facebook : aucune vidéo n'est téléchargée ni copiée.

## Commandes

- **Clic sur une tuile**, sur « Lire la leçon », sur « Agrandir », ou sur la petite bande : la **page de la leçon** s'ouvre et prend tout l'écran (pas la vidéo seule), sous le même en-tête que l'accueil. À gauche : le titre, la progression en grandes étoiles, puis les segments. À droite : la vidéo, et dessous la barre de lecture, la chanson de l'artiste et les boutons « Lire le tuto » et « Vidéo de l'artiste ».
- **« Lire »** (petite bande) ou **« Lire le tuto »** (page de la leçon, ou un clic sur la vidéo) : le tuto joue avec son propre son, du début, sans rien agrandir; la chanson de l'artiste se tait. Le même bouton devient « Pause ». Pendant qu'un tuto joue avec son dans la petite bande, survoler une autre tuile ne le remplace pas.
- **F** : la vidéo seule en plein écran, avec les commandes de YouTube (barre de progression, vitesse); **F** ou « Quitter le plein écran » pour revenir.
- Clic sur la vedette du haut ou touche **M** : remettre ou couper le son.
- **Espace** : lecture ou pause (quand la vedette a le focus).
- **←** / **→** : reculer ou avancer de 10 secondes (quand la vedette a le focus).
- Quand on descend, une petite bande sous l'en-tête garde la vidéo en vue; le **✕** la ferme; elle revient quand on continue à défiler, ou tout de suite avec le bouton **Vedette**. Pour quitter la page de la leçon : le bouton **Vidéothèque** de l'en-tête, le nom de l'application, ou **Échap**.
- Le son s'arrête dès qu'on quitte la page de la leçon (« Vidéothèque », **Échap**, retour en haut de la page) ou le plein écran : la chanson de l'artiste est coupée et mise en pause, la leçon continue sans son.
- Dans la page de la leçon, le bouton **« Vidéo de l'artiste »** fait jouer la vidéo de l'artiste dans l'espace vidéo, avec son, en entier et du début; **« Vidéo du tuto »** ramène le tuto où il était, avec son.
- **Barre de lecture** sous la vidéo : « −10 s », « +10 s » et un curseur pour aller à un moment précis; les flèches **←** / **→** font la même chose.
- Si YouTube refuse de lire la leçon ailleurs que chez lui (erreurs 101 ou 150), la vedette montre le clip de l'artiste, sinon une image et un bouton « Ouvrir la vidéo ».
- Si Facebook ne laisse plus jouer un reel (vidéo retirée ou privée : son lecteur n'arrive jamais), la page le dit après quelques secondes et montre la chanson de l'artiste, sinon une image et le bouton « Ouvrir la vidéo ». Le bouton « Ouvrir le tuto sur Facebook ↗ » reste offert.
- Un reel Facebook joue avec le lecteur officiel de Facebook. Facebook interdit à une page de lancer son lecteur avec le son : la première fois, « Lire le tuto » demande donc de **toucher la vidéo elle-même**; ensuite, les boutons de la page la commandent. Si une vidéo (YouTube ou Facebook) ne part pas, la page le voit et laisse toucher la vidéo. Un lien qui n'est pas une vidéo (partition, tablature) s'ouvre dans un nouvel onglet.
- Chaque tuile ouvre la page de la leçon (la bande agrandie, en plein écran). Sur la vidéo, le bouton « Ouvrir le tuto sur YouTube ↗ » (ou Facebook) mène au tuto sur son site; la vidéo de la page se met alors en pause.
- Les catégories sont triées : celles qui ont le plus de chansons d'artistes originaux d'abord.

## Segments, étoiles et thermomètre

- La bande montre les **segments** de la leçon : chacun est un lien avec son moment de départ (un clic ouvre le tuto sur son site, dans un nouvel onglet : sur YouTube, au moment du segment; sur Facebook, au début de la vidéo; la vidéo de la page se met en pause) et une **étoile** à cocher quand il est appris.
- Le **thermomètre** (sur la bande et sur la tuile) avance avec les étoiles; quand toutes sont cochées, la leçon est marquée « Appris ».
- **Catégories de progression** : une vidéo paraît aussi, en plus de sa catégorie, dans « Début de progression » (1 ou 2 étoiles sur 5), « Progression avancée » (3 ou 4) ou « Progression terminée » (toutes). Avec un autre nombre d'étoiles, c'est la même proportion : moins de la moitié, la moitié ou plus, toutes. Une vidéo sans étoile n'est dans aucune des trois; un niveau vide n'est pas affiché.
- Sans segments, la leçon a **5 étoiles** à cocher selon sa progression. Dans la page de la leçon, « Ma progression » montre de grandes étoiles : cinq, ou une par segment.
- Dans la page de la leçon : ajouter un segment (titre, moment — le bouton « Ici » prend le moment où la vidéo est rendue) ou l'effacer avec la corbeille (« Annuler » le remet).
- **Créer tous les segments d'un coup** : sur YouTube, copier la liste des chapitres dans la description de la vidéo (« 0:00 Intro », « 1:25 Couplet »…), puis la coller dans la case « Titre du segment ».
- 17 leçons (celles dont la description YouTube donne des chapitres) arrivent avec leurs chapitres déjà inscrits : constante `CHAPITRES` de `index.html` (`code de la leçon : [[début en secondes, titre], …]`). La page ne peut pas lire elle-même les chapitres de YouTube (le lecteur officiel ne les donne pas) : pour les autres leçons, on les colle comme ci-dessus.

## Changer la chanson de l'artiste

Crayon d'une carte, puis « Chanson de l'artiste, sur YouTube », « Début », « Fin » (par exemple 3:33) et « Nom du passage ». Les changements, les étoiles et les segments sont gardés dans le navigateur de l'appareil.

Les chansons de départ sont dans `index.html`, constantes `EXTRAITS` et `CHANSONS` : `[code YouTube, début en secondes, fin en secondes, nom du passage]`. Les minutages sont des estimations, à corriger à l'oreille.

## Mise en ligne avec GitHub Pages

1. Sur GitHub, dépôt › **Settings** › **Pages**.
2. **Source** : « Deploy from a branch », branche `main`, dossier `/ (root)`, puis **Save**.
3. Après une minute, la page est à `https://<votre-nom>.github.io/<nom-du-dépôt>/`.

## Installer comme application (Chrome, Samsung DeX)

Ouvrir l'adresse dans Chrome, menu **⋮** › **Ajouter à l'écran d'accueil** (ou **Installer l'application**). L'icône apparaît avec les autres applications et la page s'ouvre dans sa propre fenêtre.
