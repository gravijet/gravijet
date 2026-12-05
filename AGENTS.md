# GitHub profile portfolio

## Link policy
- Make project images the only project links. Never add separate Open, Website, Download, Source or similar text links beneath them.
- Link public projects directly to their public website when one exists.
- For private services (WebConsole and SSHConsole), link to the public source repository rather than the private live service. For projects without a public website (Fastbuilder), link to the public repository.
- Never expose private repository URLs or owner-only service URLs in this profile.

## Architecture and conventions
- `README.md`: GitHub profile content; plain HTML image links.
- `assets/*.svg`: existing project artwork with embedded screenshots, fonts and SVG animation.
- `docs/PLAN-2026-12-05.md`: link cleanup requirements and verification.
- Preserve existing artwork, colours, typography, spacing and animation during link-only edits. For new UI work, load design and motion skills; create a distinctive, colourful design with purposeful motion and reduced-motion support.
- Keep code, identifiers and commit messages in English. Do not add dependencies for README changes.

## Commands
- Install: not required; no dependencies.
- Dev: not applicable; GitHub renders the README.
- Test: no test runner configured; inspect every image link and its destination.
- Typecheck: not applicable; no TypeScript.
- Lint: `git diff --check`.
- Build: not applicable; no build step.
- Verify: `git diff --check`, then check the rendered README in a real browser at 1440 and 390 px, including image loading, links and browser console.

## Git
- Work on a branch and create local checkpoints after verification.
- Ask the owner before pushing, publishing or deploying. Never force-push.
