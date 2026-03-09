---
id: above-fold-information-density
name: Above Fold Information Density
domain: px-hero
version: 1.0.0
---
# Above Fold Information Density
**Purpose:** Apply above fold information density with the precision and specificity that separates interfaces people tolerate from interfaces people love — where every visual choice is backed by a measurement, a reason, and a production-tested standard.

## Why This Matters

The hero section is the most important visual real estate on any page. It carries the full weight of first impression, value communication, and scroll motivation. A hero that works earns 8 more seconds of attention. A hero that doesn't earns a bounce. Three seconds is all you get — and the hero must simultaneously communicate what this is, who it's for, why it matters, and what to do next, through visual hierarchy alone.

For above fold information density specifically, this is one of the craft details that users can't name but absolutely feel. When it's handled with intention, the interface communicates quality. When it's defaulted, the interface feels generic — and generic interfaces don't build trust, don't convert, and don't retain.

## The Specifications

Hero headline: 48-72px bold desktop, 32-40px mobile. Max 12 words, max 2 lines. Letter-spacing -0.02em to -0.03em (tighten at large sizes). Line-height 1.1-1.2. Highest contrast color on page. The headline is the hero's hero — it must communicate primary value in the time it takes to read one sentence.

Hero layouts: Centered (headline/sub/CTA stacked center — universal, safe). Split (text left, product image right — product-focused). Full-bleed image (text overlaid with scrim — emotional, editorial). The layout choice follows the content: if the product is visually impressive, show it (split). If the outcome is emotional, show the emotion (full-bleed). If clarity is paramount, center everything.

## The Craft Technique

The 3-Second Test: show the hero to 5 people for 3 seconds each. Ask: What does this product do? Who is it for? What should you do? If they can't answer all three, the hero needs work. The Scroll Motivation Test: a hero that answers everything completely doesn't motivate scrolling. Create enough curiosity that the scroll feels natural. The Mobile-First Hero: design the mobile hero first. If the value proposition works in 375px width, it'll work everywhere. Mobile forces prioritization that desktop disguises.

For above fold information density, apply this thinking by examining every instance in the product. Is each instance consistent with the system? Does each serve a clear purpose? Could a design reviewer point to any instance and say 'that's a default'? Every default is a missed opportunity for craft.

## Implementation Process

**Step 1: Audit.** Document every instance of above fold information density across the product. Screenshot them. Compare side by side. Where are the inconsistencies? Where does it deviate from the system?

**Step 2: Define the standard.** Set exact values based on the specifications above and your product's visual language. Not ranges — exact values. Two designers should independently produce identical results from the standard.

**Step 3: Tokenize.** Encode in design tokens (CSS custom properties for developers, Figma styles for designers). The standard should be applied through the system, not from memory. Memory drifts. Systems don't.

**Step 4: Test in context.** Verify with real content (not lorem ipsum), in dark mode, at mobile size, at the product's density level, and with accessibility tools. A spec that only works on a clean artboard is not a spec — it's a theory.

**Step 5: Document and govern.** Write down what, why, and where. Add to design system docs. When the standard evolves, update every instance — legacy inconsistencies compound faster than anyone expects.

## Real-World Application

**SaaS product:** above fold information density must work at high density without creating noise. Information is more important than aesthetics, but poor aesthetics make information harder to parse. Test with realistic data: 100 table rows, nested navigation, multiple KPI cards.

**Marketing site:** above fold information density must serve conversion. Every visual choice either moves the visitor toward the CTA or distracts. Test: cover the CTA with your hand — does the visual hierarchy still guide the eye to where the CTA is?

**Mobile app:** above fold information density must work at touch scale (44px targets, tighter spacing, same body text size). Every element competes for limited viewport — above fold information density must earn its pixels.

**Design system:** above fold information density must be tokenized, documented, and governed. Token captures the value. Documentation explains why. Governance manages change. Without all three, the system decays.

## Common Mistakes

Headlines that describe product features instead of user outcomes. Hero images that are decorative instead of demonstrating the product. No CTA above the fold. Multiple competing CTAs with equal visual weight. Background videos that delay LCP past 2.5 seconds. Social proof that looks fake (stock photos, generic names, vague quotes).

For above fold information density specifically, the most common failure is inconsistency — handling it differently across screens. Every inconsistency cracks the interface's visual integrity, and users feel the accumulation even when they can't identify individual cracks.

## Quality Benchmark

Compare above fold information density in your interface to the same element in Linear, Stripe, Vercel, or Notion. Where does yours fall short? The gap between your implementation and best-in-class is the craft opportunity. The 200% zoom test reveals what's subconsciously felt at normal zoom.

## When to use

When above fold information density is pulling down the overall quality impression. When building or extending the design system. When a design review reveals inconsistency. When competitive analysis shows this as a differentiation gap.

