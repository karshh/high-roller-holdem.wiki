# Development

## Build and test

Install the pinned development dependencies and run the project checks:

```sh
npm ci
npm run build
npm test
```

The test command builds the TypeScript project and runs the compiled Node test files. TypeScript compiler options enable strict checking and additional safety checks; see `tsconfig.json`.

## Docker

Build and run the interactive container from the repository root:

```sh
docker build --pull -t cli-poker .
docker run --rm -it cli-poker
```

The image build runs tests. The final image contains the compiled application and Node.js runtime, runs as the unprivileged `node` user, and does not expose network ports.

## Main boundaries

Keep hand ranking in `poker.ts`, deck/card behavior in `card.ts`, opponent decisions in `strategy.ts`, and terminal orchestration in `game.ts`/`index.ts`. The game loop uses the `GameIO` interface, which allows it to run against alternate input/output adapters.
