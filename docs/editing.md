# Changing a shell

A shell belongs to the brand. The people running the store can change it, and so can their developers.

![Changing a shell by asking](../media/edit.gif)

## By asking

Press **Edit in Claude** and say what you want.

| Where it runs | What happens |
| --- | --- |
| Opened as a Claude artifact | Claude reads the request and makes the change |
| Anywhere else, such as your own computer | Simple requests work without a model: a colour, a font, light or dark, corners, new button names |
| With your own Claude | Copy the shell across, ask for anything the look allows, and paste the answer back |

Every answer is only a suggestion. The shell checks each part before using it: colours have to be real, text has to be readable, and CSS that loads things from outside is refused, apart from Google Fonts. You can undo what you just did.

## With code

For a new screen, a new number or a new button, change the code. It is small, and has no build step.

1. Copy this repo for the brand.
2. Start with that company's file in `site/shell/screens/`.
3. Run `npm test` before sharing it.

[How the code fits together](how-it-works.md)

## Who can change what

| | Today | Planned |
| --- | --- | --- |
| Colours, letters, corners, button names | By asking | |
| Owners' names | On the People screen | |
| Rules | By sending work back with a reason | Edit and remove them |
| New screens and numbers | In code | By asking, with a preview before it goes live |
| Undo | The last change | Every version, with who changed it |

## Keeping many shells healthy

If every brand edits its own copy, fixes to the shared code become hard to pass on. The plan is to split a shell in two:

- **The core**: whose turn it is, rules, saving, safety. Shared by every brand and updated for all.
- **The brand's part**: look, words, screens and layout. Owned by the brand and never overwritten.

0.1 does not split them yet. It is the first thing to settle before a second real brand joins. See the [roadmap](../ROADMAP.md).
