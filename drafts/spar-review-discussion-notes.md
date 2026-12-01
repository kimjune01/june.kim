# SPAR review discussions supplied by June

Source: two Slack excerpts pasted by June in this conversation. No message permalinks or complete dates supplied. The first excerpt references a screenshot named `Screenshot 2026-11-19 at 4.15.08 PM.png`; this does not date every message. These are source notes for [lesson bullets](building-a-robotics-benchmark.md), not a blog draft.

## Recurring review categories

June summarized a large portion of his comments as:

- reject: pick and place
- revise: specify make and model
- reject: too easy
- dupe
- toy problem

He reported rejecting most manikin tasks involving a robot acting on a person, and proposed bulk rejection. This records his practice and proposal; it does not establish a program-wide manikin exclusion. He also said he was revisiting previously reviewed tasks and changing his mind.

June subsequently confirmed that he ended up rejecting many manikin tasks. The second sample's TK-DYJ8U2 detail page exposes his internal rejection comment about the gap between a real person and a manikin, supporting one concrete instance. No count of his manikin decisions has been established.

## Practical scope and collection design

- June asked about a cap on specialized-equipment spending and how much work Robocurve would undertake constructing facsimiles.
- He suggested that buying a microscope should motivate a set of tasks for using and maintaining it. This is a collection-design proposal, not evidence that such a suite was built.
- He proposed a perishables exception for bananas because they are cheap, abundant, and available year-round; adoption is unknown.
- He identified tape as easy in real life but difficult to simulate.
- He observed substantial interest in wet-lab automation, many cable-connection tasks, and many elementary heat-hazard tasks. He floated a separate wet-lab benchmark program; implementation is unknown.
- June later specified that a huge volume of tasks in the **Other** category were wet-lab tasks. This is his qualitative observation; no category-wide count or proportion has been computed. It strengthens the connection between the submission pattern and his proposal for a separate wet-lab program.
- He was unsure how to phrase rejections kindly.

## Missing feedback and revision review

June repeatedly reported that his earlier comments were absent from the visible revision feedback, leaving him to repeat them. He described discouragement and said he would recommend hard rejection when first-round comments appeared unaddressed. These messages do not establish whether comments were lost, omitted from the consolidated response, disagreed with, or simply not visible in the interface.

Achu responded that he generally found June's comments helpful and included them in revision decisions, with rare disagreements.

June later said revisions were not addressing feedback and requested a diff to see what changed. Achu replied: “Cool I’ll make that change.” The subsequently inspected task board displays field and code diffs. Together these support a concrete sequence: June requested diffs, Achu committed to adding them, and the feature was later visible. No turnaround or agreement improvement was measured.

June also requested feedback on disagreements so he could learn rather than repeat mistakes. Achu said he generally agreed, that June had raised points he might have missed, and promised to share specific disagreements going forward. Delivery of that feedback has not been established.

## Scoring disagreement and working resolution

June asked who would fix bugs after acceptance, noting that a card-reader task's scoring could be easier in reality than in simulation and questioning whether velocity measurement was appropriate. Achu said accepted tasks should ideally have no bugs, to ease later real-world implementation. This expresses an aspiration, not an ownership assignment or verified quality guarantee.

June asked whether even minor issues should require revision. His example was an intermediate state that did not contribute to the outcome: 0.25 credit for touching and moving the object. He associated intermediate scores with RL conventions and asked whether anyone was expected to train on the data.

- Achu: no training on the data was wanted; partial scores were intended to differentiate models on tasks.
- June: he had expected discrimination to come from different tasks, rather than within each task.
- Achu: both could be used.
- June: “ok i wont pick on those anymore, then”.

This establishes a working review resolution: June would stop objecting to those partial scores after the purpose was clarified. It does not establish that he adopted Achu's preference, that every such scoring rule was justified, or that the resulting scores had empirically demonstrated discrimination. The disagreement was across-task versus within-task discrimination, as well as useful outcomes versus intermediate progress. It was not a disagreement about collecting training rewards: Achu explicitly rejected the training purpose.

June said he could not afford the time within his review budget to examine scoring issues and hoped more of that checking would be automated. No implementation of such automation is established.

## Fidelity and incomplete tasks

- June questioned a tooth-cleaning task with the rest of the mouth absent, and custom fixtures that made tasks unnaturally convenient for the robot.
- Achu suggested modeling practice parts used by professionals where available. This is a possible fidelity reference, not a finding that every practice part preserves the claimed capability.
- June described tasks that omitted the hard part and let the robot push a button or pull a lever to declare success. Achu agreed these were poor tasks.
- June subsequently clarified that half-tasks were a major issue discovered quite late, after a few submissions highlighted the pattern. No exact discovery date or triggering task IDs have been supplied. This is evidence that an important validity criterion emerged from reviewing concrete cases; do not portray it as an obvious requirement the team simply failed to enforce from the start.
- Subsequent source qualification: June supplied a pre-review rubric whose validity example already rejects treating carton closure as proof of packing an order. The principle was anticipated; recognizing half-tasks as a recurring submission problem happened later. This qualifies the interpretation of criterion emergence above.
- June proposed a subjective appeal check for societal relatability and said many tasks he had approved would fail it. This documents reconsideration, not a formal adopted rule.
- June suggested automatically asking for make/model when common objects were underspecified. Adoption is unknown.

## Lessons supported by these excerpts

- Review categories emerged from repeated cases, and June explicitly reconsidered earlier judgments.
- A shared device can support several distinct tasks; equipment reuse and ability-level novelty need to be considered together.
- Revision review needs visible history and changes. Missing information can be mistaken for an author's failure to respond.
- Reviewers need feedback on disagreement as well as authors needing feedback on submissions.
- Partial-score design depends on where the evaluation is meant to obtain discriminating power. Declaring that purpose can resolve review friction without settling every measurement question.
- Acceptance creates maintenance obligations; the discussion raised ownership but did not resolve it.
- Review quality is constrained by reviewer time. Expanding scoring checks without allocating time or tooling is a real tradeoff.
- Physical fidelity includes the surrounding environment and the difficult part of the work, not only the named object or final gesture.
