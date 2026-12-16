# Anitha Sura Ganesh — Portfolio Website

A responsive, single-page portfolio for Anitha Sura Ganesh, Senior Data Integration Engineer. The site presents professional experience, skills, education, and contact options.

- **Live website:** https://anitha26-bot.github.io/anitha-portfoli/
- **GitHub repository:** https://github.com/Anitha26-bot/anitha-portfoli

## Project files

| File | Purpose |
| --- | --- |
| `index.html` | Complete website: page content, styling, metadata, navigation, and contact links. |
| `README.md` | Project documentation. The downloadable résumé is `Anitha_Sura_Ganesh_Resume.pdf` in the repository root. |

There are no JavaScript files, frameworks, package managers, build steps, or third-party runtime dependencies. The website is static HTML and CSS.

## Page contents

The page is arranged in these sections:

1. **Home** — role, introduction, career highlights, and links to experience and contact.
2. **About** — professional summary.
3. **Expertise** — Informatica platforms, ETL, data technologies, APIs, operations, and delivery skills.
4. **Experience** — employment history, responsibilities, and technology tags.
5. **Beyond the pipeline** — additional learning and recognition.
6. **Education** — education history.
7. **Contact** — Gmail compose link, default email application link, email address, and phone number.

The navigation and calls to action use in-page anchors such as `#experience` and `#contact`.

## Code guide

Everything is in `index.html`:

- The `<head>` contains the page title, responsive viewport, theme color, and search description.
- The `<style>` block contains all layout, color, typography, and responsive rules.
- The `<body>` contains semantic header, navigation, main content sections, and footer.
- Contact links are ordinary HTML anchors; there is no server-side form or file upload.

### Styling and responsive behavior

The CSS custom properties near the beginning of the `<style>` block define the dark background, surfaces, text colors, accent color, and font stacks. Reuse these variables when changing colors so the design remains consistent.

The layout adapts at two viewport widths:

- At `760px`, multi-column sections become narrower or stack, and some navigation links are hidden on small screens.
- At `430px`, skills become a single column and hero buttons fill the available width.

The site also includes visible keyboard focus styles and honors the user's reduced-motion preference.

## Contact behavior and limitations

- **Start a conversation** opens a prefilled Gmail compose window in a new tab.
- **Use Outlook or another email app** uses a `mailto:` link, which opens the visitor's configured email application.
- The message asks the visitor to attach the job description or application forms manually.
- A static site cannot attach files to an email or receive/store uploaded files. Supporting uploads would require a secure backend or a separate form service.

When updating contact details or email text, check both contact links and the email link in the contact details.

## Preview locally

No installation is required. Open `index.html` directly in a browser, or use VS Code's Live Preview / Live Server extension if you want automatic refresh while editing.

## Make changes

1. Edit the relevant text or markup in `index.html`.
2. For appearance changes, update the existing CSS rules and variables in the `<style>` block.
3. Preview at desktop and mobile widths.
4. Test navigation links and both email options.
5. Commit and push the changes to the `main` branch.

Keep the site dependency-free unless a new requirement needs additional tooling.

## Publish with GitHub Pages

The live site is published from the `main` branch at the repository root.

1. Push `index.html` and any documentation changes to `main`.
2. In the repository, open **Settings → Pages**.
3. Confirm the publishing source is **Deploy from a branch**, branch **main**, folder **/(root)**.
4. Save the settings if they were changed.
5. Wait for the Pages deployment to complete, then verify the live URL.

GitHub Pages may take a short time to show a new commit. If the page appears unchanged, reload it after the deployment finishes.
