# DigitalJourney

DigitalJourney is a React website for a digital-services brand. It presents website development, branding, photography, promotional video, SEO/marketing, and AI-related services to prospective business customers.

Live website: [https://thedigitaljourney.in](https://thedigitaljourney.in)

## Website sections

The home page is composed of reusable React components and currently includes:

- Hero and navigation
- Services and features
- About and founder sections
- Portfolio and trusted-by sections
- Pricing plans
- Process and statistics
- Why choose us and testimonials
- FAQ and call-to-action sections
- Contact form and footer
- WhatsApp contact button and back-to-top control

The contact form is integrated with EmailJS. The EmailJS service, template, and public-key configuration must be valid for form submissions to work. The public key is intended for browser use; do not place private provider credentials in frontend code.

## Tech stack

- React 19
- Vite
- Tailwind CSS 4
- Framer Motion
- GSAP
- AOS (Animate On Scroll)
- Lenis smooth scrolling
- Lucide React
- React Router
- React Helmet Async
- EmailJS Browser SDK
- ESLint

## Getting started

### Prerequisites

- Node.js (use a current LTS release)
- npm

### Install dependencies

```bash
git clone https://github.com/Janardhan493/digitaljourney.git
cd digitaljourney
npm install
```

### Start the development server

```bash
npm run dev
```

Vite prints the local development URL in the terminal.

### Build and preview

```bash
npm run build
npm run preview
```

The production build is generated in the `dist/` directory.

### Run lint checks

```bash
npm run lint
```

## Project structure

```text
src/
├── components/   Reusable page sections and UI components
├── pages/        Page-level components
├── assets/       Imported visual assets
├── App.jsx       App shell, loading state, animation setup
├── index.css     Global styles
└── main.jsx      React entry point
public/           Static images, icons, and other public assets
index.html        Vite HTML entry point
vite.config.js   Vite configuration
package.json      Dependencies and npm scripts
```

## Content and maintenance

- Update service descriptions in `src/components/Services.jsx`.
- Update package names, prices, and included items in `src/components/Pricing.jsx`.
- Update the contact details and EmailJS form integration in `src/components/Contact.jsx`.
- Update page metadata in `src/components/SEO.jsx`.
- Update the home-page section order in `src/pages/Home.jsx`.

## Deployment notes

Run `npm run build` and deploy the generated `dist/` directory to a static hosting provider. Configure the production domain and any provider-side form settings in the hosting and EmailJS dashboards. Do not commit private API credentials or server-side secrets to this frontend repository.

## Author

Janardhan — [GitHub profile](https://github.com/Janardhan493)
