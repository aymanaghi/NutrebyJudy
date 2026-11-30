# Nutre by Judy

Website for **Judy Alsamarji**, licensed dietitian (MSc Nutrition, Lebanese American University), offering personalized online nutrition consultations.

**Live site:** https://aymanaghi.github.io/NutrebyJudy/

## Contact

- WhatsApp: [+961 70 080 986](https://wa.me/96170080986)
- Instagram: [@nutrebyjudy](https://www.instagram.com/nutrebyjudy/)
- LinkedIn: [Judy Alsamarji](https://www.linkedin.com/in/judy-alsamarji-754a60342/)
- All links: [linktr.ee/judy.alsamarji](https://linktr.ee/judy.alsamarji)

## Sections

- **Hero:** intro and Book on WhatsApp button
- **About:** approach and credentials
- **Services:** nutrition assessment, weight management, health-focused nutrition, meal plans, active lifestyle nutrition, follow-ups
- **How it works:** four steps from first message to follow-up
- **Contact:** WhatsApp, Instagram, LinkedIn and Linktree
- Floating WhatsApp button on every screen

## Tech

A single static `index.html` with no build step and no dependencies other than the Open Sans font from Google Fonts. It's responsive down to phone width and respects reduced-motion settings.

## Editing

- **Text:** edit `index.html` directly. Each section is marked with its `id` (`about`, `services`, `how`, `contact`).
- **Colors:** change the CSS variables in `:root` at the top of the `<style>` block (`--sage-dark` is the main brand green).
- **Phone number:** search for `96170080986` and replace every match (there are 4 WhatsApp links).
- **Photo:** replace the leaf illustration inside `.hero-art` with an `<img>` tag and add the image file to the repo.

## Deploy

Hosted on GitHub Pages from the `main` branch, root folder (Settings → Pages). Every push to `main` updates the live site within a minute or two.

---

Built by [Ayman Naghi](https://github.com/aymanaghi).
