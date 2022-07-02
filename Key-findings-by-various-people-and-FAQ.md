Here I will gather key insights gathered from a variety of places, but primarily from discussions in our Discord server

# Andreaskopf

Q: Do you think without the time restriction of 9 hrs we can solve a lot more than he did with it?

A: Yes, I am optimistic that we search deeper graphs and find solutions quicker than with the ice-cuber search. There is a bit of a challenge to generate 'meaningful' input examples for the DSL, but there are some obvious possibilities which we can try first, e.g. generate randomly, recombine parts of the ARC examples, use a generative model, shrink and discretize natural images or abstract art datasets.

The big challenges are riddles which cannot be effectively represented with the given DSL function set. The simplest way to reduce this problem will be to enhance the set of DSL functions, e.g. we could at least ensure that solutions for all public riddles could be represented.
Making the DSL more general (e.g. Turing complete) would also be a possibility but we would then have to integrate the human priors somehow in a different form, e.g. we cannot let the system automatically generate a curriculum of training examples without guiding or constraining this to the set of riddles with ARC priors ... riddles would probably become quickly unsolvable for humans and look nothing like the real ARC examples (which in many cases are easily solvable for humans)

Neural-guided program search with a nice DSL has much in common with discrete board games like chess. Winning the game is finding a short solution that 'works' for all mini-training set examples. The challenge lies in the large set of possible function graphs which makes brute-force search intractable after a certain depth.

But the DSL itself can be used to generate a synthetic training set .. and since graph depth is a good measure of complexity a curriculum of training examples with increasing depth could be generated - this is similar to learning chess endgames. We know from board games that DL can be used to estimate the current board state and guide the search process towards high-value (winning) branches.

A major difference between chess (and other board games) and ARC is that the set of valid operations is not closed for ARC. The set of ARC mapping functions could consist of all possible functions that humans can easily evaluate in their minds... I am not sure how much of this space could be covered by extending the DSL without generating riddles from the space that is out of reach for humans and therefore irrelevant for ARC...

My plan currently is:
1. Take icecuber DSL and get familiar with it (port to Python)
2. Create a synthetic dataset with examples including DSL-graph-solutions of different complexity (as the basis for curriculum), 
3. Design neural representation of DSL graph + model that can generate graphs, e.g. step by step in an auto-regressive way based on the training examples as inputs.
4. Trains this on the synthetic training set.
5. Build a guided sampler that uses the model for graph synthesis (e.g. ensuring a set of unique candidates)
6. Solve ARC, profit $$$

The model and search procedure are the most important parts. 
- A simple approach would be to auto-regressively generate whole graphs without incorporating intermediate outputs of the sub-graphs, e.g. similar to a language model conditioned on the training examples, maybe with a perceiver architecture that allows a variable number of training examples.
- more complex would be to generate solutions incrementally, e.g. also looking at outputs of intermediate graph candidates or sub-graphs and estimating their relevance with a neural network so that highest scoring graphs could be extended or mutated.


# Yannic Kilcher 

Q: What do you have in mind with this repo -- https://github.com/arc-community/arc ?

A: For now, an agent simply implements the solve_problem (or so) method and hints are privileged information. the goal is obviously to use no hints. When working on a problem, It's often useful to focus on particular sub-problems. while doing this, you'll want to "cheat" and just assume you know the solution to the rest of the problems. For example, if the full problems turn out to be very difficult, we may start with knowing the output board size, the number of colours used, etc. to make the problem easier. Then, over time, we progress to not rely on these hints

