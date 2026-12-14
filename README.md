# MyStitches

Une petite appli gratuite, ton carnet de crochet, en deux parties :

- **Tapisserie** : tu importes l'image d'un schéma en grille, et l'appli te dit où tu en es, rang par rang.
- **Tuto vidéo** : tu colles le lien d'un tuto YouTube de crochet, et l'appli le transforme en étapes écrites à cocher, avec le moment de la vidéo pour chacune.

**Utiliser l'appli :** https://justme0819.github.io/MyStitches/

L'appli existe en **français et en anglais** (bouton FR / EN sur l'accueil). Ce choix ne change pas la langue des étapes des tutos, qui se règle à part.

Sur l'accueil, un petit bilan (temps de crochet, rangs et étapes faits, ouvrages finis) ouvre une page de **statistiques** : temps des 7 derniers jours, jours de suite, séances, temps par ouvrage…

## Partie Tapisserie

- Lit une image de grille (JPG ou capture d'écran) et la transforme en schéma, avec un écran pour corriger les cases si besoin.
- Pour chaque rang : le sens de lecture (inversé automatiquement un rang sur deux), les séries de mailles (« 12 A, 5 B… »), le total, et une alerte avant chaque changement de couleur.
- Des croix pour suivre ta progression : tu coches une case, une série ou un rang entier, avec un bouton pour annuler.
- Un chrono optionnel, qui se cumule par projet.
- Plusieurs projets, une recherche par nom, et la sauvegarde d'un projet en texte.
- Elle marche **sans réseau** une fois installée.

## Partie Tuto vidéo

- Colle le lien d'une vidéo YouTube **publique** : l'IA Gemini de Google la regarde et écrit les étapes (en 1 à 3 minutes en général).
- Les étapes sont rangées par partie (Carapace, Tête, Corps…), avec pour chacune un bouton ▶ qui fait avancer la vidéo au bon moment.
- La vidéo peut s'afficher directement en haut du tuto (bouton « ▶ Vidéo ») et reste visible pendant que tu fais défiler les étapes.
- Un compteur de tours pour les étapes du type « Tours 5 à 12 », et des notes perso sur chaque étape.
- Au choix : **français ou anglais**, et **phrases ou abréviations** (« Tr 2 : 1 ml, 10 aug B, 1 mc (20) » ou « Rnd 2: ch 1, 10 dc inc, sl st (20) »). Le choix par défaut se règle dans **Réglages**, et se change à tout moment sur un tuto.
- Des cases à cocher avec bouton Annuler, un chrono comme pour la tapisserie, et un menu pour corriger les étapes (l'IA peut se tromper : garde la vidéo à côté).
- Sauvegarde d'un tuto en texte, et copie des étapes en texte lisible pour tes notes.
- Une fois écrit, un tuto se consulte **sans réseau**. Il faut du réseau seulement pour analyser une vidéo ou changer de langue.

### La clé Gemini (gratuite)

Pour analyser les vidéos, chaque personne utilise **sa propre clé Gemini**, gratuite :

1. Ouvre https://aistudio.google.com/apikey avec ton compte Google.
2. Crée une clé (« Create API key »).
3. Colle-la dans l'appli (Tuto vidéo, puis Réglages).

La clé reste sur ton appareil et n'est jamais incluse dans la sauvegarde. La version gratuite de Gemini permet **un nombre limité d'analyses par jour**. Si la limite est atteinte, rien n'est perdu : réessaie le lendemain (le compteur repart vers 9 h, heure de Paris). Tes limites exactes sont visibles dans AI Studio. Avec la version gratuite, Google peut utiliser les demandes pour améliorer ses produits.

## L'installer sur ton téléphone

- **Android (Chrome)** : ouvre le lien, attends quelques secondes, puis menu ⋮ et « Installer l'application ».
- **iPhone (Safari)** : bouton Partager, puis « Sur l'écran d'accueil » (je n'ai pas pu le tester sur iPhone).

Ouvre-la une première fois avec du réseau pour que tout soit mis en mémoire.

## Tes projets restent chez toi

Il n'y a ni compte, ni serveur. Tes projets et tes tutos sont enregistrés **uniquement sur ton appareil**, dans le navigateur. Personne d'autre ne les voit, et les projets de la personne qui a mis l'appli en ligne ne sont pas dans ce dépôt : chaque personne démarre avec sa propre appli vide. Seule exception : pour analyser une vidéo, son lien est envoyé à Gemini (Google).

Conséquence : si tu changes de téléphone ou si tu effaces les données du navigateur, tes projets disparaissent. Utilise le bouton **Sauvegarde** pour copier ton texte de sauvegarde (projets et tutos) et le garder ailleurs.

## Pourquoi il y a déjà un papillon ?

C'est un **projet d'exemple**, pour que tu puisses essayer la partie Tapisserie tout de suite, sans avoir d'image sous la main (grille de 80 × 84 cases, 2 couleurs).

Ce schéma n'a pas été créé par l'autrice de l'appli : il a été trouvé sur internet (il porte un filigrane du réseau Xiaohongshu) et il appartient à son auteur ou autrice. Il n'est là que pour la démonstration.

- Tu n'en veux pas ? Dans « Tapisseries », touche ⋯ puis « Supprimer ce projet ». Il ne reviendra pas.
- Tu es l'auteur ou l'autrice et tu souhaites qu'il soit retiré ? Ouvre une « issue » sur ce dépôt, il sera enlevé.

## Limites actuelles

- L'import de schéma marche bien sur une **image de grille propre** (JPG ou capture). La photo d'un schéma imprimé, prise de travers, n'est pas gérée.
- Il a surtout été testé sur des schémas à 2 couleurs. Vérifie toujours le résultat à l'écran de vérification avant de commencer.
- Les étapes des tutos sont écrites par une IA : elles peuvent contenir des erreurs, surtout sur les nombres de mailles.
- Pas de synchronisation entre appareils : passe par la sauvegarde en texte.

## Pour mettre à jour l'appli (mainteneuse)

Remplace les fichiers modifiés dans le dépôt (en général `index.html` et `sw.js`). Change le numéro de version dans `sw.js` (`tapisserie-v14`, puis `v15`…) à chaque mise à jour, sinon les téléphones gardent l'ancienne version.
