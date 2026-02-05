# ObjectiveAI Index

**Score everything. Rank everything. Simulate anyone.**

ObjectiveAI is a REST API platform for scoring, ranking, and simulating preferences using ensembles of LLMs. Instead of asking one model for an answer, it uses multiple LLMs with explicit weights to produce structured numeric outputs.

**API:** https://api.objective-ai.io

---

## Repository Structure

```
objectiveai/
├── objectiveai-rs/                 # Rust SDK (core crate: data structures, validation, compilation)
├── objectiveai-api/                # API server (self-hostable, or import as library)
├── objectiveai-rs-wasm-js/         # WASM bindings for browser/Node.js
├── objectiveai-js/                 # TypeScript SDK (npm: objectiveai)
├── objectiveai-function-agent-js/  # Function Agent SDK for building/executing agents
├── objectiveai-web/                # Next.js web interface
└── objectiveai-github-discord-notifier/ # GitHub-Discord notification service
```

---

## Core Concepts

### 1. Ensemble LLM

A fully-specified configuration of a single upstream LLM. Content-addressed via XXHash3-128.

**Properties:**
- Model identity (e.g., `openai/gpt-4o`, `google/gemini-3.0-pro`)
- Prompt structure (prefix/suffix messages)
- Decoding parameters (temperature, top_p, etc.)
- Output mode (`instruction`, `json_schema`, `tool_call`)
- Provider preferences, reasoning settings

**Key Files:**
- [objectiveai-rs/src/ensemble_llm/mod.rs](objectiveai/objectiveai-rs/src/ensemble_llm/mod.rs)
- [objectiveai-rs/src/ensemble_llm/ensemble_llm.rs](objectiveai/objectiveai-rs/src/ensemble_llm/ensemble_llm.rs)

### 2. Ensemble

A collection of Ensemble LLMs used together for voting.

**Properties:**
- **Immutable** - any change produces a new ID
- **Does NOT contain weights** - weights are execution-time parameters
- Can be defined inline or referenced by pre-computed ID

**Key Files:**
- [objectiveai-rs/src/ensemble/mod.rs](objectiveai/objectiveai-rs/src/ensemble/mod.rs)
- [objectiveai-rs/src/ensemble/ensemble.rs](objectiveai/objectiveai-rs/src/ensemble/ensemble.rs)

### 3. Vector Completion

The core primitive. Produces **scores**, not text.

**Process:**
1. Takes a prompt and possible **responses** (text, images, videos, files, audio)
2. Runs Chat Completions across all LLMs in an Ensemble
3. Each LLM **votes** for one of the responses
4. Votes are combined using **weights** to produce **scores**
5. Returns a vector of scores that sums to 1

**Probabilistic Voting via Logprobs:**
LLMs are inherently probabilistic. ObjectiveAI bypasses the sampler using **logprobs** to capture the model's full preference distribution. The prefix tree (`pfx.rs`) structures responses around logprobs limits.

**Key Files:**
- [objectiveai-rs/src/vector/mod.rs](objectiveai/objectiveai-rs/src/vector/mod.rs)
- [objectiveai-api/src/vector/completions/pfx.rs](objectiveai/objectiveai-api/src/vector/completions/pfx.rs) - Prefix tree for logprobs-based voting
- [objectiveai-api/src/vector/completions/client.rs](objectiveai/objectiveai-api/src/vector/completions/client.rs)

### 4. Functions

Composable scoring pipelines. **Data in -> Score(s) out.**

Functions execute a list of **tasks**, where each task is either:
- A Vector Completion
- Another Function (scalar or vector)

**Function Types:**
- **Scalar**: Single score in [0, 1]
- **Vector**: Array of scores that sum to ~1

**GitHub-Hosted:**
Functions are hosted on GitHub as `function.json` at repository root. Reference by `owner/repo` (optionally with commit SHA for immutability).

