# Ally · Nudge page prototype

An interactive prototype of the **Nudge** tab for Ally, a period tracking app. It was made for the product design internship assessment.

**Live prototype:** https://ggayathri1730.github.io/ally-nudge/
**Figma file:** _add link here (view access, no login)_

## What's in it

**Screen 1: Nudge landing page**
- Empty state, with an explanation of Nudge and a "How Nudge works" sheet
- Filled state with Rohan, Maya and Mum, a short summary of what each can see, and a hint of how their last nudge landed
- Adding someone on the same page: choose a relation, create an invite, share it, then see it as "waiting" with resend and cancel

**Screen 2: Person page**
- Write a nudge from a ready-made suggestion or in her own words (up to 200 characters)
- Reword with AI in four tones, with a loading state, a side-by-side comparison with her original, and a failure state. She can always keep her own words
- Preview exactly what the person will receive, then send, sent and failed (offline) states, with the draft kept
- Nudge history with time and delivered or seen status
- A calm "seen" moment and a gentle line about how her care is landing over time
- Item-by-item control over what this person can see, with a live preview

## How to try it

Use the buttons under the phone to jump to the empty or filled state, make Rohan "see" the latest nudge, accept an invite, or simulate being offline.
Home, Insights and Learn are simplified reference screens and are outside this task.

## Design decisions

- **Not a messenger.** There are no bubbles, reply box, unread counts or keyboard-first layout. Nudges are small cards with a quiet status dot.
- **Privacy is always visible.** Each person's page states what they can see. Symptoms, moods and notes appear only as a locked "always private" row and are never listed.
- **Rewarding without pressure.** A soft "it landed" moment and a calm sent confirmation. There are no streaks, scores, counters or reminders about unseen nudges, and "seen" only shows when it is true.
- **She stays in control.** Reworded text is only a suggestion. Nothing changes or sends without her choice, and failures keep her draft.
- **Consistent with Ally.** Warm cream and coral, rounded cards and Figtree type, with soft green used only for "seen".

## Assumptions

- Light mode only, mobile frame (390 wide)
- "Seen" and "joined" are simulated with the demo buttons
- Rewording uses sample text in place of a real AI model

## Built with

A single HTML file with plain CSS and JavaScript. It has no build step and is hosted on GitHub Pages.
