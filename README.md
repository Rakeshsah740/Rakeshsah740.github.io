# Portfolio of Rakesh Kumar Sah

Personal portfolio website: https://rakeshsah740.github.io

Plain HTML and CSS, with no build step and no framework. GitHub Pages serves the files as they are.

## Publish it on GitHub Pages

1. On GitHub, create a new **public** repository named exactly `Rakeshsah740.github.io`.
2. Upload the *contents* of this folder (not the folder itself), so `index.html` sits at the top level of the repository.
   - In the browser: open the new repository, click "uploading an existing file", drag in all files and folders, then commit.
   - Or with Git:
     ```
     cd portfolio
     git init
     git add .
     git commit -m "First version of portfolio"
     git branch -M main
     git remote add origin https://github.com/Rakeshsah740/Rakeshsah740.github.io.git
     git push -u origin main
     ```
3. In the repository, go to Settings > Pages. Under "Build and deployment", choose "Deploy from a branch", branch `main`, folder `/ (root)`, and save.
4. After a minute or two, the site is live at https://rakeshsah740.github.io

## Check before publishing

- **Impressum** (`legal.html`): it shows your postal address from your CV. Change it if you have moved, or if you prefer a different address.
- **Thesis**: the thesis page has no plots based on MFPA test data. Ask your supervisor or MFPA before you add any thesis figures or code.
- **CV PDFs** (`assets/cv/`): these are web versions of your two full CVs, without date of birth, nationality, marital status, phone number or street address. They were compiled from your LaTeX files in `Internship/Master/quelle` with those lines removed. When you update your CV, make a new web version the same way and replace the files.

## Edit the site

- Home page text: `index.html`
- Project pages: `projects/*.html`
- Styles (colours, fonts, spacing): `assets/css/style.css`
- Images: `assets/img/`. Keep them in WebP format and under about 200 KB each.
- To add a project, copy one of the project pages, change the text and images, and add it to the list in `index.html`.

To preview the site on your computer, open a terminal in this folder and run:

```
python -m http.server 8000
```

Then open http://localhost:8000 in your browser.

## Notes

- The fonts (Barlow Semi Condensed and Source Serif 4) are stored in `assets/fonts/` under the SIL Open Font License. Because they are not loaded from Google Fonts, visitors' IP addresses are not sent to Google.
- There are no cookies, no analytics and no tracking scripts.
- The `.nojekyll` file tells GitHub Pages to serve the files directly, without running Jekyll.
