<div align="center">

# Birthday Scrapbook Template

*Surprise your friend with the best,* <br/>
*Let your cherished moments do the rest,* <br/>
*Every page a memory shared,* <br/>
*Showing just how much you cared.* <br/>

<br/>

Scan the QRL below, or click the link in the Description to view the full website.

<img width="100" height="100" alt="Screenshot 2026-08-11 224643" src="https://github.com/user-attachments/assets/6e41e4ad-13ef-45b3-a0c7-99796851257e" />

</div>

<br/>

An interactive birthday website with a candy hunt, a collection of photos, a wall of notes from friends, a cake you get to light and blow out — all in one page, no build tools required.

Fork this repo, drop in your own photos and messages, make the name change, and you've got a personal birthday site for someone in about ten minutes.

<br/>

## How it should be

Construct a repo structure as below:

```text
birthday/
├── CUTE/          ← put your own photos/videos here
├── FUNNY/         ← put your own photos/videos here
├── BFFS/          ← put your own photos/videos here
├── ICONIC/        ← put your own photos/videos here
├── HOMIES/        ← put your own photos/videos here
├── README.md
└── index.html     
```

The five folders match the five tabs in the 'photo wall' popup. You don't necessarily have to use all of them — and you can add your own ones too.

<br/>

## How to fork it

1. Click **Fork** on this repository (top right on GitHub).
2. Clone your fork locally, or just edit files directly on GitHub.
3. Make your changes (see below).
4. Deploy with GitHub Pages (see [Deploying](#deploying-with-github-pages)).

<br/>

## Customizing

Everything you're likely to want to change lives inside `index.html`. Search for `CUSTOMIZE YOUR` and you'll land on each section.

### 1. Add photos to `CUTE/` and `FUNNY/` (and the other folders)

This is a static site, so it can't automatically scan a folder and find every file in it — the browser has to be told exactly what to look for. That's what the `photos` list near the top of the `<script>` tag is for.

1. Drop your image/video files into the matching folder, e.g. `CUTE/beach-day.jpg`.
2. In `index.html`, find the `const photos = [ ... ]` list and add one line per file:

   ```javascript
   const photos = [
     { src: "./CUTE/beach-day.jpg", category: "CUTE", alt: "Memory from CUTE" },
     { src: "./FUNNY/silly-face.mp4", category: "FUNNY", alt: "Memory from FUNNY" },
   ];
   ```

3. `category` must be one of: `FUNNY`, `CUTE`, `BFFS`, `ICONIC`, `HOMIES`.
4. Both images (`.jpg`, `.png`, etc.) and videos (`.mp4`) work — the gallery detects `.mp4` automatically and renders a video player instead of an image.
5. Leave a folder empty (and out of the `photos` list) and its tab just shows the placeholder message — no broken images.

### 2. Change the name

Search the file for `*name*` — it appears in the page title, the hero heading, the subtitle, the cake reveal message, and one aria-label. Replace each with your friend's name.

### 3. Change the notes/messages

Find `const messages = [ ... ]` in `index.html`. It ships with 3 generic sample notes:

```javascript
const messages = [
  { name: "Alex", message: "Happy birthday! Hope your day is filled with all your favorite things. 🎉" },
  { name: "Jordan", message: "Wishing you the happiest of birthdays — can't wait to celebrate with you soon!" },
  { name: "Sam", message: "You deserve the best year ahead. Here's to another amazing trip around the sun! 🎂" },
];
```

Replace the `name` and `message` values with real notes from friends. Add or remove entries freely — the UI code doesn't need to change either way.

### 4. Change the password if you want

Find the `CONFIG` object near the top of the `<script>` tag:

```javascript
const CONFIG = {
  password: "HAPPY_BIRTHDAY_TO_ME", // case-sensitive, exact match — this is what unlocks the site
};
```

Change the string to whatever password you want the visitor to type in to unlock the page.

### 5. The candy hunt is set to 19

The candy hunt/cake reveal is themed around finding **19** candies (a nod to the original site's owner turning 19). If you want to match your friend's actual age, search `index.html` for the number `19` — it appears in a handful of spots: the candy counter, the cake hint text, the "19 candies, as you turned 19" reveal message, the candy-generation loop, and two photo captions ("19th birthday — a moment worth keeping"). This is optional; the site works fine left as-is too.

<br/>

## Running it locally

No build step, no dependencies. Just open `index.html` in a browser, or serve the folder with any static server, e.g.:

```bash
python3 -m http.server 8000
```

then visit `http://localhost:8000`.

<br/>

## Deploying with GitHub Pages

1. Push your fork (with your photos, name, and messages already customized) to GitHub.
2. In your repository, go to **Settings → Pages**.
3. Under **Source**, choose the branch you want to deploy (usually `main`) and the root folder (`/`).
4. Save. GitHub will give you a URL like `https://yourusername.github.io/your-repo-name/` — that's your live birthday site.

<br/>

### A note on the photo list

> Because GitHub Pages serves static files with no server-side code, the site can't ask "what's in the CUTE folder?" at runtime the way it could with a real backend. The `photos` array in `index.html` is the practical workaround: it's a plain list you maintain by hand, and it keeps the rest of the code (tabs, gallery, lightbox) completely untouched — you never need to edit any HTML or CSS to add a photo, only that one list.

### A note on the password 

> If you don't enter the password within a few seconds, a little hint popup will appear on its own with a "reveal password" option — so no one gets permanently locked out, but there's still a bit of suspense before it shows up.
