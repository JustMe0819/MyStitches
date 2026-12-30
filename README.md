# MyStitches

Une petite appli gratuite, ton carnet de crochet, en deux parties :

- **Tapisserie** : tu importes l'image d'un schéma en grille, et l'appli te dit où tu en es, rang par rang.
- **Tutos** : tu colles le lien d'un tuto YouTube de crochet, ou un patron écrit (texte, lien d'un site, photo d'une page), et l'appli le transforme en étapes à cocher.

Et une **galerie** pour garder en photo tes ouvrages finis.

**Utiliser l'appli :** https://justme0819.github.io/MyStitches/

L'appli existe en **français et en anglais** (bouton FR / EN sur l'accueil). Ce choix ne change pas la langue des étapes des tutos, qui se règle à part.

Sur l'accueil, un petit bilan (temps de crochet, rangs et étapes faits, ouvrages finis) ouvre une page de **statistiques** : temps des 7 derniers jours, jours de suite, séances, temps par ouvrage…

## Partie Tapisserie

- Lit une image de grille (JPG ou capture d'écran) et la transforme en schéma, avec un écran pour corriger les cases si besoin.
- Pour chaque rang : le sens de lecture (inversé automatiquement un rang sur deux), les séries de mailles (« 12 A, 5 B… »), le total, et une alerte avant chaque changement de couleur.
- Des croix pour suivre ta progression : tu coches une case, une série ou un rang entier, avec un bouton pour annuler.
- Un chrono optionnel, qui se cumule par projet.
- Plusieurs projets, une recherche par nom, et la sauvegarde d'un projet en texte.
- Zoom avec les boutons + et −, ou en **pinçant** la grille avec deux doigts. Les boutons sont transparents et passent de l'autre côté quand ta maille est dessous.
- **Refaire ce projet** (menu ⋯) : une copie toute neuve du même schéma, l'original reste intact.
- Elle marche **sans réseau** une fois installée.

## Partie Tutos

### Tuto vidéo

- Colle le lien d'une vidéo YouTube **publique** : l'IA Gemini de Google la regarde et écrit les étapes (en 1 à 3 minutes en général).
- Les étapes sont rangées par partie (Carapace, Tête, Corps…), avec pour chacune un bouton ▶ qui fait avancer la vidéo au bon moment.
- La vidéo peut s'afficher directement en haut du tuto (bouton « ▶ Vidéo ») et reste visible pendant que tu fais défiler les étapes.
- Un compteur de tours pour les étapes du type « Tours 5 à 12 », et des notes perso sur chaque étape.
- Au choix : **français ou anglais**, et **phrases ou abréviations** (« Tr 2 : 1 ml, 10 aug B, 1 mc (20) » ou « Rnd 2: ch 1, 10 dc inc, sl st (20) »). Le choix par défaut se règle dans **Réglages**, et se change à tout moment sur un tuto.
- Des cases à cocher avec bouton Annuler, un chrono comme pour la tapisserie, et un menu pour corriger les étapes (l'IA peut se tromper : garde la vidéo à côté).
- Sauvegarde d'un tuto en texte, et copie des étapes en texte lisible pour tes notes.
- Une fois écrit, un tuto se consulte **sans réseau**. Il faut du réseau seulement pour analyser une vidéo ou changer de langue.

### Tuto écrit

Dans « Nouveau tuto », choisis **Tuto écrit**, puis :

- **Coller le texte** d'un patron : Gemini le range en étapes et en parties. Ou bien « Découper sans Gemini » : une ligne devient une étape, et une ligne comme « Tête : » commence une partie.
- **Lien d'un site** : Gemini lit la page du patron. Ça marche avec les patrons gratuits affichés sur une page web, pas avec les pages qui demandent de se connecter, les patrons payants ni les PDF (dans ce cas, copie le texte).
- **Photo d'une page** (livre, magazine, feuille), jusqu'à 6 pages.

Le lien du site et le nom de la créatrice ou du créateur restent affichés en bas du tuto.

### Pour tous les tutos

- **Parties en plusieurs exemplaires** (2 oreilles, 4 nageoires…) : touche le titre d'une partie pour choisir ×2, ×3… L'en-tête affiche « Oreille 1/2 ». Quand tu coches la dernière étape du premier exemplaire, les étapes de la partie se décochent pour le suivant (tes notes restent), et « Annuler » revient en arrière. Gemini repère tout seul les « fais 2 bras ».
- **Refaire ce tuto** (menu ⋯) : une copie à zéro, avec tes notes, sans repasser par Gemini.

### La clé Gemini (gratuite)

Pour analyser les vidéos et les patrons écrits, chaque personne utilise **sa propre clé Gemini**, gratuite :

1. Ouvre https://aistudio.google.com/apikey avec ton compte Google.
2. Crée une clé (« Create API key »).
3. Colle-la dans l'appli (Tutos, puis Réglages).

La clé reste sur ton appareil et n'est jamais incluse dans la sauvegarde. La version gratuite de Gemini permet **un nombre limité d'analyses par jour**. Si la limite est atteinte, rien n'est perdu : réessaie le lendemain (le compteur repart vers 9 h, heure de Paris). Tes limites exactes sont visibles dans AI Studio. Avec la version gratuite, Google peut utiliser les demandes pour améliorer ses produits.

## Ta galerie

Quand tu finis un ouvrage, après les confettis, l'appli te propose de le **prendre en photo**. Tu peux aussi ajouter une photo depuis le menu ⋯ d'un projet ou d'un tuto, ou avec « Ajouter » dans **Ma galerie** (sur l'accueil). La galerie montre tes photos avec la date et le temps passé, et un bouton **Partager**. Des badges récompensent ta première photo et les suivantes.

Les photos sont gardées sur ton appareil. Elles ne sont pas dans la sauvegarde texte, mais avec un compte elles se synchronisent avec tes autres appareils.

## Ton profil

Touche ton avatar, en haut à droite de l'accueil, pour ouvrir **Mon profil** : ton prénom (affiché sur l'accueil), ton avatar ou ta propre photo (que tu recadres comme tu veux), la **couleur de l'appli** (forêt, rose, lavande, océan, terracotta ou prune), le **mode sombre** (auto, clair ou sombre), la langue, ton compte et la sauvegarde.

