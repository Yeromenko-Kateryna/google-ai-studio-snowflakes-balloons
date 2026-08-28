# Snowflakes and Balloons Effects

Interactive frontend application featuring controlled snowflake and balloon animation sequences built with React and TypeScript.

Created with Google AI Studio assistance, the project demonstrates component-based UI design, state-driven interactions, timed animation effects, responsive layout, and local Vite execution.

## Tech Stack

- React
- TypeScript
- Vite
- Tailwind CSS
- Motion
- Lucide React
- Node.js and npm
- Git and GitHub
- Google AI Studio (development context)

## Application Overview

The application presents a dashboard-style simulation control interface. Users can start the snowflake and balloon effects independently or trigger both effects together. Each effect has its own five-second countdown and active/standby state.

## Features

- Snowflake animation effect
- Balloon animation effect
- Independent controls for each effect
- Simultaneous activation of both effects
- Five-second countdown timers
- Dynamic active/standby UI state
- Randomized particle positioning and movement
- Responsive layout
- Reusable React effect components
- Motion-based animations

## Implementation Structure

- `App.tsx` manages UI controls, countdown state, and conditional effect rendering.
- `SnowflakeEffect.tsx` generates and renders snowflake animations.
- `BalloonEffect.tsx` generates and renders balloon animations.
- `types.ts` defines the shared animation-data interfaces.

## Snowflake Effect

The snowflake sequence generates 50 animated elements. Position, size, duration, delay, horizontal sway, opacity, and rotation are randomized. The elements animate from above the viewport to below it.

## Balloon Effect

The balloon sequence generates 35 animated elements. Position, size, duration, delay, horizontal movement, rotation, and colour palette vary per element. The elements animate upward from below the viewport.

## Interaction Flow

```text
User
  │
  ▼
React Control Interface
  │
  ├── Trigger Snowflakes
  │       └── SnowflakeEffect
  │
  ├── Trigger Balloons
  │       └── BalloonEffect
  │
  └── Trigger Both
          ├── SnowflakeEffect
          └── BalloonEffect
```

The application runs entirely in the browser and does not require a backend service for its current functionality.

## Application Screenshot

![Snowflakes and Balloons application](docs/screenshots/app.png)

## Google AI Studio Context

Google AI Studio was used as part of the original development workflow. The repository contains the resulting React and TypeScript implementation, which can be reviewed and executed independently as a standard Vite frontend project.

The current application does not make runtime Gemini API requests.

## Deployment Context

The repository does not maintain Cloud Run infrastructure or deployment configuration. It should be treated primarily as the source implementation of the frontend application.

## Run Locally

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

To validate TypeScript and create a production build:

```bash
npm run lint
npm run build
```

## Repository Structure

```text
src/
├── components/
│   ├── BalloonEffect.tsx
│   └── SnowflakeEffect.tsx
├── App.tsx
├── index.css
├── main.tsx
└── types.ts
```

## Engineering Practices Demonstrated

- Component-based React implementation
- TypeScript interfaces for animation data
- Separation of animation responsibilities
- State-driven UI behaviour
- Effect lifecycle management with React hooks
- Randomized animation parameters
- Responsive interface composition
- Local TypeScript validation
- Git-based source control

## What I Learned

- How to work with an AI-assisted application development workflow
- How to review and customize generated React and TypeScript code
- How to structure interactive frontend behaviour with React components
- How to manage timed UI state with React hooks
- How to implement randomized visual effects with Motion
- How to run and validate a generated application independently from its original AI development environment

## Project Status

Completed supporting portfolio project.

Current scope includes a React and TypeScript frontend, independent and combined animation controls, five-second countdown state, randomized animation behaviour, a responsive control interface, reusable effect components, local Vite execution, and TypeScript validation.

## Author

Kateryna Yeromenko

GitHub: [Yeromenko-Kateryna](https://github.com/Yeromenko-Kateryna)
