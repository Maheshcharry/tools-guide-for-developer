# AI and Development Tools

AI tools that help with coding, research, content and automation — what each is good for and where to start.

> AI tools change fast. Check each tool's official site for current features, pricing and limits. Entries last reviewed: December 2026.

## AI assistants and coding agents

| Tool | Best for | Official link |
|---|---|---|
| Claude | Writing, analysis, long documents, coding help | [claude.ai](https://claude.ai) |
| Claude Code | AI coding agent in your terminal or IDE | [docs.claude.com](https://docs.claude.com/en/docs/claude-code/overview) |
| ChatGPT / Codex | General assistant and coding agent | [chatgpt.com](https://chatgpt.com) |
| Gemini | Assistant integrated with Google apps | [gemini.google.com](https://gemini.google.com) |
| GitHub Copilot | Code completion and chat inside VS Code / JetBrains | [github.com/features/copilot](https://github.com/features/copilot) |

### Tips for better results

1. **Give context:** what you're building, language/version, and the exact error message.
2. **Ask for one step at a time** on large tasks, and test each step.
3. **Always review generated code** before running it — especially commands that delete files, change servers or touch production.
4. **Never paste secrets** (API keys, passwords, customer data) into a prompt.

Further reading: [Anthropic prompt engineering guide](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview)

## Using AI from code (APIs)

| SDK | Install | Docs |
|---|---|---|
| Anthropic (Python) | `pip install anthropic` | [docs.claude.com](https://docs.claude.com/en/api/overview) |
| OpenAI (Python) | `pip install openai` | [platform.openai.com/docs](https://platform.openai.com/docs) |
| Google Gen AI (Python) | `pip install google-genai` | [ai.google.dev](https://ai.google.dev/) |

Minimal example (Python, Anthropic):

```python
import anthropic

client = anthropic.Anthropic()  # reads ANTHROPIC_API_KEY from your environment
reply = client.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=500,
    messages=[{"role": "user", "content": "Explain `chmod 755` in one sentence."}],
)
print(reply.content[0].text)
```

> Store the key in an environment variable (`export ANTHROPIC_API_KEY=...`), not in your code, and add `.env` to `.gitignore`.

## Running models locally (free, private)

| Tool | Purpose | Link |
|---|---|---|
| Ollama | Download and run open models with one command (`ollama run llama3.2`) | [ollama.com](https://ollama.com) |
| LM Studio | Desktop app for local models, no terminal needed | [lmstudio.ai](https://lmstudio.ai) |
| Hugging Face | Hub for open models and datasets | [huggingface.co](https://huggingface.co) |

> On an 8 GB RAM laptop, stick to small models (about 1B–4B parameters, quantized).

## Automation and workflows

| Tool | Purpose | Link |
|---|---|---|
| n8n | Open-source workflow automation, self-hostable | [n8n.io](https://n8n.io) |
| Make | Visual no-code automation | [make.com](https://www.make.com) |
| Zapier | Connect apps with triggers and actions | [zapier.com](https://zapier.com) |
| Model Context Protocol (MCP) | Open standard to connect AI apps to tools and data | [modelcontextprotocol.io](https://modelcontextprotocol.io) |

## Content creation

| Tool | Purpose | Link |
|---|---|---|
| Canva | Thumbnails, social graphics, simple video | [canva.com](https://www.canva.com) |
| DaVinci Resolve | Free professional video editor | [blackmagicdesign.com](https://www.blackmagicdesign.com/products/davinciresolve) |
| Suno | AI music generation | [suno.com](https://suno.com) |
| ElevenLabs | AI voiceover and text-to-speech | [elevenlabs.io](https://elevenlabs.io) |

> Check each tool's licence before using generated music, voices or images commercially (YouTube monetization, ads, client work).
