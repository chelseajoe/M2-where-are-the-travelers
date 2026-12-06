# Where are the Travelers?

A board-game map for Unit 7 (On the Go), Part A, with student travelers for M2/10 and M2/11.

## This is a single-file version
Every picture (stickers, faces, drawings and scans) is packed inside `index.html`, so the whole game is this one file. There are no picture folders to upload.

## Put it on GitHub Pages
1. In your repository, **Add file → Upload files**, and drag in `index.html` (and this `README.md`). If GitHub asks, replace the old files. Commit.
2. If you uploaded the old `travelers` and `scans` folders before, you can leave them or delete them; this version doesn't use them.
3. In **Settings → Pages**, choose **Deploy from a branch**, `main`, `/ (root)`, and save. The game is live at `https://<your-username>.github.io/<repository-name>/` after a minute.

## Using it
- Pick the class in the **Class** menu. In **Explore map**, tap **All travelers**, then use ◀ ▶ or the arrow keys to go through them in card-number order.
- Each card shows who made it ("Made by …", from the class roster) and the flag of the country on the card.

## Changing a traveler
The pictures are one very long line near the top of the script, so `index.html` is large (about 5 MB). GitHub's in-browser ✏️ editor may be slow or refuse to open a file this big. If it does, download the file, edit it on your computer in any text editor (search for `const CLASSES`), and upload it again.
- `name`: the traveler’s name. `by`: the student who made the card. `no`: the card number (sets the order).
- `dest`: `'lake'`, `'river'`, `'forest'` or `'desert'`.
- `flag`: `'th'` Thailand, `'kr'` South Korea, `'gb-eng'` England, `'gb'` United Kingdom, `'us'` United States, `'jp'` Japan, `'cn'` China, `'vn'` Vietnam, `'la'` Laos, `'id'` Indonesia, `'de'` Germany, `'fr'` France, `'it'` Italy, `'cl'` Chile, `'pt'` Portugal.
- `blanks`: the card’s sentences: `age`, `from`, `love1`, `love2`, `dislike`, `activity`, `bag1`, `bag2`, `because`, `extra` (the challenge sentence). A blank you leave out is skipped.
- Keep each piece of text inside its quotes. For an apostrophe inside the text, use the curly one (’), not the straight one (').
