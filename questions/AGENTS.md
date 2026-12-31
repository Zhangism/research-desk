# Question library rules

These rules are for research that starts from a real task and designs a new method or improves an existing one. The researcher decides on goals, trade-offs and effort. AI can look up material, compare options, point out hidden conditions and propose experiments, and marks clearly where each suggestion comes from. Do not write to the library when the user only wants to discuss.

## 1. Entry point and responsibilities

The main index `INDEX.md` is the only place that records stage and next step. Each question has a fixed number such as `R001`. Before creating one, check the index, the working folders, current projects and, where needed, the archive, and take the next unused number. When a project is renamed, keep the old name so that it can still be found.

| Folder | Content | How it is kept |
| --- | --- | --- |
| `10 questions/` | Leads, candidate tasks, comparisons and current judgments | One card per question. A single observation is enough to start |
| `20 projects/` | Entry point, full plan, system model and similar files of each active project | Move the original card here when the project starts. Keep one current version of each working document |
| `30 my papers/` | The researcher's own manuscripts or published papers | State the actual version. Update submission, review and publication status from reliable sources |
| `90 archive/` | Originals, replaced plans, finished or dropped questions | Keep the number, links, date and reason |

Write new cards from the [question template](templates/question.md). The file name is the number plus `.md`, such as `R001.md`.

The working folder can be private cloud storage or a local directory. Use stable file links, and repair references when a move changes relative paths. Code, individual experiments and paper projects stay in their own project. Sync across libraries only with explicit authorization, and explain the conflict first if both sides have changed.

## 2. Finding a starting point in the task

First write down what should improve, such as accuracy, scope, data cost or deployment cost. Starting points can be combined.

- **A method falls short.** State which step shows which behaviour under which conditions. Record the authors' statements, reproduced experiments and guesses about the cause separately.
- **A narrower task.** Compare the training supervision, the inputs available in actual use, the outputs and whether extra measurements are allowed. State which changed condition creates independent value.
- **An existing idea.** Start from a representation, an algorithm or a practice from another field. State what is kept, what is changed and which specific problem it solves. Analysis serves the method design, and the research question decides whether a theoretical derivation is needed.

If there is only a broad task, add one line to the index. Create a card once the observation and the next step are clear. Organize a long plan around one research goal that can be judged on its own, and keep the main line, extensions and necessary comparisons.

## 3. Internal duplicates and published work

1. Search internal records by task, training supervision, inference inputs, outputs and real constraints. If several models, losses or experiments answer the same question, compare them on the existing card. Split a card only if the goal or conditions differ in substance and need a separate decision on effort.
2. Check the index, relations, records and, where needed, source texts in the paper library. Mark the closest work, where the evidence is and what it actually covers. Refer to papers by `paper_id` and to knowledge cards by title. If the closest work is not in the library yet, give its title and link and suggest adding it. Search published literature further as needed, and note the date, scope and what remains to be checked. No match only means that nothing was found within this scope.
3. Use the index and maps of the knowledge library to find reusable mechanisms. State which step each one solves and which assumptions it needs. Distinguish the authors' conclusions, the researcher's judgments, open conflicts and AI proposals. If the other libraries are not connected, record the source texts and existing notes directly.
4. If existing work covers the original idea, keep the evidence and the reason for narrowing it. Continue if a difficulty worth solving remains. If the overlap is complete, suggest merging or pausing.

## 4. Developing the idea together

Resolve one specific problem per round. State whether the change concerns the input, representation, training objective, solver or inference. Describe the expected benefit, the cost and the conditions under which it may fail. Keep a simple approach that does the same job before considering complex modules.

The smallest useful check can be verifying one passage of a paper, looking at a few failure cases, checking a data field or running one controlled experiment. State what is held fixed, what is varied, what is observed and what each result would lead to. Distinguish early observations, finished experiments, expected benefits, AI suggestions and decisions already made. Fill in a target venue only from information the researcher provides.

## 5. Updates, projects and archive

- Use these stages as needed: lead, to refine, checking prior work, refining the method, pilot, active, paused, finished, dropped. Record the scope of the literature check, the maturity of the method and the conditions for starting separately. A candidate becomes active, finished or dropped only after the researcher confirms.
- The top of the card states the current task and the text holds the current version. For substantial changes, note the date, the earlier idea, the change and its reason, the source and the next step. Keep useful reasons for rejecting an option. Detailed versions and experiment logs belong in version control or the project.
- Update the main index, the affected cards and the related plans in the same round. Compare versions before writing. Afterwards check that numbers are unique, links to and from the index work, stages agree and the next step can be carried out. Permissions and sharing stay unchanged.
