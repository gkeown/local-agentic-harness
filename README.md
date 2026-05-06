# Local Agentic Coding Harness

A configurable **Plan → Implement → Review** agentic coding harness built on [OpenCode](https://opencode.ai). Cloud orchestration (Gemini 2.5 Flash) and a local code-generation model (Gemma 4 E4B via Ollama) by default. Pluggable — any model from any vendor that OpenCode supports can fill any role.

## What this is (and isn't)

**Is:** a small set of config files (one `opencode.json`, three role-specific system prompts) that turn OpenCode into an opinionated three-agent harness — a user-facing orchestrator that delegates code generation and code review to specialised subagents.

**Isn't:** a from-scratch agent harness. The agentic loop, tool calling, session management, MCP support, and TUI all come from OpenCode. This repo is the *configuration* that makes OpenCode behave as a Plan-Code-Review system. If you outgrow OpenCode, the prompts and the workflow shape transfer to whatever you replace it with.

## Architecture

```
                        ┌──────────────────────────┐
  user prompts ────────▶│ orchestrator (primary)   │
                        │ Gemini 2.5 Flash         │
                        │ edit: DENY               │
  final summary ◀───────│ task: coder | reviewer   │
                        └──┬───────────────┬───────┘
                           │               │
            task(brief)    ▼               ▼  task(diff + plan)
                  ┌──────────────────┐  ┌──────────────────┐
                  │ coder (subagent) │  │ reviewer (subag) │
                  │ Gemma 4 E4B      │  │ Gemini 2.5 Flash │
                  │ edit: ALLOW      │  │ edit: DENY       │
                  │ Ollama (local)   │  │ Cloud            │
                  └──────────────────┘  └──────────────────┘
```

- **orchestrator** is the only agent the user talks to. Cannot edit files. Plans, delegates, loops on `CHANGES REQUESTED`, reports back.
- **coder** is the only agent that can edit files. Gets a focused brief from the orchestrator, makes the change, returns a structured summary. Local — no code or repo content leaves the machine.
- **reviewer** sees only the diff and the original plan. Returns `APPROVED` or `CHANGES REQUESTED` with file:line findings.

## Prerequisites

- macOS — tested on Apple Silicon M1, 16 GB. M2 / M3 / M4 are fine; bigger is better for the local model.
- [Homebrew](https://brew.sh).
- A Google AI Studio API key — free tier is enough for exploratory use. Get one at <https://aistudio.google.com/apikey>.
- ~10 GB free disk for the local model weights.

## Install

```bash
# 1. Tools
brew install opencode ollama direnv

# 2. Local model (~9.6 GB download, one time)
ollama serve &              # or: brew services start ollama
ollama pull gemma4:e4b

# 3. Shell hooks
echo 'eval "$(direnv hook zsh)"' >> ~/.zshrc
echo 'export OLLAMA_CONTEXT_LENGTH=8192' >> ~/.zshrc
source ~/.zshrc

# 4. Clone this repo
git clone <your-repo-url> ~/local-harness
cd ~/local-harness

# 5. Wire OpenCode to this repo's config (single source of truth)
mkdir -p ~/.config/opencode
ln -sf "$PWD/opencode.json" ~/.config/opencode/opencode.json

# 6. Verify
opencode agent list | grep -E '^(orchestrator|coder|reviewer) \('
# expect:
#   coder (subagent)
#   orchestrator (primary)
#   reviewer (subagent)
```

`OLLAMA_CONTEXT_LENGTH=8192` overrides Ollama's silent 2K-truncation default. 8K is the safe ceiling on 16 GB Apple Silicon; raise it on bigger hardware.

## Credentials

Per-project via direnv + `.env`. Never global, never in a shell rc, never committed to git.

```bash
cd /path/to/your/project
cp ~/local-harness/env.example .env
# edit .env, paste your GOOGLE_API_KEY
chmod 600 .env
echo dotenv > .envrc
echo .env >> .gitignore
direnv allow
```

Each project gets its own `.env`. The credentials only exist in directories you've explicitly authorised with `direnv allow`.

## Run

```bash
cd /path/to/your/project   # direnv loads GOOGLE_API_KEY from .env
opencode                   # TUI starts; you're talking to the orchestrator
```

Three example interactions:

**Coding task — full workflow:**

```
> Add input validation to multiply() in calculator.py: raise TypeError on non-numeric input.
```

Orchestrator proposes a plan → you say "go" → coder runs locally on Gemma 4 (1–3 min on M1) → reviewer runs on Gemini → you get a final summary.

**Pure information request — direct answer, no subagents:**

```
> What does multiply() in calculator.py do?
```

**Workflow override:**

```
> Skip review, just fix the typo in line 42 of README.md.
```

Orchestrator delegates to coder only and records the deviation in its report.

Slash-style helpers in OpenCode's TUI: `/help`, `/clear`, `/agent <name>` to switch directly to a primary agent, `@<subagent>` to address a subagent inside a message.

## Workflow enforcement — what's hard and what's soft

OpenCode has no lifecycle hooks and no hard sequence enforcement. The Plan → Implement → Review pattern is enforced in two layers:

1. **Capability layer (hard, declared in `opencode.json`).** Permissions stop bypasses regardless of what the model decides:
   - Orchestrator: `edit: deny`, `task: { coder: allow, reviewer: allow, *: deny }`. Cannot write code; cannot delegate to anything outside the defined roles.
   - Coder: `task: { *: deny }`. Cannot escape into other agents.
   - Reviewer: `edit: deny`, `task: { *: deny }`. Cannot rewrite history or extend the chain.

2. **Prompt layer (soft, in `prompts/`).** The orchestrator's `prompt` declares the actual procedure. Reliability is model-dependent — Gemini Flash holds the procedure ~80–90% of the time on this prompt; smaller local models are not as compliant, which is why the local model is restricted to the executor role.

If you need hard guarantees ("must always review before reporting done"), OpenCode itself will not enforce them — you'd write a state-machine wrapper around OpenCode's API or build a custom harness. The capability layer is enough for most personal use.

## Repo layout

```
local-harness/
├── README.md                 ← this file
├── opencode.json             ← agent + provider definitions
├── prompts/
│   ├── orchestrator.md       ← Plan → Code → Review procedure
│   ├── coder.md              ← narrow implementer brief
│   └── reviewer.md           ← APPROVED / CHANGES REQUESTED contract
├── env.example               ← copy to .env in your target project
└── .gitignore
```

The `prompts/` directory **is** the workflow definition. Change behaviour by editing those files; no code changes required.

## Extending

### Swap the local code-generation model

Pull another model from Ollama:

```bash
ollama pull qwen2.5-coder:7b-instruct-q4_K_M   # 4.7 GB, Apache 2.0
# or
ollama pull qwen3-coder:30b-q4_K_M             # ~19 GB, needs ≥32 GB RAM
```

Add it to `opencode.json` under `provider.ollama.models`, then point `agent.coder.model` at it:

```json
{
  "provider": {
    "ollama": {
      "models": {
        "qwen2.5-coder:7b-instruct-q4_K_M": {
          "name": "Qwen2.5-Coder 7B",
          "limit": { "context": 32768, "output": 8192 }
        }
      }
    }
  },
  "agent": {
    "coder": { "model": "ollama/qwen2.5-coder:7b-instruct-q4_K_M" }
  }
}
```

### Run the model on external or networked hardware

OpenCode is endpoint-agnostic — the only thing tying the coder agent to this laptop is the `baseURL: "http://localhost:11434/v1"` line. Change the URL, the harness uses the remote box. Anything that exposes an OpenAI-compatible HTTP API qualifies: Ollama on another machine, vLLM, SGLang, TensorRT-LLM, Nvidia NIM (DGX Spark, DGX Station), TGI, llama.cpp's HTTP server, or LiteLLM Proxy in front of any of those.

**DGX Spark on the same LAN** (NIM is OpenAI-compatible by default):

```json
{
  "provider": {
    "spark-nim": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "DGX Spark NIM",
      "options": {
        "baseURL": "http://spark.lan:8000/v1",
        "apiKey": "{env:SPARK_API_KEY}"
      },
      "models": {
        "qwen3-coder-next-fp8": {
          "name": "Qwen3-Coder-Next FP8 (Spark)",
          "limit": { "context": 150000, "output": 16384 }
        }
      }
    }
  },
  "agent": { "coder": { "model": "spark-nim/qwen3-coder-next-fp8" } }
}
```

**Same Spark, over WAN — via Tailscale.** Replace `spark.lan` with the Tailscale hostname (e.g. `spark.tail-net.ts.net`). Tailscale gives you a private encrypted overlay so the Spark doesn't need to be exposed to the public internet. Same applies to a home GPU server.

**Multi-GPU cluster with vLLM** (better concurrency than Ollama, native OpenAI API):

```bash
# on the cluster
vllm serve Qwen/Qwen3-Coder-Next-80B-A3B \
  --host 0.0.0.0 --port 8000 \
  --tensor-parallel-size 4 \
  --api-key "$VLLM_API_KEY"
```

```json
{
  "provider": {
    "vllm-cluster": {
      "npm": "@ai-sdk/openai-compatible",
      "options": {
        "baseURL": "https://gpu-cluster.internal:8000/v1",
        "apiKey": "{env:VLLM_API_KEY}"
      },
      "models": {
        "qwen3-coder-next": { "name": "Qwen3-Coder-Next (cluster)", "limit": { "context": 150000, "output": 16384 } }
      }
    }
  }
}
```

For multiple users sharing one cluster, put **LiteLLM Proxy** in front of vLLM for per-user keys, rate limits, and routing across multiple backends.

**Hybrid — local for cheap calls, remote for heavy lifts.** Define both providers, use them in different agents, route from the orchestrator:

```json
{
  "agent": {
    "coder":       { "model": "ollama/gemma4:e4b" },
    "heavy_coder": { "model": "spark-nim/qwen3-coder-next-fp8" }
  }
}
```

Then teach `prompts/orchestrator.md` when to call which (e.g. "delegate to `@coder` for single-file edits, `@heavy_coder` for multi-file refactors"). LLM-driven routing is not always rational — be ready to add explicit rules.

**Make the URL portable.** Hard-coding `baseURL` per repo gets annoying when you switch between "at home with Spark" and "on the road with cloud only". Parameterise it:

```json
"baseURL": "{env:OLLAMA_BASE_URL}"
```

Each project's `.env` then decides:

```sh
# .env at home
OLLAMA_BASE_URL=http://spark.lan:8000/v1
# .env on the road
OLLAMA_BASE_URL=http://localhost:11434/v1
```

Same harness, different hardware per project.

**Server-side checklist** — not OpenCode concerns, but they bite hard if missed:

- **Bind to a network interface, not localhost.** Ollama: `OLLAMA_HOST=0.0.0.0:11434 ollama serve`. vLLM: `--host 0.0.0.0`. NIM does this by default.
- **Add authentication.** Default Ollama and default vLLM listen with no auth. On a trusted LAN you can skip; off-LAN you need a server `--api-key`, a reverse proxy with bearer-token / OIDC (Caddy or Traefik in front of Authentik / Keycloak), or a Tailscale ACL.
- **TLS for anything off-LAN.** Caddy with `tls internal` for a self-signed dev setup; step-ca for an internal PKI. Tailscale's overlay encryption already covers WAN.
- **Mind concurrency.** Ollama serialises requests per loaded model; the third user waits behind the second. vLLM with continuous batching and SGLang with RadixAttention handle concurrency properly — pick those for shared boxes.
- **Watch the wire.** Code and repo content travels over this connection. The whole point of local was keeping it on your machine; over WAN, keep it inside a private network or a Tailscale tunnel.

For the headline economics ("when does networked hardware beat cloud?"), see the May 2026 report at `../oss-agentic-harnesses-may-2026.md` §6 (multi-tenancy), §13 (network deployment), §16 (cost / pivot point). Pivot is around **20-30 sustained-use devs per shared GPU box**.

### Add a new vendor (e.g., Anthropic Claude)

Append to the `provider` block:

```json
{
  "provider": {
    "anthropic": {
      "npm": "@ai-sdk/anthropic",
      "name": "Anthropic",
      "options": { "apiKey": "{env:ANTHROPIC_API_KEY}" },
      "models": {
        "claude-sonnet-4-6": {
          "name": "Claude Sonnet 4.6",
          "limit": { "context": 1000000, "output": 64000 }
        }
      }
    }
  }
}
```

Add `ANTHROPIC_API_KEY=…` to your project `.env` and `direnv reload`. Any agent can now target `anthropic/claude-sonnet-4-6`.

The same pattern applies to OpenAI (`@ai-sdk/openai`), Mistral (`@ai-sdk/mistral`), DeepSeek (OpenAI-compatible), and any [Vercel AI SDK provider](https://sdk.vercel.ai/providers/ai-sdk-providers).

### Use a different orchestrator

Change one line: `agent.orchestrator.model` from `google/gemini-2.5-flash` to (say) `anthropic/claude-sonnet-4-6`. Add the matching provider block. The system prompt and permissions stay the same — the workflow contract is independent of the model.

### Add a new role (e.g., a tester subagent)

Two steps. First, write the role's system prompt in `prompts/tester.md`. Second, add the agent and grant the orchestrator permission to call it:

```json
{
  "agent": {
    "tester": {
      "mode": "subagent",
      "model": "google/gemini-2.5-flash",
      "description": "Runs and analyses test suites. Receives a focused test target from the orchestrator; reports pass/fail with stack traces.",
      "prompt": "{file:~/local-harness/prompts/tester.md}",
      "permission": {
        "edit": "deny",
        "bash": "ask",
        "read": "allow",
        "task": { "*": "deny" }
      }
    },
    "orchestrator": {
      "permission": {
        "task": { "coder": "allow", "reviewer": "allow", "tester": "allow", "*": "deny" }
      }
    }
  }
}
```

Update `prompts/orchestrator.md` to mention when to invoke `@tester`.

### Tighten or relax the workflow

Workflow lives in `prompts/orchestrator.md`. To make review optional for trivial fixes, add a clause. To require an additional security audit step, add it to the procedure and add the corresponding subagent. Test the change against a known-shape task before relying on it.

## Caveats

- **Workflow enforcement is best-effort above the capability layer.** Models drift, especially on ambiguous prompts. The capability layer (permissions) prevents the worst — the prompt layer cannot.
- **Local-model speed is bandwidth-limited on Apple Silicon.** Gemma 4 E4B at Q4_K_M runs ~12–30 tok/s on M1 / M2 / M3 16 GB. Coder runs on non-trivial changes are minutes, not seconds. The harness is appropriate for personal use, not as a shared team build server.
- **OpenCode `primary`-mode agents loop on prompts that aren't tool-grounded.** "Say hello" produces iterative `## Goal / ## Progress` scaffolds because the agent never gets a stop signal. Prompts that resolve through file edits or bash commands terminate cleanly.
- **Function-calling reliability on small local models is empirical.** Gemma 4 has native function calling but loosely follows instructions; smaller models hallucinate tool calls. The narrow coder system prompt mitigates but does not eliminate this. If a model fails at tool calling, swap it via the steps above.
- **The single point of failure is the orchestrator's prompt.** All soft enforcement above the capability layer lives in `prompts/orchestrator.md`. Re-read it before tweaking; small wording changes can produce large behaviour changes.

## License

Add a `LICENSE` file per your preference. MIT is consistent with OpenCode and the upstream tools this depends on.
