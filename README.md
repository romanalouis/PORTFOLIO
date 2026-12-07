# Portfolio — Louis Romaña
Bonjour
Site statique FR/EN : accueil avec les projets, puis CV interactif (`#cv`).
GitHub le **vérifie et le publie automatiquement** à chaque modification (GitHub Actions + GitHub Pages). Il n'y a pas de dossier `assets`.

## Fichiers

| Fichier | Rôle | Tu le modifies ? |
|---|---|---|
| `data.js` | Textes, projets (`PROJECTS`), parcours (`CV`) | **Oui, c'est ici que tu travailles** |
| `app.js` | Logique : accueil, CV, simulateur TVC, post-it, vidéos | Rarement |
| `style.css` | Mise en page et styles | Rarement |
| `media.js` | Photo, diapositives TIPE, PDF, certificats (en base64) | Rarement |
| `index.html` | Squelette de la page | Non |
| `.github/workflows/pages.yml` | Vérification + déploiement automatique | Non |
| `.nojekyll` | Évite le retraitement par Jekyll | Non |

## Mise en ligne (une seule fois)

1. Crée un dépôt **public** sur https://github.com (nom conseillé : `ton-pseudo.github.io`).
2. Envoie tous les fichiers du dossier, **y compris `.github`** (*Add file > Upload files*, puis glisse le contenu du dossier).
   Si ton navigateur ne dépose pas le dossier `.github`, crée-le à la main : *Add file > Create new file*, tape `.github/workflows/pages.yml` comme nom et colle le contenu du fichier.
3. Va dans **Settings > Pages** et choisis **Source : GitHub Actions**.
4. Onglet **Actions** : le déploiement se lance (si besoin, clique sur *Run workflow*). Après 1 à 2 minutes, l'adresse du site apparaît dans *Settings > Pages*.

Ensuite, à chaque modification validée (*commit*) sur `main`, GitHub vérifie la syntaxe des fichiers `.js` puis republie le site. Si la vérification échoue, l'ancienne version reste en ligne et l'erreur s'affiche dans l'onglet *Actions*.

## Modifier le site depuis GitHub

- Dans ton dépôt, appuie sur la touche **`.`** : l'éditeur en ligne s'ouvre. Modifie `data.js`, puis fais *Commit* : le site se met à jour tout seul.
- Ou ouvre `data.js` et clique sur l'icône crayon.

## Ajouter un projet

Dans `data.js`, cherche `const PROJECTS=[`, copie un bloc existant, colle-le avant le `];` qui ferme la liste, puis modifie-le. Une nouvelle section apparaît automatiquement.

```js
{id:"monprojet",when:"2027",
 c:{bg:"#111",fg:"#fff",st:"#000",cd:"#222",ac:"#ff5a1f",acfg:"#000"},   // couleurs de la section
 stage:"ph",                                                              // "ph" (zone vide), "video", "tvc" ou "pics"
 title:"Nom du projet",
 about:["Short presentation in English.","Courte présentation en français."],
 skills:["Skill 1","Skill 2"],
 why:["Why it is interesting.","Pourquoi c’est intéressant."],
 ph:["Text shown in the big area.","Texte de la grande zone."],
 stickers:[
  {i:"▶",t:["Watch the video","Voir la vidéo"],s:["YouTube","YouTube"],vid:"ID_YOUTUBE"},   // lit la vidéo dans une fenêtre
  {i:"◎",t:["Open","Ouvrir"],s:["Website","Site"],href:"https://..."}                       // simple lien
 ]}
```

- Les textes sont toujours donnés en paire `[anglais, français]`.
- `stage:"video"` : ajoute `src:"https://www.youtube.com/embed/ID"`, `yt:"https://www.youtube.com/watch?v=ID"` et `vt:["Watch…","Regarder…"]`.
- Un sticker avec `vid:"ID"` ouvre la vidéo dans une fenêtre (l'ID est ce qui suit `v=` dans le lien YouTube).
- Les images volumineuses vont dans `media.js` (voir la constante `MEDIA`) : convertis l'image en base64 puis référence-la avec `MEDIA.nom`.

## À faire / à vérifier

- Ajouter les deux post-it vidéo LSPACE (professeur d'astrophysique, interview ArianeGroup) avec `vid:"ID"` dans les `stickers` du bloc `id:"lspace"`.
- Les logos SolidWorks, Python, C++ et Google Workspace sont des dessins stylisés, pas les logos officiels.
- Les photos et le certificat de l'événement ISAE montrent d'autres personnes : vérifie que leur publication convient.
- Une fois le site en ligne, vérifie que les lecteurs YouTube se lancent dans la page.
