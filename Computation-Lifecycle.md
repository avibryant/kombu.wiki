Using Kombu happens in three distinct stages: model building, optimization, and evaluation.

## Model Building

Model building involves creating `Num` instances that describe the particular optimization or sampling problem you're interested in. That is, you will use mathematical operations like `mul` and `pow` to combine `Param` objects, constants, and other `Num` objects that have been derived from these, to get some `Num` that represents the loss function of interest (or, in a bayesian setting, the log-probability).

There's no particular restriction on how you build these up (directly from code, interactively from user input, by loading a data file, by compiling some other language or graph representation, etc, etc). *However*, crucially, at this stage you can never inspect the numerical value of a `Num` object, because that depends on the as-yet-unknown values of the `Param` objects in its compute graph.

## Optimization

The goal of the optimization step is to discover the vector of parameter values that minimizes the loss (or, in a bayesian setting, a list of parameter vectors sampled by their probability).

In this stage, the compute graph is considered fixed, with known inputs (candidate parameter values) and outputs (the loss function and its gradient components for each parameter value). The goal is to repeatedly and very quickly compute those output values, and only those output values, while varying the input values.

## Evaluation

The evaluation stage involves producing numerical values for the `Num` objects created during model building, given the parameter vector(s) produced during optimization. In this stage, the parameter values are considered fixed, but the compute graph could be extended (eg creating a new `Num` that depends on the same `Param` objects). These numerical values would be used to produce plots, or output tables, or renderings, that can be understood by humans (as opposed to the raw parameter vectors, which generally cannot).

# Implementation notes

## Optimization

Because the compute graph is fixed, and we will be evaluating the loss function many times with different inputs, it makes sense to do some work here to compile it into an efficient execution format.

Because intermediate results can be reused many times, including between outputs (the loss, and the various gradient components), it makes sense to have some kind of store where we can cache these. Let's call that store the "optimizer cache".

For efficiency, the optimizer cache store should be something like a big memory buffer or float array. The mapping from `Num` node to optimizer cache index can be created during the compilation stage. The only things that need to be in the optimizer cache are input nodes (ie `Param`s) and intermediate nodes that are used more than once (ie they have two or more parents in the DAG whose root nodes are the outputs).

The optimizer cache should be reused between iterations of the optimization process, to avoid re-allocation. But it should never need to be reset, and we should not need to track whether a given value has been written to it, because during compilation we are producing code that deterministically writes to it (on the first use of a value) before it is ever read (on subsequent uses).

## Evaluation

During the evaluation stage, our inputs (in terms of parameter values) are known and fixed, but our outputs (which `Num` we want to evaluate) are dynamic and could be requested interactively. For that reason, the overhead of compilation for each output doesn't make sense.

Like with the optimizer, we will very likely have intermediate values that get reused. Because this code is not performance sensitive (it's not in a tight loop) we can use a more dynamic structure like a `Map` for caching those values. Let's call that the "evaluator cache".

This cache will definitely need to be initialized with the parameter values (or they need to be provided in some other way). However, in some cases it may also be useful to initialize this cache from the optimizer cache. If we can access the mapping from node to optimizer cache index produced during the compilation stage, we should be able to copy the optimizer cache values for all of those nodes into the evaluator cache.

We will still expect some cache misses during the process of evaluation - we will almost certainly be evaluating some `Num` objects that did not feature in the loss function, or may not even have been created until this stage. But, it may save us some time to have the optimizer values here.

Note that this is a one way thing: you would never use an evaluator until after the optimization stage is complete, so you would never be feeding an evaluation cache into an optimizer cache.

# Iterated computation

One pattern of use to be aware of in interactive applications is that this whole sequence might be iterated. That is:

* you build a model
* you optimize it and evaluate it
* based on those results, you tweak the model
* you optimize and evaluate the new model
* etc

In general, this doesn't really affect anything written above, because once the model has changed in any way, it won't make sense to retain any of the previous compilation or caches etc. The one thing someone might do here is feed back the parameter values from a previous model version to be used as initial values for their new model version, assuming the two models share some parameters and are similar enough for that to make sense. So the optimizer stage does need to be able to accept an initial parameter vector.

One special case of this that's worth flagging: your model might be changing only by changing the value of some constants. eg, maybe someone is interactively messing with a slider that feeds into the model, or is dragging a point to change `x,y` values that get considered in the loss function.

In that situation, a sensible optimization would be to consider those quickly-changing-constants as "parameters", so that you can compile the model once without knowing their values, and then reused that compiled function treating those constant value as inputs. The only difference would be that you would not need, or act on, gradients for those parameters. But if you already have the ability to provide initial parameter values, that's a very minor extension to the optimizer API, and wouldn't change the evaluator API at all.