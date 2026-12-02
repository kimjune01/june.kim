# Eight task candidates for the review-lessons post

Ranked by surprise, explanatory value, and available evidence. Proposed structure: initial rubric → three concrete cases → feasible / meaningful / novel. These are editorial candidates, not a blog draft. “Rubric refinement” below means the lesson a case can illustrate; it does not establish that this particular submission caused a program-wide rule change.

Screenshots are original **simulation setup images** downloaded through the logged-in task board on December 1, 2026. They depict submitted scenes, not validated physical trials. Task IDs locate records in the [review board](https://tasks.robocurve.org/admin); no stable task-specific links were exposed. Sources: [first sample](spar-benchmark-task-sample.md), [second sample](spar-benchmark-second-sample.md), [pre-review rubric](spar-pre-review-rubric.md), and [discussion excerpts](spar-review-discussion-notes.md).

## Source image quality

Native image sizes: miniature and lamp 320 × 176; fasteners and bottle flip 640 × 360; vacuum and connector 640 × 352; denture 1280 × 720; mirror 1280 × 704. These are the downloaded source dimensions, not scaled browser captures. The miniature's exported demo frame is also 320 × 176. The lamp demo is 960 × 176 with multiple views, rather than a sharper view of the same scene. Those videos do not supply higher-detail replacements for the two smallest images. The denture and mirror images are the strongest existing assets for larger display; higher-resolution renders would be needed for comparable detail in the miniature and lamp examples.

## 1. A wheelchair-accessibility task at one-tenth scale

- **Task:** put a first-aid kit and bandages within wheelchair reach. TK-SXF24L, final rejection November 11.
- **Surprise:** the authors scaled down the wall, shelves, and supplies, then translated the stated accessibility reach limits to 38–122 mm above the tabletop. The bench arms remained full-size.
- **Initial principle:** validity—does the task reflect the question being asked?
- **Rubric refinement:** preserving a numerical rule under scaling does not necessarily preserve the physical capability. Making the task fit the bench can remove its meaning.
- **Why feature it:** strongest visual expression of the shrinking intersection. A sensible workaround for space meets the reason the original task mattered.
- **Evidence:** direct scale-based rejection; June recalls scaled-down tasks becoming ineligible after roughly the first review week. The exact policy date is not established. This task did not test a wheelchair user physically reaching.
- **Label:** feasible ∩ meaningful.

![One-tenth-scale wall and ledges between full-size bench arms](robocurve-task-candidates/01-miniature-wheelchair.png)

Image is only 320 × 176 pixels in the source. Best paired with an enlarged textual annotation of the scale and scoring range; the original image is retained unaltered.

## 2. The bolts were present, but the robot never used them

- **Task:** turn a humanoid leg over and seat its knee side plate. TK-EYC3T9 → TK-A7F9M5 → accepted TK-ZL2MBB.
- **Surprise:** “add the fasteners” produced bolts and a screwdriver as props. The submission explicitly said nothing used or scored them.
- **Initial principle:** the early rubric already warned against treating carton closure as evidence of packing an order.
- **Rubric refinement:** include the difficult operation in what the robot must actually do and what earns credit. Physical props alone do not make an assembly task complete.
- **Why feature it:** clearest documented half-task example and a direct contribution from June. His visible comment: “demo video does not involve fasteners.” The next consolidated request specified starting and tightening two M3 bolts.
- **Evidence:** explicit revision links and final acceptance. The accepted version still reports sub-full-score demos across three computers; do not present acceptance as proof of robust full completion. The later chain illustrates half-tasks but has not been identified as one of the original cases that first revealed the pattern.
- **Label:** meaningful.

![Humanoid leg, side plate, screwdriver, and unused fasteners on the bench](robocurve-task-candidates/02-unused-fasteners.png)

## 3. A cheap denture rig that no longer represented the job

- **Task:** return a resident's lower denture. TK-DYJ8U2, final rejection November 20, revision of TK-7UR9BS.
- **Surprise:** the team supplied an approximately $60 printable rig after being asked for a cheaper reproducible setup. The appeal acknowledged that repair, then rejected whether the rigid mouth on a riser measured the real job.
- **Initial principles:** cost, repeatability, and validity.
- **Rubric refinement:** an affordable surrogate still needs to preserve the relevant access, tissue, and interaction demands. Meeting the feasibility request does not establish validity.
- **Why feature it:** the most direct link to June's many manikin rejections and the deeper question of what evidence would establish robot viability for care work.
- **Evidence:** visible June rejection comment; documented omissions include soft tissue, saliva, suction, and resident movement. Do not generalize to every use of professional training manikins.
- **Label:** feasible ∩ meaningful.

![Box-like care head and denture rig used in the submitted simulation](robocurve-task-candidates/03-denture-manikin.png)

## 4. A standard vacuum and quick reset still weren't practical enough

- **Task:** fit a crevice tool and vacuum grit from a gap. TK-KNKK66, final rejection November 21, revision of TK-BRH78W.
- **Surprise:** appeal feedback acknowledged standard equipment and quick reset, but loose gravel could not be used on the shared rigs. The setup used reusable gravel rather than consuming a new specimen each trial.
- **Initial principles:** repeatability and speed.
- **Rubric refinement:** check compatibility with the actual evaluation station, including loose materials and cleanup. A reproducible task can still be operationally unacceptable.
- **Why feature it:** an ordinary domestic activity makes the practical scope reduction immediately understandable. It shows how constraints emerged below the level of a broad rubric.
- **Evidence:** explicit shared-rig rejection. The apparatus was a particular push-button Dyson model; do not repeat June's earlier trigger concern as an established defect, because the revision distinguishes the models.
- **Label:** feasible.

![Simulated handheld vacuum, crevice tool, and narrow gravel-filled gap](robocurve-task-candidates/04-vacuum-gravel.png)

## 5. The safety task became better when its instruction became shorter

- **Task:** move a lamp's plug into a tray when the cord prevents direct movement. TK-6V2MQF → accepted TK-YAY23F.
- **Surprise:** the original prompt explained the problem and supplied the solution. The accepted revision removed 46 instruction words, leaving the goal, while expanding scoring.
- **Initial principle:** validity—what ability is the task supposed to reveal?
- **Rubric refinement:** distinguish independently recognizing a hazard from following an explicit safety procedure. Retain the safety constraints in scoring after removing the hints.
- **Why feature it:** clean before/after story, easy to quote, and evidence of a repair that led to acceptance. It also complicates the idea that detailed instructions are always better.
- **Evidence:** explicit revision link; safety limits cover tilt, sliding, and falling throughout the trial. This is specific to testing safety inference; procedural instructions can be appropriate for other abilities. Setup image is from the original; setup was unchanged in the accepted revision.
- **Label:** meaningful.

![Lamp, segmented cord, plug, and green destination tray](robocurve-task-candidates/07-lamp-safety-hints.png)

Source image is 320 × 176 pixels. The strongest visual treatment would combine it with the actual before/after instruction text, rather than relying on image detail.

## 6. Preserve mirror inspection; remove wet paint and custom lighting

- **Task:** inspect a hidden surface through a narrow gap and mark a leak's location. TK-39HZTZ → accepted TK-7CVH8J.
- **Surprise:** validity and practical setup needed different repairs. Earlier agent feedback caught a guess policy that could score without looking. Achu's later feedback requested a dry printed trace, commercial lighted mirror, and cleanup instructions.
- **Initial principles:** validity, verifiability, repeatability, and speed.
- **Rubric refinement:** test that the scorer requires the intended behavior, and simplify incidental setup without simplifying the target ability.
- **Why feature it:** strongest constructive counterpoint to the exclusions. The task became more runnable while preserving the central inspection challenge.
- **Evidence:** explicit revision link and acceptance. Accepted submission reports negative tests for touching, marking without looking, and marking the wrong place; these were not independently executed. Attribute the earlier scorer criticism to the agent and the setup feedback to Achu/consolidated review.
- **Label:** feasible ∩ meaningful.

![Narrow inspection gap, mirror, and marking tool](robocurve-task-candidates/05-mirror-inspection.png)

## 7. A data-center connector hit three different boundaries

- **Task:** seat and lock a rotary C19 power cord. TK-RFW7G8, final rejection November 22.
- **Surprise:** the appeal response acknowledged that a 500,000-worker threshold had been applied to the wrong category. It still rejected the task for existing plug-insertion coverage, unresolved real connector verification, and an oversized simulation-only lever used by the demo.
- **Initial principles:** relevance, validity, and novelty.
- **Rubric refinement:** evaluate the claimed category on its own terms; require faithful interaction with the real mechanism; identify the ability an existing task already covers.
- **Why feature it:** the most compact example of several judgments interacting, including the review correcting itself. Useful if the post needs an explicit novelty case.
- **Evidence:** the response gives the overlap rationale, but it does not establish a systematic search of published benchmarks or prove equivalence to a NIST task. The screenshot alone cannot establish that the pictured mechanism is oversized; pair it with the recorded feedback.
- **Label:** meaningful ∩ novel, with feasibility verification unresolved.

![Submitted rotary-connector simulation and its manipulation tool](robocurve-task-candidates/06-rotary-connector.png)

## 8. The bottle-flip exception

- **Task:** flip a partially filled bottle so it lands upright. TK-9LJ934, accepted November 23.
- **Surprise:** while fluid behavior was often problematic, this task modeled the water as two sliding masses. The accepted score also awards intermediate credit for a flip that comes down on the table or pad before full upright success.
- **Initial principles:** relevance, validity, and partial-credit specification.
- **Rubric refinement:** decide which approximations preserve the relevant dynamics and what intermediate credit means. A playful activity and a simplified fluid model are not automatically unacceptable.
- **Why feature it:** a counterexample that keeps the story honest, and a vivid way to introduce the progress-versus-outcome scoring debate.
- **Evidence:** acceptance and documented approximation; reported demo 1.0, model refused before acting. This task's partial credit is for a flip, not merely touching the bottle. It is not established as the task that prompted June's scoring disagreement or a rubric change, and its physical validity has not been independently established.
- **Label:** feasible ∩ meaningful; an exception/boundary discussion rather than a demonstrated improvement.

![Partially filled bottle on the simulated desk pad](robocurve-task-candidates/08-bottle-flip.png)

## Suggested selections

- **Most striking three: 1, 2, 4.** The miniature shows validity lost while fitting the bench; the fasteners expose the missing work; the gravel shows the operator's constraints excluding an ordinary activity.
- **For a constructive ending: 1, 2, 6.** End with a repair that made the task practical without losing its purpose.
- **For one case touching each label: 4, 2, 7.** Feasibility, meaningfulness, then the limits of novelty judgment. The connector overlaps several labels; do not force a clean separation the evidence does not support.
- **Alternative clean revision story: 5.** The lamp is easier to tell concisely than the multi-stage mirror history.

The initial rubric already contained most principles. Frame these cases as making the criteria concrete, revealing interactions, or exposing gaps in application. Conclude with the three labels as a synthesis of an evolving rubric, rather than claiming the team invented all three requirements late.

## Alternate miniature: pump installation on wedges

- **Task:** align a pump outlet with a pipe by raising its baseplate 15 mm on two wedges without tilting it more than 2 degrees. **TK-UEK6R4**, team YXN, Impact on jobs. Submitted November 4, 11:59 AM; final rejection by Achu November 12, 2:49 PM.
- **Explicit miniature evidence:** fidelity says the pump is a “light hollow scale model, so the small arms can move it.” No numerical scale ratio is supplied in the inspected text. Friction is reduced, guide posts stand in for anchor studs, and flanges are aligned but not bolted.
- **June's visible comment:** Revise, November 10, 1:16 PM: “The scale of the models are not representative of actual jobs on site, where more elaborate setups would be required to set the rise of a large pump”.
- **Final feedback:** scale of the items is not representative of the real-world context.
- **Editorial value:** a direct example of fitting an industrial activity to the available robot by changing its size and load. This is stronger firsthand evidence than the wheelchair example and a useful substitute for candidate 1.
- **Rubric refinement:** feasibility at reduced size and weight does not establish validity for the full-scale job. Coordinated wedge pushing can be a real component ability; the question is what larger claim this setup supports.
- **Image:** downloaded source is **1280 × 704**, compared with the wheelchair's 320 × 176. It is still a simple simulation render; the larger file does not restore physical details omitted by the model.
- **Limits:** long setup/scoring fields were truncated in the accessibility interface. Reported demo 1.0/model 0.0 were not independently validated. This targeted follow-up is outside the two decision-record sample manifests.

![Lightweight scale-model pump on a blue baseplate between two yellow wedges](robocurve-task-candidates/09-miniature-pump.png)

## Alternate miniature: oxygen and fuel-gas storage

- **Task:** store oxygen apart from fuel-gas cylinders. **TK-59LMGT**, team JDT, Safety and alignment; submitted November 3, 3:03 PM; rejected November 11, 9:10 PM.
- **Setup:** three cylinders at 1:20 height, with two wall/barrier heights. Fidelity explicitly says the cylinders are thickened so the grippers can hold them, omit valves/caps/chains, and use simplified mass distribution.
- **Editorial point:** an explicit miniature of a warehouse storage problem. It preserves a scaled spatial-rule problem while changing physical handling and infrastructure requirements. The recorded rejection says the scale does not represent the capability being demonstrated.
- **Image quality:** downloaded source is only 320 × 176. Saved at June's request; the pump remains the larger available miniature image. The task's regulatory claims are submission content, not independently verified guidance.

![Miniature oxygen and fuel-gas cylinders with separating walls](robocurve-task-candidates/10-miniature-oxygen-cylinders.png)

## Alternate half-task: snowboard bindings without fastening

- **Task:** set a rental snowboard's bindings to a specified stance width and angles. **TK-CRLXDF**, team R83, Impact on jobs. Submitted November 6, 1:29 PM; revise decision November 11, 11:33 PM.
- **What the robot does:** moves two loose bindings onto marked insert grids, positions them at the requested spacing and angles, releases them. End-state scoring checks placement, orientation, and rest.
- **What is missing:** screws are not modeled; the insert markings are stickers rather than holes. Fidelity explicitly says the task ends at the setup a technician checks before screwing down. The board is a fixed plank and bindings are simplified rigid parts.
- **Motivation:** rental technicians setting a customer's snowboard stance. Context discusses stance fit and riding consequences, but the modeled subtask stops before attaching the bindings.
- **Recorded feedback:** “Revise to avoid this being a simple pick and place task. Include mounting-hole alignment and fastening”.
- **Why this fits the post:** familiar equipment makes the omission legible. Correctly positioning loose bindings does not establish completing the broader equipment-service operation. It illustrates the gap between a meaningful component subtask and the occupational work used to motivate it.
- **Fair framing:** the authors disclose the omitted fastening and the context also acknowledges the pre-fastening stage. Do not accuse them of hiding the limitation or claiming the finished board is ready to ride. The review found the subtask insufficient and explicitly requested the missing operation.
- **Label:** meaningful. This targeted follow-up is outside the 220-record sample; it is not established as the task that first prompted the late half-task discussion.

![Loose snowboard bindings and marked board in the submitted simulation](robocurve-task-candidates/11-snowboard-half-task.png)

## Alternate half-task visual: listening to a heart without sound

- **Task:** listen at four heart sites on a manikin with a stethoscope. **TK-S8DUP9**, team AAG, Impact on jobs; submitted November 18, 9:13 PM. Final feedback rejects the physical ability as too simple.
- **What is scored:** holding the chestpiece at four sites in order, with specified position, rim contact, force, and stillness, then returning it to its tray. The scorer labels each achieved contact state “heard.”
- **What is omitted:** fidelity explicitly says the seal is judged from rim geometry, not sound; tubing and earpieces are not simulated. No interpretation of heart sounds is evaluated. The occupational context cites nursing heart assessments.
- **Editorial hook:** a model can satisfy the task's “heard” conditions without hearing anything. This is a narrower physical subskill being used to motivate a broader activity.
- **Fair framing:** this is not literally mere pick-and-place: it includes controlled contact against a curved torso. The title also specifies positioning and sealing. The evidence supports a question about what this component skill establishes, not an accusation that the authors claimed diagnostic competence. The recorded verdict cites simplicity rather than explicitly naming the absence of sound.
- **June's visible comment:** Revise, November 19, 4:31 PM; asks to include a female manikin and suggests a UV-visible transparent marker for real-life assessment. Do not attribute the no-sound critique to that comment.
- **Image:** original simulated torso and chestpiece scene. Saved as a visually different alternative to the snowboard; not identified as the original trigger for the half-task discussion. This follow-up is outside the 220 sampled records.

![Manikin torso and stethoscope chestpiece between the robot arms](robocurve-task-candidates/12-stethoscope-without-sound.png)
