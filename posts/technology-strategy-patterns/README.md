<img src="../../covers/technology-strategy-patterns.jpg" align="right" width="130" alt="Cover of Technology Strategy Patterns">

# Technology Strategy Patterns

*A summary of the book by Eben Hewitt*

Technology · 21 December 2026 · 7 min read

> Technologists often have deep expertise but struggle to make their case to the people who control budgets and direction. Eben Hewitt's book offers a set of reusable strategy patterns, borrowed largely from consulting practice, that help them think rigorously, frame their work in business terms, and present it so that executives can act on it.

## Key ideas

1. Strategy is about gaining leverage beyond what your starting position implies, which means choosing carefully where to act and how to define the problem.
2. Every list, option set and recommendation should be non-overlapping and complete, a discipline the book treats as the check on all its other patterns.
3. Good analysis moves quickly from a hypothesis to testing, uses honest ranges instead of false numeric precision, and ranks options by how easy and how valuable they are.
4. Scanning the outside world and the competitive landscape lets technology proposals connect to forces executives already worry about.
5. Portfolio-style tools for applications, business units and sourcing choices turn business priorities into specific technology decisions.
6. Formal architecture documents earn their keep only when they are defended before the people who build the system and when their quality requirements are written into delivery work.
7. A strategy is sold by stating the request on the first slide, drafting headlines before content, and bridging vision to execution through a roadmap and a tactical plan.
8. The 39 patterns can be used alone, in small clusters or as a complete system, depending on the size of the problem.

## Why the Technologist Must Think Like a Strategist

### Seeing the business water

Hewitt starts from the observation that people in technology tend to overlook the business setting in which their work sits, much as a fish overlooks water. His remedy is to learn the vocabulary of business and use it. The book draws on methods popularised by major consulting firms and business schools, and on the author's own time as a CTO, CIO and chief architect, and packages them as patterns in the spirit of software design patterns.

### Strategy as leverage

In this account, strategy is not a document or a slogan. It is the decision about where to commit resources in pursuit of a goal, and it succeeds when it produces more power than your starting position would suggest. For technologists that means spotting opportunities and problems, stating them precisely, and shaping a response that benefits the organisation. Strategy operates at several organisational levels and has to fit the culture and the ability to execute, since a mismatch with culture will undo it.

### Where architecture and strategy meet

Hewitt argues that the architect and the strategist are becoming one role. Drawing on the broad training Vitruvius expected of architects, he says a modern technology architect should model where the organisation stands, how readily it can move, and what potential lies in its relationships and options. The architect also contains entropy through standards, specifies qualities such as scalability and security, and weighs trade-offs. Done proactively, this makes the architect a contributor to company direction rather than a caretaker of technical rules.

## Disciplined Thinking Before Any Recommendation

### Non-overlapping, complete, and memorable

The book's metapattern is MECE: the items in any list should not overlap and together should cover the whole space. Hewitt pairs it with a preference for short lists of three or five items so that they stick. A literary parody of animal classification serves as a comic example of what a failed taxonomy looks like. The payoff is that executives can trust a recommendation as complete and not tilted toward a favoured option.

### Finding causes rather than patching symptoms

Logic trees break a problem into candidate causes or candidate solutions, and the repeated question 'why?' keeps the team digging until it reaches the root. A well-known story about a monument eroding too quickly shows how this can reveal a cheap fix where an obvious fix would have been costly.

### Hypotheses, probabilities and priorities

Following consulting habits, Hewitt encourages forming a bold early hypothesis from limited data and testing it quickly instead of waiting for complete information. His five-question routine moves from defining the problem to clarifying terms, listing possible outcomes, estimating how likely each is, and scoring the options on ease and impact so the work can be ordered. He warns against false precision and favours informal Bayesian updating expressed as broad ranges. He also cautions against assuming the future will repeat the past, and recommends holding several hypotheses at once and revising them as evidence arrives.

## Situating a Strategy in the World and the Market

### Scanning the environment

PESTEL offers a complete, non-overlapping way to survey the external forces around a business, from government policy to regulation and climate. Hewitt suggests treating it as an annual piece of research and condensing it into appendix slides. Doing so anchors technology recommendations in conditions executives already track.

