# Contributing

Thank you for your interest in this project. The AFGJI website is a client project maintained by [Yashveer Labs](https://github.com/yashveersingh-dev). Contributions from outside the core team are welcome in limited scope.

---

## What This Repository Accepts

**Bug reports** — If you notice a rendering issue, broken link, or accessibility problem, open an issue with the following:
- Browser and version
- Device and OS
- A clear description of the expected vs. observed behavior
- A screenshot if the issue is visual

**Typo or content corrections** — If you spot a factual error or typographical mistake, a pull request with the fix is welcome.

**Accessibility improvements** — Given AFGJI's inclusive mandate, accessibility patches (ARIA labels, keyboard navigation, contrast fixes) are particularly valued.

---

## What This Repository Does Not Accept

- Unsolicited feature requests or redesigns
- Changes to institutional branding, colors, or content without direction from AFGJI administration
- Pull requests that alter the visual design without prior discussion

---

## Development Setup

1. Clone the repository
   ```bash
   git clone https://github.com/yashveersingh-dev/afgji-website.git
   cd afgji-website
   ```

2. Serve the file locally
   ```bash
   python -m http.server 8080
   ```
   Then open `http://localhost:8080` in your browser.

3. Make your changes to `index.html`

4. Test across screen sizes (mobile, tablet, desktop) before submitting

---

## Pull Request Guidelines

- Keep PRs small and focused on a single concern
- Describe what you changed and why in the PR description
- Do not reformat or re-indent unrelated code in the same PR
- Verify the page renders correctly at 375px, 768px, and 1280px viewport widths before submitting

---

## Code Style

The project uses a single `index.html` file. Please follow the patterns already in place:

- Tailwind utility classes for layout; custom CSS for animations and glassmorphism utilities
- Iconify icons from the Solar set (`solar:*`)
- Inline `<style>` blocks for component-level CSS grouped with the component's HTML
- Vanilla JavaScript — no libraries, no framework

---

## Contact

For questions about scope or direction, reach out via [GitHub](https://github.com/yashveersingh-dev) before opening a pull request.
