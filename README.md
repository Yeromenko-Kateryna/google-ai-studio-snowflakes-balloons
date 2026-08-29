# Snowflakes and Balloons Effects

This repository contains an interactive frontend application with controlled snowflake and balloon animation sequences built with React and TypeScript.

The project demonstrates practical frontend development skills: component-based UI design, state-driven interactions, timed effects, randomized animation parameters, responsive layout, and independent local execution with Vite.

---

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

---

## Project Architecture

The application runs entirely in the browser and does not require a backend service:

```text
User interaction
  -> React control interface
  -> countdown and active-state management
  -> conditional effect rendering
  -> animated snowflake and/or balloon elements
```

`App.tsx` manages the controls, countdown state, and conditional rendering. The two effect components independently generate their visual elements, while `types.ts` provides shared animation-data interfaces.

---

## Features

- Starts the snowflake and balloon effects independently
- Activates both effects simultaneously
- Displays a five-second countdown for each effect
- Shows dynamic active and standby interface states
- Randomizes particle position, size, timing, movement, opacity, and rotation
- Separates the two animations into reusable React components
- Uses Motion-based transitions
- Adapts the control interface to different screen sizes

---

## Animation Behaviour

### Snowflake Effect

The snowflake sequence generates 50 animated elements. Their position, size, duration, delay, horizontal sway, opacity, and rotation are randomized. Each element moves from above the viewport to below it.

### Balloon Effect

The balloon sequence generates 35 animated elements. Their position, size, duration, delay, horizontal movement, rotation, and colour are varied. Each element moves upward from below the viewport.

---

## Interaction Flow

```text
Snowflakes button -> five-second countdown -> SnowflakeEffect
Balloons button   -> five-second countdown -> BalloonEffect
Both button       -> both countdowns       -> both effects
```

The effects maintain separate active and standby states, allowing independent or combined execution.

---

## Application Screenshot

![Snowflakes and Balloons application](docs/screenshots/app.png)

---

## Google AI Studio Context

Google AI Studio was used as part of the original development workflow. The resulting React and TypeScript implementation can be reviewed, customized, and run independently as a standard Vite frontend project.

The current application does not make runtime Gemini API requests.

---

## Run Locally

Install the project dependencies and start the development server:

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

Validate TypeScript and create a production build:

```bash
npm run lint
npm run build
```

---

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

---

## Engineering Practices Demonstrated

- Component-based React implementation
- TypeScript interfaces for animation data
- Separation of animation responsibilities
- State-driven interface behaviour
- Effect lifecycle management with React hooks
- Conditional rendering based on application state
- Randomized animation parameters
- Responsive interface composition
- Local TypeScript validation and production builds
- Git-based source control

---

## What I Learned

- How to work with an AI-assisted application development workflow
- How to review and customize generated React and TypeScript code
- How to structure interactive frontend behaviour with reusable components
- How to manage countdowns and timed interface state with React hooks
- How to implement randomized visual effects with Motion
- How to separate animation logic from control-state management
- How to run and validate an application independently from its original AI development environment

---

## Project Status

Completed supporting portfolio project.

The current repository includes:

- React and TypeScript frontend implementation
- independent and combined animation controls
- five-second countdown state for each effect
- randomized snowflake and balloon behaviour
- responsive control interface
- reusable effect components
- local Vite development workflow
- TypeScript validation and production build commands

Current scope:

- browser-only frontend application;
- no backend service;
- no runtime Gemini API integration;
- no maintained Cloud Run infrastructure or deployment configuration.

---

## Author

Kateryna Yeromenko

GitHub: [Yeromenko-Kateryna](https://github.com/Yeromenko-Kateryna)
