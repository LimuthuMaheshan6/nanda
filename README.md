# Nurse Portfolio Website

A modern, responsive portfolio website built with SvelteKit and TypeScript, designed for healthcare professionals to showcase their skills, education, and experience.

## Features

- ✅ Responsive navigation bar with logo as home button
- ✅ Modern, clean design with Inter font
- ✅ Full routing (Home, Skills, Projects, Education, Contact)
- ✅ Lead generation focused with CTAs and contact forms
- ✅ Mobile-first responsive design
- ✅ Smooth animations and transitions

## Getting Started

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn

### Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

3. Open your browser and navigate to `http://localhost:5173`

### Building for Production

```bash
npm run build
```

### Preview Production Build

```bash
npm run preview
```

## Project Structure

```
src/
├── lib/
│   └── components/
│       └── Navbar.svelte      # Responsive navigation component
├── routes/
│   ├── +layout.svelte         # Main layout wrapper
│   ├── +page.svelte           # Home page
│   ├── skills/
│   │   └── +page.svelte       # Skills page
│   ├── projects/
│   │   └── +page.svelte       # Projects page
│   ├── education/
│   │   └── +page.svelte       # Education page
│   └── contact/
│       └── +page.svelte       # Contact page
├── app.css                    # Global styles
├── app.d.ts                   # TypeScript definitions
└── app.html                   # HTML template
```

## Customization

### Update Contact Information

Edit `/src/routes/contact/+page.svelte` to update:
- Email address
- Phone number
- Location information

### Customize Content

Each page can be customized by editing the respective files:
- Home: `src/routes/+page.svelte`
- Skills: `src/routes/skills/+page.svelte`
- Projects: `src/routes/projects/+page.svelte`
- Education: `src/routes/education/+page.svelte`
- Contact: `src/routes/contact/+page.svelte`

### Colors and Styling

Global CSS variables are defined in `src/app.css`. You can customize:
- Primary colors
- Secondary colors
- Text colors
- Background colors
- Shadows

## Form Submission

The contact form currently simulates submission. To connect it to a backend:

1. Update the `handleSubmit` function in `src/routes/contact/+page.svelte`
2. Replace the simulated API call with your actual endpoint
3. Handle form validation and error states as needed

## Technologies Used

- **SvelteKit** - Full-stack framework
- **TypeScript** - Type safety
- **Vite** - Build tool
- **Inter Font** - Typography

## License

This project is open source and available for personal and commercial use.

