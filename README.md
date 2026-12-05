# TuteDude Task 10 – Laundry Services Hero Image Animation

## 1. Project Description

This project extends the **FreshFold – Laundry Services** responsive website from previous tasks by adding a smooth, continuous pure-CSS animation to the hero section's laundry image. All existing layout, navigation, CSS-only hamburger menu, and CTA button hover effects are preserved.

## 2. Objective

To learn and demonstrate pure CSS `@keyframes` animations and 2D `transform` functions (`translate()`, `rotate()`, `scaleX()`, `scaleY()`) by combining an orbit-like rotational movement with a periodic squeezing/compressing effect using nested HTML elements.

## 3. Existing Website Features

- **Brand & Navigation Bar:** `FreshFold` logo, semantic navigation links (`Home`, `Services`, `About Us`, `Contact Us`), and user badge (`Samendra Bankar`).
- **Hero Section:** Intro tagline (`YOUR LAUNDRY, OUR CARE`), main heading, service description, `Book a Service Today` CTA button with Task 9 hover scale/rotate transform, and the laundry service hero image.
- **Responsive Layouts:** Tailored layouts for Desktop (`1366px`), Tablet (`768px`), and Mobile (`375px` / `<= 480px`).
- **CSS-Only Hamburger Menu:** Accessible mobile slide-down navigation panel triggered via CSS `:focus` / `:focus-within` without JavaScript.
- **Keyboard Focus States:** Visible `:focus-visible` outlines on interactive links and buttons.

## 4. New Hero Image Animation Features

- **Orbit-Like Rotation (`orbitMovement`):** The outer `.hero-image-orbit` wrapper gently moves along a small orbital path around its resting position while tilting slightly clockwise and anticlockwise.
- **Periodic Squeezing (`squeezeEffect`):** The inner `.hero-image` smoothly compresses horizontally (`scaleX(0.92)`) and stretches vertically (`scaleY(1.07)`) at selected intervals, followed by a subtle rebound before returning to its normal `scale(1, 1)` proportions.
- **Non-Overriding Nested Structure:** Separating the orbit transform (`.hero-image-orbit`) from the squeeze transform (`.hero-image`) ensures neither animation overwrites the other's `transform` property.

## 5. Technologies Used

- **HTML5** (semantic structure)
- **CSS3** (Flexbox, CSS Custom Properties, `@keyframes`, `transform`, `animation`, Media Queries)
- No JavaScript, Bootstrap, Tailwind CSS, or external animation libraries.

## 6. Project Folder Structure

```text
TuteDude-Task-10-Laundry-Animation/
├── index.html
├── style.css
├── README.md
├── .gitignore
└── assets/
    └── images/
        └── laundry-service.jpg
```

## 7. How to Run the Project

1. Open the `TuteDude-Task-10-Laundry-Animation` folder.
2. Double-click `index.html` to open it in any modern web browser, or serve the folder with a local static server (e.g., VS Code Live Server or `python -m http.server`).
3. Resize the browser window or use DevTools Device Toolbar to inspect Desktop (`1366px`), Tablet (`768px`), and Mobile (`375px`) views.

## 8. Explanation of CSS `@keyframes`

`@keyframes` defines the intermediate steps (waypoints from `0%` to `100%`) of a CSS animation. The browser smoothly interpolates styles between each percentage stop, allowing continuous motion without JavaScript.

## 9. Explanation of Orbit Movement

The `@keyframes orbitMovement` rule moves `.hero-image-orbit` through 6 waypoints (`0%`, `20%`, `40%`, `60%`, `80%`, `100%`). Starting and ending at `(0, 0)` with `0deg` rotation guarantees a seamless loop with no sudden jump when the animation restarts.

## 10. Explanation of `transform: rotate()`

`rotate(angle)` tilts the element around its `transform-origin: center`. Positive values (e.g., `2.5deg`) tilt clockwise, and negative values (e.g., `-2.5deg`) tilt anticlockwise, giving the floating orbit a natural swaying feel.

## 11. Explanation of `transform: translate()`

`translate(x, y)` shifts the element horizontally (`x`) and vertically (`y`) relative to its normal layout position without affecting surrounding elements or triggering expensive page reflows.

## 12. Explanation of `transform: scaleX()` and `scaleY()`

- `scaleX(0.92)` narrows the image horizontally to `92%` of its width.
- `scaleY(1.07)` stretches the image vertically to `107%` of its height.
- Pairing horizontal compression with slight vertical expansion mimics a soft, elastic squeeze before returning to `scale(1, 1)`.

## 13. Explanation of Animation Duration and Iteration

- **Orbit duration:** `5.5s` with `ease-in-out` timing for a calm, continuous float.
- **Squeeze duration:** `3.4s` with `ease-in-out` timing so the compression occurs smoothly at different points along the orbit.
- **`animation-iteration-count: infinite;`:** Repeats both animations continuously.
- **`animation-fill-mode: both;`:** Ensures start/end keyframe styles apply cleanly.

## 14. Responsive Compatibility

CSS custom properties (`--orbit-x`, `--orbit-y`, `--orbit-angle`) scale down the orbit distance and tilt angle on smaller screens:

- **Desktop:** `--orbit-x: 10px`, `--orbit-y: 8px`, `--orbit-angle: 2.5deg`
- **Tablet (`<= 768px`):** `--orbit-x: 6px`, `--orbit-y: 5px`, `--orbit-angle: 1.8deg`
- **Mobile (`<= 480px`):** `--orbit-x: 4px`, `--orbit-y: 4px`, `--orbit-angle: 1.2deg` (keeps the animation inside the viewport with zero horizontal scroll and no overlap with the mobile menu).

## 15. Reduced-Motion Accessibility

Using `@media (prefers-reduced-motion: reduce)`, both `.hero-image-orbit` and `.hero-image` have `animation: none;`, and `.cta-button` transitions/hover transforms are disabled. Users who enable "Reduce motion" in their OS/browser settings see a clean static layout.

## 16. Learning Outcomes

- Structuring nested elements to combine independent CSS `transform` animations cleanly.
- Writing seamless `@keyframes` loops with `translate()`, `rotate()`, `scaleX()`, and `scaleY()`.
- Tuning animation durations and easing functions for natural motion.
- Scaling animations responsively with CSS custom properties and supporting `prefers-reduced-motion`.

## 17. Author

**Samendra Bankar**
