# proof-watermark

Un éditeur web qui pose un filigrane difficile à effacer sur des captures d'écran avant de les publier, et qui repère les infos privées à masquer. Tout se passe dans le navigateur, aucune image n'est envoyée.

![Aperçu de l'éditeur](preview.png)

## Utilisation

Télécharge le dépôt et ouvre `index.html` dans un navigateur récent, en gardant `ocr-fra.js` à côté. Il n'y a rien à installer. Une connexion sert à charger la police Geist (Google Fonts) et, au premier clic sur Détecter, le moteur de lecture Tesseract.js depuis jsDelivr. Sans connexion, tout marche sauf la détection.

1. Écris le nom de ton serveur et ton lien officiel.
2. Glisse tes images, ou colle une capture avec Ctrl+V.
3. **Détecter** encadre les mails, noms, pseudos, IDs, téléphones, adresses, cartes, IBAN, IP et liens. Clique sur une case pour la masquer, ou sur Tout masquer.
4. **Masquer** trace un cadre à la main, en flou, pixels ou noir. Au clavier : flèches pour déplacer le cadre, Maj et flèches pour l'agrandir, Entrée pour valider, Échap pour quitter l'outil.
5. **Renforcer** couvre un montant, un pseudo ou une date avec du petit texte serré.
6. **Annuler** (Ctrl+Z) remet l'état d'avant, y compris après avoir révélé une info ou changé le style d'un masque.
7. Télécharge une image en PNG ou JPG, ou toutes les images en ZIP.

## Comment ça marche

* Sous les lettres, les pixels d'origine sont remplacés par une version très basse définition.
* L'angle, la taille, les ondulations, l'opacité et le numéro changent à chaque image.
* Des vagues fines et un léger bruit couvrent le reste de l'image.
* Le flou et les pixels des masques sont tirés au hasard. Seules deux couleurs moyennes viennent de l'image, donc le texte masqué n'est plus dans le fichier exporté.
* L'image est redessinée avant l'export, donc les métadonnées du fichier d'origine (EXIF, GPS) ne sont pas recopiées.
* Les images sont réduites à 4 millions de pixels au total (2000 x 2000, ou environ 786 x 5092 pour une longue capture de téléphone) et 8000 pixels maximum sur le plus grand côté.
* L'aperçu Original n'est pas masqué : l'enregistrement par clic droit y est bloqué.

## Limites

Aucun filigrane n'est impossible à retirer. Une IA peut toujours repeindre une image : le but est de l'obliger à inventer ce qui était dessous. La résistance face à une IA d'effacement n'a pas été mesurée.

La détection peut rater une info, surtout sur une image floue ou pour un nom isolé. Relis toujours l'image avant de la publier.

## Crédits

Lecture du texte : [Tesseract.js](https://github.com/naptha/tesseract.js) (Apache 2.0). `ocr-fra.js` contient le modèle français du paquet `@tesseract.js-data/fra`.
