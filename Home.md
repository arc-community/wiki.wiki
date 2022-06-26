# Key links

<img align="right" src="ARC-logo.png">Start here: the [original paper `On the Measure of Intelligence` by Francois Chollet](https://arxiv.org/pdf/1911.01547.pdf)

Try some riddles of the ARC challenge in your browser: [The ARC Game](https://volotat.github.io/ARC-Game/)

Then, make sure to see the [glossary](#Glossary)

If so inclined, you can take a look at our [Charter and Scope](Charter-and-Scope)



# Concepts and Ideas

## Observations

* The **ARC Challenge hidden riddle set** likely requires `skills` that are not needed for the **Public riddle set**. Automated discovery of these concepts and `skills` is in fact the core idea of the entire challenge. Expect **at least** a `distribution shift`.
* For each `riddle`, for each input/output `board`, for each `skill`, the clues that are an effect of a given `skill` can be present multiple times. In other words, a given feature (or `skill`) of the `function` can generate multiple observable, coherent clues.
* The content of the `challenge board` is not random, but rather, comes from a `generating function`. The generating function only ever generates content that is compatible with the `processing function` that we are looking for. This means that we can attempt to recover the `generating function` from the input boards alone, and when that is done, this might help in finding the `processing function`. This is akin to "discovering which world are we in" -- or "which abstraction of the real world has been used here". 

## Approaches

* Build a DSL and use AlphaGo/AlphaZero like tree search
* Build a synthetic training data set generator. Include handmade examples of **all** of the "prior knowledge" fundamentals proposed by the original paper. Include procedural generation of new pattern generation programs. see the [Paper review](Review-of-concepts-for-the-DSL-to-cover.md)
* A `skill` can be considered `useful` if it is used in at least two or more riddles
    * it is even stronger if it is used in conjunction with other `useful` `skills` rather than alone


# Glossary

## General

* `DSL` = a Domain Specific Language. see [Wikipedia article](https://en.wikipedia.org/wiki/Domain-specific_language)
* `Riddle` -- a grouping of `examples`, where a few of them contain a `challenge` and a `response`, and one of them has a `challenge` with no `response`. The objective is to provide the `response`. The `processing function` that transforms the contents of the input board (`challenge`) into the contents of the output board (`response`) is common across all the `examples`. 
* `Training set` -- publicly available set of `riddles`
* `Hidden set` -- the set of riddles that is not publicly available, but a solution can be tested against it by submitting an executable code to `Kaggle`

## Anatomy of the dataset

We can distinguish the following items of interest:
* `riddle` - contains at least two challenges with answers ('training examples') and at least one challenge with no answer; the challenges and answers in the riddle share a common (generating) `function`
* `unique clue`, `repeated clue` -- an observable effect of `functions` being executed on the `challenge`; this includes the contents of the `challenge` before it is transformed into the `response`: the content of the `challenge` is not random, but rather, it conform to a structure that guides what the `processing function` is. 
* `function, generating` - the function that generates the content of the input board. Can take zero or more input parameters from a well-defined set of primitives (e.g. bool, int, e.t.c.); which can be random or ordered across the examples; generates pixels for the input board. The parameters of this function are hidden and unique to the `example`, but the function itself is common across `examples`
* `function, processing` - the generating function that transforms the contents of the `input board` to the `output board`. Takes no other input apart from the `input board` - that is, it has no 'hidden parameters'. All the `responses` are generated only from `challenges` and the `function`
* `challenge` - the content of the `challenge board`. It is a challenge in a cryptographic sense of "challenge-response".
* `response` - the content of the `response board`
* `training challenge` - one that has `response` provided
* `test challenge` - one that has no `response` provided, and the objective is to generate a `response` using a discovered `latent` skill
* `board`, `challenge board` and `response board` - a container for pixels; each board in the challenge can be of a different size. The content of the challenge board may rule over the size of the response board; if the size of the response board is given, that may rule over the content of the response board. 
* `skill` - the latent set of rules that can be used as a part of the `function`.`skills` are by definition, difficult to discover; it is known that the **ARC Challenge hidden riddle set** requires discovering of `skills` that are not needed to solve the **public riddle set**.
* `op`, `ops` - primitive operation; `skills` are composed out of many ops and are parametric; `functions` are composed of both `skills` and basic `ops`
* `colour` - the value of the `pixel` in the `board` -- can be encoded as an enumeration. 
* `pixel` - element of the board, can take one of the legal colours.

