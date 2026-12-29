# Set up your computer and assistant

Do this before you write your project brief. It takes about 30 minutes if you are starting from nothing, and less if you already use one of these tools.

**You are done when** your assistant passes the test in step 4.

Tool details were checked on 21 December 2026 and change often. If something here doesn't match what you see, follow the tool's own page.

## 1. Install an editor and Git

We strongly recommend an editor, so you can see and check every file your assistant changes.

- **Editor:** [VS Code](https://code.visualstudio.com/), Cursor, or PyCharm. If you have no preference, use VS Code.
- **Git:** install it from [git-scm.com](https://git-scm.com/downloads).
- **GitHub account:** create a free one at [github.com](https://github.com/). You need it to make your own copy of this repository.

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

## 3. Make your own copy of this repository

1. Sign in to GitHub and open [this repository](https://github.com/SwRI-IDEA-Lab/ai-coding-participant).
2. Click **Use this template**, then **Create a new repository**.
3. Choose your own account as the owner, give the copy a name, and set it to **private**.
4. Leave **Include all branches** off, and click **Create repository from template**.

The copy is yours: you can save your work to it, and nothing you do there changes the original.

**Using an online assistant?** Point it at your copy, and go to step 4.

**Working on your computer (recommended)?** Download your copy. In VS Code, open the Command Palette (`Ctrl+Shift+P`, or `Cmd+Shift+P` on a Mac), run **Git: Clone**, and choose your copy from the list. Sign in to GitHub if VS Code asks. Choose where to save it, then open the folder.

**Where your work goes:** everything for your project goes in a folder named `project/` inside your copy. If you are extending existing code, copy the relevant part there. You don't need to do this to write your brief.

**At the workshop,** make a fresh copy the same way when the organizers tell you that the full kit is ready. Your first copy won't update itself. Bring your `my-brief.md` over to its `registration/` folder. If you did the optional step in `other-fields/`, bring `ideas-from-other-fields.md` over to its `project/` folder too, and create that folder if it isn't there.

**If you join the proposal synergy session,** make the copy you use at the workshop public before the afternoon break, so your team's assistant can read your outline and reports. On GitHub, open your copy's **Settings**, go to **Danger Zone** under **General**, and choose **Change visibility**. Everything in it becomes public, including earlier versions of your files, so never save anything confidential there. If you aren't allowed to publish your code, keep it private and invite your team's operator instead, under **Settings > Collaborators**.

## 4. Test it

Open the repository's folder in your assistant, start a new session, and paste:

> Don't change any files. List the folders in this repository. Then read `registration/CONTEXT.md` and tell me, in one sentence, which file it asks you to write.

It passes if it lists `other-fields` and `registration`, and names `registration/my-brief.md`. If it can't see the files, check that you opened the repository's folder and not a single file.

If you have never used this assistant for coding, spend an hour on something small from your own work before the workshop, in a separate folder. This kit's instructions tell the assistant not to start coding here yet. You will learn how quickly you reach your plan's limits, and the brief asks about that.

## 5. Write your brief

Continue with [registration/README.md](registration/README.md).

**If you use an online assistant,** copy the finished brief from the chat and save it on your computer before you close the session. Git ignores `my-brief.md` to protect your privacy, so it won't appear in your GitHub copy.
