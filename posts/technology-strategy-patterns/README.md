<img src="../../covers/technology-strategy-patterns.jpg" align="right" width="130" alt="Cover of Technology Strategy Patterns">

# Technology Strategy Patterns

*A summary of the book by Eben Hewitt*

Technology · 21 December 2026 · 13 min read

> Most technologists speak code fluently but fumble in the boardroom — this book gives them the strategic vocabulary, frameworks, and communication patterns to win funding, shape company direction, and finally be heard by executives.

## Key ideas

1. Strategy is the art of creating power from your starting position — deciding where to act, what problems to define, and how to shape a course of action for greatest advantage.
2. MECE (Mutually Exclusive, Collectively Exhaustive) is the foundational metapattern: every list, analysis, and recommendation must be non-overlapping and complete.
3. Sound analysis follows five questions: define the problem, clarify semantics, enumerate possible outcomes, assign probabilities (using informal Bayesian reasoning), and score options by ease and impact.
4. External scanning tools — PESTEL, Scenario Planning, Futures Funnel, and Backcasting — anchor technology strategy in the real world and make it legible to non-technical executives.
5. Industry analysis frameworks (Porter's Five Forces, SWOT, Ansoff Growth Matrix) reveal where a company is vulnerable, where it can grow, and how technology choices either defend or advance competitive position.
6. Corporate-level patterns — Value Chain, Growth-Share Matrix, Application Portfolio Management, Build/Buy/Partner, and Due Diligence — translate business priorities into concrete technology decisions.
7. Formal Architecture Definitions (covering Business, Application, Data, and Infrastructure dimensions) are not bureaucratic overhead but the mechanism that makes strategy executable inside development teams.
8. Communication patterns — Ghost Deck, Ask Deck, Strategy Deck, Roadmap, and Tactical Plan — structure how strategy is packaged and sold to decision-makers, with the ask always stated on slide one.
9. All 39 patterns work individually or compose together into a full strategy system, giving technologists a repeatable, consultant-grade approach to securing approval and funding.

## Why Technologists Need Strategy Patterns

### The fish-and-water problem

Technologists are often blind to the most obvious realities around them — the business context in which their work lives. Like a fish unaware of water, they miss the strategic currents shaping every decision. Eben Hewitt argues that to be effective, technologists must learn to 'speak the language of business.' This book acts as a Rosetta Stone, translating between technical expertise and executive decision-making. Drawing on frameworks from McKinsey, BCG, Bain, and Harvard Business School, combined with Hewitt's own experience as a CTO, CIO, and Chief Architect, the book offers a pattern-based system — analogous to software design patterns — for producing strategies that secure funding and drive real organizational change.

### What strategy actually means

Strategy is not a slide deck or a mission statement. Borrowing from military theorist Antoine-Henri Jomini, Hewitt defines strategy as deciding where to act — allocating resources to a method in pursuit of a goal. Lawrence Freedman sharpens this further: strategy is 'the art of creating power,' getting more leverage than your starting position would suggest. For technologists, this means identifying business opportunities and problems, defining them precisely, and shaping a course of action that gives the organization its greatest advantage. Strategy exists at multiple levels — corporate, divisional, departmental — and must always be aligned with culture and execution, or as Peter Drucker famously warned, 'Culture eats strategy for breakfast.'

### The architect as strategist

The roles of Chief Architect and Chief Strategist are increasingly converging. Drawing on Vitruvius's ancient requirements for architects — encompassing manual labor, theory, history, philosophy, mathematics, and politics — Hewitt argues that a modern technology architect must create models for three things: position (current capabilities), velocity (ability to move and adjust), and potential (the value of relationships and options). An architect's three core concerns are containing entropy by defining standards, specifying nonfunctional requirements like scalability and security, and navigating trade-offs. When these concerns are addressed strategically rather than reactively, the architect becomes an organizational asset rather than a technical custodian.

## Analysis Foundations

### MECE: the metapattern behind all good thinking

Every strategy rests on lists, and every list must be MECE — Mutually Exclusive (no overlapping items) and Collectively Exhaustive (nothing left out). Hewitt calls MECE a metapattern because it validates all other patterns. A MECE list of database options, for example, gives executives confidence that the recommendation is complete and unbiased. Paired with the Rule of Three — keeping lists to three or five items for memorability — MECE transforms vague brainstorming into crisp, defensible analysis. Borges's deliberately absurd taxonomy of animals is used as a comic counterexample: a classification where animals are divided into 'those belonging to the Emperor,' 'embalmed ones,' and 'those that tremble as if they were mad' is neither mutually exclusive nor exhaustive.

### Logic Trees and the Five Whys

A Logic Tree (or Issue Tree) decomposes a problem into its root causes (Diagnostic Logic Tree) or its solution space (Solution Logic Tree). Combined with the Five Whys technique — repeatedly asking why until a root cause surfaces — it prevents organizations from solving symptoms rather than problems. Hewitt's illustration is memorable: the Jefferson Monument in Washington was eroding unusually fast. Asking why repeatedly revealed that harsh cleaning chemicals were used frequently, because birds congregated there, because the lights attracted insects early, because the lights were turned on earlier than elsewhere. The solution cost almost nothing: delay switching on the lights. Without the Logic Tree discipline, the 'solution' might have been expensive resealing of the stone.

### Hypothesis-driven analysis

McKinsey consultants are famous for forming early hypotheses — bold claims about why something might be the case — based on limited data, then testing them rapidly. Hewitt structures this into five questions: What propositions describe the problem? What do the key terms actually mean? What are the possible outcomes? How probable is each outcome? How do ease and impact score each option? The fifth question produces a 2x2 scatterplot: easy and high-impact work goes first (green quadrant), hard and low-impact work goes last (red quadrant). This framework converts fuzzy strategic thinking into a prioritized action list. The key insight is that you never need all the data — form a hypothesis quickly, test it, and revise.

### Probabilistic reasoning and avoiding false precision

Technologists are especially prone to false precision — expressing probabilities as specific percentages (73.4%) when the underlying uncertainty does not support that accuracy. Hewitt recommends informal Bayesian reasoning instead: estimate a prior probability for a hypothesis, estimate how likely the evidence would be if the hypothesis were true versus false, and update to a posterior probability. Using ranges — High, Medium, Low — is more honest and more useful than fake decimal precision. He also warns against the 'inductive turkey' fallacy: past patterns do not guarantee future continuation. The correct posture is to hold multiple hypotheses simultaneously, update them frequently as new information arrives, and never confuse the unfamiliar with the improbable.

## Reading the World and the Industry

### PESTEL: scanning the external environment

Before crafting any technology strategy, a strategist must understand the world it will inhabit. PESTEL — Political, Economic, Social, Technological, Environmental, Legal — is a MECE framework for environmental scanning. Each category prompts specific questions: What government policies affect your business? What are consumer spending trends? How are generational attitudes shifting? What is the pace of IoT or AI adoption? What climate or sustainability pressures exist? What new regulations are emerging? Hewitt recommends treating PESTEL as an annual research paper, distilling it into slides for a strategy deck appendix. The output grounds technology recommendations in external reality, making them far more credible to executives who are already thinking about these forces.

### Scenario Planning and the Futures Funnel

Scenario Planning, pioneered at the RAND Corporation during the Cold War, is an organized 'what if?' exercise. A workshop brings diverse leaders together to review world trends, define a strategic problem, brainstorm scenarios, assess their impact, and develop alternate paths. The goal is not prediction but preparedness — exercising the organizational imagination so that surprises are less paralyzing. The Futures Funnel distills this work onto a single executive slide: possible futures (everything that could happen), plausible futures (reasonable expectations), probable futures (likely outcomes), and preferred futures (desired outcomes). The crucial discipline is ignoring preferred-but-not-plausible scenarios — organizational fantasies that waste resources and credibility.

### Backcasting: working backward from the desired future

While forecasting projects current trends forward, Backcasting starts with a vivid, concrete vision of the desired future state and works backward to identify the steps needed to reach it. The strategist imagines the 'Beautiful Future' without current-state constraints, then asks: what must have been true immediately before this state existed? And before that? Repeating this process surfaces a chain of antecedent milestones, each of which can be assigned a probability and prioritized. At each step, the strategist considers what must change in people, processes, and technology. Backcasting is particularly powerful for technology roadmaps because it forces a commitment to an end state rather than an open-ended journey of incremental improvements.

### Porter's Five Forces and the Ansoff Growth Matrix

Porter's Five Forces — Threat of New Entrants, Bargaining Power of Buyers, Threat of Substitutes, Bargaining Power of Suppliers, and Industry Rivalry — give technologists a framework to understand competitive pressure and identify where technology can defend or advance the company's position. For each force, the strategist states the company's current position, claims how technology supports or defends it, and color-codes threats red, yellow, or green. The Ansoff Growth Matrix complements this by mapping four growth strategies: Market Penetration (existing products, existing markets), Market Development (existing products, new markets), Product Development (new products, existing markets), and Diversification (new products, new markets). Canon's challenge to Xerox — a simpler, cheaper copier that opened entirely new market segments — is a textbook Ansoff Market Development move.

## Corporate and Departmental Strategy Tools

### Stakeholder alignment: doing work that matters to someone who matters

The most technically brilliant strategy fails if it lacks organizational support. Hewitt's Stakeholder Alignment pattern starts with a simple list of 10 to 30 individuals — their names, titles, organizations, and contact details — drawn from executive leadership, peers, and execution teams. Each stakeholder is scored on two dimensions: Influence (their ability to change direction or ensure funding, 1–5) and Impact (how much the strategy affects them, 1–5). Plotting these on a 2x2 matrix produces four engagement strategies: Monitor low-influence, low-impact stakeholders with informal check-ins; Maintain Confidence with high-influence, low-impact executives through steering committees; Keep Informed low-influence, high-impact teams with email updates; and Collaborate actively with high-influence, high-impact partners in co-creation.

### Value Chain and Growth-Share Matrix

Michael Porter's Value Chain decomposes a company into primary activities (inbound logistics, operations, outbound logistics, marketing and sales, service) and support activities (HR, IT, procurement). For technologists, every node in this chain is an opportunity: reduce technical debt, automate manual processes, migrate to cloud, modularize design, digitize logistics. The BCG Growth-Share Matrix categorizes business units into Cash Cows (low growth, high share — milk them), Stars (high growth, high share — protect and invest), Question Marks (high growth, low share — analyze carefully), and Dogs (low growth, low share — divest). Together, these tools help technology leaders align their portfolio decisions with where the business actually makes and loses money.

### Application Portfolio Management

Application Portfolio Management (APM) applies financial portfolio thinking to the application landscape. Every application is an asset with a cost, a risk profile, and a strategic value. The process involves listing business and technology goals, cataloguing all applications with their owners, scoring each against a rubric of questions (strategic alignment, technical health, cost to maintain), and plotting them on a 2x2 matrix. Applications fall into four categories: Grow or Evolve (high value, healthy), Tolerate (acceptable for now), Retire (low value, costly), and Reengineer, Modernize, or Replace (high value but unhealthy). APM answers the perennial executive question 'Why are we spending so much on IT?' with a defensible, data-driven portfolio story.

### Build, Buy, or Partner

Every technology acquisition decision reduces to three options. Build gives maximum control, IP ownership, and long-term cost advantages, but requires time, talent, and tolerance for slower market entry. Buy (either off-the-shelf software or outright acquisition) offers the quickest time to market but sacrifices customization, ownership, and often requires adapting business processes to the product rather than the reverse. Partner — collaborating with another company where each contributes distinct value — offers shared risk and faster entry for complex undertakings, but surrenders the most control. Hewitt is candid: despite theoretical advantages, partnerships frequently fail, and companies should fully own anything core to their business. Due Diligence — a structured assessment scoring maintainability, security, resiliency, performance, and a dozen other dimensions on a 0–4 scale — is the essential companion to any Buy decision.

## Architecture as a Strategic Artifact

### Why formal Architecture Definitions matter

Hewitt forcefully rejects the 'move fast and break things' dismissal of formal architecture. Google's foundational success was built on meticulous architectural planning — detailed published papers for systems like web search and BigTable. Without formal Architecture Definitions, larger organizations suffer from confusion, churn, waste, and operational liabilities. The Architecture Definition template covers five sections: Metadata (system name, author, IETF requirement keywords), Business Architecture (org models, capabilities, Value Chain alignment, stakeholders), Application Architecture (standards, security, scalability, testability), Data Architecture (sources, strategy, volatility, migration, analytics), and Infrastructure Architecture (cloud requirements, deployments, disaster recovery, networking). The document scales from five pages for a component change to 150 pages for a greenfield system.

### The dissertation defense: making architecture executable

An Architecture Definition Document sitting on a shared drive changes nothing. Hewitt adapts the academic dissertation defense as a mechanism for making architecture real: the architect presents the document to development leads, product managers, and stakeholders in a structured meeting. Participants read the document beforehand, major decisions are reviewed together, questions and objections surface, notes are taken, and the document is revised. Nonfunctional requirements from the Architecture Definition are then embedded directly into the acceptance criteria of functional user stories in Agile sprints, so quality attributes like scalability and security are tested alongside features rather than deferred to a post-launch audit. This process transforms architecture from a passive document into a living, executable contract.

## Communicating and Selling Strategy

### The Ghost Deck: structure before content

Professional strategy consultants never start by filling slides with content. They start with a Ghost Deck — a wireframe in presentation software where only the headline of each slide is written. The critical discipline is that headlines alone must tell the complete story. A reader skimming only headlines should understand the argument, the evidence, and the recommendation without reading a single body bullet. The body of each slide exists solely to provide factual data supporting its headline's claim. This separation forces the strategist to test the narrative logic before investing hours in charts and research. Ghost Decks also enable efficient delegation: once headlines are approved, junior team members can research and populate each slide independently.

### The Ask Deck: state the ask on slide one

Executives have densely scheduled days and cannot afford to watch a 20-slide buildup before learning what is being requested of them. Hewitt's Ask Deck pattern is unambiguous: the first slide states the ask — the requested decision or funding amount — along with a summary of the current state, the proposed project, key milestones, duration, cost, and desired end state. Every subsequent slide is a 'double-click' into that summary. The deck follows a narrative arc: 'Imperil the hero' (show the dire situation or exciting opportunity using shock-and-awe data), 'Let the data drive' (present objective evidence like incident counts or technical debt metrics), 'Save the hero' (show the roadmap and team), and finally repeat the Ask. The appendix — often longer than the main deck — holds all supporting data for executives who want to go deeper.

### Roadmaps, Tactical Plans, and the MergeSort method

A Roadmap is an executive alignment tool: a single slide showing broad milestone deliverables and the desired end state, built using Backcasting to work from the future backward to today. A Tactical Plan translates the approved strategy into concrete steps, starting with durations (not dates) to force genuine thinking about parallel versus serial work before committing to a calendar. The MergeSort planning method — adapted from the sorting algorithm — runs a structured meeting where team members independently list all project aspects, combine their lists without bias, prioritize using a 2x2 likelihood-impact matrix, and then assign tasks and deadlines. This prevents groupthink and ensures comprehensive coverage. Together, Roadmap and Tactical Plan bridge the gap between strategic vision and day-to-day execution.

### The full pattern system: 39 tools that compose

The book's 39 patterns — spanning analysis, world context, industry context, corporate context, departmental tools, and communication — are designed to work at three scales. Used individually, a pattern like the Technology Radar or SWOT analysis delivers standalone value. Used in clusters, a handful of patterns can address a medium-scope strategic problem such as evaluating a vendor acquisition. Used comprehensively, the full system produces a board-ready Strategy Deck or a fully substantiated Ask Deck. A patterns map shows how the tools cluster and flow into one another. The ultimate message is practical: architects and technology managers who master these patterns move from policing developers to shaping company direction — and are compensated and respected accordingly.

---

**Get *Technology Strategy Patterns* by Eben Hewitt:** [Amazon](https://www.amazon.com/dp/1492040878) · [O'Reilly Media](https://www.oreilly.com/search/?q=Technology%20Strategy%20Patterns)

An unofficial summary. Not affiliated with, endorsed by, or licensed by the author or publisher. It is one reader's notes on the book — not the book, and no substitute for reading it.

[← All summaries](../../)
