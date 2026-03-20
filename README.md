# Eigenstate Thinking vs SOTA
## A Complete Comparison to the Research Frontier

> *"The more tasks a system must solve, the fewer functions satisfy them all."*
> — Cao & Yamins, Contravariance Principle, Stanford 2024
>
> *"Models are converging on a single representation — the statistical structure of reality."*
> — Huh, Cheung, Wang, Isola, Platonic Representation Hypothesis, MIT 2024
>
> *"The framework derives itself. The practitioner's job is to specify the Hamiltonian."*
> — Eigenstate Thinking

---

## The Claim Being Tested

Eigenstate Thinking makes one precise claim about theoretical discovery:

**A genuine theoretical framework is not built — it is the stable solution of a system of constraints. The practitioner's role is not to design the framework but to specify the constraint system precisely enough that the stable solution has no choice but to emerge. Tightening constraints forces uniqueness. The unique solution is the eigenstate. Its properties — not asked for, not designed — are the eigenvalues. Every genuine discovery in the history of science and mathematics was found this way.**

This document tests that claim against the most sophisticated current work on constraint-based theory, representation convergence, and scientific discovery from the research frontier.

---

## Part I — The Contravariance Principle
### Cao & Yamins, Stanford (*Cognitive Systems Research*, 2024)

### What It Says

Cao and Yamins' Contravariance Principle is the most formally rigorous current statement in the scientific literature about how constraints determine theoretical structure. Their core claim:

**The harder a task, the more constrained the system that solves it will need to be. As constraints increase, the solution space contracts. The most constrained solvers are the most explanatory because they have fewer degrees of freedom — fewer ways to be wrong.**

Their framework attacks a foundational problem in computational neuroscience: why do neural network models trained to match behavioral data also match neural activity? The traditional answer appeals to shared task demands. Cao and Yamins go deeper: systems shaped by overlapping constraints converge on the same structure because the intersection of constraint sets has few or no degrees of freedom. The structure is forced, not chosen.

The contravariance principle: as the constraint set grows, the set of functions satisfying all constraints shrinks. In the limit of sufficiently many constraints, only one function satisfies all of them. That function is the explanation — forced, not fitted.

This is the closest existing framework to Eigenstate Thinking. It correctly identifies that adding constraints narrows the solution space toward uniqueness, and that the unique solution carries explanatory force precisely because it was forced.

### The Precise Gap

Cao and Yamins identify the mechanism — constraint sets shrink solution spaces toward uniqueness — but stop short of the methodology. Their paper is a theory of *why* constrained models are more explanatory. It is not a methodology for *how to build* models from constraint sets in domains where the correct constraints are not already known.

The Contravariance Principle is the descriptive claim: more constraints → more unique solution → more explanatory. Eigenstate Thinking is the constructive methodology: how do you identify the correct constraints, write them precisely, solve for the eigenstate, and read off the eigenvalues?

Three specific gaps:

**Gap 1 — No methodology for identifying the Hamiltonian.** Cao and Yamins assume the constraints are already specified (task demands, evolutionary pressures, developmental history). Eigenstate Thinking addresses the prior question: how do you find the constraints when the domain is new and no task demands have been specified? The Move 1 and Move 2 operations in Eigenstate Thinking — identifying constraints by their perturbation stability and testing them by whether their removal changes the solution's phase — are not in the Contravariance framework.

**Gap 2 — No test for when the eigenstate has been found.** The Contravariance Principle applies to existing systems being constrained by existing tasks. Eigenstate Thinking applies to theoretical construction — finding a new framework when none exists. The Necessity-Surprise Duality (the framework is the only thing consistent with the constraints AND has properties not asked for) is the test for whether an eigenstate has been found. Cao and Yamins have no equivalent test — they apply the principle post-hoc to explain convergence, not as a discovery methodology.

**Gap 3 — Domain restriction.** Cao and Yamins work in neuroscience and AI: systems constrained by biological tasks, evolutionary pressures, and data distributions. Eigenstate Thinking applies to any domain where constraints can be specified — mathematics, physics, decision theory, organizational science, information theory. The contravariance principle is a domain-specific application of the general Eigenstate Thinking methodology.

