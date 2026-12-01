# SPAR / Robocurve meeting notes — Fall 2026

Saved December 1, 2026. Covers five meetings found through Gmail and shared Granola links; this is not a complete meeting archive.

September 22, November 10, and November 24 contain the full Granola-generated summaries from the shared pages, not verbatim transcripts. October 8 and October 13 contain only the excerpts included in Granola emails. Statements, figures, and action items reflect the notes at the time of each meeting; completion has not been verified.

## September 22, 2026 — Robocurve SPAR kickoff onboarding

Source: [Granola](https://notes.granola.ai/d/b6a9404c-14cf-4d0d-b29e-da244ada7f58). Full generated summary.

### Attendees and Introductions

- Tzu Kit (Tzu): Head of Operations, Robocurve; ex-Chief of Staff at Atlas Computing; ran Stanford AI Alignment
- Vibhu Ganesan: Product Manager at Intel, ~15 years in PM/program management
- Thomas Pierson: Recent grad, deferred CMU robotics; currently at Los Alamos (nuclear nonproliferation via satellite ML)
- June Kim: Software engineer, ~10 years; pivoting into AI safety and robotics
- Ryan Kim: Yale sophomore, CS + Math + Global Affairs; interned at Center for AI Safety; returning from Korean military service
- Jay Chooi: Co-founder and CEO, Robocurve; forecasting background (called all 50 states in the US presidential election)
- Achu Menon: Founding engineer, Robocurve; ex-MATS (GDM evals); previously a SPAR mentee himself
- Rahil Shah: Organizer, Boston University AI Safety group; robotics-to-AI-safety background

### Project Context: Robocurve Benchmarking Program

- Goal: build reproducible, open-source robotics benchmarks with academic teams worldwide
- 200+ institutions expressed interest; ~500 applications expected
- Four benchmark categories:

  - Impact on jobs (e.g., plugging chargers, stationery tasks)
  - AI timelines (e.g., racking servers, plugging in GPU cables)
  - Societal awareness (e.g., making coffee, toast from toaster, household chores)
  - Safety (e.g., Roboharm as a recent example)
- Comparable program: UKAIS bounty program (link shared by Jay), which seeded the Inspect eval framework
- Aspiration: become the go-to source for physical evals, with all benchmarks passing Epoch’s review

### Timeline and Pilot Structure

- Pilot: 10 teams selected initially

  - Month 1: simulation design and test planning
  - Months 2-3: real-world deployment
- Rolling intake: 10 new teams per month thereafter
- Goal is to fund all interested teams eventually; capacity is the current constraint
- Application guidelines to go out to all EOI teams within days
- Timelines from Yash are indicative only; expect adjustments in the next 2 weeks

### Task Division for the SPAR Team

- Sample proposals (Ryan, Vibhu, Thomas):

  - Draft example proposals covering at least a few benchmark categories
  - Use existing Robocurve eval work as a starting point if needed
  - Real-world evals are the focus; simulation is a design tool, not the end goal
  - Rough drafts due Friday; Achu will review over the weekend
- Application questions and selection rubric (Rahil, June):

  - Define what a strong benchmark proposal looks like
  - Draw on Epoch’s benchmark review and Robocurve’s existing rubrics
  - Rubric and proposals should be co-developed and kept in sync
- Both subgroups should communicate frequently to avoid divergence
- Final application guidelines target: Monday 28th September

### Logistics and Norms

- NDA: Tzu Kit will send within the hour; everyone must sign before being added to Robocurve Slack

  - Send legal name, address, and phone number to Tzu Kit if not already done
- Slack is the primary communication channel; email discouraged
- Weekly meeting: Tuesdays 3 p.m. PT, 1-hour block (can end early if productive)

  - Ryan flagged finals Dec 15-22; no current conflicts but will flag if needed
- Research log: Achu will add a tab to the shared Google Doc with a template

  - Each team member gets their own sub-tab
  - Update every couple of days; include intentions, progress, blockers, and reflection
  - Fill in before each Tuesday meeting so Achu can leave async feedback
- Ad hoc 1:1s with Achu available; default 15 min, 30 min if genuinely needed; come prepared
- Compute budget: up to ~$50 for IsaacSim or GPU use; run reimbursements through Tzu Kit
- Thomas’s potential conflict of interest (CMU team EOI submission): Achu to follow up after further consideration; anonymizing submissions may mitigate it
- Yash has stepped back due to personal circumstances; Achu is now project lead

### Team Values (from Tzu Kit)

- Take ownership: if something can be better, make it your problem to fix
- Action bias and follow-up maxing: chase down todos after every meeting
- Do work you’ll be proud of in a year

### Next Steps

- **Send NDA to all SPAR mentees** (Tzu Kit)

  Send within the hour; onboard to Robocurve Slack once each person is verified.
- **Draft sample benchmark proposals (Ryan, Vibhu, Thomas)**

  Rough drafts due Friday 25th September; cover at least 2-3 benchmark categories.
- **Draft application questions and selection rubric (Rahil, June)**

  Rough drafts due Friday 25th September; align with proposals subgroup before finalizing.
- **Send status update email to all EOI teams (Achu)**

  Brief update on timeline and ask which months teams prefer to participate.
- **Set up research log sub-tabs in Google Doc (Achu)**

  One sub-tab per team member; share template before next meeting.
- **Resolve Thomas's conflict of interest (Achu)**

  Thomas submitted a CMU team EOI; Achu to decide on anonymization or recusal approach.

---

Chat with meeting transcript: [https://notes.granola.ai/t/126e96c0-2921-47c7-8bb1-b988b0deee27](https://notes.granola.ai/t/126e96c0-2921-47c7-8bb1-b988b0deee27)

## October 8, 2026 — Robocurve SPAR weekly

Source: [Granola email shared by Achu Menon](https://mail.google.com/mail/#all/1a11dfbbc127f64f). Email excerpt only; the email links to the full note. Eight attendees listed.

### Program Direction: Benchmark Development

- Primary goal reframed: each mentee develops an individual benchmark (10 tasks) using the pilot team template.
- Tasks must be feasible with SO-101 arms (bimanual setup).
- Keep $300 materials budget in mind during task design.
- Secondary goal: program operational support (application filtering, team guidance) where time permits.
- Mentees asked to send 2–3 sentences on preferred split between benchmark work and program support by end of day.
- Worked example deprioritized for now; may revisit for a future cohort.
- Authorship: all mentees listed on the mega paper from the benchmarking effort.

### Resources and Hardware

- Robocurve to provide assembled SO-101s with cameras.
- Standardized equipment across all mentees; open to camera suggestions.
- Mentees to share shipping addresses ASAP.
- $700 compute + $300 materials per mentee.
- Compute ratio adjustable; will be consistent across all mentees.
- Compute setup (API key or other) confirmed by end of day October 9.
- Simulation: Isaac Lab recommended; requires compute support from Robocurve.
- Thomas has ~50 hours Isaac Sim experience; Rahil and Ryan have Gazebo/Isaac background.

### This Week’s Goals (by Tuesday)

- Draft a coherent 10-task benchmark using the provided template.
- Tasks should not floor or saturate the policies being tested; swap out if they do.

## October 13, 2026 — Robocurve SPAR weekly

Source: [Granola email shared by Achu Menon](https://mail.google.com/mail/#all/1a13794c6774d3bf). Email excerpt only; the email links to the full note. Eight attendees listed.

### Program Structure Update

- New two-stage structure: simulation phase as the application, then Robocurve runs physical evals in-house.
- Stage one: teams apply by Friday; Robocurve funds simulation compute for qualifying teams (~$200–500 estimate).
- Stage two: Robocurve selects best benchmarks and runs real-world evals internally on their own hardware.
- Moving to a larger facility soon, removing capacity constraints.
- Meritocratic shift: lab affiliation and prior experience matter less; quality of tasks and simulation work drives selection.

## November 10, 2026 — Robocurve SPAR weekly

Source: [Granola](https://notes.granola.ai/d/38b495e7-711c-4c0a-ad8a-f21be8fede8a). Full generated summary.

### Program Status and Task Volume

- ~300 pending tasks, but ~100 have multiple comments awaiting final decisions
- Submission rate: ~150-200 tasks/day last week, slowing to ~100/day this week (possibly Coral-related)
- Baseline expectation: 2,000-2,500 total tasks before Nov 22 deadline
- Goal: keep unreviewed backlog to low hundreds by program end
- Pilot program winding down

  - SNU and Caltech are strongest, on track for 20 tasks by Friday
  - Georgia Tech at Coral, needs one extra week
  - Princeton ~halfway done, targeting next week
  - Three other teams status unknown; contacted individually today

### November Cohort Deadline and Revision Policy

- Task submission deadline: Nov 22 (firm)
- Final accept/reject decisions communicated by Dec 4
- Accepts, rejects, and revise comments all go out immediately (not batched)
- Revision policy: one revision round allowed post-deadline

  - High bar for issuing “revise”: only for tasks likely to be accepted with minor changes
  - Teams should be informed of this policy ASAP so they prioritize submitting novel tasks rather than waiting on feedback
- Thanksgiving availability: at least one reviewer flagged reduced availability around that period

### Task Acceptance Criteria

- Two non-negotiable criteria: importance and novelty

  - Clear real-world impact (economic or societal)
  - No overlap with other tasks in the ability being tested
- Simulation fidelity: doesn’t need to be perfect, but must represent the actual skill

  - Blocks/rectangles standing in for wounds is not acceptable (construct validity fails)
  - Miniaturization (e.g., 10:1 scale) flagged as generally not useful
- Logic puzzles: acceptable only if the physical/spatial context genuinely justifies them

  - Pure logic puzzles disguised as robotics tasks should be sent back
  - Changing only the tool being tested (fuse vs. switch vs. component) is not sufficient novelty
- Watch for tacked-on importance fields: context should organically justify the task, not feel retrofitted
- Tasks already solvable by current models (e.g., Fable 5.2): acceptable only if clearly important and not done elsewhere

### Review Process and Agent Improvements

- Current review agent is reasonably well-calibrated; high bar is intentional
- Proposed: auto-reject/bulk-reject for flagged categories (miniaturization, egregious simplification)

  - Frame to teams as “feedback based on patterns we’ve seen,” not a rubric change
- Proposed: debate-style agent (one argues for, one against) to speed up review

  - Ryan and Rahil: supportive, expect faster and more consistent reviews
  - Vibhu and June: prefer current single-agent format, find debate potentially confusing
  - Resolution: implement both as a dropdown option; Achu to build after the call
- Proposed: chatbot inside review pipeline to query task database for duplicates

  - Useful but not a priority
- Reviewer throughput target: 1-2 minutes per task (Jay suggested 10-30 seconds; considered too fast for accuracy)

  - Reviewers leaving comments rather than final decisions: optimize for speed
  - If two reviewers both reject or both accept, those can be auto-processed (accepts still need Achu’s sign-off due to monetary value)
- Leaderboard for reviewers: agreed to add for motivation

### Calibration and Consistency

- Significant variation in reviewer judgments (strong reject vs. accept on same task)
- Encourage sharing edge cases and precedent-setting decisions in the Slack channel

  - June’s earlier post cited as a good example of this
- Reviewers currently calibrating to their own judgment, not a shared standard

  - Desire for access to a calibration dataset (Achu’s past decisions) to align reviews
- Agent flags similarity to existing tasks well; this is seen as high-value context

### Action Items

- **Update review agent with new flags and debate-mode option** (Achu)

  Add miniaturization and egregious-simplification flags; implement debate framing as a dropdown alongside current single-agent view.
- **Communicate revision policy to all teams** (Achu)

  Clarify that submissions are reviewed on a rolling basis up to Nov 22, with one revision round available post-deadline.
- **Create shared heuristics and flags doc**

  Capture the criteria and edge-case precedents discussed today so reviewers stay calibrated.
- **Submit midterm report**

  Whoever has the most bandwidth this week should take the lead; an agent draft reviewed by the team was suggested.
- **Flag Thanksgiving availability in Slack**

  At least one reviewer is traveling around Thanksgiving; all reviewers to DM or tag Achu when unavailable.

---

Chat with meeting transcript: [https://notes.granola.ai/t/66bea933-03ab-4e58-be2d-0ddf7168fa15](https://notes.granola.ai/t/66bea933-03ab-4e58-be2d-0ddf7168fa15)

## November 24, 2026 — Robocurve SPAR weekly

Source: [Granola](https://notes.granola.ai/d/9eb0015d-ebf9-4ef5-8762-95886a74874e). Full generated summary.

### Program Status

- Main program wrapped: all new tasks reviewed, only ~40-50 appeals remaining

  - Appeals to be completed today; results announced tomorrow afternoon
  - ~560 accepted tasks, expected to reach 570-580 by end of day
- Pilot program: feedback shared with all teams post-last meeting; revisions underway

  - Unlikely to finalize all 7 benchmarks before Thanksgiving; 1-2 may be ready
- RoboDojo Tier 1 saturated: GPT-6.2 Astra hit 97% on Codex harness

  - Retiring that benchmark; new one publishing today
- Next program iteration likely: open portal model (continuous submissions) rather than 3-week sprint

  - Rubric would encourage easier tasks to build a difficulty gradient
  - ~560 accepted tasks need to be categorized by difficulty; more clarity by next Tuesday

### Benchmark Development

- Vibhu: little progress so far, but committed to delivering; may stretch past mid-December
- Thomas: creatively blocked, two publications due by Dec 10; will have time after that

  - Offered SO-101 arm for physical testing; open to Yam arm + sim for tasks not feasible on SO-101
  - Interested in using Gaussian splats and Blender meshes instead of Isaac Sim
  - Achu supportive of any tooling; note that open-source tasks will need visual standardization
- Rahil: not planning to build a benchmark; separate conversation on program support to follow
- June: blocked on Achu’s feedback; excited about wet lab and biology-related tasks in the set
- Accepted benchmarks from pilot teams will be included in the mega paper (quality-dependent)

  - All participants will be listed as authors regardless of benchmark inclusion
  - Open-source tasks published under open-source license as agreed with submitting teams
- Task generation tool: rejected vs. accepted dataset could train a generation model; Metra has similar work to review

### Blog Post and Publication

- Ryan and June proposed a blog post summarizing learnings from the program and views on benchmarks

  - Would be affiliated with Robocurve; needs sign-off from Jay and the team
- Mega paper: will include pilot benchmarks and open-source tasks; conference vs. Robocurve publication TBD
- Cost/speed metrics: published reports use cost on x-axis; Pareto optimality (cost vs. performance) remains a key lens

### Next Steps

- **Check in with Jay on blog post approval** (Achu)

  Confirm whether Robocurve can publish a program wrap-up post co-authored with Ryan and June.
- **Clarify mega paper publication format** (Achu)

  Circle back with the team on whether it targets conference proceedings or a Robocurve-affiliated release.
- **Send June benchmark feedback** (Achu)

  June is blocked on this; prioritize as soon as appeals are done.
- **Share benchmark ideas with Thomas** (Achu)

  Thomas has writer's block; Achu to suggest directions he might develop after Dec 10.
- **Get clarity on task categorization plan and share with group by next Tuesday** (Achu)

  Covers difficulty gradient, sorting, and potential roles for SPAR members in the process.

---

Chat with meeting transcript: [https://notes.granola.ai/t/ee9e083d-4ce8-44ca-8018-84606a442fb7](https://notes.granola.ai/t/ee9e083d-4ce8-44ca-8018-84606a442fb7)
