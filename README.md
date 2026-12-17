# SYNTAX SQUAD — DEBUG BATTLE #01
## AURAL — Premium Wireless Audio

A premium-minimal product landing page debugging challenge. Repair the intentionally broken HTML/CSS and match the supplied design direction: restrained graphite/off-white palette, precise spacing, editorial typography and responsive layout.

## Project files
- `index.html` — page structure
- `style.css` — intentionally broken starter stylesheet
- `assets/ASSET-NOTES.md` — image asset information
- `expected-output/` — visual reference images

## Rules
1. AI tools are strictly prohibited: ChatGPT, Gemini, Claude, Copilot, code-generation assistants, AI browser extensions, or asking another AI to solve/review the code.
2. Do not copy another participant's code or share your solution before the deadline.
3. Commit each meaningful change separately. Commit history must show your debugging process.
4. Use clear commit messages, e.g. `fix: correct header alignment`.
5. You must be able to explain every change. A live walkthrough or follow-up modification may be requested.
6. Do not squash all work into one final commit.
7. Do not modify/remove expected-output images or challenge requirements.
8. Official documentation (such as MDN) and your own notes are allowed.

> No remote contest can technically guarantee nobody uses AI. This rule relies on trust, transparent commits and the ability to explain your work.

## What to fix
- HTML structure and semantics
- Header alignment and navigation
- Desktop hero layout and product visual
- Typography, spacing, sizing and alignment
- Feature cards and specifications section
- Responsive layout and mobile navigation
- Overflow, accessibility and image sizing

## Suggested test sizes
- Desktop: 1440 × 900
- Tablet: 768 × 1024
- Mobile: 390 × 844
- Small mobile: 360 × 800

## GitHub workflow — each participant works separately
1. Fork the original Syntax Squad repository using GitHub's Fork button.
2. Clone your own fork:
```bash
git clone https://github.com/YOUR-USERNAME/aural-debug-battle-01.git
cd aural-debug-battle-01
```
3. Create your own branch:
```bash
git checkout -b fix/YOUR-USERNAME
```
4. Make small fixes and commit each meaningful change:
```bash
git status
git add index.html
git commit -m "fix: repair semantic header structure"
git add style.css
git commit -m "fix: align desktop navigation"
git add index.html style.css
git commit -m "fix: make mobile menu responsive"
```
5. Push to your own fork:
```bash
git push -u origin fix/YOUR-USERNAME
```
6. Open a Pull Request from your fork's branch into the original repository's `main` branch. Do not merge it yourself.

## Keep submissions separate
- Everyone forks the original repository.
- Never work inside another participant's fork.
- Never push directly to the original repository.
- Each participant submits one Pull Request from their own fork.
- The leader reviews each PR separately. No PR is merged before judging is complete.

## Evaluation — 100 points
| Category | Points |
|---|---:|
| HTML structure and semantics | 15 |
| Desktop visual accuracy | 20 |
| CSS layout and styling | 20 |
| Responsive behaviour | 20 |
| Mobile navigation | 10 |
| Accessibility and code quality | 5 |
| Commit history and explanation | 10 |
| **Total** | **100** |

## Submission checklist
- [ ] Desktop matches the reference.
- [ ] Mobile matches the reference.
- [ ] Mobile menu opens and closes.
- [ ] No horizontal overflow at suggested viewport sizes.
- [ ] Code is understandable and consistent.
- [ ] Each meaningful change has its own commit.
- [ ] Pull Request includes a short summary and screenshots.

**Debug with patience. Explain with confidence. Ship with pride.**
