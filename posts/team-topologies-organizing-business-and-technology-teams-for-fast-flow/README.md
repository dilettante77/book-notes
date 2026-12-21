<img src="../../covers/team-topologies-organizing-business-and-technology-teams-for-fast-flow.jpg" align="right" width="130" alt="Cover of Team Topologies: Organizing Business and Technology Teams for Fast Flow">

# Team Topologies: Organizing Business and Technology Teams for Fast Flow

*A summary of the book by Matthew Skelton*

Business & Economics · 21 December 2026 · 7 min read

> The book argues that many of the problems people blame on technology are really problems of how people are grouped and connected, and that teams deserve the same deliberate design as the software they build.

## Key ideas

1. Software tends to take on the shape of the communication lines among the people who build it, so structuring teams is a way of choosing an architecture.
2. A stable team, not an individual, is the unit that delivers, and it should be protected and measured as such.
3. A team's mental capacity is limited, and giving it too much to own quietly erodes quality and speed.
4. Four kinds of team and three ways of interacting are enough to describe most of what modern software organizations need.
5. Internal platforms succeed when they are attractive products that teams choose to use, not requirements imposed from above.
6. Where teams are divided should follow natural seams in the domain, such as Bounded Contexts, rather than arbitrary lines.
7. Team structure is never settled; leaders need to watch for signs of friction and keep adjusting.
8. What leaders measure, reward and model decides whether a team-first approach takes hold.

## Why Structure Shapes Software

### Your org chart leaks into your code

Mel Conway noticed in 1968 that systems end up mirroring the communication patterns of the organizations that produce them. The book treats this as a fact of life rather than a tendency to be resisted. Leaders who overlook it often discover that their technical design has been limited by nothing more than how people happened to be grouped.

### Turning the law around

If structure produces architecture, then structure can be used to pursue an architecture. This is the Inverse Conway Maneuver: set up small, autonomous teams with clear ownership of their domains and few shared dependencies, and loosely coupled, independently deployable services are more likely to follow. Organizational design becomes an engineering tool and not merely an HR matter.

### Where to draw the lines

Domain-Driven Design supplies one guide: a Bounded Context, meaning an area with consistent language and models, is a natural territory for a single team, and a team should not straddle several. When contexts must connect, DDD patterns such as Anti-Corruption Layers and Open Host Services keep one side's meaning from seeping into the other. More generally, the book encourages looking for fracture planes, the natural seams in a system or organization, which may follow business domains, compliance needs, geography, risk, technology or user groups. Dividing along a seam is cheap, while cutting across one leaves lasting coordination costs and technical debt.

## Teams, People and Mental Capacity

### The team as the thing that delivers

The book resists treating people as interchangeable resources. Tuckman's model of team development implies that trust and shared context take months to build, so repeatedly reshuffling people sends a team back to the start. Heidi Helfand's work on reteaming accepts that some change is healthy, but argues it should be deliberate and kept to a minimum. Stability, in this view, is worth protecting much as infrastructure stability is.

### Size and trust

Robin Dunbar's research on how many relationships people can sustain underpins the book's guidance on size: roughly five to nine people to a team, in line with Bezos's two-pizza idea, and around 150 people for a wider organizational unit. Past those points, communication overhead outpaces output and trust gives way to formal process.

### Cognitive load as the binding limit

Every team has finite mental bandwidth. When it owns too many services, domains or technologies, quality slips and context switching drains focus. The book distinguishes load that comes from the problem itself, load added by clumsy tooling and process, and load that builds real expertise; the aim is to cut the second, contain the first and make room for the third. In practice this often means fewer services owned more deeply, and it implies that work should be assigned by capacity rather than headcount.

### Environment and psychological safety

Closeness tends to encourage collaboration, while distance pushes people toward formality. Google's Project Aristotle found psychological safety to be the strongest predictor of team performance, and the book uses this to argue for trust-rich environments with clear purpose, which help teams get through the rough patches that recur over a team's life.

## A Vocabulary for Teams and How They Relate

### Four kinds of team, one of them central

The stream-aligned team is the main vehicle for delivering value. It is tied to a single flow of business change, is cross-functional, and owns its work from code through to running in production, able to release and learn without needing outside approval. The other three types exist to support it. Enabling teams bring specialist knowledge, coaching stream-aligned teams for a time and then moving on, which keeps them from hardening into detached centers of excellence. Complicated Subsystem teams look after components needing rare depth, such as codecs or financial calculation, and offer them as services so other teams are spared the burden; they should be rare. Platform teams provide self-service tools and infrastructure that lighten the load for everyone building on top.

