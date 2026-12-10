# Snowflakes and Balloons Effects

This historical AI-assisted frontend learning project explores React state, timed effects and Motion animations in a browser interface. The baseline contains no functional test suite or CI workflow.

## Project history

The initial Google AI Studio commit (`63847c1`) already contained the React and TypeScript controls and both animation components. Later commits updated the README, added the tracked screenshot, revised the page title and AI Studio metadata, and changed the dependency manifest and lockfile. Those changes removed the Gemini SDK, Express and dotenv from the direct dependencies and moved Vite to development dependencies only. Git history shows the core application source unchanged from the initial implementation through the reviewed baseline.

The reviewed application is a browser frontend with no backend service or runtime Gemini API calls in its source.

## Controls and animation lifetime

The snowflake and balloon controls activate their effects independently, and the combined control activates both. Each activation sets the relevant countdown to 5.0. A shared interval subtracts 0.1 per nominal 100 ms tick, so five seconds describes the intended active window. Elapsed time depends on browser scheduling and where the activation falls between ticks.

Pressing Reset during an active effect sets its countdown back to 5.0 and extends the remaining window if it has counted down. The existing overlay stays mounted, keeps its particles and continues its Motion animations. A new overlay generates particles on mount. The parent removes each overlay when its countdown reaches zero, so it can cut a particle's repeating animation short.

- **Snowflakes** generate 50 particles that fall from above the viewport. The component randomizes horizontal starting position, size, duration, delay, sway and an opacity parameter. Each flake uses the same fixed rotation keyframes.
- **Balloons** generate 35 particles that rise from below the viewport. The component randomizes horizontal starting position, size, duration, delay and sway. Opacity and rotation use fixed keyframes, and colours cycle deterministically through seven palettes by balloon index.

The displayed status, uptime, coordinates, operational state and reference are hardcoded decorative telemetry. The separate active/standby indicator follows the timers. The footer's **Privacy Policy** and **System Documentation** labels are decorative text with no link or click action.

## Setup and verification status

The repository includes an npm lockfile (version 3) and declares no project-level Node.js or npm version. The locked React plugin (`@vitejs/plugin-react` 5.2.0) requires Node.js `^20.19.0 || >=22.12.0`. Setup also depends on an npm version that supports lockfile version 3 and a browser for the UI. The stylesheet imports Inter, Playfair Display and JetBrains Mono from Google Fonts and defines local fallback font stacks.

The manifest defines a Vite development server on port 3000 bound to all interfaces, plus Vite build and preview scripts. The script named `lint` runs `tsc --noEmit` with a non-strict TypeScript configuration and `skipLibCheck: true`, which skips checking declaration files. This is a compiler typecheck without output. Conventional linting and functional testing are outside what the script checks.

Installation, typecheck, production build and browser runtime are unverified at the reviewed revision. Current dependency advisory status is **UNKNOWN**.

## Application screenshot

![Snowflakes and Balloons application](docs/screenshots/app.png)

## Author

Kateryna Yeromenko · [GitHub](https://github.com/Yeromenko-Kateryna)
