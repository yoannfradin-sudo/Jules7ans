# Invitation 7 ans : mode d'emploi

## Contenu du dossier

```
index.html            le site (texte, animations, formulaire)
assets/affiche.jpg    ton affiche
assets/musique.mp3    À AJOUTER : ta musique
assets/teaser.mp4     OPTIONNEL : ta vidéo IA (la section « Bande-annonce » apparaît toute seule)
```

## 1. Personnaliser les infos

Ouvre `index.html` dans un éditeur de texte (VS Code, Notepad++…) et cherche le bloc `À PERSONNALISER`, vers la fin du fichier :

| Champ | Exemple |
|---|---|
| `prenom` | `"Léo"` |
| `date` | `"2027-01-16T14:30"` (début de la fête) |
| `fin` | `"18:00"` |
| `lieu`, `adresse` | le lien « Ouvrir le plan » se construit depuis l'adresse |
| `reponseAvant` | `"10 janvier"` |
| `contactNom`, `contactTel` | affichés en bas de page et en cas d'erreur d'envoi |
| `programme`, `aPrevoir` | listes libres |
| `musiqueDebut` | démarre la musique à X secondes (ex. `32` pour partir directement sur le refrain) |
| `bpm` | tempo des lasers quand l'analyse audio n'est pas possible |

Pense aussi à remplacer `TON-SITE.netlify.app` dans la balise `og:image` en haut du fichier, une fois l'adresse connue : c'est l'image qui s'affiche quand tu partages le lien sur WhatsApp ou par SMS.

## 2. Ajouter la musique

Dépose ton fichier sous le nom `assets/musique.mp3`. Sans fichier, le site fonctionne quand même, sans son, et les animations tournent au tempo `bpm`.

* Un extrait de 1 à 2 minutes en boucle suffit. Vise moins de 3 Mo pour que la page se charge vite sur un téléphone.
* Pour couper et alléger un morceau (avec ffmpeg) :
  `ffmpeg -ss 30 -t 90 -i morceau.mp3 -af "afade=t=in:d=2,afade=t=out:st=88:d=2" -b:a 128k musique.mp3`
  (cela démarre à 30 s, garde 90 s, ajoute un fondu et encode à 128 kb/s). Audacity fait la même chose à la souris.
* La musique ne démarre qu'après le clic sur le bouton « Entrer » : les navigateurs bloquent le son automatique, c'est le rôle de l'écran de démarrage.
* Les lasers, l'égaliseur et les dalles suivent les basses du morceau une fois le site en ligne (en `https://`). Si tu ouvres le fichier en local (`file://`), ils suivent le tempo `bpm`.
* Un morceau du commerce est protégé par le droit d'auteur : garde le lien privé, envoyé seulement aux familles invitées.

## 3. Recevoir les réponses

Le formulaire demande : `presence` (oui/non), `enfant`, `telephone`, `allergies`, `message`, plus `date_reponse` ajoutée automatiquement.

Le réglage se fait dans le bloc `À PERSONNALISER` d'`index.html` / `index-v2.html`, champ `rsvp`.

### Option A : GitHub Pages + Formspree (recommandé, réglé par défaut)

GitHub Pages n'héberge que des pages fixes : il ne sait pas recevoir un formulaire. Formspree reçoit les réponses à sa place et te les envoie par e-mail.

1. Crée un compte gratuit sur **formspree.io** avec l'adresse e-mail où tu veux recevoir les réponses, et confirme-la.
2. Clique sur **+ New Form**, nomme-le « Anniversaire », valide.
3. Formspree affiche une adresse du type `https://formspree.io/f/abcdwxyz`. Copie-la dans `formspree: "…"` (à la place de `https://formspree.io/f/XXXXXXXX`).
4. Publie le site (voir plus bas), puis envoie-toi une réponse de test depuis ton téléphone. La toute première fois, Formspree peut te demander de confirmer le formulaire par e-mail.
5. Chaque réponse arrive par e-mail avec un objet du type « Anniversaire Jules : Léo vient ». Tu les retrouves aussi toutes dans le tableau de bord Formspree, exportables en CSV.

**Recevoir sur 2 adresses :** dans formspree.io/account, ajoute la seconde adresse (« Linked emails », 2 maximum en gratuit) et confirme-la depuis sa boîte mail. Puis, dans le formulaire → **Workflow** → Actions → **+ Add New → Email**, choisis cette seconde adresse. Si Formspree refuse un second envoi par e-mail, crée plutôt dans Gmail un transfert automatique (filtre sur l'expéditeur Formspree → « Transférer à »).

L'offre gratuite est limitée en nombre de réponses par mois (une cinquantaine au moment de l'écriture : vérifie sur leur page des tarifs), largement assez pour un anniversaire.

### Option B : GitHub Pages + Google Sheets (les réponses dans un tableau)

1. Crée un Google Sheets vide, puis **Extensions → Apps Script**.
2. Remplace le code par :
   ```js
   function doPost(e) {
     const sh = SpreadsheetApp.getActiveSpreadsheet().getSheets()[0];
     const cols = ["date_reponse", "presence", "enfant", "telephone", "allergies", "message"];
     if (sh.getLastRow() === 0) sh.appendRow(cols);
     sh.appendRow(cols.map(c => e.parameter[c] || ""));
     return ContentService.createTextOutput("ok");
   }
   ```
