### Ilya Ivensky — building [Noemeo](https://noemeo.com)

Noemeo is an AI critique partner for photographers: it scores, compares and
discusses photos in conversation, inside the editor (Lightroom Classic) they
already use. It's local-first: photos, sessions and agent checkpoints stay on
the user's machine, and the cloud is stateless compute that runs model calls
and manages accounts.

**Architecture across 13 repositories**

| Layer | Repository | What it holds |
|---|---|---|
| Agents | `noemeo-photo-agents` | The LangGraph agents and their prompts (scoring, comparison and version judging, keywords, the conversational workspace agent), local image measurement, a stateless operation handler with a prompt-free operation contract, the photo-critique Skill, and the ground-truth set with its evaluation scripts; run by the desktop app locally and by photo-api's operation Lambda, published as wheels |
| Desktop app | `noemeo-photo` | Noemeo Workspace, the photographer's local app: a FastAPI server that drives the agents and chooses how model calls travel, local SQLite sessions and agent checkpoints, the Lightroom Classic plugin, and signed macOS packaging |
| Agent kit | [`noemeo-agent-kit`](https://github.com/ilya-at-noemeo/noemeo-agent-kit) (public) | Product-agnostic driver toolkit: pluggable LLM transport, structured output, token usage, prompt hashing, logging |
| Photo infrastructure | `noemeo-photo-infra` | Terraform `photo-api`: Lambda chat proxy to models on AWS Bedrock, Cognito-gated activation keys, usage metering, guardrails |
| Shared platform | `noemeo-infra` | Identity (Cognito), networking, generic GPU inference |
| IAM | `noemeo-iam` | Least-privilege deploy roles, GitHub Actions OIDC trust, environment separation |
| Claude Code plugin | [`noemeo-roles`](https://github.com/ilya-at-noemeo/noemeo-roles) (public) | Skills, agents and hooks used across every repo: design review against a decision log, code review, research, IAM review |
| Way of working | `agent-core` | Domain-neutral Claude Code plugin for any project, code or not: Opus plans and talks to you, a `worker` agent does bounded steps with the skills each brief names, an independent `reviewer` checks every step, and nothing leaves without its gate; one project template (rules, checks, gate, specialists) |
| PR review | `pr-reviewer` | Self-hosted CodeRabbit replacement in GitHub Actions on a Claude subscription: an independent, read-only review with severity-rated inline comments and approve/request-changes verdicts, and on-request QA that runs the change in a sandbox and tests it like a QA engineer |
| Foundations | `noemeo-foundation` | Principles and the Noemeo-wide decision log |
| Research | `noemeo-research` | Controlled studies and their reports, kept out of the product/infra repos: product-AI (image-critique benchmarks) and agent-methodology (whether a brief or role change alters what an agent delivers), with raw data immutable and provenance pinned by reference |
| Distribution | `marketplace-candidates` | Photo-critique Agent Skill packaged for Claude and Codex marketplaces |

Plus the public site [`noemeo-website`](https://github.com/ilya-at-noemeo/noemeo-website).

Most repositories are private. **Source available to employers on request:**
[ilya@noemeo.com](mailto:ilya@noemeo.com)
