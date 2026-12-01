# Lessons learned from building a robotics benchmark

## Context

- Judged hundreds of tasks through SPAR, contributing to Robocurve’s benchmarking program.
- Started with application questions and the selection rubric alongside Rahil; moved into reviewing concrete submissions.
- **We initially accepted benchmarks, then switched to accepting individual tasks because we found too much task overlap.** Each bundle was supposed to establish something in aggregate; selecting tasks individually lost some of that inference. June supplied this tradeoff directly; the transition date is not yet pinned down.
- Treat Achu’s comments as feedback June contributed to, per June’s instruction. Applicant responses were consolidated under the program; SPAR reviewers’ names did not appear on them.
- Supporting task IDs, dates, and source details: [evidence notes](spar-benchmark-post-evidence.md).
- Expanded research: [120 decision records](spar-benchmark-task-sample.md) across four teams, November 5–24; 80 have written feedback attributed to Achu. Fourteen task detail pages inspected in total. This is a purposive sample of submission versions, not 120 independent task ideas or a count of June's lifetime reviews.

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
- **Adding an object is different from testing its use.** A humanoid-leg revision added bolts and a screwdriver as props but did not use or score them. My visible comment was “demo video does not involve fasteners.” The next request specified starting and tightening two M3 bolts, with matching scoring and demonstrations. TK-EYC3T9 → TK-A7F9M5 → TK-ZL2MBB.
- **Remove incidental mess without removing the ability.** The mirror-inspection task replaced a wet trace and custom light with a printed patch and a commercial lighted mirror. The revision preserved inspection through a narrow gap while simplifying reset and avoiding a drying-time constraint. TK-39HZTZ → TK-7CVH8J.
- **Make the score inspectable on the physical result.** For a smear task, feedback asked for visible ridges or a second film edge in a photograph instead of timing and distance measurements from video. Choose an observable proxy that still measures the intended failure. TK-6SNFEJ.
- **Measure the mechanics that matter.** Replacing an expensive arm with a cheap one did not establish matching torque-off dynamics. A wafer-box substitute still needed measured cushion force and latch torque within the robot's capability. TK-6YUJWA; TK-5WZXKQ.
- **Initial conditions are part of task difficulty.** Requests to start a pouch or paper flat, and jump leads loose in a pile, prevented convenient staging from removing the handling problem. TK-N5GU6U; TK-PH7XKD; TK-MKGN7L.
- **Specify what another lab must buy.** “A folding stool,” “tube caps,” or “a BRIO Labyrinth” leaves meaningful variation. Review repeatedly asked for a model, purchasable layout, or reproducible drawing. TK-TN4M9Z; TK-B85W57; TK-TP38XF; TK-GZYPZG.
- **A successful script may have information the robot cannot observe.** The tether-recovery response asked for a full-score demonstration using robot-observable information. A low model score alongside a privileged-state demonstration does not by itself establish a useful benchmark. TK-RLZC9K.
- **Bind demonstrations to task versions.** A revised suction-liner closure still used old recordings and had pending revised scores; specifying dimensions was not enough to demonstrate retention during carrying. TK-AKVPF9.
- **Judge novelty by the ability added to the collection.** Changing a fuse to a switch or another component does not automatically create a new test. Compare coordination demands, failure modes, and physical interactions.
- **Expect novelty judgments to depend on the growing collection.** A fixed novelty rule can become harder to satisfy as earlier submissions cover more abilities. Similarity search gives reviewers concrete comparison cases.
- **Require evidence for the claimed impact.** Late comparator-task feedback asked for evidence of how widely workers performed the relevant measurement. A plausible occupational story needs support. TK-ZPA52T.
- **Build a useful range of difficulty.** The November 24 discussion proposed encouraging easier tasks to establish a difficulty gradient. This was a direction for the next iteration, not a verified completed change.

## How the criteria became narrower

