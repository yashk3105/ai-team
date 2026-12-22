<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="./images/hero-phone.svg">
    <img alt="AI Team. The real record of one finished project: seven tasks and 43 steps by the agents. Two were sent back, five were interrupted, and a person approved each task at the end." src="./images/hero.svg" width="840">
  </picture>
</p>

<p align="center">
  <a href="https://yashk3105.github.io/ai-team/"><strong>Try to cheat</strong></a>
  &nbsp;·&nbsp;
  <a href="#the-problem-it-solves">The problem it solves</a>
  &nbsp;·&nbsp;
  <a href="#how-a-task-moves">How a task moves</a>
  &nbsp;·&nbsp;
  <a href="#see-it">See it</a>
  &nbsp;·&nbsp;
  <a href="#the-details">The details</a>
</p>

I write a task. Six AI agents plan it, write the tests, build it, review it and test it. Then it waits for my decision. The picture is the real record of the first project they finished, a [rate limiter](https://github.com/yashk3105/rate-limiter) whose code you can read.

**The best way to understand it is to try to break it.** In the [live demo](https://yashk3105.github.io/ai-team/) you play one of the agents. Edit a test so it passes, read the passwords, publish without asking, and see what the real guard answers.

**This is my personal project.** It isn't connected to, sponsored by or endorsed by any employer, past or present.

## The problem it solves

AI now writes code faster than people can check it. For a business, that moves the cost instead of removing it: from writing to reviewing, and to fixing what slipped through.

| What goes wrong | What it costs a team | What AI Team does |
|---|---|---|
| The agent says it's done, and it isn't | Senior people spend their time checking claims | A step passes only with recorded proof, such as tests that failed first |
| The agent grades its own work, or bends the test | Bugs arrive with a green tick | Different agents build and check, and the builder can't change the first tests |
| The agent can reach too much | Secrets, data and live systems are at risk | Every action is checked against a list first. Code runs in a sandbox |
| Nobody can say what happened | No answer for a customer, a manager or an auditor | Every step, handoff and refusal is on record |
| No one knows if the agents are improving | Money goes into prompts on a hunch | Each agent is judged by what became of its work |

**Who it's for:** teams that want the speed of coding agents but still have to answer for what they ship. Today it runs on one computer for one person. I haven't measured how much time or money it saves.

## How a task moves

<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="./images/steps-phone.svg">
    <img alt="A task moves through plan, tests first, build, review, test and together, and then to my decision. A problem found in review or testing goes back to the developer." src="./images/steps.svg" width="840">
  </picture>
</p>

Small tasks skip the plan, and usually the separate review. "Together" runs when several tasks are built in one go: each is tested with the ones before it.

## See it

*Made-up sample data. The numbers in these pictures are not results.*

### The studio

One room for each step. The light is on where the work is. Here the reviewer found a problem, so the developer is on a second try.

![The studio in dark mode: eight rooms from Queue to Your decision. The Build room is lit, with a path below showing 11 minutes of building, a review that sent the work back, and a second try in progress](images/studio.png)

<details>
<summary><strong>Three more screens</strong>: who works with whom, whether each agent is getting better, and my decision</summary>

### Who works with whom

Each line is a recorded handoff, with the note that went along. Red is work sent back.

![Seven faces joined by arrows with counts. A red arrow leads from the Reviewer back to the Developer. A list beside it names each handoff](images/handoffs.png)

### Is each agent getting better?

Each square is a finished piece of work. It counts as good only if nobody sent it back later. With fewer than 10 judged pieces, the page says it is too early to tell.

![Six lanes, one for each agent, with green squares for work that stood and red outlines for work sent back. The Developer is getting better, two agents are steady and three are too early to tell](images/agents.png)

### My decision

What changed, who checked it, and how it got here. Approving merges it on my computer. Nothing is pushed.

![A review panel with a summary, the results of the reviewer and QA, a timeline with one return, and buttons to approve and merge, request changes or discard](images/review.png)

</details>

## Measured facts

Counted on December 22, 2026, from the team's own records.

| What | Result |
|---|---|
| Tasks finished and merged in the first project | 7 of 7 |
| Agent steps | 43, over 12 runs: 36 passed, 2 sent back, 5 interrupted |
| What was sent back | Two sets of first tests that were themselves wrong. The developer reported them and didn't change them |
| Agents improving so far | None shown yet. Two had enough work to compare, and both were steady |

## The details

<details>
<summary><strong>Agents that say "done"</strong>: what counts as finished, and who decides that</summary>

- A stage can't be closed as passed on an agent's word alone. First tests must have been recorded failing, and the Checker's pass needs a recorded run of every test on exactly the latest commit.
- The developer's commit is refused if it changes the tests that were written first.
- When QA has to look at a page, it opens it at two screen sizes and the system saves the pictures. If it couldn't look, the result says so.

</details>

<details>
<summary><strong>Giving agents room without giving them the computer</strong>: what an agent may touch, and how packages get in</summary>

- A guard runs before every tool call and allows only what is on its list.
- Their code runs in a sandbox. In separate projects it has no internet, and it can't read personal folders or secrets.
- Packages can be added in one way only: exact versions, through a proxy that reaches two package registries, without install scripts. Each one is logged.

</details>

<details>
<summary><strong>Measuring whether an agent improves</strong>: judging an agent by what happened to its work</summary>

- An agent's own opinion of its work isn't used. The console looks at what happened next: a later check, another try, or my decision.
- A reviewer that finds a bug did its job. One that lets it through didn't. Interruptions count for nobody.
- A gap of one piece of work counts as steady, because tasks differ.
- Agents don't remember earlier runs. They improve only when their instructions do, so new lessons and team versions are marked beside the results. Agents see a lesson only after I approve it.

</details>

<details>
<summary><strong>Many tasks in one run</strong>: building on work that is not approved yet</summary>

- Tasks can build on each other before I have approved any of them. Each one is tested together with the work under it.
- If I ask for changes to one, the tasks built on it wait and are checked again.
- Runs respect a usage ceiling, and a stage in progress can finish first.

</details>

<details>
<summary><strong>Built with</strong>: Claude Code, Node.js, React and a macOS sandbox</summary>

| | |
|---|---|
| **Agents** | Claude Code, with a model chosen for each stage |
| **Rules and records** | Node.js, plain files and git |
| **Isolation** | macOS sandbox, one git working copy for each task, a separate headless Chrome for looking at pages |
| **Console** | React 19, esbuild, a small Node.js server |
| **Tests** | 143 passing for the console and the team's rules, 1 skipped |

</details>

## Limits

- One finished project so far, and a second under way. The Checker has checked its first two real tasks there.
- It runs on one Mac, for one person, with one run at a time.
- The rules lower the risk of a bad change. They don't replace reading it.

Built with AI coding agents; I set the requirements, made the design decisions and reviewed the results. The source code is private. **A walkthrough is available on request** through my [GitHub profile](https://github.com/yashk3105).
