# Bus Boarding Rush — resource credits

**Independent spec concept for Pantheon Studio.** Created for the studio portfolio. No commission, sponsorship, approval or affiliation with Lumi Games is claimed. [Bus Fever Party!](https://play.google.com/store/apps/details?id=gridplus.busjam.carpuzzle) was the genre reference in the brief. The boarding rules, stage layouts, scene, interface and artwork were created for this project.

## Project material

- The buses, animal hoods, commuters, street scenery, signs, interface and animations were designed for this playable. Procedural geometry and Canvas drawings supply the in-game artwork. The project uses no models, UI, logos, footage or music from the reference game.
- *Sunlit Stop* is an instrumental generated for this project with OpenAI Sound. A 24-second stereo loop was edited from the 32-second original and embedded in the game. No third-party track or sample pack was supplied. No CC0 or exclusive rights claim is made for generated material.
- Thirteen original, event-driven effects are generated in the browser with Web Audio. They cover taps, walking, entering the bus, sitting down, doors, the engine, timing and results.
- All five screenshots and the MP4 were captured from this release in Chromium. The video includes the game's stereo mix from the same playthrough.

The original portfolio content is provided for viewing and playing. No public open-source or stock-asset licence is offered for that material. The third-party components below retain their respective licences.

## Included third-party resources

- **Three.js 0.180.0**, including the official `RoundedBoxGeometry` addon. Copyright © 2010–2025 three.js authors. [MIT licence](licenses/three.txt). The minified runtime is bundled into the HTML. The source package is [three on npm](https://www.npmjs.com/package/three/v/0.180.0).
- **Lilita One**, Latin regular 400, Google Fonts v17, packaged as [@fontsource/lilita-one 5.3.1](https://www.npmjs.com/package/@fontsource/lilita-one/v/5.3.1). Copyright (c) 2011 Juan Montoreano (juan@remolacha.biz), with Reserved Font Names “Lilita One”. [SIL Open Font License 1.1](licenses/lilita-one.txt). The original `lilita-one-latin-400-normal.woff2` is embedded unchanged as a data URI.

The dependencies were available locally as npm packages. Both licence notices are embedded in `index.html` and provided separately in `licenses/`.

TypeScript, Vite, Playwright, Node.js, browser binaries, FFmpeg and ffprobe were used locally for development, testing or media processing. Their executables are not embedded in the game or deliverable media. The game has no ad SDK, paid API, analytics, store redirect or remote media dependency.
