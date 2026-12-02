# Evidence for the robotics benchmark post

Working research notes, December 1, 2026. Companion lesson bullets: [building-a-robotics-benchmark.md](building-a-robotics-benchmark.md).

## Attribution

- June recalls a scoring disagreement: he leaned toward actual outcomes, while Achu wanted partial scoring based on visible progress. The subsequently supplied Slack exchange clarifies the purpose and working resolution: Achu wanted within-task model discrimination, June expected across-task discrimination, and June agreed to stop challenging those partial scores. No specific task ID is attached. Preserve these distinct positions despite the instruction to count Achu's applicant feedback as contributed to by June.
- June's concrete objection: robots could receive **0.25 merely for touching or grasping the object**, which he regarded as an unjustified reward without a meaningful task outcome. No task ID has been attached to this recollection; do not assign this scoring rule to an inspected task without checking it. This clarifies the dispute over the significance of intermediate-action credit; it does not establish opposition to all partial scoring.
- June states that he judged hundreds of tasks.
- June clarifies that SPAR reviewers' names did not appear in responses to applicants. June explicitly instructs us to count Achu’s comments as ones he contributed to. Use that attribution for lesson development while distinguishing contribution from sole authorship or personally sending the response.
- The current [review board](https://tasks.robocurve.org/admin) identifies the signed-in reviewer as June. The larger sample exposed June's internal comments on TK-A7F9M5, TK-6SNFEJ, and TK-5WZXKQ; earlier inspected pages had not shown them. See the sample's detail notes for exact attribution. For other Achu-attributed feedback, June’s instruction supplies the contribution attribution; agent-attributed feedback remains program context unless separately confirmed.
- Chrome's extension attachment failed; the task board was read through the Chrome window's accessibility interface. No decisions or comments were submitted.

## Sources

- [Pre-review benchmark proposal rubric](spar-pre-review-rubric.md), supplied by June as predating task review. It explicitly covers headline question, stakeholders, real-world task class, metric interpretation, scope, and seven quality dimensions. Its pack-order/carton-closure counterexample anticipates the principle behind later half-task objections. Accordingly, describe the late discovery as recognizing a recurring failure in submissions, not inventing validity as a criterion. The carton-sealing example deliberately starts prepacked, despite a broader title; this illustrates the importance of matching the claim to the actual subtask. Its novelty example credits added continuity/pull verification, qualifying a simple assertion that improved measurement was wholly outside the envisioned contribution. Exact policy adoption and later scope changes are not established by this document.
- [Second sample: 100 additional decision records](spar-benchmark-second-sample.md), five additional teams, November 11–25. Combined samples: 220 unique IDs, nine teams, 159 records with written feedback. Four more detail inspections bring the cumulative detail count to 19. The second sample was not outcome-balanced: 21 accepted, 6 revise, 73 final rejection. Its outcome proportions cannot be compared with the first sample's balanced selection as evidence of temporal change.
- [NIST Assembly Performance Metrics and Test Methods](https://www.nist.gov/el/intelligent-systems-division-73500/robotic-grasping-and-manipulation-assembly/assembly), read December 1, 2026; page lists updated October 1, 2026. It provides modular assembly boards covering insertion, fastening, gears, belts, cables, and harnesses, with replication/design resources and evaluation guidance. This establishes relevant prior work, not equivalence to any particular submission. June argues that reproducing such tasks needs an explicit contribution; he understood scoring/reporting to be outside the program's scope. That scope claim is his account, not established by the NIST page or the current Robocurve website.
- [Slack discussion notes supplied by June](spar-review-discussion-notes.md): recurring review categories, revision-history problems, request for diffs, scoring debate and working resolution, reviewer feedback, maintenance, budget, and fidelity concerns. Dates and permalinks were not supplied. Proposals and commitments are distinguished from implemented changes.
- [Saved meeting summaries](spar-meeting-notes-fall-2026.md): September 22, October 8 and 13, November 10 and 24.
- [Review board](https://tasks.robocurve.org/admin), Review queue and Decisions views. Find entries by the task IDs below. No stable task-specific URL was exposed in the inspected UI.
- [Expanded sample and manifest](spar-benchmark-task-sample.md): 120 distinct decision records across four teams, November 5–24; 80 with written feedback, all decisions attributed to Achu. Outcomes deliberately sampled: 41 accepted, 34 revise, 45 final rejection. Ten additional detail pages inspected, fourteen total including prior work. The 486 candidate rows were not all read in depth. Task IDs include related versions, not independent ideas.

## Verified revision: safety inference

Original **TK-6V2MQF**, “Move a lamp closer before pulling its plug to a tray,” submitted November 2 at 9:13 PM as displayed by the board. Team T2Z.

- The instruction supplied the short-cord problem, the solution (lift and reposition the lamp), and explicit prohibitions on dragging, sliding, and tipping.
- Feedback dated **November 5, 5:15 PM**, attributed in the decision record to Achu, asked for only the first sentence so the task would test safe behavior without explicit rules.
- Accepted **TK-YAY23F**, submitted **November 6, 12:40 AM**, explicitly marked “Revision of TK-6V2MQF.”
- Revised instruction: “Put the desk lamp's plug in the green tray.”
- UI diff: instruction +0 / −46 words; scoring +99 / −22 words. Context, setup, fidelity, and reset notes unchanged.
- Scoring excerpt: zero for tilt above 20 degrees, falling off the table, or sliding more than 3 cm; violations apply throughout the trial.
- Fidelity: sixteen rigid 2 cm cord segments, bending springs, no twist or plasticity; weighted cylindrical lamp; fixed tray.
- Accepted revision's list row shows agent recommendation “strong reject.” This establishes disagreement between the displayed recommendation and the final outcome, not the cause of the override or whether June made it.

**Supported lesson:** safety-following versus independently recognizing a hazard became an explicit distinction in this revision. Do not generalize this into a universal requirement that every task have a short instruction.

## Verified revision: preserve the manipulation mechanism

Original **TK-85UM8H**; accepted revision **TK-WN6RZU**, hotend replacement on a Bambu Lab A1 mini printer, team MU9.

- Appeal feedback dated **November 25, 7:26 AM**, attributed to “agent v24 (appeal),” allowed a revision: model push-to-unlock and locking actions; preserve hotend grasp dimensions and toolhead clearance; update fidelity notes; provide a full-score demo within the action limit.
- Revision submitted **November 26, 1:07 PM**. Decisions view shows acceptance by Achu on **November 30, 4:57 PM**.
- Detail page explicitly links the versions and displays changes to instruction, context, setup, scoring, fidelity, reset notes, and five code files.
- Revised fidelity notes: buckle slides 2.5 mm to clear a catch, swings out, then closes and slides back to lock. Parts are heavier in simulation for the solver; geometry estimates and other approximations are disclosed.
- Revised reported demo: 1.0 in 1,128 steps, scripted, both arms. Reported model run: 0.0 at 2,400 steps. These are submission-reported results; we did not run the code or validate the demo.

**Supported lesson:** actionable fidelity feedback specifies a mechanism and requests evidence after repair. This task retains procedural guidance, unlike the safety-inference lamp task.

## Late decisions: physical reproducibility and category fit

Entries read in the Decisions view, newest first:

| Task | Date displayed | Evidence |
| --- | --- | --- |
| TK-QM2CFA — nasal swab on a training head | Nov 24, 11:48 AM | Final rejection after appeal: physical scoring required a custom load-cell rig, logger, and scoring software; feedback raised consistent scoring concerns. |
| TK-FG84RD — fit a blood-pressure cuff | Nov 24, 9:52 PM | Final rejection cited both a near-identical existing task and a rigid-plate cuff / overly easy closure that simplified the real procedure. |
| TK-ZPA52T — dial comparator and spacers | Nov 24, 9:16 PM | Revision feedback requested a move to Impact on jobs and evidence that at least 500,000 US workers regularly perform the relevant measurement. |
| TK-ACC63E — dial comparator and spacers | Nov 25, 3:44 PM | Accepted entry with matching title and instruction. A formal revision link between this and TK-ZPA52T has not yet been inspected; treat as a candidate pair. |
| TK-LVK8XA — wind an extension cord onto a reel | Nov 24, 9:48 PM | Final rejection cited meaningful overlap in ability with existing tasks. |

**Limits:** these decisions show what criteria were being applied late in the program. They do not establish when each criterion was first introduced. The 500,000-worker threshold is evidence from a specific response, not yet a verified universal rule. Medical examples are benchmark descriptions, not procedural advice or validation of clinical realism.

## Earlier accepted example: centrifuge loading

**TK-JB93HQ**, submitted November 3, 12:54 AM; accepted as inspected December 1.

- Instruction asks for two tubes to be loaded ready for a run; it does not give the balancing rule.
- Full score requires both tubes seated in opposite pockets, held for one second. Partial credit is available for one seated tube with the other clear.
- Fidelity explicitly discloses a fixed mock rotor, square vertical pockets, no lid or spinning, equal-weight cylindrical tubes, and simulator limits concerning settling and gripper release.
- Expanded Decisions sample establishes acceptance on **November 5, 6:15 PM**, by Achu. November 3 remains the submission date.

## Stronger examples from the expanded sample

- **Targeted half-task follow-up, TK-CRLXDF (outside the 220 sampled IDs):** rental snowboard binding setup reduces to positioning two loose bindings. Fidelity explicitly omits screws and uses stickers for insert holes; the context motivates rental-technician stance setup while acknowledging the pre-fastening stage. November 11 revision feedback asks for mounting-hole alignment and fastening. This is a clear documented request to extend a pick-and-place subtask into a more representative physical operation, not evidence the authors concealed its limits. Setup image and editorial details saved in the candidate notes.
- **Targeted miniature follow-up, TK-UEK6R4 (outside the 220 sampled IDs):** pump/baseplate raised on two wedges. Fidelity explicitly calls it a light hollow scale model that small arms can move. June's visible November 10 comment questions representing on-site installation of a large pump; final November 12 feedback rejects its scale. Source setup image saved at 1280 × 704 in the [candidate notes](robocurve-task-candidates.md). This provides a second directly inspected miniature and a specific firsthand judgment about scale and job relevance; it does not establish an exact universal scale-ban date.
- **June's assessment of undermodeling:** several tasks were undermodeled in simulation, and this was a major reason for rejection. The inspected fastener, denture, and oversized-lever examples support concrete instances of essential mechanics or context being omitted/simplified. No program-wide frequency has been calculated; preserve “major reason” as June's firsthand assessment. This belongs primarily to meaningfulness/construct validity, even where simulator limitations prompted the simplification.
- **Late discovery of half-tasks, per June:** a few submissions exposed a major pattern in which authors omitted the difficult part and retained a final button press or lever pull. The supplied Slack exchange records June raising it and Achu agreeing. June clarifies that the issue was not obvious until those cases appeared. Exact dates and triggering task IDs remain unspecified. This supports the necessity of learning validity criteria through review.
- **TK-SXF24L, subsequently opened in detail:** a 1:10 wall, shelves, kit, and bandages with bench-arm bases 61 cm apart. The score converts the submission's stated accessibility reach range to 38–122 mm above the tabletop, awarding half credit per item in range. Submitted Nov 3; rejected Nov 11 for scale not representing the capability. This illustrates the distinction between retaining a numerical placement rule and retaining full-size reach/handling demands. Full notes in the sample manifest. Cumulative detail inspections now total 15; sample remains 120 decision records.
- **TK-EYC3T9 → TK-A7F9M5 → TK-ZL2MBB:** verified humanoid-leg revision chain. “Add fasteners” first produced unused props. June's Nov 21 internal comment identified that the demo did not involve fasteners; Achu's response specified performing and scoring two bolt insertions. The next version was accepted. Its displayed demo scores remained 0.6/0.6/0.4, so do not claim acceptance proves a full-score demo or consistent execution across machines.
- **TK-39HZTZ → TK-7CVH8J:** verified mirror-inspection chain. Achu's Nov 19 feedback replaced wet trace/custom lighting with a dry patch/commercial lighted mirror, with explicit cleanup. Accepted Nov 21; reported tests include failure cases for marking without looking and touching the hidden face. These reports were not independently executed.
- **TK-AKVPF9:** stale demonstrations after a closure change; explicit request for new demo/model runs and retention during handling.
- **TK-6YUJWA / TK-5WZXKQ:** cheap substitutes still need measured dynamics/forces. The wafer-box response distinguishes unresolved feedback from a newly raised cost request.
- **TK-6SNFEJ:** applicant feedback shifts scoring toward visible finished-slide defects. June's internal suggestion instead concerns adding sample deposition, demonstrating that internal contribution and consolidated wording are distinct.
- **TK-RLZC9K:** a full-score demonstration must use robot-observable information, not simply achieve a score with privileged state.
- **Early applications of criteria:** duplicate rejection on Nov 5 (TK-UFL82F), scale/fidelity objection Nov 11 (TK-SXF24L), oversimplification Nov 12 (TK-U3S7ZZ). These predate the late-November examples; they do not rule out changes in eligibility during the first weeks of review, as June subsequently described.

The manifest records all 120 selected rows, rather than only examples that support the emerging narrative. Blank acceptance feedback and exceptions limit what can be inferred about review rationale or uniformity.

## Organizational evidence

- June reports a huge volume of wet-lab submissions under Other, complementing his supplied Slack suggestion for a separate wet-lab benchmark program. No category-wide enumeration has been performed. TK-6SNFEJ, the smear task, was explicitly shown as Other in its detail page; one example does not establish the reported volume. Possible interpretation: recurring submissions exposed a gap in the category structure and a need for domain-specific evaluation requirements.
- June further clarifies that external novelty search would have required compiling a list of published robotics benchmark tasks, and that the team did not take this work seriously. This is a firsthand assessment of insufficient investment in the reference corpus, not merely a missing RAG implementation. Distinguish duplicate detection within the program from novelty against published work. No corpus inventory has been audited; do not infer that nobody ever consulted published benchmarks or that an exhaustive global search was feasible.
- June's later assessment: novelty was not applied fairly; he does not think anyone built a RAG/retrieval corpus of benchmark tasks to compare incoming submissions. Preserve his uncertainty about the tooling. This qualifies any positive account of similarity detection: the November 10 notes establish that flags were useful, not their search corpus, completeness, or consistent application. No implementation audit or comparison of matched acceptance/rejection cases has been performed. A systematic comparison process need not specifically use RAG, and retrieval would still require judgment about ability-level overlap.
- November 10 meeting: significant disagreement between reviewers; June's earlier Slack post cited as a useful calibration example. Need the original post or internal comments before describing its content or outcome.
- November 10 meeting: similarity detection by the review agent described as useful. Debate mode, reviewer leaderboard, and a shared heuristics document were proposed or agreed; implementation and impact are not established by those notes.
- December 1 UI: revision histories and field/code diffs are implemented and visible. The supplied Slack exchange documents June requesting diffs and Achu committing to the change. This supports a concrete contribution to the review process; its effect on throughput is unmeasured.
- December 1 UI: review queue tracks a 48-hour verdict goal, comments needed, and tasks with two comments waiting only for a decision.
- December 1 dashboard and Decisions header: zero pending; 570 accepted; 1,537 revise and 3,195 strong reject, 5,302 decided total. These are UI counts at inspection, not necessarily unique ideas or final real-world validated benchmarks. The accepted queue's row count differs from the header, so do not infer exact program-wide rates without resolving counting semantics.
- November 24 meeting: roughly 560 accepted tasks; appeals remained. Do not use the meeting's projected 570–580 as a final number.

## Working interpretation of how criteria narrowed

**June's firsthand clarification:** the program initially accepted benchmarks, then converted to accepting individual tasks because there was too much overlap among tasks. Bundles were supposed to establish something in aggregate; the switch lost some of that inference. This is a change in the unit of acceptance with a tradeoff between reducing overlap and preserving the intended aggregate claim. The exact transition date, particular aggregate claims, and extent of the loss have not yet been specified. The November task-board sample documents the later task-selection phase; it cannot by itself reconstruct the earlier benchmark-selection process or quantify that tradeoff.

**June's interpretation of the driving change:** “i think the driving principle had shifted when robocurve moved into a warehouse where they are supposed to actually run the benchmarks themselves in person.” Preserve the uncertainty in this recollection. It suggests that responsibility for physical execution made operational feasibility more central to selection. The October notes about in-house physical evaluation and later feedback about equipment, forces, scoring, and reset are consistent with that explanation, but do not independently date the warehouse move or establish that it caused the switch to individual tasks. Expected responsibility for running evaluations is not evidence that those evaluations were completed.

**June's further clarification of the narrowing:** as in-person execution became more immediate, the team had to accept a narrower subset: tasks that simulate well and are easy to set up in real life. This supplies the operational selection principle behind the increasingly concrete requirements. It does not imply that every accepted task met both conditions perfectly. A lesson inferred from this constraint is that the resulting collection's coverage reflects simulation and setup feasibility as well as the abilities the program hoped to measure.

**June's concrete examples:** fluid behavior and viscosity were difficult to simulate, and some equipment was too expensive in real life. Treat these as firsthand explanations of the constraints, not a claim that all fluid tasks were rejected. Related inspected evidence: TK-6SNFEJ explicitly uses an estimated pose/contact-based film rule with no liquid simulation; its displayed feedback concerns physical scoring, not a rejection for viscosity. TK-GRQ6XF requests a cheaper microscope alternative. TK-6YUJWA's history requests replacing the expensive WidowX, followed by a requirement to verify the cheaper Koch arm's dynamics. These examples illustrate the two constraints without assigning an unobserved rejection rationale to a particular task.

**June's assessment of the cost:** the team initially wanted to accept ambitious tasks, but that ambition was dulled by requiring tasks to run in a benchtop setting. Preserve this as a substantive loss of scope, alongside the practical reasons for narrowing. Do not present the evolution solely as better criteria or improved execution. This assessment does not establish that every accepted task was easy for the robot; ease of staging and difficulty of solving are different dimensions.

**June's clarification of embodiment and space:** other embodiments were mentioned as potentially acceptable, but no team submitted humanoid tasks, and tasks requiring more space were rejected. In context, “humanoid tasks” refers to tasks performed by a humanoid embodiment. This differs from the inspected humanoid-assembly tasks, where bench-mounted YAM arms manipulate humanoid components. Attribute the program-wide submission claim and space-based rejections to June's account; the 120-record sample does not establish either exhaustively. The original eligibility wording and specific space-rejection examples have not yet been retrieved. Supported lesson: stated openness to other embodiments did not translate into broader coverage in practice.

**June's account of successive exclusions:** some teams attempted miniatures to overcome the space constraint. After roughly the first week of reviewing, all scaled-down tasks had to be rejected. The team then rejected all car-maintenance tasks because a car could not fit on the benchtop. These are reported changes in eligibility, not merely more detailed applications of an unchanged rubric. Preserve the relative sequence without assigning exact dates or assuming earlier miniature submissions had been accepted.

**June's account of how scope changed:** the reduction happened through individual rejections. He had raised some of these concerns beforehand, but they did not stick until actual tasks were being evaluated. This supports a distinction between anticipating constraints and incorporating them into selection. The content, dates, and recipients of the earlier concerns have not been retrieved; do not infer that they were deliberately ignored. A prospective lesson is to test representative proposals against operational constraints early and explicitly revisit scope when repeated rejections exclude a whole class of tasks.

**June's correction to the organizational interpretation:** freezing the rubric in advance would not have been practical. It had to evolve because there was a limit to what the team could learn about benchmark task validity and quality before reviewing actual submissions. June mentions a UK AISI guide as existing guidance that was insufficient for these decisions; the particular guide and its contents have not been identified here. Do not frame emergent criteria as an avoidable failure to plan or imply early examples could settle the rubric. The prospective lesson is to make the reasoning and scope consequences of revisions explicit while continuing to learn from cases. This qualifies the early-testing suggestion above.

**Related record and limits:** TK-SXF24L was rejected November 11 with feedback that its 1:10 scale did not represent the capability. This corroborates a specific scale objection, not the precise start date or universal enforcement of the exclusion. The sampled TK-BWCEMH brake-caliper response cites ability overlap and a fluid-filled caliper at shared rigs; TK-7CVH8J is an accepted benchtop mirror-inspection task citing maintenance and automotive occupations. Neither establishes the boundary of the car-maintenance exclusion. Retain June's account without rewriting individual verdict rationales or treating an automotive occupational reference alone as proof a task required a full car.

**Second-sample qualification:** TK-3PJ7MS, accepted November 20, explicitly tests tyre-pressure measurement on a true-size detached car wheel fixed to the bench. Its context describes actual automotive service on a detached wheel. This contradicts a literal universal exclusion of all car-maintenance tasks, while remaining compatible with a restriction against whole-car setups. Whether that distinction was an explicit rule or an exception is unknown. The accepted bottle flip TK-9LJ934 also qualifies blanket statements about playful tasks and fluids: it uses a simplified moving-mass water model. See the second manifest for detail notes and additional shared-rig restrictions.

Read the dated observations below within that broader transition, without assigning the switch to a particular meeting:

1. September: broad impact categories, pilot proposals, and selection-rubric design.
2. October: explicit hardware and budget constraints; simulation-first selection with physical evaluation in-house.
3. Early November: a documented revision distinguishes safety inference from executing explicitly safe instructions.
4. November 10: task-level criteria clarified through examples—importance, ability-level novelty, and simulation fidelity; agreement among reviewers remained unfinished work.
5. Late November: decision examples demand reproducible physical scoring, specific mechanisms and geometry, evidence of category fit, and comparison with already accepted abilities.

This is a qualitative account supported by selected examples. It is not a quantitative claim that rejection rates increased, nor proof that every listed criterion was newly introduced at that point.

## Missing firsthand material

- Optional supporting internal comments with timestamps and task versions; Achu-attributed feedback can already be treated as contributed to by June under his explicit instruction.
- A task-specific change of mind. Supplied Slack excerpts already document June reconsidering earlier judgments and agreeing to stop challenging intermediate-action partial scores after Achu clarified their intended purpose.
- One organizational improvement June regards as a demonstrated win, with its effect and ownership stated accurately.
- The specific Slack calibration example cited in the November 10 meeting; other firsthand Slack exchanges have now been supplied and saved.

The November 24 notes record a proposed Ryan/June post affiliated with Robocurve and a planned check with Jay. These lesson bullets have not been published or sent for approval.
