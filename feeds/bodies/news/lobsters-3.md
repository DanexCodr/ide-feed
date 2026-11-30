I was implementing Algorithm D, the well-known long division algorithm from Knuth's *"The Art of Computer Programming"*, and I stumbled upon an issue that I couldn't let go. The correctness of the algorithm relied on Theorem B, and its proof bugged me. It felt unnatural, it took a very convoluted path to proving a simple statement, and it isolated a special case which was not a corner case and that seemed unrelated to the problem at hand. There was something odd about it, so I tried to prove the theorem myself, and I failed. However, the failure handed me a counterexample to Algorithm D that had passed as correct for decades, and with it a theorem on the correctness of the algorithm carrying my name.

![Theorem B (N. Kaluđerović, 2026), added to the TAOCP errata](https://bear-images.sfo2.cdn.digitaloceanspaces.com/kolja/theorem_b.webp)

In this post I'll give some background, then cover long division from scratch for those who want it, share my thoughts on how the bug came to be and how it stayed hidden so long, and finish with a preview of more modern ways to implement long division. In the process of writing this blog I also found a *"bug"* in this algorithm's implementation in llvm, and I will expand on that too. If you're only interested in the bug you can jump directly to [The bug](https://kolja.rs/algorithm-d/#the-bug).

**Contents**

## How I got here

Preparing for an interview, I decided to do a small project: build a little library for arithmetic over prime fields. This meant fixed-size multiprecision integers, arithmetic operations, some field operations, constant-time, constant memory access, all in all a starting point for modern cryptographic protocols.

As I worked on implementing it, the process turned into a game with one rule: avoid division at all costs. You can get almost all the way there, and to the best of my knowledge cryptographic libraries never execute the division instruction at runtime. Whenever a divide is needed, it is generally substituted by a multiplication followed by a bit of shuffling.<sup>[1](https://kolja.rs/algorithm-d/#fn-1)</sup>

Why do we go so far out of our way to avoid division? Well, multiplication is very simple, in fact it can be thought of as an axiom of the natural numbers. Division is far more complicated. Firstly, it's not everywhere defined: we can't divide by zero. But we can't divide 5 by 2 either! What we actually have is *"division with remainder"*, a more complicated operation which returns two answers: the quotient *and the remainder*, the smallest non-negative difference between the dividend and a multiple of the divisor. The issue hides in what *"smallest"* exactly means, why we choose this particular definition, and why the notion of *size* enters the picture at all. One may choose differently, say zero-centred remainders. But we could go further and choose a [different size function](https://en.wikipedia.org/wiki/P-adic_valuation), which gives rise to a different division algorithm altogether.<sup>[2](https://kolja.rs/algorithm-d/#fn-2)</sup>

With all that in mind it's no wonder that the theoretical complication transfers into practice. A multiply instruction costs a cycle or two on modern machines and fully pipelines, while a divide can cost up to twenty cycles and usually doesn't pipeline.

Eventually the only gap left in the multiprecision implementation was the multiprecision division algorithm. So I did the obvious thing and sat down to implement long division, and for reference I used Donald Knuth's *"The Art of Computer Programming"* Vol. II, Third Edition, Algorithm 4.3.1D.

Let's look at how long division actually works.

## Long division from scratch

### Multiprecision integers in hardware

The main building blocks of multiprecision arithmetic algorithms are the four primitive instructions that operate over single/double limbs:

The first three are unremarkable, but the division stands as the odd one out. While multiplying two single-limb multiplicands always returns a two-limb product, the quotient of a two-limb dividend over a one-limb divisor does not always fit in a single limb, so we use a two-limb quotient. In addition to that, the remainder shows up as a necessary byproduct. And in division by zero we assume *undefined behaviour*, i.e. that q and r may take any value, although some architectures treat this case differently as we will see later.

### Reducing long division to medium division

If that is not already the case, appending a further zero to u will guarantee it. This assumption pins down the size of the quotient to m+1 limbs:

In this exposition we will use three different division algorithms, at three levels. The one we want is the n+m+1 by n limb, or the *"long"* **n+m+1/n** division. The one we have is the *"short"* **2/1** division instruction. To bridge them we use the *"medium"* **n+1/n** division.

A natural way to compute the limbs of q is by going from the top down.<sup>[3](https://kolja.rs/algorithm-d/#fn-3)</sup> The top limb is<sup>[4](https://kolja.rs/algorithm-d/#fn-4)</sup>

So an **n+m+1/n** *long* division costs m+1 *medium* **n+1/n** divisions, one per quotient limb.

### Reducing medium division to small division

The previous section left us with the medium division:

A natural step is to approximate the **n+1/n** division by means of a **2/1** division of the top limbs, which can be computed with the `div` instruction. Re-write the parameters as

How good of a guess is q^? Can it overshoot badly? Can it undershoot? Both theorems below lean on the following simple fact about floors: for d=⌊m/n⌋ we have dn≤m≤(d+1)n−1.

#### Normalisation

Notice that the remainder scales too. If rf=ufmodvf, then rf=r·f, so once the whole long division finishes with quotient q and remainder rf, the true remainder is r=rf/f. This may be computed via an *exact* division by a single limb. This adds another level of recursion: another, albeit small, long division. But with n=1 the approximate quotients q^ are in fact exact (and with f a power of two division is just a shift, so this step is trivial). Note that normalisation happens once, up front, for the whole long division (not once per medium step).

So how does this help the **n+1/n** division? The procedure: compute q^, then test the guess by forming u−q^v, which by the two theorems lies in [−3v,v). Concretely, we compute one `2 x n` multiprecision multiplication and one multiprecision subtraction. If the subtraction underflows, we add v back and decrement q^ by one. We repeat the correction at most three times, until the result is non-negative. At that point q^=q and what remains of u is the remainder.

## The bug

In Algorithm D, step D3, Knuth proposes a method for improving the trial quotient before the fix stage.
While we cannot expect to obtain the exact value q^=q without reading the whole u and v, we can tighten the gap by reading an additional limb of both the dividend and the divisor. The benefits of Knuth's steps are twofold:

- Firstly, q^ is tightened to a bound of q^≤q+1. This means that the number of correction steps in Correction in Algorithm 2 will be at most 1, down from at most 3.
- Secondly, Knuth argues that the trial quotient q^ fits in a single limb at the end of step D3, i.e. that the subsequent multiplication q^·v is a multiplication by a single-limb number. This creates an additional performance improvement since we perform a 1×n multiplication instead of a 2×n one.

These improvements are expressed in steps D3 (`Trial`) and D4 (`Fix`) of Knuth's Algorithm D.

*TAOCP Vol. 2, §4.3.1, Algorithm D, steps D3-D4 (pp. 272–273).* Indices renamed to correspond to **n+1/n** division.

> **D3.** [Calculate q̂.] Set q̂ ← ⌊(uₙb + uₙ₋₁)/vₙ₋₁⌋ and let r̂ be the remainder, (uₙb + uₙ₋₁) mod vₙ₋₁. Now test if q̂ ≥ b or q̂·vₙ₋₂ > b·r̂ + uₙ₋₂; if so, decrease q̂ by 1, increase r̂ by vₙ₋₁, and repeat this test if r̂ < b. (The test on vₙ₋₂ determines at high speed most of the cases in which the trial value q̂ is one too large, and it eliminates all cases where q̂ is two too large; see exercises 19, 20, 21.)

> **D4.** [Multiply and subtract.] Replace (uₙ, uₙ₋₁, ..., u₀)<sub>b</sub> by (uₙ, uₙ₋₁, ..., u₀)<sub>b</sub> − q̂·(0, vₙ₋₁, ..., v₁, v₀)<sub>b</sub>. This computation (analogous to steps M3, M4, and M5 of Algorithm M) consists of a simple multiplication by a one-place number, combined with a subtraction. The digits (uₙ, uₙ₋₁, ..., u₀) should be kept positive; if the result of this step is actually negative, (uₙ, uₙ₋₁, ..., u₀)<sub>b</sub> should be left as the true value plus bⁿ⁺¹, namely as the b's complement of the true value, and a "borrow" to the left should be remembered.

An example of Knuth's trial quotient approximation can be seen below.

An attentive reader will notice an issue in Algorithm 3. In Theorem B we had the bound q^≤q+3, but step D3 does at most 2 corrections after which it expects q^ to fit in one limb. The worst case, q=b−1 and q^=q+3=b+2, would violate the second property since the two corrections in D3 will not be enough to cram q^ in a single limb. Does this case actually happen, or is our bound in Theorem B not tight?

Indeed a case in which Algorithm D returns a wrong answer exists, and the exact setting is rather *odd*. The following is the smallest example of Algorithm D failing:

The animation below shows the erroneous division:

### How did it stay hidden for decades

If you continue reading chapter 4.3.1 of TAOCP you will find, surprisingly, that Program D, Knuth's implementation of Algorithm D written in MIX<sup>[7](https://kolja.rs/algorithm-d/#fn-7)</sup> assembly, does not exhibit this error. The program is indeed correct, the algorithm is wrong, and behind this difference lies the exact reason for the bug.

A meticulous reader would have noticed that the definition of the division instruction that I introduced is not the only one that exists. There are in fact (≥)two ways to implement a division instruction, divided along the question of what happens when the quotient does not fit in a single limb:

The former returns the full two-limb quotient and leaves division by zero undefined.<sup>[8](https://kolja.rs/algorithm-d/#fn-8)</sup> It is a simplification of division on ARM, and of what `__udivti3` computes for 128-bit integers.<sup>[9](https://kolja.rs/algorithm-d/#fn-9)</sup>

The latter returns a single-limb quotient and raises a flag in case of quotient overflow or division by zero. It is a simplification of division on x86.<sup>[10](https://kolja.rs/algorithm-d/#fn-10)</sup> This is the division instruction used in Knuth's MIX machine.

The two approaches produce two different trial quotients:

In the *first* and *second editions* of TAOCP Vol. II, Algorithm D used the saturated quotient q^x86. This matched MIX's own `div` instruction. For *that* quantity the book's theorems are true:

*TAOCP Vol. 2, **Second Edition**, §4.3.1, Theorems A and B (pp. 256–257).* Theorems tidied for exposition:

Step D3 was worded as follows:<sup>[11](https://kolja.rs/algorithm-d/#fn-11)</sup>

> **D3.** [Calculate q̂.] If uₙ = vₙ₋₁, set q̂ ← b-1; otherwise set q̂ ← ⌊(uₙb + uₙ₋₁)/vₙ₋₁⌋. Now test if q̂·vₙ₋₂ > (uₙb + uₙ₋₁ − q̂·vₙ₋₁)·b + uₙ₋₂; if so, decrease q̂ by 1 and repeat this test. (The latter test determines at high speed most of the cases in which the trial value q̂ is one too large, and it eliminates all cases where q̂ is two too large; see exercises 19, 20, 21.)

As written, both theorems, as well as Algorithm D, were correct.

In the '90s Knuth introduced a more modern abstract machine, the MMIX,<sup>[12](https://kolja.rs/algorithm-d/#fn-12)</sup> to replace the outdated MIX. With this introduction came an overhaul of the original TAOCP books. Among other things, there was a change in notation, indices were re-written to little-endian 0-indexed, and algorithms were adjusted for MMIX where needed (though printed programs in the first three volumes are still written in MIX).

The main change to Algorithm D was introduced on 1995-Sep-28, as can be seen in [Knuth's errata](https://www-cs-faculty.stanford.edu/~knuth/taocp.html) of the second edition.

![step_d3_errata](https://bear-images.sfo2.cdn.digitaloceanspaces.com/kolja/1995_errata.webp)

### Can it be exploited

Not really, unless you are using Setun.<sup>[13](https://kolja.rs/algorithm-d/#fn-13)</sup> Since the error requires an odd base, it cannot occur on modern machines, which use b=264, or in any case a very even b. Even MIX's generic b gave way to MMIX's fixed b=264. So while the correction was needed for a full proof of the algorithm, it still performed correctly in practice.

Where might odd limbs arise at all? I am not aware of any systems that store integers in limbs of odd size.

One use case that crossed my mind is the [*p*-adic numbers](https://en.wikipedia.org/wiki/P-adic_number) for odd p.
A non-zero p-adic x is usually represented as a pair x=upe where e∈ℕ is the p-adic valuation of x and u∈ℤp× a unit. The valuation can then be represented as a regular integer, and the unit as an infinite-digit number, truncated to whatever precision we are interested in.
Another way to see ℤp is as *"infinite-precision"* numbers (x0,x1,…) with 0≤xi<p, which correspond to the p-adic numbers x=∑i=0∞xipi.<sup>[14](https://kolja.rs/algorithm-d/#fn-14)</sup> In this representation e is simply the index of the lowest non-zero xi, and u the number "shifted" by pe.
Basic arithmetic operations work the same as over (infinite) integers, with the corresponding instructions `add`,`sub`,`mul` using p in place of b.<sup>[15](https://kolja.rs/algorithm-d/#fn-15)</sup> On a finite machine these infinite integers would be truncated to a finite precision, bringing us to finite sequences and exactly odd-base multiprecision arithmetic. Division, however, would not generalise the same way, and the reason is that division with remainder rounds with respect to the Archimedean norm. The natural norm on the p-adics, however, is the p-adic valuation. Division with remainder with respect to that one is computed by [Hensel lifting](https://en.wikipedia.org/wiki/Hensel%27s_lemma), and I don't know a use-case where division with remainder, and thus the corresponding `div` and long division algorithm, would be used.

Another candidate is radix conversion.
Suppose we want to convert a number x=(xn,xn−1,…,x0)3 from base 3 into hexadecimal (yk,yk−1,…,y0)16.
The standard method is to divide x repeatedly by 16 with the arithmetic performed in base 3, and read the hex digits off the remainders. In fact the division when converting 45=0x2d=(1,2,0,0)3 from ternary to hexadecimal is (1200)3/(121)3, precisely the smallest counterexample in which the bug in Algorithm D occurs. However a much simpler way to do the same thing would be to convert the number directly into binary/hex/base 264 e.g. via Horner's method, and then just read off the nibbles.

If you are aware of an actually practical use-case for long division for odd-limb integers please do let me know!

### The llvm "bug"

While searching for implementations of Knuth's Algorithm D, it was difficult to find one where the bug could realistically occur even under the assumption that the machine words were odd. The reason is that most of the implementations used a while loop for Step D3, and the while loop would correct the trial quotient a third time thus mitigating the bug. You can find a long list of implementations of Algorithm D, meticulously analysed, on [Stefan Kanthak's blog](https://skanthak.hier-im-netz.de/division.html), with various bugs and issues highlighted and commented. Every single one of them uses a while loop. They all implement this part of step D3

> *"Now test if q̂ ≥ b or q̂·vₙ₋₂ > b·r̂ + uₙ₋₂; if so, decrease q̂ by 1, increase r̂ by vₙ₋₁, and repeat this test if r̂ < b."*

as follows:

Personally, that reading never occurred to me. I read the sentence, without a single doubt in my mind, as *"do this test **one more time** if* r^<b*"*:

Two things point this way. First, the text does not say *"repeat this test **while*** r^<b*"*. Second, the sentence is immediately followed by

> *"(The test on vₙ₋₂ determines at high speed most of the cases in which the trial value q̂ is one too large, and it eliminates all cases where q̂ is two too large; see exercises 19, 20, 21.)"*

which implies that the test and the correction run at most twice (which is also expected from the original Theorem B). From my perspective the loop implementation is wrong, or at the very least not aligned with the text. The blog above even rephrases Knuth's sentence as *"repeat this test **while** r̂ is less than b"*, deviating from the original text.

In the end I did find an implementation with two if statements, and to my surprise I found another *"bug"*. The implementation is in llvm's arbitrary-precision integer library, [APInt.cpp](https://github.com/llvm/llvm-project/blob/5bf59e2c4b54a85e4e7f0e188b99061beb2708f6/llvm/lib/Support/APInt.cpp#L1312-L1474). It is the best documented and most readable implementation of Algorithm D that I encountered, fully commented with all steps from the book. It is written in C++ for 64-bit machines, uses 32-bit words and 64-bit double-words, and the division instruction is a plain `uint64_t / uint32_t` division (which promotes to a 64/64 division).

```
    // D3. [Calculate q'.].
    //     Set qp = (u[j+n]*b + u[j+n-1]) / v[n-1]. (qp=qprime=q')
    //     Set rp = (u[j+n]*b + u[j+n-1]) % v[n-1]. (rp=rprime=r')
    // Now test if qp == b or qp*v[n-2] > b*rp + u[j+n-2]; if so, decrease
    // qp by 1, increase rp by v[n-1], and repeat this test if rp < b. The test
    // on v[n-2] determines at high speed most of the cases in which the trial
    // value qp is one too large, and it eliminates all cases where qp is two
    // too large.
    uint64_t dividend = Make_64(u[j+n], u[j+n-1]);
    DEBUG_KNUTH(dbgs() << "KnuthDiv: dividend == " << dividend << '\n');
    uint64_t qp = dividend / v[n-1];
    uint64_t rp = dividend % v[n-1];
    if (qp == b || qp*v[n-2] > b*rp + u[j+n-2]) {
      qp--;
      rp += v[n-1];
      if (rp < b && (qp == b || qp*v[n-2] > b*rp + u[j+n-2]))
        qp--;
    }
    DEBUG_KNUTH(dbgs() << "KnuthDiv: qp == " << qp << ", rp == " << rp << '\n');
```

On closer inspection we see that step D3 checks `qp == b`, that is, q^=b, while the quoted text has q^≥b. What happened? The `==` was a typo in TAOCP Vol. II, corrected to `>=` in 2005. The D3 we quoted in [The bug](https://kolja.rs/algorithm-d/#the-bug) is the corrected text, and llvm's comment and code still preserve the old version.

However this property is not proven in TAOCP. It does not follow from Theorems A and B, nor from exercises 19, 20, 21. In fact exercise 20 which covers this property explicitly excludes the case q^≥b from the analysis of the vn−2 check. So in the end llvm computes the right answer, but the proof for that can be found neither in the book nor in the code, only here<sup>[18](https://kolja.rs/algorithm-d/#fn-18)</sup>. Still, even though it is not technically a bug, I opened a [non-functional-change PR](https://github.com/llvm/llvm-project/pull/215695) to align the check with the corrected text.

### AI didn't find it

![meticulous](https://bear-images.sfo2.cdn.digitaloceanspaces.com/kolja/meticulously.webp)
I gave Claude Fable 5 a simple prompt: a pdf of pp 270-275 of TAOCP Vol 2 including the whole long division algorithm, and a request to find a mistake, an error or a bug, to try hard, think long and return the findings.
It would go through the theorems and Algorithm D relatively quickly, and then it would spend so much time verifying the correctness of the complexity analysis of Program D that it burned through my weekly tokens. It did find an error, which it quickly retracted:

> *I have to correct myself before anything else: my previous answer was wrong. The "bug" I reported in Program D's running time was my own arithmetic mistake, not Knuth's.*

I then directed it to look only at the theorems and Algorithm D, but it didn't find anything. Even after telling it to concentrate on step D3 it was unsuccessful in finding the issue. Finally I told it to analyse the size of q^ in the D3 to D4 transition, and not come back until it found a bug. In the end it finally found it, but only after fetching the latest errata from Knuth's website.

I would certainly be interested in seeing how Mythos would have fared.

## The check

Knuth famously rewards every error found in TAOCP with one hexadecimal dollar (`0x$1.00`) deposited at the [Bank of San Serriffe](https://en.wikipedia.org/wiki/Knuth_reward_check). I received the check and I also received my letter back, with Knuth's handwritten notes and comments. In particular, he wrote:

> *"I'm especially glad to have this correction, because I think the readers of TAOCP Vol 2 look at Algorithm 4.3.1 D more than any other algorithm!"*

The correction was filed on 2026-05-14 and the errata was published on 2026-06-09. It will appear in print with the 53rd printing of Volume II. You can find the full errata on the [TAOCP website](https://www-cs-faculty.stanford.edu/~knuth/taocp.html), and the part pertinent to this bug [here](https://bear-images.sfo2.cdn.digitaloceanspaces.com/kolja/full_errata.webp).

By the way, if you noticed a typo in the errata (v1 where vn−1 is meant), it has already been acknowledged.

## A little trit more

I am planning to cover alternative division algorithms, and tricks for speeding up division, in a separate blog post. For completeness, I just want to give a high-level preview of the three main methods used to speed up long division.

### Stronger bounds

While Theorem A proves q≤q^ unconditionally, in Theorem B there are some conditions, such as the lower bound on v″. These theorems can be improved if we change the primitive we build them on from a **2/1** division to a **(k+1)/k** one for some k≥2.

### Doubling the quotient limbs

We can compute **4/2** instead of **2/1** trial divisions, so that we obtain two limbs of the quotient per iteration and halve the number of passes over u. This approach would require a specialised **4/2** routine, but it would stay limited to a q^≤q+2 bound, as opposed to the tighter bound for **3/2** divisions. We could go further by trying **8/4** and **16/8** divisions, and eventually arrive at [Burnikel-Ziegler's](https://pure.mpg.de/rest/items/item_1819444_4/component/file_2599480/content) recursive division algorithm.

### Division by a constant

Notice that all the divisions performed so far were divisions by v, or divisions by its top limb(s) v″. Even though the dividend changes over time during the division computation, the divisor always stays the same. This invariance can be used to further optimise the division operation. Division by a known fixed divisor [can be replaced](https://en.wikipedia.org/wiki/Division_algorithm#Division_by_a_constant) by a multiplication with a precomputed reciprocal, followed by a shift/index reordering. So no matter how long the division is, we need just one division instruction to precompute the reciprocal, and every trial quotient can be computed by a multiplication instead of a division.

This idea is originally due to [Granlund and Montgomery](https://gmplib.org/~tege/divcnst-pldi94.pdf). It can be further improved by combining it with a **3/2** division as above, due to [Möller and Granlund](https://gmplib.org/~tege/division-paper.pdf), which is used in GMP.

Another way to compute divisionless divisions, due to [Svoboda](https://en.wikipedia.org/wiki/Anton%C3%ADn_Svoboda_(computer_scientist))<sup>[19](https://kolja.rs/algorithm-d/#fn-19)</sup>, is to normalise v all the way to the form (1,0,…)b by multiplying u and v by a suitable factor, at the cost of at most one extra limb. The trial quotient is now simply read off the top limbs of the remainder, and this being a **3/2** division, the trial quotient is a tight approximation. However, the normalisation requires at least three division instructions with different dividends, which makes this algorithm overall costlier than Möller and Granlund.

Further improvements and some optimal results on replacing divisions with cheaper operations can also be found in a very approachable paper by [Lemire, Bartlett, Kaser](https://arxiv.org/pdf/2012.12369) and some great [Jeon's Dragonbox paper](https://fmt.dev/papers/Dragonbox.pdf) together with his [blog post](https://jk-jeon.github.io/posts/2023/08/optimal-bounds-integer-division/).

### Discussions

1. Division in modular reduction is taken care of by means of special prime forms or Montgomery/Barrett/similar "divisionless" reduction techniques; modular division is computed through modular inverses, and inverses come from Fermat's little theorem or a version of the extended Euclidean algorithm; division by a constant can be performed via a precomputation step and runtime multiplication, while the precomputation step can be done by means of Hensel lifting or similar methods. All of these "divisions" can be computed without *long* division.[↩](https://kolja.rs/algorithm-d/#fnref-1)
2. If we generalise further to a larger ring, for example polynomials or number rings, multiplication carries over simply, while division weakens with the introduction of new structure. For non-[Euclidean rings](https://en.wikipedia.org/wiki/Euclidean_domain) we might only get pseudo-division, for some not even that. The various ways of generalising division are too many to cover in this post.[↩](https://kolja.rs/algorithm-d/#fnref-2)
3. By "natural" I mean the first thing you'd think of. Schoolbook multiplication *"naturally"* computes output words from the lowest toward the highest, while Karatsuba and more advanced methods work recursively over the whole output at once. In a similar fashion there is a recursive division algorithm [Burnikel-Ziegler](https://pure.mpg.de/rest/items/item_1819444_4/component/file_2599480/content) which is out of scope for this post.[↩](https://kolja.rs/algorithm-d/#fnref-3)
4. ⌊⌊x/a⌋/c⌋=⌊x/(ac)⌋ for x∈ℝ,a,c∈ℕ.[↩](https://kolja.rs/algorithm-d/#fnref-4)
5. The Art of Computer Programming, Volume II, Chapter 4.3 Multiple-precision arithmetic, Exercise 23. [M23] Given that v and b are integers, and that 1≤v<b, prove that we always have ⌊b/2⌋≤v⌊b/(v+1)⌋ <(v+1)⌊b/(v+1)⌋≤b. ↩
6. In the introduction I called Theorem B convoluted. Judge for yourself: the original from the book is [here](https://bear-images.sfo2.cdn.digitaloceanspaces.com/kolja/teo_b_old.webp), and the one in this blog is the version that will appear in the next printing. You will notice that the blog version is much simpler, does not isolate a special case, and most importantly proves a different bound![↩](https://kolja.rs/algorithm-d/#fnref-6)
7. [MIX](https://en.wikipedia.org/wiki/MIX_(abstract_machine)) is an abstract computer introduced by Knuth in The Art of Computer Programming. It has a CISC instruction set, 9 registers, and a total of 4000 words of memory, each with 5 bytes and a sign. A byte can hold b distinct values where b≥64 (so that any memory address can fit in two bytes). Technically the counterexample for Algorithm D with b=3 is not applicable to MIX, but one with b=65 is.[↩](https://kolja.rs/algorithm-d/#fnref-7)
8. On ARM, division by zero returns 0.[↩](https://kolja.rs/algorithm-d/#fnref-8)
9. `__udivti3` is the software builtin (libgcc / compiler-rt) that GCC, Clang, and Rust call for 128-bit unsigned division on targets with no native 128-bit divide. A **2/1** `u128 / u64` division compiles down to a call to it.[↩](https://kolja.rs/algorithm-d/#fnref-9)
10. Technically x86 does not raise a flag but instead raises the `#DE` division error exception.[↩](https://kolja.rs/algorithm-d/#fnref-10)
11. In previous editions vectors were indexed starting from 1 to n. ![step_D3_old](https://bear-images.sfo2.cdn.digitaloceanspaces.com/kolja/step_d3_old.webp)[↩](https://kolja.rs/algorithm-d/#fnref-11)
12. [MMIX](https://mmix.cs.hm.edu/index.html) is an abstract computer introduced by Knuth in the third edition of The Art of Computer Programming. It has a 64-bit RISC instruction set, 256 64-bit general purpose registers, 32 64-bit special-purpose registers, fixed-length 32-bit instructions and a 64-bit virtual address space. Notably it uses IEEE 754 floating-point numbers, which the MIX lacks.[↩](https://kolja.rs/algorithm-d/#fnref-12)
13. [Setun/Сетунь](https://en.wikipedia.org/wiki/Setun) is a Soviet ternary computer. Strictly speaking, balanced ternary. I am not sure how unsigned multiprecision arithmetic would look on it and if it would exhibit the same issue, though my hunch is that a balanced ternary system would inherently avoid it.[↩](https://kolja.rs/algorithm-d/#fnref-13)
14. Yet another way to see ℤp is as the inverse limit lim←ℤ/pn, that is, as compatible infinite sequences (x1,x2,…)∈∏n=1∞ℤ/pn where xn+1≡xn(modpn).[↩](https://kolja.rs/algorithm-d/#fnref-14)
15. This would of course require implementing a new instruction set for the odd size p since the b=264 instructions would not work. We need `add_p: x, y -> (x + y) % p, carry` and not `add: x, y -> (x + y) % 2^64, carry` etc.[↩](https://kolja.rs/algorithm-d/#fnref-15)
16. A counterexample which does not pass the vn−2 check is u=(t,0,0,0)b,v=(t,0,1)b, where t=⌊b/2⌋. This is the smallest such example. For b=232 you can take `u=0x80000000_00000000_00000000_00000000` and `v=0x80000000_00000000_00000001`.[↩](https://kolja.rs/algorithm-d/#fnref-16)
17. The vn−2 check can fail if overflow is not properly accounted for. Let t=(b−1)/2=⌊b/2⌋, and let u=(t,2t,2t−1,0)b,v=(t,2t,2t)b. Then q^·vn−2=(b+2)(b−1)=b2+b−2. If a third register is not provided for storing b2, this value will overflow, and the vn−2 check will fail since b−2⧸>b−2=un−2. This is the smallest such example.[↩](https://kolja.rs/algorithm-d/#fnref-17)
18. Proof: If q^=b+1, then u=(t,un−1,un−2,…), v=(t,vn−2,…) for ⌊b/2⌋≤t≤un−1≤vn−2. We have r^=un−1−t and therefore 0≤r^≤vn−2−t<vn−2. The clause q^vn−2>br^+un−2 follows from br^+un−2<b(r^+1)≤bvn−2 together with bvn−2<(b+1)vn−2=q^vn−2. Furthermore the product q^vn−2≤(b+1)(b−1)≤b2−1 fits in two limbs without overflow.[↩](https://kolja.rs/algorithm-d/#fnref-18)
19. A. Svoboda, *Stroje na Zpracování Informací* **9** (1963), 25–32.[↩](https://kolja.rs/algorithm-d/#fnref-19)