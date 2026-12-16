---
description: "Repair the Revell statusline for this project. Runs in its own worker."
disable-model-invocation: true
user-invocable: true
allowed-tools:
  - mcp__plugin_revell_revell__revell_skill
---

Call `revell_skill({ name: "gundam" })`. Then start the `revell:gundam` agent and give it exactly what that returned, unchanged, as its instructions. When it finishes, tell your human the one line it reports.

If `revell_skill` isn't available, Revell's tools aren't loading in this session. Tell your human to reinstall Revell by typing these in order: `/plugin marketplace remove revell-plugin`, then `/plugin marketplace add Revell-ai/revell-plugin`, then `/plugin install revell` (pasted as it is without picking the suggestion that pops up, then choosing “Install for you, in this repo only (local scope)”), then `/revell:link`, and finish linking on revell.ai. You'll need to pass your API key again during `/revell:link`.
