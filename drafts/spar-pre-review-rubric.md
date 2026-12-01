# Pre-review benchmark proposal rubric

Source: June supplied this text in conversation and identified it as predating task review. Exact date, authorship of individual passages, adoption, and enforcement are not established here. Preserved below as supplied, with Markdown formatting. Companion: [lesson notes](building-a-robotics-benchmark.md).

## Following sections deferred until post-application

Submit for a benchmark proposal with 1 or 2 sample task specifications for the following requirements and rubric.

## Motivation (why?)

- Headline question: what is this benchmark trying to disambiguate?
- Stakeholder identification (who cares?)
- Task relevance: which class of real-world tasks does this benchmark represent?
- Interpretation: what do the reported metrics mean to stakeholders?
- Scope boundary: what does it not measure?

## Qualitative characteristics we're looking for

- Relevance: Is it on theme?
- Validity: Do the tasks reflect the question being asked?
- Verifiability: Are the tasks easy enough to measure?
- Durability: How long would this benchmark last before saturation?
- Repeatability: Can others recreate comparable conditions?
- Speed: Can this be run in a reasonable amount of time?
- Novelty: What does this measure that existing benchmarks don't?

| Quality | Unacceptable example | Acceptable example |
| --- | --- | --- |
| Relevance | Generic block stacking labeled “job replacement” without a link to work people do. | Sample 20 packing tasks from documented work orders |
| Validity | “Pack an order” scores only whether the carton is closed. | Open each finished carton; pass only for exact SKU and count, undamaged goods, and a closed seal. |
| Verifiability | A reviewer decides whether a cable “looks connected” from one image. | Log meter continuity below 1 Ω and whether the connector stays seated during a 10 N pull. |
| Durability | Every tested robot already passes every task. | Report acceptance separately for three tiers: single SKU, mixed SKU, and mixed SKU with padding. |
| Repeatability | Uses whatever worn boxes happen to be available. | Use 300 × 200 × 150 mm corrugated cartons; |
| Speed | Setup and scoring allow only a handful of trials during the project. | Complete and score 20 trials, including resets, within one eight-hour operator shift. |
| Novelty | Renames an existing suite and uses the same tasks and score. | Add continuity and pull checks to visual insertion; test whether misseated connectors change score. |

## Certain rejection for any of the following

- No cost or time estimates
- Unfalsifiable metrics. For example, “adult-level competency” without objective definition
- The reported result does not depend on physical robot behavior

## Sample Task scope

Must provide

- Setup procedure, and allowed starting states.
- Instructions for robot
- Maximum time allowed before reporting failure
- Metric for success / fail / partial-credit
- Verification procedure

## Example task: pack, tape, and place a carton

**Materials**

A 12 × 8 × 6 inch cardboard box, packing paper, 48 mm tape, and a dispenser.

**Setup**

Standard workspace as specified: https://abc.bot/hardware.html

A prepacked box with 1kg of contents inside starts with its top flaps folded. Packing tape and a dispenser are within reach. The carton is not clamped.

**Instruction**

“Seal the top of the carton with tape.”

**Time limit**

Two minutes

**Pass**

A continuous strip of tape covers the full top seam and extends at least 20 mm down each end. When the box is inverted for 5 seconds, the top stays closed and the contents remain inside.

**Check**

The inversion test. Record whether failure was due to tape placement, adhesion, or timeout.

## Certain rejection for any of the following

- No valid completion is possible with physical capability
- Ambiguous verification procedure/condition
- Obviously unsafe operation (e.g. handling loaded firearms)
- Destruction of out-of-scope objects passes verification (e.g. breaks other mugs while moving one)
