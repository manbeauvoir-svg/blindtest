# Blind Test 🎵

Blind test à jouer à plusieurs, comme sur Kahoot. La télé ou l'ordinateur joue la musique et affiche les choix. Chaque joueur répond sur son téléphone.

**Thèmes :** dessins animés, films, séries et génériques TV, chansons (130 extraits).
Les extraits de 30 secondes viennent de Deezer et sont joués directement dans l'appli.

## Jouer

1. Sur l'ordinateur relié à la télé ou aux enceintes, ouvrir le site et cliquer sur **Animer une partie**.
2. Choisir les thèmes, le nombre d'extraits et le temps de réponse, puis cliquer sur **Ouvrir la salle**.
3. Les joueurs scannent le QR code ou tapent le code à 4 chiffres sur leur téléphone.
4. Cliquer sur **Lancer la partie**. La réponse est révélée quand tout le monde a répondu ou quand le temps est écoulé.

Une bonne réponse rapporte de 5 à 10 points selon la rapidité (10 si on répond tout de suite, 5 à la dernière seconde). Une mauvaise réponse ou une absence de réponse rapporte 0 point.

Si l'animateur recharge sa page par erreur, il peut cliquer sur **Animer une partie** puis sur **Reprendre la partie**.
Si un joueur recharge sa page, il revient automatiquement dans la partie.

## Réglages Firebase (à faire une seule fois)

Dans la [console Firebase](https://console.firebase.google.com/), ouvrir le projet **blindtest-32e6a** :

1. **Authentication** → *Commencer* → onglet *Sign-in method* → **Anonyme** → *Activer* → *Enregistrer*.
2. **Realtime Database** → onglet **Règles** → remplacer tout le texte par le contenu du fichier `database.rules.json` → *Publier*.

Ces règles empêchent un joueur de modifier les scores, de changer sa réponse après l'avoir envoyée ou de voir les réponses des autres.

## Ajouter des extraits

Dans `index.html`, la liste `TRACKS` contient une ligne par extrait :

```js
["films", "Titanic", 14552280],
```

- **le thème** : `dessins`, `films`, `series` ou `chansons` ;
- **la réponse affichée** : pour les chansons, écrire `Artiste — Titre`, avec un tiret long « — » ;
- **le numéro Deezer** : il se trouve à la fin de l'adresse du morceau sur deezer.com, par exemple `deezer.com/track/14552280`.

Les mauvaises réponses proposées sont tirées au hasard parmi les autres extraits du même thème.