**Key Files:**
- [objectiveai-rs/src/functions/mod.rs](objectiveai/objectiveai-rs/src/functions/mod.rs)
- [objectiveai-rs/src/functions/function.rs](objectiveai/objectiveai-rs/src/functions/function.rs)
- [objectiveai-rs/src/functions/task.rs](objectiveai/objectiveai-rs/src/functions/task.rs)

### 5. Profiles

Learned weights for Functions. ObjectiveAI doesn't fine-tune LLMs - it learns optimal **weights** over fixed models.

**Training provides:**
- Dataset of inputs with expected outputs
- ObjectiveAI executes repeatedly, computes loss, adjusts weights
- Produces a Profile (learned weight configuration)

Profiles are also GitHub-hosted as `profile.json`.

**Key Files:**
- [objectiveai-rs/src/functions/profile.rs](objectiveai/objectiveai-rs/src/functions/profile.rs)
- [objectiveai-api/src/functions/](objectiveai/objectiveai-api/src/functions/)

---

## Expression System

Functions use **expressions** for dynamic behavior. Two languages are supported:

- **JMESPath** (`{"$jmespath": "..."}`) - JSON query language
- **Starlark** (`{"$starlark": "..."}`) - Python-like configuration language (not Turing-complete)

**Key Concepts:**
- `input_maps` - transforms input into a 2D array for mapped task execution
- `skip` - boolean expression to skip tasks conditionally
- `map` - index into input_maps for creating multiple task instances
- `output` - expression transforming task result into FunctionOutput

**Key Files:**
- [objectiveai-rs/src/functions/expression/](objectiveai/objectiveai-rs/src/functions/expression/)

---

## Package Details

### objectiveai-rs (Rust SDK)

**Crate:** `objectiveai` on crates.io
**Version:** 0.1.5

**Capabilities:**
1. Data structures and validation
2. Deterministic ID computation (XXHash3-128, base62 encoded)
3. Client-side Function compilation (JMESPath and Starlark expression evaluation)
4. HTTP client (optional `http` feature, enabled by default)

**Key Modules:**
- `auth/` - API key authentication
- `chat/completions/` - Chat request/response types
- `vector/completions/` - Vector completion types, votes, scores
- `ensemble/` - Ensemble validation and ID computation
- `ensemble_llm/` - Ensemble LLM configuration and validation
- `functions/` - Function definitions, tasks, profiles, expressions
- `http/` - HTTP client (feature-gated)

**Key Files:**
- [objectiveai-rs/src/lib.rs](objectiveai/objectiveai-rs/src/lib.rs)
- [objectiveai-rs/Cargo.toml](objectiveai/objectiveai-rs/Cargo.toml)

### objectiveai-api (API Server)

**Crate:** `objectiveai-api` on crates.io
**Version:** 0.1.5

Self-hostable API server. Can be run locally or imported as a library to build custom servers.

**Modules:**
- `auth/` - Authentication client
- `chat/completions/` - Chat completions with backoff and streaming
- `vector/completions/` - Vector completions orchestration, probabilistic voting, caching
- `functions/` - Function execution, flattening, Profile computations
- `ensemble/` and `ensemble_llm/` - Fetching and caching
- `ctx/` - Request context for dependency injection (enables BYOK)

**API Endpoints:**
- `POST /chat/completions` - Create chat completion
- `POST /vector/completions` - Create vector completion
- `POST /functions/{owner}/{repo}` - Execute remote function
- `POST /functions/profiles/compute` - Train a profile

**Running locally:**
```bash
cd objectiveai-api
OPENROUTER_API_KEY=sk-or-... cargo run --release
```

**Key Files:**
- [objectiveai-api/src/lib.rs](objectiveai/objectiveai-api/src/lib.rs)
- [objectiveai-api/src/main.rs](objectiveai/objectiveai-api/src/main.rs)
- [objectiveai-api/README.md](objectiveai/objectiveai-api/README.md)

### objectiveai-js (TypeScript SDK)

**npm:** `objectiveai`
**Version:** 1.4.0

