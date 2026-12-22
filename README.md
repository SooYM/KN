# KN — Interactive Keepsake Web App

A zero-dependency, single-file interactive web app built for **GitHub Pages** (`https://sooym.github.io/KN/`).  
No build tools, no `npm`, no local server, and nothing to install on your device.

## Interactive Flow

1. **3D Rose blooms from a glass vase** (bottom of screen) using swirling neon-pink ASCII/code-glyph particles, Fibonacci golden-angle petals, directional/rim lighting, and 4-point diamond star sparkles.
2. **3D Keepsake Box floats up 360°** with subtle multilingual love whispers shimmering on neon-pink dark faces.
3. **Drag around the box** (mouse or touch with smooth inertia) to discover the hidden PIN lock on the back.
4. **Lock discovered** — glowing halo & sparkle burst prompt you to tap the lock.
5. **Enter the 4-digit PIN** (default: `0520`) to unlock the shackle and hinge the box lid open.
6. **3D Envelope floats up 360°** from inside the glowing box.
7. **Tap the envelope** to flip it smoothly to the back and reveal the wax seal.
8. **Break the wax seal & drag the letter upward** out of the envelope pocket.
9. **Empty envelope floats back down in 360°** as the letter expands to full screen.
10. **Scroll down to read** the full-screen archival letter.
11. **Real paper tearing physics** — drag across any edge or piece to rip the letter along jagged cotton-fiber seams with dynamic Web Audio tearing sounds, recursive splitting, and fluttering scraps.

## Customize PIN & Letter

Open `index.html` and edit the `CONFIG` block near the top of the `<script>` tag:

- `pin`: 4-digit code (e.g. `"0520"`)
- `pinHint`: hint shown when clicking *need a hint?*
- `monogram`: single letter stamped on the box, wax seal, and letter footer
- `envelopeTitle`, `date`, `salutation`, `paragraphs`, `closingLabel`, `signoff`

## Deploy on GitHub Pages (Zero Installs)

1. Go to `https://github.com/SooYM/KN` (create the repository if it doesn't exist yet — make it **Public** for free GitHub Pages).
2. Click **Add file → Upload files**, drag in `index.html`, and commit to `main`.
3. Open **Settings → Pages → Build and deployment**:
   - Source: **Deploy from a branch**
   - Branch: `main` / `/ (root)`
   - Click **Save**.
4. Visit `https://sooym.github.io/KN/` once GitHub finishes deploying (~30–60 seconds).