## Ton parcours

Dans Mon profil, l'onglet **Parcours** rend le crochet un peu plus motivant :

- **un niveau**, qui monte avec tes minutes de crochet, tes rangs, tes étapes et tes ouvrages finis. Chaque niveau porte le nom d'un point, de « Pelote neuve » à « Chef-d'œuvre » ;
- **un objectif perso**, par jour ou par semaine, avec une barre qui se remplit toute seule grâce au chrono ;
- **un défi de la semaine**, choisi parmi 20 défis : il change chaque lundi, c'est le même pour tout le monde, et il explique toujours pourquoi il est utile ;
- **des badges** à débloquer (première maille, 7 jours de suite, mille mailles…), avec des confettis à chaque nouveau.
- **des Légendes**, des badges dorés pour les mordu·es et les projets géants : 10 000 à 250 000 mailles, 1 000 rangs, 100 jours de suite, 500 heures, tapisserie de plus de 20 000 mailles… Les niveaux n'ont pas de plafond.

## Compte (facultatif)

Dans Mon profil (ou « Synchroniser avec un compte » sur l'accueil), tu peux de te connecter avec **Google** ou avec un **e-mail et un mot de passe**. Tes projets, tes tutos et ton profil se synchronisent alors tout seuls entre tes appareils dès que tu as du réseau. Sans compte, l'appli marche exactement pareil, tout reste sur ton appareil.

- **Ce qui est enregistré** : ton adresse e-mail, tes projets et tes tutos (progression, notes, chrono), et les photos de ta galerie. Ta clé Gemini n'est jamais envoyée.
- **Où** : chez Google (Firebase, base de données en Europe). Chaque personne ne peut lire que ses propres données (règles Firestore).
- **Supprimer** : la page « Mon profil » permet de supprimer ton compte et toutes ses données à tout moment. Tes projets restent alors sur ton appareil.

## L'installer sur ton téléphone

- **Android (Chrome)** : ouvre le lien, attends quelques secondes, puis menu ⋮ et « Installer l'application ».
- **iPhone (Safari)** : bouton Partager, puis « Sur l'écran d'accueil » (je n'ai pas pu le tester sur iPhone).

Ouvre-la une première fois avec du réseau pour que tout soit mis en mémoire.

## Tes projets restent chez toi

Sans compte, il n'y a ni serveur ni inscription : tes projets et tes tutos sont enregistrés **uniquement sur ton appareil**, dans le navigateur. Personne d'autre ne les voit, et les projets de la personne qui a mis l'appli en ligne ne sont pas dans ce dépôt : chaque personne démarre avec sa propre appli vide. Seule exception : pour analyser une vidéo ou un patron écrit, son lien, son texte ou sa photo est envoyé à Gemini (Google).

Conséquence, sans compte : si tu changes de téléphone ou si tu effaces les données du navigateur, tes projets disparaissent. Utilise le bouton **Sauvegarde** pour copier ton texte de sauvegarde (projets et tutos) et le garder ailleurs.

## Pourquoi il y a déjà un papillon ?

C'est un **projet d'exemple**, pour que tu puisses essayer la partie Tapisserie tout de suite, sans avoir d'image sous la main (grille de 80 × 84 cases, 2 couleurs).

Ce schéma n'a pas été créé par l'autrice de l'appli : il a été trouvé sur internet (il porte un filigrane du réseau Xiaohongshu) et il appartient à son auteur ou autrice. Il n'est là que pour la démonstration.

- Tu n'en veux pas ? Dans « Tapisseries », touche ⋯ puis « Supprimer ce projet ». Il ne reviendra pas.
- Tu es l'auteur ou l'autrice et tu souhaites qu'il soit retiré ? Ouvre une « issue » sur ce dépôt, il sera enlevé.

## Limites actuelles

- L'import de schéma marche bien sur une **image de grille propre** (JPG ou capture). La photo d'un schéma imprimé, prise de travers, n'est pas gérée.
- Il a surtout été testé sur des schémas à 2 couleurs. Vérifie toujours le résultat à l'écran de vérification avant de commencer.
- Les étapes des tutos sont écrites par une IA : elles peuvent contenir des erreurs, surtout sur les nombres de mailles.
- La synchronisation entre appareils demande un compte (facultatif) ; sinon, passe par la sauvegarde en texte.

## Mettre à jour l'appli installée

Pas besoin de la désinstaller : quand une nouvelle version est en ligne, ouvre l'appli, et au bout de quelques secondes un bandeau « Une nouvelle version de MyStitches est prête » apparaît. Touche **Mettre à jour**. Si le bandeau n'apparaît pas, ferme complètement l'appli (en la retirant des applis récentes), puis rouvre-la.

## Pour mettre à jour l'appli (mainteneuse)

Remplace les fichiers modifiés dans le dépôt (en général `index.html` et `sw.js`). Change le numéro de version dans `sw.js` (`tapisserie-v27`, puis `v28`…) à chaque mise à jour : c'est ce qui déclenche le bandeau de mise à jour sur les téléphones.
