# May we keep creating boldly — Admind holiday card

An interactive holiday card (SC01–SC04), built from the Cavalry file.
Click the orange shape to start, then scroll (or swipe on a phone).
Works on desktop and phones. Music starts with the first click and can be turned off with the button in the top right.

## Files

- `index.html` — the whole card (all code and animation data are inside this one file)
- `music.mp3` — the soundtrack (must stay in the same folder as `index.html`)
- `.nojekyll` — tells GitHub Pages to serve the files as they are

## Put it online with GitHub Pages

1. On github.com, create a new repository (for example `xmas-card`), set to **Public**.
2. On the repository page, click **Add file → Upload files**.
3. Drag in `index.html`, `music.mp3`, `README.md` and `.nojekyll` (unzip first — upload the files, not the zip).
   On a Mac, `.nojekyll` is hidden in Finder: press **Cmd + Shift + .** to show hidden files.
4. Click **Commit changes**.
5. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**,
   choose the branch **main** and the folder **/ (root)**, then click **Save**.
6. After a minute or two the card is live at `https://<your-username>.github.io/<repository-name>/`.

## Notes

- The text font (Archivo) loads from Google Fonts, so the card needs an internet connection.
- Open it through the GitHub Pages link (or any web server), not by double-clicking `index.html`;
  some browsers block the music when a page is opened straight from the disk.
- On iPhone, the tilt (parallax) effect asks for motion permission on the first tap.

## Putting the card on admindagency.com

Use `wordpress-embed.html`: copy its whole content into a **Custom HTML** block on the page
(replacing the current iframe block). It:

- shows the card full screen (one screen tall) inside the page,
- loads it with `?embed=1`, which hands scrolling back to the page before the first click, and before
  the start / after the end of the card, so visitors can scroll past it,
- hides the card's own logo (the site header already shows it) and keeps "Sound on" below the header,
- allows the music and the phone-tilt effect inside the iframe (`allow="autoplay; accelerometer; gyroscope"`),
- pauses the animation and the music while the card is scrolled out of view.

Opened on its own (without `?embed=1`) the card behaves exactly as before.
