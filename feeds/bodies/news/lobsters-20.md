In the field of formal semantics for natural languages,
there is a problem of so-called
[“donkey sentences”](https://en.wikipedia.org/wiki/Donkey_sentence).
Consider how you might translate this sentence into formal logic:

Intuitively, I would reach for something like:

It is tempting to write

but this is meaningless formally, because the variable ddd is not in scope in RIDES(f,d)\text{RIDES}(f, d)RIDES(f,d).
We need to pull the quantifier out so it scopes over the whole implication.
Knowing that →→→ is contravariant in its left argument,
we might also intuit that the quantifier must be changed from existential to universal:

So the problem, in short, is:
how do we assign meaning to the noun phrase “a donkey” in isolation,
if it needs to introduce a quantifier whose scope isn’t semantically limited
to the noun phrase itself?

With the disclaimer I don’t have formal training in linguistics,
and this might not be a new idea,
some of the existing approaches to this problem bear striking resemblance to how
[Rossberg, Russo, and Dreyer (2010)](https://people.mpi-sws.org/~rossberg/f-ing/)
describe the “F-ing” semantics of ML modules.

In the linguistics world, we have
[discourse representation theory](https://plato.stanford.edu/entries/discourse-representation-theory/).
Emphasis mine:

> A discourse representation structure (DRS) is a mental representation
> built up by the hearer as the discourse unfolds.
> A DRS consists of two parts: a universe of so-called “discourse referents”,
> which represent the objects under discussion,
> and a set of DRS-conditions which encode the information
> that has accumulated on these discourse referents.
>
> An indefinite like “a donkey” is treated not as a quantifier
> but simply as device for introducing a discourse referent and one or more conditions;
> on the DRT account, **indefinites have no quantifying force of their own.
> What quantifying force they seem to have is not theirs,
> but derives from the environment in which they occur.**

If we replace *discourse referents* ↦ *declared type variables* and *conditions* ↦ *declared bindings* (propositions are types!),
this is identical to the notion of a translucent abstract type in the ML modules world.
To quote [my previous post on this subject](https://pithlessly.github.io/1ml-intro#abstracted-types):

> A better mental model of an abstracted type is something like (α:κ‾.Σ)(\overline{α : κ}. Σ)(α:κ.Σ) —
> a large type expression that has a number of free variables,
> and is equipped with a description of those variables…
> but **does not prescribe an interpretation for the variables,
> allowing them to later become existentially quantified, universally quantified, or substituted with concrete types**.

We can even pick out exactly the rule in *F-ing Modules*
that would handle our original example (heavily simplified):

S1⇝α‾.Σα‾⊢S2⇝ΞS1→S2⇝∀α‾.(Σ→Ξ)S-funct
\gdef \rule#1#2#3 {
  \frac{#2}{#3} \quad \text{\htmlClass{smallcaps}{#1}}
}
\newcommand \bblue[1] { \colorbox{ccccff}{$#1$} }
\newcommand \bgreen[1] { \colorbox{ccffcc}{$#1$} }
\gdef \aa {\overline{α}}
\rule{S-funct}{
    \bblue{S_1} \leadsto \bgreen{\aa. Σ}
    \qquad \qquad
    \bgreen{\aa} ⊢ \bblue{S_2} \leadsto \bgreen{Ξ}
}{
    \bblue{S_1 → S_2} \leadsto \bgreen{∀ \aa. (Σ → Ξ)}
}
S1​→S2​​⇝∀α.(Σ→Ξ)​S1​​⇝α.Σ​α​⊢S2​​⇝Ξ​​S-funct

We can think of the rule as being applied to the sentence as follows:

farmer … owns a donkey⇝f∈Farmer,d∈Donkey. OWNS(f,d)f∈Farmer,d∈Donkey⊢farmer … rides it⇝RIDES(f,d)Any farmer who owns a donkey rides it⇝∀f∈Farmer,d∈Donkey. (OWNS(f,d)→RIDES(f,d))
\gdef \farmer { \textbf{Farmer} }
\gdef \donkey { \textbf{Donkey} }
\newcommand \bblue[1] { \colorbox{ccccff}{#1} }
\newcommand \bgreen[1] { \colorbox{ccffcc}{$#1$} }
\frac{
    \begin{align*}
    & \bblue{farmer … owns a donkey} \leadsto
    \bgreen{f ∈ \farmer, d ∈ \donkey. \space \text{OWNS}(f, d)}
    \\
    & \bgreen{f ∈ \farmer, d ∈ \donkey} ⊢ \bblue{farmer … rides it} \leadsto
    \bgreen{\text{RIDES}(f, d)}
    \end{align*}
}{
    \begin{align*}
    & \bblue{\textbf{Any} farmer \textbf{who} owns a donkey rides it}
    \\
    & \qquad \leadsto \bgreen{ ∀ f ∈ \farmer, d ∈ \donkey. \space (\text{OWNS}(f, d) → \text{RIDES}(f, d)) }
    \end{align*}
}
​Any farmer who owns a donkey rides it​⇝∀f∈Farmer,d∈Donkey. (OWNS(f,d)→RIDES(f,d))​​​farmer … owns a donkey​⇝f∈Farmer,d∈Donkey. OWNS(f,d)​f∈Farmer,d∈Donkey​⊢farmer … rides it​⇝RIDES(f,d)​​​

Okay, this is glossing over a lot of detail here, and I probably have linguists in my audience mad at me.
Natural languages are a lot more complicated than programming languages.
For example, you need machinery for keeping track of how pronouns are bound to existing discourse referents.

Nevertheless, at some level, it’s exactly the same logical transformation being made!
The premise contains what looks like an existential quantifier ∃α‾∃ \overline{α}∃α,
but it gets pulled out and turned into a universal quantifier ∀a‾∀ \overline{a}∀a
in the conclusion.

## What to make of this correspondence?

There is lots of room for cross-pollination between linguistics and PL,
and it would be cool for someone with more background in linguistics than me to explore it.
For example, the SEP article on discourse representation theory I quoted from above
also brings up model theory
as a way of understanding the semantics of discourse.
I’ve never seen this discussed in the ML modules literature,
and I would love to see how it transfers.

The linguistics and PL perspectives are both valuable when we think about mathematical natural language.
You can’t write about module systems without bringing up an abstract algebra example,
so consider this sentence:

Although “order” is not a pronoun,
there is still something referential or anaphoric about it—it is only defined
with respect to the specific group structure mentioned.
In most systems of mathematical foundations, including ZFC and type theory (as it is typically done),
the existence of this group structure is a separate hypothesis,
not an inherent part of the type of xxx.
Nonetheless, “the order of xxx” is a perfectly unambiguous concept.
We can explain this by positing that
the noun phrase “a finite group”
introduces the group as a discourse referent
which remains in scope for the consequent part of the sentence.