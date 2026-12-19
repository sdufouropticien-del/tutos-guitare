# Mes tutos de guitare

Ma vidéothèque de leçons de guitare. Quand on survole une carte (ou qu'on y arrive au clavier), la vedette joue en boucle, son coupé, la meilleure partie de la chanson. Le lecteur est celui de YouTube (API IFrame officielle, adresse youtube-nocookie.com) : aucune vidéo n'est téléchargée ni copiée.

## Commandes

- Clic sur la vedette ou touche **M** : remettre ou couper le son.
- **Espace** : lecture ou pause (quand la vedette a le focus).
- **←** / **→** : reculer ou avancer de 10 secondes (quand la vedette a le focus).
- **F** : plein écran.
- Quand on descend, une petite bande sous l'en-tête garde la vidéo en vue; le **✕** la ferme; elle revient quand on continue à défiler, ou tout de suite avec le bouton **Vedette**. Un clic sur la bande l'agrandit presque plein écran (une rangée de cartes rapetissée reste en bas); « Réduire », **Échap** ou un autre clic revient à la petite bande.
- Si YouTube refuse de lire la vidéo ailleurs que chez lui (erreurs 101 ou 150), la vedette montre une image et un bouton « Ouvrir la vidéo ».
- Une leçon sans extrait d'artiste joue elle-même dans la vedette : lecteur YouTube pour une leçon YouTube, lecteur officiel de Facebook pour un reel (il peut demander un clic sur Lire). Rien n'est téléchargé ni copié.
- Les catégories sont triées : celles qui ont le plus d'extraits d'artistes originaux d'abord.

## Changer un extrait

Crayon d'une carte, puis « Extrait YouTube pour la vedette », « Début », « Fin » (par exemple 3:33) et « Nom du passage ». Les changements sont gardés dans le navigateur de l'appareil.

Les extraits de départ sont dans `index.html`, constante `EXTRAITS` : `[code YouTube, début en secondes, fin en secondes, nom du passage]`.

## Mise en ligne avec GitHub Pages

1. Sur GitHub, dépôt › **Settings** › **Pages**.
2. **Source** : « Deploy from a branch », branche `main`, dossier `/ (root)`, puis **Save**.
3. Après une minute, la page est à `https://<votre-nom>.github.io/<nom-du-dépôt>/`.

## Installer comme application (Chrome, Samsung DeX)

Ouvrir l'adresse dans Chrome, menu **⋮** › **Ajouter à l'écran d'accueil** (ou **Installer l'application**). L'icône apparaît avec les autres applications et la page s'ouvre dans sa propre fenêtre.
