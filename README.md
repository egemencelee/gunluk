# Günlüğüm ("My Journal")

A personal journal web app for handwriting on an iPad with Apple Pencil. It opens a page based on your mood, and it installs to the iPad Home Screen so it behaves like a native app. Built for people who can't be bothered to keep a paper notebook.

**Live site:** https://egemencelee.github.io/gunluk/

> The app's interface and questions are in Turkish.

## How it works

On launch the app asks "How are you feeling today?" (*Bugün kendini nasıl hissediyorsun?*). Your choice opens a page in that mood's color with 3 reflection questions for the day. You write and draw on top of the page with Apple Pencil.

- **5 moods:** Joy, Sadness, Anger, Anxiety, and Weariness. Each has its own color and a pool of 7 questions; 3 are picked at random each new day.
- **Happy Tracklist:** daily habits in 7 categories. Tap a dot to paint it in a color, with a dotted note line next to every item.
- **Music box, ticket fields, places visited, 3 photo slots,** and a large free area.
- **Tools:** pen, highlighter, eraser, undo. Apple Pencil draws by default; finger drawing is a toggle.
- **Stickers:** hedgehogs, dachshunds, and other cute things.
- Browse and reopen previous days.

## Privacy

Nothing you write, draw, or add as a photo is sent to a server. Everything is stored in the browser on your device (IndexedDB). This repository contains only the empty app.

## Install on iPad

1. Open the site in **Safari**.
2. Tap Share, then **Add to Home Screen**.
3. From then on, always open it from the Home Screen icon.

## How it was built

The idea, moods, questions, and design decisions are mine. The code was written together with an AI assistant (Claude). The sticker images were prepared from photos found online and are for personal use.

## Technical notes

A single-file (`index.html`) vanilla JavaScript app with no libraries. Files: `index.html`, `manifest.webmanifest`, `sw.js` (offline cache), `icon-*.png`, and `og.png` (share cover).