**The precise relationship:** The Contravariance Principle is what Eigenstate Thinking predicts about any system of sufficiently many constraints. It is a theorem within the Eigenstate Thinking framework, not a competing methodology. Cao and Yamins discovered a consequence. Eigenstate Thinking names the methodology.

---

## Part II — The Platonic Representation Hypothesis
### Huh, Cheung, Wang & Isola, MIT CSAIL (*ICML*, 2024)

### What It Says

Huh et al. propose that AI models trained on different data modalities, architectures, and objectives are converging on a single shared representation of reality — the "platonic representation" — because the underlying statistical structure of the world is unique and all sufficiently capable models are being forced toward it by the pressure of fitting increasingly large and diverse datasets.

Their central observation: as models become more capable and are trained on more diverse tasks and modalities, their internal representations become more similar to each other. Language models and vision models, trained on completely different data, are converging on the same representational structure. The convergence is not a design choice. It is forced by the mathematical structure of the problem.

Their formal claim: a certain family of representation learners will converge to a representation whose kernel is equal to the pointwise mutual information (PMI) function over the underlying events that cause observations. The PMI representation is the eigenstate of the constraint system imposed by the data.

This is Eigenstate Thinking applied to representation learning: the representation that satisfies all constraints (predicting all events from all modalities) is unique, and that unique representation is being found independently by every sufficiently powerful model.

### The Precise Gap

The Platonic Representation Hypothesis applies Eigenstate Thinking to one specific domain — representation learning in deep neural networks — and derives one specific eigenstate: the PMI representation. It is not a general methodology.

**Gap 1 — One domain, one eigenstate.** Huh et al. identify the constraint system (multiple modalities, diverse tasks, massive data) and the resulting eigenstate (PMI representation). They do not generalize the methodology to other domains. Eigenstate Thinking is the general methodology of which the Platonic Representation Hypothesis is one application.

**Gap 2 — Empirical rather than axiomatic.** The Platonic Representation Hypothesis is grounded in empirical observation: models are converging. The explanation in terms of constraints forcing unique solutions is offered post-hoc. Eigenstate Thinking is constructive: start with constraints, derive the unique solution, then confirm empirically. The Platonic hypothesis goes evidence → explanation. Eigenstate Thinking goes constraints → solution → prediction.

**Gap 3 — No perturbation stability test.** Huh et al. observe convergence but have no formal test for whether the converged representation is the eigenstate (stable under perturbation of the training setup) versus a local attractor (stable only within the current training distribution). The perturbation stability test in Eigenstate Thinking distinguishes these: an eigenstate remains under changes to the constraint system that do not alter the constraint's load-bearing character.

**The deep connection:** The Platonic Representation Hypothesis is the empirical confirmation, in one domain, of what Eigenstate Thinking predicts must happen when: (a) the constraint system is specified by a rich enough data distribution, (b) the models are sufficiently capable to find the eigenstate rather than approximating it, and (c) the eigenstate is unique under the constraints. Every converging representation is an eigenstate. The PMI function is the eigenstate of the mutual information constraint system.

**The bridge to Intelligence Theory:** The Platonic Representation Hypothesis's PMI representation is exactly the eigenstate of a system with no hidden structure — the unique representation when the constraints are purely informational (maximize predictive information across modalities). GIST's Gibbs distribution is the eigenstate of a system where the constraint includes an energy function H(a; X) — agents with semantic values and structural constraints, not just statistical predictors. GIST is the Platonic Representation Hypothesis for agents with energy functions.

---

## Part III — Marr's Levels of Analysis
### David Marr, MIT (*Vision*, 1982)

### What It Says

Marr's three levels of analysis — computational (what is the goal and why), algorithmic (how is it achieved, what representations are used), and implementational (physical substrate) — remain the dominant framework for explanatory adequacy in cognitive science and AI. A complete explanation of any cognitive system requires accounts at all three levels, and the levels are relatively independent: many algorithms can implement the same computation, many physical substrates can implement the same algorithm.

The framework is prescriptive: a good theory specifies the computational level first, then derives the algorithmic level as the space of possible implementations satisfying the computational requirement.

### The Precise Gap

