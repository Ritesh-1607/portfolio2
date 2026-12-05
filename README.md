# Ritesh's World

A playable 3D portfolio on a small round planet (about 47% sea, 53% land). Walk, swim, drive the boat,
fly the plane all the way round the world, and parachute down. Built with React and WebGL 2.
All models are generated in code, so there are no asset files to load.

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move / steer / throttle | WASD or arrows | stick |
| Run / faster swim | Shift | push stick fully |
| Jump / climb | Space | Jump / Up button |
| Descend / drop faster | C | Down button |
| Interact, enter, exit | E | on-screen button |
| Call boat / parachute / auto-land | B / J / L | on-screen button |
| Orbit or close view / map / reset | V / M / R | top buttons |
| Rotate / zoom | drag / scroll | drag / pinch |

## Edit your content

Change your name, tagline, projects, skills and links in `src/data/portfolio.js`.

## Run locally

```sh
npm ci
npm run dev
```

## Deploy

**Upload every file and folder, including `src/` and `public/`.** `package.json` must be at the top
level of the repository (or set that folder as the root directory in Cloudflare).

### Cloudflare Workers (Workers & Pages > Create > import a repository)

| Setting | Value |
| --- | --- |
| Build command | `npm run build` |
| Deploy command | `npx wrangler deploy` |
| Root directory | `/` |

Set `"name"` in `wrangler.jsonc` to the same name as your Worker.

### Cloudflare Pages

| Setting | Value |
| --- | --- |
| Framework preset | Vite (or React (Vite)) |
| Build command | `npm run build` |
| Build output directory | `dist` |
| Root directory | `/` |

Do not set a deploy command for Pages. `.nvmrc` selects Node 22.
