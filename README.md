# webi.et

My personal site and resume, live at [webi.et](https://webi.et).

Built with Next.js 15 (App Router), React 19, TypeScript and Tailwind CSS 4.
Animations use Framer Motion, smooth scrolling uses Lenis, and light/dark mode uses `next-themes`.

## Run it locally

You need Node.js 18 or newer.

```bash
npm install
npm run dev
```

Then open http://localhost:3000.

## Scripts

- `npm run dev`: start the dev server (Turbopack)
- `npm run build`: build for production
- `npm run start`: run the production build
- `npm run lint`: run ESLint

## Where things live

- `src/lib/content.ts`: projects, experience, education, skills and stats. Most text edits happen here.
- `src/lib/site.ts`: site URL, description, contact links and Synheart product links.
- `src/components/sections/`: one file per section of the home page.
- `src/components/motion.tsx`: shared animation pieces (text reveal, marquee, count-up).
- `src/app/resume/page.tsx`: the printable one-page resume at `/resume`.
- `public/images/`: project screenshots and the profile photo.

## Updating the resume PDF

`public/resume.pdf` is a print of the `/resume` page. After changing the resume, start the dev server and print the page again:

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --no-pdf-header-footer \
  --virtual-time-budget=8000 --print-to-pdf=public/resume.pdf http://localhost:3000/resume
```

## Site URL

The site URL comes from `NEXT_PUBLIC_SITE_URL` and falls back to `https://webi.et`.
It is used for metadata, the sitemap, `robots.txt` and social share images.
