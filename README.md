# bicameral-mind-agents

Seed templates for bicameral debate agent personas. Copy into your repo's `agents/` directory — they become your intellectual property from that point on. No runtime dependency on this repo.

## Personas

| Directory | Role | Model default |
|-----------|------|---------------|
| `nullclaw/` | FeelingsAgent — empathic, intuitive, values-driven | `gemma2:9b` via Ollama |
| `logic-agent/` | LogicAgent — systematic, evidence-based, principled | `hermes3:8b` via Ollama |

## Seeding a new repo

```bash
cp -r nullclaw logic-agent /path/to/your-repo/agents/
```

Done. The agents are yours. Customize SOUL.md, RULES.md, and agent.yaml freely — this repo is never consulted again at runtime.

## Convention

`bicameral-mind` reads agents from `../agents/` relative to the submodule. With the standard layout:

```
your-repo/
├── agents/
│   ├── nullclaw/       ← seeded from here, now owned by you
│   └── logic-agent/    ← seeded from here, now owned by you
└── bicameral-mind/     ← engine submodule
```

the engine finds your agents at `../agents/nullclaw` and `../agents/logic-agent` automatically.

## Configuration

Both templates use environment variables for all inference endpoints:

```bash
OLLAMA_BASE_URL=http://localhost:11434/v1   # default for both agents
NULLCLAW_LLAMA_URL=...                      # override nullclaw endpoint
LOGICAGENT_LLAMA_URL=...                    # override logicagent endpoint
NULLCLAW_MODEL=gemma2:9b
LOGICAGENT_MODEL=hermes3:8b
LUCID_MCP_URL=http://localhost:9000         # nullclaw episodic memory
```

Pull the models:
```bash
ollama pull gemma2:9b
ollama pull hermes3:8b
```

## IP ownership

Copied agents belong to the host repository. Their personas, training data, and evolution are the host maintainer's responsibility. This repo ships templates, not identities.
