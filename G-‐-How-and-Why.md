# Vibe Coding: A Limited-Time Case Study of a Full Process
Start of experiment, July 11, 2026
Created on Monday, August 03, 2026
Dates are important because even during this short project we saw the very rapid evolutions of the technics at stake.

This document is not written by an expert—quite the opposite, in fact. It is an experiential report on a pure vibe coding session.

## Context

Many contradictory claims are being made regarding security, code quality, and the risks surrounding this production method. Between marketing, self-promotion, and articles written entirely by AI, it is quite difficult to evaluate the true potential and reach of the technologies at play.

The only way to see things clearly and form your own opinion is to put it into practice. This document is the report of that experiment. For it to be thorough, **I needed to have no prior knowledge of either the programming language or the application domain**. In this way, I ensured that I would neither write nor correct a single line of code, adhering to the pure definition of vibe coding. I only convey intent and describe the behaviors to be observed in the final product.

## Definition of Vibe Coding

The term was introduced by Andrej Karpathy in February 2025. It refers to programming by intent, exclusively through prompts. The person conveying their intentions via prompts does not systematically understand or intervene in the code produced by artificial intelligence, focusing solely on the consistency of the outcome. (Source: Wikipedia)

## Where I'm Coming From

This matters because it forms part of the production conditions. I have experience with code as a data scientist. I have worked on the vendor side, but on prototyping and consulting. I am by no means a software engineer or architect. I have knowledge in the field, but it is declarative: I lack both the extensive knowledge and the reflexes forged by experience in those two professions.

## Objectives

* Obtain a reusable framework (core program, user interface [UI]). Once the architecture is established, it should be adaptable to other projects to reduce costs. The goal is to amortize the initial investment.
* The initial domain chosen: sound. We will therefore create a sonic laboratory.
* The final product must be a lightweight client so it can easily be ported to a web-based model if needed.
* It must run on a standard workstation with a minimum of 8 GB of RAM.

## Domain Choice

Why sound?

* An unfamiliar domain;
* Involves artistic elements, allowing for bold choices;
* Involves scientific elements, making it sufficiently complex;
* When coding blindly, being able to *hear* a bug can be helpful;

Also, because I know the first crêpe is always a flop, but absolutely necessary.


These characteristics make it a great candidate for testing the final product's robustness and the limits of the architecture:

* What works?
* What doesn't work?
* Why?

## The Market

Looking into existing applications and user requests on forums:

Many applications are emerging in this space, mostly online and paid, relying on open-source (and thus fundamentally free) libraries wrapped in UI shells that can now be built very quickly.

There are, of course, legacy applications for standard effects (like Audacity). You can also find numerous experimental libraries (Magenta), or even dedicated programming languages (SuperCollider).

The closest free alternative is "Pure Data", though it remains highly technical and experimental.

Humanity is apparently trying to make music out of absolutely everything imaginable (fractals, random neural networks, cellular automata...).

However, an open-source, free, and extensible tool that lets users combine simple copy/paste workflows, basic AI, and experimental random sound generation techniques without writing domain-specific code is much rarer.

To be frank, after searching, I found nothing that satisfied my needs.

## UI Choice

The operating model will be visual programming—specifically, a node-based (box and arrow) diagram system.

<img width="936" height="399" alt="image" src="https://github.com/user-attachments/assets/772fe8f4-d081-45dc-9cd9-12c261ef0daa" />

### Why this choice?

* Adaptive flexibility: The interface can easily be ported to many other domains. For instance, the main menus are: Inputs, Processing, Outputs.
* Visual separation: It cleanly separates the underlying architecture from the individual features. Because features appear as visible blocks, it highlights what becomes critical in this coding methodology: functional specifications and acceptance testing. This is also important for cost control: high-end LLMs aren't needed to code the individual building blocks—they are only used for the core architecture.
* Promotes creativity: All blocks are visible and can communicate with one another. In other words, you can make unexpected connections (not just as a human user, but as an AI too).
* Visual and educational appeal.

*Note:* Features are encapsulated not only in code, but also visually for the user. Components are developed one by one, allowing for progressive functional validation, component by component. This improves clarity, momentum, and overall understanding. Functions must break the initial problem down into simple, basic building blocks. The prompter's mindset naturally aligns with software engineering best practices.

## Architecture and Programming Language

This was the trickiest part, requiring cross-examinations between different LLMs and careful trade-offs.

Selected stack: TypeScript and Node.js.

### Technical Specification of the Framework

Technical spec derived from the Attic project (a node-based audio editor), designed to be reusable across other domains (image processing, data/ETL, ML, shaders, IoT, or any educational dataflow tool).

