# Booked: everything in one place

## Live in Claude (artifacts)

| What | Link |
|---|---|
| Design canvas ("Booked MVP Screens"): all screens, flows, plans, paywall map | https://claude.ai/artifact/SWpb3fcJKAqLq9ez2yfBhp |
| Live app, runs on the viewer's own Claude account (social layer, photo reading) | https://claude.ai/artifact/L84fhVCYBu9QysTMiUmatu |
| Demo app (sample data, no accounts) | https://claude.ai/artifact/FF8ZEUyeXbqw2zos9xzfq1 |
| Booked Reference: all docs on one page | https://claude.ai/artifact/LLYRFVahRshuochytJP5af |
| Decision brief: decisions and how they evolved | https://claude.ai/artifact/6PiaVfwFT4UMz3dDYnG2Jw |
| Product plan and build prompt (doc) | https://claude.ai/artifact/U6TTeaVyoHWJCo9pAKpAmv |

## Documents in this repository (`docs/`)

| File | What it covers |
|---|---|
| `SPEC.md` | Product definition, principles, Home vs Feed, Home order |
| `DESIGN.md` | Visual language, screens, the sky-blue Reader Identity |
| `PAYWALLS.md` | What is free and what is Premium, and the rules |
| `SOCIAL_AND_PREMIUM.md` | Social loops and how Premium fits |
| `SOCIAL_ADDITIONS.md` | Seven additions to the friends circle, with reasoning and flows |
| `CROWD.md` | "Readers like you": people and books from the crowd |
| `HABIT_LOOPS.md` | The habit loops that bring readers back |
| `PROTOTYPE_PLAN.md` | Plan for the web prototype |
| `DEPLOY.md` | Hosting the app and capping cost |

## Code

- `backend/`: FastAPI app, spend and invite limits, the web prototype (`backend/src/booked/web/`), tests and smoke scripts.
- Run `python -m booked.web.standalone [--live] OUT.html` to rebuild the demo or live page.

## Keeping it in sync

When we decide something, it goes in all of these: the design canvas, the docs above, the live and demo pages, and the product plan doc.

- [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md): agent-friendly design system for the new look (tokens in design-tokens.json). Brand name is a placeholder.
