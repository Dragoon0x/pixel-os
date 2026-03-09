---
id: motion-performance-optimization
name: Motion Performance Optimization
domain: px-motion
version: 1.0.0
---
# Motion Performance Optimization
**Purpose:** Apply motion performance optimization with the precision and specificity that separates interfaces people tolerate from interfaces people love — where every visual choice is backed by a measurement, a reason, and a production-tested standard.

## Why This Matters

Motion in interfaces serves three functions: feedback (confirming an action registered), continuity (showing spatial relationships through time), and personality (making the interface feel alive rather than mechanical). Motion without purpose is decoration that slows the product. Motion with purpose is communication that makes the interface feel responsive, coherent, and polished. The key rule: if you can't articulate what the animation communicates, remove it.

For motion performance optimization specifically, this is one of the craft details that users can't name but absolutely feel. When it's handled with intention, the interface communicates quality. When it's defaulted, the interface feels generic — and generic interfaces don't build trust, don't convert, and don't retain.

## The Specifications

Easing: ease-out cubic-bezier(0.0, 0.0, 0.2, 1) for entering elements (fast start, gentle landing). ease-in cubic-bezier(0.4, 0.0, 1, 1) for leaving elements (gentle start, fast exit). ease-in-out cubic-bezier(0.4, 0.0, 0.2, 1) for state changes in place. Linear only for progress bars. Spring physics (stiffness:300, damping:30 in Framer Motion) for natural-feeling interactions.

Performance: ONLY animate transform and opacity (GPU-accelerated, 60fps). NEVER animate width, height, top, left, margin, padding (trigger layout recalculation = jank). Use transform: translateX() not left. Use transform: scale() not width. will-change: transform on elements that animate frequently. Animation frame budget: 16.67ms per frame at 60fps.

## The Craft Technique

The Purpose Test: for every animation, ask 'what does this communicate?' If 'it looks cool' → remove it. If 'it confirms the action' or 'shows spatial relationship' → keep it. The Performance Test: profile on a mid-range Android phone. If any animation drops below 30fps, simplify or remove it. Users with lower-end devices perceive animation jank as instability. The Subtlety Test: can you tell the animation is happening without looking for it? Good UI animation is felt but not noticed. Bad animation demands attention.

For motion performance optimization, apply this thinking by examining every instance in the product. Is each instance consistent with the system? Does each serve a clear purpose? Could a design reviewer point to any instance and say 'that's a default'? Every default is a missed opportunity for craft.

## Implementation Process

**Step 1: Audit.** Document every instance of motion performance optimization across the product. Screenshot them. Compare side by side. Where are the inconsistencies? Where does it deviate from the system?

**Step 2: Define the standard.** Set exact values based on the specifications above and your product's visual language. Not ranges — exact values. Two designers should independently produce identical results from the standard.

**Step 3: Tokenize.** Encode in design tokens (CSS custom properties for developers, Figma styles for designers). The standard should be applied through the system, not from memory. Memory drifts. Systems don't.

**Step 4: Test in context.** Verify with real content (not lorem ipsum), in dark mode, at mobile size, at the product's density level, and with accessibility tools. A spec that only works on a clean artboard is not a spec — it's a theory.

**Step 5: Document and govern.** Write down what, why, and where. Add to design system docs. When the standard evolves, update every instance — legacy inconsistencies compound faster than anyone expects.

## Real-World Application

**SaaS product:** motion performance optimization must work at high density without creating noise. Information is more important than aesthetics, but poor aesthetics make information harder to parse. Test with realistic data: 100 table rows, nested navigation, multiple KPI cards.

**Marketing site:** motion performance optimization must serve conversion. Every visual choice either moves the visitor toward the CTA or distracts. Test: cover the CTA with your hand — does the visual hierarchy still guide the eye to where the CTA is?

**Mobile app:** motion performance optimization must work at touch scale (44px targets, tighter spacing, same body text size). Every element competes for limited viewport — motion performance optimization must earn its pixels.

**Design system:** motion performance optimization must be tokenized, documented, and governed. Token captures the value. Documentation explains why. Governance manages change. Without all three, the system decays.

## Common Mistakes

Animating everything (when everything moves, nothing stands out). Durations too slow (>500ms for simple transitions = UI feels laggy). Hover animations with no touch alternative (hover doesn't exist on mobile). Entrance animations that delay content visibility (users came for the content, not the show). Not testing on real devices with reduced-motion preferences enabled.

For motion performance optimization specifically, the most common failure is inconsistency — handling it differently across screens. Every inconsistency cracks the interface's visual integrity, and users feel the accumulation even when they can't identify individual cracks.

## Quality Benchmark

Compare motion performance optimization in your interface to the same element in Linear, Stripe, Vercel, or Notion. Where does yours fall short? The gap between your implementation and best-in-class is the craft opportunity. The 200% zoom test reveals what's subconsciously felt at normal zoom.

## When to use

When motion performance optimization is pulling down the overall quality impression. When building or extending the design system. When a design review reveals inconsistency. When competitive analysis shows this as a differentiation gap.

