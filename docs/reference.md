# Donut reference

Everything the [README](../README.md) leaves out: the terminal, setup, planning and working, ticket format, output, releases and contributing.

## Interactive terminal

Run `donut` in your project. The terminal supports multiline editing, paste, mouse-operated searchable menus, rendered Markdown/code, streaming responses, thinking indicators, approval dialogs and clipboard copy (`/copy`, subject to terminal support). Enter sends. Shift+Enter, Alt+Enter or Ctrl+J insert a newline (Ctrl+Enter also sends in terminals that can tell it apart from Enter, such as kitty, WezTerm, Ghostty and Windows Terminal; most others cannot, which is why Enter is the send key). Ctrl+C cancels the running turn and Ctrl+Q exits. F2 opens models; F3 switches modes.

Type `/` and a command list appears inline above the prompt, the way Claude Code does it. Keep typing to filter, Up and Down move the highlight, Enter runs the highlighted command, Tab completes it so you can add arguments, and Escape closes the list. Typing a space closes it too, so `/work next 3` followed by Enter sends the whole line. Pickers such as `/model` and `/work`, and tool permission prompts, use the same inline list instead of opening a separate window.

- **Modes and roles.** Donut has five roles, each with its own model, and a mode for each:

  | Pick the model | Enter the mode | What the mode does |
  |---|---|---|
  | `/planner` | `/plan` | Messages go to the planner. It answers questions and lookups itself, does small housekeeping you ask of it, and researches and writes tickets for work that changes the project. |
  | `/worker` | `/work` | Runs tickets: `/work next 1`, `/work next all`, `/work next 3 checkpoint` (a git commit after each ticket), `/work next all parallel 3` (up to three tickets at once). An approved run raises a pull request; add `no-pr` to skip it. |
  | `/reviewer` | `/review` | Messages go to the reviewer, which reads the project and never edits it. The reviewer also checks each finished ticket during `/work`. |
  | `/soloist` | `/solo` | Messages go to the soloist exactly as typed, like Claude Code: no planner, tickets, review or recovery. |
  | `/orchestrator` | `/orchestrate` | A hands-on planner, in the spirit of Claude's ultracode. The orchestrator researches the request and writes tickets, scoped by `/handholding`, in a ticket folder of its own (the session's name plus `-orchestrate`, so `/work` never runs them). It ends its reply with `DONUT-WORKERS: N`, and Donut at once runs the tickets with the worker model, N at a time (at most 8; as many as there are tickets when it gives no number), with review and recovery as in `/work` but no pull request. The worker output streams in view, as in `/work`. Donut then tells the orchestrator how each ticket ended, and it checks the work and sends fix-up or next tickets the same way, until it answers without new tickets (at most 12 rounds per message). Ctrl+C stops it. The orchestrator follows the planner's model until `/orchestrator` picks one. |

  The picker commands list every model each configured account offers, and change only their own role. Entering a mode asks for its model only when none is set. The planner and worker come from setup, and the reviewer defaults to the same model as the planner. Donut opens in solo mode; `/plan` switches to planning. The soloist has no default, so the first solo message (or the first `/solo`) asks, and `donut -m ALIAS` makes ALIAS the soloist too. `/reviewer` also offers "Same as planner" and Off; a chosen reviewer stays put when the planner changes. `/model` picks the model for the current mode. Every choice, alias and model, is saved and comes back next time, and `donut --plan` and `donut --work` use the saved planner, worker and reviewer. Review and solo keep conversations of their own, apart from the planner's, even on the same model; review mode runs read-only (Claude plan mode, Codex read-only sandbox, Qwen plan mode). F3 cycles plan, work, review and solo.
