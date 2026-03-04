# Introduction

## Intelligence and Computation

Intelligence may be defined as the ability to solve problems.

Problems come in many forms. Some are numerical optimization problems. Some require pattern recognition. Others are logical, structural, or relational. No single computational strategy is optimal for all classes of problems.

A theoretical approach to problem solving is to generate all possible solutions and select the best. In practice, this is infeasible. Modern systems such as neural networks approximate solutions through search in high-dimensional spaces—for example, using gradient descent to converge toward an attractor.

Symbolic Notation (SN) does not attempt to replace such systems.

Instead, SN addresses a different class of problems: those that can be solved by symbolic calculation, relational constraint, or inverse reasoning—without reliance on large-scale heuristic search.

Because these problems can be resolved through structured symbolic computation, they do not require massive computational resources. They can be expressed declaratively and solved by narrowing possibilities until only consistent solutions remain.
SN is designed as a language to support this form of symbolic intelligence.

---

## Structual Symmetry

Neural networks solve problems by learning models from data. Their strength lies in adaptive approximation and pattern recognition.

SN does not internally implement statistical learning. Instead, it is designed as a symbolic substrate for representing and manipulating structured knowledge. Learning algorithms and other strategies may be expressed within SN or integrated alongside it, but they are not its defining mechanism.

The central design goal of SN is structural symmetry: programs are represented in the same form whether treated as data or executed as definitions. This enables meta-programming in which rules, expressions, and transformations can be inspected, modified, and reasoned about using the same symbolic framework.

Meta tags provide controlled quotation, distinguishing between structure being executed and structure being manipulated. Because execution and representation share the same form, symbolic reasoning can operate directly on program definitions without translation into a separate meta-language.

SN is therefore intended to serve as a structural core for symbolic intelligence: a system for representing relations, constraints, and transformations in a uniform, introspectable form.

The following sections describe the computational model that supports this symmetry and relational execution.

The description of SN is devided into these parts.

1. Overview
2. Core Concepts
3. Types
4. Expressions

---

# Core Concepts

**Symbolic Notation (SN)** is a logic-based programming system in which a program is both:

* A **model of logic**
* An **executable implementation**

Unlike traditional imperative languages, SN describes **relations, conditions, and possible worlds**, and executes them symbolically.

> A program is a declarative model of truth — execution is a traversal of consistent possibilities.

SN unifies:

* Declarative logic
* Functional execution
* Symbolic reasoning
* Controlled imperative state

Execution is world-aware and condition-driven rather than step-sequence driven.

The following sections define the foundational concepts on which SN is built.

---

## Relations

SN programs define **relations**, not procedures.

* Functions are relational.
* Equality is symmetric and supports unification.
* Evaluation may produce multiple consistent results.

SN programs define relations, not procedures.

* Functions are relational rather than directional. 
* Equality is symmetric and supports unification.
* Expressions may be evaluated with partial information.
* Evaluation may yield multiple internally consistent results.

Relations in SN are not limited to forward computation. They may be used to compute outputs from inputs, infer inputs from outputs, or constrain both simultaneously.