#### 1. Objective and Principle

A flow-graph editor: the user places blocks (nodes) on a canvas, connects their typed ports, adjusts parameters, and executes the graph. Each block is an autonomous plugin described by a specification (`PluginDef`) and an `execute(ctx)` function. A DAG engine evaluates the graph.

Cross-Cutting Invariants (valid for all domains):

* Typed and color-coded ports: Connections are only allowed if types match.
* First-class documentation: Each block includes a summary and documentation; each parameter features a tooltip. Fully bilingual. A guard rail rejects poorly documented blocks.
* Deterministic execution and caching based on fingerprints (parameters + inputs).
* Composition: Sub-graphs can be encapsulated into reusable meta-components.
* Persistence: Graphs (and their meta-components) are serialized to JSON.

#### 2. Layered Architecture

<img width="976" height="204" alt="pasted_image001" src="https://github.com/user-attachments/assets/4c0738a9-7699-46ec-a85d-b47607d50aec" />


Golden Rule: Adding a new domain = providing an adapter (types + plugins + views), without modifying the core engine or the UI shell.

Build Exception:

Vite plugins, resolution aliases, and dependency optimization rules (`optimizeDeps`) are not execution plugins, so they are not registered in the central registry. They are domain-specific and must reside within the domain adapter (e.g., `src/audio/build-plugins.ts`). The root `vite.config.ts` imports them, keeping the build entry point domain-agnostic.

Full documentation is available at the repository root in the file: `architecture.md`.

## Methodology

The first lines of code were generated by Claude Opus 4.8 set to high reasoning effort, with GLM 5.2 taking over to build the initial components.

The most critical breakthrough occurred when I fed the initial outputs of GLM 5.2 back into Claude Opus 4.8 (high reasoning effort, using the standard interface rather than Claude Code).

### How?

1. We supplied GLM 5.2's specifications to Gemini (the markdown files at the root of the project: developing a new component, deleting a component, architecture, and unit tests) after asking Gemini to write a defense in favor of vibe coding.
2. Next, we used Claude, putting it in a critical stance against vibe coding. We then provided it with Gemini's flattering defense along with GLM 5.2's specifications.

Claude adopted a harsh critique of the project, expanded the unit test suite, and forced GLM 5.2 to rewrite its code more than thirty times.

***

*Note:* The debate that unfolded between the two models was genuinely fascinating. Anthropomorphism aside, watching GLM 5.2 shift from being Claude's primary reviewer to playing the role of a lazy, shortcut-seeking developer up against an unyielding, confident (perhaps overly so?), and arrogant Claude was surprising and amusing to watch.

***

*Important takeaway:* When it comes to software architecture and core foundations, using multiple LLMs from different providers seeded with opposing perspectives is indisputably an effective strategy.

The result can still be improved; markdown recommendations at the root of the repository remain to be implemented for maximum robustness. At this stage, it is hard to know whether critical blind spots were missed.

***


## Features (Components)

Once the architecture and the first batch of features (around 60 components) were delivered, we transitioned to functional acceptance testing.

The finding was clear: despite explicit specifications, GLM 5.2 suffered from a tendency toward unhelpful initiative, often writing pass-through functions—i.e., functions where output simply equals input.

Consequently, this model was dropped for the remainder of the project and replaced by Kimi 2.7, which proved significantly more effective at getting from point A to point B despite the buzz around GLM 5.2.

Over 230 highly diverse features have been implemented to date using this approach. Work is still ongoing.

***

### Notes:

* Providing models with ordered task lists for feature additions and bug fixes via Markdown files generated by Zim avoids context re-reading costs. A simple notepad would likely work as well, but Zim allows maintaining a project log and wiki while exporting pages cleanly to Markdown.
* Knowing when to reframe your perspective is key: models often stubbornly attempt to resolve a problem one way, even when a much simpler alternative path exists. Don't let yourself get dragged into the rut with them.
* Take breaks: models are fast and untiring; you will become the source of architectural mistakes if you let yourself be rushed by the machine's pace. Don't let the model or the billing system dictate your timing. Clear thinking and reflection save far more time in terms of overall code quality and relevance.
* An intriguing tendency toward unsolicited initiatives: unprompted Git commits, unwanted refactoring, etc. This behavior was particularly noticeable in GLM 2.5. Frequent reminders regarding scope and explicit approval are necessary. In fact, those unsolicited initiatives can be very useful and creative in the good sense but, it can too waste a lot of your time when not detected at once.
* Running test suites, code reviews, and dead-code cleanup at the right moments is not lost time—it is vital after a large batch of changes. Request dry-run reviews first, with suggested actions categorized by risk level.
* The flaws of coding LLMs might actually be a feature: they keep the driver alert and can occasionally lead to happy creative accidents.
* Coding LLMs can be proactive partners in a project like this. Their suggestions are often spot-on—though not always. For instance, generating musical pieces via genetic algorithms was ultimately abandoned.
* Question anything that doesn't work as expected: it may reveal a underlying flaw despite an impressive test suite.
*A specific example:* Requesting missing interface translations turned out to cause regressions in other components. Instead of using internal aliases, user-facing drop-down text was directly bound to conditional logic branches (and it has been rather difficult getting things in the right way) .

