# bAIte

a five-unit ai course that runs as an app: pick a unit, work through the map of lesson nodes, keep your streak going, and unlock the glossary as you clear them.

## screens

- `/` **journey** - the unit selector and the course map. the five units (prompt like a pro, neural plumbing, latent space, attention mechanisms, agentic workflows) sit as nodes on a ring around the course core, and the node you are on opens its lesson. the top bar carries your streak and gems.
- `/lesson` **lesson** - a lesson on temperature: what the setting does, a control from 0.0 to 1.0, then a question that checks the idea with three answers to pick from. clearing it takes you back to the map.
- `/codex` **codex** - the glossary: lora, rag, temperature, tokenization, attention, diffusion, quantization, moe, zero-shot and vector db, filterable by all / llms / vision / agents, with the terms you have reached unlocked and the rest still sealed.
- `/profile` **profile** - streak, terms mastered, accuracy and units cleared, your handle, and the victory card export.

## run it

node 22 and pnpm 10, per `.mise.toml`:

```sh
pnpm install
pnpm dev        # http://localhost:8443, or $PORT
pnpm build      # static output in dist/
pnpm preview
```

## how it is organised

- `src/App.tsx` - the app: the phone shell, the four screens, the router, and the course content the screens render (units, the map nodes, the temperature lesson, the codex terms, the profile stats).
- `src/index.css` - theme, type, focus styles and the slider styling.
- `src/imports/` - images from the design pass.
- react 19, vite, tailwind 4, react-router.
