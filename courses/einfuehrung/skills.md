# The skills at a glance

Skills are ready-made instructions that guide your coding agent through the steps of a data science project. You installed them in [week 1](week-01-introduction.md). This page lists what each one does, what you decide at its end and when the course uses it, so you can look it up any time.

**Why several skills and not one?** An agent could run the whole project in one go. The skills stop on purpose at each point where your team should look at the current state and decide: the question, the data decisions, the checks, the experiments, whether a result holds, what you tell your audience. These decisions are yours, and they are where you learn the most. Each skill also leaves a file in your repository, so the next one can start in a fresh session.

**Starting a skill:** type its name into your agent’s chat, for example `/grill-question`. In Codex, write `$` instead of `/` (`$grill-question`).

{% hint style="info" %}
**Not sure which skill comes next? Run `/ask-ds`** (`$ask-ds` in Codex). It reads your team’s canvas and recommends one skill, with one sentence on why. It works at any point of the project.
{% endhint %}

## How the skills work together

![The skills as one process: frame the project (weeks 1–4), then the experiment loop (weeks 5–8) with two ways round: the next card, or back to the plan for a new hypothesis or new data. Telling and finishing runs alongside from week 6.](../../.gitbook/assets/intro-ds-skill-process.png)

You frame the project once (weeks 1–4), then go round the experiment loop: each card is one thing to try, built and judged against card 1. After a card, either write the next one or, for a new hypothesis or new data, go back to the plan first. From week 6, `/to-memo` turns accepted results into a memo; `/tidy-notebooks` and `/ds-retro` finish the project. The slide is from [session 6](week-06-baseline-and-linear-regression.md).

## The skills you start yourself

| Skill | What it does | You decide | In the course |
|---|---|---|---|
| `/ask-ds` | Recommends the skill that fits your situation | Nothing; it only recommends | any time |
| `/setup-ds-project` | Sets up a repository once: canvas, glossary, decision log, checks, experiment log | What goes into the project files; you confirm before they are written | week 1, again in week 3 for the team |
| `/show-canvas` | Shows your canvas as a page in the browser, with empty blocks and new decisions marked | Nothing; it only shows | from week 1, any time |
| `/grill-question` | Interviews you until the decision, questions, audiences and success criteria are sharp | The decision, the questions, the audiences and what counts as success | week 1, week 3 with the team |
| `/explore-data` | Profiles the data and lists the data decisions you need to make | Every judgement call on the data: joins, missing values, what to exclude; which facts become checks | week 3 |
| `/to-analysis-plan` | Writes one plan for the whole project from what you have already decided (your questions, data decisions and features), with no new questions: your hypotheses (for example “warm days sell more rolls”: about the bakery, not about the model, so you can state them before choosing one), what you predict for which row, how you split the data, the baseline and the error measure, and the checkpoints along the pipeline (load, merge, features, split, predictions, scores) | Before any code exists: which hypotheses you test and what result would make you keep or drop each one; when the model is good enough; what each checkpoint must show, for example “the merge keeps the number of rows” or “no training date after the validation start” | week 4 |
| `/to-experiments` | Turns the plan into experiment cards. Card 1 is the simplest complete pipeline: from the raw data to the baseline to a Kaggle file. Every later card changes exactly one thing (one feature, one data decision, one model or one model setting), so you know what made the difference | Which cards are worth the effort and in which order, for example temperature before Kiel Week, or linear regression before a neural network; and each card's rule, for example “keep the new feature only if the error on the validation data (MAPE) drops by at least one percentage point” | week 5 |
| `/implement-experiment` | Builds one experiment, checks first, and logs the result | Whether the checks are the right ones; a check changes only with your agreement | from week 5 |
| `/review-results` | Reviews a result: is it valid, and does it answer the question? | Whether the result holds (accept, redo or drop) and whether you adopt it, for example keep the feature or switch to the new model: the verdicts are yours | from week 5 |
| `/diagnose-surprise` | Finds out why a result is too good, too bad or does not add up | Whether the explanation convinces you | when it happens |
| `/to-memo` | Writes for an audience: decision memo, README section, presentation storyline | What you claim to your audience; nothing is final until you approve it | from week 6 |
| `/tidy-notebooks` | Turns exploratory notebooks into a reproducible pipeline without changing results | The new structure of the code | week 9 |
| `/ds-retro` | After a milestone: turns mistakes into checks, glossary entries and rules | Which improvements to apply | week 10 |

## The skills your agent loads by itself

You do not start these; the agent reads them when the task needs them. You can name them in a prompt (“follow the audience skill”).

