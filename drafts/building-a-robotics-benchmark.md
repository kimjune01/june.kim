---
variant: post-medium
title: "What I Learned Judging Hundreds of Robotics Tasks"
tags: methodology, projects, reflecting
---

<!-- Working draft, December 1, 2026. First-person framing is provisional prose for June to revise. Evidence and open questions are in spar-benchmark-post-evidence.md. -->

I judged hundreds of proposed robotics tasks through SPAR, working with Robocurve on its benchmarking program. Rahil and I started with application questions and the selection rubric. As submissions arrived, the work became much more concrete: decide what a task measured, whether its simulation preserved that ability, and whether another person could reproduce the evaluation.

Our names weren't on the responses to applicants. We contributed internal reviews; teams received the program's consolidated decisions. This is an account of what I learned from that work.

The criteria became more specific as we encountered cases that broad words like *important*, *novel*, and *realistic* couldn't settle. A task could be recognizable and still test the wrong ability. It could have a precise simulator score and still be difficult to judge on a real table. A useful review had to identify the difference and, where possible, give the author a way to fix it.

## An instruction can give away the ability you're testing

One task asked a robot to put a desk lamp's plug into a tray. The cord was too short to reach from the lamp's starting position. Pulling on the plug risked dragging or tipping the lamp, so the robot needed to move the lamp first.

The original instruction explained all of that. It told the robot to lift and reposition the lamp and listed the unsafe actions to avoid. The review asked the team to shorten it. The accepted revision says:

> Put the desk lamp's plug in the green tray.

That edit changes what success tells us. With the longer instruction, the robot is told how to handle the hazard. With the shorter one, it has to recognize the tether and work out the consequence of pulling it. The safety requirement remains in the scoring even when it disappears from the instruction.

The task makes that requirement concrete: excessive tilt, falling off the table, and sliding the lamp too far invalidate the attempt. Reaching the tray alone is insufficient. The simulation represents the cord as sixteen connected rigid segments with bending springs, and the lamp as a weighted cylinder. Those are substantial simplifications, documented in the submission's fidelity notes.

For me, the useful question is what survives those simplifications. Here, the relationship between the plug, short cord, and movable lamp is central to the problem. The instruction and the scene have to leave that problem for the robot to solve.

<!-- This is a verified program example, not yet verified as a task June personally reviewed. Original TK-6V2MQF; accepted revision TK-YAY23F. -->

## Fidelity needs a specific object

By November, our review discussions were asking whether a simplification preserved the skill being claimed. Representing a wound with an ordinary block was one example of going too far. Naming an object after something consequential doesn't establish that manipulating it tests the corresponding real-world ability.

A later hotend-replacement submission gives a more constructive example. The review asked its authors to preserve the printer buckle's push-to-unlock and locking actions, the hotend's graspable dimensions, and the clearance beneath the toolhead. It also asked for a new full-score demonstration after those changes.

The revised task describes a buckle that first slides to clear a catch, then swings open. Its fidelity notes specify a 2.5 mm unlocking motion and disclose that some simulated parts are heavier than their real counterparts for the physics solver. The final version was accepted.

That is the level at which “make it realistic” becomes useful feedback. The reviewer identifies the mechanism that makes the manipulation meaningful. The author can change the model, explain the remaining approximations, and demonstrate that the revised task is still solvable.

The lamp and printer examples also prevent an overly simple rule. The lamp's instruction needed less procedural guidance because hazard recognition was the target. The printer task retained a detailed procedure because the physical manipulation remained something to evaluate. Instruction length alone doesn't tell you whether a task is well designed.

## A simulator's score has to survive the real table

Another constraint became explicit in late decisions: how would we score the physical trial consistently?

A nasal-swab submission was turned down after appeal because its real-world scoring depended on a custom load-cell rig, logger, and scoring software. The response contrasted that setup with simpler measurement tools such as a ruler or video. Other late decisions cited difficulty reproducing physical trials.

I read this as a practical limit on the instrument we were building. Instrumentation can be justified, but every dependency adds work for the next person running the benchmark. A score defined using simulator state still needs a credible physical counterpart.

This makes repeatability part of task design. The setup, reset procedure, observable success condition, and tolerances all need attention. A compelling task idea is the beginning of that specification.

## Novelty gets harder as the collection grows

We also had to judge a submission against the tasks already in the collection. In our November discussions, novelty meant a difference in the ability being tested. Swapping a fuse for a switch or another component didn't automatically provide one.

This creates a moving comparison set even when the underlying criterion stays the same. An author can submit a useful task that adds little once a similar ability is already covered. Keeping track of earlier submissions becomes part of reviewing the next one.

The review agent's similarity flags were useful here. Our meeting notes singled them out as valuable context. A nearby task gives a reviewer something concrete to compare: what new failure, coordination demand, or physical interaction does this submission introduce?

## The organizational wins made decisions easier to carry forward

The revision trail is one of the clearest wins visible in the task board. A later reviewer can see the previous feedback, the changed instruction, and differences in setup, scoring, fidelity, and code. The hotend task links the requested repair to the revised submission. The lamp task shows exactly what was removed. Feedback has a persistent place in the next decision.

We also needed to share the difficult cases between reviewers. In November, the same task could receive sharply different judgments. My earlier Slack post was brought up as an example of sharing a case for calibration. The useful unit was a task and a reason that another reviewer could inspect.

<!-- Add June's actual Slack example or an internal review comment here. We have evidence that the post was cited, but have not retrieved its contents or measured its effect on agreement. -->

The queue made another distinction visible: a task with two reviewer comments could still be waiting for a final decision. The dashboard separated those cases from tasks waiting for their first review and tracked a goal of a verdict within 48 hours. That gave the team a specific place to direct effort. More comments weren't always what the queue needed.

I would carry these practices into another benchmark project: retain the reason for a revision, show what changed, share cases that establish a boundary, and distinguish review work from the decision that lets an applicant move on.

After hundreds of judgments, the questions I want answered are concrete. What does this task ask the robot to figure out? Which physical details make that ability necessary? How will someone else tell whether it succeeded? What does it add to the tasks we already have? Each answer should be visible in the submission, and each revision should make one of those answers better.
