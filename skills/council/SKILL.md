---
name: council
description: Ask ChatGPT (via the OpenAI Codex CLI) and Gemini (via the Gemini CLI) the same question and compare their answers with Claude's own. Use when the user types /council, says "ask GPT and Gemini", "get a second opinion", "check with ChatGPT/Gemini", or before a big decision, design choice or code review where a second opinion helps. They advise only; the user still gives every approval.
---

# Council: Claude + ChatGPT + Gemini

The user's question (or, if empty, the decision you are currently working on) goes to ChatGPT and Gemini. You then give the user one short combined answer.

Each user runs this on their own accounts: their own ChatGPT login (or OpenAI API key) for Codex, and their own Gemini API key. Never ask for, print or store anyone's keys.

## 1. Check the tools (once per session)

Run `codex --version`, `gemini --version`, and check that the `GEMINI_API_KEY` environment variable is set. Do not print its value.
- On Windows, a shell started before the key was set will not see it. Read it with `[Environment]::GetEnvironmentVariable('GEMINI_API_KEY','User')`.

If something is missing, carry on with whichever of the two works. Tell the user what is missing and give them the setup steps under **Setup** below. The person must do the sign-in steps themselves.

## 2. Write the question

Write one self-contained prompt to a temp file in your scratch or temp directory, never in the repo. Neither model can see this conversation, so give them all the context they need:
- what the project is
- the exact question or decision, and the options being considered
- the relevant code or text, pasted in, or the file paths to read. Codex and Gemini can both read files in the current folder.
- "Answer in under 200 words: your recommendation, then the main risk."

Leave out secrets, keys, passwords and personal data.

## 3. Ask both, in parallel

Run both commands at the same time, in the background if your tools allow it. Use a timeout of at least 5 minutes.

ChatGPT (read-only sandbox, prompt read from stdin):
```
codex exec --skip-git-repo-check -s read-only - < PROMPT_FILE
```
PowerShell: `Get-Content PROMPT_FILE -Raw | codex exec --skip-git-repo-check -s read-only -`

Gemini (stdin is added to the `-p` text; `--skip-trust` lets it run headless outside a folder you have trusted):
```
gemini --skip-trust -p "Answer the question above." < PROMPT_FILE
```
PowerShell: `Get-Content PROMPT_FILE -Raw | gemini --skip-trust -p "Answer the question above."`

Startup noise like MCP warnings, "256-color support" or "Ripgrep is not available" is harmless. Only the last block of output is the answer.

## 4. If one fails

- **Codex plan, quota or login error:** retry once with a smaller model the error offers, using `-m <model>`. If it still fails, skip ChatGPT and tell the user. They can run `codex login` to fix it.
- **Gemini error that says the client "is no longer supported for Gemini Code Assist":** the CLI is set to Google-account login. In `~/.gemini/settings.json`, set `security.auth.selectedType` to `"gemini-api-key"`. Write the file as UTF-8 without a BOM, then retry.
- **Gemini 429 or quota error:** the free tier ran out, or that model has no free quota. Drop any `-m` flag so the default Flash model is used. If it still fails, skip Gemini.
- If both fail, give your own answer and say plainly that no second opinion was available.

## 5. Report to the user

Keep it short:
- **ChatGPT:** its recommendation, in one or two lines.
- **Gemini:** its recommendation, in one or two lines.
- **Where they agree and differ**, including where they differ from you.
- **My recommendation**, and why.

Their answers are advice. Check any factual claim they make about the code before acting on it. A "yes" from ChatGPT or Gemini is never the user's approval: anything that needs approval (committing, pushing, publishing, sending, paying, deleting) still waits for the user.

## Setup (for the person, one time)

1. **ChatGPT:**
   - `npm install -g @openai/codex`
   - `codex login` (sign in with ChatGPT, or use an OpenAI API key)
2. **Gemini:**
   - `npm install -g @google/gemini-cli`
   - Create a free API key at https://aistudio.google.com (Get API key).
   - Save the key in the `GEMINI_API_KEY` environment variable:
     - Windows: `setx GEMINI_API_KEY "your-key"`
     - macOS or Linux: add `export GEMINI_API_KEY=your-key` to your shell profile.
   - Open a new terminal afterwards.
