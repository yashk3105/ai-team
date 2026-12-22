# AI Team

**Six AI agents that plan, build, review and test software together, with a person making every final decision.**

AI Team is a project by [@yashk3105](https://github.com/yashk3105). I write a task. The agents research it, write a spec, write the tests, build it, review it and check it. A finished branch then waits for my decision. A local console shows who is doing what, and whether each agent is getting better.

**This is my personal project.** It isn't connected to, sponsored by or endorsed by any employer, past or present.

## Objective

One AI agent will happily grade its own work. AI Team separates the jobs and doesn't take an agent's word for anything that can be recorded:

- **The one who builds is not the one who checks.** The tests are written first, by a different agent, and the developer can't change them.
- **Evidence, not claims.** Test results, times and refusals are recorded by the system, in files the agents can't write.
- **A person decides.** No agent can merge, push or deploy.

Built with AI coding agents; I set the requirements, made the design decisions and reviewed the results.

The source code is private. This page covers the design and the engineering. **A walkthrough is available on request** through my [GitHub profile](https://github.com/yashk3105). For something the team built, read the code of the [rate limiter](https://github.com/yashk3105/rate-limiter).

| Stack | |
|---|---|
| **Agents** | Claude Code, with a model chosen for each stage |
| **Rules and records** | Node.js, plain files and git |
| **Isolation** | macOS sandbox, one git working copy for each task, a separate headless Chrome for looking at pages |
| **Console** | React 19, esbuild, a small Node.js server |
| **Tests** | 143 passing for the console and the team's rules, 1 skipped |

## Screenshots

*All screenshots use made-up sample data. The numbers in them are not results. Navigation is left out.*

### The studio

One room for each step. The light is on where the work is. Here the reviewer found a problem, so the developer is on a second try.

![The studio in dark mode: eight rooms from Queue to Your decision. The Build room is lit, with a path below showing 11 minutes of building, a review that sent the work back, and a second try in progress](images/studio.png)

### Who works with whom

Each line is a recorded handoff, with the note that went along. Red is work sent back.

![Seven faces joined by arrows with counts. A red arrow leads from the Reviewer back to the Developer. A list beside it names each handoff](images/handoffs.png)

### Is each agent getting better?

Each square is a finished piece of work. It counts as good only if nobody sent it back later. With fewer than 10 judged pieces, the page says it is too early to tell.

![Six lanes, one for each agent, with green squares for work that stood and red outlines for work sent back. The Developer is getting better, two agents are steady and three are too early to tell](images/agents.png)

### My decision

What changed, who checked it, and how it got here. Approving merges it on my computer. Nothing is pushed.

![A review panel with a summary, the results of the reviewer and QA, a timeline with one return, and buttons to approve and merge, request changes or discard](images/review.png)

## How a task moves

```mermaid
flowchart LR
    Q[Queue] --> P[Plan<br/>Researcher, Architect]
    P --> T[Tests first<br/>QA Engineer]
    T --> B[Build<br/>Developer]
    B --> R[Review<br/>Reviewer]
    R --> V[Test<br/>QA Engineer]
    V --> C[Together<br/>Checker]
    C --> Y[My decision]
    R -. sent back .-> B
    V -. sent back .-> B
    C -. sent back .-> B
```

Small tasks skip the plan, and usually the separate review: QA still writes the first tests and checks the result. The Checker runs when several tasks are built in one go: it tests each one together with those before it.

## Hard problems and how I solved them

### 1. Agents that say "done"

- A stage can't be closed as passed on an agent's word alone. First tests must have been recorded failing, and the Checker's pass needs a recorded run of every test on exactly the latest commit.
- The developer's commit is refused if it changes the tests that were written first.
- When QA has to look at a page, it opens it at two screen sizes and the system saves the pictures. If it couldn't look, the result says so.

### 2. Giving agents room without giving them the computer

- A guard runs before every tool call and allows only what is on its list.
- Their code runs in a sandbox. In separate projects it has no internet, and it can't read personal folders or secrets.
- Packages can be added in one way only: exact versions, through a proxy that reaches two package registries, without install scripts. Each one is logged.

### 3. Measuring whether an agent improves

- An agent's own opinion of its work isn't used. The console looks at what happened next: a later check, another try, or my decision.
- A reviewer that finds a bug did its job. One that lets it through didn't. Interruptions count for nobody.
- A gap of one piece of work counts as steady, because tasks differ.
- Agents don't remember earlier runs. They improve only when their instructions do, so new lessons and team versions are marked beside the results. Agents see a lesson only after I approve it.

### 4. Many tasks in one run

- Tasks can build on each other before I have approved any of them. Each one is tested together with the work under it.
- If I ask for changes to one, the tasks built on it wait and are checked again.
- Runs respect a usage ceiling, and a stage in progress can finish first.

## Measured facts

Counted on December 22, 2026, from the team's own records.

| What | Result |
|---|---|
| First project | A [rate limiter](https://github.com/yashk3105/rate-limiter) in Python and Java |
| Tasks finished and merged | 7 of 7 |
| Agent stages | 43, over 12 runs |
| Problems caught on the way | Two sets of first tests that were themselves wrong, reported by the developer |
| Agents improving so far | None shown yet. Two had enough work to compare, and both were steady |

## Limits

- One finished project so far. The Checker is tested, but hasn't worked on a real project yet.
- It runs on one Mac, for one person, with one run at a time.
- The rules lower the risk of a bad change. They don't replace reading it.

## Contact

For a walkthrough or questions, see my GitHub profile: [@yashk3105](https://github.com/yashk3105).