### Preparing for possible futures

Scenario planning, which originated in Cold War strategic work, uses a workshop of varied leaders to imagine and assess alternative futures. Its purpose is readiness rather than prediction. The Futures Funnel compresses the results into one slide that separates what is possible, plausible, probable and preferred, and the author insists on discarding futures that are wished for but not plausible. Backcasting reverses the usual direction of thought: it begins with a concrete picture of the desired end state and repeatedly asks what must have come just before it, which is why it suits technology roadmaps.

### Competitive position and growth options

Porter's Five Forces helps a technologist describe the competitive pressures a company faces and show where technology protects or improves its position, with a simple colour coding of threat levels. The Ansoff Growth Matrix complements it by laying out the ways a company can grow with respect to its products and markets; a famous copier-industry challenge is cited as an instance of entering new markets with an existing kind of product.

## Turning Business Priorities into Technology Decisions

### Getting the right people on side

Stakeholder alignment starts from a modest list of people and rates each by their power to steer or fund and by how much the strategy touches them. The resulting grid indicates how intensively to engage each person, from occasional check-ins through to joint development of the work. The point is that a technically sound strategy fails without organisational backing.

### Locating value and treating assets as a portfolio

Porter's Value Chain shows where in the business technology can reduce cost or improve activities, and the BCG Growth-Share Matrix helps sort business units by how they should be treated financially. Application Portfolio Management applies the same investment mindset to software: each application is scored on strategic alignment, health and cost, then placed on a grid that points to a course of action. This gives leaders a defensible answer when asked why IT spending is so high.

### Choosing how to acquire capability

Any new capability can be built, bought or obtained through a partnership, and each route trades speed, control and risk differently. Hewitt is frank that partnerships often disappoint and that anything central to the business should be owned. A structured due diligence assessment is the recommended companion to any purchase decision.

### Making architecture binding

The author rejects the idea that formal architecture slows teams down, pointing to the careful design work behind some very successful systems. His Architecture Definition is a document that covers the business, application, data and infrastructure sides of a system and varies in length with the size of the change. Its value depends on being presented to developers, product managers and stakeholders in a defence-style review, and on carrying its nonfunctional requirements into the acceptance criteria of Agile user stories so that quality is tested along with features.

## Packaging and Selling the Strategy

### Drafting the story first

Consultants begin with a ghost deck, in which only the slide headlines exist. Those headlines must carry the entire argument on their own, with body content merely supplying evidence. Testing the narrative before doing the research saves effort and lets others fill in slides once the storyline is agreed.

### Leading with the request

Because executives have little time, the Ask Deck states the requested decision or funding on the first slide, along with a compact summary of the proposal, and treats the rest of the deck as a deeper look at that summary. The story builds tension around a problem or opportunity, lets objective data make the case, presents the plan that resolves it, and then repeats the ask. Supporting material goes in an appendix that may be longer than the deck itself.

### From vision to execution

A roadmap is a one-slide view of major milestones and the end state, built by working backward from the future. A tactical plan then converts approved strategy into concrete work, beginning with durations so that the team considers what can run in parallel before fixing dates. The MergeSort planning method, adapted from the algorithm, has people list work independently, merge the lists, rank items on likelihood and impact, and only then assign owners and deadlines, which limits groupthink.

### Using the patterns at different scales

The book's 39 patterns can stand alone, be combined in clusters for a mid-sized problem such as assessing a vendor acquisition, or be assembled into a full strategy or ask deck. Hewitt's closing message is that architects and technology managers who master them can shift from enforcing rules on developers to influencing where the company goes.

---

**Get *Technology Strategy Patterns* by Eben Hewitt:** [Amazon](https://www.amazon.com/dp/1492040878) · [O'Reilly Media](https://www.oreilly.com/search/?q=Technology%20Strategy%20Patterns)

An unofficial summary. Not affiliated with, endorsed by, or licensed by the author or publisher. It is one reader's notes on the book — not the book, and no substitute for reading it.

[← All summaries](../../)
