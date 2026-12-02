# Klybit
Next.js 14 + React + TypeScript + Tailwind. Every tool is a statically generated SEO page; tool code is lazy-loaded.
1. `cp .env.example .env.local` and set site URL + AdSense IDs (ads render only when set).
2. `npm install && npm run dev` (or `npm run build`), deploy on Vercel/Cloudflare.
3. Add tools: append a line in `lib/tools.ts` and an implementation in `lib/textfns.ts`, `lib/calc.ts` or an engine.
4. For AdSense: add Terms, Contact, Cookie pages, publish `/ads.txt` in `public/`, and a consent banner for EU/UK traffic.

## Quality commands
`npm run typecheck` · `npm test` · `npm run build`

## Launch checklist (honest)
- Set `NEXT_PUBLIC_SITE_URL`; deploy on HTTPS (required for install + service worker).
- Keep `NEXT_PUBLIC_ADSENSE_ID` empty until AdSense approves you. Add a certified consent banner (CMP) before enabling ads for EU/UK/EEA visitors.
- Write 15+ original guides in `lib/guides.ts` (3 exist). Add real contact email + reviewed legal pages.
- Submit `/sitemap.xml` to Search Console and Bing Webmaster Tools.

## Open-source components and licenses (verify before launch)
Next.js (MIT), React (MIT), Tailwind (MIT), pdf-lib (MIT), PDF.js (Apache-2.0), qrcode (MIT), Tesseract.js (Apache-2.0), JSZip (MIT/GPL dual), react-easy-crop (MIT), heic2any (MIT; bundles libheif, LGPL: keep notices and allow replacement), Transformers.js (Apache-2.0), MODNet model (Apache-2.0).
Avoided on purpose: Bria RMBG models (non-commercial), @imgly/background-removal (AGPL).
Not yet integrated: jSquash MozJPEG/WebP/AVIF codecs, an upscaler, a text-preserving PDF compressor.

## Round 3 notes
- Text-preserving PDF compression is built on pdf-lib (MIT): it re-compresses embedded JPEG images and keeps text. It does not touch non-JPEG images.
- Avoided AGPL engines (Ghostscript/MuPDF). AGPL requires publishing your site's full source to users; credits alone do not satisfy it.
- Banners in public/banners are original SVG placeholders. Replace with your own art, or licensed photos (Unsplash/Pexels/Pixabay). Do not copy images from Pinterest.
- Consent banner is a simple custom one, not a Google-certified CMP. For EEA/UK/Switzerland traffic, AdSense requires a certified CMP (e.g. Google's own Privacy & messaging tool).
