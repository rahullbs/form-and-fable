# Form & Fable storefront

A responsive static product showcase for custom helmet art and T-shirts. The site entry point is `index.html`.

## Publish with GitHub Pages

1. Create a GitHub repository and add the contents of this folder to its root. Keep `index.html` and `.github/workflows/pages.yml` at the repository root.
2. Push the files to the `main` branch.
3. In the repository, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**.
4. Open the **Actions** tab and wait for **Deploy static site to GitHub Pages** to finish. GitHub will show the published address in the workflow run and in **Settings → Pages**.

Later pushes to `main` publish automatically.

## Product administration

The current admin panel stores products in the browser's local storage. This makes it useful for a single-browser demo, but product updates and uploaded images are not shared with visitors or other devices. The public page also does not have administrator authentication. A shared, secure admin workflow needs an external database and image storage (or a separate private content workflow) before real product data is managed there.

Set the admin's WhatsApp number on each product to route inquiry links directly to them. Without a number, the link opens WhatsApp with the inquiry text and lets the visitor choose a recipient.