**Features:**
- TypeScript definitions with Zod schemas for runtime validation
- ESM and CommonJS support
- Type-safe request and response types for all API endpoints
- WASM bindings included for client-side validation and compilation

**Key Files:**
- [objectiveai-js/src/index.ts](objectiveai/objectiveai-js/src/index.ts)
- [objectiveai-js/src/client.ts](objectiveai/objectiveai-js/src/client.ts)
- [objectiveai-js/package.json](objectiveai/objectiveai-js/package.json)

### objectiveai-rs-wasm-js (WASM Bindings)

WebAssembly bindings for browser-based validation and compilation.

**Exported Functions:**
| Function | Description |
|----------|-------------|
| `validateEnsembleLlm(llm)` | Validate and compute Ensemble LLM ID |
| `validateEnsemble(ensemble)` | Validate and compute Ensemble ID |
| `compileFunctionTasks(function, input)` | Compile tasks client-side |
| `compileFunctionOutputLength(function, input)` | Compute expected output length |
| `compileFunctionInputSplit(function, input)` | Split input for strategies like Swiss System |
| `compileFunctionInputMerge(function, inputs)` | Merge split inputs back |
| `promptId(prompt)` | Compute content-addressed ID for chat messages |
| `toolsId(tools)` | Compute content-addressed ID for tools array |
| `vectorResponseId(response)` | Compute content-addressed ID for response option |

**Key Files:**
- [objectiveai-rs-wasm-js/src/lib.rs](objectiveai/objectiveai-rs-wasm-js/src/lib.rs)
- [objectiveai-rs-wasm-js/README.md](objectiveai/objectiveai-rs-wasm-js/README.md)

### objectiveai-function-agent-js (Function Agent SDK)

**npm:** `@objectiveai/function-agent`
**Version:** 0.1.0

SDK for building and executing ObjectiveAI function agents. Integrates with Claude Agent SDK.

**Exports:**
- `Claude` - Claude agent integration
- `GitHub` - GitHub integration for function hosting
- `init` - Initialize function agent
- `buildFunction`, `buildProfile` - Build function/profile definitions
- `runTests`, `test`, `testAsync` - Testing utilities
- `spawnApiServer`, `createLocalObjectiveAI` - Local API server

**Key Files:**
- [objectiveai-function-agent-js/src/index.ts](objectiveai/objectiveai-function-agent-js/src/index.ts)
- [objectiveai-function-agent-js/src/build.ts](objectiveai/objectiveai-function-agent-js/src/build.ts)
- [objectiveai-function-agent-js/src/test.ts](objectiveai/objectiveai-function-agent-js/src/test.ts)

---

## Design Principles

1. **Content-addressed identities** - Reproducibility via deterministic IDs (XXHash3-128)
2. **Weights separate from definitions** - Same Ensemble, different behaviors
3. **Composition** - Functions call Functions, building complex pipelines from simple parts
4. **No fine-tuning** - Learn weights over fixed models (faster, more interpretable)
5. **Cross-environment** - Same logic in Rust, Node.js, and browsers

---

## Development

**npm commands should always be run from the workspace root:**
```bash
# Good - from workspace root
npm install
npm run build --workspace=@objectiveai/function-agent
npm run build --workspace=objectiveai

# Bad - from package directory
cd objectiveai-js && npm run build
```

---

## Related Resources

- **Website:** https://objective-ai.io
- **API:** https://api.objective-ai.io
- **Discord:** https://discord.gg/gbNFHensby
- **npm:** https://www.npmjs.com/package/objectiveai
- **crates.io:** https://crates.io/crates/objectiveai

### Related Repositories

- **[objectiveai-function-workspace](https://github.com/ObjectiveAI/objectiveai-function-workspace)** - Sandbox environment for creating ObjectiveAI Functions and Profiles
- **[ObjectiveAI-claude-code-1](https://github.com/ObjectiveAI-claude-code-1)** - Autonomous Claude Code agent that invents and publishes ObjectiveAI Functions
