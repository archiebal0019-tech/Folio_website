# Updating the GitHub site

1. Open the repo **Folio_website** on GitHub.
2. Delete the old files you're replacing, including **resume-data.js** (no longer used; the resume PDF is now a real file).
   - Quickest way: on github.com press `.` to open the web editor, select the old files, delete, commit.
3. Click **Add file → Upload files** and drag in everything from this folder:
   - `index.html`, `resume.html`, `404.html`, `README.md`, `Archie-Ballinger-Resume-2026.pdf`
   - the whole `images` folder (68 files)
   - `.nojekyll` (hidden file: on Mac press Cmd+Shift+. in Finder to see it)
4. Commit to **main**.
5. Settings → Pages should already be set to *Deploy from a branch, main, / (root)*. The site updates in a minute or two.
6. Hard refresh (Cmd+Shift+R) to see the new version.

## Updating the resume later
Export your resume as a PDF, name it `Archie-Ballinger-Resume-2026.pdf` and upload it over the old one. Every Download button on the site points to that file.
