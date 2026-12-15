# Naši u Danskoj – GitHub Pages

A small, bilingual (Danish/Serbian) static website.

## Before publishing

1. Open `index.html`.
2. Find `const CONTACT_EMAIL = "INDSAET_JERES_EMAIL_HER";`.
3. Replace the placeholder with an email address that the organisers monitor.
4. Optionally adjust the wording, activities and contact details to match what the group actually offers.

### Contact form behaviour

This is a static GitHub Pages site, so it has no server-side form handler. The form validates the fields and opens the visitor's default email application with a pre-filled message (`mailto:`). The visitor must press Send in their email app. This avoids sending visitor data to a third-party form provider, but it will not work seamlessly for visitors who have no email app configured.

If you later want a form that submits directly from the website, connect a service such as Formspree and update the form action. Review that provider's privacy terms first.

## Publish with GitHub Pages

1. Create a **public** GitHub repository, for example `nasi-u-danskoj`.
2. Upload `index.html` to the repository's root folder.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait for the deployment. GitHub will show the public URL in the Pages settings.

The default URL will look like `https://YOUR-USERNAME.github.io/nasi-u-danskoj/`.

## Before sharing publicly

- Test the site on a phone and computer.
- Test both language versions.
- Test the contact form after setting the email address.
- Confirm that all organisers agree with the public description and contact method.
- Do not add a public WhatsApp invite link unless the organisers are comfortable with uncontrolled forwarding.
- Add a privacy notice if you later use analytics, embedded services or a third-party form provider.