- `/usage` shows each connection's available usage. Codex account rate limits are queried from its app server. Claude exposes session tokens and reported cost here; subscription quotas require native Claude `/usage`. Unavailable figures are identified explicitly.
- `/mcp` with Claude lists the session's MCP servers and also asks `claude mcp list` (same login) for every server the login is set up with, claude.ai connectors included. A running Claude session never picks up a server connected after it started, so when one is connected but missing, Donut reopens that session on the same conversation (the provider resumes it, nothing is lost) and shows the new list; mid-turn it lists them and waits for you to run `/mcp` again.
- `/plugin`, `/mcp`, and `/context` inspect selected-provider capabilities. Claude plugin slash commands are discovered from the native engine and can be invoked directly. Codex uses its native plugin inventory and MCP status interfaces.
- Installed plugin and skill commands appear in the `/` menu from the start, before any session is open: Claude Code plugins enabled in the login's `settings.json` (and the project's `.claude/settings.json`), plus `skills/` and `commands/` in the login and project folders, and Codex plugins in `$CODEX_HOME/plugins` and skills in `$CODEX_HOME/skills`. Type them the same way for every provider; Donut sends `/name` to Claude Code and rewrites it to `$plugin:name` for Codex.
- **Ponytail.** Donut ships with [Ponytail](https://github.com/DietrichGebert/ponytail). When Donut starts, it installs Ponytail in the background for each Claude Code and Codex login that does not have it, with the provider's own plugin commands. It never installs it again, or switches it on, where you have turned it off. Ponytail then runs at its own default level (`full`) and stays out of sight: its commands are not in the `/` menu and its band is hidden. Codex runs Ponytail's hooks only after you trust them once (`/native`, then `/hooks`); until then only its skills work. **`/ponytail-options`** opens one menu with the level (Lite, Full, Ultra, Off, with the live one marked), Ponytail's `/ponytail-review`, `/ponytail-audit`, `/ponytail-debt`, `/ponytail-gain` and `/ponytail-help`, and a switch for the band. Typed in full, Ponytail's commands still work as they do in Claude Code or Codex. The band, when shown, is Donut's own line under the role line in place of Claude Code's UI module: level, cost (Claude only), turns, agent time, tokens and the last test run, for the current mode's conversation. After each turn Donut writes the same task row to Ponytail's ledger, `~/.config/ponytail/band/<project>.csv` (`$XDG_CONFIG_HOME` respected), so Donut's tasks show on Ponytail's board the next time the board is built. Reuse and open-caller counts come from Claude Code's edit hooks and are left empty. `/ponytail band import` stays in Claude Code (`/native`). `/clear` and `/new` start a new task row, as `/clear` does in Claude Code.
- `/native` suspends Donut and opens the selected provider's original interactive client, preserving its account/model selection. Use it for native plugin installation, provider-only built-ins, and interactions that Donut cannot yet render. Exit the client to return to Donut.
- `/permissions` picks how much the agent may do without asking, and `/auto` turns auto mode on or off. Shift+Tab cycles Ask, Accept edits and Auto, as in Claude Code. The choice is saved and applied to every provider through its own mechanism:

  | Mode | Claude | Codex | Qwen |
  |---|---|---|---|
  | Ask | `default` permission mode | `untrusted` approvals, workspace-write sandbox | `default` (behaves as Accept edits, since Qwen cannot show prompts inside Donut) |
  | Accept edits | `acceptEdits` | `on-request` approvals, workspace-write sandbox | `auto-edit` |
  | Auto | `auto`, a classifier approves or blocks each call | `auto_review` reviewer subagent; `--approve-for-me` for workers | `auto`, an LLM classifier |
  | Full access | `bypassPermissions` | `never` approvals, no sandbox | `yolo` |

  A live Claude session switches mode immediately when idle; Codex applies the new policy from the next turn; Qwen starts each turn with it. `/work` passes the mode to its workers. Unattended workers cannot answer prompts, so Ask runs them as Accept edits.
- Permission prompts appear inline above the prompt with the command or file diff. Press 1 to allow once, 2 to allow that kind of action for the rest of the session, 3 or Escape to deny.
- Messages sent while a turn is running are queued and sent when it finishes, like Claude Code. Commands that only show something (`/usage`, `/help`, `/copy`, `/context`, `/mcp`, `/plugin`, `/verbosity`, `/ponytail band`) run at once instead; mid-turn, `/usage` shows the latest figures, which refresh when the turn ends. Ctrl+C cancels the turn and puts queued messages back in the prompt. Free-form messages always go to the planner, including right after `/work`.
- `/resume` lists this project's earlier sessions, newest first, each once: with the modes it used, its latest model, when it was last used and its turns in total. Each mode (plan, solo, review) keeps a conversation of its own inside a session, and all of them come back together: the latest one opens at once, and each other mode continues its own conversation, with the model it had, the first time you use that mode. Nothing is duplicated when you switch modes or leave and come back, and `donut -s SESSION` continues a session's conversations in the same way. `/clear` starts fresh conversations. Choosing an entry switches to its latest mode and sets that role's model to the one it used (and saves that choice), reopens the provider's own session (Claude `--resume`, Codex `thread/resume`, Qwen `--resume`) so the model has the full history, and shows the last few messages as a recap. Plan, review and solo conversations are saved after each turn in `$XDG_STATE_HOME/donut/conversations.json` (default `~/.local/state/donut`), readable only by you, since they hold project content; `/clear` starts a new one.
- **Sessions.** Each Donut window works from its own tickets folder, `.donut/<session>/{to_do,in_progress,on_hold,blocked,done}/`, named after the time it opened (`.donut/20261109-1712/`) and made the first time it plans or works. The welcome screen and the status line show it. `/session` lists this project's sessions with their ticket counts and switches the window to one, `/session new` starts an empty one, and `/session NAME` switches to or creates that name. Projects from before sessions keep their tickets in `swim_lanes/`, which `/session` also offers. Each saved conversation records its session, so `/resume` switches back to the right tickets. `.donut/skills/` holds the worker skill and is never a session. `/rename NAME` names the session, and its tickets folder moves to `.donut/NAME/`, with spaces and other unsafe characters turned into dashes (`fix login bug` becomes `.donut/fix-login-bug/`); a name already taken gets `-2`. With Claude, Claude Code's own `/rename` runs (it can also make a name up) and the folder follows the name it reports. A session that has no name yet gets one from its first message: the message titles the tab at once, and the cheapest Claude or Codex model (never a local one) then writes a short name with dashes, such as `fix-login-redirect-loop`, in the background. That name titles the tab and lists the conversation in `/resume`; the tickets folder keeps its name until you `/rename`. With no Claude or Codex account the message stays the title. The session name titles the terminal window and tab (`fix-login-bug · my-project · Donut`), so windows are easy to tell apart in the tab bar and the window switcher, and shows in the status line; the terminal's own title comes back when Donut exits.
- `/project` lists the other projects Donut has opened or held conversations in, newest first, and opens the one you pick in a new terminal window, running Donut there. `/project PATH` opens any folder. The window is a new tmux window inside tmux; otherwise Terminal (or iTerm, when Donut runs in iTerm) on macOS, Windows Terminal or a new console on Windows, and `$TERMINAL` or the first of `x-terminal-emulator`, `gnome-terminal`, `konsole`, `kitty`, `alacritty`, `wezterm` and `xterm` on Linux. When none is found, Donut prints the command to run instead.
- **A one-sentence context recap under each reply.** Donut asks the model to end each chat reply (plan, review, solo) with a `DONUT-RECAP:` line that sums up the whole conversation so far. Donut takes that line out of the reply and shows it under the answer, dim and labelled `⟲ context recap`. `/copy`, the saved conversation and the history given to other models get the reply only. Slash commands are sent unchanged.
- **One conversation across modes and models.** Everything said in a Donut window is shared: plan, review and solo, whatever model answered. Before a model's next message, Donut gives it what happened elsewhere since its last turn (each exchange labelled with its mode and model, and the tools used), and a model joining for the first time gets everything so far; its own turns are never repeated, since its provider keeps those. Switching a role's model on the same login keeps the live session (Claude switches models in place, Codex from the next turn of the same thread), so nothing needs handing over; another provider or login gets the history this way and the old session is closed. The newest 100,000 characters are kept if it runs longer. A conversation reopened with `/resume` adds its saved recap. `/clear` and `/new` start over.
- **`/effort [LEVEL]`** sets how hard the current mode's model thinks, in its provider's own terms. For Claude it is **effort**, offering only the levels the selected model takes (Claude Code's own model list: `low`, `medium`, `high`, `xhigh`, `max`, with the SDK's descriptions), and it changes the live session at once. For Codex it is **reasoning effort**, with that model's own levels and descriptions from Codex, from the next turn. For a local Ollama model it is **thinking**, with the levels Ollama lists for that model (`off` and `on` for most thinking models, `low`, `medium` and `high` for some), from the next turn. Qwen Code has no flag for it, so Donut gives each run a Qwen Code system settings file (`QWEN_CODE_SYSTEM_SETTINGS_PATH`) that sends the level as `reasoning_effort`, keeping your own system settings and copying a model you pinned in `~/.qwen/settings.json` with the level added. A model without a thinking capability, an OpenAI-compatible endpoint, or a model in another provider's harness (`/harness`) has no setting Donut can change, and `/effort` says so. The choice is saved per role, shown after the model in the status line (`planner opus · max`), and passed to `/work` workers (`--effort` for Claude, `model_reasoning_effort` for Codex, the settings file for Ollama). A Claude or Codex worker with no effort chosen (in `/effort` or as `"effort"` in its alias) runs at `low`; the planner, reviewer and soloist keep the provider's default.
- **Spend.** The input box shows one figure for everything the window ran: every conversation, auto's rating, and each worker, review and planner call of a `/work` run. A `~` in front means it includes an estimate for the turn in progress. `/usage` lists what it is made of, by model and by how the work is paid for (`plan`, `api`, `bedrock`, `vertex`, `local`). Each provider is counted from the most exact source it gives:
  - **Claude:** Claude Code reports each turn's cost at the list price of the platform it ran on (Anthropic's API, Amazon Bedrock or Google Vertex), cache prices included. Donut uses that figure.
  - **Codex and OpenAI-compatible endpoints** report tokens. Donut prices them from its table (`gpt-6-astra`, `gpt-6.1-sol`, `gpt-6.1-terra`) or from `"prices"` in the configuration, in dollars for a million tokens: `{"prices": {"model-name": {"input": 2, "cached_input": 0.1, "output": 10}}}`. A model with no price adds nothing and `/usage` says so; Donut does not guess one.
  - **Local models** cost nothing.
  - **Plans.** Work that a subscription covers (a Claude plan login, Codex signed in with ChatGPT) has no price for each token. It counts at the list price, so the figure shows what the work is worth. `{"spend": {"plans": "free"}}` counts it as zero, so the figure shows only what is billed.

  The figure starts at zero each time Donut opens. It is an estimate: prices change, and long-context and other special rates are not modelled for Codex.