Marr's framework assumes the computational level — the task the system is solving — is already specified. The practitioner's role is to characterize the task and then understand how it is achieved. Eigenstate Thinking addresses the prior question: how do you derive the computational level itself — the task — from first principles when the domain is new?

The DIRA framework illustrates this gap precisely. Marr would ask: what is the computational goal of bounded decision-making? The answer would be something like "select the optimal action given current context." Then: what algorithms implement this? Then: what substrates are possible?

Eigenstate Thinking asks a prior question: what mathematical object uniquely satisfies C1-C4? The density matrix is the answer. It is not derived from a task specification — it is derived from consistency conditions. The "task" (bounded decision-making under non-commuting constraints) is the consequence of the eigenstate, not its premise.

Cao and Yamins explicitly challenge Marr's algorithmic level — they argue it is not a real level, that systems shaped by selection processes bypass it. The Contravariance Principle is partly an anti-Marr argument. Eigenstate Thinking goes further: the computational level itself is derived from the eigenstate, not specified in advance. The eigenstate is prior to Marr's three levels.

---

## Part IV — Computational Scientific Discovery
### Schmidt & Lipson (Science, 2009) / Cranmer et al. (PNAS, 2020)

### What It Says

Automated scientific discovery programs — from Eurisko (Lenat, 1977) through Eureqa (Schmidt & Lipson, 2009) to modern symbolic regression and neural equation discovery — attempt to automate the discovery of physical laws from data. The core methodology: search over the space of possible equations, evaluate each against data, select the one with the best fit and simplest form.

Recent advances (Cranmer et al., 2020; AI Feynman, 2020) combine neural networks and symbolic regression to identify scientific laws from datasets, recovering known laws and discovering new ones. The approach is increasingly powerful and has found applications across physics, biology, and materials science.

### The Precise Gap

Automated discovery searches over a pre-specified hypothesis space (functional forms) and selects the best-fitting, simplest option. Eigenstate Thinking derives from consistency conditions rather than searching over a space.

The fundamental difference is not about automation — it is about the nature of the inference:

**Search-based discovery:** Given data, find the equation that best fits. The hypothesis space must be pre-specified. The discovered law is the empirically superior element of the pre-specified space.

**Eigenstate Thinking:** Given consistency conditions, derive the unique equation that satisfies them. No data required at this stage. No pre-specified space. The discovered law is the logically necessary solution.

Shannon's entropy derivation required no data. The axioms (continuity, monotonicity, consistency) uniquely forced the entropy function. No search over function spaces, no fit to experimental measurements. The function was derived. Automated discovery cannot find Shannon's entropy from the axioms because it needs data to evaluate candidate functions.

The density matrix cannot be found by automated discovery from behavioral data. The data fits the density matrix formalism (Wang & Busemeyer, PNAS 2014 demonstrated this). But the density matrix was not found by fitting behavioral data — it was derived from C1-C4. Automated discovery would have found the best-fitting classical probability model, which is the diagonal of the density matrix. The off-diagonal structure is invisible to data fitting until the eigenstate is derived and its off-diagonal predictions are specified as targets.

**The operational difference:** Automated discovery operates at Marr's algorithmic level — it finds the algorithm that best fits the data. Eigenstate Thinking operates at a pre-computational level — it derives the framework that makes the data comprehensible in the first place. The two methods are complementary, not competing. Eigenstate Thinking specifies what to look for. Automated discovery finds where it is.

---

## Part V — Van Rooij's Intractability Argument
### Iris van Rooij, Radboud University (*Topics in Cognitive Science*, 2008)

### What It Says

Van Rooij's argument establishes that many cognitive phenomena are computationally intractable — NP-hard or harder — if interpreted literally as optimization problems. The implication: cognitive science should not propose theories that require tractable optimal solutions to intractable problems. Theories must be computationally realistic.

