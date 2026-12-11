# MyStitches

Une petite appli gratuite pour suivre une **tapisserie au crochet** à partir d'un schéma en grille : tu importes l'image du schéma, et l'appli te dit où tu en es, rang par rang.

**Utiliser l'appli :** https://justme0819.github.io/MyStitches/

## Ce qu'elle fait

- Lit une image de grille (JPG ou capture d'écran) et la transforme en schéma, avec un écran pour corriger les cases si besoin.
- Pour chaque rang : le sens de lecture (inversé automatiquement un rang sur deux), les séries de mailles (« 12 A, 5 B… »), le total, et une alerte avant chaque changement de couleur.
- Des croix pour suivre ta progression : tu coches une case, une série ou un rang entier, avec un bouton pour annuler.
- Un chrono optionnel, qui se cumule par projet.
- Plusieurs projets, une recherche par nom, et la sauvegarde d'un projet en texte.
- Elle marche **sans réseau** une fois installée.

## L'installer sur ton téléphone

- **Android (Chrome)** : ouvre le lien, attends quelques secondes, puis menu ⋮ et « Installer l'application ».
- **iPhone (Safari)** : bouton Partager, puis « Sur l'écran d'accueil » (je n'ai pas pu le tester sur iPhone).

Ouvre-la une première fois avec du réseau pour que tout soit mis en mémoire.

## Tes projets restent chez toi

Il n'y a ni compte, ni serveur. Tes projets sont enregistrés **uniquement sur ton appareil**, dans le navigateur. Personne d'autre ne les voit, et les projets de la personne qui a mis l'appli en ligne ne sont pas dans ce dépôt : chaque personne démarre avec sa propre appli vide.

Conséquence : si tu changes de téléphone ou si tu effaces les données du navigateur, tes projets disparaissent. Utilise le bouton **Sauvegarde** pour copier ton texte de sauvegarde et le garder ailleurs.

## Pourquoi il y a déjà un papillon ?

C'est un **projet d'exemple**, pour que tu puisses essayer l'appli tout de suite, sans avoir d'image sous la main (grille de 80 × 84 cases, 2 couleurs).

Ce schéma n'a pas été créé par l'autrice de l'appli : il a été trouvé sur internet (il porte un filigrane du réseau Xiaohongshu) et il appartient à son auteur ou autrice. Il n'est là que pour la démonstration.

- Tu n'en veux pas ? Dans « Mes projets », touche ⋯ puis « Supprimer ce projet ». Il ne reviendra pas.
- Tu es l'auteur ou l'autrice et tu souhaites qu'il soit retiré ? Ouvre une « issue » sur ce dépôt, il sera enlevé.

## Limites actuelles

- L'import marche bien sur une **image de grille propre** (JPG ou capture). La photo d'un schéma imprimé, prise de travers, n'est pas gérée.
- Il a surtout été testé sur des schémas à 2 couleurs. Vérifie toujours le résultat à l'écran de vérification avant de commencer.
- Pas de synchronisation entre appareils : passe par la sauvegarde en texte.

## Pour mettre à jour l'appli (mainteneuse)

Remplace `index.html` et `sw.js` dans le dépôt. Change le numéro de version dans `sw.js` (`tapisserie-v7`, puis `v8`…) à chaque mise à jour, sinon les téléphones gardent l'ancienne version.
