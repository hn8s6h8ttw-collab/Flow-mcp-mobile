# Flow Mobile Studio

A free, mobile-first PWA companion for preparing prompts for Google Flow.

## Current features

- Responsive interface designed for iPhone and other mobile browsers
- Structured scene prompt builder
- Copy prompt to clipboard
- One-tap link to Google Flow
- Installable PWA with basic offline shell

## Important limitation

This is a prompt-preparation companion, **not an automated Flow MCP server**. The original GTAI-1/flow-mcp project operates a dedicated desktop Chrome session through Playwright/Chrome DevTools Protocol. Its documented setup requires a Mac or Windows computer and says it cannot run on a phone or cloud workspace.

This project deliberately does not pretend that a static GitHub Pages site can control a private Google Flow session. No Google password, session cookie, or API key is requested or stored.

## Free hosting on GitHub Pages

1. Open this repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/ (root)**, then Save.
4. Wait for GitHub Pages to publish the site.

The site URL will normally be:

`https://hn8s6h8ttw-collab.github.io/Flow-mcp-mobile/`

## Install on iPhone

1. Open the published Pages URL in Safari.
2. Tap Share.
3. Choose **Add to Home Screen**.
4. Open Flow Mobile Studio from the Home Screen.

## Cost

The PWA source and GitHub Pages hosting can be free under GitHub's current plan and usage rules. Google Flow generation remains subject to Google's own account eligibility, product availability, and credit limits. No paid hosting or API is used by this PWA.

## License

MIT
