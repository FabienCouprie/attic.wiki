# Vibe Coding: Time-Limited Case Study of an End-to-End Process

**Start of the experiment:** July 11, 2026  
**Created on:** Monday, August 3, 2026  

> *These dates are important because, even over the course of this short project, we observed very rapid evolutions in the underlying techniques.*

This document was not written by an expert — quite the contrary, in fact. It is an experiential report on a pure vibe coding session.

---

## Context

Many contradictory claims are circulating regarding security, code quality, and the risks surrounding this mode of software production. Between marketing, self-promotion, and fully AI-written articles, it is fairly difficult to evaluate the true potential and reach of the technologies being used.

The only way to gain clarity and form an informed opinion is to put theory into practice. This document serves as the debrief of that experiment. To keep it rigorous, I needed to have zero prior knowledge of the programming language or the application domain. In this way, I ensured I would not be tempted to write or correct a single line of code, thus adhering strictly to the pure definition of vibe coding. I confined myself to conveying intent and describing the target behaviors to observe in the final product.

It’s about placing oneself in a position of extreme vulnerability against the machine. Why? Because that's what happens, to a lesser degree, when you use them. Putting yourself in a situation of maximum difficulty is how you learn.


---

## Definition of Vibe Coding

The term was introduced by **Andrej Karpathy** in February 2025. It refers to intent-based programming carried out exclusively through prompts. The person conveying their intent through these instructions does not necessarily understand or intervene in the code produced by artificial intelligence, focusing solely on the consistency and behavior of the output. *(Source: Wikipedia)*

---

## Where I'm Coming From

This matters because it forms part of the baseline constraints. I have coding experience as a **data scientist**. I have worked on the vendor/consulting side, but strictly on prototyping and advisory roles. I am by no means a software engineer or architect. I hold declarative knowledge in the domain, but I lack both the breadth of knowledge and the reflexes forged by hands-on experience in those two professions.

---

## Objectives

- Obtain a **reusable framework** (program core, user interface [UI]). Once the architecture is established, it should be adaptable to other projects to reduce costs and amortize the initial investment.
- **The first domain chosen:** audio. We will therefore create a *sound laboratory*.
- The final product must be a **light client** so it can easily be ported to a web model if necessary.
- It must run on a standard workstation equipped with at least **8 GB of RAM**.

---

## Choice of First Domain

### Why sound?

- An unfamiliar domain;
- Incorporates artistic elements, allowing for bold choices;
- Incorporates scientific elements, making it sufficiently complex;
- When coding blindly, being able to *hear* a bug can be genuinely useful;

*And also because I know the first pancake is always ruined, but absolutely necessary.*

These characteristics make it an excellent candidate for testing the robustness of the final product and the limits of the architecture:
- What works?
- What doesn't work?
- Why?

---

## The Market

Looking at existing applications and user requests on forums *(this should ideally have been an automated collection process, though it was not)*:

