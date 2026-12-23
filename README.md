![Every brand has a shell. Software that grows around what one brand wants.](media/hero.png)

# shell

**Every brand has a shell.** It starts as one screen that a brand shares with the ShopOS company working for it. It grows into the software that brand runs on. Later, it can grow into the storefront its shoppers see.

> **0.1 alpha.** This is a working prototype for sharing the idea. The brands, work and numbers are made up, and nothing is connected yet. [What is real and what is not](#what-is-real-today)

![A tour of the shell: the opening, setup, and the first screen](media/opening.gif)

[Watch the full tour (1:44, no sound)](media/tour.mp4)

## The idea

Most brands bend to fit their software. A shell does the opposite. You begin with one problem and one screen, and the software grows from there, in the direction that brand wants.

Two brands start from the same code. A year later their shells should look nothing alike.

Read the [full thesis](docs/thesis.md).

## Three workshops

![Workshop 1 packs the harness. Workshop 2 solves one problem. Workshop 3 sets up the shell.](media/shops.png)

ShopOS runs three workshops with each brand.

| | What happens | What the brand leaves with |
| --- | --- | --- |
| [**1. Pack the harness**](workshops/1-harness.md) | Build the warehouse, then skills, then workflows, then routines | One plugin and one MCP, installed and working |
| [**2. Solve one problem**](workshops/2-problem.md) | Pick one problem and build on it together | First outputs, and one number to move |
| [**3. Set up the shell**](workshops/3-shell.md) | Choose the company that owns the outcome and open the shell | Software in the brand's own look, theirs to edit |

## What you can do in it

### Set it up in three steps

Pick a brand, its skills and one outcome. The outcome decides which company you work with. The shell takes its look from the brand's own CSS.

![Choosing a brand, skills and an outcome](media/setup.gif)

### Work with five companies in one frame

Each company has its own screens on the left and one job on the right. Review, Rules and People are the same everywhere.

![Moving between the five companies](media/companies.gif)

| Company | It owns | Its screens |
| --- | --- | --- |
| **Crafeed** | Ads that bring in orders | Best ads, Videos, Pictures, Catalog, Next ads, Launch |
| **KTLG** | Product pictures that sell | Last night, Batches, Tests |
| **Content Factory** | A new post every day | Best posts, This week, Ideas, Pages |
| **Herd Unherd** | A campaign people talk about | The herd, The idea, Campaign, Film, Weekly drop |
| **4Lunches** | Knowing what customers want | Surveys, Answers, Insights, Customers, Questions |

[More pictures of each one](docs/companies.md)

### Say it once

Send work back with one tap. The reason becomes a rule, and the company follows it from then on.

![Sending three pictures back and seeing the new rule](media/review.gif)

### See why an ad works

Drag along a video to see which scene loses people. Then ask for new ads that keep the best scene and replace the worst.

![Dragging through an ad and asking for new versions](media/bridge.gif)

### Turn what customers say into work

An insight from 4Lunches goes to the company that can use it, and lands there as something to make.

![Giving an insight to KTLG](media/listening.gif)

### Change it by asking

The people running the store can change their shell in plain words. They can also open the code.

![Asking for a light page, navy, and rounder corners](media/edit.gif)

[How editing works](docs/editing.md)

## How it grows

![The harness, one problem, and the first shell are built. The brand's own software and the storefront are planned.](media/grow.png)

1. **Harness.** What the brand knows, packed so any agent can use it.
2. **One problem.** Real work on one outcome.
3. **First shell.** The shared screen in this repo.
4. **The brand's own software.** Real data behind it, and new screens as the brand asks for them.
5. **The storefront.** The same shell, turned to face shoppers, with products and checkout from Shopify.

Steps 4 and 5 are not built. See the [roadmap](ROADMAP.md).

## Run it

You need Python 3 to run it and Node 22 to test it. There is nothing to install.

```bash
npm start
```

Then open <http://localhost:4720>. Try your own brand: choose **Your own** in the first step and paste some CSS from your site.

```bash
npm test
```

## Connect the harness

The shell is what people look at. The harness is what agents use. In Claude Code, this adds the Sloosh skills and server together:

```
/plugin install sloosh --marketplace Shop-OS/sloosh-plugin
```

In any other agent, add this MCP server:

```
https://mcp.sloosh.ai/mcp
```

[Setup for every agent](workshops/1-harness.md#install-it)

## What is real today

| Real in 0.1 | Sample or planned |
| --- | --- |
| Setup, the opening, and five company shells | The three brands, their products and all their work |
| Whose turn it is, approving, sending back, and learned rules | Every number, quote and customer |
| Reading a look from pasted CSS | Reading it from a live website |
| Simple changes by typing, or by pasting an answer from Claude | New screens made by asking |
| Choices saved in one browser | Sign-in, and two people seeing the same shell |
| | Ad accounts, Shopify and the warehouse connected |

## In this repo

| | |
| --- | --- |
| [`docs/thesis.md`](docs/thesis.md) | Why every brand gets a shell |
| [`docs/how-it-works.md`](docs/how-it-works.md) | What a shell is made of, and how to add a company |
| [`docs/editing.md`](docs/editing.md) | Changing a shell, with or without code |
| [`docs/backend.md`](docs/backend.md) | The backend it needs next |
| [`docs/companies.md`](docs/companies.md) | Each company, with pictures |
| [`workshops/`](workshops) | How to run each workshop |
| [`ROADMAP.md`](ROADMAP.md) | What comes after 0.1, and what is undecided |
| [`site/`](site) | The prototype |
| [`media/`](media) | Every picture, GIF and video, ready for a deck |

## Credits

The opening uses the Stageshow kit by Benji Taylor, under the [MIT License](opening/kit/LICENSE). Company names and logos belong to their owners. No license has been chosen for the rest of this repo yet.