- **Making tasks runnable on a benchtop dulled the original ambition.** We initially wanted to accept ambitious tasks. As physical execution approached, we increasingly selected tasks that simulated well and were easy to set up on a benchtop. That requirement narrowed what we could attempt, including otherwise compelling tasks. This was a cost of making the evaluation runnable, alongside the gains in practicality.
- **Nominal eligibility was broader than the practical scope.** Other embodiments were mentioned as potentially acceptable, but no team submitted tasks performed by humanoids, and tasks requiring more space were rejected. Leaving the door open to an embodiment did not produce coverage of it. The humanoid-assembly examples here use bench-mounted arms to manipulate humanoid parts; they do not test a humanoid performing the task.
- **Simulation and physical setup imposed different limits.** Fluid behavior and viscosity were difficult to simulate; some real equipment was too expensive to acquire. These constraints excluded otherwise interesting tasks. The reviewed examples show the practical responses: a smear task used an estimated rule instead of liquid simulation, while microscope and robot-arm tasks needed cheaper equipment. TK-6SNFEJ; TK-GRQ6XF; TK-6YUJWA.
- **A possible turning point: Robocurve became the physical operator.** My recollection is that the driving principle shifted when Robocurve moved into a warehouse and was expected to run the benchmarks there themselves. That helps explain the emphasis on tasks the team could procure, set up, execute, score, and reset in person. The timing and its relationship to the switch from benchmarks to tasks still need pinning down.
- **The central transition: from accepting benchmarks to accepting tasks.** Bundles were meant to support an aggregate claim, but we found too much overlap among tasks. Switching to individual acceptance let us select at the level where overlap occurred, while losing some of the bundles' intended inference. The later task reviews document that task-selection phase; they should not be projected backward onto the entire program.
- **September: broad purpose and categories.** Define what useful robotics benchmarks should contribute—jobs, AI timelines, societal relevance, or safety—and develop proposals alongside the selection rubric.
- **October: practical constraints.** Make task design fit the hardware, materials budget, and simulation-to-physical evaluation process.
- **Early November: clarify the target capability.** The November 5 lamp feedback distinguished independently recognizing a hazard from following explicit safety instructions.
- **November 10: sharpen importance, novelty, and fidelity.** Review discussions used concrete cases to distinguish new abilities from cosmetic variations and useful simplifications from changes that removed the claimed skill.
- **Late November: specify what a physical evaluation must preserve.** Feedback addressed exact mechanisms, grasp geometry, reproducible scoring, category fit, and overlap with existing tasks.
- **Distinguish a clearer rule from a changed rule.** These examples show increasingly specific applications of criteria. They do not establish when every requirement was introduced or that all criteria tightened uniformly.
- **Use revision chains for the strongest evidence of narrowing.** “Add fasteners” became “start and tighten two M3 bolts,” while a general reproducibility concern became exact equipment, cleanup, and measurement requests. Novelty rejection already appears November 5 and fidelity objections by November 11–12; avoid presenting these as newly invented late-November requirements.
- **Keep exceptions visible.** The accepted humanoid-leg revision displays sub-full-score demos across three PCs. An accepted contour-gauge task still carries a request for a specified profile. Acceptance alone does not prove every criterion was satisfied or every task physically validated.

## Organizational wins and practices worth keeping

- **Who runs the evaluation shapes what can be accepted.** Taking responsibility for physical execution makes equipment sourcing, cleanup, reset, and scoring part of the operator's workload. The warehouse move offers a practical explanation for increasingly concrete review requirements; it does not by itself establish that evaluations were completed or became more efficient.
- **Feasibility shapes both ambition and coverage.** The benchtop setting helped define which tasks we could accept, and therefore which abilities the collection could speak to. Lesson: keep track of the ambitious tasks excluded by the setup constraints so the resulting benchmark's claims stay within what it actually measures.
- **Changing the unit of acceptance has an inferential cost.** Task-level selection addressed overlap, but a collection of individually useful tasks does not automatically support the claim a deliberately assembled bundle was meant to establish. The lesson is to track both what each task adds and what the selected collection lets us conclude.
- **Preserve feedback across revisions.** The board links earlier submissions and decisions, so a reviewer can check whether the requested repair was made.
- **Show changes directly.** Instruction, scoring, setup, fidelity, and code diffs make revisions inspectable. The lamp and hotend histories provide concrete examples.
- **Give authors a repair they can act on.** Removing a specific hint or restoring a locking mechanism provides a clear next step. The two revision trails end in acceptance.
- **Distinguish an unfinished request from a new one.** Wafer-box feedback acknowledged the cheaper discs, repeated the unresolved force measurements, and explicitly labelled the equipment-cost request as new. This makes a revision's obligations easier to follow. TK-5WZXKQ.
- **Acknowledge a successful repair before changing the framing.** The ECG-lead appeal response recognized that requested changes had been made, then asked for a generic cable-testing context and occupational evidence. TK-3Q54D7.
- **Preserve the difference between individual comments and the consolidated verdict.** Three newly inspected pages expose June's internal comments. They do not always match the final response: for the smear task, June suggested including sample deposition, while the applicant response focused on photographic scoring. The record supports shared deliberation, not sole authorship of every Achu response.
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
