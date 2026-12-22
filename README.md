# proof-watermark

Un éditeur web qui pose un filigrane difficile à effacer sur des captures d'écran avant de les publier. Tout se passe dans le navigateur, aucune image n'est envoyée.

![Aperçu de l'éditeur](preview.png)

## Utilisation

Télécharge `index.html` et ouvre le dans un navigateur récent. Il n'y a rien à installer. Une connexion sert uniquement à charger la police Geist ; sans elle, une police système prend le relais.

1. Écris le nom de ton serveur et ton lien officiel.
2. Glisse tes images, ou colle une capture avec Ctrl+V.
3. **Cacher** noircit une info privée, **Renforcer** couvre un montant, un pseudo ou une date.
4. Télécharge une image en PNG ou JPG, ou toutes les images en ZIP.

## Comment ça marche

* Sous les lettres, les pixels d'origine sont remplacés par une version très basse définition.
* L'angle, la taille, les ondulations, l'opacité et le numéro changent à chaque image.
* Des vagues fines et un léger bruit couvrent le reste de l'image.
* L'image est redessinée avant l'export, donc les métadonnées du fichier d'origine (EXIF, GPS) ne sont pas recopiées.
* Les images sont réduites à 2000 pixels maximum sur le plus grand côté.

## Limites

Aucun filigrane n'est impossible à retirer. Une IA peut toujours repeindre une image : le but est de l'obliger à inventer ce qui était dessous. La résistance face à une IA d'effacement n'a pas été mesurée.
