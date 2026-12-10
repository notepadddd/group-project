# Natal Diary

A pregnancy-tracking web app UI, recreated from the Figma frames — React 18 + Vite + Tailwind CSS.

## Run it

```bash
npm install
npm run dev
```

Then open http://localhost:5173 (the app redirects `/` to `/app`; the auth flow lives under `/auth`).

## Structure

- `src/pages/auth/` — the onboarding flow: Sign in, Sign up, About you, About baby, Recap
- `src/pages/app/` — the app shell (sidebar + topbar) and the six screens: Dashboard, My Journey, Symptoms, Appointments, Resources (Articles), Settings
- `src/components/ui.tsx` — shared Card, Chip, Toggle
- `src/components/icons.tsx` — the inline SVG icon set
- `src/components/Illustration.tsx` — labeled placeholders for the onboarding pregnancy hero and Journey baby illustration
- `src/components/ImagePlaceholder.tsx` — shared visible, accessible image placeholder used by illustrations and article cards

## Image slots

Add image assets in place of the labeled placeholders at these locations:

- Onboarding sidebar: `public/images/Motherhood illustration.png` — pregnancy hero illustration in a vertical stack between the introductory and reassurance text
- My Journey: `public/images/Baby in the womb.png` — baby illustration beside the current trimester heading and description
- Health Information & Tips: `Healthy pregnancy nutrition.png` beside the featured article text; the three `Pexels Photo by Helena Lopes` images appear below their article descriptions (all in `public/images`)

Each slot loads its image from `/images/<filename>` and uses descriptive alt text. Until the file exists, it shows the filename and the `public/images` destination.

The other screens currently use icons, text initials, or data visualizations and do not have image slots.

## Notes

- Brand tokens live in `tailwind.config.js` (brand `#D6226C`, blush, ink, muted, cream).
- Forms are presentational only — wire them to your backend/auth as needed.
- Dashboard defaults to week 16; the My Journey reference view is set to week 24.
