# ☕ Chez Lou v4 : guide pour ton iPhone

Tout se fait depuis ton téléphone. Le café tient dans un seul fichier : `index.html`.

---

## 1. Ton café en ligne

**Adresse du café :** https://peshawamohamednjt-lab.github.io/Tiktok-Live/

- Le code complet est rangé dans ton dépôt **Tiktok-Live-FR**.
- La version en ligne est servie depuis la branche **gh-pages** de ton dépôt **Tiktok-Live**. Ton code TikTok-Live-Connector, sur `ts-rewrite`, n'est pas touché.
- **Pour changer quelque chose**, ouvre une session Claude Code avec le dépôt **Tiktok-Live-FR** et dis ce que tu veux. Claude modifie, teste et remet en ligne.
- *Optionnel :* pour avoir l'adresse `…github.io/Tiktok-Live-FR/`, passe Tiktok-Live-FR en **public** (Settings → General → Danger Zone → Change visibility). Active ensuite **Settings → Pages → Deploy from a branch → main → / (root) → Save**. Si tu changes d'adresse, change aussi la Redirect URI dans ton app Spotify.

> ⚠️ Ne mets **jamais** ta clé Euler, ElevenLabs ou Spotify dans un fichier GitHub.
> Tes clés se collent **uniquement** dans le café, sur ton téléphone.

---

## 2. Vrai plein écran (sans les barres de Safari)

Sur iPhone, Safari ne laisse pas un site cacher ses barres. Il faut donc l'installer comme une app :

1. Ouvre l'adresse du café dans **Safari**.
2. Appuie sur **Partager** (carré avec flèche), puis **Sur l'écran d'accueil**, puis **Ajouter**.
3. Lance **Chez Lou** depuis l'icône : plus aucune barre, on ne voit que le café.

🔑 L'app de l'écran d'accueil et Safari ne partagent **pas** leurs réglages. Pour éviter de tout retaper :
- Dans Safari, va dans la régie → **Réglages** → **Copier mon code**.
- Dans l'app, va dans la régie → **Réglages** → **Coller un code**.

Ce code contient tes clés : ne l'envoie à personne.

---

## 3. Avant chaque live

1. Ouvre l'app **Chez Lou**.
2. Écris ton **pseudo TikTok** (sans @) et colle ta **clé Euler Stream**, puis **Connecter le chat**.
   - Attends le message 🟢 « Chat TikTok connecté ».
3. Choisis la musique (voir section 5).
4. Ensuite, au choix :
   - **⏳ Écran d'attente** : compte à rebours « le café ouvre bientôt », pendant que les gens arrivent.
   - **✨ Ouvrir le café** : grande intro (rideau qui monte, néons, caméra qui entre).
5. Dans TikTok, lance ton **LIVE** en **partage d'écran** (Diffusion de l'écran iOS) avec le son de l'appareil.

## 4. Pendant le live

- **Les boutons sont invisibles** : les spectateurs ne voient que le café.
- **Appui long d'1 seconde** n'importe où pour ouvrir la **régie**. Un petit cercle apparaît sous ton doigt.
  - Attention : la régie est visible dans le live tant qu'elle est ouverte. Ouvre-la vite et referme-la.
- Ce que fait Lou :
  - Elle **lit seulement les commentaires** à voix haute et y répond, puis prépare une boisson inventée pour la personne.
  - Les **cadeaux, likes, abonnements et partages** sont **visuels uniquement** : cartes animées, fête, feux d'artifice, néon arc-en-ciel, commande prioritaire, boisson rare ou légendaire… Lou ne les lit pas.
  - Si un message ne contient que des emojis, il déclenche une réaction 3D au lieu d'une commande.