3. **Déployer → Nouveau déploiement → Application Web**. Exécuter en tant que : *Moi*. Accès : *Tout le monde*. Autorise l'accès quand Google le demande.
4. Copie l'adresse qui se termine par `/exec` dans `sheets: "…"` et mets `rsvp: "sheets"`.
5. Teste une réponse : une ligne doit apparaître dans le tableau. Dans ce mode, le site ne peut pas vérifier que l'envoi a réussi : fais bien ce test.

### Publier sur GitHub Pages

1. Crée un dépôt sur github.com (par ex. `anniv-7-ans`). Mets-le en **Public** : GitHub Pages gratuit l'exige pour un compte personnel. Le code (et donc ton numéro de contact) sera lisible par quiconque trouve le dépôt.
2. **Add file → Upload files** : glisse le contenu du dossier `site` (pas les captures `Screenshot_…jpg` ni le dossier `kling` si tu ne veux pas les publier). La version que tu veux montrer doit s'appeler `index.html`.
3. **Settings → Pages** → Source : *Deploy from a branch*, branche `main`, dossier `/ (root)` → Save.
4. Après une minute, le site est en ligne à `https://TON-PSEUDO.github.io/anniv-7-ans/`. Mets cette adresse dans la balise `og:image` en haut du fichier.

### Option C : Netlify (sans service externe)

Passe `rsvp: "netlify"`, puis :

1. Crée un compte gratuit sur netlify.com.
2. Va sur **app.netlify.com/drop** et glisse-dépose le dossier entier.
3. Dans le site → **Project configuration → Forms** : active la détection des formulaires (« Enable form detection »), puis redéploie le dossier une fois.
4. Les réponses arrivent dans l'onglet **Forms → rsvp**. Tu peux activer une notification par e-mail à chaque réponse (Forms → Form notifications).
5. Tu peux renommer l'adresse (Site configuration → Change project name), par exemple `anniv-leo-7ans.netlify.app`.

### Option D : e-mail de l'invité (dépannage)

Passe `rsvp: "mailto"` et renseigne `email` : la réponse ouvrira alors la messagerie de l'invité. C'est moins fiable, car beaucoup de téléphones n'ont pas de messagerie configurée.

## 4. Créer des vidéos avec une IA gratuite

### Outils

| Outil | Gratuit ? | Pour quoi |
|---|---|---|
| **Kling AI** (kling.ai) | crédits gratuits, filigrane, 720p | le plus beau rendu « cinéma » pour animer l'affiche |
| **Dreamina / CapCut** | crédits gratuits récurrents | image → vidéo + montage + musique au même endroit |
| **Hailuo (MiniMax)** | crédits gratuits | bonne alternative à comparer |
| **Wan 2.2 en local** (ComfyUI) | totalement gratuit, open source (Apache 2.0) | sur ton PC : la version 5B tourne avec 8 Go de VRAM. Aucune photo ne quitte la maison |

**Photos d'enfants :** les services en ligne gratuits se réservent souvent le droit de réutiliser ce que tu envoies. Pour les photos de ton fils, Wan 2.2 en local est l'option la plus sûre. Sinon, lis les conditions d'utilisation avant d'envoyer la photo.

Certains services refusent aussi les images où figurent des personnalités ou des marques connues. Si une génération est bloquée, recadre l'affiche sur l'enfant, les lasers et le « 7 ».

### Méthode

1. Pars de l'affiche comme **première image** (mode image → vidéo).
2. Génère plusieurs clips courts (5 s) plutôt qu'un long.
3. Assemble-les dans CapCut ou DaVinci Resolve (gratuits), ajoute la musique, puis exporte en MP4 H.264 en 720p ou 1080p.
4. Enregistre le résultat sous `assets/teaser.mp4` : la vidéo est jouée sans le son (la musique du site continue par-dessus).

### Prompts prêts à l'emploi (en anglais, les modèles les comprennent mieux)

**1. L'affiche prend vie (format portrait 2:3 ou 9:16)**
> Neon retro-futuristic birthday poster comes alive. Laser beams in cyan and magenta sweep slowly across a starry purple sky, the mirror disco ball rotates and sparkles, the neon number 7 flickers on then glows steadily, the LED dance floor tiles light up in rhythm. Slow cinematic camera push-in. The two boys keep their exact faces, they smile, the younger boy points at the camera. Smooth motion, 24 fps.

**2. Reflets sur le casque chromé**
> Close-up of a chrome robot helmet held under a boy's arm, neon light reflections glide across the visor, light sparkles, gentle camera orbit, dark background with purple haze and laser beams, cinematic, shallow depth of field.

**3. Le « 7 » en néon (pour l'intro ou la fin)**
> A giant neon number 7 outlined in cyan and magenta powers on with electric flickers in a dark space, then pulses to a beat, laser beams fan out behind it, reflective black floor, glitter particles, cinematic.

**4. Piste de danse (boucle de fond)**
> Top-down view of an illuminated LED dance floor, square tiles lighting up in cyan, magenta and violet patterns to a disco beat, light fog, seamless loop.

**Prompt négatif (Wan / ComfyUI) :**
> distorted face, deformed hands, extra fingers, warped text, flicker, blurry, low quality, watermark
