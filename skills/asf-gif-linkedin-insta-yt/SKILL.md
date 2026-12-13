---
name: asf-gif-linkedin-insta-yt
description: Generates 1080x1350 (4:5 portrait) 2D minimalist animated HTML/CSS/JS data-flow comparison reels for @aisystemsflow (LinkedIn, YouTube Shorts, Instagram). Use whenever the user types "asf-gif-linkedin-insta-yt/" or asks for a "diff among", "diff between", "X vs Y", "data flow", "GIF animation", or "flow maker" visual reel.
asf-gif-linkedin-insta-yt
Create clean, uncropped 1080x1350 (4:5 portrait) 2D minimalist animated data-flow comparison HTML files ready for screen recording or HTML-to-MP4 conversion.
When to Use
The user types `asf-gif-linkedin-insta-yt/` (with or without a topic).
The user asks for a visual comparison ("diff among", "diff between", "vs") of technical, AI, or system design concepts as a data flow.
The user asks for a 4:5 portrait animated reel, GIF, or MP4-ready HTML/CSS/JS diagram for `@aisystemsflow`.
Steps
Ask Setup Questions First (When Missing): Whenever the user triggers `asf-gif-linkedin-insta-yt/` (or does not specify all layout details), ask a short, structured set of questions before generating the file and wait for their reply:
Topic: What is the topic or comparison (e.g., `A vs B vs C vs D`)?
Primary Colors: Which primary colors should be used (on white `#ffffff` background), or should AI choose colors based on the topic nature (default: Blue, Green, Yellow)?
Top Header (Left / Center / Right): What should appear at Top-Left (default: `@aisystemsflow`), Top-Center (default: `Applied AI`), and Top-Right (default: `Mukhtiar Ahmed`)?
Bottom Footer (Left / Center / Right): What should appear at Bottom-Left, Bottom-Center, and Bottom-Right (default: centered 3-color legend only, nothing on left/right)?
Set the 4:5 Portrait Artboard: Build a single self-contained `.html` file with a `1080px` x `1350px` artboard that scales to fit the viewport via JS (`Math.min(vw / 1080, vh / 1350, 1)`) without cropping or scrollbars.
Default to Clean Record View: Open directly in clean record view on a pure white (`#ffffff`) background with no top control bar, no pause/speed buttons, and no unrequested "Save & Share" text.
Apply the Top & Bottom Bars: Render the exact 3-column top bar (Left, Center, Right) with plain text at Top-Left (no icon beside `@aisystemsflow`), and the 3-column bottom bar (Left, Center, Right) matching the user's choices or defaults.
Apply the Color Palette: Use the user's chosen colors (or AI-selected topic-matched colors; default Blue `#2563eb`, Green `#16a34a`, Yellow `#eab308` / `#a16207` text) on a `#ffffff` background, with deep navy (`#0f294a`) for primary body labels.
Stack 2D Minimalist Data-Flow Cards: Lay out each compared concept as a horizontal Left-to-Right SVG flow card (Source -> Intermediary Hub -> Target) with clean vector icons, dashed flow guides, and animated labeled packets traveling along SVG paths.
True 10-Second Non-Repeating Loop: Set all CSS animations (`.artboard` keyframe cycle and `.dash-flow` `stroke-dashoffset`) to `10s linear infinite`. In JS, use `const LOOP_SECONDS = 10;` and `const loopPos = (elapsed % LOOP_SECONDS) / LOOP_SECONDS;` directly (do NOT multiply `loopPos` into shorter 2.5s sub-waves). Stagger packet start/end windows across the full `0.0` to `1.0` (`10s`) timeline so the visual animation runs for a true 10 seconds before looping.
Verify and Present: Run `check_web_app.py` and display the `.html` file in Canvas via `google:show_file`.
Gotchas
Always ask the 4 setup questions first when the user types `asf-gif-linkedin-insta-yt/` without specifying all preferences, and let them reply "defaults" or "AI choose" for any item.
Never use a 1s, 2s, or 2.5s sub-cycle (`loopPos * 4`), because HTML-to-MP4 converters will detect the short repeat and export a 1s-2.5s video; always span the true 10s cycle.
Never add an icon next to `@aisystemsflow` or include a studio toolbar unless the user explicitly asks for controls.
Use high-contrast dark shades (such as `#a16207` for yellow) when rendering light-color text on white backgrounds.
