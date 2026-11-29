# Agent kanban

A kanban board you share with Claude. You both read and edit the same cards, so Claude remembers what you're working on and handles some of the project management.

![The board with joke cards](screenshot.png)

It's one HTML file that runs as a [Claude artifact](https://claude.ai) with a small shared database. You open it in your browser or in the Claude app on your phone. Claude reads and writes the same cards from any chat.

## Install

Tell Claude:

> Publish `board.html` from https://github.com/berupe/agent-kanban as an artifact with the `db` capability, add the cards in `starter-cards.json` to its `cards` collection, then open it.

It comes with a few starter cards to get you going. Add your own from chat ("add a card: renew the domain, due Dec 19") or with the **+** button.

## How it works

- **Columns:** Now (three cards max), Next, Waiting, Dated, Someday, and Done.
- **Cards** have a title, a first step, a "done when," and a why, so a fresh session can pick one up cold.
- **Trays:** each queue column folds shut. Close all, open one, and the rest of the board goes quiet.
- **From chat:** tell Claude something's done or new and it updates the board. You can also drag cards around by hand.

## For agents

Cards live in the `cards` collection. One document per card:

| Field | Meaning |
|---|---|
| `title` | What the task is |
| `column` | `now`, `next`, `waiting`, `dated`, `someday` or `done` |
| `order` | Position in its column, from 0 |
| `firstStep` | The smallest next action |
| `doneWhen` | How you know it's finished |
| `why` | Why it matters |
| `trigger` | Waiting cards: what it's waiting for |
| `date` | Dated cards: `YYYY-MM-DD` |
| `group` | Optional tag, like `Admin` |
| `ref` | Optional link or file |
| `doneAt` | Set when moved to `done` |

Rules: keep Now at three cards or fewer. Put new cards in the right column. Mark cards done when the user says so in chat.

## Feedback and ideas

This is free and open source, made to be shared. I'd love to hear how you use it, what you changed, or ideas to make it better. [Open an issue](https://github.com/berupe/agent-kanban/issues) or send a pull request.

## Credits

Tick sparkles use [canvas-confetti](https://github.com/catdad/canvas-confetti) (ISC). The dithered road uses the 8×8 Bayer table from [paper-design/shaders](https://github.com/paper-design/shaders) (Apache-2.0) and the method from Surma's "Ditherpunk."

MIT licensed. See [LICENSE](LICENSE).
