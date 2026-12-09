
# Frontend Technology Stack

## Primary Stack

- Next.js with App Router
- React
- TypeScript
- Tailwind CSS
- Motion for React
- GSAP and ScrollTrigger when necessary
- Lucide React
- shadcn/ui for foundational components

## Architecture

- Prefer Server Components by default.
- Use Client Components only for interactivity.
- Keep components modular and reusable.
- Separate business logic from presentation.
- Use semantic HTML.

## Animation

- Motion is the default animation library.
- GSAP is reserved for complex scroll timelines.
- Avoid introducing multiple libraries for the same task.
- Prefer GPU-friendly transform and opacity animations.

## Styling

- Tailwind CSS for styling.
- Centralized design tokens.
- Consistent spacing and typography.
- Mobile-first responsive implementation.
