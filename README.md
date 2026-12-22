# ChemMate IB

Open-access, mobile-first chemistry study tool for **IB Diploma Chemistry (SL & HL)** students, originally created by **Dr. Sameh Elsabbahy**.

## Features

- **Interactive Periodic Table (Z = 1–54):** Switch between Families, Electronegativity, Atomic Radius, Ionisation Energy, and Relative Atomic Mass with live color-scale legends, isotope abundance tables, allotropes, and electron configurations.
- **Bond Maker:** Tap any two elements to predict bond type (ionic, polar/non-polar covalent, metallic) with a visual ΔEN scale.
- **3D VSEPR Simulator:** Drag-to-rotate 3D molecular geometry explorer (2–6 electron domains, HL included), lone pair repulsion, bond/net dipole arrows, Y-substitution symmetry toggle, and quiz mode.
- **IR & ¹H NMR Spectra Explorer:** Interactive plots following IB data booklet ranges, HL splitting patterns, and Mystery Spectrum practice.
- **Revision Notes (S1.2–S3.2):** Expandable topic cards with key notes, applications, exam tips, and a **Print / Save as PDF** button styled cleanly for paper or PDF export.
- **Practice Quiz:** 35 original IB-style questions with SL/HL filter, progress bar, instant feedback, and local high-score tracking.
- **Speed Games:** Timed *Shape Sprint* and *Bond Type Blitz* with streak bonuses and optional Web Audio feedback.
- **Theme Switcher & Accessibility:** Persistent **Auto / Light / Dark** theme selector synced with your device preference, text-size controls, reduced-motion support, and accessible text labels throughout.
- **Public-Ready:** Daily teacher access code gate removed for open public access; includes Open Graph metadata, inline SVG favicon, and graceful fallback notice on the Ask AI tab (which activates automatically only in hosts supporting `claude.use('sample')`).

## Deploying to GitHub Pages

1. Create a new public GitHub repository (e.g. `chemmate-ib`).
2. Upload `index.html`, `.nojekyll`, and `README.md` to the repository root (or push from this folder):
   ```bash
   git init
   git add .
   git commit -m "Initial public release of ChemMate IB"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```
3. In GitHub, open **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select **main** and **`/ (root)`**, then click **Save**.
5. Your app will be live shortly at `https://<your-username>.github.io/<your-repo>/`.

## Alternative: Netlify Drop / Cloudflare Pages / Vercel

Since the entire app is a self-contained `index.html`, you can also drag and drop the `chemmate-ib` folder directly into Netlify Drop, Cloudflare Pages, or Vercel for instant public hosting.

## Notes

Element values in the periodic table are approximate and provided for study and revision. Students should always consult the official **IB Chemistry data booklet** for exam values.
