### Hi 👋

I work on products, and I build some of them myself: I write the spec and the acceptance criteria, then ship the code with [Claude Code](https://claude.com/claude-code).

## What I'm building

### [user-reactions](https://github.com/atuuri/user-reactions-widget) · [![npm](https://img.shields.io/npm/v/@user-reactions/widget?label=npm)](https://www.npmjs.com/package/@user-reactions/widget)

A feedback element you put next to an AI answer or a key step in a product flow. It asks thumbs up/down, CSAT or CES, takes an optional comment, and sends the rating together with its context: which feature, which answer or step, which model or release. It also counts impressions, so you can see the response rate and not only the votes.

**Why:** teams change prompts, models and flows all the time, but rarely know whether the experience got better. The buttons are easy; the context is what makes the feedback usable.

- One `<script>` tag or `npm install @user-reactions/widget`
- Web Component, no dependencies, under 8 kB
- No cookies, no storage, no tracking; never breaks the host page
- English, Finnish and Swedish

[Repo](https://github.com/atuuri/user-reactions-widget) · [npm](https://www.npmjs.com/package/@user-reactions/widget) · [Spec](https://github.com/atuuri/user-reactions-widget/blob/main/docs/widget.md) · [Changelog](https://github.com/atuuri/user-reactions-widget/blob/main/CHANGELOG.md)

<!--
### Apollo Live Feed
Add when ready: one line on what it is, one on why, then links (site, repo).
-->

## How I work

Spec first, small milestones, each with acceptance criteria and tests. The [widget spec](https://github.com/atuuri/user-reactions-widget/blob/main/docs/widget.md) is a good example of what I hand over before any code is written.
