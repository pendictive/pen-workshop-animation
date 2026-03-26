# Workshop Guide: Animation, Motion & Physics

Work through each exercise in order. Open the starter HTML file in your browser and your editor side by side. Each file has `EXERCISE` comments telling you exactly what to add.

---

## Exercise 01 — CSS Transitions
**File:** `starter/exercises/01-transitions.html`
**Time:** ~20 min

Make property changes animate smoothly instead of snapping instantly.

**Tasks:**
- 1a-1f: Add transitions to a hover card (background, border, shadow, icon scale, text color)
- 1g (Bonus): Use comma-separated transitions with different durations per property

**What to observe:**
- Try different durations — what feels snappy? What feels sluggish?
- Try `transition: all 0.3s` vs listing specific properties. Why is `all` usually a bad idea?
- Remove the transition and compare — even 200ms makes a big difference

---

## Exercise 02 — CSS Transforms
**File:** `starter/exercises/02-transforms.html`
**Time:** ~20 min

Transforms move elements visually without affecting layout — this is key for performance.

**Tasks:**
- 2a-2d: Apply individual transforms (translate, rotate, scale, skew)
- 2e: Combine multiple transforms in one declaration — try reordering them!
- 2f: Change the pivot point with `transform-origin`

**What to observe:**
- Open DevTools Performance tab. Transforms only trigger "Composite" — no Layout or Paint
- Compare: animate `margin-top` vs `translateY`. Record both in the Performance tab

---

## Exercise 03 — Keyframe Animations
**File:** `starter/exercises/03-keyframes.html`
**Time:** ~30 min

Keyframes let you define multi-step animations that play automatically.

**Tasks:**
- 3a: Pulse animation (scale + opacity)
- 3b: Float animation (translateY loop)
- 3c: Spin animation (continuous rotation)
- 3d: Multi-step color shift
- 3e (Bonus): Staggered bar chart entrance with `animation-delay`

**What to observe:**
- `animation-fill-mode: both` fills backwards (during delay) AND forwards (keeps end state) — essential for staggered entrance animations
- `forwards` alone keeps the end state, but `both` also applies the 0% keyframe during `animation-delay`
- Try `animation-direction: alternate` on the pulse — how does it differ?

---

## Exercise 04 — Custom Easing & Cubic Bezier
**File:** `starter/exercises/04-easing.html`
**Time:** ~25 min

Easing is what separates mechanical motion from natural-feeling motion.

**Tasks:**
- 4a: Compare the 5 built-in easing functions side by side
- 4b: Create an overshoot curve with `cubic-bezier`
- 4c: Create a "snap" curve (fast start, hard stop)
- 4d: Use the modern `linear()` function for a bounce effect

