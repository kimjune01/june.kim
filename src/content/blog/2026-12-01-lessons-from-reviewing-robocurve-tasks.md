---
variant: post
title: "Lessons From Reviewing Robocurve Tasks"
---

As a part of a [SPAR](https://sparai.org/) cohort, I was asked to be a reviewer for [Robocurve's](https://robocurve.org/) benchmark tasks program. There were thousands of tasks submitted by various robotics labs and independent researchers across the world. If their tasks were to be accepted, they would be eligible for cash prizes of tens of thousands of dollars.

Because this was the first cohort of the program, there were no roles, rubrics, or dashboards to groove into. It was an improvisational effort from Robocurve, the labs, and us reviewers.

### Initial assumptions

We first referred to external resources such as [AISI](https://alignmentproject.aisi.gov.uk/research-area/benchmark-design-and-evaluation) and came up with a list of requirements:

- Relevance
- Validity
- Verifiability
- Durability
- Repeatability
- Speed
- Novelty

We also had a list of certain-reject rules so that we don't get silly submissions without a scoring criteria or physically impossible tasks. The initial rubric was a best guess for what benchmarks we should admit. But as the program developed, we realized that we should admit tasks instead of benchmarks. Benchmarks that cumulatively exhaust impact on jobs would be too difficult to judge.

As we got hundreds of task submissions each day, that rubric quickly adapted wich each surprise.

### Surprises

Some of the tasks I reviewed were just ridiculous, but our rubric didn't include the objective measures to exclude them. Here are some examples and how it changed our rubric:

#### Gas Cylinders
![Miniature oxygen and fuel-gas cylinders](/assets/robocurve-oxygen.png)
These little colored objects are supposed to be gas cylinders, and those rectangular things are supposed to be walls. Whoever submitted them thought that if the robots can pick and place 1:20 scale gas cylinders from one room to another, it proves that robots are aware of safety concerns to do with handling gas. Obviously, handling mini gas cylinders overtop of miniature walls says little of this capability. When I raised this issue, we rejected all scale simulations. It wouldn't have made any sense to run them in real life anyway.

#### Stethoscope Placement
![Stethoscope task on a manikin torso](/assets/robocurve-stethoscope.png)
Here's a task that claims that jobs would be impacted if the robot could pick and place the stethoscope onto the manikin's chest. There are two big issues here. One is that accurate stethescope placement is a tiny part of understanding what's going on with the heart and lungs. The other is that a stethoscope is an instrument designed for human ears. If a robot were to be responsible for this task, the instrument would be ECG electrodes and condenser mics, sticky ones placed all over. As a result of several tasks that overclaim their implications, we started rejecting tasks that cover the easy parts of the whole task.

#### Dentures Manikin
![Denture-placement task on a manikin](/assets/robocurve-denture.png)
We received a lot of tasks that involve other humans. It's natural that most jobs interface with humans in a service economy. However, humans are variable, and not replicable in a lab setting. If a manikin is used in place of a real human body, then it does not present the same challenges, so capability isn't transitive. After reviewing a few of these, we bulk rejected all tasks that supposedly interface with humans directly.

Several other patterns arose such as working on cars, lighting stuff on fire, involving super expensive wet lab equipment. I recommended that we reject them. The more tasks I reviewed, the easier it got to come up with reasons to reject. During our weekly meetings, we discussed criteria improvements. My judgment sharpened to discriminate tasks better.

### Rubric Convergence
![Robocurve-venn](/assets/robocurve-venn.png)

Although we would have liked to have benchmark tasks that can declare victory on a job or profession, practical concerns limited what we could accept. Midway through the review process, I learned that these tasks need to run in real life in Robocurve's real warehouse, where all the objects in the benchmark will be procured and the runs babysat by contractors. This brough forth a huge amount of clarity, where we were no longer chasing pure meaning. We were looking for an intersection with feasibility. On top of these requirements, the tasks had to be simulatable, performable on top of a table, and within a reasonable budget.

Here's a readable summary of the characteristics we required for each task:

#### Meaningful
- Realistic difficulty
- Environmental fidelity
- Complete task scope
- Useful outcomes
- Valid scoring
- Category relevance

#### Feasible
- Simulatability
- Equipment affordability
- Benchtop compatibility
- Repeatability
- Measurability
- Demonstrated solvablility

#### Novel
- Distinct from other tasks submitted
- Not famously published
- Not a pick-and-place
- Not a fire-is-hot

The clarity we gained were folded into the agent prompt and new submissions and revisions were pre-judged before human attention. Near the end of the review period, half the tasks being submitted were near dupes and pick-and-places.

In retrospect, we should have built a RAG of all published bimanual benchmark tasks and get the agent to compare each submission against it for novelty. Without this reference, we were guessing from memory.

### Verdict

Together, we delivered over 5300 decisions that yielded 570 accepted tasks. If these tasks are vetted in real life to be published, it's highly likely that top robotics labs will benchmark their policies via Robocurve's warehouse. My judgment will influence how robotics labs prioritize tasks. Later revisions will carry the lessons we earned to accelerate robotics development.

But will this benchmark get goodharted? Will the tasks transfer to real-life application? Will the breadth of tasks signal generalization or overfitting? What will my role be next?
