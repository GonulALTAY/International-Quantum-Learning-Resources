# Suggested Quantum Computing Learning Pathways

These proposed pathways combine external resources at different levels with the structure of the existing QWorld workshop learning hub. They are instructional recommendations, not a description of a previously delivered course or a qualification awarded by the listed institutions.

## Pathway A — Secondary school and vocational education

**Target audience:** learners with basic school mathematics and an interest in computing or electronics. Python is helpful but not essential at the entry stage.

| Stage | Learning outcome | Suggested resources | Evidence of learning |
| --- | --- | --- | --- |
| 1. Classical information | Represent bits and explain Boolean operations. | [Science on Stage — From Bits to Quantum Leaps](https://www.science-on-stage.eu/material/bits-quantum-leaps?integrated=true) | Predict and verify a simple logic table. |
| 2. Mathematical preparation | Explain probability and represent a state with a simple vector. | [Science on Stage — Basic Concepts](https://www.science-on-stage.eu/material/basic-concepts-quantum-computing?integrated=true); QPrep | Explain how a state representation differs from a measured output. |
| 3. Quantum circuits | Predict measurement statistics for simple circuits and explain what changes under a gate. | [Science on Stage — Basic Concepts](https://www.science-on-stage.eu/material/basic-concepts-quantum-computing?integrated=true); QBronze | Predict probabilities, run a small circuit and explain discrepancies caused by finite sample counts. |
| 4. Correlations and physical models | Explain why a classical hardware analogy does not establish genuine quantum entanglement. | [Science on Stage — From Bits to Quantum Leaps](https://www.science-on-stage.eu/material/bits-quantum-leaps?integrated=true) and [Applications and Realisations](https://www.science-on-stage.eu/material/applications-and-realisations?integrated=true) | Identify what the model represents, what it omits, and how a circuit simulator differs from a physical quantum system. |
| 5. Quantum algorithms | Explain the task solved by a simple oracle or search algorithm and the assumptions behind the comparison. | [Science on Stage — The Supremacy of Quantum Algorithms](https://www.science-on-stage.eu/material/supremacy-quantum-algorithms?integrated=true); QNickel | Compare oracle-query counts for a small example and explain why a tiny demonstration is not evidence of general real-world speedup. |

Use physical or optical activities only with appropriate equipment and instructor guidance. If classroom hardware is unavailable, use simulator-based or non-programming alternatives.

## Pathway B — University and independent learners

**Target audience:** students with introductory Python and linear algebra who wish to progress toward quantum algorithm development.

| Stage | Learning outcome | Suggested resources |
| --- | --- | --- |
| 1. State vectors and gates | Apply matrix operations and calculate measurement probabilities. | QPrep, QBronze and [MIT 8.370.1x](https://openlearninglibrary.mit.edu/courses/course-v1:MITx%2B8.370.1x%2B1T2018/about) |
| 2. Protocols and oracle algorithms | Explain and implement introductory quantum protocols and algorithms. | QNickel and [MIT 8.370.2x](https://openlearninglibrary.mit.edu/courses/course-v1:MITx%2B8.370.2x%2B1T2018/about) |
| 3. Advanced algorithms and analysis | Analyze circuit structure, mathematical assumptions and the scope of algorithmic complexity claims. | QSilver, [MIT 18.435J](https://ocw.mit.edu/courses/18-435j-quantum-computation-fall-2003/) and, for suitable learners, [MIT 6.845](https://ocw.mit.edu/courses/6-845-quantum-complexity-theory-fall-2010/) |
| 4. Noise and communication | Distinguish ideal simulation, finite-shot uncertainty and modeled physical noise. | [MIT 8.370.3x](https://openlearninglibrary.mit.edu/courses/course-v1:MITx%2B8.370.3x%2B1T2018/about) and QWorld specialist self-study modules |
| 5. Research-oriented practice | Design a controlled comparison, record assumptions and interpret performance rather than judging the output alone. | The [Quantum Machine Learning Workshop](https://github.com/GonulALTAY/qml_workshop_kutahya) and advanced independent projects |

The QWorld and MIT materials are complementary recommendations, not formal mappings or equivalent credits.

## Suggested assessment task — prediction, execution, interpretation

Ask a learner to prepare a circuit starting in the zero state, apply a Hadamard gate and measure. The learner should:

1. Predict its output distribution before running it.
2. Compare a small number of simulated shots with a larger number of shots.
3. Explain why the counts need not be exactly equal.
4. Insert a second Hadamard gate before measurement and predict the new output.
5. Record software versions, circuit definitions, shot counts and relevant random seeds.
6. Explain the distinction between sampling fluctuations and hardware noise.

This original assessment outline is designed to evaluate understanding, technical experimentation and documentation together. It does not rely on access to a physical quantum computer.
