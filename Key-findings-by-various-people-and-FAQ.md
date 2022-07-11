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


---
Q: Has someone made a list of human instructions for how to generate the correct transformation?

A: There are already a number of human instructions on how to generate the correct transformation for many ARC examples, e.g. see:   https://github.com/samacqua/LARC

But I fear that the numbers here are WAY too small. And of course, these solution instructions are only one part .. the more challenging part is to discover the rule behind the riddle based on the training examples. And here the big challenge is not to limit your agent types of riddles that you can inspect in the public data but to train it in a general way based on what humans know and can solve.

IMO a true pro approach would teach the system a wide range of common concepts, like objects/background segmentation, edges, corners, round&square, filled&hallow, basic shapes (square, rectangle, triangle, circle), outside/inside, repetition, lines, order, symmetries, sizes, count, distances, pattern completions, behaviour (bounce, attract, repel), walls, mazes, logic, basic algorithmic shapes (spiral, meander), logic, set operations, exclusion etc.
It is pretty futile to train systems only on the public ARC dataset ... the distribution of possible human-solvable riddles is much larger and the given training set is a joke, it is as if you gave a language model 800 sentences and would expect it to outperform models trained on the whole internet.

# George Rey

## Concepts and Ideas

### Observations

* The **ARC Challenge hidden riddle set** likely requires `skills` that are not needed for the **Public riddle set**. Automated discovery of these concepts and `skills` is in fact the core idea of the entire challenge. Expect **at least** a `distribution shift`.
* For each `riddle`, for each input/output `board`, for each `skill`, the clues that are an effect of a given `skill` can be present multiple times. In other words, a given feature (or `skill`) of the `function` can generate multiple observable, coherent clues.
* The content of the `challenge board` is not random, but rather, comes from a `generating function`. The generating function only ever generates content that is compatible with the `processing function` that we are looking for. This means that we can attempt to recover the `generating function` from the input boards alone, and when that is done, this might help in finding the `processing function`. This is akin to "discovering which world are we in" -- or "which abstraction of the real world has been used here". 

### Approaches

* Build a DSL and use AlphaGo/AlphaZero like tree search
* Build a synthetic training data set generator. Include handmade examples of **all** of the "prior knowledge" fundamentals proposed by the original paper. Include procedural generation of new pattern generation programs. see the [Paper review](Review-of-concepts-for-the-DSL-to-cover.md)
* A `skill` can be considered `useful` if it is used in at least two or more riddles
    * it is even stronger if it is used in conjunction with other `useful` `skills` rather than alone

Q: Would coding the operations in OpenCL or CUDA accelerate them enough to be worthwhile for the brute-force program search?
A: If we are doing an extensive program search, it makes sense to try a given program on all the riddles at the same time -- single program, multiple data,

This way, as long as we have the riddles in batches of 32, we would be able to fill the GPU parallel processing pipeline and achieve speedup, 

Since I happen to be the CUDA kernels person, I might want to go and test that at some point 

## Observation after solving some riddles manually

### Structure of a datapoint

When hand-solving the riddle, I observe that my eyes repeatedly jump between panels; I guess that I am trying to find associations between panels. I can see 3 directions of associations:
    * "always for challenge panels" (e.g. "every challenge panel has a single object in it")
    * "always for (challenge and response) pair" (e.g. the response panels are always different size than challenge panels)
    * "always for response panels" (e.g. "every response panel only uses background and a single foreground color")

This suggests a topology for training a task classifier:

```
datapoint content:
* input : tuple(pair(challenge(x),challenge(y)),pair(challenge(x),response(x)), pair(response(x), response(y)) ) where x!=y, 
* output: tuple(category_of_riddle(multiHot), opsUsed(multiHot))

where x,y,= random, and x!=y
```

In other words, for the given riddle, give hints to the classifier not only from the challenge-response pair, but also from the "list of challenges" and "list of responses"

### Representation of the data

The human visual gives a logit response; that is, networks that take "mean value" and the general concepts of "higher/lower" like resnet, do well to replicate the visual cortex performance on natural-light photos.

In this challenge, we have "images" that are not like natural images. They have colours, but the colours are unordered: there is no "brighter" colour. They are more like a category. Hence, instead of integer or float value, we should think about another representation that is more suitable to express the intention of the information. 

One such representation is "one hot" -- where each colour is assigned a category. 

We could try a simplified riddle subset that only has 2 distinct colours or 3, 4 distinct colours, to validate this concept.




# Yannic Kilcher 

Q: What do you have in mind with this repo -- https://github.com/arc-community/arc ?

A: For now, an agent simply implements the solve_problem (or so) method and hints are privileged information. the goal is obviously to use no hints. When working on a problem, It's often useful to focus on particular sub-problems. while doing this, you'll want to "cheat" and just assume you know the solution to the rest of the problems. For example, if the full problems turn out to be very difficult, we may start with knowing the output board size, the number of colours used, etc. to make the problem easier. Then, over time, we progress to not rely on these hints

