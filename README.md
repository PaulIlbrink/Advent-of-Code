# Advent-of-Code

Mijn oplossingen voor [Advent of Code](https://adventofcode.com/), in TypeScript op [Bun](https://bun.sh/).

## Structuur

```
YYYY/DD/
  solution.ts            exporteert solve(input): SolveResult
  solution.test.ts       tests met bun:test (niet bij elke dag)
  input.example*.txt     voorbeeldinput uit de puzzeltekst
  input.txt              je eigen puzzle-input (niet in git)
template/                startpunt voor een nieuwe dag
runner.ts                voert een of alle dagen van een jaar uit
types.d.ts               globaal type SolveResult
```

Nu aanwezig: 2024 dag 1-14 en 2025 dag 1-11.

## Installeren

```sh
bun install
```

## Een dag draaien

```sh
bun run start [jaar] [dag] [--example] [--benchmark]
```

- `jaar`: vier cijfers. Zonder jaar pakt de runner in december het huidige jaar, daarbuiten het vorige.
- `dag`: 1-25. Zonder dag draaien alle dagmappen van dat jaar.
- `--example`: leest `input.example.txt` in plaats van `input.txt`.
- `--benchmark`: draait elke oplossing 25 keer en toont de gemiddelde tijd.

Voorbeeld: `bun run start 2024 13 --example`.

`bun run watch` doet hetzelfde en draait opnieuw bij elke wijziging.

## Tests

```sh
bun test            # alleen 2025: bunfig.toml zet de test-root op ./2025
bun test ./2024     # de tests van 2024
bunx tsc --noEmit   # typecheck
```

## Nieuwe dag

Kopieer `template/` naar `YYYY/DD/`, zet de voorbeeldinput in `input.example.txt` en je eigen input in `input.txt`.

## Puzzle-input

`input.txt` staat bewust in `.gitignore`: Advent of Code vraagt de persoonlijke puzzle-input niet te publiceren.
Alleen de lege `template/input.txt` is getrackt. Haal je input zelf op via de puzzelpagina.
