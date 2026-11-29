# Atelier Smith Chart

Simulator interactiv pentru diagrama Smith (Microunde): cum se citește și cum se rezolvă pas cu pas o problemă pe diagramă.

**Demo live:** https://iustinb2005.github.io/smith-chart-atelier/

## Ce face

- **Explorator vizual** – introduci Zc, Zs, l și λ (sau f și εr), apoi tragi punctul zs direct pe diagramă. Valorile se actualizează live: zs, Γ, |Γ|, φΓ, σ (SWR), return loss, poziții WTG/WTL, dmin, dmax, Zin.
- **Ghid pas cu pas** – 5 pași (normare → intersecția r ∩ x → cercul σ → scările WTG/WTL → rotația cu l/λ), fiecare cu construcțiile lui desenate pe diagramă.
- **Mod liber** – activezi manual straturile: cercul r și arcul x, cercul σ, raza spre scări, rotația, dmin/dmax, transformator λ/4.
- **Rigle radiale interactive** – SWR, return loss și |Γ|.
- **Manager de exerciții** – adaugi, editezi și ștergi exerciții proprii, salvate local în browser (localStorage). Vine cu 4 exemple de examen.
- **Antrenament și quiz** – dai click pe diagramă unde se află zs sau citești valori (r, x, σ, |Γ|, φΓ, poz WTG) cu toleranțe de citire grafică.

## Rulare

Un singur fișier: deschide `index.html` în browser. Folosește React, htm și Tailwind din CDN, deci ai nevoie de internet.

## Tehnologii

HTML + React 18 (UMD) + htm, SVG pentru diagramă, Tailwind CSS.