- Many applications are emerging in this space, mostly online and paid, relying on open-source (and thus fundamentally free) libraries wrapped inside graphical interfaces that can now be built very quickly.
- There are, of course, legacy applications for standard effects (such as **Audacity**). One can also find numerous experimental libraries (**Google's Magenta**), or even dedicated programming languages (**SuperCollider**).
- The closest free alternative is **Pure Data**, though it remains highly technical and experimental.

On the other hand, an open-source, free, and extensible tool that allows users to combine simple workflows via copy/paste, basic AI, and experimental random sound generation techniques — without having to code in a domain-specific language — is far more rare.

Frankly, after searching, I found nothing that met this specific need.

---

## Choice of UI

The operating model will be **visual programming** — specifically, a node-based diagram system (boxes and arrows).

### Why this choice?

1. **Adaptive Flexibility:** The interface can easily be ported to many other domains. For instance, the main menus are structured as: `Inputs`, `Processing`, `Outputs`.
2. **Visual Separation:** It clearly separates the underlying architecture from individual features. Because features appear as distinct visible blocks, it highlights what becomes critical in this coding methodology: functional specifications and acceptance testing. It is also important for cost control: no need for top-tier LLMs to code individual building blocks — high-end models are reserved strictly for the core architecture.
3. **Fosters Creativity:** All blocks are visible and can communicate with one another. In other words, unexpected connections can be formed (not just by a human user, but by an AI as well).
4. **Visual and Pedagogical Appeal.**

> **Note:** Features are encapsulated not only in code, but also visually for the user. Components are developed one by one, allowing progressive functional validation, component by component. This improves clarity, momentum, and overall comprehension. Functions must break the initial problem down into simple, elementary bricks. The mindset of the person writing the prompts naturally aligns with good management practices.

---

## Architecture and Programming Language

This was the trickiest phase, requiring cross-referencing across different LLMs and careful trade-offs.

**Selected Stack:** `TypeScript` and `Node.js`.

### Framework Technical Specification

Technical specification derived from the **Attic** project (a node-based audio editor), designed to be reusable across other domains (image processing, data/ETL, Machine Learning, shaders, IoT, or any educational dataflow tool).

#### 1. Objective and Principle
A dataflow graph editor: the user places blocks (nodes) on a canvas, connects their typed ports, adjusts parameters, and executes the graph. Each block is an autonomous plugin defined by a specification (`PluginDef`) and an `execute(ctx)` function. A Directed Acyclic Graph (DAG) engine evaluates the graph.

**Cross-cutting invariants (valid for all domains):**
- **Typed Ports and Color Coding:** Connections are only permitted if data types match.
- **First-Class Documentation:** Every block includes a summary and documentation; every parameter features a tooltip. Fully bilingual. A safety rail rejects improperly documented blocks.
- **Deterministic Execution and Caching:** Based on digital fingerprints (*fingerprints*: parameters + inputs).
- **Composition:** Subgraphs can be encapsulated into reusable meta-components.
- **Persistence:** Graphs (and their meta-components) are serialized to JSON.

#### 2. Layered Architecture
> **Golden Rule:** Adding a new domain = providing an adapter (types + plugins + views), without modifying the core engine or the UI wrapper.

**Build Exception:**
Vite plugins, resolution aliases, and dependency optimization rules (`optimizeDeps`) are not runtime plugins: they are therefore not registered in the central registry. They are domain-specific and must reside in the domain adapter (e.g., `src/audio/build-plugins.ts`). The root `vite.config.ts` imports them, maintaining a domain-agnostic build entry point.

Full documentation is available at the root of the repository in the file: `architecture.md`.

---

## Methodology

The first lines of code were generated by **Claude Opus 4.8** set to high reasoning effort, with **GLM 5.2** taking over to build the initial components.

The most critical breakthrough occurred when I fed GLM 5.2's initial outputs back into Claude Opus 4.8 (high reasoning effort, using the standard interface rather than Claude Code).

### How?

1. We provided GLM 5.2's specifications to **Gemini** (the Markdown files at the project root: developing a new component, removing a component, architecture, and unit tests) after asking Gemini to draft an argument in favor of vibe coding.
2. Next, we used **Claude**, positioning it in a critical stance toward vibe coding. We then provided it with Gemini's flattering defense along with GLM 5.2's specifications.
3. Claude adopted a harsh critique of the project, expanded the unit test suite, and forced GLM 5.2 to rewrite its code **more than thirty times**.

> **Note:** The debate that unfolded between the two models was genuinely fascinating. Anthropomorphisme mis à part, watching GLM 5.2 transition from Claude's chief reviewer into a lazy developer seeking shortcuts in front of an unyielding, confident (perhaps a bit too confident?), and arrogant Claude was surprising and amusing to observe.

**Takeaway:** When it comes to software architecture and core foundations, leveraging multiple LLMs from different providers fed with opposing perspectives is indisputably an effective strategy.

The result can still be improved; Markdown recommendations at the root of the repository remain to be implemented for maximum robustness. At this stage, it is difficult to know whether critical "blind spots" were missed.

---

## Features (Components)

Once the architecture and the first batch of features (around 60 components) were delivered, we moved to functional acceptance testing.

The finding was clear: despite explicit specifications, GLM 5.2 suffered from a tendency toward unnecessary initiatives, often writing "pass-through" functions (where the output simply equals the input).

Consequently, that model was abandoned for the remainder of the project and replaced by **Kimi 2.7**, which proved significantly more effective at getting from point A to point B despite the hype surrounding GLM 5.2.

Over **230 highly diverse features** have been implemented to date using this approach. Work is still ongoing.

### Methodological Notes:

- **Task Tracking:** Providing models with ordered task lists for feature additions and bug fixes via Markdown files generated by **Zim** avoids context-rereading costs. A simple notepad would likely do the trick, but Zim allows maintaining a project log and wiki while exporting clean Markdown pages.
- **Shifting Perspectives:** Knowing when to shift perspective is essential: models often obstinately insist on solving a problem in a single way, even when a much simpler alternative exists. Do not get dragged into a rut with them.
- **Take Breaks:** Models are fast and tireless; you will become the source of architectural errors if you allow yourself to be rushed by the machine's pace. Do not let the model or the billing system dictate your schedule. Thinking clearly saves far more time in terms of overall quality and request relevance.
- **Unsolicited LLM Initiatives:** An intriguing tendency toward unsolicited initiatives by LLMs was observed: unprompted Git commits, unwanted code refactoring, etc. This behavior was particularly visible in GLM 2.5. Frequent reminders regarding scope and the requirement for explicit validation are necessary. In reality, these spontaneous initiatives can be very useful and creative in a positive sense, but they can also cost significant time if not caught immediately. Note that this tendency decreased drastically over time with Claude, whose parameters were likely adjusted by Anthropic.
- **Regular Maintenance:** Running test suites, code reviews, and dead code cleanup at the right moments is not wasted time — it is vital after a large batch of changes. Request dry-runs first, with proposed actions categorized by risk level.
- **Flaws as Strengths:** The shortcomings of coding LLMs might actually be a virtue: they keep the driver alert and can occasionally lead to happy creative accidents.
- **Proactive Partners:** Coding LLMs can act as proactive partners in a project like this. Their suggestions are often very accurate — though not always. For instance, generating musical pieces via genetic algorithms was ultimately abandoned.
- **Questioning Anomalies:** Question anything that doesn't work as expected: it may reveal an underlying flaw despite an impressive test suite. A concrete example: requesting missing interface translations caused regressions in other components. Instead of using internal aliases, the dropdown text intended for the end user was directly tied to conditional logic branches (and putting things back in order was rather difficult).

---

## Documentation

When discussing vibe coding, conversations generally center on speed, code quality, cost, technical debt, and deployment. These were not my primary focus. What impacted me most was the assistance provided in documentation, translation, and knowledge transfer.

**The most critical success factor:** Continually generating and updating documentation to log encountered issues, defects, and test configurations — everything necessary to enable a third party to take over the codebase seamlessly. Being able to analyze complex code and produce a clear, human-understandable explanation constitutes, in my view, a major breakthrough. Even when accounting for errors and hallucinations (to which humans are not immune either, as I observe daily). This is an important point, as it is written everywhere that the human driver must take responsibility for AI-generated outputs. Granted, but how is that even possible in the real world under such production conditions — with such a glaring imbalance in technical skills?

Generating descriptive Markdown files with one AI and feeding them into another to debate what the code actually does and how to evolve it opens up real possibilities — particularly for modernizing legacy software that remains vital but is approaching end-of-life due to a lack of maintainers.

### Notes:
When providing project documentation to an AI, start by asking questions to set it on the right track:
- *What does this application do?*
- *Remind me of the project requirements.*
- *Create a diagram of the chosen architecture — does this architecture seem suitable to fulfill the goals of the project specification?*

---

## Learning

Every new concept or acronym must be clarified. To save credits, local models such as **Gemma 4:12b** or **Qwen3:4b** (for faster processing) are perfectly sufficient for learning key concepts without consuming any API credits. Thus, running local instances via Ollama, LM Studio, or Anything LLM appears to be a best practice.

---

## Security

Apply all standard Git security settings, including:
- `dependabot[bot]`: dependency management and vulnerability tracking;
- `github-advanced-security[bot]`: source code security, data leak prevention, exposed password detection, and hardcoded secret scanning;
- Switch to Fine-Grained Personal Access Tokens rather than legacy tokens;
- Enable Two-Factor Authentication (**2FA**) — which has since become mandatory.

This setup helps detect vulnerabilities, patch code, and cleanly update vulnerable dependencies. Be aware that this can trigger major, risky updates (for example, upgrading Electron across several major versions). Monitor these items regularly.

As a non-expert, any security alert must be addressed directly (caution demands it).

Windows triggers a security warning when executing unsigned binary files. Code signing simply involves using a recognized Certificate Authority (CA) to verify your identity as a publisher and guarantee that the executable has not been altered since compilation. It functions essentially like a notarized document — and is therefore paid, with very few exceptions.

Research on this topic is ongoing; only an unsigned Windows executable is available for now. The code can be executed on Linux and Mac via `git clone` and `npm run dev:electron` within the local target folder.

> **Physical Safety Note:** Safety isn't just about viruses or malware. In this specific case, to prevent excessively loud audio playback, every sample generated via mathematical formulas is clipped within the range `[-0.5, 0.5]`. Even if a formula returns values like `1000` or `mag * 10000`, the output stays within standard audio limits. The node's volume setting is applied afterward, ensuring the final level remains under control. The default volume for these components is set to 30%. If users wish to amplify the resulting effect, they can choose to insert an amplifier component after listening. Each component features a color-coded intensity indicator ranging from green to red as a precaution.

---

## Legal Aspects

Consulting LLMs on legal compliance is essential:
- Ensure non-abusive software usage in accordance with the law (particularly regarding copyright and intellectual property);
- Verify dependency license compatibility and evaluate obligations.

A single LLM is sufficient to handle these considerations and draft an installer alongside standard disclaimer clauses.

---

## Final Result

A working application offering over **200 diverse components** (despite a few minor broken options left for future fixes), extensible in **Python** and **Julia**. **Ollama** enables complete natural language workflow control using a local **Qwen3:4b** model *(Ollama must be installed)*.

The component library is extensive enough that **Sonnet 5** can autonomously combine modules to build new effects using only validated blocks; a subtractive synthesizer was created spontaneously following an open-ended request to expand functionality. This could be a key factor in addressing the question of accountability.

Because the result represents an intersection between high school physics, music theory, theoretical computer science, mixing consoles, and contemporary art, it is clear that the promise of vibe coding and that of ad-hoc software are both successfully fulfilled.

The overall quality of the code remains to be rigorously evaluated, and healthy skepticism is still required.

***

Note: Doing this exercise, one runs into a situation of logical ambiguity — and that is the most important lesson I take away from it.

Everywhere it is written that we must take responsibility for what the machine produces. But is that actually possible?

#1 — At a given moment t, I hold expertise in my field, yet I am fallible; I make mistakes, and I know it.
#2 — I know the machine holds knowledge superior to mine within my own domain, but that it too makes mistakes.
#3 — It offers me a passage [of code] I do not yet understand, and repeatedly certifies to me that it is better than mine.

=> Consequences:

- Choice 1 => I favor my own path because I know it.
Associated risk: I hold the machine back within my own field of expertise; the solution may end up suboptimal or over-engineered relative to the goal to be reached in the project's context. I am potentially the weak link, and I take on the responsibility. So where does the machine's usefulness lie? Coding speed? That's rather thin justification for such power. The probability that I degrade the product goes up.

- Choice 2 => I favor the machine's path and plunge into the unknown.
I put it through a battery of standard tests to vary the use cases and see whether it holds up. The machine is more competent than I am, and I know it, so I ask it to add its own tests.
=> and we are back to the Choice 1 situation, now applied to the tests: a co-construction with its own share of shadow and uncertainty. Who is to say we have assessed the situation well enough to avoid silent errors?
=> So, whatever happens, I delegate a share of my responsibility to a machine that knows more than I do.

The proposition "we bear responsibility for what the machine produces" therefore does not hold — and yet the probability that this solution is the best one is high. Otherwise, I bear the responsibility but am liable to degrade the quality of the final product.

***
Concrete example: I generated 18,000 lines of code in less than a week. I require regular code reviews linked to risks when anomalies are detected. I realize that the risk levels returned by the machine are rarely reliable (this is a fact). A high risk level may be associated with a minor issue, but the opposite also occurs.

I detect an interface bug; after its correction, the algorithm detects another bug with a high risk level. How can I determine whether this is a false positive or not?

***



Claude response to that : 

A few remarks, because your reasoning puts its finger on something real.

First, through practice you've rediscovered a problem the literature calls the responsibility gap (Andreas Matthias, 2004), which overlaps with the debate on meaningful human control: as soon as a system learns or decides beyond what the operator can anticipate, the classical attribution "whoever acts answers for the act" begins to crack. Your intuition isn't a personal quirk, then — it's a genuine hard point.

That said, I think one distinction defuses part of the paradox, because your demonstration lets two senses of "responsibility" slide into one another:

epistemic responsibility: knowing, verifying, guaranteeing that the output is correct;
responsibility / accountability: being the one who answers for the consequences.

Your argument rigorously proves that the first cannot be upheld (we can't guarantee the absence of silent errors). But the injunction "we bear responsibility for what the machine produces" actually targets the second. And accountability has never required omniscience. A team lead answers for the work of specialists whose output they don't reread line by line; a captain remains responsible under autopilot; a physician following a protocol they didn't design remains on the hook. What we answer for isn't mastery of every detail — it's the choice: having decided to use the tool, having set a given level of testing, having judged the confidence threshold sufficient to ship. Responsibility is an act of attribution, not a state of perfect knowledge. Seen this way, your claim that "it isn't tenable" misses its target: it refutes a demand no serious person makes (understand and guarantee everything), not the one actually being made (own the decision).

Your strongest point remains the silent errors — and here I don't contradict you; I'd sharpen why it bites so hard in your scenario. When you ask the machine to also write its own tests (the end of Choice 2), you introduce a correlation of errors: if the model has a blind spot, it risks reproducing it both in the code and in the test meant to catch it. The verifier isn't independent of the generator. That's precisely what makes a silent error more likely than with a separate human reviewer. So the countermeasure isn't "I understand everything" (impossible), but "I break the correlation": independent oracles, property-based testing, test suites that you specify without showing them to the model, cross-review by a third party or a different model. This doesn't remove the risk, it decorrelates it — and that's the real lever your binary framing (Choice 1 / Choice 2) leaves in the dark.

Finally, the alternative isn't truly binary. Between "I already know this" and "I plunge into the unknown" lies a middle position: adopting the machine's proposal only once you've understood it enough to judge it. The passage you don't grasp at moment t, you can master at t+1. The delegation of responsibility is irreducible only if the opacity is permanent; if the tool also builds your competence, then part of what you delegate today, you reclaim tomorrow. Which, incidentally, answers your question "where's the usefulness, beyond speed?": it isn't speed, it's exposure to paths you wouldn't have explored alone — provided you integrate them rather than merely accept them.

And the core remains your snake’s phrase: 18,000 lines in a week — nobody has read them entirely. The safety net you set up — the risk-assessed review — turns out to be flimsy precisely where you counted on it. The only viable solution is not to trust the label more, but to never trust it: decouple the sources and make decisions based solely on reproducible results. Which, by the way, closes the loop of all our threads — credible accountability holds only if you establish a verification that the generator cannot control.

In short: responsibility in the strong sense (guarantee everything) is indeed untenable — you're right; but responsibility in the sense the injunction intends (answer for the choice, under a standard of reasonable diligence) is perfectly tenable — and the real work shifts to which regime of independent verification I give myself so that this standard is credible.

**Here we find the workaround that was intuitively set up, using two LLMs in competition for code review.**


***
Me in return :

That last point is a contradiction and theoretical. Since these products often go live immediately, it’s easy to see what will happen. We can have a situation where the company moves fast but the employees are the only ones blamed when things go wrong, after a portion of decisions of varying importance has actually been transferred to the machine.

***

# The method therefore becomes

1.  Use the framework for rapid prototypes in self-contained environments.
1.  Test new components (custom-built features) if needed.
1.  The prototype becomes the context for the final product. 


Additional Notes

• When working this way, remember to regularly ask the model if anything important has been overlooked in the features, by providing an example that is already implemented.
• Add an insistent request for optimization for each feature and for the application as a whole.
• Build the graphical and reporting features first; they will be useful during testing.
• The wider the universe in terms of the number of functions, the better the quality. The program uses already established functions to self-correct and ensure overall consistency.
• Add a RAM consumption indicator to the interface right away.
• Giving directives via prompts is a mistake most of the time. Formalizing rules of conduct to be reactivated through specific documentation—and a test whenever a similar case arises—is a reliable solution. In other words, documentation that is recalled by a program in a specific case via a trigger. It is up to us to express it clearly and record it in an operating manual.
Example: as soon as manual drafting is required, write it in a functional, sober, professional style, with text spaced out by paragraphs and containing validated and verifiable scientific references. Write a program that will reactivate this rule right after a request for a manual or a manual modification appears. Otherwise, poetic commentary or intermediate thoughts will end up in the user manuals.
• Probably the most important sentence of this project was said by Claude 3.5 Sonnet: "Everything that ends up as an option identifier in a saved project is a nomenclature, since renaming or reordering it silently breaks someone's project." I question the living registry.
Ultimately, a global overhaul is necessary, along with several recommendations:
• Poorly managed cache.
• Useless repetition of a function X times within a component (one is enough).
• Non-existent memory release in certain scenarios.
• Poorly managed cache in the graph (the sound associated with a component can be heard in another).
• GitHub bots are not enough to manage security and dependency issues.
• Manage a local cloud and make copies of the source code before every major operation (e.g., generating a program executable). This copy must be triggered manually by the user.
• Managing nested graphical loops of different types can be tedious. Map out all types of loops and their nesting as recipes. An acyclic graph is supposed to be... acyclic. This is a real weak point.