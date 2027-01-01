# Comment modifier le site (sans rien casser)

Tout est dans ce dossier. Ouvrez un fichier avec un éditeur de texte (TextEdit en « texte brut », VS Code, ou l'éditeur en ligne de votre hébergeur). Faites « Rechercher / Remplacer » (Cmd+F puis Cmd+Option+F).

## Les 10 changements les plus courants

1. **Changer une phrase** : cherchez-la (par exemple « Reprenez votre »), modifiez-la, enregistrez. Ne touchez pas aux signes `<` et `>`.
2. **Changer l'e-mail** : remplacez `contact@lelanproaufeminin.com` partout (il se trouve dans toutes les pages).
3. **Changer le téléphone** : remplacez `07 78 19 54 39` et `+33778195439` partout.
4. **Changer le lien de rendez-vous** : remplacez `https://calendly.com/bertrand-stephanie/nouvelle-reunion` partout.
5. **Changer une photo** : mettez la nouvelle image dans le dossier `images/` avec **le même nom** que l'ancienne (même extension). Rien d'autre à faire.
6. **Changer une couleur** : dans `style.css`, en haut du bloc `#ep`, modifiez la valeur voulue (`--b` bordeaux, `--cu` cuivre, `--or` or, `--cr` crème).
7. **Modifier ou ajouter un avis** : dans `index.html` et `qui-suis-je.html`, cherchez `class="card rv"`. Chaque avis est un bloc complet à copier ou supprimer.
8. **Modifier la FAQ** : dans `faq.html`, cherchez `<details`. Chaque question est un bloc `<details>…</details>`.
9. **Compléter les mentions légales** : cherchez `à compléter` dans `mentions-legales.html`, `confidentialite.html` et `cgu.html`. Les zones jaunes sont à remplir ou à supprimer.
10. **Ajouter une page** : copiez `faq.html` sous un nouveau nom, modifiez le contenu, ajoutez le lien dans le menu des autres pages, et ajoutez l'adresse dans `sitemap.xml`.

## Vérifier avant de mettre en ligne
- Ouvrez `index.html` dans Chrome (double-clic) et cliquez sur chaque lien du menu.
- Cherchez le texte `à compléter` : il ne doit plus apparaître.
- Testez le site sur téléphone après la mise en ligne.

## Règle d'or
Gardez toujours une **copie du dossier** avant de modifier. Si quelque chose casse, remettez la copie.
