# Mes tutos de guitare

Ma vidéothèque de leçons de guitare. Quand on survole une carte (ou qu'on y arrive au clavier), la vedette joue **la leçon, sans son**. Quand la bande s'agrandit, **la chanson de l'artiste** joue en trame sonore (sa meilleure partie, en boucle); s'il n'y en a pas, c'est le son de la leçon qui part. Les lecteurs sont ceux de YouTube (API IFrame officielle, adresse youtube-nocookie.com) et de Facebook : aucune vidéo n'est téléchargée ni copiée.

## Commandes

- **Clic sur une tuile**, sur « Lire la leçon », sur « Agrandir » ou sur un segment : c'est **la bande** qui prend tout l'écran (pas la vidéo seule). Un clic sur un segment y mène la leçon au bon moment, avec le son du tuto.
- **F** : la vidéo seule en plein écran, avec les commandes de YouTube (barre de progression, vitesse); **F** ou « Quitter le plein écran » pour revenir.
- Clic sur la vedette du haut ou touche **M** : remettre ou couper le son.
- **Espace** : lecture ou pause (quand la vedette a le focus).
- **←** / **→** : reculer ou avancer de 10 secondes (quand la vedette a le focus).
- Quand on descend, une petite bande sous l'en-tête garde la vidéo en vue; le **✕** la ferme; elle revient quand on continue à défiler, ou tout de suite avec le bouton **Vedette**. Un clic sur la bande lui fait prendre **tout l'écran** (plein écran du navigateur) : la vidéo et le titre à gauche, la chanson de l'artiste et les segments à droite; « Réduire » ou **Échap** revient à la petite bande.
- Le son s'arrête dès qu'on quitte la grande bande (« Réduire », **Échap**, **✕**, retour en haut de la page) ou le plein écran : la chanson de l'artiste est coupée et mise en pause, la leçon continue sans son.
- Dans la grande bande, le bouton **Son** passe de la chanson de l'artiste au son du tuto, puis à « coupé ».
- Si YouTube refuse de lire la leçon ailleurs que chez lui (erreurs 101 ou 150), la vedette montre le clip de l'artiste, sinon une image et un bouton « Ouvrir la vidéo ».
- Un reel Facebook joue avec le lecteur officiel de Facebook. Un lien qui n'est pas une vidéo (partition, tablature) s'ouvre dans un nouvel onglet.
- Les catégories sont triées : celles qui ont le plus de chansons d'artistes originaux d'abord.

## Segments, étoiles et thermomètre

- La bande montre les **segments** de la leçon : chacun est un bouton avec son moment de départ (un clic y mène, dans la bande en plein écran) et une **étoile** à cocher quand il est appris.
- Le **thermomètre** (sur la bande et sur la tuile) avance avec les étoiles; quand toutes sont cochées, la leçon est marquée « Appris ».
- Sans segments, la leçon a **5 étoiles** à cocher selon sa progression.
- Dans la grande bande : ajouter un segment (titre, moment — le bouton « Ici » prend le moment où la vidéo est rendue) ou l'effacer avec la corbeille (« Annuler » le remet).
- Les chapitres que YouTube affiche dans la barre de progression servent de segments de départ : constante `CHAPITRES` de `index.html` (`code de la leçon : [[début en secondes, titre], …]`).

## Changer la chanson de l'artiste

Crayon d'une carte, puis « Chanson de l'artiste, sur YouTube », « Début », « Fin » (par exemple 3:33) et « Nom du passage ». Les changements, les étoiles et les segments sont gardés dans le navigateur de l'appareil.

Les chansons de départ sont dans `index.html`, constantes `EXTRAITS` et `CHANSONS` : `[code YouTube, début en secondes, fin en secondes, nom du passage]`. Les minutages sont des estimations, à corriger à l'oreille.

## Mise en ligne avec GitHub Pages

1. Sur GitHub, dépôt › **Settings** › **Pages**.
2. **Source** : « Deploy from a branch », branche `main`, dossier `/ (root)`, puis **Save**.
3. Après une minute, la page est à `https://<votre-nom>.github.io/<nom-du-dépôt>/`.

## Installer comme application (Chrome, Samsung DeX)

Ouvrir l'adresse dans Chrome, menu **⋮** › **Ajouter à l'écran d'accueil** (ou **Installer l'application**). L'icône apparaît avec les autres applications et la page s'ouvre dans sa propre fenêtre.
