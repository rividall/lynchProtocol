# {{PROJECT_NAME}} -- Style Guide

Use this to replicate the project's visual language across all pages and components. Every visual decision goes here so future sessions don't reinvent or contradict what already exists.

---

## Color Palette

### Primary
| Name        | Hex         | Use                              |
|-------------|-------------|----------------------------------|
| primary     | `#{{HEX}}`  | Main buttons, key actions, links |
| primary-light | `#{{HEX}}` | Hover states, light backgrounds |
| primary-dark | `#{{HEX}}` | Active states, dark accents     |

### Accent
| Name        | Hex         | Use                              |
|-------------|-------------|----------------------------------|
| accent      | `#{{HEX}}`  | Highlights, badges, secondary CTA |

### Neutrals
| Name        | Hex         | Use                              |
|-------------|-------------|----------------------------------|
| bg          | `#{{HEX}}`  | Page background                  |
| surface     | `#{{HEX}}`  | Cards, panels                    |
| border      | `#{{HEX}}`  | Borders, dividers                |
| text        | `#{{HEX}}`  | Body text                        |
| text-muted  | `#{{HEX}}`  | Secondary text, captions         |
| heading     | `#{{HEX}}`  | Headings                         |

<!--
  Add semantic colors as needed:
  | success     | #22c55e     | Confirmation messages            |
  | error       | #ef4444     | Error states, validation         |
  | warning     | #f59e0b     | Warnings, caution                |
-->

---

## Typography

**Font stack:**
```
{{FONT_FAMILY}}, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif
```

| Element              | Size     | Weight     | Color      |
|----------------------|----------|------------|------------|
| Page heading (h1)    | `36px`   | `700`      | heading    |
| Section heading (h2) | `24px`   | `700`      | heading    |
| Card heading (h3)    | `18px`   | `600`      | heading    |
| Body text            | `16px`   | `400`      | text       |
| Small / helper text  | `14px`   | `400`      | text-muted |

<!--
  Adjust sizes to match your design. If using rem or em, note the base font size.
  If using a CSS framework (Tailwind, Bootstrap), map these to the framework's scale.
-->

---

## Spacing & Layout

| Concept              | Value    | Notes                            |
|----------------------|----------|----------------------------------|
| Page max-width       | `1200px` | Centered with auto margins       |
| Page padding         | `24px`   | Left/right on all viewports      |
| Section gap          | `64px`   | Vertical space between sections  |
| Card padding         | `24px`   | Internal padding                 |
| Card gap             | `16px`   | Space between cards in a grid    |
| Border radius        | `8px`    | Cards, buttons, inputs           |

<!--
  Add layout constants as they emerge:
  - Nav height
  - Footer height
  - Sidebar width (if applicable)
-->

---

## Component Patterns

<!--
  Document reusable patterns as they're built. Use actual code from the project.
  Examples:

  ### Card
  ```html
  <div class="card">
    <h3 class="card-title">Title</h3>
    <p class="card-text">Description text here.</p>
  </div>
  ```

  ### Primary Button
  ```html
  <a href="#" class="btn btn-primary">Get Started</a>
  ```

  ### Section Layout
  ```html
  <section class="section">
    <h2 class="section-title">Section Name</h2>
    <div class="section-content">
      ...
    </div>
  </section>
  ```
-->

---

## Responsive Breakpoints

| Breakpoint | Width    | What changes                                   |
|------------|----------|------------------------------------------------|
| Mobile     | < 768px  | Single column, stacked layout, hamburger nav   |
| Tablet     | 768px+   | Two columns where appropriate                  |
| Desktop    | 1024px+  | Full layout, all columns visible               |

---

## Accessibility Checklist

- Semantic HTML: proper use of `<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`
- All images have descriptive `alt` text
- Color contrast: minimum 4.5:1 ratio for text
- All interactive elements keyboard-accessible
- `aria-label` on icon-only buttons and links
- Focus styles visible on all interactive elements
- Skip-to-content link (if applicable)

---

## Assets & Images

<!--
  Document conventions for images and assets:
  - File format preferences (WebP with JPG fallback, SVG for icons)
  - Max file sizes
  - Naming convention (kebab-case, descriptive)
  - Where assets live (assets/img/, assets/icons/, etc.)
-->