- **Claude in Chrome.** Claude models have the browser tools of the [Claude in Chrome](https://claude.com/chrome) extension by default, so a model can open pages, read them and fill forms in your Chrome with no setup in Donut. **`/chrome off`** removes them and **`/chrome on`** gives them back; `/chrome` alone switches. The choice is saved for the profile (`"chrome": false` in its configuration), applies to new conversations (`/clear` starts one) and to `/work` from its next run, and the status line shows `chrome off` while it is off. It uses Claude Code's own `--chrome` switch, so it needs the extension installed in Chrome and signed in to the same Claude account as the alias. Review conversations stay read-only and never get the tools. Like connector and plugin tools, they cost only their names until a model uses one (see Tool search). Codex and local models have no such tools. A model with these tools acts in your real browser with your logins: the permission mode decides what it may do without asking.
- **Harness.** **`/harness claude`** or **`/harness codex`** runs the current mode's model in Claude Code or in Codex, whatever provider the model comes from; **`/harness auto`** goes back to the model's own (`/harness` alone shows a menu). The choice is saved per mode (`"harness": {"solo": "codex"}` in the configuration), applies from the next message, and hands the conversation so far to the new harness. It applies to `/work` too. Local Ollama models work in both harnesses as they are, because Ollama serves both the Anthropic Messages API and the OpenAI Responses API. An OpenAI-compatible endpoint works in Codex if it serves the Responses API. A model from the other vendor (a GPT model in Claude Code, a Claude model in Codex) needs a gateway that translates, such as LiteLLM or OpenRouter: set `"gateway_url"` on the alias, and `"gateway_key_env"` to the name of the variable that holds its key. Donut refuses the switch, and says why, when a needed gateway is missing. A Claude or ChatGPT subscription login stays with its own vendor's harness.
- **`/handholding [low|medium|high]`** sets how small and spelled-out the planner makes tickets, for the worker you have. **Low** allows bigger tickets (a feature or a few related behaviors, up to about 5 files and 200 lines) that give the goal, anchors and checks and leave the approach to a capable worker. **Medium** (the default) is the planner skill's own guidance: one behavior per ticket, about 2 files and 40 lines, with named files and numbered steps. **High** is for small or weak worker models: one tiny change per ticket (ideally one file, about 20 lines), quoting the exact lines to find and the exact code to put there, with nothing left to infer. `/handholding` alone opens a picker. The level is saved for the profile (`"handholding"` in its configuration), added to every planning prompt from `/plan` and `donut --plan`, and shown in the status line when it is not Medium. Tickets already written are not changed.
- **`/verbosity`** chooses how much of the models' work you see, for every role: planner, reviewer, soloist and the workers `/work` runs. It changes only the display, never what a model does or thinks, and it is saved. **Quiet** shows only each turn's final message, and hides the workers' messages during `/work`. **Normal** (the default) shows what the model says while it works above the prompt, and keeps only its final message in the transcript, so a long turn does not bury its answer. **Verbose** keeps every message and adds a line for every tool call (`⏺ Bash  git status`) and one for each result (its line count, or the error in coral). **Full** adds the model's thinking and up to 20 lines of each tool's output. `/verbosity LEVEL` sets it directly, and the status line shows it when it is not Normal. Run logs always keep everything.
- The transcript stays at its end while a reply streams, however tall the reply area above the prompt grows. Scroll up with the mouse wheel to read back, and new output no longer pulls the view down until you scroll back to the end.
- **Selecting and copying.** Drag over any output to select it. It is copied as soon as you release the mouse, through the terminal (OSC 52) and this computer's own clipboard tool (`pbcopy`, `clip`, `wl-copy`, `xclip` or `xsel`), so it works in terminals without OSC 52 such as macOS Terminal. Ctrl+C with a selection, in the output or in the prompt, copies it instead of cancelling. Links in the output are underlined: click one to open it (Cmd- or Ctrl-click also works through the terminal's own hyperlink support).
- **`!` shell commands.** `!git status` runs the command in the project, shows its output and exit code, and gives the commands and the end of their output to the model with your next message. The prompt's border turns teal while it starts with `!`. Ctrl+C stops a running command.
- **Background shells and agents.** When a model leaves a shell (or a subagent) running in the background, the status line shows `⏳ 1 shell running` until it ends, between turns too, and a line marks each one that completes or fails. Waits Donut runs for Codex and Qwen count there as `waiting`.
- **Waiting in the background.** Claude Code wakes its own model when a background shell it left running finishes (a build, a CI watch, a deploy). Donut keeps listening between turns, so that turn shows up marked "woken by a background task", even when you have not typed anything. Codex and Qwen have no such wake-up, so Donut tells them they can end a reply with `DONUT-WAIT: <command that exits when the work is done>`, such as `gh run watch 123`. Donut runs it (asking first unless permissions are on Full access), shows "waiting" in the status line, and when it exits sends the model its exit code and output so it carries on. A wait gives up after six hours. Wake-ups that arrive during another turn run when it ends.
- `/clear` and `/new` start completely fresh: every open provider conversation is closed and the screen is cleared back to the welcome logo. Tickets, model choices and the mode are kept. `/copy` copies the last answer. `/exit` closes the terminal.

