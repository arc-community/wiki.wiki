See also: Yannic's wiki page: https://github.com/arc-community/arc/wiki/Concepts


# Basic priors

The original ARC paper proposes to hard-code the following "basic priors", represented by `innate skills` into the AI system:

* Reflexes
    * All of the basic assembly functions; registers, memories; stack; tables as per `WASM` specification
        * if we are to use the `icecuber` unifying "image" type, then the mem access instructions are like the "multiple memories" concept of `WASM` -- see [multi-memory](https://github.com/WebAssembly/multi-memory/blob/main/proposals/multi-memory/Overview.md)
* Assumption that information in the universe follows a modular and/or hierarchical structure
    * trees of structs, abstract objects with a body, or objects with a "hidden body"
* Assumptions regarding causality
    * note that in human reasoning, reverse-time reasoning is often used to a good effect
    * some classes of objects obey the arrow of time, some are timeless
* Spatio-temporal continuity
    * Persistence of objects - objects do not suddenly cease to exist and do not suddenly materialize
    * Contact: objects do not act at a distance, and cannot interpenetrate. Note, however, that in a 2D projection of a latent 3D world it might appear as if objects do interpenetrate even if they do not in the latent higher-dimensional world.
    * Counting of objects
* Separating objects from the background
* Objects move as continuous, connected, bounded wholes
* Object has a boundary between itself and the background, or another object
* Background is an object
* Objects can be similar or distinct; they can belong to a class
* Objects of a certain class possess certain properties and methods derived from that class
* Orientation (up, down, left right) and navigation (find path) in 2D in 3D
* Goal-directedness -- expectation that the environment includes agents (objects) that behave according to inner goals
* Natural numbers
* Theory of mind -- other agents may act similar to oneself
* Agent = object that has an internal OODA loop (observe, orient, decide, act)
* Non-agent = object that is only acted upon by the environment or other agents - can still hold state but has internal OODA loop (or an inactive one)
* Environment is an agent that is always present
* Agents may act contingently and reciprocally.
    * contingently = they prepare for something that may or may not happen
    * reciprocally = ??
* Natural numbers, and operations -- addition/subtraction, comparison, sorting, maybe multiplication. Even, odd, prime
* Elementary geometry and topology
    * notion of distance
    * notion of orientation - "where is the top" of an object, and which direction does it point
    * relation of in/out, close, far, partial-overlap, boundary 
    * notion of larger, smaller, 
* Object can produce or consume other objects
* symmetry, rotation, translation

## Effects that are known to throw off classic ML algorithms

* Distributional shift

![image](https://user-images.githubusercontent.com/1606347/175783942-9f42e4ee-d7ab-4fbe-ae1b-e872085d46bc.png)
In the training examples, there is 1 target for left-right transformation (magnify x2) and 2 targets for the top-down transformation (basic fill), but in the test panel, there are multiple targets. 

## Other notable concepts from the paper

### Measurement of intelligence

`Intelligence is a skill-acquisition efficiency`
where 'skill' = a program (set of instructions) that solves a particular task
`efficiency`  = resource efficiency - both in energy (compute) and amount of data presented in the riddle

### Overfitting, over specialisation

`Unlimited priors produce systems with no generalisation power` -- meaning, they overfit


# Motivation

I am planning to make a series of new, parametric riddles, for the "solver" to solve. These are to be generated using a DSL (domain-specific language) that will also be available for the solver to use. 

Contrary to what the original paper claims, human intelligence is not a "small data" problem. 

The reason why many of these riddles are solvable to humans is that humans did see a lot of examples for each of the concepts of gravity, object persistence, inertia, reflection, symmetry&rotation, completing the pattern, et cetera, ad nauseam. Some of these concepts are so useful for survival that they got baked into our DNA. Others, we can learn by getting help from our parents, which got help from their parents e.t.c. 

In fact, in human intelligence, it is fairly rare that any single human discovers a new, widely useful concept. 

Case in point: All of the "Atari Games" worlds are simplified versions of the real world. For solution, humans draw on skills that are applicable in the outer world. 

When it comes to the ARC riddles in "challenge mode" (under constrained compute resources), it's more about classifying which of these already-well-trained concepts apply in the specific scenario, rather than discovering them anew.

When it comes to discovering new concepts from scratch, one does that by having "big data" and unlimited compute for each concept. Once a concept is trained up, the system can use it to solve more riddles.

Ideally, we want to do both "challenge mode" and "general concept discovery" -- hence, a logical starting point is to have a data generator.

