# claude-council

A Claude Code plugin that adds `/council`. Claude sends your question to **ChatGPT** (through the OpenAI Codex CLI) and **Gemini** (through the Gemini CLI), then shows you what each one said, where they agree and differ, and its own recommendation.

Everyone uses their own accounts. Nothing is shared and no keys live in this repo. The two models only advise: Claude still asks **you** before anything that needs approval.

## Install

In Claude Code:

```
/plugin marketplace add <your-github-username>/claude-council
/plugin install council@claude-council
```

## One-time setup

You need Node.js 18 or newer.

**ChatGPT**
```
npm install -g @openai/codex
codex login
```
Sign in with your ChatGPT account (a paid plan gives the best models and limits), or use an OpenAI API key.

**Gemini**
```
npm install -g @google/gemini-cli
```
1. Create a free API key at https://aistudio.google.com: click **Get API key**.
2. Save the key in the `GEMINI_API_KEY` environment variable:
   - Windows: `setx GEMINI_API_KEY "your-key"`
   - macOS or Linux: add `export GEMINI_API_KEY=your-key` to `~/.zshrc` or `~/.bashrc`.
3. Open a new terminal.

Google-account login in the Gemini CLI no longer works for personal accounts, so use an API key. A Gemini app subscription doesn't cover the API: free keys get Flash models only.

If you only set up one of the two, `/council` still works with that one.

## Use

```
/council should this page use server components or client components?
```

You can also ask in plain words: "ask GPT and Gemini too", or "get a second opinion before you change this".

## Notes

- Codex runs in a read-only sandbox, so it can read your project but can't change files.
- Questions are sent to OpenAI and Google under your accounts. Claude is told never to include keys, passwords or personal data in them.