**Compatibility boundary:** this release supplies a shared terminal and provider sessions; it does not reproduce every upstream command, plugin manager, interaction type, or clipboard behavior. Unsupported Codex interaction requests are rejected visibly rather than auto-approved. Native-only features remain accessible through `/native`. Qwen/local turns use Qwen's native saved-session mechanism; API-compatible connections use Qwen as their agent engine. Legacy CLI modes below remain supported.

## Simple mode, complex mode and auto

Donut has two versions of its interface. The first time it opens, it asks which you want, with a line beside each:

- **Simple mode**: "I just want to use this like I would use Claude Code or Codex". One conversation. Donut starts in solo mode and stays there, the model is `auto`, and the `/` menu, status line and welcome leave out the planner, worker, reviewer and ticket commands. `/help` lists what is there.
- **Complex mode**: "I know what I'm doing. Show all complex features". Everything described above: planner, worker, reviewer and tickets, with a model you choose for each role.

The answer is saved, so Donut asks once. `/simple` and `/complex` switch at any time. Closing the question without choosing shows everything and asks again next time.

The choice changes only what Donut shows and which defaults it starts with. No model is told which version is in use or anything about who is asking: the same message produces the same prompts in both, and a test checks it.

**Auto** picks the soloist's model for each conversation from how difficult its first request is. Simple mode turns it on; in complex mode, choose `auto` at the end of the `/soloist` list (or `/soloist auto`).

- **Rating.** For the first message of a conversation, a classifier model rates the request from 1 to 10 against a written rubric, leaning to the higher score when unsure. It runs in a throwaway read-only session outside the conversation, sees only the first 4,000 characters of the request, and is told nothing else.
- **Choosing.** Auto keeps an ordered list of models, cheapest first, each with the highest score it handles. The conversation gets the first model whose limit covers the score, and the transcript and status line show it (`auto → sonnet · 4/10`).
- **Staying.** The model is fixed for the rest of the conversation. `/clear` starts a new conversation, which is rated afresh. A resumed conversation keeps the model it had.
- **`/harder`** moves the conversation one model up the list when an answer falls short. The conversation carries over, as with any model switch.
- **`/routing`** shows the list, the scores each model takes, the classifier, and what this conversation was rated.
- **When rating fails** (no answer, an error, a timeout), auto uses the middle model of the list. Ctrl+C while a request is being rated sends nothing.
- **Choosing a model yourself** with `/model` or `/soloist` turns auto off until you choose `auto` again.

By default the list is built from the models your configured Claude and Codex accounts offer. Donut orders them by name alone (`haiku`, `mini`, `nano` and the like are small; `opus`, `pro`, `max` and the like are large; higher version numbers are stronger) and spreads the scores evenly. That order is a guess, so check it with `/routing`. To state it exactly, or to include local and other models, write it in `~/.config/donut/config.json`:

```json
"routing": {
  "models": [
    {"alias": "claude", "model": "haiku", "up_to": 3},
    {"alias": "codex", "model": "gpt-6.1-mini", "up_to": 5},
    {"alias": "claude", "model": "sonnet", "up_to": 8},
    {"alias": "claude", "model": "opus", "up_to": 10}
  ],
  "classifier": {"alias": "claude", "model": "opus", "effort": "low"}
}
```

Each `alias` is one of your configured aliases, and an entry may also set `effort`. The last model always takes up to 10. Without `classifier`, the strongest model in the list rates requests, at low effort. A new model is one more line in the list.

Every decision is appended to `routing.jsonl` in Donut's state folder (`~/.local/state/donut/`): the score, the model chosen, its place in the list, whether the fallback was used, and each `/harder`. The request text is never written. Counting how often `/harder` follows a score shows whether the limits are set well.

## How the loop works

```mermaid
flowchart LR
    A[Your request] --> B[Planner: local or hosted]
    B --> C[To do: scoped tickets]
    C --> D[Worker: fresh context]
    D --> E{Checks pass?}
    E -->|Yes| F[Done + completion notes]
    E -->|Blocked| G[Record blocker]
    F --> C
    G --> H[Continue independent tickets]
    H --> C
    classDef orange fill:#FFA818,color:#124D63,stroke:#124D63
    classDef teal fill:#17B8BE,color:#124D63,stroke:#124D63
    classDef coral fill:#FF5E4E,color:#124D63,stroke:#124D63
    class A,B orange
    class C,D,E,F teal
    class G,H coral
```

> **You stay in control.** Model aliases and credentials stay outside the repo. Existing project instructions are preserved. A failed or blocked task is reported; subjective acceptance checks stay yours to verify.

## Setup

`donut setup` uses numbered choices and three steps: choose a planner, add worker models, and choose a default worker. Existing aliases are shown and preserved; local models can be selected together by number. It walks through:

