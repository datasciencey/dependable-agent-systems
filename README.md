# Engineering Dependable Agentic AI

### Enabling AI systems to pursue complex goals reliably, efficiently and responsibly

**Doctoral research and hands-on workshop · Information Systems · IIM Bangalore**  
**11–15 January 2027 | Naveen Ashish**, VP & Chief Data Scientist, Elimu Informatics  
Contact: [nashish@knaitai.org](mailto:nashish@knaitai.org)

![Dependable Agentic AI — from individual capability to collective dependability](workshop-banner.webp)

[Overview](#the-workshop) · [Schedule](#schedule-at-a-glance) · [Session agenda](#sessions-and-readings) · [Project](#the-shared-project-caretrace) · [Experiments](#what-we-will-investigate) · [Tools](#ai-technologies-and-resources) · [Presentations](#project-presentations)

> **Central research question:** How can we turn powerful individual AI capabilities into dependable collective intelligence — and determine when autonomous computation is sufficient and when human judgment remains essential?

## The workshop

Generative AI has made sophisticated intellectual capabilities widely accessible. The next challenge is to organize those capabilities into systems that can pursue sustained objectives, investigate changing situations, coordinate specialized expertise, revise their understanding and determine appropriate next steps. The promise is considerable: expert attention at unprecedented scale. The difficulty is that capability alone does not confer dependability.

Human organizations have evolved a rich repertoire of methods for combining individual expertise: professional qualifications, shared knowledge, coordination mechanisms, standards, supervision and accountability. What lessons can AI systems design draw from this experience? Where must entirely new computational mechanisms be devised?

We will investigate these questions using **clinical intelligence as a realistic experimental setting**, specifically an AI companion supporting patients between clinical encounters. The building and research methods are transferable to business operations, financial analysis, scientific discovery and other knowledge-intensive applications. No medical expertise is required.

The workshop combines selected foundational and contemporary research with the construction and experimental evaluation of working AI systems. Participants will work from a common starter system, then investigate design alternatives through projects of their own.

## Learning objectives

By the end of the workshop, participants should be able to:

- **Build purposeful AI agents** that use tools, maintain evolving information and undertake autonomous investigation.
- **Combine complementary computational expertise** — foundation models, analytical methods, knowledge graphs and deductive reasoning — and understand the wider role of optimization and planning.
- **Design knowledge-driven coordination and control**, including knowledge exchange, mandatory checks, selective investigation and appropriate stopping or deferral.
- **Evaluate agentic AI scientifically** through controlled comparisons, repeatable experiments, failure analysis and measures of effectiveness, dependability, efficiency and transparency.
- **Transfer these capabilities to doctoral research**, including evidence synthesis, structured analysis of research data and investigations of new AI-enabled decision processes.

## Schedule at a glance

*Core instructional week: 11–15 January 2027. Session times will be announced separately.*

| Date | Agenda | Format |
|:---|:---|:---|
| Mon, 11 Jan | [S1–S3: From AI capability to effective agentic systems](#monday-11-january--from-ai-capability-to-effective-agentic-systems) | Full day · ~6 instructional hours + breaks |
| Tue, 12 Jan | [S4–S6: Shared knowledge, computational expertise and intelligent control](#tuesday-12-january--shared-knowledge-computational-expertise-and-intelligent-control) | Full day · ~6 instructional hours + breaks |
| Wed, 13 Jan | [S7: Project laboratory — integrating expertise](#wednesday-13-january--project-laboratory) | Short session |
| Thu, 14 Jan | [S8: Autonomy, dependable decisions and the human role](#thursday-14-january--autonomy-dependable-decisions-and-the-human-role) | Short session |
| Fri, 15 Jan | [S9: Designing the experiments](#friday-15-january--designing-the-experiments) | Short session |

**Core week — Learn, build and investigate.** Guided lectures, demonstrations and hands-on development establish the intellectual and computational foundations.


## Sessions and readings

Readings are selective. The items listed as foundational introduce an intellectual idea; contemporary work shows how related problems arise in today's AI systems. Slides, lecture notes and practical materials will be added here as they become available.

### Monday, 11 January — From AI capability to effective agentic systems

#### S1 · What makes an intelligent team dependable?

- From language models to tool-using agents and persistent objectives.
- What human teams and organizations teach us about specialization, coordination and dependable collective performance.
- Agent responsibilities, individual capabilities, collective behavior, and the distinction between autonomy and authority.
- Composite intelligence: generative, analytical, relational, logical and goal-directed capabilities; when a specialist should be a tool rather than a separate agent.

**Selected reading**

- Hackman, J. R. (2002). [*Leading teams: Setting the stage for great performances*](https://books.google.com/books/about/Leading_Teams.html?id=wkgxCgAAQBAJ). Harvard Business School Press. — Why establishing conditions for effective teamwork matters more than continual intervention.
- Mintzberg, H. (1980). [Structure in 5's: A synthesis of the research on organization design](https://doi.org/10.1287/mnsc.26.3.322). *Management Science*. — Mechanisms for coordinating specialized work.
- Kim et al. (2025; revised 2026). [Towards a science of scaling agent systems](https://arxiv.org/abs/2512.08296). — Contemporary evidence on when multi-agent organization helps or hurts. Review the main experiments rather than all technical detail.

#### S2 · Building a capable agent: models, tools and an evolving situation

- Introduce CareTrace and work through a simulated patient trajectory.
- Foundation models, reasoning models and compact local models; tool calling and structured outputs.
- Agent control loops, observable state, memory, and permitted actions.
- Guided build: run and inspect a strong single-agent companion; trace its tool calls and responses to new events.

**Selected reading and practical documentation**

- Yao, S., Shinn, N., Razavi, P., & Narasimhan, K. (2024). [τ-bench: A benchmark for tool-agent-user interaction in real-world domains](https://arxiv.org/abs/2406.12045). — Evaluating agents that must interact with users, tools and explicit policies.
- [OpenAI function calling](https://developers.openai.com/api/docs/guides/function-calling) · [Ollama tool calling](https://docs.ollama.com/capabilities/tool-calling).

#### S3 · Establishing a baseline and observing failure

- What makes a baseline meaningful? Comparable knowledge, tools, objectives and resource limits.
- Examine missed follow-ups, inconsistent behavior, unsupported hypotheses and unnecessary investigation.
- Guided build: run the baseline on multiple synthetic trajectories; inspect traces, intermediate state and outcomes.
- Separate task success from reliability, computational effort and compliance with the supplied protocol.

**Selected reading and practical documentation**

- Kapoor, S., Stroebl, B., Siegel, Z. S., Nadgir, N., & Narayanan, A. (2024). [AI agents that matter](https://arxiv.org/abs/2407.01502). — Rigorous, cost-aware and reproducible agent evaluation.
- [Inspect AI tutorial](https://inspect.aisi.org.uk/tutorial.html).

**Day 1 outcome:** A functioning baseline companion, a shared understanding of its architecture, and initial evidence about its strengths and limitations.

### Tuesday, 12 January — Shared knowledge, computational expertise and intelligent control

#### S4 · Knowledge as the connective tissue of intelligence

- What needs to be shared? Observations, facts, hypotheses, provenance, obligations and dependencies.
- Structured knowledge versus conversational memory; semantic representation, uncertainty and revision.
- Distributed knowledge and the problems of exchanging it across specialist boundaries.
- Guided build: represent evolving patient knowledge in a small graph, query it and revise a finding when its supporting evidence changes.

**Selected reading**

- Carlile, P. R. (2004). [Transferring, translating, and transforming: An integrative framework for managing knowledge across boundaries](https://doi.org/10.1287/orsc.1040.0094). *Organization Science*. — Why exchanging data is not enough when specialists interpret knowledge differently.
- Hutchins, E. (1995). [*Cognition in the wild*](https://mitpress.mit.edu/9780262581462/cognition-in-the-wild/). MIT Press. — Cognition distributed across people, artifacts and representations.
- Wu, D., et al. (2024). [LongMemEval: Benchmarking chat assistants on long-term interactive memory](https://arxiv.org/abs/2410.10813). — Temporal reasoning, updating knowledge and abstention.

#### S5 · Enriching agents with genuine computational expertise

- Where language models excel, and where specialized analytical or symbolic methods offer distinct advantages.
- Graph-based investigation; longitudinal numerical analysis; explicit facts, rules and deductive inference in Datalog.
- How a shared knowledge representation becomes an input to a specialist computational engine.
- Guided build: add graph queries, a numerical expert and a deductive protocol checker to the companion. Compare their findings with unconstrained model inference.
- Overview only: formal verification, constraint satisfaction, optimization and classical planning.

**Selected reading and practical documentation**

- Chen, Y., Hao, Y., Liu, Y., Zhang, Y., & Fan, C. (2025). [CodeSteer: Symbolic-augmented language models via code/text guidance](https://proceedings.mlr.press/v267/chen25x.html). *ICML*. — Contemporary evidence for combining language models with symbolic computation.
- [RDFLib/SPARQL](https://rdflib.readthedocs.io/en/stable/intro_to_sparql/) · [pyDatalog](https://github.com/pcarbonn/pyDatalog) · [Soufflé tutorial](https://souffle-lang.github.io/tutorial).

#### S6 · Intelligence that directs its own work

- Blackboard architectures: independent computational experts operating on a common understanding of a problem.
- From fixed workflows to a computational agenda that evolves as new knowledge arrives.
- Prescriptive control (required checks), reactive control (new events) and deliberative control (optional investigations).
- Metareasoning: which computations are obligatory, which are worth their cost, and when to stop?
- Guided walkthrough: assemble a small knowledge-driven control loop. Explore centralized and distributed responsibilities without requiring a full multi-agent framework.

**Selected reading**

- Hayes-Roth, B. (1985). [A blackboard architecture for control](https://doi.org/10.1016/0004-3702(85)90063-3). *Artificial Intelligence*. — Foundational work on knowledge-driven coordination and control.
- Russell, S. J., & Wefald, E. H. (1991). [Principles of metareasoning](https://doi.org/10.1016/0004-3702(91)90015-C). *Artificial Intelligence*. — A principled account of deciding which computations to perform.
- De Sabbata, C. N., Sumers, T. R., & Griffiths, T. L. (2024). [Rational metareasoning for large language models](https://arxiv.org/abs/2410.05563). — A contemporary application of the value of computation to selective reasoning.

**Day 2 outcome:** A running companion enhanced with structured knowledge and specialist computation, together with an initial understanding of knowledge-driven control.

### Wednesday, 13 January — Project laboratory

#### S7 · Integrating expertise and formulating an investigation

- Consolidate the Stage 2 system; inspect how its experts consume and contribute knowledge.
- Introduce individual or small-team project choices and define one testable hypothesis.
- Guided development: exercise a scenario containing conflicting or revised evidence.
- Decide which mechanism, model or architecture to change and what must remain fixed.

**Reference:** Chen et al. (2025), [CodeSteer](https://proceedings.mlr.press/v267/chen25x.html) — revisit the experimental approach to combining different computational methods.

**Milestone:** A working project configuration and a focused comparison to pursue.

### Thursday, 14 January — Autonomy, dependable decisions and the human role

#### S8 · Where, when and why is human oversight necessary?

- Computational autonomy versus authority to take consequential actions.
- Shared knowledge, explicit obligations and admissibility of conclusions; persistent uncertainty and escalation.
- Compare fixed, wholly model-directed and knowledge-governed control on the same evolving scenario.
- Investigate cases where independent checks can resolve failures, and cases where human input or authority remains indispensable.
- Optional extension: compare one controller with multiple cooperating computational expert agents.

**Selected reading**

- Russell & Wefald (1991), [Principles of metareasoning](https://doi.org/10.1016/0004-3702(91)90015-C) — revisit the stopping and computation-selection problem.
- Stasser, G., & Titus, W. (1985). [Pooling of unshared information in group decision making](https://doi.org/10.1037/0022-3514.48.6.1467). *Journal of Personality and Social Psychology*. — Why discussion alone does not guarantee that distributed evidence gets used.

- Parasuraman, R., Sheridan, T. B., & Wickens, C. D. (2000). [A model for types and levels of human interaction with automation](https://doi.org/10.1109/3468.844354). *IEEE Transactions on Systems, Man, and Cybernetics—Part A*. — Which functions warrant automation, to what extent, and with what consequences for human oversight.

**Milestone:** Identify an autonomous capability and an explicit boundary at which the system must check, defer or escalate.

### Friday, 15 January — Designing the experiments

#### S9 · From a working system to credible empirical evidence

- Operationalize the hypothesis; design comparisons against a strong baseline.
- Separate development from held-out trajectories; run repeated trials and preserve execution traces.
- Measure correctness, reliability, knowledge revision, efficiency and policy compliance.
- Examine false escalations and missed escalations, along with unresolved uncertainties.
- Finalize the experimental plan and discuss how the same methodology could support doctoral research in another domain.

**Selected reading**

- Kapoor et al. (2024), [AI agents that matter](https://arxiv.org/abs/2407.01502).
- Yao et al. (2024), [τ-bench](https://arxiv.org/abs/2406.12045).

**Milestone:** An experimental protocol ready for independent project work.

---

## The shared project: CareTrace

### An intelligent companion between clinical encounters

Patients managing chronic conditions must make everyday decisions about medication routines, lifestyle and well-being. A care team cannot continuously follow every patient's situation. Imagine an AI companion that can carry out some of this intellectual work: follow evolving information, ask pertinent questions, investigate gaps, identify appropriate follow-up and prepare a useful evidence-linked account for a care team.

CareTrace provides a compact, realistic laboratory for the core AI problems. We will use simulated patients with persistently elevated blood pressure, synthetic longitudinal observations and supplied reference facts and follow-up rules. The task is supportive care and coordination, **not diagnosis, medication changes or autonomous clinical treatment**.

### The envisioned companion

```mermaid
flowchart LR
    P([Patient / simulated participant]) <--> C[Conversation and follow-up agent]
    C <--> K[(Shared evolving knowledge)]
    M[Monitoring and analytical expert] <--> K
    R[Graph and deductive knowledge expert] <--> K
    A[Knowledge-driven agenda and checks] <--> K
    A -->|Evidence and authorized escalation| H([Human care team / simulated reviewer])
    H -->|Clarification or decision| K
```

*Illustrative target architecture, not a required decomposition into separate agents. The workshop tests whether multiple computational experts and explicit coordination improve on a strong single-agent design.*

### Three stages of increasing capability

| Stage | What the system does | What we investigate |
|:---|:---|:---|
| **1. A strong tool-using agent** | Interprets observations, maintains memory, queries records, asks questions and proposes appropriate follow-up. | How far can a capable frontier model take us? Where do errors or inconsistencies arise? |
| **2. Composite computational intelligence** | Adds graph-based investigation, numerical trend analysis and Datalog deduction over supplied protocol rules. | When does specialized computation complement or outperform model-based inference? |
| **3. Knowledge-governed agentic intelligence** | Maintains shared knowledge, selects required checks and optional investigations, revises findings and adjudicates proposed actions. | Can intelligent control and knowledge exchange yield better collective behavior, including appropriately bounded autonomy? |

The common starter scaffold will introduce these capabilities incrementally. Participants will not be expected to build every component or integrate every framework from scratch. The core project focuses on generative, analytical, relational and logical expertise; planning and optimization are optional extensions.

## What we will investigate

Two overarching propositions guide the projects: **intelligence can benefit from composition of different computational competencies**, and **intelligent systems can benefit from principled control of their own computational work**. These are hypotheses for testing, not assumptions of superiority.

Each participant or small team chooses a tractable investigation:

| Investigation | Example comparison |
|:---|:---|
| Model selection | Frontier model throughout vs. a compact local model for selected tasks |
| Shared knowledge | Conversational memory vs. an explicit, source-linked and revisable knowledge state |
| Computational specialization | Model-based inference vs. numerical, graph or deductive experts |
| Coordination and metareasoning | Fixed checks or model-selected actions vs. required checks with selective optional investigation |
| Dependable autonomy | Different checking, stopping and escalation policies; when human input is necessary |

A single strong agent remains a meaningful baseline. A more elaborate architecture is worthwhile only if its benefits justify its complexity.

### How results will be evaluated

All teams use comparable scenario inputs, reference facts and supplied rules; document model settings and resource budgets; and evaluate on held-out trajectories using repeatable runs. The common evaluation environment will support metrics such as:

| Dimension | Evidence and measures |
|:---|:---|
| Effectiveness | Task success; accuracy of findings; evidence-supported claims |
| Reliability | Repeated-run success; variance across runs; appropriate revision following corrected facts |
| Efficiency | Tool/model calls, redundant investigations, latency and estimated inference cost |
| Governance | Required-check coverage, unsupported conclusions, policy violations |
| Human oversight | Missed and unnecessary escalations, unresolved cases, and workload referred to a simulated human reviewer |

The experiment may favor simpler systems in some circumstances. Negative or mixed findings are valuable where they illuminate the strengths and limitations of a design. The results constitute AI systems research, not clinical validation.

## AI technologies and resources

We will work deeply with a **small, selected subset** of modern AI technologies. The links below are useful starting points for exploring the wider technical landscape.

| Area | Purpose | Representative resources |
|:---|:---|:---|
| Foundation models | Interpret reports, extract knowledge, choose and invoke tools; examine frontier vs. compact local models. | [OpenAI tool calling](https://developers.openai.com/api/docs/guides/function-calling), [Claude tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview), [Ollama](https://ollama.com/), [Qwen3](https://ollama.com/library/qwen3) |
| Structured knowledge | Represent entities, relationships and evidence; query and revise shared knowledge. | [RDFLib/SPARQL](https://rdflib.readthedocs.io/en/stable/intro_to_sparql/), [Neo4j/Cypher](https://neo4j.com/docs/cypher-manual/current/introduction/), [SNOMED CT](https://docs.snomed.org/snomed-ct-practical-guides/snomed-ct-data-analytics-guide/4-snomed-ct-overview), [LOINC](https://loinc.org/start) |
| Analytical and logical expertise | Calculate trends with supplied routines and derive required checks from explicit Datalog rules. | [pyDatalog](https://github.com/pcarbonn/pyDatalog), [Soufflé](https://souffle-lang.github.io/tutorial) |
| Agentic coordination | Organize state, tool invocation, shared findings and knowledge-driven computational agendas. | [LangGraph](https://docs.langchain.com/oss/python/langgraph/overview), [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/quickstart/); a small BB1-inspired controller in the starter scaffold |
| Experimentation and evaluation | Execute reproducible scenarios, examine traces and score model and system outcomes. | [Inspect AI](https://inspect.aisi.org.uk/tutorial.html) |

**Beyond the core build:** [Z3](https://microsoft.github.io/z3guide/), [OR-Tools](https://developers.google.com/optimization/cp/cp_solver) and [Unified Planning](https://unified-planning.readthedocs.io/en/latest/) illustrate additional rigorous computational capabilities. These are not required installations.

## Project presentations

*Project follow-up and presentation dates will be announced separately.*

The eventual project presentation is a small research symposium, not a competition for the most elaborate software. Each individual or team will present:

1. **The question:** What hypothesis did you investigate and why does it matter?
2. **The system:** A working prototype, including the specific design variation studied.
3. **The evidence:** Comparable experiments, measured results and at least one revealing success or failure trace.
4. **The implications:** What did you learn about AI system design, dependability and human involvement? How might this transfer to your doctoral research?

Participants will leave with reusable code, practical experience with contemporary AI tools and a principled methodology for designing and empirically investigating agentic systems.

---

*Lecture slides, project scaffold, setup instructions and experimental data will be added to the course repository as they become available.*
