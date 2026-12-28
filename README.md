<div align="center">

# 🗺️ Cartes de campagne

**Créez de belles cartes tactiques pour vos campagnes de wargame — directement dans votre navigateur.**

![Licence MIT](https://img.shields.io/badge/licence-MIT-green)
![HTML autonome](https://img.shields.io/badge/HTML-fichier%20unique-orange)
![Aucune installation](https://img.shields.io/badge/installation-aucune-blue)
![Version](https://img.shields.io/badge/version-2.9-lightgrey)

[**▶ Ouvrir l'outil**](https://lartdeschimeres.github.io/cartes-campagne/) ·
[SCI-FI](https://lartdeschimeres.github.io/cartes-campagne/gf-campaign-map-template.html) ·
[FANTASY](https://lartdeschimeres.github.io/cartes-campagne/aof-campaign-map-template.html)

</div>

---

## ✨ Présentation

Un générateur de cartes de campagne façon « affiche tactique » : vous chargez un fond de terrain (relief 3D, carte, heightmap…), puis vous l'habillez de légendes, de forces en présence, de marqueurs, de flèches de mouvement et d'étiquettes. Pensé pour **One Page Rules**, mais utilisable avec n'importe quel système.

Chaque template est **un seul fichier HTML**, sans dépendance à installer : on l'ouvre, on crée, on exporte.

| | SCI-FI | FANTASY |
|---|---|---|
| **Ambiance** | Sci-fi, HUD tactique, tons froids | Fantasy, parchemin, chronique |
| **Fichier** | `gf-campaign-map-template.html` | `aof-campaign-map-template.html` |
| **Polices** | Tactique, Orbital, Militaire, Cybernétique, Brutaliste | Vieux Monde, Chronique, Grimoire, Royaume, Runique |
| **Palettes** | Teal Tactique, Rouge Sanglant, Vert Toxique, Or Impérial, Violet Psychique | Vieux Monde, Royaume Vert, Sang et Acier, Glace et Os, Sable Doré |

---

## 🚀 Démarrage rapide

1. **Ouvrez** une carte : en ligne via les liens ci-dessus, ou en double-cliquant sur le fichier `.html` en local.
2. **Chargez votre fond** avec le bouton **« Changer le terrain »** (PNG, JPG ou WebP). Glissez-déposer une image sur la carte fonctionne aussi.
3. **Cadrez** le terrain : curseur de zoom, puis clic-glissé sur l'image pour la déplacer. Le bouton **« ⟲ Terrain »** remet le cadrage à zéro.
4. **Remplissez** les textes (cliquez dessus pour les modifier), ajoutez vos icônes, vos marqueurs et vos flèches.
5. **Exportez** : choisissez le format dans le menu, puis **« Exporter en PNG »**.

---

## 🧰 Fonctionnalités

### Mise en page
- **Panneaux** Légende, Factions, Soutien et Calques : lignes ajoutables/supprimables à volonté, panneaux masquables (× ou boutons de la barre d'outils).
- **Icônes personnalisées** : cliquez sur une case pour téléverser votre symbole (PNG transparent recommandé), ou glissez-déposez un fichier dessus.
- **Titre, sous-titre et notes** modifiables directement sur la carte.
- **5 polices** et **5 palettes** par style, combinables librement.

### Sur la carte
- **Marqueurs** : posez-les, déplacez-les, **redimensionnez** (poignée en bas à droite), **faites-les pivoter** (poignée du haut) et **inclinez-les** (poignée en bas à gauche) pour s'adapter aux cartes en 3D.
- **Duplication** d'un marqueur : clic droit, ou `Alt` + clic.
- **Copier une icône** des panneaux vers la carte : glissez-la sur le terrain.
- **Étiquettes** de texte libre (`Maj` + glisser pour les déplacer).
- **Flèches de mouvement**, 5 types : *Standard*, *Double*, *Pointillée*, *Renfort* (épaisse) et *Flanc* (courbe).
  - Glissez le **trait** pour déplacer toute la flèche, ou ses **extrémités** pour l'orienter.
  - Poignées au centre : **rotation** et **inclinaison** ; pour la flèche de flanc, une poignée ajuste la **courbure**.
- **Grille** optionnelle (outil de placement : elle n'apparaît jamais dans les exports).
- **Calques** : regroupez marqueurs, étiquettes et flèches, affichez/masquez chaque calque, choisissez le calque actif.

### Confort de travail
- **Annuler / Rétablir** (`Ctrl+Z` / `Ctrl+Y`), y compris pour les textes.
- **Sauvegarde automatique** dans le navigateur, avec proposition de récupération à la réouverture.
- **Sauvegarder / Charger** un projet complet en `.json`.
- **Nouvelle carte** en un clic (annulable).

### Export
| Format | Taille |
|---|---|
| 16:9 (écran, blog) | 1600 × 920 px (rendu en ×2) |
| A4 paysage / portrait | 1754 × 1240 px / 1240 × 1754 px |
| A3 paysage / portrait | 2480 × 1754 px / 1754 × 2480 px |

Les poignées, boutons et la grille sont automatiquement masqués dans l'image exportée et à l'impression. **Imprimer / PDF** est aussi disponible.

---

## 🌐 Publier sur un blog (WordPress, etc.)

WordPress refuse les fichiers `.html` dans sa médiathèque. Deux solutions :

- **Partager l'image** : exportez en PNG et envoyez-la comme n'importe quelle photo.
- **Intégrer l'outil interactif** : hébergez ce dépôt avec **GitHub Pages**, puis ajoutez un bloc « HTML personnalisé » :

```html
<iframe src="https://lartdeschimeres.github.io/cartes-campagne/gf-campaign-map-template.html"
        style="width:100%; height:900px; border:none;"></iframe>
```

Après une mise à jour d'un template, il suffit de remplacer le fichier dans le dépôt : l'iframe se met à jour toute seule.

---

## 📁 Structure du dépôt

```
index.html                          Page d'accueil (choix de la carte)
gf-campaign-map-template.html       Template SCI-FI
aof-campaign-map-template.html      Template FANTASY
mode-operatoire-cartes-campagne.md  Guide d'utilisation détaillé
LICENSE                             Licence MIT
```

---

## 🛠️ Notes techniques

- **Aucune installation** : les polices (Google Fonts) et la bibliothèque d'export d'image ([html2canvas](https://html2canvas.hertzen.com/)) sont chargées depuis un CDN à l'ouverture ; une connexion internet est donc nécessaire.
- Les projets `.json` contiennent les images en base64 : ils ne fonctionnent qu'avec le template dont ils proviennent, et peuvent devenir lourds avec de grands terrains.
- Formats d'image acceptés : **PNG, JPG, WebP**. Les formats TIFF/EXR (certains exports de heightmap) ne sont pas affichables par un navigateur : un message vous en avertit.
- La sauvegarde automatique utilise le `localStorage` du navigateur ; pensez à **Sauvegarder** en `.json` pour conserver un travail important.

### Un souci ?
- *Une nouvelle version n'apparaît pas* : forcez le rechargement (`Ctrl + F5`), le navigateur garde parfois l'ancienne page en cache.
- *Le terrain est mal cadré* : bouton **« ⟲ Terrain »**.

---

## 📄 Licence

Distribué sous licence [MIT](./LICENSE). Projet indépendant, non affilié à One Page Rules.