1. Choosing a local or hosted planning/orchestration provider. Select `ollama` for a local model with no cloud login, or a hosted provider. Claude/Codex can open their own login flow or reuse an existing login. Grok/compatible endpoints use a named environment variable containing an API key; Donut never asks you to paste that key into its configuration.
2. Naming aliases. Each alias selects its engine, model, and optional compatible endpoint. A hosted model can be the worker too.
3. Discovering registered Ollama models and model files under `~/Models`, `~/Downloads`, `~/.cache/huggingface/hub`, `~/.lmstudio/models`, and `~/.ollama/models`. `--scan PATH` instead scans a directory you choose. It inspects filenames, not personal document contents.
4. Optionally importing a discovered GGUF into Ollama. Safetensors directories are reported; serve these with a compatible runtime before configuring an endpoint. A raw weight file is not necessarily a runnable coding model.
5. Installing project instructions and selecting the default worker.

Setup asks whether each cloud alias may execute tools without approval. Local aliases retain the original Qwen worker's unattended mode. Only run unattended agents in projects you trust. Without automatic approval, a provider may refuse commands it cannot approve non-interactively; Donut reports the failure instead of claiming completion.

```sh
donut models
donut discover --scan /path/to/models
donut setup -p ../another-project
```

Configuration is user-local: `$XDG_CONFIG_HOME/donut/config.json` (default `~/.config/donut/config.json`, mode 0600). It contains aliases and **environment variable names**, never API key values. Provider CLIs own their own OAuth credentials. Claude setup explicitly selects its login/configuration folder (for example `~/.claude` or `~/.claude-personal`); that folder is used for both login and execution. Setup also offers simple shell aliases from `.zshrc`, `.bashrc`, and `.bash_profile`, including `claude-personal` defined with `CLAUDE_CONFIG_DIR`. Selecting one imports its login folder without executing shell startup code. Existing Donut aliases take precedence. Shell functions, aliases with extra flags or commands, and dynamically constructed paths are not imported; use the provider/login-folder choices for those. Naming a new Donut alias alone does not select an account. Subscription login and API billing are different; Grok uses API authentication here, not a browser-chat subscription.

## Profiles

A profile keeps one set of accounts apart from another, for example a company account and a personal subscription. `donut` uses the default profile. `donut --profile personal` (or `DONUT_PROFILE=personal`) uses the profile named `personal`, and only that one: its window cannot select, list or route to another profile's aliases.

| | Default profile | Profile `NAME` |
| --- | --- | --- |
| Configuration | `~/.config/donut/config.json` | `~/.config/donut/profiles/NAME.json` |
| Conversations (`/resume`) and logs | `~/.local/state/donut/` | `~/.local/state/donut/profiles/NAME/` |
| Tickets in a project | `.donut/SESSION/` | `.donut/profiles/NAME/SESSION/` |

Create a profile with `donut --profile NAME setup`. The file has the same format as `config.json`. Rules for a named profile:

- Every Claude alias must set `claude_config_dir`. Skills, plugins, memory, MCP servers and history live in that folder, so two profiles with different folders do not share them. Donut refuses an alias without one, because it would use `~/.claude`.
- Donut removes the shell's provider variables before it starts a model: `ANTHROPIC_*` keys and URLs, `CLAUDE_CODE_USE_BEDROCK` / `_VERTEX` / `_FOUNDRY`, `CLAUDE_CONFIG_DIR`, `CODEX_HOME` and the `AWS_*` credential variables. To use Bedrock in a named profile, set those variables in the `env` block of `settings.json` in that profile's Claude login folder. The default profile keeps the shell's variables as they are.
- `/project` opens the new window in the same profile, and the status line shows the profile's name.

A project can list the profiles that may open it. Put this in `.donut/config.json` in the project and commit it:

```json
{ "profiles": ["default"] }
```

Donut then refuses to open the project with any other profile. A file that Donut cannot read refuses every profile.

Limits you must know:

- A profile separates configuration, not the operating system. Every model runs as your user and can read any file you can read, including the other profile's folders. The project list prevents a mistake; it does not stop a model that edits the file. For a hard boundary, use a different operating system user or machine.
- Skills and instructions committed in the project (`.claude/`, `CLAUDE.md`, `.donut/skills/`) load for every profile.
- Codex aliases use `~/.codex` in every profile. Ponytail's ledger (`~/.config/ponytail/band/`) is shared too; it holds the first words of each request.

## Plan and build

```sh
donut --plan                     # interactive session
donut -m qwen --plan "Add wall jumping"  # local orchestrator
donut -m qwen-faster --work next 3
donut -m qwen --work
donut -m cloud-worker --work next 1 --project ../another-project
```

Setup ends with **SETUP COMPLETE** and **Try running `donut`**. Run it to open the terminal, then choose `/plan`. The older `donut --plan` prompt remains available for compatibility. Donut installs the project skills and creates the session's `.donut/<session>/to_do/`, `in_progress/`, `on_hold/`, `blocked/`, and `done/`; the planner researches your requests and writes tickets into `to_do/`. The planner shows a thinking spinner and a few high-level activity updates, keeping raw reasoning, tool arguments and tool output in its logs. It finishes with a very brief overview and a list of ticket files actually created during that prompt. Existing tickets that are only edited or renumbered are not listed as new. After each successful prompt it prints **PLANNING COMPLETE** and **Try exiting the shell and running `donut --work next 1 --session NAME`**, then accepts another prompt. Enter `/exit` or `/quit`, or send EOF (Ctrl-D on macOS/Linux; Ctrl-Z then Enter on Windows), to leave.

Each planning prompt starts a new agent process with earlier requests and a reference to the previous output log for follow-ups; the project files and tickets preserve the plan. `donut --plan "a request"` runs one prompt and exits. A failed prompt reports **PLANNING FAILED** instead of completion.

`donut --work next 1` processes exactly one eligible ticket (or none when no ticket is eligible), then prints the run summary. Use `donut --work next 3` for up to three tickets or `donut --work next all` for all eligible tickets. Each ticket gets a fresh worker context. Bare `donut --work` still runs all eligible tickets, and the shorter `donut --work 3` form remains supported. The older `donut plan "request"` and `donut do next COUNT` forms remain compatible.

