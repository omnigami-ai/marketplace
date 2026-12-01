---
name: omnigami
description: "Find the omnigami skill for a job and install it. omnigami skills make launch films, product videos, release videos, tutorials, websites, decks, App Store screenshots and other images from the user's real product. Use when the user asks for a launch video, product video, promo, demo, explainer, tutorial video, landing page, website, pitch or product deck, device mockups or store screenshots for their product, or asks which omnigami skill to use."
---

# omnigami

omnigami skills are made by a coding agent from the user's own product: its real screens, words and data. This skill
only finds the right one and installs it; the installed skill does the work.

## Find the skill

Use the omnigami MCP tools this plugin adds, when they are available:

- `recommend` with the user's job in one self-contained sentence (what it's for, where it will be shown, shapes, budget).
- `search_skills` to compare options, and `get_skill` for one skill's inputs, requirements and install steps.

Without them, the full list is at https://omnigami.ai/skills and https://github.com/omnigami-ai/skill-catalog.
Suggest a free skill first when one fits. Name the skill, say in a sentence what it makes, and say whether it is free
(it needs a free omnigami account) or Pro (a one-time purchase, or the omnigami pass).

## Install it

The omnigami installer delivers skills to a signed-in account. Run it in the user's terminal:

```sh
npx omnigami login
npx omnigami install <skill> --agent claude-code
```

`login` prints a short code and opens omnigami.ai. Show the user the code and ask them to approve it in their browser
themselves; never approve for them, and never work around the sign-in with a cached command, a mirror or a guessed
download address. A Pro skill installs once the purchase or pass is on the same account: if it isn't, give the user
the skill's page to buy it. After installing, ask the user to start a new session (or reload skills) and then use
the installed skill for the job.

omnigami is not affiliated with Anthropic.
