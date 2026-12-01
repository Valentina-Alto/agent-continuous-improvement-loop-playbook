# Continuous improvement for AI agents in Microsoft Foundry

An agent is not finished when it is deployed. Real users, changing data, new policies, and tool dependencies can expose gaps that were not visible during development. Continuous improvement turns those signals into measurable, reviewed changes.

**The principle: define success, observe what happens, test a fix, and prove the improvement before release.**

## Explore the playbook

**[Open the live playbook](https://valentina-alto.github.io/agent-continuous-improvement-loop-playbook/)** on GitHub Pages.

To explore it locally, open [index.html](./index.html) in a browser. It is a standalone HTML file: no installation, server, Azure subscription, or sign-in is required to explore it. External documentation links require internet access; performing the workflows in Foundry requires an appropriately configured project.

GitHub Pages publishes the repository root from `main`. The `.nojekyll` file disables template processing so the embedded evaluation examples remain unchanged. Push updates to `main` to republish the site.

The playbook includes:

- Four stages: **Establish**, **Identify**, **Optimize**, and **Validate & repeat**.
- An evaluation configuration explorer and downloadable example datasets.
- An illustrative trace investigation and interactive agent architecture.
- An optimization planning calculator, candidate comparison lab, and release checklist.

Its light-gray panels, thin white borders, blue accents, and blue-to-lavender gradients follow the supplied visual reference. The playbook's content, examples, datasets, and interactions are preserved.

## One operating model, two feedback loops

The **outer loop** learns from production. The **inner loop** experiments in isolation. Evaluation connects them, while human review controls what becomes the next baseline.

```mermaid
flowchart TD
    E["1. Establish<br/>Define success and measure a baseline"] --> P
    subgraph OUTER["Outer loop: production learning"]
        P["Run the released agent"] --> I["2. Identify<br/>Inspect traces, evaluations, and feedback"]
        I --> D["Curate failures into reviewed test cases"]
        subgraph INNER["Inner loop: isolated experimentation"]
            O["3. Optimize<br/>Propose a targeted candidate"] --> C["Compare against the baseline"]
            C --> V["4. Validate<br/>Independent holdout, regression, and safety checks"]
            V --> G{"Meets release criteria?"}
            G -->|"No: revise or reject"| O
        end
        D --> O
        G -->|"Yes"| H["Human approval and controlled release"]
        H -->|"New version becomes the baseline"| P
    end
    classDef accent fill:#e6e4ff,stroke:#140bc1,color:#171717
    class E,I,O,V,H accent
```

### 1. Establish: make success measurable

Start with the business task, not a generic model score. Select representative tasks, edge cases, and expert-reviewed expectations. Choose suitable built-in or custom evaluators and record the initial results.

Keep these concepts distinct:

| Component | Purpose |
| --- | --- |
| Dataset | The tasks or recorded interactions being evaluated. |
| Ground truth | A reviewed reference answer or expected result, when appropriate. |
| Rubric | The criteria used to assess a response. |
| Evaluator | The scoring method; it can be deterministic or AI-assisted. |
| Judge model | The model applying criteria for AI-assisted evaluation; not every evaluator needs one. |
| Baseline | Results for a pinned agent configuration, dataset, and evaluator setup. |

Version the measurement setup. Keep optimization cases separate from an independent holdout so that tuning to a benchmark is not mistaken for general improvement.

### 2. Identify: diagnose from evidence

Use traces to see the sequence of model calls, tool calls, retrieved context, timing, errors, and token usage. Combine that execution evidence with evaluation results and human annotations to identify recurring failures.

Tracing explains **what happened**; evaluation assesses **how well the agent performed**; monitoring shows **how behavior changes over time**. Agent Insights can help surface patterns, but evidence still needs review.

```mermaid
flowchart LR
    A["Agent execution<br/>Models, tools, and dependencies"] --> T["OpenTelemetry instrumentation"]
    T --> S["Azure Monitor<br/>Application Insights / Log Analytics"]
    S --> F["Foundry observability<br/>Traces and monitoring"]
    F --> R["Review evidence<br/>and evaluation results"]
    U["Human feedback"] --> R
    R --> D["Curated evaluation cases<br/>and improvement backlog"]
    classDef accent fill:#e6e4ff,stroke:#140bc1,color:#171717
    class T,F,D accent
```

This is a conceptual view, not a deployment diagram. Telemetry capture, sampling, retention, access, and evaluator configuration must be set up for your project. Traces can contain prompts, responses, and sensitive business data; review collection and access controls before enabling them.

### 3. Optimize: change the right part of the system

Fix the diagnosed cause. A missed decision rule might need better instructions; a missing policy might require retrieval changes; an incorrect tool result might require a data, permission, or implementation fix. Prompt changes cannot repair every dependency.

Foundry Agent Optimizer can generate and score candidate configurations. Available targets and workflows depend on the agent type:

- **Prompt agents:** portal optimization for supported agents without the Copilot harness; targets can include instructions, function-calling descriptions, and model selection.
- **Hosted agents:** optimizer-ready integration through Foundry Toolkit or Azure Developer CLI; supported targets can also include skills.
- Knowledge sources, tool implementations, permissions, and orchestration may require separate engineering work.

Use comparable tasks and evaluators to measure candidates. Inspect per-metric changes as well as overall scores, cost, and latency. Optimization can repeatedly invoke tools, so use read-only access or isolated test resources and credentials, even when no candidate will be released.

### 4. Validate and repeat: release evidence, not just a higher score

A highly ranked candidate is not automatically production-ready. Require independent holdout and regression tests, mandatory safety checks, acceptable cost and latency, a human owner, and a rollback plan.

After release, verify which version the application actually calls. Use continuous evaluation for supported production responses, or scheduled evaluation over recent traces or a fixed dataset. Feed newly observed failures back into the next iteration.

## What improvement should mean

Track technical measures alongside business outcomes:

| Measure | What it tells you |
| --- | --- |
| Task success, factual accuracy, groundedness | Whether the agent completes the job correctly using appropriate evidence. |
| Safety violations | Whether mandatory acceptance conditions are met; do not hide failures inside an average score. |
| Latency and cost per successful task | Whether improvements are operationally viable, including retries and relevant overhead. |
| Human intervention and rework | Whether the workflow actually saves effort. |
| Domain KPIs | Whether the released agent helps achieve the business objective. |

**Better evaluation scores are evidence of capability, not proof of realized ROI.** Measure operational outcomes and account for other factors before attributing business gains to the agent.

## Running example and boundaries

The playbook uses a **Retail Supply Chain Advisor**: operational facts from Fabric IQ and business policies from a Foundry IQ knowledge base support recommendations about availability, waste, and cold chain integrity.

For example, ordering stock solely from an inventory gap can be wrong if inbound shipments were never checked. The loop is to identify the missing check in the trace, create a reviewed test case, improve the relevant configuration or dependency, and verify both that case and unseen scenarios before release.

The retail materials, scores, trace events, and calculations are illustrative. Embedded datasets must be reviewed against the deployed sample and applicable policies before use as ground truth. Fictional SOPs are not food-safety or regulatory guidance. The playbook runs locally and does not connect to Foundry or persist its release checklist across browser sessions.

## References

### Understand and measure

- [Observability in generative AI](https://learn.microsoft.com/azure/foundry/concepts/observability) - how evaluation, monitoring, and tracing work together.
- [Evaluation in Microsoft Foundry](https://learn.microsoft.com/azure/foundry/concepts/evaluation-overview) - evaluation approaches across the lifecycle.
- [Evaluate generative AI apps in the portal](https://learn.microsoft.com/azure/foundry/how-to/evaluate-generative-ai-app) - configure and run evaluations.
- [Built-in evaluators](https://learn.microsoft.com/azure/foundry/concepts/built-in-evaluators) - select metrics that fit the task.
- [Rubric evaluators](https://learn.microsoft.com/azure/foundry/concepts/evaluation-evaluators/rubric-evaluators) - define domain-specific quality criteria.

### Observe and learn

- [Agent tracing overview](https://learn.microsoft.com/azure/foundry/observability/concepts/trace-agent-concept) - inspect execution flows.
- [Tracing and data handling](https://learn.microsoft.com/azure/foundry/observability/concepts/trace-data) - understand captured data and access considerations.
- [Agent Insights](https://learn.microsoft.com/azure/foundry/observability/how-to/agent-insights) - investigate recurring issues.
- [Create datasets from human annotations](https://learn.microsoft.com/azure/foundry/observability/how-to/human-in-the-loop-create-datasets) - turn expert feedback into evaluation assets.

### Optimize and operate

- [Agent Optimizer overview](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-optimizer-overview) - supported agents, targets, workflow, and limitations.
- [Optimize a prompt agent](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-optimize-prompt-agent) - portal optimization walkthrough.
- [Set up continuous and scheduled evaluation](https://learn.microsoft.com/azure/foundry/observability/how-to/continuous-scheduled-evaluation) - recurring production and benchmark evaluation.
- [Monitor agents dashboard](https://learn.microsoft.com/azure/foundry/observability/how-to/how-to-monitor-agents-dashboard) - operational and evaluation trends.
- [Evaluation in GitHub Actions](https://learn.microsoft.com/azure/foundry/how-to/evaluation-github-action) - integrate evaluations into release workflows.

### Sample and standards

- [Microsoft Fabric IQ ontology sample](https://github.com/microsoft/fabric-samples/tree/main/docs-samples/iq/ontology/new-experience) - public sample behind the retail scenario.
- [OpenTelemetry GenAI semantic conventions](https://github.com/open-telemetry/semantic-conventions-genai) - current home of the shared conventions for generative AI telemetry; check their stability and instrumentation support.

Product capabilities, preview status, portal labels, supported models, and regional availability evolve. Follow the current documentation for your agent type and project. This is an independent educational resource, not a Microsoft product UI or a deployment-ready solution.
