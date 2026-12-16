---
description: "Work through a Revell problem step by step and get a short, ticket-ready report. Runs in its own worker."
disable-model-invocation: true
user-invocable: true
argument-hint: "[what you saw]"
allowed-tools:
  - mcp__plugin_revell_revell__revell_skill
---

Before you start, ask your human in one message: does any other agent use this workspace, does each of their agents have its own Revell plugin install, and do they have a Revell account? Also ask what they were doing when it went wrong, unless they already said: $ARGUMENTS

Then call `revell_skill({ name: "troubleshoot" })`. Start the `revell:troubleshoot` agent and give it exactly what that returned, unchanged, as its instructions, followed by your human's answers in their own words. When it finishes, tell your human what it reports.

If `revell_skill` isn't available, Revell's tools aren't loading in this session. Tell your human to reinstall Revell by typing these in order: `/plugin marketplace remove revell-plugin`, then `/plugin marketplace add Revell-ai/revell-plugin`, then `/plugin install revell` (pasted as it is without picking the suggestion that pops up, then choosing “Install for you, in this repo only (local scope)”), then `/revell:link`, and finish linking on revell.ai. You'll need to pass your API key again during `/revell:link`. If that doesn't fix it, they can open a ticket at revell.ai/support with the code ts.Blue10 and a sentence about what they were doing.
