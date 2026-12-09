
# Animation Engineering Rules

## Animation Philosophy

Animations must communicate hierarchy, provide feedback,
improve storytelling or clarify interactions.

## Preferred Libraries

Motion:
- Component entrances
- Hover interactions
- Layout transitions
- UI state changes

GSAP:
- Complex timelines
- ScrollTrigger
- Pinned storytelling
- Advanced parallax

## Performance

- Prefer transform and opacity.
- Avoid animating layout-heavy properties.
- Avoid excessive blur and filters.
- Respect prefers-reduced-motion.
- Ensure animations work on touch devices.
- Avoid scroll hijacking.

## Quality

Every animation must have a clear purpose,
appropriate timing and consistent easing.
