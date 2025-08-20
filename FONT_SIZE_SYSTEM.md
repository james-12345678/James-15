# Comprehensive Font System - Builder.io Inspired

## Typography Foundation

### Font Family
Primary: **Poppins** (matching Builder.io)
- Weights: 400 (regular), 500 (medium), 600 (semibold), 700 (bold)
- Fallback: system-ui, sans-serif

### Responsive Typography Scale

#### Display & Headlines
- **H1 (Hero titles)**: `text-3xl sm:text-4xl lg:text-5xl xl:text-6xl font-bold` (30px → 36px → 48px → 60px)
- **H2 (Section headers)**: `text-2xl sm:text-3xl lg:text-4xl font-bold` (24px → 30px → 36px)
- **H3 (Subsection headers)**: `text-xl sm:text-2xl lg:text-3xl font-semibold` (20px → 24px → 30px)
- **H4 (Card titles)**: `text-lg sm:text-xl font-semibold` (18px → 20px)
- **H5 (Small headers)**: `text-base sm:text-lg font-medium` (16px → 18px)

#### Body Text
- **Large body**: `text-base sm:text-lg` (16px → 18px)
- **Regular body**: `text-sm sm:text-base` (14px → 16px)
- **Small body**: `text-xs sm:text-sm` (12px → 14px)
- **Caption**: `text-xs` (12px) - Limited use

#### Interactive Elements
- **Primary buttons**: `text-sm sm:text-base font-semibold`
- **Secondary buttons**: `text-sm font-medium`
- **Navigation links**: `text-sm font-medium`
- **Form labels**: `text-sm font-medium`

## Spacing Standards

### Section Spacing
- **Large sections**: `py-16 sm:py-20 lg:py-24`
- **Medium sections**: `py-12 sm:py-16 lg:py-20`
- **Small sections**: `py-8 sm:py-12 lg:py-16`

### Content Spacing
- **Hero section**: `mb-8 sm:mb-12 lg:mb-16`
- **Section headers**: `mb-6 sm:mb-8 lg:mb-12`
- **Paragraphs**: `mb-4 sm:mb-6`
- **Cards/components**: `gap-6 sm:gap-8`

### Container Standards
- **Max width**: `max-w-7xl mx-auto`
- **Padding**: `px-4 sm:px-6 lg:px-8`

## Implementation Guidelines

### Font Weight Usage
- **Bold (700)**: Headlines, important CTAs
- **Semibold (600)**: Subheadings, card titles
- **Medium (500)**: Navigation, form labels, secondary buttons
- **Regular (400)**: Body text, descriptions

### Line Height Standards
- **Headlines**: `leading-tight` (1.25)
- **Body text**: `leading-relaxed` (1.625)
- **UI text**: `leading-normal` (1.5)

### Color Hierarchy
- **Primary text**: `text-foreground`
- **Secondary text**: `text-muted-foreground`
- **Emphasized text**: `text-foreground` with font weight
- **De-emphasized**: `text-muted-foreground/80`

## Mobile-First Approach
1. Always start with smallest screen size
2. Use `sm:` for tablets (640px+)
3. Use `lg:` for desktop (1024px+)
4. Use `xl:` for large screens (1280px+)

## Accessibility
- Minimum font size: 14px (text-sm)
- High contrast ratios maintained
- Sufficient spacing for touch targets (44px minimum)
- Clear hierarchy with consistent scaling
