# Weddings in May: clickable prototype

An early, clickable prototype of the Weddings in May app, built around May, an AI wedding planner. It is one self-contained HTML file with no build step.

## Run it

Open `index.html` in a browser. Or serve the folder:

```
npx serve .
```

Use the panel on the left (on desktop) to jump to any part. "Start again" resets everything. Taps are remembered in your browser's localStorage under `wim-proto2`.

## What's in it

- **Onboarding** is one chat that scrolls up, with quick replies above the text box and the voice button always beside it. It can also start as a voice **first planning session**, where both partners say hello so May learns their voices.
- **The four pillars** sit in a pinned panel and fill in as the couple answers: when, where, how many and how much. There's one question on each. Anything they're unsure about becomes an early Today task.
- **First Today** is short, in chunks: set up the inbox and settle the pillars (where comes last), then the first big task, "Find your venue", broken into steps.
- **Tabs:** Today, Vendors, Drafts, Budget, Plan.
  - Budget has forecasting (a guest-count slider) and a budgeting session with local estimates.
  - Plan is a rough timeline working back from the date.
- **Task types:** Action needed, Task, Decide or talk about, For info, Later.
- **Vendor touches:** "Let the date go" release emails, and May in the room for recorded vendor calls and venue tour photos.
- **AI disclosure:** May always says she is an AI.
- **May herself** is the `<may-avatar>` web component (a lavender halftone portrait whose dots animate), inlined in `index.html`. Its states are idle, listening, thinking, ok and pointing.

`palettes.html` is the colour exploration behind the chosen palette:
- white background
- blues `#E0EBF6`, `#5992C6` and `#22446B`
- cream `#FBF7EC` as an accent
- wisteria `#A593D6`, with `#7765B8` wherever there's white text

On desktop, the panel on the right also has a **Comments and ideas** box. Notes are shared through the Claude artifact version of the prototype; opened from this repo, they stay in your browser. The left panel has a **Forks in the conversation** section that jumps to the biggest branches.

See `docs/DECISIONS.md` for the product decisions so far.
