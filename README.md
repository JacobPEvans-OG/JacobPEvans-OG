<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=40&duration=2200&pause=900&color=4FB3A9&center=true&vCenter=true&repeat=true&width=800&height=80&lines=AI+Automation+Engineer;Agentic+Workflow+Builder;Observability+%2B+SIEM+Architect;AI+Governance+as+Code;Claude+Whisperer;Model+Wrangler;Toil+Terminator;Nix+Evangelist;Reef+Keeper" alt="Rotating taglines: AI Automation Engineer, Agentic Workflow Builder, Observability and SIEM Architect, AI Governance as Code, Claude Whisperer, Model Wrangler, Toil Terminator, Nix Evangelist, Reef Keeper" />
</div>

<div align="center">

**AI Automation Engineer · Splunk and Cribl Professional Services Consultant**\
I build software factories: AI agents do the work, and guardrails, evals, and telemetry make it safe to trust.

</div>

<p align="center">
  <a href="https://www.linkedin.com/in/JacobPaulEvans/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn" height="36" /></a>
  <a href="https://docs.jacobpevans.com"><img src="https://img.shields.io/badge/Architecture_Docs-2F7E78?style=for-the-badge" alt="Architecture documentation" height="36" /></a>
  <a href="https://jacobpevans.github.io/repo-graph/"><img src="https://img.shields.io/badge/Repository_Map-C25638?style=for-the-badge" alt="Repository map" height="36" /></a>
</p>

<p align="center">
  <a href="https://jacobpevans.github.io/repo-graph/">
    <img src="https://jacobpevans.github.io/repo-graph/preview.png" alt="Map of my public repositories, grouped by area, with lines from each group to the ones that depend on it" width="900" /></a>
</p>

<div align="center">

*My public repositories and how they depend on each other. Click to explore.*

</div>

---

### What I Do

- 🤖 **Agentic AI engineering:** multi-agent orchestration, sub-agents, agent skills, hooks, and Model Context Protocol (MCP) servers across **Claude Code, Codex, and Antigravity (agy)**
- 🛡️ **AI governance and guardrails:** permission policies as code, sandboxed agents, human-in-the-loop approvals, independent AI review, and short-lived credentials
- 📈 **AI observability:** OpenTelemetry (OTel) traces, transcripts, token usage, and cost from AI coding tools, sent through Cribl to Splunk
- 🔎 **SIEM and security data:** Splunk and Cribl architecture, detection engineering, and pipelines that cut ingest volume by 30-50% while improving security posture
- 🧠 **LLM platforms:** model routing, evals, benchmarks, prompt and context engineering, retrieval-augmented generation (RAG), and self-hosted inference on vLLM and MLX
- 🏗️ **Platform engineering:** OpenTofu/Terraform, Ansible, Nix, and GitHub Actions, with everything rebuilt from code

### Selected Work

