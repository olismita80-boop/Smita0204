# Smita Oli — Personal Website

A personal academic website for Smita Oli, Assistant Professor of English
Literature at Invertis University, Bareilly. Built as plain HTML, CSS and
JavaScript — no build step, no dependencies to install.

## Files

```
index.html      → main page content
syllabus.html   → syllabus page (5 B.A. Hons. English course syllabi)
styles.css      → shared styling (pastel palette, layout, responsive rules)
syllabus.css    → additional styling just for the syllabus page
script.js       → small footer/nav script
assets/
  smita-photo.png       → profile photo (extracted from CV)
  Smita_Oli_CV.pdf       → downloadable CV (linked from the "Download CV" button)
```

## View it locally

Just open `index.html` in any web browser — double-click the file, or
right-click → Open With → your browser. No server required.

## Put it on GitHub and publish it for free (GitHub Pages)

1. **Create a new repository** on GitHub, e.g. `smita-oli-website`.
   Leave it empty (no README/license) so it's easy to push into.

2. **Upload these files.** Easiest way if you don't use git from a
   terminal:
   - On the repository page, click **Add file → Upload files**.
   - Drag in `index.html`, `styles.css`, `script.js`, and the `assets`
     folder (with `smita-photo.png` and `Smita_Oli_CV.pdf` inside it).
   - Click **Commit changes**.

   Or, if you're comfortable with git on the command line:
   ```bash
   git init
   git add .
   git commit -m "Initial website"
   git branch -M main
   git remote add origin https://github.com/<your-username>/smita-oli-website.git
   git push -u origin main
   ```

3. **Turn on GitHub Pages.**
   - Go to the repository's **Settings** tab.
   - In the left sidebar, click **Pages**.
   - Under **Build and deployment → Source**, choose **Deploy from a
     branch**.
   - Under **Branch**, choose `main` and folder `/ (root)`, then **Save**.

4. **Wait a minute**, then refresh the Pages settings screen. GitHub will
   show a green banner with your live URL, something like:
   `https://<your-username>.github.io/smita-oli-website/`

   That link is your published website — share it anywhere.

## Making changes later

- **Text/content:** edit the text directly inside `index.html`. Each
  section (About, Experience, Research, Publications, Education, Skills,
  Contact) is clearly labelled with an HTML comment.
- **Syllabus page:** `syllabus.html` holds five B.A. (Hons.) English
  course syllabi (Text and Performance, Popular Literature, British
  Literature: 18th Century, Modern Indian Writings in English
  Translation, and Science Fiction and Detective Literature), each
  reproduced from Invertis University's official syllabus documents
  (Academic Session 2026–27). Each course is its own `<article
  class="course-card">` block — copy that block and edit the text to
  add another course, or delete a block to remove one. Update the
  "quick jump" list near the top of the page (`<nav class="syl-index">`)
  to match.
- **Colors:** all colors are defined once at the top of `styles.css`
  under `:root { ... }` — change a color there and it updates
  everywhere it's used, on both pages.
- **Photo:** replace `assets/smita-photo.png` with a new image of the
  same name (or update the `src` in `index.html` if you rename it).
- **CV file:** replace `assets/Smita_Oli_CV.pdf` with an updated CV,
  keeping the same file name, and the "Download CV" button will serve
  the new version automatically.

After editing, commit and push the change (or re-upload the file on
GitHub) and Pages will update the live site within a minute or two.

## Design notes

The site borrows the visual language of a library catalog card /
annotated bibliography — a nod to a literature scholar's world. Section
headings sit on solid pastel "stamp" blocks (sage, dusty rose,
periwinkle), the Experience section reads like an index card, and
Publications are laid out like a bibliography with dashed rules. Colors
stay soft throughout for a semi-formal, semi-casual tone; type pairs a
warm serif (Fraunces) for headings with a clean, highly readable sans
(Karla) for body text.
