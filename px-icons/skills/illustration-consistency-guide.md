---
id: illustration-consistency-guide
name: Illustration Consistency Guide
domain: px-icons
version: 1.0.0
---
# Illustration Consistency Guide
**Purpose:** Apply illustration consistency guide with the precision and specificity that separates interfaces people tolerate from interfaces people love — where every visual choice is backed by a measurement, a reason, and a production-tested standard.

## Why This Matters

Icons are the visual shorthand of interfaces. A well-designed icon set reveals more about design quality than almost any other element, because icon consistency requires sustained discipline across dozens of individual graphics. The craft is not in individual icons but in the system — consistent stroke weights, consistent optical sizing, consistent metaphors, and consistent integration with surrounding UI elements.

For illustration consistency guide specifically, this is one of the craft details that users can't name but absolutely feel. When it's handled with intention, the interface communicates quality. When it's defaulted, the interface feels generic — and generic interfaces don't build trust, don't convert, and don't retain.

## The Specifications

Icon states: default (#6B7280), hover (#374151 or primary), active (primary), disabled (#D1D5DB). For filled variant icons: same logic with fill. Transition: 150ms ease. Never use color ALONE for state change — add background tint or transform for colorblind accessibility.

Icon grid: 24x24px canvas, 2px padding = 20x20px live area. Keyline shapes: circles 20px diameter, squares 18x18px, horizontal rectangles 20x16px, vertical rectangles 16x20px. These keylines ensure different shapes appear the same visual size. All icons fill the live area consistently — don't make some icons 14px within the 20px area.

## The Craft Technique

The Weight Test: lay all icons in a grid. Squint. Do they appear the same visual weight? If some look heavier, their stroke or fill density is inconsistent. The Recognition Test: show each icon without label to 5 people. Can 4 of 5 identify the meaning? If not, the icon needs a label. Labels are a usability decision, not a design failure. The Integration Test: place icons next to text in actual UI. Is the alignment optically correct? Is the size proportional? Do they feel native to the typography?

For illustration consistency guide, apply this thinking by examining every instance in the product. Is each instance consistent with the system? Does each serve a clear purpose? Could a design reviewer point to any instance and say 'that's a default'? Every default is a missed opportunity for craft.

## Implementation Process

**Step 1: Audit.** Document every instance of illustration consistency guide across the product. Screenshot them. Compare side by side. Where are the inconsistencies? Where does it deviate from the system?

**Step 2: Define the standard.** Set exact values based on the specifications above and your product's visual language. Not ranges — exact values. Two designers should independently produce identical results from the standard.

**Step 3: Tokenize.** Encode in design tokens (CSS custom properties for developers, Figma styles for designers). The standard should be applied through the system, not from memory. Memory drifts. Systems don't.

**Step 4: Test in context.** Verify with real content (not lorem ipsum), in dark mode, at mobile size, at the product's density level, and with accessibility tools. A spec that only works on a clean artboard is not a spec — it's a theory.

**Step 5: Document and govern.** Write down what, why, and where. Add to design system docs. When the standard evolves, update every instance — legacy inconsistencies compound faster than anyone expects.

## Real-World Application

**SaaS product:** illustration consistency guide must work at high density without creating noise. Information is more important than aesthetics, but poor aesthetics make information harder to parse. Test with realistic data: 100 table rows, nested navigation, multiple KPI cards.

**Marketing site:** illustration consistency guide must serve conversion. Every visual choice either moves the visitor toward the CTA or distracts. Test: cover the CTA with your hand — does the visual hierarchy still guide the eye to where the CTA is?

**Mobile app:** illustration consistency guide must work at touch scale (44px targets, tighter spacing, same body text size). Every element competes for limited viewport — illustration consistency guide must earn its pixels.

**Design system:** illustration consistency guide must be tokenized, documented, and governed. Token captures the value. Documentation explains why. Governance manages change. Without all three, the system decays.

## Common Mistakes

Mixing icon libraries (Heroicons + Material = inconsistent strokes and metaphors). Icons too detailed below 20px (details become noise). Using icons without labels for non-universal concepts. Color-only state changes (invisible to colorblind users). SVG icons without viewBox attribute (causes sizing issues). Not including aria-label or aria-hidden on icons.

For illustration consistency guide specifically, the most common failure is inconsistency — handling it differently across screens. Every inconsistency cracks the interface's visual integrity, and users feel the accumulation even when they can't identify individual cracks.

## Quality Benchmark

Compare illustration consistency guide in your interface to the same element in Linear, Stripe, Vercel, or Notion. Where does yours fall short? The gap between your implementation and best-in-class is the craft opportunity. The 200% zoom test reveals what's subconsciously felt at normal zoom.

## When to use

When illustration consistency guide is pulling down the overall quality impression. When building or extending the design system. When a design review reveals inconsistency. When competitive analysis shows this as a differentiation gap.

