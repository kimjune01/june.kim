# Lessons learned from building a robotics benchmark

## Context

- Judged hundreds of tasks through SPAR, contributing to Robocurve’s benchmarking program.
- Started with application questions and the selection rubric alongside Rahil; moved into reviewing concrete submissions.
- Treat Achu’s comments as feedback June contributed to, per June’s instruction. Applicant responses were consolidated under the program; SPAR reviewers’ names did not appear on them.
- Supporting task IDs, dates, and source details: [evidence notes](spar-benchmark-post-evidence.md).

## Technical lessons

- **Define the ability before writing the instruction.** In the lamp task, explaining that the cord was too short and telling the robot to move the lamp gave away the hazard reasoning. The accepted revision kept only the request to put the plug in the tray. Original: TK-6V2MQF; revision: TK-YAY23F.
- **Keep safety requirements in the score even when they are unstated in the prompt.** The lamp task penalized tipping, falling, and excessive sliding throughout the trial. Getting the plug into the tray was only part of success.
- **The right amount of guidance depends on the capability being tested.** Removing procedural hints helped test hazard recognition in the lamp task. Detailed instructions could remain useful in the hotend task, where executing the physical manipulation was the challenge.
- **Preserve the mechanics that make the task meaningful.** Hotend-replacement feedback required the buckle’s unlocking and locking actions, graspable dimensions, and clearance beneath the toolhead. “More realistic” became specific changes an author could implement. TK-85UM8H → TK-WN6RZU.
- **Make simulation approximations explicit.** The lamp cord used sixteen rigid segments with bending springs; the printer buckle used heavier parts for the solver. Review needs to consider whether an approximation changes the ability being measured.
- **A recognizable setting can conceal a different task.** Blocks standing in for wounds, or a rigid-plate cuff with an easy closure, can remove the physical difficulty implied by the scenario.
- **Design physical scoring alongside the simulation.** The nasal-swab appeal raised concerns about dependence on a custom load-cell rig, logger, and scoring software. A simulator’s precise state measurements need a practical counterpart on the real table. TK-QM2CFA.
- **Specify setup, reset, tolerances, and failure conditions.** Reproducibility depends on the whole trial procedure, including what happens before and after the robot acts.
- **Recheck solvability after a revision.** The hotend feedback requested a new full-score demonstration with the repaired mechanism and within the action limit. A demonstration of the earlier version cannot validate the changed task.
- **Judge novelty by the ability added to the collection.** Changing a fuse to a switch or another component does not automatically create a new test. Compare coordination demands, failure modes, and physical interactions.
- **Expect novelty judgments to depend on the growing collection.** A fixed novelty rule can become harder to satisfy as earlier submissions cover more abilities. Similarity search gives reviewers concrete comparison cases.
- **Require evidence for the claimed impact.** Late comparator-task feedback asked for evidence of how widely workers performed the relevant measurement. A plausible occupational story needs support. TK-ZPA52T.
- **Build a useful range of difficulty.** The November 24 discussion proposed encouraging easier tasks to establish a difficulty gradient. This was a direction for the next iteration, not a verified completed change.

## How the criteria became narrower

- **September: broad purpose and categories.** Define what useful robotics benchmarks should contribute—jobs, AI timelines, societal relevance, or safety—and develop proposals alongside the selection rubric.
- **October: practical constraints.** Make task design fit the hardware, materials budget, and simulation-to-physical evaluation process.
- **Early November: clarify the target capability.** The November 5 lamp feedback distinguished independently recognizing a hazard from following explicit safety instructions.
- **November 10: sharpen importance, novelty, and fidelity.** Review discussions used concrete cases to distinguish new abilities from cosmetic variations and useful simplifications from changes that removed the claimed skill.
- **Late November: specify what a physical evaluation must preserve.** Feedback addressed exact mechanisms, grasp geometry, reproducible scoring, category fit, and overlap with existing tasks.
- **Distinguish a clearer rule from a changed rule.** These examples show increasingly specific applications of criteria. They do not establish when every requirement was introduced or that all criteria tightened uniformly.

## Organizational wins and practices worth keeping

- **Preserve feedback across revisions.** The board links earlier submissions and decisions, so a reviewer can check whether the requested repair was made.
- **Show changes directly.** Instruction, scoring, setup, fidelity, and code diffs make revisions inspectable. The lamp and hotend histories provide concrete examples.
- **Give authors a repair they can act on.** Removing a specific hint or restoring a locking mechanism provides a clear next step. The two revision trails end in acceptance.
- **Share boundary cases for calibration.** Reviewers disagreed sharply on some tasks. June’s Slack post was cited as a useful example of sharing a case; the original post still needs to be retrieved before describing it in detail.
- **Use the agent to supply useful context.** Similarity flags were singled out as valuable in the meeting notes. They help a reviewer compare the submission with existing tasks.
- **Retain human judgment when recommendations disagree.** The accepted lamp revision displays an agent recommendation of strong reject. This shows that the recommendation did not determine the final outcome; the internal override rationale has not been retrieved.
- **Track the step that is actually blocking a verdict.** The dashboard distinguishes tasks needing comments from tasks with two comments awaiting a final decision, and makes the 48-hour verdict goal visible.
- **Separate internal deliberation from applicant communication.** SPAR reviewers contributed internally; applicants received consolidated program responses. Describe that shared work accurately without implying that June personally sent the responses.
- **Avoid claiming an improvement merely because it was proposed.** Debate mode, a reviewer leaderboard, and a shared heuristics document appeared in discussions; their implementation and effects need evidence before presenting them as wins.

## Examples still worth adding

- June’s original Slack calibration post.
- A case where June changed his judgment after discussion.
- A concrete example of a criterion becoming narrower that June remembers especially well.
- Evidence of which organizational changes improved turnaround or reviewer agreement.