Add `--checkpoint` to commit the working tree after every ticket (`donut --work next all --checkpoint`). The project must be a git repository; each commit is `donut: done NNN_slug.md` or `donut: blocked NNN_slug.md`, so a bad ticket is one `git revert` away and a good run reads as a clean history. Without the flag nothing is committed, but each record in `results.json` still lists the files the ticket changed when the project is under git.

When a `/work` run ends with every ticket it worked Done and approved by the reviewer, Donut raises pull requests where they apply. The reviewer approves only work that is done and causes no regressions; it reads the callers and tests of what changed.

- **One per repository.** A project can be one git repository or a folder that holds several (found up to three folders down). Donut groups the files the tickets changed by repository and opens one pull request in each repository that changed. When there are several, each description links to the others. The ticket files themselves are never included.
- **Written by the planner, opened by Donut.** The planner writes each title and description from the run's evidence, read-only. Donut does the git steps the same way every time: on the default branch it creates a `donut/<title>` branch, commits only the files the tickets changed (your other edits stay uncommitted), pushes to `origin` and runs `gh pr create`. The links are printed and saved in `results.json` (`pull_requests`).
- **Only when applicable.** A blocked ticket, a missing approval, no reviewer, or no changed files means no pull request. A repository with no `origin` remote is skipped with the reason, and a missing GitHub CLI or a refused push prints why; in each case the work stays in the working tree.
- **Turning it off.** Add `--no-pr` (`/work next 3 no-pr`) to skip it for one run, or set `"pull_requests": false` in the configuration.

`--checkpoint` commits in each repository that changed, too.

`-m` / `--model` accepts a configured alias for either planning or execution. The planner/orchestrator and worker may be the same local model, different local models, or hosted models. Setup stores a default planner separately from the default worker. `-p` / `--project` accepts an absolute or relative directory and defaults to the current directory. `-s` / `--session NAME` picks the tickets folder `.donut/NAME/`; without it, command-line runs use the most recently changed session, then an older project's `swim_lanes/`, then a new session. `donut -s NAME` opens the terminal in that session. Flags work before or after the subcommand. `donut -h` lists commands.

`donut init` and `donut add-skills` install skills without login/setup. Existing instructions and skills are kept. They create:

