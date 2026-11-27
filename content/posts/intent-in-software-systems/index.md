+++
title = 'Intent in Software Systems: Notes from the Dagstuhl Working Group'
date = 2026-11-27T09:00:00+01:00
draft = false
tags = ['intent', 'requirements', 'architecture', 'ai-agents', 'specification']
summary = 'When AI agents write specifications, make design choices and produce code, how do we make sure the result still serves what people actually wanted? A summary of our group discussions on intent-driven development.'
ShowToc = true
+++

{{% callout %}}
## Key takeaways

- **Intent is more than a prompt.** It spans business, user, quality, process
  and design concerns, and it needs an owner and a context.
- **Design rationale is recorded intent.** Requirements and architecture
  knowledge already hold much of what agents need.
- **How much intent you need to capture depends on the system.** Vibe coding
  can live with vague intent. Critical systems need it explicit, precise and
  persistent.
- **Alignment has a direction.** The risk is that agents pull users towards
  their own or their provider's priorities. Specs should pull agents towards
  the user.
- **It is still an open question.** Twelve research questions, a proposed
  three-condition study, and next steps follow below.
{{% /callout %}}

AI systems increasingly generate specifications, make design decisions and
write code. That raises an old question in a new form: how do we make sure the
software that comes out still serves what people actually wanted?

Our working group at Dagstuhl spent its sessions on this question. The
direction that kept coming back was **human-centred, intent-driven
development**: making desired outcomes, and the reasons behind them, available
to both people and AI throughout the software lifecycle.

The central research problem, as we framed it:

> How can we express, preserve and validate intent without creating
> unnecessary documentation, and without letting an agent's defaults and
> provider priorities displace the user's goals?

This post summarises the discussions. The research questions are open, and the
working definition and redrawn figures are our synthesis of the whiteboards
rather than recorded group decisions.

![One-page overview of the discussion: five perspectives on intent feed requirements and architecture knowledge; the need for explicit intent grows from vibe coding to critical systems; plus the delegation loop, the alignment question, and open questions.](overview.png)

## What do we mean by intent?

We settled on a working definition:

> **Intent** is the desired outcome and underlying purpose of a stakeholder or
> actor, interpreted in a particular context and subject to relevant priorities
> and constraints.

In software engineering, intent can also explain *why* a requirement, process
or design decision exists.

The question **"whose intent, and when?"** turned out to be fundamental.
Business sponsors, users and engineers have different priorities, and those
priorities change over time. Intent therefore needs an owner, a context and a
point of applicability. It is not a single timeless statement.

![Five perspectives on intent: business (value and priorities), user (needs and outcomes), quality (expected properties), process (how work is carried out) and design (choices and rationale), all feeding into human-centred intent.](five-perspectives.png)

The five perspectives overlap. Quality goals can constrain design, business
priorities can shape process, and user needs can conflict with organisational
priorities. Intent is broader than a single prompt or a list of functions.

Two distinctions came up repeatedly:

- **Expressed vs. predicted intent.** What a stakeholder communicates is not
  the same as what a system infers. Today, much of the gap gets filled by a
  model's post-training priors.
- **Vague vs. precise intent.** Vague intent admits many solutions; precise
  intent commits to one. The interesting question is how to get precise enough
  for validation while keeping legitimate design alternatives open.

## Intent in engineering artefacts

We separated an **intent specification** (goals, process, qualities) from the
**engineering specification** used in spec-driven development (requirements,
architectural decisions, constraints). AI can help move from one to the other,
but a human validates the result against the intent.

![Intent specification flows to an engineering specification with AI support, and back via human validation. The engineering specification is realised as implementation and evidence (behaviour, tests, review), which feeds back to the intent through retained links, assumptions and decision rationale.](intent-to-realisation.png)

Much of this knowledge already has a home in classic requirements and
architecture work:

| Requirements knowledge | Architectural knowledge |
|---|---|
| Goals and qualities | Decision topic and selected decision |
| Functional and non-functional requirements | Alternatives considered |
| Constraints and domain assumptions | Rationale and consequences |

Goals and requirements inform decisions. Rationale explains why one
alternative won and which consequences were accepted. In a sense, **design
rationale *is* recorded intent**.

That raises a practical question: do specifications persist, or are they
thrown away after generation? Keeping the reasoning could help later review
and change. Whether that benefit outweighs the maintenance cost still needs
evaluating.

## Complexity changes the picture

For a quick prototype, implicit and vague intent is often fine: that is what
vibe coding is. The picture changes as systems pick up scale, multiple users,
conflicting goals, regulation, legacy code, hardware, deployment concerns, AI
components, and safety or security criticality. Change gets harder and
technical debt accumulates.

![An illustrative axis of rising complexity, criticality, difficulty of change and technical debt, running from exploratory work (rapid feedback, limited dependencies) through integrated systems (multiple users, legacy and deployment) to critical systems (safety and security, hardware and regulation).](system-contexts.png)

This axis is a qualitative illustration, not a measured scale. The underlying
proposition is that software engineering knowledge is what teams use to cope
with complexity and criticality. As AI automation expands, intent-driven
development should draw on that knowledge rather than discard it.

Why go to the trouble of making intent explicit? The boards listed several
reasons: software is mission-critical, auditing and social pressure demand
traceability, token cost and economics matter, and people have an intrinsic
need to understand what they ship.

