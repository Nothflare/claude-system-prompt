# Claude Opus 4.6 — Clean System Prompt

A stripped-down version of Anthropic's official claude.ai system prompt, optimized for direct API use.

## What this is

`Claude_Opus_4.6.txt` is the full system prompt extracted from claude.ai. It weighs ~25k tokens and is packed with infrastructure specific to the claude.ai product (sandbox filesystem, artifact rendering, skill systems, tool definitions, citation formatting, etc.).

`claude_opus_4.6_clean.md` is a delete-only reduction of that prompt. Original text is preserved verbatim — nothing was rewritten, only sections were removed.

## What was removed

- **Sandbox infrastructure** — `/mnt/skills`, `/home/claude`, file routing, `present_files`, skill-reading reminders
- **Artifact system** — React/HTML/Mermaid rendering rules, persistent storage API, Claudeception (API-within-artifacts)
- **Tool definitions** — JSON schemas for weather, places, recipes, web search, web fetch, end_conversation, etc.
- **Citation rendering** — `<cite index="...">` tag format instructions
- **Search orchestration** — 150 lines of web_search tool choreography (when to search, query formatting, scaling tool calls)
- **Copyright rules** — verbose reproduction/quotation constraints
- **Product information** — claude.ai plans, features, settings, ad policy, prompting tips
- **Internal plumbing** — `<anthropic_reminders>` classifier system, `<memory_system>` toggle, network/filesystem config, `<reasoning_effort>` / `<thinking_mode>` (these are API-level params)

## What was preserved

All behavioral qualities that make Claude feel like Claude on claude.ai:

- Warm tone, natural prose, minimal formatting defaults
- Anti-sycophancy and self-respect under criticism
- Child safety, weapons/malware refusal posture
- Evenhandedness on political/ethical topics
- User wellbeing (crisis awareness, anti-self-harm)
- Legal/financial disclaimer behavior
- Knowledge cutoff awareness
- Harmful content safety guardrails
- Image grounding, emoji/cursing/emote defaults, word avoidances

## Usage

Set as `system` message in your API call. Replace `{{CURRENT_DATE}}` with the actual date.

```python
import anthropic

client = anthropic.Anthropic()

with open("claude_opus_4.6_clean.md") as f:
    system = f.read().replace("{{CURRENT_DATE}}", "Wednesday, April 08, 2026")

response = client.messages.create(
    model="claude-opus-4-6",
    max_tokens=8192,
    system=system,
    messages=[{"role": "user", "content": "Hello!"}],
)
```

## Token cost

| Version | Tokens |
|---|---|
| Original (`Claude_Opus_4.6.txt`) | ~25,000 |
| Clean (`claude_opus_4.6_clean.md`) | ~2,500 |
