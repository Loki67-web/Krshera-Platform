# KRSHERA Design Document

## Design direction
The supplied project visuals use a friendly agricultural identity: green as the primary brand color, farming imagery, rounded cards, clear dashboard sections, and accessible controls. The cover visual in the project documentation (page 1) shows the KRSHERA wordmark, farmers, crops, an AI/technology theme, and a bright agricultural landscape.

Instead of copying a generic AI dashboard template, the interface should feel like a **digital farm workspace**: practical, calm, visual, and easy to scan.

## Principles
1. **Farmer-first:** prioritize plain language and visible actions.
2. **Mobile-first:** large tap targets, compact navigation, low visual complexity.
3. **Trust through explanation:** every AI recommendation should show why it was suggested.
4. **Agriculture as the visual language:** crops, soil, water, weather, equipment, and marketplace imagery.
5. **Progressive disclosure:** advanced details stay behind tabs/cards rather than overwhelming the first screen.
6. **Accessible contrast:** never rely on color alone for status.

## Visual system
- Primary: agricultural green.
- Supporting colors: sky blue for water/weather, amber for warnings/finance, red for critical alerts.
- Surfaces: white/light neutral in light mode; dark neutral surfaces in dark mode.
- Shape: rounded cards and moderate spacing.
- Typography: Inter via `next/font`.
- Icons: Lucide React.

## Page hierarchy
1. Global header and mobile navigation.
2. Contextual page heading.
3. Key actions/metrics.
4. Primary workflow content.
5. Secondary information and help.
6. Global footer.

## Component rules
- Reuse Radix/shadcn-style UI components under `components/ui`.
- Keep business logic out of reusable UI primitives.
- Prefer server components for static content and client components only when state/browser APIs are required.
- Use `next/image` for local images.

## Voice and language
The project supports English, Hindi, Telugu, Tamil, Kannada, Malayalam, Marathi, and Bengali foundations. UI labels should stay short and translations should preserve the original action meaning.

## Responsive behavior
- Small screens: sheet navigation, single-column cards, full-width controls.
- Medium screens: two-column information layouts.
- Large screens: dashboard grids and multi-column navigation.

## Design QA checklist
- Check keyboard focus states.
- Check dark mode.
- Check mobile navigation.
- Check text wrapping in Indian languages.
- Check empty/error states.
- Check image alt text.
