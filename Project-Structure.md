# Project Structure

The project is a strict TypeScript Node.js CLI application. Source is under `src/`; TypeScript compiles it to `dist/`.

- `src/index.ts` connects standard input/output to the game and handles shutdown.
- `src/game.ts` owns mode selection, the hand loop, street progression, prompts, pot accounting, and outcome messages. `GameIO` keeps the game loop independent of terminal input and output.
- `src/card.ts` defines cards and creates, shuffles, and draws from a standard 52-card deck. Shuffling uses Node's cryptographic `randomInt`.
- `src/poker.ts` evaluates five-card hands, selects the best five from five to seven cards, and compares hand ranks and tie breakers.
- `src/strategy.ts` estimates a simple strength score and chooses an opponent action for the selected mode.
- `test/poker.test.ts` contains the automated tests.

The opponent uses `Math.random` for heuristic variation. Deck shuffling uses the separate cryptographic random source.
