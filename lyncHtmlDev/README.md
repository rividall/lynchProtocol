# {{PROJECT_NAME}}

{{ONE_LINE_DESCRIPTION}}

## Tech Stack

| Layer       | Technology                                              |
| ----------- | ------------------------------------------------------- |
| HTML        | {{HTML_VERSION_OR_FRAMEWORK}}                           |
| CSS         | {{CSS_APPROACH}}                                        |
| JavaScript  | {{JS_APPROACH}}                                         |
| Deploy      | {{DEPLOYMENT_APPROACH}}                                 |

<!--
  Add rows as your stack grows. Examples:
  | Icons       | Font Awesome 6 (CDN)                                    |
  | Fonts       | Google Fonts (Inter, 400/600/700)                        |
  | Analytics   | Plausible (self-hosted)                                  |
-->

## Project Structure

```
{{PROJECT_ROOT}}/
├── index.html
├── css/
│   └── ...
├── js/
│   └── ...
├── assets/
│   └── ...
├── docs/
│   ├── TODO.md                  # Small tasks & known issues
│   ├── PROGRESS.md              # Implementation progress checklist
│   └── STYLEGUIDE.md            # Visual design cheatsheet
└── ...
```

<!--
  Keep this tree updated as the project grows. This is the map.
  Anyone reading the project for the first time will use this to orient themselves.
-->

## Development Progress

See [docs/PROGRESS.md](docs/PROGRESS.md) for the full implementation checklist.

**Current status**:
- {{PHASE_STATUS_SUMMARY}}

<!--
  Keep this section as a quick snapshot. The full details live in PROGRESS.md.
  Example:
  - Phase 1 complete -- Landing page, navigation, hero section
  - Phase 2 in progress -- Interior pages, contact form
-->

## Documentation

All documentation lives in .md files for robustness. AI context gets compressed, sessions end, memory fades. The docs are the only thing that survives. Update them before you consider a feature "done".

Before coding, read this README and all documents. UI changes? Follow STYLEGUIDE.md patterns. New section of the site? Update PROGRESS.md.

- [STYLEGUIDE.md](docs/STYLEGUIDE.md) -- Colors, typography, component patterns
- [PROGRESS.md](docs/PROGRESS.md) -- What's built, what's next. Go-to place to track all features developed and in development.
- [TODO.md](docs/TODO.md) -- Small tasks and known issues. All TODOs must be added here. We do not trust AI context. It gets compressed at unpredictable intervals. Document it or lose it.

### After completing a feature, update docs in this order:

1. **README.md** -- Tech Stack table, Project Structure tree, Development Progress
2. **[PROGRESS.md](docs/PROGRESS.md)** -- Check off completed items, add new sub-items if needed
3. **[TODO.md](docs/TODO.md)** -- when finding TODOs already completed
4. **[STYLEGUIDE.md](docs/STYLEGUIDE.md)** -- If new visual patterns, colors, or components were introduced

This is not optional. Context gets compressed, memory gets lost, sessions end. The docs are the only thing that survives.

Remember the mantra: "Every piece of code created must conform to the documentation and libraries we are using. Creating code without first reading the docs is how you get spaghetti. Always read the docs!"
