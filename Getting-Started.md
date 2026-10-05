# Getting Started

## Requirements

- Node.js 26.10.0 or newer (the repository pins this in `.nvmrc`).
- npm.

## Install and run

Clone the repository, then run:

```sh
npm ci
npm start
```

`npm start` builds the TypeScript source before starting the game. To build separately and run the compiled entry point:

```sh
npm run build
node dist/src/index.js
```

At startup, enter `easy`, `medium`, or `hard`. Follow the prompt with `check`, `bet`, `call`, or `fold`, as offered. At the end of a hand, enter `yes`/`y` to continue or `no`/`n` to quit.

For Docker instructions, see the [README](https://github.com/karshh/CLI-Poker#docker).