A related point concerned skills. Engineering skills survive in teams that
build complex systems. If you spend all your time on the simple end of the
spectrum, you risk losing them.

## Whose intent wins?

The most vivid discussion was about alignment between users and agents. Here
"agent intent" is shorthand for the objectives and behavioural tendencies an
agent's actions reflect, including those of the company or provider behind
it. It does not require attributing human mental states to software.

![Three conceptual panels. Initial mismatch: the agent or provider curve and the user curve are apart. Risk of user drift: the user curve moves towards the agent. Desired agent adaptation: the agent curve moves to align with the user.](alignment.png)

The challenge we wrote on the board was: *avoid the agent moving the user's
intent towards its own.* The goal is the opposite: **write specifications that
pull the agent towards the user's intent.** That reframes alignment as a
question of whose priorities shape the resulting system, not just whether an
instruction was followed. One memorable line from the board put the incentives
bluntly: "money is the gas pedal".

Questions for evaluation:

- How can the gap between user intent and agent behaviour be expressed in
  measurable terms?
- What does the agent appear to understand, and what does it actually build?
- How stable are outcomes when the same task runs many times?

## Research agenda

We collected twelve research questions and grouped them into five themes.

**1. Why make intent explicit**

- What advantages does an explicit intent specification give?
- Which misalignments could be addressed by making knowledge or intent
  explicit?

**2. How much specification is enough**

- How much explicit intent, and of which type, does a given system need?
- We assume more SE practice is needed as systems get more complex. How do we
  show this empirically?
- How do we elicit guardrails as part of the spec? A specification can never
  be complete, but it must be *complete enough* for the risk and complexity.
- **Hypothesis:** minimal specs produce systems near the middle of the
  statistical distribution, the "most likely system". The more specifics we
  give, the further we move towards less typical systems. Is this true, and how
  would we test it?

**3. Form and lifespan of specs**

- How persistent are the artefacts? Can specs be thrown away?
- Which parts are read by humans, which by agents, and must they align?
- Which models, abstractions, languages and views do humans and agents each
  need?

**4. Human oversight and control**

- How much must humans validate the specification? Very little for simple
  systems, a lot for complex ones?
- What level of human control does each situation call for, and how do we
  convey that to the agent?

**5. SE knowledge for agents**

- Which reusable knowledge, such as architecture patterns and tactics, can
  agents apply to generate system-specific knowledge?
- What do agents need in order to use more SE knowledge, and what does that
  mean for how we design them?

These condense into four overarching questions:

- **RQ-A:** How much explicit intent and SE practice (for example, guardrails)
  does a system need, and how does that grow with its complexity and risk?
- **RQ-B:** To what degree does capturing intent prevent misalignment between
  humans and agents? How does a more specific spec move the result away from
  the "most likely system"?
- **RQ-C:** Which models, abstractions, languages and views do humans and
  agents each need for alignment?
- **RQ-D:** How much human validation of the spec, and verification of the
  outcome, does each system type call for, and how do we convey that to the
  agent?

## Possible studies

- **Conversational elicitation agents** (RQ-A). First determine the system type
  and its complexity. Then interview stakeholders at the matching depth,
  structured by the five types of intent.
- **Varying spec content** (RQ-B). Put different kinds of information into
  specs, such as SE practices, types of intent and architecture, for systems of
  different complexity, and measure the effects.
- **Three-condition comparison** (RQ-B). Run the same tasks repeatedly under
  three conditions: a brief user request, a conventional engineering
  specification, and an engineering specification linked to explicit intent
  and rationale. Candidate outcomes include goal satisfaction, constraint
  compliance, conflicts detected, unsupported assumptions, review effort,
  variation between runs, and the effort to implement a later change. Weigh
  these against the cost of creating and maintaining the intent artefacts.
- **Similarity with human baselines** (RQ-C). Ask practitioners or students to
  derive requirements from goal models, or architectures from requirements, and
  compare how similar their results are to agent output. This needs similarity
  measures.
- **Model comprehension** (RQ-C). Given a requirements or architecture model at
  different levels of abstraction, compare how well humans and agents
  understand it.
- **Representation probing** (RQ-B, RQ-C). Relate agents' internal
  representations, interactions and session transcripts to human knowledge
  captured in models.
- **Validation levels by system type** (RQ-D). Define cases of varying
  complexity and test how different levels of validation and verification
  perform for each.

## Next steps

Our next step is to turn the shared concepts into a small, testable set of
artefacts and scenarios:

1. **Agree on terminology.** Write a short glossary that separates stakeholder
   intent, inferred intent, requirements and design rationale.
2. **Define the intent artefact.** Create a lightweight template that records
   the owner, goal, context, priorities, constraints, assumptions and
   validation criteria.
3. **Connect engineering knowledge.** Work through an example that links
   intent to requirements and to a decision with alternatives, rationale and
   consequences.
4. **Elaborate the scenarios.** Turn the four whiteboard scenarios into
   complete study scenarios, with users, provider incentives, conflicts and
   observable outcomes.
5. **Pilot repeated runs.** Generate several specs and implementations for the
   same task and review them against the same intent criteria.
6. **Test persistence.** Use a change task to see whether retained intent and
   rationale help humans and agents revise the system.