- `.donut/<session>/{to_do,in_progress,on_hold,blocked,done}/` (an older project's `swim_lanes/` is kept and used)
- `.donut/skills/swim-lane-worker/SKILL.md`, connected through `QWEN.md` (projects set up before 0.3 keep their existing `.qwen/skills/swim-lane-worker/`; Donut uses whichever exists)
- `skills/donut-planner/SKILL.md`, explicitly loaded by `donut --plan` (including Codex), plus Claude/Cursor skill copies
- Relevant locally available Unity skills when a Unity project is detected

No game-specific rules are copied from another project. If this project has `skills/project-rules/SKILL.md`, its worker import is connected. Planner instructions are deliberately not placed in `AGENTS.md` or `.agents/skills`, since Qwen also reads those locations.

## Execution and output

Each ticket gets a fresh process with no resume/continue flag. Existing in-progress work is considered first, then the lowest numbered eligible ticket. Dependencies use `**Slug:**` and `**Depends on:**` metadata. A blocked ticket counts toward the requested number; its dependent tasks are skipped, while independent tasks can continue. `all` rechecks the queue, including newly added tickets. Process failure or an invalid lane transition stops the batch.

### Review loop

After a worker finishes a ticket and its Verify command (if any) passes, a reviewer checks the work in a fresh context. The reviewer is the planner model unless `/reviewer` or `--review ALIAS` picks another; `--review off` (or `/reviewer off`) turns it off. It gets the full ticket, the list of changed files, a diff against the commit the ticket started from and the worker's completion notes. Files that changed in another repository of the project, outside the files the ticket lists, are named but left out of the diff and of Donut's pull request: another session may have changed them, and the reviewer is told not to block the ticket for them. Bytecode and `.DS_Store` are ignored. It and can read the project but not change it (Claude: Read, Grep and Glob only; Codex: read-only sandbox; Qwen: plan mode).

The reviewer ends with `VERDICT: APPROVED` or `VERDICT: CHANGES REQUESTED` and numbered fixes. On approval the batch moves on. On changes requested, Donut adds the feedback to the ticket body as `## Addendum N: review feedback`, just before Completion notes so it reads as part of the requirements, moves the ticket back to `in_progress/`, and starts a fresh worker run that addresses the feedback, then reviews again. After `--review-rounds` reviews without approval (default 3) the ticket moves to `blocked/` with the last feedback, and its dependents wait. If the reviewer fails or gives no verdict, the worker's result stands and the run says so. Each review is logged as `NNN.reviewN.log`, and `results.json` records the rounds and verdict.

### Recovery

When a ticket ends up in `blocked/` (the worker reported `BLOCKED:`, its Verify command failed, or the reviewer never approved), the planner gets up to two chances per run to recover it, in a fresh context. It receives the full ticket, the reason it stopped, the end of the worker's output and the tickets waiting on it, and reads the code the ticket names. Then it does one of four things:

- **Requeue:** the specification was wrong or incomplete, so it adds `## Addendum N: planner recovery` correcting it. Donut moves the ticket back to `to_do/` and the run tries it again, within the same count.
- **Fixed:** what is left is small and mechanical (a test run from the wrong folder, a generated file left behind, a correction of a few lines), so the planner finishes it itself and records `Planner recovery:` in the notes. Donut moves the ticket to `done/`. No reviewer checked that work, so the run does not open a pull request by itself.
- **Split:** the ticket was too big, so it writes smaller tickets and points the waiting tickets at them. The original stays blocked.
- **Needs human:** it adds a `NEEDS HUMAN:` line naming the decision, and the ticket stays blocked. At the end of the run Donut lists every such decision together under `Needs your decision:`.

**Partial.** A ticket that reaches `done/` with acceptance boxes still unticked (other than Human check items) is recorded as `Partial`, not `Done`. The run names the unticked checks, the final table shows the status, and a run with a Partial ticket does not open a pull request by itself.

**Consents.** The planner records standing permissions and decisions you give ("you may log in", "open the pull requests but do not merge") in `consents.md` in the session's tickets folder. Workers and recovery read it, so a permission you gave once is not asked for again.

When nothing else can run because tickets have broken metadata (a missing `Slug`, or `Depends on` naming files, sections or words instead of slugs), the planner repairs those lines once per run and the batch continues.

Except for a Fixed recovery, the planner edits only ticket files; Donut moves tickets between lanes. In the terminal the planner selected there does the recovery; `donut --work` uses the configured planner, `--recover ALIAS` picks another, and `--recover off` turns recovery off. Its answers are logged as `NNN.recover.log` and `repair.log`.

### Parallel tickets

`donut --work next all --parallel 3` (`/work next all parallel 3`) works up to three tickets at the same time. Each worker gets its own [git worktree](https://git-scm.com/docs/git-worktree) of the latest commit, so the workers never edit the same folder. Review and the Verify command run there too. When the workers finish, Donut applies each ticket's changes to your working tree in ticket order, moves the ticket to the lane its worker chose, and commits it.

- **Which tickets run together.** Tickets that are eligible at the same time (every dependency done) and whose `## Files` lists do not overlap. A ticket that lists no files runs by itself, since it could touch anything.
- **It needs commits.** `--parallel` turns on `--checkpoint`, and commits what is in the working tree before each group as `donut: checkpoint before parallel tickets`: a worktree starts from a commit, so finished work must be in one. The project must be the top folder of one git repository.
- **When two tickets collide.** If a ticket's changes do not apply beside the others, nothing of it is applied, it is recorded as `Requeued`, and its worker runs again by itself on the result.
- **Output.** Each ticket's output goes to `NNN.console.log` in the run logs and not to the screen, so the tickets do not mix. The worktrees are in the run's log folder and are removed at the end.
- **Limits.** A worktree holds only what git holds: installed dependencies, build output and `.env` files that git ignores are not there, so a Verify command that needs them fails. A local Ollama server answers in parallel only when `OLLAMA_NUM_PARALLEL` allows it. Recovery of blocked tickets and the pull request still happen one at a time, in the project.

### Worker auto

`/worker auto` (or `donut --work -m auto`) lets Donut pick the worker's model for each ticket. Each ticket starts on the cheapest step, and each review that requests changes moves its rework one step up:

| Step | Model | Effort |
|---|---|---|
| 1 | Claude Haiku (`haiku`) | `max` |
| 2 | Claude Sonnet (`sonnet`) | `low` |
| 3 | Claude Opus (`opus`) | `low` |
| 4 | GPT-6 Astra (`gpt-6-astra`, Codex) | `low` |

The Claude steps use the first configured Claude alias, so its login and settings apply, and Claude Code's model names, which follow its provider (on Amazon Bedrock, its `ANTHROPIC_DEFAULT_HAIKU_MODEL` and the like). The Astra step uses the first Codex alias and is left out when there is none. Fable is never used. The next ticket starts on step 1 again. A ticket gets one review per step (at least 3), unless `--review-rounds` says otherwise. Without a reviewer nothing moves a ticket up, so every ticket stays on step 1. `/effort` does not apply to auto; pick a model with `/worker` to set effort yourself. The model of each call is in the run's `results.json`.

### Fallback model

When the worker's process fails (the provider is down, a rate limit, a login that expired) and leaves the ticket unfinished, a fallback alias works the ticket again and stays the worker for the rest of the run. Name it with `--fallback ALIAS`, or add `"fallback": "ALIAS"` to the worker's alias in the configuration so `/work` uses it too; `--fallback off` ignores the configured one. Without a fallback the batch stops, as before. A worker that finishes and reports `BLOCKED:` did not fail: that ticket goes to recovery, not to the fallback. The record in `results.json` names the fallback, and its log is `NNN.fallback.log`.

### Project map

Every worker prompt ends with a small map of the project (at most 4,000 characters), so a model with a small context finds the code without searching: the ticket's listed files with their declarations (classes, functions, types), then the other files of the same folders, then every other folder with its file count. It lists what git tracks or would track. Declarations are found by keyword, so a language that declares methods without one shows fewer. Set `"repo_map": false` in the configuration to leave it out.

### Tool search

Donut sets `ENABLE_TOOL_SEARCH=true` for every agent it starts, unless the variable is already set. Claude Code then loads only the names of connector, plugin and Claude in Chrome tools, and a model fetches a tool's full definition when it needs it. In one measurement on a login with several connectors, a worker's first request was about 36,000 tokens with tool search and 168,000 without. Codex defers its MCP tools by itself. Qwen Code loads every MCP tool it is set up with. Claude Code turns tool search off when `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS` is set, and in a session with the HIPAA configuration, whatever Donut sets.

### Ticket metadata

Donut reads three `**Name:** value` lines from each ticket (a leading `-` bullet is fine):

- `**Slug:**` identifies the ticket across lanes. If it is missing, the slug is taken from the filename (`012_20240101-1200_my-slug.md` becomes `my-slug`) and a warning is printed.
- `**Depends on:**` lists slugs, backtick-quoted or bare and comma-separated, or `None`. A missing line means no dependencies.
- `**Verify:**` is an optional shell command. After the worker exits successfully and leaves the ticket in `done/`, Donut runs it from the project root with a fifteen-minute limit. On a non-zero exit Donut sends the failure back to the worker: it adds the command, the exit code and the end of the output to the ticket as `## Addendum N: verify failure`, moves the ticket to `in_progress/` and starts a fresh worker run, then runs the command again. After `--verify-fixes` such runs (default 2; `0` turns them off) Donut appends `BLOCKED:` and the output tail to the ticket, moves it to `blocked/`, and skips its dependents. The command and its output are saved as `NNN.verify.log` next to the run log (`NNN.verify2.log` and so on after a fix), and each fix run as `NNN.fixN.log`.

A malformed ticket never stops the batch. When no more tickets are eligible, Donut prints a `Queue:` line for every unrun ticket in `to_do/` and `in_progress/` saying what it is waiting for: a dependency that is not done, one that is on hold or blocked, an unknown slug, or missing metadata.

Donut uses an orange/navy/coral/teal/gray palette, a loading spinner while the agent is silent, and live emitted text, reasoning, tools, and results. Redirected output has no color and prints periodic status lines. Set `NO_COLOR=1` to disable colors. Some providers expose reasoning summaries or only complete events; Donut cannot display reasoning they do not expose.

The legacy `qwen build next …` and `qwen-faster build next …` batch entry point can also use this runner through the installed `qwen-build-next` compatibility command.

Worker output remains fully streamed, including available thinking and tool details. Planner output uses the compact presentation described above; its full transcript and raw events remain in the run logs.

Streamed worker output labels identify the configured model (or the provider-reported model when available). Fenced code and inline snippets are highlighted using the Donut palette. In thinking and prose, backtick snippets are orange, numbers are coral, parentheses/braces are teal, and error messages are coral/red; code lines are buffered across token chunks for consistent coloring. `NO_COLOR` and redirected output remain plain, as do saved logs. The lightweight highlighter handles common tokens rather than full language grammars.

The final report covers only tickets attempted during this run. It starts with a compact Task / Result / Note / PR table, then gives an **overview** of what the run changed and what is blocked, partial or left for you to check, the **pull requests** with their links, and the **deploy order**: the order to merge, release or deploy in, taken only from what the tickets' completion notes state (it says so when they state none). The planner writes it, in a fresh context and without tools, from the completion notes; when no planner is set, the worker model does. It hides summary reasoning and excludes untouched queue entries. Donut checks lane transitions and runs each ticket's Verify command; it does not judge model-authored tests beyond their exit code. Human checks remain human checks. Codex's summary context is read-only; Claude disables tools and Qwen sets its tool-call budget to zero.

Run logs/results live outside the repo under `$XDG_STATE_HOME/donut` (default `~/.local/state/donut`). They can contain project content and tool output, so treat them as private. Ctrl-C terminates the current process group and prevents the next ticket from starting. Re-running resumes unfinished work in a fresh context. Donut does not stop batches from overlapping: sessions in the same project can work at the same time, and keeping their changes apart is up to you.

For Ollama, Donut loads the chosen model with a one-hour keepalive before a batch and refreshes it afterwards. Other loaded models are left alone unless the alias was set up with "unload other Ollama models" (stored as `unload_others` in the alias), which is useful on a single GPU and disruptive on a shared server. The server is `http://127.0.0.1:11434` unless `OLLAMA_HOST` is set, the same variable the Ollama CLI reads. Configure `OLLAMA_KEEP_ALIVE=1h` on the **Ollama server** for the same timeout on requests made by provider clients and on interrupted runs. Donut does not rewrite OS service configuration. Hosted model residency is controlled by the provider.

## Development / verification

```sh
cargo test
cargo clippy --all-targets -- -D warnings && cargo fmt --check
cargo test --test provider_contract -- --ignored --nocapture   # needs the real provider CLIs on PATH
```

Tests use fake agent executables and temporary projects; no credentials or paid model calls are needed. They cover dependency ordering, blocked tasks, verify commands, checkpoints, process errors, fresh invocations, output rendering, setup, model discovery, instruction preservation, credential boundaries and provider command construction. CI runs `cargo fmt --check` and `cargo clippy -- -D warnings`, and runs the tests on macOS, Windows and Linux. Tests that need a fake provider executable are shell scripts, so they run on macOS and Linux only.

Because the unit tests never touch a real provider, `tests/provider_contract.rs` (ignored by default) installs nothing but checks that every flag Donut passes to `codex`, `claude` and `qwen` is still documented by the installed CLI. The [Provider contract](https://github.com/ihawn/Donut/actions/workflows/provider_contract.yml) workflow runs it weekly, on demand, and on pull requests that touch `src/providers.rs`, with the current npm releases of all three CLIs. It never blocks a release.

macOS, Windows and Linux are supported and tested in CI, including the shell/PowerShell installers. No remote accounts, API keys, user configuration, or run logs belong in this repository.

## Releases

The [Release workflow](https://github.com/ihawn/Donut/actions/workflows/release.yml) runs the complete macOS/Windows/Linux unit-test and installer matrix, builds release executables for Linux (x86_64 and aarch64, static musl), macOS (Intel and Apple silicon) and Windows (x86_64), and smoke-tests each one in a clean directory (including the bundled skills).

Every merge into `main` triggers this pipeline and publishes a GitHub Release after the checks pass. Direct pushes to `main` also trigger it. Pull requests run unit tests without publishing. Manual workflow runs validate and produce downloadable artifacts without publishing.

The first release uses `version` in `Cargo.toml`. Subsequent releases automatically increment the highest stable release's patch version. To start a new minor or major series, raise the version in `Cargo.toml` in your PR; it serves as the minimum release version. CI stamps the selected version into the executables (the `DONUT_RELEASE_VERSION` build variable) without making a bot commit to the repository. Re-running an already tagged commit reuses its version.

Successful main runs create the version tag and publish one archive per platform (`donut-<target>.tar.gz`, or `.zip` on Windows) and `SHA256SUMS` using GitHub's built-in token; no additional release secret is needed. Re-running the same release updates its assets. This publishes to GitHub Releases only.

Installer CI uses `DONUT_INSTALL_SOURCE` to install a just-built archive twice before a release exists; normal installations resolve the latest public GitHub Release.

### On-hold tickets

Park deferred tickets in the session's `on_hold/`. Their numbers and slugs stay reserved. Workers never pick, move or edit held tickets, and held dependencies do not count as complete. Planners keep held specifications consistent but release them to `to_do/` only when explicitly asked; active tickets must not depend on held tickets. `BLOCKED` execution failures move to `blocked/`.

Run `donut add-skills -p PATH` (or setup/planning) to create the new lane in existing projects. Missing on-hold guidance is appended to existing Donut worker/planner skills, preserving their other instructions. Skills already mentioning `on_hold/`, and symlinked skills, are left unchanged.

### Blocked tickets

Workers record `BLOCKED:` and the reason in Completion notes, then move failed or ambiguous tickets to the session's `blocked/`. Workers skip that lane and dependent work, continuing independent tickets. Planners reserve blocked numbers and may investigate blockers; requeueing requires an explicit retry request and an addressed blocker. User-deferred work remains in `on_hold/`. Existing projects receive missing blocked-lane guidance through `donut add-skills`, setup or planning; custom guidance and linked skills are preserved. Legacy workers leaving a marked ticket in `in_progress/` remain compatible.
