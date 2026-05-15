## Cursor Cloud specific instructions

This is a zero-dependency, fully static single-page website (HTML/CSS/vanilla JS). There is no package manager, no build step, no linting, and no automated tests.

### Running the dev server

```
python3 -m http.server 8080
```

Then open `http://localhost:8080` in a browser. The site serves `index.html` along with assets in `photos/` and `music/`.

### Key notes

- **No install step needed.** There are no dependencies to install.
- **Photo placeholders:** If local photos are missing, images fall back to `placehold.co` placeholder service via `onerror` handlers.
- **Case-sensitive file extensions:** Some photos use `.JPG` (uppercase) and others `.jpg`. The `<img>` tags in `index.html` must match the actual filenames on disk.
- **Audio autoplay:** Browsers block autoplay; the BGM only plays after a user clicks the music button.
- See `README.md` for end-user instructions on customizing photos, text, and background music.
