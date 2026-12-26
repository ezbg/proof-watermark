<div align="center">
  <picture><source media="(max-width: 600px)" srcset="assets/readme/banner-mobile.svg"><img src="assets/readme/banner.svg" alt="Filigrane de preuves: Protège et masque tes captures avant de les publier" width="100%"></picture>
</div>

<br>

<p align="center">
  <picture><img src="assets/readme/step-1.svg" alt="1. Glisse ta capture, Ou colle la avec Ctrl + V" width="260"></picture>
  <picture><img src="assets/readme/step-2.svg" alt="2. Masque les infos, Repérées pour toi" width="260"></picture>
  <picture><img src="assets/readme/step-3.svg" alt="3. Télécharge, En PNG, JPG ou ZIP" width="260"></picture>
</p>

<p align="center">
  <picture><img src="assets/readme/preview.svg" alt="Aperçu animé: Filigrane de preuves" width="440"></picture>
</p>

Rien à installer, et aucune image n’est envoyée : tout se passe dans ton navigateur.

## Utilisation

1. Télécharge le dépôt et ouvre [`index.html`](index.html), en gardant `ocr-fra.js` à côté.
2. Ajoute le logo de ton serveur, son nom et ton lien officiel.
3. Ajoute tes images, puis clique sur **Détecter**.
4. Clique sur **Tout masquer**, ou seulement sur les cases à cacher.
5. **Relis l’image**, puis télécharge la.

### Traiter un gros lot

1. Clique sur **Dossier**, ou glisse un dossier entier dans la page (sous-dossiers compris).
2. Clique sur **Détecter et masquer partout**. Tu peux relire les premières images pendant ce temps.
3. Ouvre les images à **point jaune** : elles n’ont pas encore été relues. Les flèches `←` `→` passent de l’une à l’autre.
4. Clique sur **Tout en ZIP**. Les fichiers sont numérotés dans l’ordre.

![Capture de l’éditeur](preview.png)

## Outils

| Outil | Effet |
| --- | --- |
| **Détecter** | Encadre mails, noms, pseudos, téléphones, adresses, cartes, IBAN, IP et liens |
| **Masquer** | Trace un cadre à la main, en signé, flou, pixels ou noir |
| **Détecter et masquer partout** | Lance la détection et le masquage sur tout le lot |
| **Copier mes cadres partout** | Reprend tes cadres sur les images de même taille |
| **Renforcer** | Couvre un montant, un pseudo ou une date avec du petit texte serré |
| **Original** | Compare avec l’image de départ, non masquée |
| **Annuler** | Revient en arrière, avec `Ctrl + Z` |

## Filigranes

| Style | Pour quoi |
| --- | --- |
| **Discret** | Autocollants espacés et plus transparents, pour montrer une belle image |
| **Soigné** | Autocollants éclair réguliers, le réglage par défaut |
| **Blindé** | Autocollants, petits logos, étoiles et vagues sur toute l’image : le plus dur à effacer |

Avec ton logo, le site enlève le fond, repère jusqu’à quatre couleurs et construit le filigrane avec. Si le détourage est raté, choisis **Rond**. Sans logo, le filigrane garde un éclair jaune et rouge.

## Bon à savoir

- **Aucun filigrane n’est impossible à retirer.** Le but est d’obliger une IA à inventer ce qui était dessous.
- **La détection peut rater une info**, surtout sur une image floue. Relis toujours avant de publier.
- **Le texte masqué n’est plus dans le fichier exporté**, et les données EXIF et GPS ne sont pas recopiées.
- La détection demande une connexion au premier clic. Le reste marche hors ligne.

## Plus de détails

<details>
<summary><b>Comment ça marche</b></summary>
<br>

* Sous le filigrane, les pixels d'origine sont remplacés par une version très basse définition.
* L'angle, la taille, la position et le numéro changent d'une image à l'autre, mais une même image garde toujours le même motif sur ton appareil.
* Dans un lot, seules quelques images restent décompressées en mémoire. Au delà de 1,5 Go, l'export est coupé en plusieurs ZIP.
* En **Blindé**, des vagues, des éclairs et des étoiles couvrent aussi le reste de l'image, avec un léger bruit.
* Le flou et les pixels des masques sont tirés au hasard. Seules deux couleurs moyennes viennent de l'image, donc le texte masqué n'est plus dans le fichier exporté.
* L'image est redessinée avant l'export, donc les métadonnées du fichier d'origine (EXIF, GPS) ne sont pas recopiées.
* Les images sont réduites à 4 millions de pixels au total (2000 x 2000, ou environ 786 x 5092 pour une longue capture de téléphone) et 8000 pixels maximum sur le plus grand côté.
* L'aperçu Original n'est pas masqué : l'enregistrement par clic droit y est bloqué.

</details>

<details>
<summary><b>Raccourcis clavier</b></summary>
<br>

Avec l’outil **Masquer** : flèches pour déplacer le cadre, `Maj` et flèches pour l’agrandir, `Entrée` pour valider, `Échap` pour quitter.

Partout : `Ctrl + V` pour coller une image, `Ctrl + Z` pour annuler, `←` et `→` pour changer d’image.

</details>

<details>
<summary><b>Crédits</b></summary>
<br>

Lecture du texte : [Tesseract.js](https://github.com/naptha/tesseract.js) (Apache 2.0). `ocr-fra.js` contient le modèle français du paquet `@tesseract.js-data/fra`.

</details>

---

<div align="center">
  <sub>Un bug ou une idée ? <a href="https://github.com/ezbg/proof-watermark/issues">Ouvre une issue</a>.</sub>
</div>
