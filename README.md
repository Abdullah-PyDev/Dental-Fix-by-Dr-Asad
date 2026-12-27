# Dental Fix by Dr. Asad Ali

A modern, responsive clinic website for **Dental Fix by Dr. Asad Ali** in Sahiwal, showcasing dental services such as root canal therapy and teeth whitening with an appointment/contact inquiry form.

**[Live Demo](https://dental-fix-by-dr-asad.vercel.app)**

## Sections & Features

- Responsive navigation bar with scroll-aware styling and mobile menu
- **Hero** banner with clear call-to-action
- **Services** showcase (`#services`)
- **About** the clinic and Dr. Asad Ali (`#about`)
- **Testimonials** (`#testimonials`) and **Gallery** (`#gallery`)
- **Contact / Appointment Form** (`#contact`) with client-side validation for name and phone number and submission confirmation state
- Animations powered by Motion

## Tech Stack

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS 4, Motion, Lucide React

## Getting Started

### Prerequisites

- Node.js 20+

### Setup

```bash
git clone https://github.com/Abdullah-PyDev/Dental-Fix-by-Dr-Asad.git
cd Dental-Fix-by-Dr-Asad
npm install
npm run dev
```

The dev server starts on `http://localhost:3000`.

### Environment Variables

`.env.example` includes `GEMINI_API_KEY` and `APP_URL` from the original project setup template. Configure them in `.env.local` if running with Gemini/hosted URL integrations.

### Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Starts Vite dev server on port `3000` |
| `npm run build` | Builds the production bundle |
| `npm run preview` | Previews the production build locally |
| `npm run lint` | Runs TypeScript type checking (`tsc --noEmit`) |
