# Pet-Friendly Housing Finder - Design Guidelines

## Design Approach

**Reference-Based Strategy**: Drawing inspiration from Airbnb's property showcase, Zillow's search functionality, and Rover's pet-friendly interface to create a warm, trust-building experience for pet owners seeking housing.

**Core Principle**: Balance professional real estate presentation with approachable, pet-friendly warmth.

## Layout System

**Spacing Units**: Use Tailwind spacing of 2, 4, 6, 8, 12, 16, 20, and 24 as primary rhythm. Container max-width of `max-w-7xl` for main content, `max-w-4xl` for forms.

**Grid Strategy**:
- Property listings: 3-column grid (lg:grid-cols-3 md:grid-cols-2 grid-cols-1)
- Search filters: 4-column layout for desktop, stack on mobile
- Feature highlights: 2-column split for text + image pairings

## Typography Hierarchy

**Font Stack**: 
- Primary: Inter or DM Sans (modern, friendly sans-serif)
- Accent: Outfit or Plus Jakarta Sans for headings

**Scale**:
- H1 (Hero): text-5xl lg:text-6xl, font-bold
- H2 (Sections): text-3xl lg:text-4xl, font-semibold
- H3 (Card titles): text-xl, font-semibold
- Body: text-base, font-normal
- Small (Meta): text-sm, font-medium
- Tiny (Labels): text-xs, uppercase tracking-wide

## Core Components

### Navigation
Top navigation bar with logo left, search bar center (on desktop), and user profile/menu right. Sticky on scroll with subtle shadow. Include "List Your Property" CTA button.

### Hero Section
Full-width hero (h-[600px]) featuring a warm, lifestyle image of happy pet owner in their home or outdoor space with pet. Overlay with centered search module containing:
- Location input with autocomplete
- Pet type selector (dog/cat/other with icons)
- Price range slider
- Primary "Search Properties" button with blurred backdrop

### Pet Profile Module
Multi-step card interface (max-w-2xl centered):
- Step 1: Pet type selection with large icon buttons
- Step 2: Pet details (breed, size, weight) with dropdown selectors
- Step 3: Special needs checkboxes (yard required, multiple pets, etc.)
- Progress indicator at top, "Continue" button bottom-right

### Property Cards
Elevated cards (rounded-2xl, shadow-md) with:
- Property image carousel (aspect-video, rounded-t-2xl)
- Pet deposit badge (absolute top-right on image)
- Title + location (truncate text)
- Key details row: beds, baths, sqft
- Pet amenities row: icon badges (dog park, pet wash, no breed restrictions)
- Price (large, bold) + "View Details" link

### Filter Sidebar
Fixed left sidebar (desktop) or slide-in drawer (mobile) at w-80 containing:
- Price range slider with inputs
- Location radius selector
- Pet policy filters (checkboxes): breed restrictions, weight limits, deposit range
- Amenity checkboxes: yard, dog park, pet wash station, nearby trails
- "Apply Filters" sticky button at bottom

### AI Recommendations Section
Highlighted container (rounded-3xl, gradient border) with:
- "Matches for [Pet Name]" heading with sparkle icon
- 2-column grid showing top 4 recommendations
- Each card includes AI insight badge ("Great backyard for active dogs")
- "See All Recommendations" link

### Property Detail View
Hero image gallery (masonry grid of 5 images, main image large left, 4 smaller right)
Two-column layout below:
- Left (2/3 width): Description, amenities grid, pet policies, neighborhood info
- Right (1/3 width): Sticky booking/inquiry card with contact form

### Amenity Badges
Pill-shaped badges (rounded-full, px-4 py-2) with icons from Heroicons:
- Green check icons for included amenities
- Icon + text combinations
- Group in flex wrap container

### Trust Indicators
Include throughout:
- Verified landlord badges
- Pet owner reviews with 5-star ratings
- "Recently updated" timestamps
- "X pet owners viewed" social proof

## Images

**Hero Section**: Lifestyle photo showing diverse pet owner with their pet in a welcoming home environment (golden hour lighting, warm tones). Image should convey comfort and belonging.

**Property Cards**: High-quality exterior/interior shots prioritizing outdoor spaces like yards, balconies, nearby parks. Include subtle pet-related elements when possible (dog bowl, cat tree visible).

**Feature Section**: Alternating image-text pairs showing amenities - dog park action shots, pet washing stations, spacious yards.

**Testimonials**: Circular profile photos of pet owners with their pets (authentic, candid shots).

## Interaction Patterns

**Buttons**: Primary buttons with rounded-lg, px-6 py-3, font-semibold. Glass-morphism style for buttons on images (backdrop-blur-md).

**Cards**: Hover lift effect (translate-y-1, shadow-lg transition)

**Form Inputs**: Rounded-xl, border focus states, helper text below in muted style

**Icons**: Use Heroicons outline style throughout, size-6 for standard, size-8 for featured

## Page Sections (Marketing/Landing)

1. **Hero** with search (h-[600px])
2. **How It Works** (3-column icon + text grid, py-20)
3. **Featured Properties** (carousel or grid of 6, py-16)
4. **AI Recommendations Preview** (gradient container, py-24)
5. **Amenities Showcase** (2-column image-text alternating, py-20 each)
6. **Testimonials** (3-column grid with pet owner photos, py-20)
7. **CTA Section** ("Start Your Search" large button, centered, py-24)
8. **Footer** with newsletter signup, quick links, social media icons

**Vertical Rhythm**: Consistent py-16 to py-24 for desktop sections, py-12 for mobile.