### Hi, I'm Sourabh 👋

**Principal Cloud Operations Engineer · 14+ years in DevOps and SRE · building AI platform infrastructure**

I build platforms that many teams share safely: AWS multi-account foundations, EKS, Terraform module libraries, GitOps with ArgoCD, and, more and more, the infrastructure that puts LLMs behind the same controls as everything else.

Everything here is original, generic work written on my own time. No employer's code, names or systems appear in any repository.

---

#### 🧭 Start here

| If you have… | Look at |
|---|---|
| **2 minutes** | [`ai-infra-projects/gateway`](https://github.com/guhasourav1990-art/ai-infra-projects/tree/main/gateway): a working LLM gateway with team tokens, token budgets, failover, cache, secret blocking and cost per team. `docker compose up` |
| **10 minutes** | [`platform-architecture`](https://github.com/guhasourav1990-art/platform-architecture): three reference architectures with decision records, failure modes and a designed-versus-done snapshot |
| **30 minutes** | The platform below, repo by repo |

#### 🏗️ One platform, split by owner

```mermaid
flowchart LR
    LZ["aws-landing-zone<br/>accounts · shared VPC · state"] --> LIVE["infra-live<br/>platform clusters · registry"]
    MOD["terraform-modules<br/>versioned, tested"] --> LIVE
    MOD --> PROD["example-product<br/>a team's stack"]
    WF["platform-workflows<br/>shared pipelines · OIDC"] --> PROD
    LIVE --> ARGO["argocd-platform<br/>hub per environment"]
    ARGO --> APPS["gitops-apps<br/>Kustomize overlays"]
    GW["ai-infra-projects<br/>LLM gateway"] -.-> APPS
```

| Repository | What it is | State |
|---|---|---|
| [terraform-modules](https://github.com/guhasourav1990-art/terraform-modules) | Contract-first module library: network, EKS, identity federation, secrets, storage, registry, queue, database | Tests with a mocked provider, in CI |
| [aws-landing-zone](https://github.com/guhasourav1990-art/aws-landing-zone) | Organization, shared VPC, state backend, guardrails | Tests and checkov, in CI |
| [platform-workflows](https://github.com/guhasourav1990-art/platform-workflows) | Reusable GitHub Actions: plan/apply with OIDC, build-sign-promote, GitOps bump | actionlint, in CI |
| [argocd-platform](https://github.com/guhasourav1990-art/argocd-platform) | Hub ArgoCD per environment, ApplicationSets, pinned add-ons | Rendered and checked in CI |
| [gitops-apps](https://github.com/guhasourav1990-art/gitops-apps) | Base and overlays per environment, digest-pinned images | Rendered and policy-scanned in CI |
| [infra-live](https://github.com/guhasourav1990-art/infra-live) · [example-product](https://github.com/guhasourav1990-art/example-product) | How the platform team and a product team consume the modules | Validated; tested with mocks |
| [ai-infra-projects](https://github.com/guhasourav1990-art/ai-infra-projects) | Working LLM gateway, plus guides for serving, GPU fair share, guardrails, eval-gated rollout | Gateway built and tested; guides written |
| [system-design](https://github.com/guhasourav1990-art/system-design) | Worked designs with estimates, trade-offs and failure modes | Written |

Status words are deliberate. Nothing here is claimed as deployed to a real cloud account unless it says so.

#### 🧰 Stack

AWS (EKS, IAM, VPC, MSK, Route 53) · Kubernetes · Terraform · ArgoCD · Helm · Kustomize · GitHub Actions · Prometheus and Grafana · Kafka · Python · LLM serving (vLLM, Ollama)

#### 📫 Contact

[LinkedIn](https://www.linkedin.com/in/sourabh-guha-461056103)
