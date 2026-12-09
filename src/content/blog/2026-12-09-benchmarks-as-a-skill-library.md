---
variant: post
title: "Benchmarks Are a Skill Library"
tags: coding, cognition, methodology
---

- **The benchmark specifies the skill. The model implements it. The planner composes it.** Robotics benchmarks could become a shared library of executable capabilities.

- [Hoare logic](https://en.wikipedia.org/wiki/Hoare_logic) supplies the shape: `{preconditions} skill {postconditions}`. A skill describes when it can run and what successful execution establishes.

- A benchmark's reset function prepares a starting state. A reusable skill also needs to recognize valid starting states produced by other skills.

- A planner chains skills when one skill's postconditions satisfy the next skill's preconditions: strip wire, crimp terminal, insert terminal. Contracts must specify tolerances, hardware requirements, and what must remain unchanged.

- **The implementation is swappable:** a scripted controller, learned policy, vision-language-action model, or human operator. Substitution requires meeting the same contract on compatible hardware.

- The hierarchy is recursive. An orchestrator composing smaller skills can implement a larger skill behind the same interface.

- Evaluators are swappable too. A cheap vision-language model could classify visible conditions; sensors and tests establish properties an image cannot. Insufficient evidence means unknown.

- The same evaluators can check preconditions, detect completion, supply rewards, benchmark policies, and trigger recovery.

- Successful completion does not imply safe execution. Independent [runtime verification](https://en.wikipedia.org/wiki/Runtime_verification) and interlocks must enforce constraints throughout the action.

- A contract states an obligation; a benchmark measures performance. Passing trials does not prove the obligation always holds, especially on unfamiliar states produced by other skills.

- [ClevrSkills](https://proceedings.neurips.cc/paper_files/paper/2024/file/439539557e9ba0d04055773ff1f3241c-Paper-Datasets_and_Benchmarks_Track.pdf) already builds tasks from predicates and supplies corresponding solver policies. Extend that pattern into independently published, interchangeable skill packages.

- Robotics progress could accumulate in shared contracts, evaluators, and compositions. Better models would upgrade implementations inside an ecosystem that already knows how to use them.
