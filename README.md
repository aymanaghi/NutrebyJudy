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
- **Services:** full dietary and medical assessment, customized meal plan, body composition analysis, lifestyle and goals review, practical nutrition tips, portion and food choice guidance
- **Pricing:** consultations (first $40, follow-up $30, body composition report $20) and subscriptions (1 month $100, 3 months $200, 6 months $400). Each button opens WhatsApp with the chosen package pre-filled.
- **How it works:** four steps from first message to follow-up
- **Contact:** WhatsApp, Instagram, LinkedIn and Linktree
- Floating WhatsApp button on every screen

## Tech

A single static `index.html` with no build step and no dependencies other than the Open Sans font from Google Fonts. It's responsive down to phone width and respects reduced-motion settings.

## Editing

- **Text:** edit `index.html` directly. Each section is marked with its `id` (`about`, `services`, `pricing`, `how`, `contact`).
- **Colors:** change the CSS variables in `:root` at the top of the `<style>` block (`--brand` is the main lavender; `--brand-deep`, `--brand-mid`, `--brand-light` and `--brand-pale` are its shades).
- **Prices:** edit the `#pricing` section in `index.html`, then update the button messages next to each price.
- **Phone number:** search for `96170080986` and replace every match (there are 8 WhatsApp links).
- **Photo:** replace `judy.jpg` with a new image of the same name (portrait works best).

## Deploy

Hosted on GitHub Pages from the `main` branch, root folder (Settings → Pages). Every push to `main` updates the live site within a minute or two.

---

Built by [Ayman Naghi](https://github.com/aymanaghi).
