## Papers (Directly relevant)

### 2019

* Nov | [On the Measure of Intelligence](https://arxiv.org/abs/1911.01547), data and original github: [fchollet/ARC](https://github.com/fchollet/ARC) 

### 2020
 
* Jun | [DreamCoder: Growing generalizable, interpretable knowledge with wake-sleep Bayesian program](https://www.cs.cornell.edu/~ellisk/documents/dreamcoder_with_supplement.pdf) (PDF including supplementary material), arxiv: [abs](https://arxiv.org/abs/2006.08381), code: [ellisk42/ec](https://github.com/ellisk42/ec)
* Nov | [Neural Abstract Reasoner](https://arxiv.org/abs/2011.09860), Poster & Video: [DNC-Transformer Hybrid Architecture](https://eucys2021.usal.es/computing-03-2021/), (skepticism: [on github](https://github.com/fchollet/ARC/issues/82), [on kaggle](https://www.kaggle.com/c/abstraction-and-reasoning-challenge/discussion/220585))
* Dec | [Dreaming with ARC](https://openreview.net/forum?id=-gjy2V1ko6t) (NeurIPS 2020 Poster)
* ??? | [Solving Abstract Reasoning Tasks with Grammatical Evolution](https://www.semanticscholar.org/paper/Solving-Abstract-Reasoning-Tasks-with-Grammatical-Fischer-Jakobs/f988edb67d5d7316367e7a2a23a89cb3609dacae)

### 2021

* Feb | [Abstraction and Analogy-Making in Artificial Intelligence](https://arxiv.org/abs/2102.10717)
* Mar | [Fast and flexible: Human program induction in abstract reasoning tasks](https://arxiv.org/abs/2103.05823)
* Apr | [Object-centric Compositional Imagination for Visual Abstract Reasoning](https://openreview.net/forum?id=rCzfIruU5x5)
* Apr | [PQA: Perceptual Question Answering](https://arxiv.org/abs/2104.03589), Web: [Project Site](https://qugank.github.io/pqa.github.io/)
* Jun | [A Neurosymbolic Approach to Abstraction and Reasoning](https://dspace.mit.edu/bitstream/handle/1721.1/139305/Alford-salford-meng-eecs-2021-thesis.pdf?sequence=1&isAllowed=y) (S. Alford's master thesis, 2021)
* Jun | [ensemble of best solutions to the ARC Challenge](https://www.kaggle.com/competitions/abstraction-and-reasoning-challenge/discussion/234352) (discussion)
* Oct | [Neural-guided, Bidirectional Program Search for Abstraction and Reasoning](https://arxiv.org/abs/2110.11536)
* Dec | [First Steps of an Approach to the ARC Challenge based on Descriptive Grid Models and the Minimum Description Length Principle](https://arxiv.org/abs/2112.00848)
* Dec | LARC: [Communicating Natural Programs to Humans and Machines](https://arxiv.org/abs/2106.07824), code: [samacqua/LARC](https://github.com/samacqua/LARC)

### 2022

* Jan | [Deep Learning Methods for Abstract Visual Reasoning: A Survey on Raven's Progressive Matrices](https://arxiv.org/abs/2201.12382)
* Feb | [A Review of Emerging Research Directions in Abstract Visual Reasoning](https://arxiv.org/abs/2202.10284)
* Feb | [Object-centric Compositional Imagination for Visual Abstract Reasoning](https://openreview.net/forum?id=rCzfIruU5x5)
* Jun | [Differentiable Finite State Machines - Continuous optimization for discrete control](https://google-research.github.io/self-organising-systems/2022/diff-fsm/)
* Oct | ARGA: [Graphs, Constraints, and Search for the Abstraction and Reasoning Corpus](https://arxiv.org/abs/2210.09880)

## Potentially Relevant Papers

### 2015
* Oct | [FlashMeta: A Framework for Inductive Program Synthesis](https://alexpolozov.com/papers/oopsla2015-flashmeta.pdf)

### 2021

* Oct | [Learning Graph Cellular Automata](https://arxiv.org/abs/2110.14237)

### 2022 

* May | [Using Natural Language and Program Abstractions to Instill Human Inductive Biases in Machines](https://arxiv.org/abs/2205.11558) (DeepMind)
* May | "we propose that the goal of intelligence is to occupy space, abstractly"; "A novel theory of behaviour: we are not reward maximizers; instead, we propose that agents optimize occupancy of path action-state space. This simple principle generates complex behaviours." - [Seeking entropy: Complex behaviour from intrinsic motivation to occupy action-state path space](https://arxiv.org/pdf/2205.10316.pdf)
* Jun | [FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness](https://github.com/HazyResearch/flash-attention)
* Jul | TokenGT: [Pure Transformers are Powerful Graph Learners](https://arxiv.org/abs/2207.02505)

## Kaggle ARC (Abstraction & Reasoning Challenge) Competition Results 

* [Leaderboard](https://www.kaggle.com/competitions/abstraction-and-reasoning-challenge/leaderboard)
* [Notebook with visualizations of all training and test examples](https://www.kaggle.com/code/lopuhin/check-all-train-and-test-examples/notebook)
* [The ARC Game](https://volotat.github.io/ARC-Game/)

* 2021 April: 1st and 3rd place ensemble [ARC Late Submission: 29 tasks](https://www.kaggle.com/competitions/abstraction-and-reasoning-challenge/discussion/234352)
* In total 49/100 of the private tasks were solved at least once: [Which tasks were solved](https://www.kaggle.com/competitions/abstraction-and-reasoning-challenge/discussion/157640)

* **1st place**: icecuber, Code was released at [datasets/icecuber/arc-solution-source-files](https://www.kaggle.com/datasets/icecuber/arc-solution-source-files) and as a cleaned up version on github at [top-quarks/ARC-solution](https://github.com/top-quarks/ARC-solution) that also contains a short documentation [ARC-solution_documentation.pdf](https://raw.githubusercontent.com/top-quarks/ARC-solution/master/ARC-solution_documentation.pdf), 
Dockerfile to try the 1st place solution: https://gist.github.com/japonophile/512959a7214eb7142283f481bac7363b

Results of the icecuber code on training and evaluation with different arguments:
```
Arg: 3; Total: 835; Solved: 377; Accuracy: 45.1%
Arg: 23; Total: 835; Solved: 354; Accuracy: 42.4%
Arg: 33; Total: 835; Solved: 358; Accuracy: 42.9%
Arg: 4; Total: 753; Solved: 376; Accuracy: 49.9%
```

All generated outputs of the icecuber solution for the training and evaluation set can be found [here](https://github.com/arc-community/arc-research/tree/dev/prototyping/icecuber_docker/output).

* **2nd place**: Alejandro & Roderic & Yuji; Code: [alejandrodemiquel/ARC_Kaggle](https://github.com/alejandrodemiquel/ARC_Kaggle); blog post: [Finishing 2nd in Kaggle's Abstraction and Reasoning Challenge](https://blog.jovian.ai/finishing-2nd-in-kaggles-abstraction-and-reasoning-challenge-24e59c07b50a) ; video interview (2h01min) [Interview with the 2nd place winner, Alejandro de Miquel - 2nd ARC Kaggle Challenge](https://www.youtube.com/watch?v=W2pBAMoSx6E)

## A study on the Abstraction and Reasoning Corpus (ARC)
[dereklarson](https://github.com/dereklarson) forked Chollet's ARC repository and created [ARC_study](https://github.com/dereklarson/ARC_study). ARC study contains clean python code to model ARC riddles (e.g. boards) transformations and solution graphs and a (Streamlit) web visualization of manually found solutions. See [here](https://arc.dereklarson.info/) for an interactive visual demonstration of the system at work.

## Other Resources

### 2016
* Oct | DeepMind Blog [Differentiable neural computers](https://www.deepmind.com/blog/differentiable-neural-computers) (DNC)

### 2018
* MIT Course [Introduction to Program Synthesis](https://people.csail.mit.edu/asolar/SynthesisCourse/index.htm) by Armando Solar-Lezama

### 2020

* Mar | Video (~40min) about the ARC challenge [The Hardest Kaggle Challenge](https://youtu.be/K5KDZLHsr1o) by Siraj Raval
* Aug | Lex Fridman Podcast #120 [François Chollet: Measures of Intelligence](https://youtu.be/PUAdj3w3wO4), [ARC related clip](https://youtu.be/jkBCyingDbk)
* Nov | Video (2h01min) Interview with the 2nd place winner [Alejandro de Miquel - 2nd ARC Kaggle Challenge](https://www.youtube.com/watch?v=W2pBAMoSx6E)

### 2021 

* Feb | Video (~92min) [Modular Learning and Reasoning on ARC](https://www.youtube.com/watch?v=wyabkjnadng), Andrzej Banburski and Simon Alford
* Feb | Video (~23min) [AI Alignment Problem: Mesa-Optimizers and Inner Alignment](https://www.youtube.com/watch?v=bJLcIBixGj8) by Robert Miles -- discussing the paper [Risks from Learned Optimization in Advanced Machine Learning Systems](https://arxiv.org/pdf/1906.01820.pdf)

### 2022

ARC Challenge 2: on [Lab42](https://lab42.global/challenge/)

* Jul | Matt Mahoney's  [Large Text Compression challenge](http://www.mattmahoney.net/dc/text.html)
