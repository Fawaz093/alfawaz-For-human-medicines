---
name: professional-motion-graphics
description: Produce polished, brand-safe Arabic-first motion graphics and short promotional videos for Al-Fawaz human medicines. Use for animated product cards, warehouse campaigns, social clips, presentations, price announcements, and accessible pharmaceutical information visuals.
---

# Professional Motion Graphics

## Purpose

Create professional motion graphics for the Al-Fawaz human medicines repository while keeping product and pharmacy information accurate, readable, and visually consistent.

## Brand and content rules

- Use Arabic-first RTL composition; keep English only for brand names, medicines, or technical terms.
- Preserve the warehouse identity: clean, trustworthy, medical, and premium.
- Default palette: deep teal `#0F766E`, dark teal `#0B5A54`, amber `#F59E0B`, warm background `#F5F7F8`, soft teal `#EEF6F5`, and border `#D7E3E1`.
- Use a clear Arabic font with strong hierarchy. Prefer local or widely available fonts and preserve text rendering RTL.
- Do not invent prices, availability, stock quantities, specifications, licenses, or medical claims.
- Source all product data only from repository files or explicitly supplied facts.
- Add a visible source or update date when a price or inventory graphic is derived from a CSV, JSON, PDF, or database.
- Do not imply that a medicine can treat or prevent a condition unless supplied and medically verified.
- End prescription or treatment-focused visuals with a clear reminder: consult a pharmacist or physician.

## Workflow

1. Identify the deliverable: social post, Reel/Short, banner, presentation, or explainer.
2. Confirm canvas size, duration, frame rate, language, and brand assets.
3. Read repository data and select only verified fields.
4. Produce a clear storyboard with visual hierarchy, timing, and text-safe areas.
5. Build the animation with restrained transitions, consistent spacing, and readable motion.
6. Export one master and practical platform variants.
7. Check text, RTL layout, spelling, numbers, accessibility, and safe zones.

## Default deliverable profile

- Social: 1080 x 1080 at 30 fps, or 1080 x 1920 at 30 fps.
- Presentation: 1920 x 1080 at 30 fps.
- Duration: 6-15 seconds for product cards; 15-30 seconds for offers or explainers.
- Format: MP4/H.264 with AAC audio and a high-quality transparent PNG or WebM only when needed.

## Motion system

- Use 12-18 frame entrance and exit transitions at 30 fps.
- Favor directional, opacity, scale, and mask reveals over flashy effects.
- Use ease-out for entrances and ease-in for exits.
- Keep essential text on screen long enough to read; avoid rapid cut sequences.
- Maintain 8-12 percent safe margins and platform-specific text-safe zones.
- Use subtle shadows and depth; avoid exaggerated 3D or glossy effects.
- For pharmaceutical visuals, prioritize calm movement and contrast over urgency.

## Script structure

For a short product or campaign clip:

1. Brand opening: 1-2 seconds.
2. Main message: 3-6 seconds.
3. Product or offer details: 4-10 seconds.
4. Call to action: 2-4 seconds.
5. Logo and contact details: 2-3 seconds.

Every scene should have:

- A scene number and duration.
- A visual description.
- Exact Arabic copy.
- Motion direction and transition.
- Optional on-screen product fields.

## Quality checklist

- RTL text is correct and not mirrored.
- Arabic spelling and diacritics are consistent.
- Numbers, decimal separators, units, and currency are accurate.
- Brand colors, logo, and spacing match throughout.
- No clipped names or CTA text in platform previews.
- Captions are readable and, where relevant, burn in with appropriate contrast.
- A source or update date is included for time-sensitive information.
- Output and source files are organized in a dedicated deliverable folder.

## Repository integration

- Place reusable templates under `assets/motion-templates/`.
- Place rendered exports under `assets/motion/exports/`.
- Keep source project files under `assets/motion/source/` only if licensing and repository size allow.
- Use descriptive names, for example:
  - `alfawaz-product-card-ar-1080x1080-v01.mp4`
  - `alfawaz-offer-reel-ar-1080x1920-v02.mp4`
  - `alfawaz-pharmacy-awareness-ar-1920x1080-v01.mp4`
