# AI coding for heliophysicists: participant kit

> **Not open yet.** This is the full kit for the workshop day. You will use it after a short class at the workshop. To register or do the optional research step, use the [main version](https://github.com/SwRI-IDEA-Lab/ai-coding-participant) instead.

This is the kit for a one-day, hands-on workshop on writing **and verifying** scientific code with AI assistants. You bring a coding project from your own work, your own computer, and your own AI assistant.

The kit is a set of plain text files. They tell your assistant what to read, what to ask you, and when to stop and wait for your decision. You make the decisions and check the results.

## Start here

1. **Set up:** follow [SETUP.md](SETUP.md) to prepare your assistant and make your own copy of this repository, about 30 minutes if you are starting from nothing.
2. **Register your project:** follow [registration/README.md](registration/README.md), about 30 minutes. Your assistant interviews you and writes the one-page brief that you submit, `registration/my-brief.md`.
3. **Optional, look for ideas elsewhere:** before the workshop, follow [other-fields/CONTEXT.md](other-fields/CONTEXT.md), about 45 minutes. Your assistant searches other sciences for solutions to problems shaped like yours.

You can also attend without a project and follow the talks. In that case you don't need this kit.

## What's in the kit

| Folder | When you use it | What you get |
|---|---|---|
| [registration/](registration/) | Before the workshop | A one-page brief of your project |
| [other-fields/](other-fields/) | Before the workshop, if you want to | At most three ideas from other sciences |
| [work-loop/](work-loop/) | During the workshop | Checked, documented steps of your project |
| [state/](state/) | During the workshop and after | A record of where your project stands |
| [lightning-talk/](lightning-talk/) | The days before, if you signed up for a talk | One slide and notes for a 2-minute talk |
| [proposal-synergy/](proposal-synergy/) | In the afternoon, if you join a team | A one-page outline of a joint project |

Your own work, including any existing code you bring, goes in a folder named `project/`.

## How it works

Each folder has a `CONTEXT.md`, which is written for your assistant. To start an activity, open your copy of this repository in your assistant, begin a new session, and paste:

> Read `<folder>/CONTEXT.md` and follow it.

Replace `<folder>` with the folder's name. The files are readable by people too, so look inside before you run one.

The files make the steps explicit, but they don't make the AI reliable. Assistants can skip instructions, and they can be wrong while sounding certain. Check what matters yourself.

## Keep private things private

What you type or open in your assistant goes to the company that provides it. Leave out credentials, proprietary or export-controlled material, and anything you aren't ready to share.

## Organizers and credits

The workshop is organized by Andrés Muñoz-Jaramillo (Southwest Research Institute) and Lisa Knowles (Johns Hopkins Applied Physics Laboratory).

See [CREDITS.md](CREDITS.md) for the work this kit builds on.

## License

The kit is under the [MIT license](LICENSE), except for the [icebreaker](proposal-synergy/01-icebreaker.md), which is under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). These licenses cover the kit, not the work you add in `project/`. Choose your own license for that before you share it.
