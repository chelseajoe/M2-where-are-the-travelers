# Where are the Travelers?

A board-game map for Unit 7 (On the Go), Part A.

## Put it on GitHub Pages
1. Make a new repository (or open your existing one) and upload everything in this folder: `index.html`, `README.md`, and the `travelers/` and `scans/` folders. Keep the folders exactly as they are.
2. In the repository, open **Settings → Pages**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and save.
3. After a minute the game is live at `https://<your-username>.github.io/<repository-name>/`.

## Classes
- Use the **Class** menu at the top to switch classes. Every class starts with the same 4 travelers at the airport.
- **Teacher tools** lets you rename a class, add a class, or reset a class's game.
  Names and game progress are saved in the browser you use.

## Student travelers
- Student travelers live in the `CLASSES` list at the top of the script in `index.html`.
- **M2/10** has 27 travelers. In **Explore map**, tap **All travelers**, then use ◀ ▶ or the arrow keys to go through them in card-number order.
- Each card shows who made it ("Made by …"), taken from the name on the scan.
- Each student’s files are in `travelers/<class>/` and `scans/<class>/`:
  - `name-drawing.jpg`: the whole drawing box from the card
  - `name.png`: the traveler cut out as a sticker (only when the drawing has a clear person or character)
  - `name-face.png`: the round avatar crop (same students as `name.png`)
  - `scans/<class>/name.jpg`: the scanned card
- A student with no `image` gets a colored letter badge and appears in the scene as a postcard of their drawing. (Every M2/10 student has an `image` now.)
- Send the scanned cards for another class to Claude with the class name, and it will add them the same way.

## Changing a traveler in the code
Open `index.html` on GitHub (click the file, then the ✏️ pencil), find the student in the `CLASSES` list near the top of the script, change the text between the quotes, and commit. The live game updates for everyone in about a minute.

- `name`: the traveler’s name. `by`: the student who made the card. `no`: the card number (sets the order).
- `dest`: `'lake'`, `'river'`, `'forest'` or `'desert'`.
- `flag`: `'th'` Thailand, `'kr'` South Korea, `'gb-eng'` England, `'gb'` United Kingdom, `'us'` United States, `'jp'` Japan, `'cn'` China, `'vn'` Vietnam, `'la'` Laos, `'id'` Indonesia, `'de'` Germany, `'fr'` France, `'it'` Italy, `'cl'` Chile. Leave it out for no flag.
- `blanks`: the card’s sentences: `age`, `from`, `love1`, `love2`, `dislike`, `activity`, `bag1`, `bag2`, `because`, `extra` (the challenge sentence). A blank you leave out is skipped on the card.
- Keep each piece of text inside its quotes. For an apostrophe inside the text, use the curly one (’), not the straight one (').
