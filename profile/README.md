# Ambyte

***Use only as declared.***

**A programming language for lawful computation.**

What may a program observe? What may it change? How much work may it perform? How can it fail?

Ambyte brings these questions into the language itself, making authority, bounds, effects, and failures explicit parts of the computational contract. Computation should be able to justify its consequences.

## Computation should be accountable

A successful execution should tell us more than its return value. Ambyte is designed so that operators and reviewers can inspect what a computation depended upon, what authority it exercised, what resources it consumed, and what consequences it produced.

| Principle | Philosophy |
| --- | --- |
| **Explicit authority** | Nothing you didn't bring. |
| **Bounded computation** | Know the limits before execution. |
| **Determinism** | Same computation. Same observation. |
| **Typed effects** | No hidden consequences. |
| **Typed failures** | Failure is information. |
| **Canonical identity** | Meaning deserves a stable identity. |
| **Lawful settlement** | Computation proposes. The runtime decides. |

Together, these principles establish a foundation for computation whose authority, dependencies, cost, and consequences can be independently verified.

## A taste of Ambyte

Even a minimal Ambyte program declares its types, bounds, dependencies, operational profile, computational budget, and preconditions up front.

```graphql
package examples.hello@1;

use lawpack hello.optics@1 digest "sha256:..." as hello;

type HelloInput = {
  name: String<max=256>,
};

type HelloReading = {
  message: String<max=512>,
};

intent sayHello(input: HelloInput)
  returns HelloReading
  profile hello.readOnly
  basis none
  budget <= hello.tinyBudget
  where input.name != ""
{
  let message = "hello, " + input.name;
  return { message };
}
```

Nothing in that greeting is left to ambient authority. [Explore the complete example →](https://github.com/ambyte-lang/ambyte/blob/main/fixtures/lang/bounds/bounded-hello.amblicit)

## The four dimensions of computation

The vision for Ambyte is a language in which computation has four explicit dimensions, turning implicit runtime assumptions into inspectable boundaries.

### Authority

> *Nothing you didn't bring.*

What am I allowed to do?

### State

> *Everything has a place.*

Where does everything belong?

### History

> *Ask the past. Get a receipt.*

What was true, and when?

### Possibility

> *Try tomorrow. Change nothing.*

What would happen if?

Today, Ambyte includes a working compiler, bounded types, typed failures, digest-locked lawpacks, canonical intermediate representations, target lowering, and independent reference models. Historical observations, counterfactual computation, and broader runtime conformance remain active areas of development.

## Built for humans and machines

Ambyte is not exclusively a language for autonomous agents. It is a language for accountable computation, regardless of who authors it.

As software becomes increasingly autonomous, the distinction between what a program *can* do and what it is *allowed* to do becomes essential. Making that distinction explicit, inspectable, and enforceable serves human reviewers and machine tooling alike.

## Explore

Ambyte sits within a broader ecosystem of specifications, execution targets, and coordination protocols.

| Resource | Role |
| --- | --- |
| [Ambyte](https://github.com/ambyte-lang/ambyte) | The language, compiler, specifications, and reference models. |
| [Language specification](https://github.com/ambyte-lang/ambyte/blob/main/docs/SPEC_edict-language-v1.md) | The semantics and invariants behind the language. |
| [Roadmap](https://github.com/ambyte-lang/ambyte/blob/main/ROADMAP.md) | Where we are and where we're going. |
| [Echo](https://github.com/flyingrobots/echo) | A deterministic execution engine and an Ambyte target. |
| [Continuum](https://github.com/flyingrobots/continuum) | The broader protocol for lawful computation. |

## Come build with us

Ambyte is experimental, open-source, and under active development.

Explore the intersection of programming languages, formal methods, deterministic computation, and distributed systems. If any of those things excite you, we'd love to hear from you.

Bring your questions. Bring your ideas. Challenge our assumptions. You don't need a research background to participate.

Curiosity is enough.

[Contribute](https://github.com/ambyte-lang/ambyte/blob/main/CONTRIBUTING.md) · [Open an issue](https://github.com/ambyte-lang/ambyte/issues)

---

**Declare your intent. Bound your computation. Justify your effects.**

*Apache 2.0 · Part of the [Continuum](https://github.com/flyingrobots/continuum) project.*
