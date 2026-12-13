# Deep Context

Deep Context is an [Agent Skill](https://agentskills.io/specification) for turning a project idea into an agreed outcome. It builds on what you already have, works through questions in dependency order, and records decisions so you can pick up in a new chat.

## Installation

### Install from a repository link

Send your coding assistant the GitHub repository link with this request:

> Install the Deep Context skill from this repository for my current project. Use the `deep-context/` directory, keep its supporting files, and tell me where you installed it.

Use an assistant with a skill installer or permission to write to your project's skill directory. In Codex, you can also tag the built-in [Skill Installer](https://github.com/openai/skills/tree/main/skills/.system/skill-installer):

> `$skill-installer` Install the `deep-context/` skill from the GitHub repository I linked into `.agents/skills/` for this project.

If you have Node.js, the [Skills CLI](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-add) can install it from the terminal. Replace `REPOSITORY_URL` with the GitHub repository link and select your client if prompted.

```sh
npx skills add REPOSITORY_URL --skill deep-context
```

The command installs for the current project by default. Add `--global` if you want it available across projects. Use the paths below if your client is unavailable in the installer.

### Install by copying the skill directory

Copy the entire [`deep-context/`](deep-context/) folder into **one** of the directories in your client's row. Project paths start at the project root. `~` means your home directory (`%USERPROFILE%` on Windows). For example, a project install for Codex should give you `.agents/skills/deep-context/SKILL.md`.

| Local client and documentation | One project | All projects for this user | How to start |
| --- | --- | --- | --- |
| [Codex](https://learn.chatgpt.com/docs/build-skills) | `.agents/skills/` | `~/.agents/skills/` | Mention `$deep-context` in the CLI or IDE extension. |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` | `~/.claude/skills/` | Type `/deep-context`. |
| [Google Antigravity](https://antigravity.google/docs/skills/) | `.agents/skills/` | `~/.gemini/config/skills/` | Type `/deep-context` in the app or interactive CLI. |
| [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/subsystems/skills.md) | `.dsh/skills/` or `.agents/skills/` | [`~/.dsh/skills/` by default](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/util/home-paths/README.md) | [Type `/deep-context`](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/client/ui-skill/README.md). |
| [Cursor](https://cursor.com/docs/skills) | `.cursor/skills/` | `~/.cursor/skills/` | Type `/` in Agent chat and select `deep-context`. |
| [GitHub Copilot in VS Code](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference) | `.github/skills/` | `~/.copilot/skills/` | [Select `/deep-context` in Copilot chat](https://code.visualstudio.com/docs/agent-customization/agent-skills). |
| [Gemini CLI](https://geminicli.com/docs/cli/skills/) | `.gemini/skills/` | `~/.gemini/skills/` | Ask to use the `deep-context` skill and review the activation prompt. |
| [OpenCode](https://opencode.ai/docs/skills/) | `.opencode/skills/` | `~/.config/opencode/skills/` | Ask the agent to load `deep-context` with its `skill` tool. |

These instructions follow the linked documentation. To check installation, start a fresh session and confirm that your client discovers the skill before trying the examples. The Cursor documentation now points to the [Grok Build Agents Window](https://docs.grok.com/build/agents-window/skills). Its terminal interface uses different paths.

Keep [the Odyssey guide](deep-context/references/odyssey.md) in the `references/` subfolder next to [`SKILL.md`](deep-context/SKILL.md). [`agents/openai.yaml`](deep-context/agents/openai.yaml) supplies optional Codex interface metadata. If the skill is missing, check the folder layout and start a fresh session.

## How to use it

Start the skill as shown above, then add a prompt like one of the examples below. For a natural-language request, begin with “Use the deep-context skill.”

**Deep Context** starts with the question that will shape the most downstream decisions. **The December** checks important details once the main branches are clear, or whenever you ask for a focused pass. **Stan** critiques a design from the perspective of someone who uses it or a system that relies on it. **Odyssey** shows each branch's history, including what was accepted, declined, deferred, completed, or left open.

Give the skill what you already have, the outcome you want, and whether you want a review or implementation. For a clear implementation request, it can start in the first turn. Ask for a mode by name to make a focused pass.

### Resume one branch in a new chat

> Continue the photo catalog using `notes/catalog.md`. Change duplicate detection to use local file hashes. Keep originals untouched and filenames on this device. Implement the change and tell me what you verified.

The skill checks the selected map against the project, carries both restrictions into the work and flags duplicate detection for a fresh test. A previous check on an independent feature can still stand. If two maps fit and you did not specify one, expect a short question before either is edited.

### Museum of Vanishing Sounds

> I want to make a city walk with QR codes. At each stop, you hear a sound that has disappeared from that spot: a tram bell, a cinema projector, a market at dawn. Six recordings are ready. One stop is in a basement with no signal. What should we decide first?

Decide whether the whole walk needs to work offline or only the basement stop. That decision shapes how visitors get the audio. Ask “What would offline mean here?” to explore the trade-off while leaving the decision open.

### The first QR code is in the basement

> Run The December to check only the scenario where a visitor scans their first QR code in the basement and has no signal.

Trace the experience from the scan to audio playback. If visitors were supposed to download the audio at the entrance, how will someone downstairs find that out and recover?

### Try Stan

> Run Stan. I am using Deep Context for the first time. Check whether I can tell what to write in my first message and what I will get back.

For your own project, name the feature or moment you want Stan to review. If the conversation already makes it clear, you can refer to it directly.

### Stan looks at the same route as a visitor

> Run Stan only on the basement stop. Assume I downloaded the route earlier and now scan the QR code with my phone camera.

The visitor expects the QR code to play the downloaded audio. The phone may open a web address in its browser, leaving the audio unreachable even though it is already on the device. Check that offline handoff on a real phone.

### A Cinema With Two Endings

> Show me Odyssey. We rejected audience voting to preserve the film's pacing. The director now allows a vote at one festival screening. The subtitles are ready. We haven't decided how to handle a tie. What needs to be reopened?

The map keeps the original refusal and the new permission for that screening. Whether to hold the vote stays open. Projection cues and tie handling depend on that choice. The subtitles remain complete.

### An Update Server With an Offline Signer

> Design update delivery for remote field stations. An isolated signer authorizes manifests containing versions, file digests, and withdrawals. The delivery server caches releases and signed manifests and holds no signing key. Clients verify the signature, file digest, and manifest freshness themselves. Assume the delivery server could lose access to the manifest feed or be compromised. What should we decide first?

**Deep Context** starts with how long clients may install an update using the last verified manifest. A longer window improves availability during outages and delays the effect of withdrawals that a client has yet to receive. The choice shapes clock requirements, manifest expiration, and disconnected behavior.

**The December** traces a withdrawal while the edge server still offers the artifact under an older, valid manifest. What does the client do before and after the window expires? What does it tell the operator when it blocks installation, and how does it recover once connectivity returns?

**Odyssey** shows what changes if the team cuts the freshness window from a day to an hour. Keep the earlier results in history and mark the affected client behavior and offline acceptance cases as needing verification under the one-hour rule. Keep verified artifact storage work if it is independent of the policy.

In an active chat, you can ask for a mode by name. In a new chat, load the skill again and share the decision note's path and what changed. If no suitable note exists, the skill can create `DEEP-CONTEXT.md` in the project root when writing is in scope and that location is appropriate for the material.

For a read-only review, ask for a minimal handoff in chat. Save private maps and branch files only in locations where you have approved the visibility, including any sync or sharing. Keep secrets and personal data out of maps and handoffs. Your client may process prompts remotely or retain them in history. Check its provider and retention settings before using it with private material.

## License

[MIT](LICENSE).

## Credits

- [deadcaxap](https://github.com/deadcaxap) — creator and maintainer.
- OpenAI Codex — AI contributor to skill development and documentation.