- **Sondages** (onglet Sondages) : 9 sondages prêts avec de vrais effets (couleur du néon, accessoire de Lou, fête, musique…), ou un sondage perso. Les gens votent en écrivant **1, 2, 3 ou 4** dans le chat.
- **Pause** : écran « Petite pause · On revient vite » animé. Les messages restent dans la file. Puis **Reprendre**.
- **Terminer le live** : Lou dit au revoir, la caméra sort du café et le rideau descend. Puis l'écran de fin affiche les stats (boissons, likes, cadeaux, abonnés, durée) et les trophées (Mécène, Champion des likes, Meilleure tchatche).
- **Nouveau live** : remet tout à zéro pour la prochaine fois.

Il n'y a **pas de démo** : aucun faux client n'arrive tout seul. Les boutons **Tester** de la régie servent à vérifier un effet avant le live.

---

## 5. Musique (onglet DJ)

Choisis une source :

| Source | Comment ça marche | Droits d'auteur |
|---|---|---|
| **📻 Radio** | Musique générée en direct par l'app : Lo-fi cosy, Chill pop, House sunset, Club Lou, Jazz café. Elle suit le tempo et la fête. | ✅ Libre de droits, sans risque |
| **🎶 Mes sons** | Bouton **Ajouter des musiques** : choisis des fichiers audio dans l'app Fichiers. Playlist, suivant, aléatoire. | ⚠️ Selon les morceaux |
| **🎧 Spotify / app** | Lance ta musique dans Spotify (ou une autre app). Le son du café se mélange avec elle. | ⚠️ Risqué |

Le **nom de la musique** s'affiche en haut du live. Avec la radio et tes fichiers, c'est automatique. Tu peux aussi écrire un titre à la main dans **Titre affiché sur le live**.

> ⚠️ TikTok peut couper le son ou le live si tu diffuses de la musique commerciale (Spotify, fichiers MP3 d'artistes).
> La **Radio** du café est faite pour ça : 100 % sans risque.

### Afficher ta musique Spotify (optionnel)

1. Va sur **developer.spotify.com**, connecte-toi, puis **Create app**.
   - Nom au choix, coche **Web API**.
   - **Redirect URI** : copie l'adresse affichée dans la régie (onglet DJ → **Copier l'adresse**). Elle doit être **exactement identique**, avec le `/` final.
2. Copie le **Client ID** de l'app, colle-le dans la régie (onglet DJ → section Spotify), puis appuie sur **Connecter**.
3. Si Spotify refuse, va dans ton app Spotify Developer → **User Management** et ajoute l'e-mail de ton compte Spotify.

Le titre et l'artiste que tu écoutes s'affichent ensuite sur le live, avec la pochette.

---

## 6. La voix de Lou (onglet Voix)

- **Voix du téléphone** (gratuite) : pour une voix bien plus naturelle sur iPhone, va dans
  **Réglages → Accessibilité → Contenu énoncé → Voix → Français**, puis télécharge **Audrey (premium)** ou **Amélie (améliorée)**.
  Choisis-la ensuite dans la régie. Règle la vitesse et la hauteur, puis **Tester la voix**.
- **ElevenLabs** (voix studio, payant) : colle ta clé API ElevenLabs. Elle reste sur ton téléphone.
  Garde **Choix automatique (jeune voix féminine)** et le modèle **Flash v2.5** (le plus rapide).

---

## 7. En cas de souci

| Problème | Solution |
|---|---|
| Chat pas connecté | Vérifie ton pseudo (sans @). Ton live TikTok doit être **déjà lancé**. Vérifie ta clé Euler. |
| Pas de son | Touche l'écran une fois : iPhone bloque le son tant qu'on n'a pas touché. |
| Le café rame | Régie → Réglages → Qualité **Moyen** ou **Éco** (Auto baisse tout seul si besoin). |
| L'écran s'éteint | Le café garde l'écran allumé pendant le live. Sinon : Réglages → Luminosité → Verrouillage auto → Jamais. |
| Tout réinitialiser | Régie → Réglages → **Tout effacer sur cet appareil**. |
