# How a shell works

There is no framework and no build step. A shell is one JSON object, a set of rules, and a function that draws it.

```mermaid
flowchart LR
  A[Setup answers] --> B[make]
  B --> C[The shell, one JSON object]
  C --> D[draw]
  D --> E[The screen]
  E -->|approve, send back, ask| F[act]
  F --> C
  G[Edit in Claude] --> H[change, which checks it]
  H --> C
```

## What is in a shell

| Part | What it holds |
| --- | --- |
| `name`, `studio`, `owners` | The brand, the company, and one person for each |
| `kit` | The look: colours, letters, corners, light or dark |
| `css` | The brand's own extra CSS |
| `words` | The headline and the names of the two main buttons |
| `use` | The skills, workflows and routines turned on |
| `rules` | What the company follows, including what it learned |
| `work`, `batches` | Every piece, whose turn it is, and everything said about it |
| `set` | Any other choice someone made on a screen |

## Whose turn

Each piece of work is always in one of three places: with the brand, with the company, or done. You can only act on your own turn.

```mermaid
stateDiagram-v2
  direction LR
  [*] --> Company
  Company --> Brand: share
  Brand --> Company: send back, with a reason
  Brand --> Done: approve
  Done --> [*]
```

A reason can teach a rule. That happens only when **Learn from feedback** is turned on in setup.

## Where the code is

| File | Its job |
| --- | --- |
| `site/app/data.js` | Brands, companies, outcomes, owners, and the reasons for sending work back |
| `site/app/samples.js` | All the sample work and numbers |
| `site/app/claude.js` | Changing a shell by asking |
| `site/app/app.js` | Setup, addresses, dragging and saving |
| `site/shell/shell.js` | The rules above. It knows nothing about the page |
| `site/shell/theme.js` | Turning CSS into a look, and checking it is safe and readable |
| `site/shell/draw.js` | The frame |
| `site/shell/screens/` | One file per company, plus the shared screens |
| `opening/` | Source of the opening. The built copy is in `site/opening/` |

## Add a company

1. Add it to `STUDIOS` in `data.js`, with its logo in `site/studios/`.
2. Add its outcome to `OUTCOMES`: the number, where it starts, the goal, and the reasons work goes back.
3. Add its sample work to `samples.js`.
4. Add a file in `screens/` that exports `nav` (its menu) and `screens` (one function each). Copy `posts.js`, the shortest.
5. Add that file to `SCREENS` in `draw.js`.

Review, Rules and People come for free.

## Design rules

- Every size and space is a multiple of 8px. 4px is the only half step.
- One job per screen, with the main thing at the top.
- The brand's look always wins over ours.
- Plain words. A new person should understand a screen in two seconds.

## Checks

`npm test` checks the rules. `test/walk.py` uses the page in a real browser at six sizes and measures the shell against the 8px grid:

```bash
CHROME=/path/to/chrome uvx --with playwright python test/walk.py
```

To film the pictures again, start the site and run `tools/film.py`, `tools/art/art.py` and `tools/tour.py`.
