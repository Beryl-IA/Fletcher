# Sax Trainer — installation

## Contenu du dossier

| Fichier | Rôle |
|---|---|
| `index.html` | Toute l'appli (HTML + CSS + JS, aucune dépendance) |
| `manifest.webmanifest` | Nom, couleurs, mode plein écran, portrait |
| `sw.js` | Service worker : cache hors ligne (cache-first, versionné) |
| `icon-180.png`, `icon-192.png`, `icon-512.png` | Icônes (déjà générées) |
| `icon-source.png` | Image source de l'icône (1024 px, sans coins arrondis) |

## 1. Héberger (gratuit, HTTPS)

**Netlify Drop (le plus simple)**
1. Va sur https://app.netlify.com/drop
2. Glisse-dépose **le dossier entier** `sax-trainer`.
3. Netlify te donne une adresse en `https://…netlify.app`. Crée un compte gratuit pour qu'elle reste en ligne durablement.

**Retirer le badge « Powered by Netlify »** : depuis le 19 août 2026, Netlify l'ajoute aux nouveaux sites du plan gratuit. Pour le couper : sur Netlify, ouvre ton projet → **Project configuration → General → Powered by Netlify badge** → désactive → Save. Pas besoin de redéployer. Si l'option n'apparaît pas sur ton compte, GitHub Pages n'ajoute aucun badge.

**Ou GitHub Pages** : crée un dépôt, envoie les fichiers à la racine, puis Settings → Pages → branche `main`.

## 2. Installer sur l'iPhone

1. Ouvre l'adresse dans **Safari** (pas Chrome).
2. Bouton **Partager** → **« Sur l'écran d'accueil »** → Ajouter.
3. Lance l'appli **depuis l'icône** : plein écran, et elle marche ensuite sans connexion.

## Bon à savoir

- **Partitions PDF** : sur la fiche d'un morceau, « Ajouter la partition (PDF) ». Elle s'ouvre ensuite depuis la fiche ou depuis l'écran Jouer, avec zoom au pincement ou au double-tap, hors ligne. Les PDF sont inclus dans l'export (le fichier est plus gros), et l'import les restaure.
- Le dossier `vendor/` contient PDF.js (lecteur PDF, licence Apache 2.0) : ne pas le supprimer.

- **Tes données restent sur le téléphone**, liées à l'appli installée. Si tu la supprimes de l'écran d'accueil, elles sont effacées. Fais un **export** de temps en temps (Bibliothèque → Données → Exporter → « Enregistrer dans Fichiers » / iCloud). L'appli te le rappelle après 30 jours sans export.
- **Mettre à jour l'appli** : modifie les fichiers, change `VERSION` dans `sw.js` (ex. `'v2'`), puis redépose le dossier. Ferme et relance l'appli deux fois pour voir la nouvelle version.
- **Titres à chercher** : Bibliothèque → volet « À chercher ». Note les morceaux que tu veux jouer (avec une note libre : artiste, lien…). Quand tu as la partition, « Trouvée » le transforme en morceau et ouvre sa fiche pour joindre le PDF. Cette liste est incluse dans l'export.
- **Suivi par semaine** : dans Stats, sous le suivi par jour, les 8 dernières semaines (lundi → dimanche), la semaine en cours, la précédente et le nombre de jours joués.
- **Mode de tirage** : sur l'écran Jouer, « Pondéré » (les titres jamais joués ou mal notés sortent plus souvent) ou « Égal » (même chance pour tous, sans tenir compte des notes). Dans les deux cas, le même morceau ne sort pas deux fois de suite. Le choix est mémorisé.
- **Régler le tirage pondéré** : les constantes sont dans l'objet `CONFIG` en haut du script de `index.html` : jamais joué = 200 ; notes 0 à 9 = (11 − note)² (exposant `WEIGHT_EXPONENT`) ; 10/10 = 2 ; bonus d'ancienneté ×1 → ×2 sur 30 jours. La fonction `computeWeights` se teste dans la console : `SaxTrainer.computeWeights(...)`.
- **Modifier l'icône** : remplace `icon-source.png` (carré, 1024 px) puis régénère `icon-180.png`, `icon-192.png` et `icon-512.png`. Sur iPhone, il faut supprimer l'appli de l'écran d'accueil et la rajouter pour voir la nouvelle icône (fais un export avant).
