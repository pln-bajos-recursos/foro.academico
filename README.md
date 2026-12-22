# NLP Conference Website — Starter Template

A responsive, static conference website built with plain HTML, CSS and JavaScript. Designed for GitHub Pages and an external conference submission system such as EasyChair.

## 1. Local preview

You can open `index.html` directly in a browser. For a local development server, use the Live Server extension in Visual Studio Code.

## 2. Customize the content

Search the project for square-bracket placeholders, for example:

- `[Conference Name]`
- `[Year]`
- `[City]`
- `[Conference dates]`
- `[contact-email]`
- `[Host institution]`

Replace them with the official event information.

Edit colors and layout variables at the beginning of `css/styles.css`, especially `--navy`, `--blue`, and `--cyan`.

## 3. Connect EasyChair

1. Create an EasyChair account.
2. Request the creation of your conference from the EasyChair menu.
3. After approval, copy the conference-specific submission URL.
4. In `index.html`, replace the URL in the `#easychair-link` anchor.
5. Update the submission opening date and author instructions.

Do not publish the generic `https://easychair.org/` URL as the final submission link.

## 4. Publish with GitHub Pages

1. Create a GitHub account at https://github.com/.
2. Create a **public** repository, for example `nlp-conference`.
3. Upload the contents of this folder (the `index.html` file must be at the repository root).
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch `main` and folder `/ (root)`, then save.
7. Wait for deployment. The site URL will appear in the Pages settings.

GitHub Pages is available for public repositories on GitHub Free. Published Pages sites are public, so do not place private data, reviewer information, credentials, or unpublished submissions in this repository.

## 5. Custom institutional domain

You do not need a custom domain to start. Once your institution provides a domain or subdomain (for example, `nlp2027.university.mx`):

1. Ask the institution's IT/DNS administrator to configure the DNS records required by GitHub Pages.
2. In **Settings → Pages → Custom domain**, enter the exact domain.
3. Follow GitHub's current DNS and HTTPS instructions.
4. Wait for DNS propagation and HTTPS provisioning.

If the institution controls the domain, its IT staff may need to perform the DNS changes. Do not change institutional DNS records without authorization.

## 6. Before launch

- Replace all square-bracket placeholders.
- Add the official EasyChair submission URL.
- Add the official author template and review policy.
- Confirm important dates and time zone.
- Confirm committee names and affiliations.
- Add privacy, accessibility, and contact information as appropriate.
- Check all links and test on mobile.
- Ensure the institution/event has permission to use all logos and images.

## Project structure

```text
nlp-conference/
├── index.html
├── css/
│   └── styles.css
├── js/
│   └── main.js
├── assets/
│   └── images/
└── README.md
```
