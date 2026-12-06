# The skills at a glance

Skills are ready-made instructions that guide your coding agent through the steps of a data science project. You installed them in [week 1](week-01-introduction.md). This page lists what each one does, what you decide at its end and when the course uses it, so you can look it up any time.

**Why several skills and not one?** An agent could run the whole project in one go. The skills stop on purpose at each point where your team should look at the current state and decide: the question, the data decisions, the checks, the experiments, whether a result holds, what you tell your audience. These decisions are yours, and they are where you learn the most. Each skill also leaves a file in your repository, so the next one can start in a fresh session.

**Starting a skill:** type its name into your agent’s chat, for example `/grill-question`. In Codex, write `$` instead of `/` (`$grill-question`).

{% hint style="info" %}
**Not sure which skill comes next? Run `/ask-ds`** (`$ask-ds` in Codex). It reads your team’s canvas and recommends one skill, with one sentence on why. It works at any point of the project.
{% endhint %}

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

## Read what a skill does

Every skill is a plain text file, `SKILL.md`. Open the [skills folder](https://github.com/steffen74/agentic-data-science/tree/main/skills/core) and click a skill to see exactly what it tells your agent, for example [`grill-question/SKILL.md`](https://github.com/steffen74/agentic-data-science/blob/main/skills/core/grill-question/SKILL.md). [Learn it in seven lessons](https://github.com/steffen74/agentic-data-science/blob/main/docs/lessons.md) walks through them step by step.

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
