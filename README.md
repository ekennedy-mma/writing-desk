# Writing Desk

An accessible writing page for course assignments. Students write in it, pasting from outside the page is turned off, and they download a locked PDF to upload to Google Classroom. Every PDF ends with a writing record and carries a replay of the writing that the instructor can watch.

Nothing is sent to a server. Drafts live in each student's own browser until they download a PDF or a work-in-progress file.

## Put it online (GitHub Pages, free)

1. Create a free account at github.com, if you don't have one.
2. Make a new public repository, for example `writing-desk`.
3. Choose **Add file → Upload files** and upload everything in this folder: `index.html`, `manifest.webmanifest`, `sw.js`, `README.md` and the `icons` and `fonts` folders. Commit.
4. Go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`. Save.
5. After a minute or two the site is live at `https://YOUR-NAME.github.io/writing-desk/`.

Any static host works the same way (Netlify, Cloudflare Pages, or a folder on an MMA web server). It must be served over `https://` for installing and offline use to work.

## Set up a class

1. Open the site and choose **Instructor**.
2. Fill in the course, instructor, Classroom link and assignments. Leave the check key empty to have one made for you.
3. Press **Make a class link**, then **Copy link**, and post the link in Google Classroom.
4. Press **Save class file** and keep that file private. It holds your check key. Open it later with **Open class file** to check records, make accommodation codes or update the class.

Changing assignments means making a new link and posting it again. Students who open the new link get the update. Their drafts are kept.

Each class you open in the same browser is remembered, and a **Class** menu appears on the home page to switch between them.

## Install it like an app

- **Chrome or Edge (Windows, Mac, ChromeOS):** open the site, then choose the install icon at the right of the address bar, or **⋮ → Cast, save and share → Install page as app**.
- **Safari (Mac, macOS Sonoma or later):** **File → Add to Dock**.

After the first visit it works offline. Updates arrive automatically the next time it is opened online.

## Checking work

Under **Instructor**:

- **Watch a submission:** open the PDF exactly as the student submitted it. The replay plays the writing back, with large insertions in yellow, accommodation insertions in blue and text moved within the page in grey. It says whether the replay is intact and rebuilds the submitted text.
- **Check a writing record:** paste the student's name and the `REC` check line from the last page of their PDF.
- **Accommodation codes:** make a code for a student whose assistive software needs to paste or insert text. The accommodation is not printed on their PDF; only the checker and the replay show it.

## Optional: the Atkinson Hyperlegible font

The Settings menu offers Atkinson Hyperlegible, a font designed for readers with low vision. To make it work offline, download the font (SIL Open Font License) from Google Fonts or the Braille Institute, convert or obtain the `.woff2` files, and put these four files in the `fonts` folder:

`AtkinsonHyperlegible-Regular.woff2`, `AtkinsonHyperlegible-Bold.woff2`, `AtkinsonHyperlegible-Italic.woff2`, `AtkinsonHyperlegible-BoldItalic.woff2`

Without them, that setting falls back to the device's own sans-serif font.

## Limits worth knowing

- The check key travels inside the class link, so a technically skilled student could forge a check line. The replay is much harder to fake convincingly. Treat both as evidence that starts a conversation, not as proof.
- The Writing Desk cannot see other tabs, other programs or other devices.
- Drafts are stored in the browser. Students on shared computers should save a work-in-progress file and use **Clear my drafts from this computer** when they finish.
- Check with your institution's registrar and IT before using it with students. It stores nothing on a server, which keeps the privacy questions small, but they should know it is in use.