| Project | What it shows |
| --- | --- |
| [Claude Code plugins](https://github.com/JacobPEvans-ai/claude-code-plugins) and [agent skills](https://github.com/jpe-ai-agents/agent-skills) | Reusable agent workflows for pull requests, delegation, and operations |
| [AI CLI permissions](https://github.com/JacobPEvans-ai/ai-cli-permissions) | AI governance: one validated permission policy, rendered for each AI coding tool |
| [Agent sandbox](https://github.com/jpe-nix/nix-agent-sandbox) | Controlled isolation for autonomous coding agents |
| [AI pull request review](https://github.com/JacobPEvans/.github-ai) | Reusable GitHub Actions workflows for AI code review and agent automation |
| [LLM prompt evals](https://github.com/JacobPEvans-ai/llm-prompt-evals) and [MLX benchmarks](https://github.com/JacobPEvans-ai/mlx-benchmarks) | Repeatable tests for prompts and models |
| [Claude Code telemetry](https://github.com/vct-cribl/cc-edge-claude-code-otel) and [Codex telemetry](https://github.com/jpe-cribl/cc-edge-codex-io) | Cribl packs that make AI coding agents observable |
| [Nix AI toolkit](https://github.com/jpe-nix/nix-ai) | Claude, Gemini, Copilot, and 15+ MCP servers from one flake |
| [Bedrock AI assistant](https://github.com/JacobPEvans/tofu-aws-bedrock) | A serverless generative AI API on AWS, deployed with OpenTofu |

### The Software Factory

"Software factory" can sound like a code mill: more output, less care. I mean it the way a good manufacturer does.

- **Standard parts:** shared workflows, modules, skills, and prompts, versioned and reused instead of rewritten
- **A check at every station:** permissions, tests, evals, policy, and AI review by a different model than the one that wrote the code
- **Full traceability:** agent sessions leave telemetry, so I can see what they did and what it cost
- **People in charge:** humans decide what gets built, set the rules, and keep the big calls, such as major releases

A goal goes in, and a tested, reviewed, traceable change comes out. The speed comes from the checks, not from skipping them.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#4FB3A9','primaryTextColor':'#0B1D2A','primaryBorderColor':'#2F7E78','lineColor':'#E06B4A','clusterBkg':'transparent','clusterBorder':'#4FB3A9','fontSize':'16px'}}}%%
flowchart LR
  subgraph Human["Human"]
    direction TB
    H1(["Goal"])
    H2(["Rules and key decisions"])
  end
  subgraph AI["AI agents"]
    direction TB
    A1(["Plan and route"])
    A2(["Claude / Codex / agy"])
    A3(["Second-model review"])
  end
  subgraph Auto["Guardrails"]
    direction TB
    T1(["Sandbox and permissions"])
    T2(["Tests, evals, policy"])
    T3(["Ship and observe"])
  end
  H1 --> A1 --> T1 --> A2 --> T2 --> A3 --> T3
  T3 -.-> H2 -.-> H1

  classDef human fill:#4FB3A9,stroke:#2F7E78,stroke-width:2px,color:#0B1D2A
  classDef ai fill:#E06B4A,stroke:#C25638,stroke-width:2px,color:#0B1D2A
  classDef auto fill:#2F7E78,stroke:#4FB3A9,stroke-width:2px,color:#F4EFE6

  class H1,H2 human
  class A1,A2,A3 ai
  class T1,T2,T3 auto

  linkStyle default stroke:#E06B4A,stroke-width:3px
```

<p align="center">
  <a href="https://xkcd.com/1319/">
    <img src="https://imgs.xkcd.com/comics/automation.png" alt="XKCD comic 1319: a chart of time spent on a task compared with time spent automating it, where the automation ends up taking longer than the task" width="400" /></a>
</p>

<div align="center">

*I have read this one. I automated it anyway.*

</div>

### The Stack: A Small Enterprise, Run by One Person

My home lab has what a small business would expect from its IT department, all self-hosted and managed as code:

| Function | What runs |
| --- | --- |
| **Security** | Single sign-on, secrets management with short-lived credentials, SIEM, and alerting |
| **Operations** | Virtualization cluster, monitoring, dashboards, incident tickets, and backups |
| **Engineering** | CI/CD runners, infrastructure pipelines, automated releases, and policy checks |
| **AI** | Model serving, an LLM router, agent sandboxes, evals, and cost tracking |
| **Business apps** | Customer relationship management (CRM), project tracking, asset inventory, and documentation |

It is where I prove a pattern under real use before I recommend it to a client.

### Toolbox

<p align="center">
  <img src="https://img.shields.io/badge/Claude_Code-CC785C?style=for-the-badge&logo=claude&logoColor=white" alt="Claude Code" />
  <img src="https://img.shields.io/badge/Codex-1F2937?style=for-the-badge" alt="Codex" />
  <img src="https://img.shields.io/badge/Antigravity-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Antigravity" />
  <img src="https://img.shields.io/badge/MCP-2F7E78?style=for-the-badge&logo=modelcontextprotocol&logoColor=white" alt="Model Context Protocol" />
  <img src="https://img.shields.io/badge/vLLM-1F2937?style=for-the-badge" alt="vLLM" />
  <img src="https://img.shields.io/badge/MLX-1F2937?style=for-the-badge&logo=apple&logoColor=white" alt="MLX" />
  <img src="https://img.shields.io/badge/OpenTelemetry-4B5563?style=for-the-badge&logo=opentelemetry&logoColor=white" alt="OpenTelemetry" />
  <img src="https://img.shields.io/badge/Splunk-1F2937?style=for-the-badge&logo=splunk&logoColor=white" alt="Splunk" />
  <img src="https://img.shields.io/badge/Cribl-0891B2?style=for-the-badge" alt="Cribl" />
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=nix,terraform,ansible,docker,kubernetes,githubactions,aws,gcp,azure,cloudflare,linux,py,bash,go,ts&perline=15" alt="Nix, Terraform, Ansible, Docker, Kubernetes, GitHub Actions, AWS, GCP, Azure, Cloudflare, Linux, Python, Bash, Go, TypeScript" />
</p>

### About Me

By day I design SIEM platforms and data pipelines for security teams. By night I automate myself out of a job.

- 🐠 **Reef:** a 75-gallon saltwater tank whose fish have better SLOs than most production systems
- 🤿 **Away from the keyboard:** scuba diving (San Pedro, Belize is my happy place), snowboarding, hiking, and running