**What to observe:**
- `ease-out` is almost always the right default for UI — things arrive quickly and settle
- `ease-in` feels sluggish for UI because users wait for it to "get going"
- Open [cubic-bezier.com](https://cubic-bezier.com) and experiment

---

## Exercise 05 — Scroll-Driven Animations
**File:** `starter/exercises/05-scroll-driven.html`
**Time:** ~30 min

Pure CSS animations tied to scroll position — no JavaScript needed.

**Tasks:**
- 5a: Build a scroll progress bar using `animation-timeline: scroll()`
- 5b: Fade in cards as they enter view using `animation-timeline: view()`
- 5c (Bonus): Create a parallax effect

**What to observe:**
- These run on the compositor thread — buttery smooth even on slow devices
- `animation-range: entry 0% entry 100%` means "animate while the element is entering"
- This replaces IntersectionObserver-based libraries for many use cases

**Note:** Requires Chrome 115+, Edge 115+, Firefox 130+, or Safari 18.4+.

---

## Exercise 05b — Modal Transitions
**File:** `starter/exercises/05b-modal.html`
**Time:** ~25 min

Bridge the gap from CSS-only to JS: CSS handles the animation, JS only toggles a class.

**Tasks:**
- 5b-a: Add CSS transitions for opacity and transform on the overlay and modal
- 5b-b: Implement `openModal()` / `closeModal()` in JS (toggle `.open` class)
- 5b-c (Bonus): Add `@starting-style` for first-render animation

**What to observe:**
- The bounce easing on the modal gives it a satisfying "pop"
- `visibility` must be transitioned alongside `opacity` so the overlay stops capturing clicks when hidden
- `@starting-style` solves the real-world problem of animating elements on first render

---

## Exercise 06 — The FLIP Technique
**File:** `starter/exercises/06-flip.html`
**Time:** ~35 min

Animate layout changes (grid reflows, reorders) at 60fps.

**Tasks:**
- 6a: Implement the FLIP algorithm:
  1. **F**irst — `getBoundingClientRect()` on each element
  2. Change the layout (callback)
  3. **L**ast — `getBoundingClientRect()` again
  4. **I**nvert — calculate deltas, apply as transform
  5. **P**lay — animate the transform away with `element.animate()`

**What to observe:**
- Without FLIP, layout changes are instant and jarring
- The browser does the expensive layout calculation once, then animates cheaply with transforms
- Try the shuffle button — same technique works for reordering

---

## Exercise 07 — Web Animations API
**File:** `starter/exercises/07-waapi.html`
**Time:** ~30 min

JavaScript control over animations: play, pause, reverse, scrub.

**Tasks:**
- 7a: Create a circular path animation with `element.animate()`
- 7b: Wire up play/pause/reverse/cancel buttons
- 7c: Build a timeline scrubber using `animation.currentTime`
- 7d (Bonus): Add a composited pulse with `composite: 'add'`

**What to observe:**
- WAAPI runs on the compositor thread, like CSS animations
- `composite: 'add'` lets you layer animations without them overwriting each other
- With additive scale, `scale(0)` means "no change" and `scale(0.3)` means "30% bigger" — values are added to the base, not multiplied
- Setting `currentTime` is how you build scroll-linked animations in JS

---

## Exercise 08 — Spring Physics
**File:** `starter/exercises/08-springs.html`
**Time:** ~40 min

The core physics simulation. Springs feel natural because they model real-world forces.

**Tasks:**
- 8a: Implement the spring equation: `F = -k * x - b * v`
  - Each frame: calculate force, acceleration, velocity, position
  - Apply as `translateY` on the ball
  - Stop when settled (velocity and position near zero)
- 8b (Bonus): Make the ball draggable — capture pointer velocity on release

**What to observe:**
- High stiffness + low damping = bouncy
- Low stiffness + high damping = sluggish
- High stiffness + high damping = snappy (most UI animations)
- The canvas trail visualizes the spring's oscillation over time

---

## Exercise 09 — Gesture-Driven Motion
**File:** `starter/exercises/09-gestures.html`
**Time:** ~40 min

Build a Tinder-style swipe card stack combining drag tracking, velocity, and spring physics.

**Tasks:**
- 9a: Track pointer events:
  - `pointerdown`: start tracking, capture pointer
  - `pointermove`: update offset, calculate velocity, apply transform + rotation
  - `pointerup`: decide — fly off (fast swipe or far drag) or spring back

**What to observe:**
- Smoothed velocity (`0.8 * old + 0.2 * new`) prevents jittery readings
- The rotation tied to X offset gives the card a natural "tilt"
- The spring-back on cancel uses the same overshoot easing from Exercise 04

---

## Exercise 10 — Motion & Accessibility
**File:** `starter/exercises/10-accessibility.html`
**Time:** ~25 min

Not everyone wants animation. Vestibular disorders can make motion nauseating.

**Tasks:**
- 10a: Add `@media (prefers-reduced-motion: reduce)` overrides
- 10b: Add `html[data-reduce-motion="true"]` overrides for a manual toggle
- 10c: Implement the toggle (set data attribute + persist to localStorage)
- 10d: On load, check both localStorage and `matchMedia`
- 10e (Bonus): Listen for OS preference changes in real-time

**Guidelines:**
- Decorative animation (gradient, bounce) → remove entirely
- Functional animation (spinner) → slow down, don't remove
- Transitions (notification) → fade instead of slide
- Always provide a manual toggle — don't rely only on OS settings

---

## Wrap-up

After completing all exercises, you should understand:

1. **CSS transitions** animate between two states
2. **CSS transforms** are GPU-composited and cheap — always prefer them
3. **Keyframes** define reusable, multi-step animations
4. **Easing** gives motion personality — ease-out for UI, custom curves for character
5. **Scroll-driven animations** replace JS scroll libraries with pure CSS
6. **FLIP** makes layout animations possible at 60fps
7. **Web Animations API** gives you programmatic control
8. **Spring physics** model real-world forces for natural feel
9. **Gesture tracking** combines pointer events with velocity calculation
10. **Accessibility** means respecting user preferences, always

---

## Further Reading

- **View Transitions API** — Animate between page navigations or DOM state changes. The browser snapshots the old and new states, then cross-fades them. [MDN: View Transitions](https://developer.mozilla.org/en-US/docs/Web/API/View_Transitions_API)
- **`@starting-style`** — Define the initial state for elements appearing for the first time (introduced in Exercise 05b).
- **`transition-behavior: allow-discrete`** — Transition `display` and `visibility` directly, eliminating `visibility: hidden` hacks.
- **Motion One / GSAP** — Popular animation libraries that build on the concepts you learned here.
