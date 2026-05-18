# FHG Builders — Precedent Image Session

A self-contained architectural precedent sorting tool for residential design discovery sessions.

## What it does

Clients are shown 23 real architectural photographs spanning the full range of residential styles. They sort each image as **Keep**, **Maybe**, or **Cut**, add optional notes, and receive a pattern analysis on the results screen. A one-click **Copy results to clipboard** button generates a clean plain-text summary ready to paste into an email.

## Deploy to GitHub Pages (5 minutes)

1. Create a new GitHub repository (can be private or public)
2. Upload all files maintaining this folder structure:
   ```
   index.html
   images/
     01-pacific-nw-log-estate.jpg
     02-craftsman-mountain-lodge.jpg
     ... (all 23 images)
   ```
3. Go to **Settings > Pages**
4. Set Source to **Deploy from branch**
5. Select branch: `main`, folder: `/ (root)`
6. Click **Save**
7. Your URL will be: `https://yourusername.github.io/repo-name/`

Share that URL with clients — works on any device, no login required.

## Updating images or content

All image metadata (labels, prompts, hints, themes) is in `index.html` in the `IMAGES` array near the bottom of the file. Edit labels and prompts there. To swap an image, replace the file in `/images/` and update the `"file"` path in the array.

## File structure

```
index.html          Main app (30KB)
images/             23 JPEG images (4.5MB total)
README.md           This file
```

## Keyboard shortcuts

| Key | Action |
|-----|--------|
| K | Keep |
| M | Maybe |
| X | Cut |
| Enter | Next image |

---
FHG Builders — Fraser, CO
