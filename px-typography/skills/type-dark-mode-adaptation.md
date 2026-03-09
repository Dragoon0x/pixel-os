---
id: type-dark-mode-adaptation
name: Type Dark Mode Adaptation
domain: px-typography
version: 1.0.0
---
# Type Dark Mode Adaptation
**Purpose:** Apply type dark mode adaptation with the precision and specificity that separates interfaces people tolerate from interfaces people love — where every visual choice is backed by a measurement, a reason, and a production-tested standard.

## Why This Matters

Typography accounts for 90% of most interfaces. The text is what users actually read, and the typographic system determines whether they can read it comfortably, scan it efficiently, and understand the hierarchy instantly. Professional typography is invisible — users don't notice the type, they notice the interface feels 'clean.' Amateur typography is visible — users feel friction without knowing the type is causing it. Type is the most underleveraged design tool in interface work.

For type dark mode adaptation specifically, this is one of the craft details that users can't name but absolutely feel. When it's handled with intention, the interface communicates quality. When it's defaulted, the interface feels generic — and generic interfaces don't build trust, don't convert, and don't retain.

## The Specifications

Type scale (1.25 major third from 16px): 10, 12, 14, 16, 20, 24, 30, 36, 48, 60, 72. Max 5-6 sizes per screen. Body: 16px minimum everywhere (web and mobile). Line height: 1.5 for body (24px on 16px), 1.2-1.3 for headings. Letter-spacing: 0 for body, -0.01em to -0.025em for large headings (tightening compensates for optical looseness at large sizes). Line length: 50-75 characters (use max-width: 65ch on text containers).

Font loading: @font-face with font-display: swap (shows fallback immediately, swaps when loaded). Preload primary weight: <link rel='preload' href='font.woff2' as='font' type='font/woff2' crossorigin>. Subset to Latin (saves 60-80% file size). WOFF2 format only (98% browser support, best compression). Fallback stack: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif. Variable fonts: single file replaces 4-6 weight files.

## The Craft Technique

The Readability Test: set the interface to 50% zoom. Can you still read body text comfortably? If not, contrast or size is too low. At 200%: does anything overflow or break? The Font Pairing Audit: cover the headings and look at body text alone. Is it readable and pleasant? Cover the body and look at headings. Are they distinctive and appropriate? Uncover both — do they feel like one voice? If the fonts compete rather than complement, simplify to one family in two weights.

For type dark mode adaptation, apply this thinking by examining every instance in the product. Is each instance consistent with the system? Does each serve a clear purpose? Could a design reviewer point to any instance and say 'that's a default'? Every default is a missed opportunity for craft.

## Implementation Process

**Step 1: Audit.** Document every instance of type dark mode adaptation across the product. Screenshot them. Compare side by side. Where are the inconsistencies? Where does it deviate from the system?

**Step 2: Define the standard.** Set exact values based on the specifications above and your product's visual language. Not ranges — exact values. Two designers should independently produce identical results from the standard.

**Step 3: Tokenize.** Encode in design tokens (CSS custom properties for developers, Figma styles for designers). The standard should be applied through the system, not from memory. Memory drifts. Systems don't.

**Step 4: Test in context.** Verify with real content (not lorem ipsum), in dark mode, at mobile size, at the product's density level, and with accessibility tools. A spec that only works on a clean artboard is not a spec — it's a theory.

**Step 5: Document and govern.** Write down what, why, and where. Add to design system docs. When the standard evolves, update every instance — legacy inconsistencies compound faster than anyone expects.

## Real-World Application

**SaaS product:** type dark mode adaptation must work at high density without creating noise. Information is more important than aesthetics, but poor aesthetics make information harder to parse. Test with realistic data: 100 table rows, nested navigation, multiple KPI cards.

**Marketing site:** type dark mode adaptation must serve conversion. Every visual choice either moves the visitor toward the CTA or distracts. Test: cover the CTA with your hand — does the visual hierarchy still guide the eye to where the CTA is?

**Mobile app:** type dark mode adaptation must work at touch scale (44px targets, tighter spacing, same body text size). Every element competes for limited viewport — type dark mode adaptation must earn its pixels.

**Design system:** type dark mode adaptation must be tokenized, documented, and governed. Token captures the value. Documentation explains why. Governance manages change. Without all three, the system decays.

## Common Mistakes

Body text below 16px anywhere (causes pinch-to-zoom on mobile). Line lengths over 80 characters (eye loses its place on return). Heading levels that skip (H1 → H3 breaks visual hierarchy and accessibility). All-caps for body text or headings longer than 4 words (reduces reading speed 13-20%). More than 3 font weights on one screen (creates visual noise). Placeholder text at lower contrast than #757575 on white (fails WCAG AA).

For type dark mode adaptation specifically, the most common failure is inconsistency — handling it differently across screens. Every inconsistency cracks the interface's visual integrity, and users feel the accumulation even when they can't identify individual cracks.

## Quality Benchmark

Compare type dark mode adaptation in your interface to the same element in Linear, Stripe, Vercel, or Notion. Where does yours fall short? The gap between your implementation and best-in-class is the craft opportunity. The 200% zoom test reveals what's subconsciously felt at normal zoom.

## When to use

When type dark mode adaptation is pulling down the overall quality impression. When building or extending the design system. When a design review reveals inconsistency. When competitive analysis shows this as a differentiation gap.