→ See: [Relations](https://hackmd.io/@peterdriscoll/HJOD6l5PWg)

---

## Conditional Value Sets (CVS)

A **Conditional Value Set (CVS)** represents multiple values, each under a specific condition (world).

Structure:

```
{ value₁ @ condition₁,
  value₂ @ condition₂,
  ... }
```

A Conditional Value Set (CVS) represents multiple possible values, each associated with a specific condition (or “world”).

Structure:

{ value₁ @ condition₁,
  value₂ @ condition₂,
  ... }

Each entry represents a value that is valid when its associated condition holds.

Properties:

* Each world is defined by a conjunction of constraints.
* Each entry represents a separate, mutually exclusive, and internally consistent possibility.
* Cardinality is minimized whenever possible to avoid unnecessary branching.

CVS is central to SN’s handling of ambiguity, relational branching, and constraint narrowing.
Properties:

→ See: [Conditional Value Sets](https://hackmd.io/@peterdriscoll/H108BE2vZe)

---

## Worlds and World Sets

A **world** represents a conjunction of logical constraints — a single internally consistent interpretation of the program.

A **world set** represents alternative consistent interpretations.

When ambiguity arises, SN evaluates expressions relative to each world. Values are associated with the worlds in which they are valid, ensuring that constraints remain consistent within each alternative.

World consistency is maintained automatically, allowing Conditional Value Sets to behave as structured collections of alternative values without exposing the underlying bookkeeping.

→ See: [Worlds and World Sets](https://hackmd.io/@peterdriscoll/H1O4wr2O-x)

---

## Deductive Rules

SN is a logic system. Deductive rules implement logical deduction and narrowing in SN

[Deductive Rules](/Ry2l2EGLSGCGxkoCJ6NS5Q)

---

## Assert and PartialAssert

### Assert

* Asserts that a statement is true.
* Full logical propagation
* Handles multi-valued branching
* May create new worlds

### PartialAssert

* Simpler
* Does not handle multi-valued branching
* Often used for definitions

→ See: [[Assert and PartialAssert]]

---

## Evaluate and PartialEvaluate

### Evaluate

* Computes values immediately
* No delayed processing
* Returns concrete values to the host language

### PartialEvaluate

* Performs symbolic simplification
* May defer computation

→ See: [[Evaluate and Execution Model]]

---

## Logical Structure: And / Or / If–Then

Logical structure in SN is explicit.

* **And** forms conjunctive world constraints.
* **Or** produces branching CVS entries.
* **If–Then** is implemented relationally.

Branching is world-aware and controlled.

→ See: [[Logical Structure in SN]]

---

## CVS of Functions

Functions in SN may return:

* Single values
* Conditional Value Sets

This enables context-sensitive and polymorphic behavior.

→ See: [[Functions and CVS]]

---

## Sets and Polymorphism

SN supports:

* Set membership (`x in S`)
* Structural `IsA` relationships
* `Virtual()` and `Derived()` definitions
* `Fix()` to close open definitions

Set-based modeling replaces traditional class hierarchies with relational structure.

→ See: [[Sets and Polymorphism]]

---

## String Division Using References

Strings are implemented using substring references into parent strings.

Example:

```
a + b == "ratdog"
```

No substring copying is required.

This enables symbolic parsing and decomposition.

→ See: [[String References and Symbolic Parsing]]

---

## Metaprogramming (Meta / Unmeta)

SN supports symmetric metaprogramming:

* `Meta(expr)`
* `Unmeta(expr)`

Meta-expressions allow structural manipulation of expressions.

→ See: [[Metaprogramming in SN]]

---

## Embedded Language Implementation

SN is currently implemented as an embedded DSL inside C++.

* Built via operator overloading
* Expressions constructed directly in host code
* No standalone parser (yet)

→ See: [[Embedded Implementation Architecture]]

---

## Application Operator Overloading (AOO)

Application Operator Overloading allows controlled imperative-style state transfer expressed as logic.

Imperative behavior is modeled explicitly rather than implicitly.

→ See: [[Imperative State Transfer using AOO]]

---

Schemas

A Schema in SN is a structured grouping of related relational definitions.

It does not represent a mathematical domain or value space.
Instead, it provides a coherent conceptual structure that organizes predicates within a shared logical theme.

For example, a CharacterSet schema groups character-class relations:

Digit(x)

AlphaLower(x)

AlphaUpper(x)

Alpha(x)

AlphaNumeric(x)

White(x)

Usage pattern:

CharacterSet characterSet;

characterSet.Digit(String("5")).Assert().Do();
(!characterSet.Digit(String("&"))).Assert().Do();

Key properties:

A Schema organizes related predicates.

It provides logical structure and scoping.

It improves modularity and readability.

It is not itself a set or value space.

Conceptually, a Schema is a logical structure describing a family of relations.

→ See: [[Schemas in SN]]

---

## SN Debugger

SN includes a web-based debugger with:

* Step-by-step execution
* World inspection
* Transaction rollback
* Conditional tracing

→ See: [[SN Debugger]]

---
## Delayed Processing

Delayed processing in SN is distinct from laziness.

Delayed processing specifically refers to deferring a unification request when its expected cardinality exceeds a defined limit.

Instead of immediately expanding the Conditional Value Set (CVS), SN may:

Detect that cardinality would exceed a threshold

Save the unification request

Retry it later when additional constraints reduce ambiguity

This is a cardinality control mechanism, not a symbolic preservation mechanism.

Its goals are:

Prevent uncontrolled world explosion

Preserve tractability

Allow narrowing to occur before expansion

→ See: [Delayed Processing and Cardinality Control](https://hackmd.io/@peterdriscoll/Hyjj6E3O-g)

---

## Lazy Evaluation in a Relational Model

Lazy evaluation in SN means keeping expressions in symbolic form until their value is required.

This is similar to lazy evaluation in functional languages, but adapted to a relational, world-aware setting.

For example:

If the condition of an If–Then–Else is false in a given world, the unused branch need not be evaluated in that world.

Expressions are not reduced until their values influence the resulting CVS.

Lazy evaluation differs from delayed processing:

Laziness preserves symbolic structure until necessary.

→ See: [Lazy Evaluation]

---

## Delayed Processing

Delayed processing postpones high-cardinality unification.

Lazy evaluation can be contrasted with eager evaluation, where all function parameters are evaluated before the function executes.

Because SN is relational, laziness is world-sensitive:

A subexpression may be required in one world but not another.

Evaluation proceeds only where logically necessary.

This reduces unnecessary computation without altering logical structure.

> In SN, a CVS is the canonical representation of branching outcomes, and the cardinality of that CVS—predicted per function via FunctionDef::CardinalityOfCall overrides—is used as a proxy for expected computation cost, guiding delayed processing.

→ See: [Delayed Processing]

---

## SN Parser (Planned)

Future direction:

* Self-hosting parser written in SN
* Symbolic parsing using string references

→ See: [[SN Parser Roadmap]]

---

## Architectural Summary

SN is a structured logic execution system built around:

* Conditional Value Sets
* World-based reasoning
* Relational execution
* Explicit branching control
* Structured imperative modeling

It is not purely imperative.
It is not purely functional.
It is not Prolog.

It is a unified symbolic execution framework.

---

# Types

# Expressions

