<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg" />
  <img src="assets/logo-light.svg" alt="Babelize" width="72" />
</picture>

# Babelize skills

**Make your app multilingual from your coding agent, and keep it that way.**

[![License: MIT](https://img.shields.io/badge/license-MIT-00bd7d.svg)](LICENSE)
[![Babelize CLI on npm](https://img.shields.io/npm/v/babelize?label=babelize%20cli&color=00bd7d)](https://www.npmjs.com/package/babelize)
[![Skills](https://img.shields.io/badge/skills-7-00bd7d.svg)](#the-skills)
[![Agents](https://img.shields.io/badge/works%20with-Claude%20Code%20%C2%B7%20Codex%20%C2%B7%20Cursor%20%C2%B7%2040%2B%20more-222.svg)](https://github.com/vercel-labs/skills#supported-agents)

```bash
npx skills add babelize/skills
```

Then ask your agent: *"Translate this app into French and German."*

<img src="https://raw.githubusercontent.com/babelize/examples/main/.github/assets/tasklane-languages.webp" alt="The same app in English, French, German and Japanese after one run" width="820" />

<sub>A real Next.js app after one run. Full history, including what a human fixed in review: <a href="https://github.com/babelize/examples">babelize/examples</a></sub>

</div>

---

## Install

<table>
<tr><td><b>Any agent</b><br><sub>Claude Code, Codex, Cursor, Gemini CLI, Copilot, 40+ more</sub></td><td>

```bash
npx skills add babelize/skills
```

</td></tr>
<tr><td><b>Claude Code plugin</b></td><td>

```text
/plugin marketplace add babelize/skills
/plugin install babelize@babelize
```

</td></tr>
</table>

**You need** Node 18+ and a git repository. **No API key and no account:** your agent writes the translations itself, and Babelize does the parts agents get wrong.

## The skills

Just ask in plain words. The agent picks the right skill.

### Set up

| Skill | Ask your agent | What happens |
|---|---|---|
| 🌍 [**localize-app**](skills/localize-app/SKILL.md) | *"Translate my app into German and French"* | Finds hardcoded UI text, wraps it, sets up the right i18n library (next-intl, react-i18next, vue-i18n…), translates, then reviews the diff and reverts anything that isn't UI. Runs your typecheck, lint and tests. |
| 🔎 [**find-hardcoded-strings**](skills/find-hardcoded-strings/SKILL.md) | *"How much work would i18n be?"* | Read-only audit: every hardcoded string by file and line, and which ones shouldn't be translated. |

### Maintain

| Skill | Ask your agent | What happens |
|---|---|---|
| 🔄 [**sync-translations**](skills/sync-translations/SKILL.md) | *"Some pages still show English"* · *"Add Spanish"* | Finds missing keys, broken `{placeholders}` and bad ICU plurals, and fills only the gaps. Keeps every existing translation and changes no code. |
| 📚 [**translate-docs**](skills/translate-docs/SKILL.md) | *"Translate our docs into Japanese"* | Markdown and MDX with code blocks, links, frontmatter and components intact. Fumadocs, Docusaurus, Nextra, Starlight. |

### Test

| Skill | Ask your agent | What happens |
|---|---|---|
| 🧪 [**pseudo-localize**](skills/pseudo-localize/SKILL.md) | *"Test my UI with long text"* | Offline, no key: fake accented text (`⟦Sávé⟧`) exposes missed strings, truncation and overflow before you pay for translations. |
| ✅ [**i18n-ci-check**](skills/i18n-ci-check/SKILL.md) | *"Fail CI when translations are missing"* | A GitHub Actions step (or any CI) that blocks missing keys and broken placeholders. No account or key. |

### Automate

| Skill | Ask your agent | What happens |
|---|---|---|
| 🤖 [**auto-translate-on-push**](skills/auto-translate-on-push/SKILL.md) | *"Keep translations in sync automatically"* | Connects the Babelize GitHub App: every push gets its new strings translated in one pull request that stays updated. Free plan included. |

**Frameworks:** React · Next.js · Vue · React Native / Expo · Django · static HTML

## What a run looks like

Part of [the real, unedited diff](https://github.com/babelize/examples/commit/d63ae53) from the Next.js example:

```diff
+import { useTranslations } from "next-intl";
+
 export function Header() {
+  const t = useTranslations();
   return (
     <header>
-      <a href="/" className="logo" aria-label="Tasklane home">
+      <a href="/" className="logo" aria-label={t("header.tasklaneHome")}>
-        <a href="#features">Features</a>
-        <a href="#pricing">Pricing</a>
+        <a href="#features">{t("header.features")}</a>
+        <a href="#pricing">{t("header.pricing")}</a>
```

Plus the locale files (`en.json`, `fr.json`, …), the i18n setup, and a lockfile so the next run only touches what changed. You review it all in `git diff`.

## Why a skill, not just a prompt

Asking an agent to "add i18n" works once, for the files it happens to open. These skills drive the open-source [Babelize CLI](https://www.npmjs.com/package/babelize), so the boring parts are exact and the agent focuses on judgment:

```mermaid
flowchart LR
    A["You ask your agent"] --> B["Skill"]
    B --> C["Babelize CLI<br/>scan · wrap · wire i18n"]
    C --> D["Agent translates<br/>what's left"]
    D --> E["babelize check<br/>keys · placeholders · plurals"]
    E --> F["Agent reviews<br/>git diff"]
```

| Prompt alone | With Babelize skills |
|---|---|
| Covers the files the agent opened | **Every file**, with stable keys reused next run |
| Re-translates everything each time | **Incremental**: a lockfile means only new or changed strings |
| Can overwrite human-fixed translations | **Existing translations are kept** |
| Placeholders and plurals break silently | **Validated**: `{name}`, ICU plurals and key parity checked on every run |
| Translates prompts, IDs, font names | **Agent is told what to revert**: LLM prompts, compared values, brand names, metadata |

## Try it

```text
"Translate this app into French and German"
"Show me what localizing this app would look like, offline"
```

The first gives you a working translated app. The second is a pseudo-localization pass: every wrapped string and the i18n wiring in `git diff`, with fake text and nothing leaving your machine.

<details>
<summary><b>Want faster or larger runs?</b></summary>

<br>

By default your agent writes the translations. For big apps you can hand translation to your own LLM key or to Babelize's free hosted tier:

```bash
export ANTHROPIC_API_KEY=...   # or OPENAI_API_KEY, GEMINI_API_KEY, GROQ_API_KEY, OPENROUTER_API_KEY
export BABELIZE_API_KEY=...    # hosted tier, key from app.babelize.co/api-keys
```

</details>

<details>
<summary><b>Privacy and network</b></summary>

<br>

The skills are plain instructions; the work is done by the open-source [Babelize CLI](https://www.npmjs.com/package/babelize), which your agent runs with `npx`.

- **Your strings:** by default your agent translates them itself, so they go nowhere new. They are sent elsewhere only if you choose to: to your own LLM provider when you set a key (Anthropic, OpenAI, Gemini, Groq, OpenRouter), or to Babelize when you use the hosted tier with a `BABELIZE_API_KEY`. Code never leaves your machine.
- **Offline:** `babelize check` and pseudo-localization never use the network.
- **Telemetry:** the CLI sends anonymous usage events (command, framework, counts, result), never code, strings, file names or keys. Turn it off with `npx babelize telemetry disable`, `BABELIZE_TELEMETRY=0` or `DO_NOT_TRACK=1`. Details: [docs.babelize.co/cli/telemetry](https://docs.babelize.co/cli/telemetry).
- **`auto-translate-on-push`** connects your repository to the Babelize GitHub App, which needs a Babelize account.

</details>

<details>
<summary><b>Requirements and safety</b></summary>

<br>

- Node 18+ and a git repository.
- Skills that change files want a clean working tree, so your own uncommitted work never gets mixed into the result.
- `find-hardcoded-strings` is read-only and only needs Node.

</details>

## Links

- 🌐 [babelize.co](https://babelize.co) · 📖 [Docs](https://docs.babelize.co)
- 🧰 CLI: `npx babelize --help` · [npm](https://www.npmjs.com/package/babelize)
- 🔌 MCP server for agents: [`@babelize/mcp`](https://www.npmjs.com/package/@babelize/mcp)
- 🧩 Localization UI components: [Babelize Elements](https://github.com/babelize/babelize-elements)
- 💬 Ideas or bugs: [open an issue](https://github.com/babelize/skills/issues)

<div align="center">

If these skills saved you time, a ⭐ helps other developers find them.

<sub>MIT © Babelize</sub>

</div>
