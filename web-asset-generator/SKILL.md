# Web Asset Generator - Complete Skill Documentation

This comprehensive guide enables Claude to generate professional web assets including favicons, PWA app icons, and Open Graph images for social media platforms.

## Core Functionality

The skill generates three primary asset types:
- **Favicons**: Browser tab icons in multiple sizes (16x16, 32x32, 96x96) plus favicon.ico
- **App Icons**: PWA icons for iOS/Android (180x180, 192x192, 512x512)
- **Social Media Images**: Open Graph images optimized for Facebook, Twitter, WhatsApp, and LinkedIn

## Key Workflows

### Source Material Options
Users can provide:
- Logo images (existing graphics)
- Emoji characters with smart suggestions
- Text slogans or taglines
- Combined logo + text overlays

### Generation Scripts

**For icons**: `scripts/generate_favicons.py`
- Accepts image files or emoji characters
- Supports `--suggest` flag for emoji recommendations
- Generates all standard favicon and app icon sizes

**For social images**: `scripts/generate_og_images.py`
- Creates platform-specific dimensions
- Supports text overlays with customizable colors
- Generates multiple format variants (square, 16:9, etc.)

## User Interaction Best Practices

The documentation emphasizes using **AskUserQuestion tool** with visual selection UI rather than plain text questions. This approach provides "clickable chips/tags instead of typing responses" and reduces errors through structured options.

### Standard Question Patterns Include:
1. Asset type selection (favicons, app icons, social images, or all)
2. Source material clarification (image, emoji, text, or combination)
3. Platform selection for social images
4. Color preferences for text-based designs
5. Code integration assistance with framework detection
6. Meta tag validation across platforms

## Code Integration Support

The system can auto-detect frameworks including Next.js, Astro, SvelteKit, Vue/Nuxt, Gatsby, and plain HTML, then intelligently place HTML meta tags in appropriate configuration files or layout components.

## Quality Assurance

Validation features check:
- File sizes against platform limits
- Dimension compliance with recommended specifications
- Format compatibility (PNG, JPG, WebP)
- WCAG contrast ratio compliance for accessibility

## Delivery Process

After generation, the workflow includes:
1. Moving assets to output directory
2. Displaying generated HTML tags
3. Offering code integration assistance
4. Providing testing tool links (Facebook Debugger, Twitter Card Validator, LinkedIn Post Inspector)
5. Final deployment instructions

## Technical Requirements

Requires Python 3.6+ with Pillow library; emoji features need additional `pilmoji` and `emoji` packages installed.
