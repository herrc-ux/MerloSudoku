# Christmas Sudoku (web version)

The web build of the game, for a phone: a progressive web app (PWA). It is made by the project in
`../sudoku-christmas`; nothing here is written by hand.

## What is in here

* `index.*` - the game for the gift, which starts at zero points.
* `test/` - the same game with every look unlocked, for trying things out. It is **not** committed
  (see `.gitignore`), so it never goes online by accident. Do not hand out its address.
* `music/` - the nine music tracks (AAC). The page plays them itself; they are not in `index.pck`.
  The folder `test/music` has the same ones.
* `.nojekyll` - tells GitHub Pages to serve the files as they are.

## Putting it on GitHub Pages

1. Make a new **public** repository on GitHub (Pages is free for public repositories). The game will
   be at `https://<your name>.github.io/<repository>/`. Anybody can download what is in a public
   repository, the pictures and the music included.
2. In this folder:

   ```
   git init
   git add .
   git commit -m "Christmas Sudoku, web version"
   git branch -M main
   git remote add origin https://github.com/<your name>/<repository>.git
   git push -u origin main
   ```

   `index.pck` is about 28 MB and each of the nine music files about 2.7 MB, so no file is over the
   limit of GitHub.
3. On GitHub: Settings, Pages, "Deploy from a branch", branch `main`, folder `/ (root)`. After a
   minute or two the address works.
4. Open the address on the iPhone **in Safari**, tap the Share button, then "Add to Home Screen".
   Do it before playing: the home screen app keeps its own save, and the progress made in a Safari tab
   does not move over to it.

## Updating

Export again from the project (see its README, "Web version"), copy over the files here and push.
Every export of the 28 MB `index.pck` stays in the history of the repository for ever, so to keep the
repository small replace its history with one commit:

```
git add -A
git commit --amend -m "Christmas Sudoku, web version"
git push --force
```

A phone that has the app picks the new version up when the app has been closed completely and is
opened again (the service worker swaps its cache then), and it loads the whole game again (about
60 MB).

## Before printing the QR code

The QR code holds the address, so the address must be final: a card with a dead address cannot be
fixed. Test the code with the phone that is going to get it.