### Three ways of working together

Interaction between teams is described through three modes. Collaboration is a close, time-limited partnership useful for novel problems or for shaping an interface; it teaches quickly but costs a lot in load and blurred ownership, so it should end once the interface is clear. X-as-a-Service is the preferred steady state, where one team consumes another's output without needing to understand its internals, which depends on the provider investing in documentation, reliability and usability. Facilitating is how enabling teams operate: they coach and pair, aiming to leave the other team more capable instead of dependent.

### Mismatched modes cause trouble

Much dysfunction comes from using the wrong mode. Endless collaboration leaves ownership unclear, treating an enabling team as a service creates queues, and imposing a service relationship before the interface is understood can freeze poor design in place. Embedding specialists permanently in a stream-aligned team is a common version of this error, since it creates dependency and stops the specialists spreading their knowledge. Leaders are expected to notice which mode is in play and move teams between modes as conditions change.

## Platforms and Bottlenecks in Practice

### Why functional silos slow things down

When development, testing, operations and security sit in separate departments, every change waits at each handoff, and local optimization leaves the whole system slow. The research in Accelerate is cited as showing that high performers minimize handoffs and give small autonomous teams end-to-end ownership.

### Structures that look sensible but fail

Several familiar arrangements are called out as anti-patterns: a bolt-on DevOps team bridging dev and ops, which keeps the divide alive; shared services that try to serve everyone; dedicated testing groups that turn quality into a handoff; and infrastructure teams that approve every deployment and become the choke point. A simple test applies to each: does the arrangement reduce cognitive load and speed flow, or does it create queues and dependencies?

### Platforms as products

A platform that has to be mandated has already failed. Successful platform teams talk to their internal customers, track adoption and satisfaction, keep a roadmap and treat reliability and documentation as features, so that teams choose the platform over rolling their own. The most frequent failure is building what engineers find interesting rather than what stream-aligned teams need. Citing Gartner, the book suggests an internal platform becomes viable at around 200 or more engineers, below which the overhead may outweigh the gains.

### Sharing knowledge across boundaries

Because team boundaries protect focus, learning needs another route. Communities of Practice, which Spotify calls guilds, let people with similar specialisms across teams exchange problems and develop standards on a voluntary, lightweight basis, complementing rather than replacing the formal structure.

## Leading Continuous Change

### Start with an honest picture

Before redesigning, leaders should map how work really flows: where teams wait on each other, where load is plainly overwhelming, and where Conway's Law has already produced unintended architecture. Value stream mapping and team interaction surveys are mentioned as ways to expose the actual bottlenecks.

### Design is never finished

As products mature and organizations grow, the best structure shifts, so the book treats design as an ongoing practice of sensing and adapting rather than a periodic reorganization. It draws on Kotter's dual operating system, a stable hierarchy for running the business alongside an agile network for detecting change. Warning signs include long waits for platform capabilities, an excess of inter-team meetings, teams blocked on others, and growing complaints about load.

### What leaders reward and measure

Citing Deming's claim that most performance variation comes from the system rather than individuals, the book argues that leaders determine whether teams can form at all. Rewarding heroics undermines teamwork, punishing failure destroys safety, and counting outputs such as tickets closed pushes teams to optimize the wrong thing instead of outcomes like customer value and deployment frequency. Leaders need to visibly change what they measure, celebrate and spend time on.

### A vocabulary, not a doctrine

The closing position is that the team types and interaction modes are not dogma but a shared language for discussing structure. Each decision is to be judged by whether it helps value move from idea to customer faster and more sustainably, and an organization that can diagnose and adjust its own structure gains its main competitive advantage.

---

**Get *Team Topologies: Organizing Business and Technology Teams for Fast Flow* by Matthew Skelton:** [Amazon](https://www.amazon.com/dp/1942788819) · [IT Revolution Press](https://itrevolution.com/?s=Team%20Topologies%3A%20Organizing%20Business%20and%20Technology%20Teams%20for%20Fast%20Flow)

An unofficial summary. Not affiliated with, endorsed by, or licensed by the author or publisher. It is one reader's notes on the book — not the book, and no substitute for reading it.

[← All summaries](../../)
