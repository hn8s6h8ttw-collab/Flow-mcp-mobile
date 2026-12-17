# Flow Mobile Studio

A free, iPhone-first progressive web app for planning multi-scene creative projects for Google Flow.

## What it can do

- Create and manage multiple film, advert, music-video and reel projects
- Save reusable character profiles (appearance, clothing and behaviour notes)
- Plan ordered shots with action, shot type, camera movement, lighting and duration
- Build scene prompts that combine project style, selected characters and continuity notes
- Assemble a full storyboard prompt set
- Save first-frame, last-frame and video-continuation notes per scene
- Export and restore a JSON backup; export a storyboard as text
- Install as a PWA and use the workspace offline

## Important generation limitation

This is a **mobile creative planning studio**, not a hosted Flow MCP automation server. It does not directly generate images or videos, control a Google Flow session, inspect generation credits, or download Flow results automatically. Copy a scene prompt into Google Flow and perform generation there. You can record frame descriptions and continuation instructions in this app, then use them when continuing a clip in Flow.

The original GTAI-1/flow-mcp project controls a dedicated desktop Chrome session using Playwright / Chrome DevTools Protocol. Its documented setup requires a desktop environment and Node.js; a static GitHub Pages PWA cannot run that local desktop browser automation on an iPhone.

No Google password, session cookie, API key, paid API or external runtime library is requested by this app.

## Data and privacy

Projects, characters, scenes and notes are stored in the browser's local storage on the device. They are not synced to GitHub or a cloud database. Export a JSON backup regularly. Clearing Safari website data can erase local studio data. Importing a backup replaces the current local data after confirmation.

## Free hosting

GitHub Pages hosts the static app. Source code and hosting can be free under GitHub's plan and usage rules. Google Flow generation is separate and remains subject to Google's account eligibility, product availability and any applicable limits.

## Install on iPhone

1. Open the published Pages URL in Safari.
2. Tap Share.
3. Choose **Add to Home Screen**.
4. Launch Flow Mobile Studio from the Home Screen.

## License

MIT