***


## Documentation

When discussing vibe coding, the conversation usually revolves around speed, code quality, cost, technical debt, and deployment. None of these would be my primary takeaway. What stands out to me most is documentation, translation, and knowledge transfer assistance.

The single most critical success factor: generating and continuously updating documentation to log encountered issues, flaws, and test setups—everything required to allow a third party to take over the codebase smoothly. Being able to parse complex code and produce a clear, human-understandable explanation is, in my view, a major leap forward. Even accounting for errors and hallucinations (which humans are hardly immune to either, as I observe daily). This is a very important point because it's written everywhere that the human pilot must shoulder the responsibility for production of AI generated material. Of course, but how is this even possible in real world?

Generating descriptive Markdown files with one AI and feeding them into another to debate what the code *actually* does and how to evolve it opens up tremendous possibilities—especially for modernizing legacy software that remains vital but is nearing end-of-life due to a lack of maintainers.

***

### Notes:
When providing project documentation to an AI, start by asking questions to get it on track. What does this application do? Remind me of the contract requirements. Create a diagram of the chosen architecture—does this architecture seem suitable for meeting the contract's goals?
***

## Learning

Each new concept or acronym must be clarified. To conserve credits, local models such as Gemma 4:12b or Qwen3:4b (for faster processing) are perfectly sufficient for learning key concepts without any credit consumption. So, using locally Ollama, LM studio, Anything LLM, seems to be a good practice.

## Security

Enforce all Git security settings, specifically:

* `dependabot[bot]`: management of dependencies and vulnerability tracking;
* `github-advanced-security[bot]`: source code security, data leak prevention, detection of exposed passwords and hardcoded secrets;
* Switch to Fine-Grained Personal Access Tokens over legacy tokens;
* Enable mandatory Two-Factor Authentication (2FA).

This setup makes it possible to detect flaws, patch code, and update vulnerable dependencies cleanly. Be aware that this can trigger major, risky upgrades (e.g., updating Electron across multiple major versions). Monitor these items routinely.

As a non-expert, any security alert must be addressed directly (caution mandates it).

Windows triggers a security warning when executing unsigned binaries. Code signing simply involves using a recognized certificate authority to verify your identity as the publisher and guarantee that the executable hasn't been tampered with since compilation. It functions essentially like a notarized document—and is therefore paid, with a few exceptions.

Research on this topic is ongoing; an unsigned Windows executable is currently available only.


***
Note : security is not only virus or malware. In that case to prevent excessively loud playback, each sample generated via mathematical formulas is clamped to the [-0.5, 0.5] range. Even if the formula returns values such as 1000 or mag * 10000, the output remains within the standard audio range. The node’s volume setting is then applied, ensuring the final level remains controlled. The default volume for these components is set to 30%. If the users wish to amplify the resulting effect, they can choose to use an amplifier component after listening. Each component features a color-coded intensity indicator that ranges from green to red as a precaution.

***

## Legal Aspects

Consulting LLMs on legal compliance is essential.

Ensuring non-misuse of the software contrary to law (particularly regarding copyright and intellectual property), verifying dependency license compatibility, and assessing obligations.

A single LLM is sufficient to handle these considerations and draft an installer bundled with standard disclaimers.


## Distribution and Marketing

Out of scope for this experiment.

## Final Outcome

An application featuring over 200 diverse components, fully functional, and extensible in Python and Julia. Ollama enables full workflow control via natural language using a local Qwen3:4b model.

The component library is broad enough that Sonnet 5 can independently combine modules to build new effects **using only validated building blocks**; a subtractive synthesizer was created spontaneously following an open-ended request to expand functionality. **This could be a key to resolve the responsibility problem.**

Since the outcome represents an intersection of high school physics, music theory, theoretical computer science, mixing boards, and contemporary art, it is clear that both the promise of vibe coding and that of ad-hoc software are successfully met.

Overall code quality remains to be rigorously evaluated, and healthy skepticism is warranted.

## Future developments

Getting down to serious business : going local

