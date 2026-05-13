# Contributing

Contributions are welcome. The project is intentionally simple — a single HTML file — so the bar to contribute is low.

---

## What to Work On

Check the [Issues](../../issues) tab for open bugs and feature requests.

Some areas that would be useful:

- Improved detection accuracy under low-light or high-contrast conditions
- Calibration step to set a personal EAR baseline per user
- Mobile-specific optimizations (landscape lock, keep-awake API)
- Support for additional alert channels (email, Telegram, webhook)
- Offline CDN bundling so the app works without an internet connection
- Accessibility improvements

---

## Making Changes

Since everything lives in `index.html`, the workflow is straightforward:

1. Fork the repository
2. Clone your fork
3. Edit `index.html` in your editor
4. Test in a browser — open via a local HTTP server, not `file://`
5. Commit your changes with a clear message
6. Open a pull request against `main`

---

## Code Style

- Vanilla JavaScript only — no frameworks, no build tools
- Keep CSS variables for all colors; do not hardcode hex values outside of `:root`
- Functions should be small and named clearly
- Comment non-obvious detection logic, especially threshold reasoning

---

## Reporting Bugs

Open an issue with:

- Browser and OS version
- Steps to reproduce
- What you expected vs what happened
- Any relevant console errors

---

## License

By contributing, you agree that your contributions will be licensed under the MIT License.