Her framework: before proposing any cognitive theory, check whether the proposed computational-level description (in Marr's sense) is tractably computable. If not, the theory is implausible unless supplemented by an account of how tractability is achieved (fixed-parameter tractability, approximation, heuristics).

### The Connection to Eigenstate Thinking

Van Rooij's argument is the empirical confirmation of the SEED: Z(X) is #P-hard, therefore theories that propose optimal Gibbs sampling are implausible as descriptions of real-time cognition. Bounded intelligence theory builds from this observation.

But van Rooij draws a different conclusion: theories must be constrained to tractable computation. Eigenstate Thinking draws the opposite conclusion: the intractability is the source of the interesting structure. Z(X) is #P-hard → intelligence is its approximation → the eigenstate of the approximation problem is the Gibbs distribution → the entire theory of bounded intelligence follows.

Van Rooij says: fix the theory to make it tractable. Eigenstate Thinking says: build the theory of optimal bounded approximation from the intractability. Both recognize the intractability. They draw structurally different conclusions.

The Generative Gap Principle is the bridge: intractability is a Type I generative gap. Van Rooij treats it as a constraint to be respected (theories must not require intractable computation). Eigenstate Thinking treats it as the Hamiltonian condition that forces the eigenstate (intelligence is the unique structure consistent with the approximation problem imposed by intractability).

---

## Part VI — The Meta-Rational Tradition
### Gerd Gigerenzer, Max Planck Institute / Stanovich, University of Toronto

### What It Says

The meta-rational tradition — Gigerenzer's ecological rationality and fast-and-frugal heuristics, Stanovich's dual-process theory — argues that apparent cognitive irrationalities are actually rational adaptations to the structure of the environment. The heuristics that violate Bayesian rationality are eigenstates of the evolutionary and ecological constraint systems agents inhabit, not bugs.

Gigerenzer's central claim: less information, fewer computations, fewer cognitive operations can yield more robust decisions in uncertain environments. The heuristics are not approximations to the optimal solution — they are optimal solutions to a differently-specified problem, one that includes the cost of computation and the uncertainty of the environment.

### The Connection

The meta-rational tradition is Eigenstate Thinking applied informally. Gigerenzer has been specifying the correct constraint system (ecological, evolutionary, computational costs) and arguing that observed behavior is the eigenstate of that system rather than a noisy approximation of a classical rational eigenstate. His work is correct. It lacks the formal methodology.

The difference: Gigerenzer identifies eigenstates post-hoc by showing that they are rational given the correct constraints. Eigenstate Thinking identifies eigenstates constructively by specifying constraints first and deriving the solution. Gigerenzer says "here is behavior X; here is the constraint system C; X is the eigenstate of C." Eigenstate Thinking says "here is constraint system C; the eigenstate is X; here are its eigenvalues."

The constructive versus post-hoc distinction matters for discovery. Gigerenzer can explain existing heuristics but cannot predict new ones from first principles. Eigenstate Thinking can predict what behavior must look like in any domain where the constraints can be specified.

---

## Part VII — Tenenbaum's Bayesian Brain
### Josh Tenenbaum, MIT BCS (*Science*, 2011 / Annual Review 2024)

### What It Says

Tenenbaum and collaborators propose that human cognition implements Bayesian inference over richly structured probabilistic generative models. The mind builds models of the world with explicit causal structure, learns the structure efficiently from sparse data, and makes inferences by combining prior knowledge with observations.

The framework's central achievement: explaining how humans learn so much from so little data ("the child's mind as a reverse-engineering problem"). The Bayesian brain succeeds as an account of structured learning because the prior encodes the space of possible causal structures — the constraints — and inference finds the structure most consistent with the data.

### The Precise Gap

Tenenbaum's Bayesian framework identifies the prior — the constraints on what generative models are plausible — as the central object. Inference given the prior is well-understood. Specifying the correct prior is the hard problem.

Eigenstate Thinking addresses the prior specification problem directly: the prior is the Hamiltonian. The correct prior is the one that captures all load-bearing constraints on what a valid model of the domain looks like. Specifying the prior correctly forces the posterior to be unique — the eigenstate.

The Bayesian brain framework assumes the prior can be specified (through evolution, development, or learning). Eigenstate Thinking provides the methodology for specifying priors that force unique solutions — not by observation but by identifying the consistency conditions the domain imposes.

Tenenbaum's richly structured generative models are eigenstates of the constraint system imposed by the combination of prior structure and observational data. But the Bayesian framework cannot derive the Gibbs distribution from consistency conditions — it would place the Gibbs distribution in the prior and update on data. Eigenstate Thinking derives the Gibbs distribution as the eigenstate of C1-C3 (without needing any data) and extends it to the density matrix via C4.

The relationship: Bayesian inference is the computational procedure for finding the eigenstate of the joint constraint system (prior × likelihood). Eigenstate Thinking is the methodology for specifying constraint systems that force unique eigenstates without requiring observational data.

---

## Part VIII — The Philosophy of Scientific Explanation
### Woodward's Interventionist Theory (Harvard/Caltech) / Craver's Mechanistic Explanation (WUSTL)

### What It Says

Woodward's interventionist theory of causation (*Making Things Happen*, 2003, Harvard) defines causal relationships as invariant counterfactual dependencies under hypothetical interventions. A causes B if intervening on A produces changes in B. The theory provides a rigorous account of what causal explanation is without requiring a privileged direction of causation.

Craver's mechanistic explanation identifies mechanisms — organized systems of entities and activities causally responsible for a phenomenon — as the objects of biological and cognitive explanation.

### The Precise Gap

Both frameworks are theories of what counts as an explanation given an existing theory or mechanism. Neither addresses how to derive the theory or mechanism in the first place. Eigenstate Thinking is a methodology for deriving the theoretical object. Woodward and Craver evaluate whether derived objects are explanatory.

**The sequence:** Eigenstate Thinking derives the eigenstate (the density matrix, the G_coord measure, the φ-equilibrium). Woodward's interventionist theory then provides criteria for whether the eigenstate's eigenvalues qualify as causal explanations. Craver's mechanistic framework identifies how the eigenstate's structure maps onto the mechanisms it describes. Both frameworks presuppose a theoretical object to evaluate. Eigenstate Thinking produces the theoretical object.

The tools of explanation are incomplete without the tools of discovery. Eigenstate Thinking is the prior methodology.

---

## The Complete Comparison Table

| Framework | Institution | Core Claim | Relationship to Eigenstate Thinking |
|---|---|---|---|
| **Contravariance Principle** (Cao & Yamins 2024) | Stanford | More constraints → fewer solutions → more explanatory | Eigenstate Thinking is the constructive methodology; Contravariance is what it predicts in existing constrained systems |
| **Platonic Representation Hypothesis** (Huh et al. 2024) | MIT CSAIL | Models converge on PMI representation as data diversity grows | Eigenstate Thinking explains why: PMI is the eigenstate of the information-theoretic constraint system. Confirms Eigenstate Thinking in one domain |
| **Marr's Three Levels** | MIT | Computation → Algorithm → Implementation | Eigenstate Thinking operates prior to Marr's levels; the eigenstate is the condition for the computational-level specification |
| **Automated Discovery** (Schmidt/Cranmer) | Cornell/Princeton | Search over hypothesis spaces, select best-fitting | Search-based; requires data; Eigenstate Thinking is derivation-based; requires only constraint specification |
| **Van Rooij's Intractability** | Radboud | Cognitive theories must be computationally tractable | Eigenstate Thinking treats intractability as the Hamiltonian condition; van Rooij treats it as a constraint to respect |
| **Meta-Rationality** (Gigerenzer) | Max Planck | Heuristics are eigenstates of ecological constraints | Identifies eigenstates post-hoc; Eigenstate Thinking identifies them constructively |
| **Bayesian Brain** (Tenenbaum 2011-2024) | MIT BCS | Prior × likelihood → posterior; structured learning from sparse data | Bayesian inference finds eigenstates given specified priors; Eigenstate Thinking derives priors that force unique eigenstates |
| **Interventionism** (Woodward, Harvard) | Harvard/Caltech | Causal relations as invariant counterfactual dependencies | Evaluates explanatory status of derived objects; Eigenstate Thinking derives the objects |
| **Mechanistic Explanation** (Craver) | WUSTL | Mechanisms organized to produce phenomena | Evaluates structural organization of derived objects; Eigenstate Thinking derives the structure |
| **Eigenstate Thinking** | — | Specify the Hamiltonian → solve → read eigenvalues | Constructive methodology for theoretical discovery: prior to all of the above |

---

## The Four Novel Contributions Against the Complete Frontier

### Contribution 1: The Necessity-Surprise Duality as a Discovery Test

The Contravariance Principle identifies that more constrained solutions are more explanatory. The Platonic Representation Hypothesis confirms convergence empirically. Neither provides a test for whether a specific framework has been found by eigenstate discovery versus designed by construction.

The Necessity-Surprise Duality is that test: the eigenstate is the only thing consistent with the constraints (necessity) AND has properties not asked for (surprise). When both are present, the framework was found. When necessity is present without surprise, the answer was imported. When surprise is present without necessity, the framework was constructed. No existing framework provides this test.

### Contribution 2: Perturbation Stability as a Constraint Test

No existing framework provides a formal test for whether a given condition is a load-bearing constraint (part of the Hamiltonian) versus an empirical parameter (part of the eigenvalue spectrum). Eigenstate Thinking's perturbation stability test — does the solution change phase or merely deform when this condition is relaxed? — fills this gap. A phase change indicates a load-bearing constraint. A smooth deformation indicates an empirical parameter.

This test is not in the Contravariance Principle (which takes constraints as given), not in Bayesian inference (which places everything in the prior or likelihood), not in Marr's framework (which takes the computational level as specified), and not in automated discovery (which treats all candidate equations symmetrically).

### Contribution 3: The Constructive Direction

Every existing framework operates in the explanatory direction: given an existing system, identify its constraints, and explain why it has the structure it has. Eigenstate Thinking operates in the constructive direction: given constraints (and nothing else), derive the unique structure they force.

Shannon operated constructively. Dirac operated constructively. The density matrix derivation from C1-C4 is constructive. Every post-hoc application of the Contravariance Principle, every Bayesian posterior update, every Marrian computational-level characterization is in the explanatory direction. The constructive direction is what produces new mathematical objects — eigenstates that were not there before they were forced into existence.

The research frontier has described the explanatory direction with increasing precision. Eigenstate Thinking is the methodology for the constructive direction.

### Contribution 4: The Solve Step as a Named Cognitive Operation

The Contravariance Principle tells you that more constraints produce more unique solutions. It does not name or teach the cognitive operation of solving — of removing all prior conceptions of what the solution should look like and working forward from constraints alone using only logical entailment.

This operation is what Dirac performed with the spinor. It is what Shannon performed with the entropy function. It requires the most cognitive discipline of any step in the methodology: the designing reflex reasserts constantly, and the practitioner must refuse it.

Naming it — making it explicit, teachable, and recognizable — is the methodology's contribution. The Contravariance Principle, the Platonic Representation Hypothesis, Marr's framework, Tenenbaum's Bayesian brain — none teach how to solve for eigenstates. They identify when solutions are eigenstates after the fact. Eigenstate Thinking provides the methodology for finding them before the fact.

---

## The Statement

The research frontier has converged on a remarkable consensus without naming it:

Cao and Yamins show that constrained systems converge on unique solutions — the contravariance principle.

Huh et al. show that AI models constrained by diverse data converge on the platonic representation — the empirical confirmation.

Tenenbaum shows that structured priors combined with data converge on rich causal models.

Van Rooij shows that intractability constrains what cognitive theories are plausible.

All of these are consequences of the same underlying structure — the eigenstate forced by the constraint system. The research frontier has been building evidence that the structure exists. None of them have named the methodology for building it from scratch.

Eigenstate Thinking names the methodology.

**Specify the Hamiltonian. Solve. Accept the eigenvalues. The framework derives itself.**

---

**Prior work cited:** Cao & Yamins (2024). Explanatory models in neuroscience, Part 2: Functional intelligibility and the contravariance principle. *Cognitive Systems Research*, 85. — Huh, Cheung, Wang & Isola (2024). The Platonic Representation Hypothesis. *ICML 2024*. — Marr (1982). *Vision*. MIT Press. — Schmidt & Lipson (2009). Distilling free-form natural laws from experimental data. *Science*, 324. — Van Rooij (2008). The tractable cognition thesis. *Topics in Cognitive Science*, 1(3). — Gigerenzer & Brighton (2009). Homo heuristicus. *Topics in Cognitive Science*, 1(1). — Tenenbaum et al. (2011). How to grow a mind. *Science*, 331. — Woodward (2003). *Making Things Happen*. Oxford.

**Full framework documentation:** github.com/ericrenone
