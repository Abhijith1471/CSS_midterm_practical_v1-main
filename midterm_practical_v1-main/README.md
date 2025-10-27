# 📊 COMP1054 — Interface Design with CSS
## CSS Midterm Practical Question - Version One 

---

### 🎯 Overview
Build a simple **Analytics Dashboard** that uses an **accessible color system**, a **custom web font**, and a **responsive typographic scale**. Use **Flexbox** for the navigation bar and **CSS Grid** for the card-based layout. Ensure line height supports readability.

You’ll demonstrate:
- Variable-driven color tokens with **accessible contrast**
- Adding a **custom web font** (e.g., Google Fonts)
- **Responsive font sizing** (e.g., `rem` and/or `clamp()`), and **unitless line-height**
- **Flexbox** for the header navigation
- **CSS Grid** for the dashboard card layout

---

### ✅ Requirements
- Define semantic color variables in `:root` (e.g., `--color-bg`, `--color-fg`, `--color-primary`, `--surface-1`, `--surface-2`).
- Ensure **WCAG-conscious contrast** for text and interactive elements.
- Add and use a **custom web font**; provide a sensible fallback stack (e.g., `Inter`, system-ui).
- Use **responsive type techniques**
- Build the **navigation** with **Flexbox**; keep it usable when the window gets narrow (e.g., spacing/wrapping).
- Build the **cards grid** with **Grid** using a fluid pattern (e.g., `repeat(auto-fit, minmax(..., 1fr))`).
- Keep CSS maintainable: semantic selectors, variables, no `!important`.

---

### ✅ Submission Checklist
- [ ] All colors come from CSS variables; contrast is readable
- [ ] Custom font loaded with fallbacks
- [ ] Type is responsive (rem/clamp) and line-height is unitless
- [ ] Nav uses Flexbox; cards use Grid (fluid without media queries)
- [ ] Clean, commented CSS;

---

### 🧮 Rubric (20 pts)

| **Area** | **Not Quite (1–2)** | **Good (3–4)** | **Awesome (5)** |
|----------|----------------------|----------------|-----------------|
| **Color & Contrast** | Hard-coded colors; low contrast | Mostly variable-driven; minor contrast gaps | Fully tokenized color; strong, consistent contrast |
| **Web Fonts & Performance** | No custom font or blocking load | Font added but fallback missing | Font added clear fallback stack |
| **Typography & Line Height** | Fixed px sizes; cramped/loose leading | Mostly `rem`; okay spacing | Responsive sizes (`clamp`), unitless leading; excellent hierarchy |
| **Layout (Flexbox & Grid)** | Misapplied layout; breaks/overlaps | Works with small quirks | Smooth Flex nav + fluid Grid cards |
| **CSS Structure & Practices** | Messy selectors; `!important` | Mostly clean; minor redundancy | Semantic, modular, commented; no `!important` |

**Total:** /20 
