# RēDesign

> Drop in a UI screenshot and RēDesign runs it past many AI models at once, then gives you a browsable wall of self-contained HTML redesigns to compare. Runs locally on Bun.

Last updated: 2026-12-19. Final version: 1.8.0 (retired as a standalone product; source stays on GitHub). Publisher: LunarWerx Studios (LunarWerx LLC).
Canonical URL: https://redesign.lunarwerx.com/
Pricing (machine-readable): https://redesign.lunarwerx.com/pricing.md
Source: https://github.com/LunarWerxs/ReDesign

## What is RēDesign?

RēDesign is a local control panel (Bun + Hono back end, Vue 3 + Vite + Tailwind + shadcn-vue front end) that sends one UI screenshot to Claude, GPT, Gemini, DeepSeek, Qwen, and Meta AI in parallel, plus any OpenAI-compatible model added via JSON config. Each result renders as real, working HTML inside a locked-down iframe beside the original screenshot so you can compare directions side by side.

## Key capabilities

- Parallel multi-model runs: Claude, GPT, Gemini, and Qwen see the screenshot natively; DeepSeek uses an auto-generated description.
- Prompt presets: Faithful Refresh, Bold Reimagine, Clarity & Accessibility, Conversion, Minimalist, Material 3, Approachable, Playful, or custom prompts.
- Reference images and key rotation: borrow mood and colors from reference looks, stack API keys with automatic cooling and retry, and run `--mock` for $0 dry runs.
- Local-first and scriptable: runs on `127.0.0.1:5178` with a CLI twin and an MCP server for agents.

## Comparison

| Approach | Models per run | Output | What you pay for |
| --- | --- | --- | --- |
| RēDesign | Parallel run across configured models | Real HTML per model, side by side | Free tool; your own API usage |
| Single AI chat (ChatGPT, Claude, Gemini) | 1 per conversation | One chat reply at a time | That chat product's subscription or API rate |
| Manual redesign (Figma and similar) | None | Hand-built mockup or frontend | Design tool subscription or solo free tier; your time |

## Pricing and licensing

- **Personal and noncommercial use:** Free under the PolyForm Noncommercial License 1.0.0; source on GitHub (`--mock` costs $0).
- **Commercial use:** Requires a separate licence from LunarWerx, quoted on request.

## Links

- Website: https://redesign.lunarwerx.com/
- Contact and support: https://redesign.lunarwerx.com/contact.html
- Full AI brief: https://redesign.lunarwerx.com/llms-full.txt
- Short AI brief: https://redesign.lunarwerx.com/llms.txt
- GitHub source: https://github.com/LunarWerxs/ReDesign
- LunarWerx Studios: https://lunarwerx.com/
