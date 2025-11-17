# BarberFlow PRO - Design Guidelines

## Design Approach
**Reference-Based Approach**: Premium barbershop aesthetic inspired by luxury grooming brands, combining the elegance of high-end salons with modern SaaS functionality. Think Squarespace's sophistication meets traditional barbershop craftsmanship.

## Color Palette
- **Primary Black Matte**: `#1C1C1C` - Main backgrounds, sidebar, headers
- **Accent Gold**: `#D4AF37` - CTAs, highlights, hover states, success indicators
- **Dark Wood**: `#3E2A1F` - Borders, secondary backgrounds, dashboard frames
- **Creamy White**: `#F5F5F5` - Text, card backgrounds, contrast elements
- **WhatsApp Green**: `#25D366` - WhatsApp integration indicators
- **Gradients**: Subtle black matte → dark wood for backgrounds

## Typography
- **Headlines/Titles**: Playfair Display (serif, elegant, weights: 400, 600, 700)
- **Body/UI Text**: Inter (sans-serif, modern, weights: 400, 500, 600, 700)
- **Hierarchy**: 
  - Hero titles: 3xl-5xl (Playfair Display)
  - Section headers: 2xl-3xl (Playfair Display)
  - Card titles: xl-2xl (Inter Semibold)
  - Body text: base-lg (Inter Regular)
  - Buttons: base-lg (Inter Medium)

## Layout System
**Spacing Units**: Tailwind scale of 2, 4, 6, 8, 12, 16, 20, 24 for consistent rhythm
- Container max-width: `max-w-7xl` for main content
- Card padding: `p-6` to `p-8`
- Section vertical spacing: `py-12` to `py-20`
- Component gaps: `gap-4` to `gap-8`

## Visual Effects & Textures
- **Leather Premium**: Subtle texture overlay on card backgrounds (dark brown leather pattern)
- **Dark Wood Borders**: 2px borders with wood texture on dashboard panels
- **Golden Glow**: Soft box-shadow with gold tint on hover (`shadow-lg` with gold undertone)
- **Soft Shadows**: `shadow-md` for cards, `shadow-xl` for modals
- **Parallax**: Subtle parallax effect (0.3 speed) on landing page hero/benefits sections

## Component Library

### Navigation
- **Expandable Sidebar**: Black matte background, gold accent on active items, icons + labels, smooth expand/collapse
- **Top Bar**: Creamy white background, barber profile, notifications, digital account balance

### Buttons
- **Primary CTA**: Gold background, black text, rounded corners (rounded-lg), golden glow on hover
- **Secondary**: Black matte outline, gold text, transparent background, gold fill on hover
- **On Images**: Blurred backdrop (backdrop-blur-md), semi-transparent dark background, white text

### Cards
- **Premium Cards**: Leather texture background, dark wood borders, soft shadow, rounded-xl
- **Service Cards**: Creamy white background, gold accent bar on left, hover lift effect
- **Dashboard Widgets**: Black matte with subtle gradient, gold highlights for metrics

### Forms
- **Input Fields**: Dark wood border, creamy background, gold focus ring, rounded-lg
- **Dropdowns**: Match input style, gold arrow indicator
- **Checkboxes/Radio**: Gold when selected, animated check with golden checkmark

### Modals & Overlays
- **Modals**: Centered, leather texture background, dark wood frame, shadow-2xl
- **Tooltips**: Small, gold background, black text, arrow pointer

## Iconography
Use Heroicons via CDN with custom SVG for barbershop-specific icons:
- Scissors, razor, clock (barbershop theme)
- Standard UI: calendar, currency, chart, package, message
- All icons have golden accent on hover/active states

## Micro-Animations
- **Checkmarks**: Animated stroke-drawing effect in gold
- **Loader**: Rotating scissors icon (360° spin)
- **Success Confetti**: Golden confetti burst on sales/completions
- **Hover Effects**: 0.2s ease transitions, subtle scale (1.02) and glow
- **Button Clicks**: Quick scale pulse (0.95 → 1)

## Images
**Hero Section**: Full-width image of premium barbershop interior (modern black/wood aesthetic, professional lighting) with blurred button overlays
**Service Cards**: High-quality product images (pomades, tools) with consistent styling
**App Mockups**: Realistic iPhone/Android mockups showing barber and client apps
**Community Section**: Professional barber photos, workshop images

## Responsive Design
- **Mobile-first**: Stack cards vertically, collapsible sidebar to hamburger menu
- **Breakpoints**: Base (mobile), md (768px - tablet), lg (1024px - desktop)
- **Grid Layouts**: 
  - Mobile: single column
  - Tablet: 2 columns for services/benefits
  - Desktop: 3-4 columns for feature grids

## Dark Mode (Optional Toggle)
- Toggle icon: Golden moon/sun in top bar
- Inverts: Creamy white ↔ Black matte
- Maintains: Gold accents, wood textures
- Smooth transition: 0.3s ease

## Page-Specific Layouts

### Landing Page
- Hero: Full-viewport with barbershop image, centered headline (Playfair), gold CTA
- Benefits: 4-column grid (mobile stacks), leather cards with animated icons
- Pricing: 3-column comparison table, gold "Popular" badge on Pro plan
- QR Code section: Prominent scannable QR with explanation
- App Mockups: Side-by-side iPhone displays with screenshot carousels

### Barber Dashboard
- Left sidebar: Expandable menu with golden active state
- Main area: Widget grid (2x2 on desktop, stack on mobile)
- Calendar: Month view with time slots, drag-and-drop appointments
- Quick actions: Floating action buttons (gold, bottom-right) for "Imprevisto" and "Liberar Horário"

### Booking Page (QR Code Landing)
- Barber profile header: Photo, name, rating stars (gold)
- Service selection: Card grid with prices, durations
- Calendar picker: Gold accent on selected date/time
- Loyalty display: Progress bar with gold fill showing points

### Reports & Analytics
- Chart colors: Gold for revenue, dark wood for expenses, creamy white for comparisons
- Interactive graphs: Hover tooltips with detailed data
- Period selectors: Pill-style buttons with gold active state

This premium design system creates a sophisticated, professional barbershop platform that feels both modern and rooted in traditional craftsmanship.