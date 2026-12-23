# Tennis Collegium: notes for agents

- The whole site is `public/index.html` (inline CSS and JS, no framework, no build). `netlify.toml` publishes `public/`, so root docs are not served.
- It started from a design supplied by the owner. Keep its visual identity: the forest and lime colour variables, Manrope headings, DM Sans body.
- Contact details appear in the contact section, the footer, and the `WHATSAPP` and `EMAIL` constants plus the WhatsApp fallback text in the script. Change all of them together.
- `openModal(kind, button)` drives every dialog from the `KINDS` table. The enquiry form only opens a prefilled `wa.me` or `mailto:` link; no personal data is stored. The dialog says so, so update that text if storage is added.
- The job cards are examples, not vacancies, and are labelled that way. Keep the label until real listings replace them.
- Donations are deliberately inactive until a beneficiary is verified.
- Photos load from Unsplash. Look at a photo before using it; check that it shows tennis.
- See README.md for the remaining work.