| Skill | What it covers | In the course |
|---|---|---|
| `audience` | Writing for decision-makers: action titles, answer first, limits in plain words | from week 2 |
| `leakage` | What may be known in advance, splitting time series, preprocessing and the test set | from week 4 |
| `data-checks` | What a good check is, where checkpoints go, and what to avoid | from week 5 |
| `debug-training` | Checks a neural network step by step before you trust or tune it: fixed seed, a batch of inputs next to labels, starting loss, the number to beat, overfitting a few rows | from week 7 |
| `training-protocol` | Fair comparisons of training runs: several seeds, a compute budget, one setting at a time, every run recorded | from week 7 |

## From spec-driven development to data science

The Spec-Driven Development videos (weeks 3 and 4) show the same idea for software: agree in writing what counts as done before the agent builds, then build in small steps and check each against what you agreed. The skills follow that idea for a data science project:

| In the videos (software) | In this course (data science) |
| --- | --- |
| **Constitution:** mission, tech stack, roadmap | `CANVAS.md` blocks 1–4 (decision, questions, audiences, success) and the section `/setup-ds-project` writes into `AGENTS.md` |
| The agent interviews you, with options to choose from | `/grill-question` |
| **Feature spec:** what to build, the requirements, how you will validate it | The spec part of your analysis plan: your **hypotheses about the bakery** and the **decision rule** for each, what you would accept as an answer |
| **Technical plan:** how to build it | The rest of the plan: data decisions, what is known in advance, the split, the baseline, the error measure and the checkpoints (`/to-analysis-plan`) |
| Validation written before the code | **Checks**: automated tests that the pipeline is right, written first by `/implement-experiment` |
| Task groups | **Experiment cards**, one change each (`/to-experiments`) |
| Implement with a cleared context (`/clear`) | `/implement-experiment`, one card per fresh session |
| Human review against the spec | `/review-results` and your two verdicts per card |
| Fix spec and code together, keep changes small | A new hypothesis goes into the plan before its card; every card changes one thing |
| The `specs/` folder | `CANVAS.md`, `issues/` (plan and cards), `DECISIONS.md`, `experiments/LOG.md`, `checks/` |

In one sentence: **the canvas and the hypotheses are the spec, the split, baseline and checks are the technical plan, the cards are the tasks, and each card's decision rule is its acceptance criterion.**

Where data science differs:

* **The result is not known in advance.** A software feature is done when it does what the spec says. A card can be built correctly and still be rejected, because the model did not beat card 1. Your plan fixes how you will judge a result, not what the result will be; “it did not help” is a valid finding.
* **Hypotheses instead of features.** You write down what you expect about the bakery (“warm days sell more rolls”), not functions to build.
* **The plan grows with what you learn.** A new hypothesis goes back into the plan, with its decision rule, before you run its card. In software a changed spec is the exception; here it is expected.
* **The data is part of what you check.** Checks guard the data and the split (no leakage), not only the code.
* **No branches.** The videos build each feature on its own branch. In this course each card has its own notebook and is committed and synced when it is done.

## Read what a skill does

Every skill is a plain text file, `SKILL.md`. Open the [skills folder](https://github.com/steffen74/agentic-data-science/tree/main/skills/core) (the two neural-network skills are in [`skills/deep-learning`](https://github.com/steffen74/agentic-data-science/tree/main/skills/deep-learning)) and click a skill to see exactly what it tells your agent, for example [`grill-question/SKILL.md`](https://github.com/steffen74/agentic-data-science/blob/main/skills/core/grill-question/SKILL.md). [Learn it in seven lessons](https://github.com/steffen74/agentic-data-science/blob/main/docs/lessons.md) walks through them step by step.

## When a skill does not work

<details>

<summary>The skill is not in the menu</summary>

* Close VS Code completely and open your project folder again. Check that you opened the folder itself, not the folder above it.
* **Codex, Copilot or Cursor:** skills are installed per folder. In a new repository, for example your team repository, install them again with the prompt from [week 1](week-01-introduction.md), step 2.
* **Codex:** start the skill with `$`, not `/`.

</details>

<details>

<summary>You are not sure what the skill is doing</summary>

* Ask your agent: “Which skill are you following, and what is the next step?”
* Open the skill’s `SKILL.md` (see above) and compare.
* Run `/ask-ds` to see where your project stands.

</details>

<details>

<summary>The skill asks something you cannot answer yet</summary>

Say so. An open question is a normal result: ask the agent to note it as open in the canvas or in `DECISIONS.md`, and decide it later as a team.

</details>

<details>

<summary>Still stuck</summary>

Post in the Element course room: which agent you use, which skill you started, and what you see (a screenshot helps).

</details>
