# Set up your computer and assistant

Do this before you write your project brief. It takes about 30 minutes if you are starting from nothing, and less if you already use one of these tools.

**You are done when** your assistant passes the test in step 4.

Tool details were checked on 21 December 2026 and change often. If something here doesn't match what you see, follow the tool's own page.

## 1. Install an editor and Git

We strongly recommend an editor, so you can see and check every file your assistant changes.

- **Editor:** [VS Code](https://code.visualstudio.com/), Cursor, or PyCharm. If you have no preference, use VS Code.
- **Git:** install it from [git-scm.com](https://git-scm.com/downloads).
- **GitHub account:** create one at [github.com](https://github.com/) if you want to join the speed dating or use an online assistant.

You also need whatever your own project uses, such as Python and its packages.

## 2. Set up one assistant

Choose one. A paid plan is strongly recommended, because a free plan will likely run out of usage during the workshop.

| Assistant | How to use it in VS Code | Plan |
|---|---|---|
| Claude Code | Install the [Claude Code extension](https://code.claude.com/docs/en/vs-code), then sign in | Paid Claude plan, or pay per use |
| Codex | Install the [Codex extension](https://learn.chatgpt.com/docs/codex/ide), then sign in | All ChatGPT plans, including free. Codex online needs Plus or higher |
| Antigravity | Install the [Antigravity app or editor extension](https://antigravity.google/docs/getting-started), then sign in with Google | Works with a personal Google account |
| Copilot online session | Nothing to install. Use the Agents tab of [your copy on GitHub](https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/kick-off-a-task) | Paid Copilot plan |

Some assistants change files without asking first. While you are learning, choose the mode that asks for your approval.

## 3. Get a copy of this repository

**On your computer (recommended).** In VS Code, open the Command Palette (`Ctrl+Shift+P`, or `Cmd+Shift+P` on a Mac), run **Git: Clone**, and paste:

```
https://github.com/SwRI-IDEA-Lab/ai-coding-participant.git
```

Choose where to save it, then open the folder. In a terminal, `git clone` with the same address does the same thing. Without Git, use **Code > Download ZIP** on the GitHub page.

**For an online assistant.** You need your own copy on GitHub. Use [Import repository](https://docs.github.com/en/migrations/importing-source-code/using-github-importer/importing-a-repository-with-github-importer) with the address above and set the new copy to **private**. A fork of a public repository is always public.

## 4. Test it

Open the repository's folder in your assistant, start a new session, and paste:

> Don't change any files. List the folders in this repository. Then read `registration/CONTEXT.md` and tell me, in one sentence, which file it asks you to write.

It passes if it lists `lightning-talk`, `registration`, and `speed-dating`, and names `registration/my-brief.md`. If it can't see the files, check that you opened the repository's folder and not a single file.

If you have never used this assistant for coding, spend an hour on something small from your own work before the workshop. You will learn how quickly you reach your plan's limits, and the brief asks about that.

## 5. Write your brief

Continue with [registration/README.md](registration/README.md).

**If you use an online assistant,** copy the finished brief from the chat and save it on your computer before you close the session. Git ignores `my-brief.md` to protect your privacy, so it won't appear in your GitHub copy.
