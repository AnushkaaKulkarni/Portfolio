# Portfolio - Anushka Kulkarni

A modern portfolio website built with TanStack Start, React, and Tailwind CSS.

## Tech Stack

- **Framework**: TanStack Start (React-based SSR framework)
- **Styling**: Tailwind CSS
- **UI Components**: Radix UI
- **Animations**: Framer Motion
- **Build Tool**: Vite

## Development

```bash
# Install dependencies
bun install

# Run development server
bun run dev

# Build for production
bun run build

# Preview production build
bun run preview
```

## Deployment

This project is configured for Vercel deployment.

### Deploy to Vercel

1. Push your code to GitHub
2. Import the project in Vercel
3. Vercel will automatically detect the configuration from `vercel.json`
4. Deploy

The Vite configuration uses Nitro's Vercel preset, which creates the `.vercel/output`
Build Output API bundle for the server-rendered app. Vercel runs `npm run build`; avoid
setting a static output directory or an SPA rewrite, since those would bypass the server.

## Project Structure

- `src/components` - React components
- `src/routes` - File-based routing
- `src/styles.css` - Global styles
- `public` - Static assets
