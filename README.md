# Heroes App: Backend

REST API for the [Heroes App](https://github.com/Jhazeel-mmh/heroes-app), built with NestJS 11 and TypeScript. It serves a catalog of 25 DC and Marvel heroes and villains with pagination, filtering, an advanced search and summary stats for the dashboard. Hero images are served as static files.

## Endpoints

All routes are prefixed with `/api`.

| Method | Route | Description |
| --- | --- | --- |
| `GET` | `/heroes?limit=&offset=&category=` | Paginated list, optionally filtered by category (`hero` / `villain`) |
| `GET` | `/heroes/summary` | Totals and highlights for the home page (heroes, villains, strongest, smartest) |
| `GET` | `/heroes/search?name=&team=&category=&universe=&status=&strength=` | Advanced search: every filter is optional and they can be combined |
| `GET` | `/heroes/:idOrSlug` | One hero, by id or slug (`/heroes/clark-kent`) |
| `POST` | `/heroes` | Create a hero |
| `PATCH` | `/heroes/:id` | Update a hero |
| `DELETE` | `/heroes/:id` | Delete a hero |

Example:

```bash
curl "http://localhost:3000/api/heroes?limit=6&offset=0&category=hero"
curl "http://localhost:3000/api/heroes/search?universe=Marvel&strength=8"
```

## How it is built

- **Validation:** DTOs with `class-validator`. A global `ValidationPipe` uses `whitelist`, `forbidNonWhitelisted` and implicit type conversion, so query strings such as `limit=6` arrive as numbers and unknown fields are rejected.
- **Data:** an in-memory dataset (`src/data/heroes.data.ts`) behind a service, so a database can be added later without changing the controller.
- **Static files:** `@nestjs/serve-static` serves `public/`, including the hero images.
- **CORS** is enabled for the frontend.

```
src/
├── common/dto/pagination.dto.ts
├── data/heroes.data.ts
├── heroes/
│   ├── dto/          # create, update, advanced search
│   ├── entities/     # Hero
│   ├── heroes.controller.ts
│   ├── heroes.service.ts
│   └── heroes.module.ts
├── app.module.ts
└── main.ts
```

## Getting started

```bash
git clone https://github.com/Jhazeel-mmh/heroes-app-backed.git
cd heroes-app-backed
npm install
npm run start:dev      # http://localhost:3000/api
```

The port can be changed with the `PORT` environment variable.

| Command | What it does |
| --- | --- |
| `npm run start:dev` | Start in watch mode |
| `npm run build` / `npm run start:prod` | Build and run the compiled app |
| `npm run lint` / `npm run format` | ESLint and Prettier |
