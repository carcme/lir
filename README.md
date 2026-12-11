# Lir Irish Pub Berlin

The official website for Lir, an Irish pub in Berlin. It introduces the pub,
shows food and drinks, displays live sports information, and provides opening
hours and contact details.

## Features

- English and German language switching
- Animated welcome screen and responsive image-led homepage
- Dynamic menu items grouped into food and drinks
- Downloadable menu PDFs and a displayed sports schedule
- Live sports fixtures and information
- Opening hours, email contact form, and embedded Google Map
- Responsive desktop and mobile navigation
- Page metadata and social sharing metadata

## Technologies

- [React 18](https://react.dev/) and React Router
- [Vite 5](https://vitejs.dev/)
- [Tailwind CSS 3](https://tailwindcss.com/)
- [Zustand](https://zustand.docs.pmnd.rs/) for client state
- [Contentful](https://www.contentful.com/) GraphQL for menu and document content
- GSAP and Motion for page and UI animations
- React Helmet Async for document metadata
- React Icons and Hamburger React
- `vite-imagetools` for image assets
- Netlify Forms for the contact form

## Getting started

The project requires Node.js 18.17.1 or a compatible Node.js 18 release.

```bash
npm install
npm run dev
```

Create a `.env` file with the following Contentful credentials:

```env
VITE_CONTENTFUL_SPACE_ID=your_contentful_space_id
VITE_CONTENTFUL_ACCESS_TOKEN=your_contentful_delivery_access_token
```

The menu and document sections load English and German menu entries and
downloadable PDFs from Contentful. Without valid credentials, those dynamic
sections will not receive content.

## Available scripts

```bash
npm run dev
npm run build
npm run preview
npm run lint
```

## Build output

Vite builds the site into `dist/`. The configuration includes separate HTML
entries for the main site, sports, menu, and contact pages.
