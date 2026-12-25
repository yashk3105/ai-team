<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="./images/hero-phone.svg">
    <img alt="AI Team. The real record of the first finished project: seven tasks and 43 steps by the agents. Two were sent back, five were interrupted, and each task was approved by me at the end." src="./images/hero.svg" width="840">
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

I write a task. A team of AI agents plans it, writes the tests, builds it, reviews it and tests it. Then it waits for my decision: the team can't approve or merge its own work. It has eight roles: a researcher, an architect, a designer, two developers, a reviewer, a QA engineer and a final checker. The picture is the real record of the first project they finished, a [rate limiter](https://github.com/yashk3105/rate-limiter) whose code you can read.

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
| The same mistake comes back | The same fix is paid for twice | The team writes a lesson from its own records, and keeps it only if the mistake stays away |

**Who it's for:** teams that want the speed of coding agents but still have to answer for what they ship. I built it for my own projects, and use it on them.

## How a task moves

<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="./images/steps-phone.svg">
    <img alt="A task moves through plan, tests first, build, review, test and together, and then to my decision. A problem found in review or testing goes back to the developer." src="./images/steps.svg" width="840">
  </picture>
</p>

Small tasks skip the plan, and usually the separate review. A page people see goes to the Designer first: it makes a draft, and later compares the built page with it. When a build divides into two parts, two developers work side by side, and the next task is planned while they build. "Together" runs when several tasks are built in one go: one final check tests all of them on the newest version.

## See it

*Made-up sample data. The numbers in these pictures are not results.*

### The studio

One room for each step. The light is on where the work is. Here the reviewer found a problem, so the developer is on a second try.

![The studio in dark mode: eight rooms from Queue to Your decision. The Build room is lit, with a path below showing 11 minutes of building, a review that sent the work back, and a second try in progress](images/studio.png)

### My decision

What changed, who checked it, and how it got here. Approving merges it on my computer. Nothing is pushed.

![A review panel with a summary, the results of the reviewer and QA, a timeline with one return, and buttons to approve and merge, request changes or discard](images/review.png)

## Measured facts

Counted on December 23, 2026, from the team's own records.

| What | Result | What it shows |
|---|---|---|
| Tasks approved | 34, across four projects | Nothing was merged without my approval |
| Agent steps on record | More than 340, over 26 runs | Every step can be traced afterwards |
| Steps where a check sent the work back | 35 | Problems are caught inside the team, before the task comes up for approval |
| Lessons written from the team's own mistakes | 18 | A mistake becomes advice for the next task |
| The first project | 7 of 7 tasks approved, in 43 steps: 36 passed, 2 sent back, 5 interrupted | The picture at the top is this record |

In the first project, the two steps sent back were sets of first tests that were themselves wrong. The developer reported them and didn't change them.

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
- Agents don't remember earlier runs. They improve only when their instructions do, so new lessons and team versions are marked beside the results.
- After each task the tool notes what went wrong, from its own records: work sent back, my requests for changes, commands that failed three times. The lead may write at most two short lessons from that.
- A lesson starts on trial. It is kept after five tasks in a row without its mistake, and dropped if the mistake returns. I can edit or remove any lesson.
- A mistake that advice can't stop is listed for a fix in the tool, with the evidence. Agents can't change their own instructions, rules or limits.

</details>

<details>
<summary><strong>Many tasks in one run</strong>: building on work that is not approved yet</summary>

- Tasks can build on each other before I have approved any of them. Each one is tested together with the work under it.
- If I ask for changes to one, the tasks built on it wait and are checked again.
- While one task is built, the next one can be planned. Its plan is compared with what changed before it is used.
- At the end, the Checker runs every test on the version that holds all finished tasks. Until then a task says "Built and tested, final check still to come".

</details>

<details>
<summary><strong>Built with</strong>: AI coding agents, Node.js, React and a macOS sandbox</summary>

| | |
|---|---|
| **Agents** | AI coding agents, with a model chosen for each stage |
| **Rules and records** | Node.js, plain files and git |
| **Isolation** | macOS sandbox, one git working copy for each task, a separate headless Chrome for looking at pages |
| **Console** | React 19, esbuild, a small Node.js server |
| **Tests** | 333 for the console and the team's rules |

</details>

Built with AI coding agents; I set the requirements, made the design decisions and reviewed the results. The source code is private. **A walkthrough is available on request** through my [GitHub profile](https://github.com/yashk3105).
