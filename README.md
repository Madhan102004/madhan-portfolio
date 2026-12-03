# Madhan R — Developer Portfolio

A futuristic, responsive personal portfolio built with React, TypeScript, Vite, Tailwind CSS, Three.js / React Three Fiber, Framer Motion and Lucide icons.

## Run locally

1. Install Node.js (LTS).
2. Open this folder in VS Code.
3. Open the terminal and run:

```bash
npm install
npm run dev
```

4. Open the local URL printed by Vite (usually `http://localhost:5173`).

## Customize your portfolio

Most personal content is kept in **`src/data.ts`**:
- Update profile details and social links.
- Edit skill names and self-assessed levels.
- Add, remove or update projects.
- Add certificate titles, issuer, year and image path.

Place certificate images inside `public/certificates/`, then set the matching `image` field in `src/data.ts`, for example:

```ts
{ title: 'Certificate name', issuer: 'Organization', year: '2026', image: '/certificates/my-certificate.jpg' }
```

## Add project links

The project cards currently present project information without repository or live-demo buttons because project URLs have not yet been supplied. Add verified links when available.

## Build for production

```bash
npm run build
npm run preview
```

The production website is generated in the `dist/` folder.

## Deploy

You can deploy the project to Vercel by importing its GitHub repository and using the default Vite build settings:
- Build command: `npm run build`
- Output directory: `dist`

## Notes

- Certificate cards are intentionally placeholders so certificate scans can be added later.
- Skill levels are self-assessed using the levels supplied by Madhan.
- Only the confirmed NPTEL certificate is named; other certificate slots are left editable.
