---
id: spacing-inconsistency-detection
name: Spacing Inconsistency Detection
domain: px-spacing
version: 1.0.0
---
# Spacing Inconsistency Detection
**Purpose:** Apply spacing inconsistency detection with the precision and specificity that separates interfaces people tolerate from interfaces people love — where every visual choice is backed by a measurement, a reason, and a production-tested standard.

## Why This Matters

Spacing is the most undervalued visual design tool. It creates grouping (Gestalt proximity — elements closer together are perceived as related), establishes hierarchy (more space around an element = more importance), provides rhythm (consistent spacing creates visual order), and determines density (compact vs comfortable). Most interface inconsistency is spacing inconsistency — 13px here, 17px there, 24px somewhere else. A spacing system constrains every value to a defined scale, eliminating visual noise.

For spacing inconsistency detection specifically, this is one of the craft details that users can't name but absolutely feel. When it's handled with intention, the interface communicates quality. When it's defaulted, the interface feels generic — and generic interfaces don't build trust, don't convert, and don't retain.

## The Specifications

Proximity rules: related elements 8-12px apart. Unrelated elements 24-48px apart. The gap between groups MUST be at least 2x the gap within groups — otherwise the grouping doesn't read visually. Section headings: more space above (connecting to parent section) than below (connecting to their content) — 48px above, 16-24px below.

8px base grid: 4 (tight exception), 8, 12, 16, 24, 32, 48, 64, 96, 128. Every padding, margin, and gap must be a value from this scale. The 4px half-step exists for: badge padding, icon-to-text gaps, compact component internal spacing. In CSS/Tailwind: space-1 (4px), space-2 (8px), space-3 (12px), space-4 (16px), space-6 (24px), space-8 (32px), space-12 (48px), space-16 (64px), space-24 (96px).

## The Craft Technique

The Spacing Audit: inspect any screen with a ruler overlay. Is every value from the scale? Are related elements closer than unrelated ones? Is vertical rhythm consistent? One off-grid value breaks the rhythm. The Density Test: can you identify 3 density levels? Compact (data-heavy), comfortable (default), spacious (marketing). One density can't serve all contexts. The Optical Test: sometimes mathematically equal spacing looks optically unequal. A heading with 24px above and 24px below visually appears closer to the content below because descenders and ascenders create visual mass. Adjust optically.

For spacing inconsistency detection, apply this thinking by examining every instance in the product. Is each instance consistent with the system? Does each serve a clear purpose? Could a design reviewer point to any instance and say 'that's a default'? Every default is a missed opportunity for craft.

## Implementation Process

**Step 1: Audit.** Document every instance of spacing inconsistency detection across the product. Screenshot them. Compare side by side. Where are the inconsistencies? Where does it deviate from the system?

**Step 2: Define the standard.** Set exact values based on the specifications above and your product's visual language. Not ranges — exact values. Two designers should independently produce identical results from the standard.

**Step 3: Tokenize.** Encode in design tokens (CSS custom properties for developers, Figma styles for designers). The standard should be applied through the system, not from memory. Memory drifts. Systems don't.

**Step 4: Test in context.** Verify with real content (not lorem ipsum), in dark mode, at mobile size, at the product's density level, and with accessibility tools. A spec that only works on a clean artboard is not a spec — it's a theory.

**Step 5: Document and govern.** Write down what, why, and where. Add to design system docs. When the standard evolves, update every instance — legacy inconsistencies compound faster than anyone expects.

## Real-World Application

**SaaS product:** spacing inconsistency detection must work at high density without creating noise. Information is more important than aesthetics, but poor aesthetics make information harder to parse. Test with realistic data: 100 table rows, nested navigation, multiple KPI cards.

**Marketing site:** spacing inconsistency detection must serve conversion. Every visual choice either moves the visitor toward the CTA or distracts. Test: cover the CTA with your hand — does the visual hierarchy still guide the eye to where the CTA is?

**Mobile app:** spacing inconsistency detection must work at touch scale (44px targets, tighter spacing, same body text size). Every element competes for limited viewport — spacing inconsistency detection must earn its pixels.

**Design system:** spacing inconsistency detection must be tokenized, documented, and governed. Token captures the value. Documentation explains why. Governance manages change. Without all three, the system decays.

## Common Mistakes

Eyeballing spacing instead of the scale (accumulating inconsistency). Same padding on all sides when content is asymmetric. Section spacing too tight (sections blur together) or too loose (page feels empty). Not adapting spacing for mobile — desktop spacing on mobile wastes 30% of the viewport. Nested padding that compounds (card with 24px padding containing a section with 24px padding = 48px total, which may be too much).

For spacing inconsistency detection specifically, the most common failure is inconsistency — handling it differently across screens. Every inconsistency cracks the interface's visual integrity, and users feel the accumulation even when they can't identify individual cracks.

## Quality Benchmark

Compare spacing inconsistency detection in your interface to the same element in Linear, Stripe, Vercel, or Notion. Where does yours fall short? The gap between your implementation and best-in-class is the craft opportunity. The 200% zoom test reveals what's subconsciously felt at normal zoom.

## When to use

When spacing inconsistency detection is pulling down the overall quality impression. When building or extending the design system. When a design review reveals inconsistency. When competitive analysis shows this as a differentiation gap.

