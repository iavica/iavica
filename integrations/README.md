# Set up your AI once: every app it builds keeps its data

Instead of adding the iavica sentence to every request, put it in your assistant's permanent
instructions. From then on, any app you ask for is built with iavica: data saved online, on every
device, shareable by email, and ready to publish at `your-app.iavica.app`.

| Assistant | Where it goes | File |
|---|---|---|
| **Claude Code** | Plugin (recommended): `claude plugin marketplace add iavica/iavica` then `claude plugin install iavica@iavica` | [`../plugins/iavica`](../plugins/iavica) |
| **ChatGPT** | A Project's instructions, or Settings → Personalization → Custom instructions | [`assistant-instructions.md`](assistant-instructions.md) |
| **Claude (claude.ai)** | A Project's instructions | [`assistant-instructions.md`](assistant-instructions.md) |
| **Gemini** | A Gem's instructions | [`assistant-instructions.md`](assistant-instructions.md) |
| **Cursor** | `.cursor/rules/iavica.mdc` in your project | [`cursor/iavica.mdc`](cursor/iavica.mdc) |
| **Other coding agents** (Codex, Copilot, Windsurf, Aider…) | Paste into `AGENTS.md` (or the tool's rules file) | [`AGENTS-snippet.md`](AGENTS-snippet.md) |

All of them only point the assistant to https://iavica.com/ai, the always-current rules. Nothing is
installed in your apps except the iavica script they load.
