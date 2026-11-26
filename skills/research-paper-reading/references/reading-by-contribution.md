# Questions by contribution

Use alongside the [paper note template](../assets/paper-note.md). Identify the paper's main contribution type first and select the questions that bear on its central claims. Combine sections for papers with multiple contributions.

## Algorithms, models, and learning methods

- Objective and information: how do the training loss, evaluation task, and intended use align? What information is visible during training versus inference? Are extra labels, pretrained weights, or teacher outputs used?
- Mechanism: what are the exact steps from input to output, including state updates, optimization or sampling loops, and stopping rules? Which approximations save compute, and what properties do they change?
- Contribution boundary: which parts come from prior methods, and which difficulty does the new component target? Compared with the nearest baseline, are available information, parameter counts, budgets, and task definitions matched?
- Experimental interpretation: does the data split support the generalization claim? Were hyperparameters selected using test feedback? Do ablations change capacity or compute at the same time? How do gains vary across tasks, scales, and random seeds?
- Cost: separate preprocessing, training, external solver, and inference costs. When speedups are claimed, check end-to-end timing, hardware, batch size, and numerical precision.

## Theory, proofs, and mathematical analysis

- Objects and assumptions: what model class, data distribution, observation model, regularity conditions, and parameter ranges are assumed?
- Conclusion type: does the theorem establish existence, uniqueness, identifiability, convergence, an error bound, computational complexity, or impossibility? How do quantifiers, probabilities, constants, asymptotic order, and limiting regimes behave?
- Proof structure: how do the main lemmas connect, where does each key assumption enter the argument, and which external results does the proof depend on?
- Practical meaning: does the analyzed object match the implemented algorithm? Is the bound informative at experimental scale? What does a special case, limiting case, or counterexample reveal?
- Verification depth: following the proof idea and checking steps line by line are distinct activities. Record which you completed and log unverified steps for revisit.

## Empirical mechanisms, phenomena, and scientific modeling

- Unit of observation: what are the independent units (individuals, batches, cells, time windows, or simulation seeds), and how are nested or correlated observations handled?
- Measurement and meaning: what was physically or computationally measured, and what concept or quantity does the metric stand for? How do noise, missing data, proxies, or preprocessing affect the signal?
- Explanation: what do the data show directly, and how do the authors move from observation to mechanism? Which controls, interventions, or natural variations rule out competing explanations?
- Statistics: how do effect sizes, repeat units, interval or error-bar definitions, multiple comparisons, and test assumptions bear on the claim? Do not infer statistical significance solely from whether error bars overlap.
- Extrapolation: to which populations, systems, or operating conditions does the evidence extend, and are controls matched across those conditions?

## Datasets, benchmarks, and evaluation

- Construction: what are the data sources, licenses, sampling rules, annotation protocols, and quality controls? Are labels or reference answers human-annotated, physically measured, simulated, or model-generated?
- Splits and leakage: how are deduplication and temporal, subject, or source splits enforced? What is shared between train and test, and could pretraining overlap or near-duplicates skew scores?
- Coverage: how well does the task distribution match real use? What rules govern synthetic data? Does larger dataset volume actually reflect more independent samples?
- Metrics: how are aggregation, normalization, missing predictions, and failed runs handled? Do metrics align with the target capability, or can shortcuts inflate rankings?
- Stability and reuse: do rankings hold across budgets, settings, and splits? Do the released data, evaluation scripts, and access terms support follow-up comparisons?

## Systems, software, and engineering

- Workload and task: what user or system operation is targeted, and what are the workload characteristics, scale, constraints, and baselines?
- Design: what are the architecture, data path, key interfaces, and scheduling mechanisms? Which component drives the claimed capability or performance shift?
- Evaluation: inspect throughput, latency, memory, reliability, cost, or user outcomes as relevant. Do the hardware setup and workload support the stated comparison?
- Mechanism and failure modes: what do component ablations, load sweeps, scaling curves, and failure cases show? Do performance gains depend on external services or extra hardware resources?
- Usability: which components, versions, and runnable examples are released, and what data, dependencies, licenses, and maintenance conditions govern reuse?

## Reviews, perspectives, and methodological guides

- Scope and method: what question and time span are covered, and how were sources selected? Distinguish narrative, scoping, and systematic reviews by actual procedure.
- Structure: how is the field organized (by task, assumption, mechanism, or evidence), and which research traditions or competing frameworks are omitted?
- Primary sources: which primary studies support the decisive claims? Trace any claim that affects your own project back to the original paper.
- Consensus and conflict: where do studies agree or diverge, and do conflicts stem from task definitions, terminology, datasets, or methods?
- Takeaway: preserve the field map, key concepts, landmark papers, and next reading leads. Record opinions and recommendations as arguments or experience rather than verified performance findings.

## Cross-field method transfer

In addition to the relevant section above, answer four questions:

1. How do objects, states, and variables in the source field map onto the target setting?
2. Is the information required by the original method observable or obtainable in the target setting?
3. Which parts of the mechanism survive the move, and which parts must be redesigned?
4. What concrete data check, derivation, or computational test will distinguish a working transfer from a superficial analogy?

Shared terminology across fields is a search lead. A discussable transfer requires explicit correspondence across states, feedback, constraints, or computational operations.
