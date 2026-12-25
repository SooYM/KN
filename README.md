# For You ♥

A zero-dependency, single-file interactive crush confession web app hosted on **GitHub Pages** (`https://sooym.github.io/KN/`).  
No build tools, no `npm`, no local server, and nothing to install on your device.

## Interactive Flow

1. **A realistic blooming pink garden rose** grows up from a clear glass vase tied with a satin blush ribbon at the bottom of the screen.
2. **A pearl-white & pink 3D gift box** floats up in a full 360° spin.
3. **Drag around the box** (mouse or touch with smooth inertia) to find the hidden heart PIN lock on the back.
4. **Lock discovered** — pulsing pink halo, chime, and heart burst prompt you to tap the lock.
5. **Enter the 4-digit PIN** (`0518`) to pop the shackle and hinge the box lid open.
6. **A white-and-blush 3D envelope** floats up in 360° from inside the glowing box.
7. **Tap the envelope** to flip it smoothly to the back and reveal the pink heart wax seal.
8. **Tap the heart seal** to break it open, then **drag the letter upward** out of the pocket.
9. **The empty envelope floats back down in 360°** as the letter expands to full screen.
10. **Scroll down to read** the heartfelt crush confession letter.
11. **Real paper tearing physics** — drag across any edge or piece to rip the letter along jagged white cotton-fiber seams with speed-reactive tearing sound, recursive splitting, and fluttering scraps.

## Customize

Edit the `CONFIG` block near the top of `<script>` in `index.html`:

- `pin`: 4-digit code (currently `"0518"`)
- `pinHint`: hint shown when clicking *Need a hint?*
- `envelopeTitle`, `date`, `salutation`, `paragraphs`, `closingLabel`, `signoff`
  - Prefix any paragraph with `"HIGHLIGHT:"` to render it as a centered confession callout.
