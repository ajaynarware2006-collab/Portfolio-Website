# Ajay Narware — Portfolio

A responsive, editorial-style developer portfolio built with React, TypeScript, Vite, Framer Motion and custom CSS.

## Requirements
- Node.js 18+ (20 LTS recommended)
- npm

## Run locally
```bash
npm install
npm run dev
```
Open the local URL printed by Vite.

## Production build
```bash
npm run build
npm run preview
```
The production site is generated in `dist/`.

## Replace the portrait
1. Prepare a portrait image (transparent-background PNG works best).
2. Name it `ajay-portrait.png`.
3. Replace `public/images/ajay-portrait.png`.
4. Keep the same filename, or update `profileImage` in `src/App.tsx`.

The current image is the supplied portfolio portrait asset. Replace it whenever you prefer.

## Add a project later
Open `src/data/projects.ts`. The projects array is intentionally empty right now, so the site shows a designed "work in progress" empty state.

Add one object per real project, for example:

```ts
export const projects: Project[] = [
  {
    title: 'My AI Assistant',
    category: 'AI / BACKEND',
    description: 'A concise explanation of what the project does and who it helps.',
    stack: ['Python', 'FastAPI', 'PostgreSQL'],
    image: '/images/my-ai-assistant.png',
    github: 'https://github.com/your-username/my-ai-assistant',
    live: 'https://your-live-demo.com', // optional
  },
]
```

Then:
1. Put the project's screenshot in `public/images/my-ai-assistant.png`.
2. Replace the sample text/URLs with real project details.
3. Save the file and restart the dev server if necessary.

Only add projects you are comfortable presenting publicly. Do not claim deployment if there is no live URL.

## Personal links
The email and social profile URLs are constants near the top of `src/App.tsx`. Update them there if they change.

## Deploy
You can deploy the `dist/` output to Vercel, Netlify, Cloudflare Pages or another static hosting provider. For Vercel, import the repository and use:
- Build command: `npm run build`
- Output directory: `dist`

## Notes
- The portrait hover effect is a small localized golden spotlight that follows the pointer within the portrait frame. It does not turn the portrait into anime.
- Hero scroll depth and section reveals respect `prefers-reduced-motion`.
- This is a frontend-only portfolio; no database or backend secrets are required.
