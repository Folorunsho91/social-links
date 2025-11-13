Preview
A centered dark card showing:
- circular avatar image
- name and location
- short italic tagline
- stacked full-width social link buttons with hover states


Files
- index.html — markup for the profile card (avatar, name block, tagline, social links)
- styles.css — component CSS (global reset, layout, avatar, typography, social button styles, responsive rule)
- assets/images/avatar-jessica.jpeg — avatar image used by the component


HTML (important fragments)
- Avatar: <img src="/social-links/assets/images/avatar-jessica.jpeg" alt="a woman">
- Name block:
<div class="profile-name"><h1>Jessica Randall</h1><p class="green">London,united Kindom</p>- Tagline: <em>"Front-developer and avid reader"</em>
- Links: <div class="social-links"><ul><li><a href="...">Github</a></li>... </ul></div>


Core CSS behavior
- Global reset: removes default margin/padding, applies box-sizing, hides list markers.
- Page centering: body uses full-height flexbox to center the card vertically and horizontally.
- Card (.container): dark card background, column flex layout, centered items, internal gap, 50% width on wide screens and 90% at ≤743px.
- Avatar: circular with border-radius: 50% and width: 100px.
- Typography: h1 at 25px; .green uses a bright HSL green and heavier weight.
- Social links: vertical flex list; anchors rendered as full-width block buttons with bold text, dark background, rounded corners, hover switching to green background + black text.
- Transitions: smooth color/background change on hover.
- Responsive: single breakpoint reduces container width and link font-size.


Accessibility and semantics notes
- Good: clear focusable link elements with large hit areas and visible color contrast on default state.
- Improve: add explicit focus styles (outline/box-shadow) to a for keyboard users; ensure hover color contrast meets WCAG when links are green on black text.
- Alt text: ensure the image alt is descriptive in HTML (not in CSS).
- Avoid using text-align:center for all body content if left-aligned content will be added later.

Usability, responsiveness, and robustness suggestions
- Replace percentage-based card width (50%) with a max-width (e.g., max-width: 420px; width: 100%) for predictable sizing across large viewports.
- Use responsive image sizing: set height and object-fit: cover on img to maintain aspect ratio and allow higher-DPI sources.
- Add :focus styles to .social-links a (e.g., outline: 3px solid rgba(...) or box-shadow) and :active state for press feedback.
- Consider switching .social-links ul to gap using gap on the flex container (already present) and set align-items: stretch so link widths match container reliably.
- Extract repeated colors and sizes to CSS variables (e.g., --bg, --card-bg, --accent, --gap, --radius) for theming and maintenance.
- Add transition: transform 0.15s and small :active transform (scale(.995)) for tactile feedback.
