# Collision Resistance and the Security of Merkle Commitments

This document works out, from first principles, why the collision resistance of a hash function is **half the bit length of its digest**, and what this means for Merkle commitments such as the ones used by STARKs.

The approach is adversarial on purpose: we take the most favorable attack strategies we can think of, give the attacker unrealistically generous resources, and compute the resulting success probability. Every scenario we examine ends the same way, against a wall that no amount of hardware moves. That is the point: the security claim is not an act of faith, it is the outcome of a computation that anyone can reproduce.

## Contents

1. [The Model, and What "Half the Bits" Does Not Mean](#the-model-and-what-half-the-bits-does-not-mean)
2. [The Birthday Problem](#the-birthday-problem)
3. [From Birthdays to Hash Collisions](#from-birthdays-to-hash-collisions)
4. [The Birthday Bound](#the-birthday-bound)
5. [Why It Is Called a Paradox](#why-it-is-called-a-paradox)
6. [Searching for Collisions in Practice](#searching-for-collisions-in-practice)
7. [Pushing the Scenario: Linked States](#pushing-the-scenario-linked-states)
8. [Scaling Out and Repeating Trials](#scaling-out-and-repeating-trials)
9. [Quantum Considerations](#quantum-considerations)
10. [Merkle Commitments in STARKs](#merkle-commitments-in-starks)

## The Model, and What "Half the Bits" Does Not Mean

Every probability in this document rests on one modelling assumption: that the hash function behaves like a **uniformly random map** from inputs to $b$-bit digests, so that hashing distinct inputs yields independent and uniformly distributed outputs. This is the random-oracle heuristic, and it is what lets us count.

Two consequences are worth stating before any computation, because they bracket everything that follows.

**The birthday bound is a ceiling, not a floor.** It says that *no more than* $b/2$ bits of collision resistance can ever be claimed, because the generic attack below always works. It does **not** guarantee that a particular function achieves that bound. A function with internal structure can fall far short, and historically several have:

| Function | Digest | Birthday bound | Best known collision attack |
|:---:|:---:|:---:|:---:|
| MD5 | $128$ | $2^{64}$ | seconds on a laptop |
| SHA-1 | $160$ | $2^{80}$ | $\approx 2^{63}$ (SHAttered, 2017) |
| SHA-256 | $256$ | $2^{128}$ | none better than generic |

So the real security of a commitment is $\min(b/2, \text{best structural attack})$. Everything computed here is the first term; the second is a question about the design of the specific function, and for SHA-256, SHA-3 and well-studied arithmetization-friendly hashes it is currently empty. This is why the choice of hash matters as much as its output length.

**Collision resistance is not preimage resistance.** Finding *some* pair of colliding inputs costs about $2^{b/2}$. Finding an input that maps to *one specific given* digest costs about $2^{b}$, because there is no birthday effect to exploit: each guess independently succeeds with probability $\frac{1}{N}$. The $b/2$ figure is the collision bound, and it is the one that governs the binding property of a commitment.

## The Birthday Problem

Suppose we have $n$ people in a room. What is the probability that **at least two** of them share a birthday? Call this event $A$.

Computing $\text{Pr}(A)$ directly is awkward, because "at least two" covers an enormous number of distinct configurations: one shared pair, two shared pairs, three people on the same day, and so on. The complementary event $\bar{A}$, "all $n$ birthdays are distinct", is a single uniform requirement and is much easier to count. So we count that one and subtract:

```math
\text{Pr}(A) = 1 - \text{Pr}(\bar{A})
```

### Counting the No-Collision Case

Assume every year has $365$ days and that all days are equally likely. Let the people enter the room one at a time, and require that each new arrival avoids every birthday already present:

> - The **1st** person enters an empty room. Any day works, so the probability is $\frac{365}{365} = 1$.
> - The **2nd** person must avoid $1$ occupied day, leaving $364$ free days: $\frac{364}{365}$.
> - The **3rd** person must avoid $2$ occupied days, leaving $363$ free days: $\frac{363}{365}$.
> - $\dots$
> - The **$`n`$-th** person must avoid $n - 1$ occupied days, leaving $365 - (n - 1) = 366 - n$ free days: $\frac{366 - n}{365}$.

These factors multiply, and it is worth being precise about why, because the reason is not independence. The events "the $k$-th person avoids everyone before him" are **not** independent of one another: the count of occupied days seen by the $k$-th person depends on what happened earlier. What we are using is the **chain rule** for probabilities,

```math
\text{Pr}(E_{1} \cap E_{2} \cap \ldots \cap E_{n}) = \text{Pr}(E_{1}) \cdot \text{Pr}(E_{2} \mid E_{1}) \cdot \ldots \cdot \text{Pr}(E_{n} \mid E_{1} \cap \ldots \cap E_{n - 1})
```

and each fraction above is exactly one of those **conditional** probabilities. The $k$-th person sees precisely $k - 1$ occupied days *because* we are already assuming the first $k - 1$ people have distinct birthdays. That conditioning is what makes the numerators march down $365, 364, 363, \dots$ instead of staying put. Hence

```math
\text{Pr}(\bar{A}) = \frac{365}{365} \cdot \frac{364}{365} \cdot \frac{363}{365} \cdot \ldots \cdot \frac{366 - n}{365} = \frac{365!}{365^{n}(365 - n)!}
```

<p align="right">□</p>

> This expression assumes $n \leq 365$. For $n > 365$ the pigeonhole principle makes a collision certain, $\text{Pr}(A) = 1$, which is also what the product gives, since one of its factors becomes $0$.

### A Pitfall Worth Naming

It is tempting to try to obtain $\text{Pr}(A)$ by complementing each factor above, one at a time:

```math
\left(1 - \frac{365}{365}\right) \cdot \left(1 - \frac{364}{365}\right) \cdot \ldots \cdot \left(1 - \frac{366 - n}{365}\right) \overset{?}{=} \frac{1}{365} \cdot \frac{2}{365} \cdot \ldots \cdot \frac{n - 1}{365} = \frac{(n - 1)!}{365^{n - 1}}
```

This is wrong twice over, and both mistakes are instructive.

**The written equality does not even hold.** The first factor is $1 - \frac{365}{365} = 0$, so the left-hand side is exactly $0$ for every $n$, while the right-hand side is not. The step silently drops that factor. And the zero is not an accident of notation: it says that the first person collides with nobody, with probability $0$, which is true and which already tells us that "every arrival collides" is an impossible event.

**The quantity is not $\text{Pr}(A)$ anyway.** Reading the remaining factors in sequence, the product asks that the 2nd person collide with the 1st, **and** the 3rd collide with one of the first two, **and** so on, for everybody. That is a far stronger and far rarer demand than "at least two people somewhere in the room share a birthday". For $n = 23$, dropping the zero factor gives

```math
\frac{22!}{365^{22}} \approx 5 \cdot 10^{-36}
```

against a true value of $\text{Pr}(A) \approx 0.507$: thirty-five orders of magnitude apart.

> Even that reading is generous. When the 3rd person enters, $\frac{2}{365}$ is the probability of colliding with **at least one** of the first two, not with both, and it is correct only while the first two have distinct birthdays — the same conditioning as before, now cutting the other way.

The lesson is the one the identity $\text{Pr}(A) = 1 - \text{Pr}(\bar{A})$ exists to enforce: a complement may be taken of the whole product, never factor by factor.

## From Birthdays to Hash Collisions

Rewriting each factor of $\text{Pr}(\bar{A})$ in the form $1 - \frac{i}{365}$, and dropping the leading factor $1 - \frac{0}{365} = 1$:

```math
\text{Pr}(\bar{A}) = \left(1 - \frac{1}{365}\right) \cdot \left(1 - \frac{2}{365}\right) \cdot \ldots \cdot \left(1 - \frac{n - 1}{365}\right)
```

Nothing in this derivation is about calendars. The only ingredients are a set of $N$ equally likely outcomes and $n$ draws from it. Under the model of the first section, a hash function with a $b$-bit digest is exactly this situation with

```math
N = 2^{b}
```

so hashing $n$ distinct inputs gives

```math
\text{Pr}(\text{no collision}) = \prod_{i = 1}^{n - 1}\left(1 - \frac{i}{N}\right)
```

### Two Rigorous Bounds

This product is unusable as it stands: for $b = 256$ it has astronomically many factors. Rather than approximate it and hope, we trap it between two inequalities, each of which holds exactly.

**Upper bound on the attacker, by counting pairs.** A collision is an event about pairs, so bound it pairwise. For any one pair of the $n$ digests, the probability that the two agree is $\frac{1}{N}$. There are $\binom{n}{2}$ pairs, and the probability of a union of events never exceeds the sum of their probabilities. Therefore

```math
\text{Pr}(\text{collision}) \leq \binom{n}{2} \cdot \frac{1}{N} = \frac{n(n - 1)}{2N} < \frac{n^{2}}{2N}
```

<p align="right">□</p>

No approximation enters this line. It is a true ceiling on what any attacker computing $n$ digests can achieve, and it is the inequality every security claim below rests on.

**Lower bound on the attacker, by the exponential.** In the other direction we need the elementary inequality $1 - x \leq e^{-x}$.

> **Proof.** Let $f(x) = e^{-x} - (1 - x)$. Then $f(0) = 0$ and $f'(x) = 1 - e^{-x}$, which is negative for $x < 0$ and positive for $x > 0$. So $f$ decreases up to $0$ and increases afterwards, making $x = 0$ its global minimum, where $f(0) = 0$. Hence $f(x) \geq 0$, i.e. $1 - x \leq e^{-x}$, for every real $x$.
>
> <p align="right">□</p>

Applying it to each factor with $x = \frac{i}{N}$, and using $e^{u} \cdot e^{v} = e^{u + v}$:

```math
\text{Pr}(\text{no collision}) = \prod_{i = 1}^{n - 1}\left(1 - \frac{i}{N}\right) \leq \prod_{i = 1}^{n - 1} e^{-\frac{i}{N}} = e^{-\frac{1 + 2 + \dots + (n - 1)}{N}}
```

By Gauss's formula, $\sum_{i = 1}^{m} i = \frac{m(m + 1)}{2}$, so with $m = n - 1$ the exponent is $\frac{n(n - 1)}{2N}$, and therefore

```math
\text{Pr}(\text{collision}) \geq 1 - e^{-\frac{n(n - 1)}{2N}}
```

<p align="right">□</p>

**The two bounds together.** Writing $t = \frac{n(n - 1)}{2N}$, we have established

```math
1 - e^{-t} \leq \text{Pr}(\text{collision}) \leq t
```

and these two are tight where it matters. When $t$ is small, $1 - e^{-t} \approx t$ and the bracket pins the answer to within a negligible relative error; when $t$ is of order $1$, the left-hand bound is the useful one and shows that the attacker really does succeed. For large $n$ we may also write $n(n - 1) \approx n^{2}$ and work with

```math
\text{Pr}(\text{collision}) \approx 1 - e^{-\frac{n^{2}}{2N}}, \qquad \text{Pr}(\text{no collision}) \approx \frac{1}{e^{\frac{n^{2}}{2N}}}
```

keeping in mind that the rigorous statements are the two inequalities, and that the security direction — "the attacker cannot do better than this" — is carried by the pair-counting bound alone.

The whole argument is contained in that exponent. The attacker's budget enters **squared**, while the size of the output space enters only linearly: doubling the work multiplies the success probability by four, while adding one bit to the digest halves it.

## The Birthday Bound

Let us compute how many digests $n$ are needed to reach a given probability of success. Suppose we want an $80\\%$ chance of a collision, i.e. a $20\\%$ chance of none:

```math
0.2 = e^{-\frac{n^{2}}{2N}}
```

Taking the natural logarithm of both sides,

```math
\log_{e}(0.2) = -\frac{n^{2}}{2N}
```

and, by the logarithm rules (see [logarithm-rules](https://github.com/Z323323/logarithm-rules)),

```math
\log_{e}(0.2) = \log_{e}\left(\frac{1}{5}\right) = \log_{e}(1) - \log_{e}(5) = 0 - 1.609437912 = -1.609437912
```

so that

```math
\frac{n^{2}}{2N} = 1.609437912, \qquad n = \sqrt{2 \cdot 1.609437912 \cdot N} = \sqrt{3.218875824} \cdot \sqrt{N} \approx 1.79\sqrt{N}
```

<p align="right">□</p>

The constant $1.79$ is irrelevant beside $\sqrt{N}$, and so is the choice of $80\\%$: any fixed target probability changes only the constant. The number of digests needed to have a serious chance of a collision is, up to a small factor, **the square root of the size of the output space**. For a $b$-bit digest,

```math
\sqrt{N} = \sqrt{2^{b}} = 2^{b/2}
```

For $b = 160$ this is $2^{80}$, and for $b = 256$ it is $2^{128}$. This is precisely what is meant by the statement that the collision resistance of a hash function is half the bits of its digest.

## Why It Is Called a Paradox

Nothing above is paradoxical in the logical sense. The name records a failure of intuition: the number of samples needed is far smaller than people expect.

With $N = 365$, a $50\\%$ collision probability arrives at

```math
n \approx \sqrt{2 \cdot \log_{e}(2) \cdot 365} = \sqrt{505.9} \approx 22.5
```

and the exact computation for $n = 23$ gives $0.5073$. Twenty-three people suffice for a coin flip, out of $365$ possible birthdays.

The reason is the one already visible in the pair-counting bound: a collision is not a property of individuals but of **pairs**, and the number of pairs

```math
\binom{n}{2} = \frac{n(n - 1)}{2}
```

grows quadratically in $n$. With $23$ people there are $253$ pairs, each matching with probability $\frac{1}{365}$, so the expected number of shared birthdays is already $\frac{253}{365} \approx 0.69$, a quantity of order $1$. Intuition fails because we instinctively compare *one* birthday against the calendar, which is a linear comparison, whereas the search compares every birthday against every other.

> Incidentally, that $0.69$ is the pair-counting bound of the previous section evaluated at $n = 23$, and the true probability is $0.507$: a visible reminder that the bound is an upper bound, and that it becomes useless once it exceeds $1$.

This is also why the exponent $\frac{n^{2}}{2N}$ is not a technicality to be approximated away: it **is** the pair count $\binom{n}{2} \approx \frac{n^{2}}{2}$, divided by the number of possible digests.

## Searching for Collisions in Practice

The birthday bound counts digests, and implicitly assumes every digest can be compared against every other. In a real search those comparisons must be paid for, in memory or in time, and how they are paid decides what hardware is needed — though, as we will see, not what the wall is.

### Cycle-Finding Approaches

Memory-efficient methods exist. Floyd's tortoise-and-hare algorithm walks the iterated chain $H(H(H(\dots(x)\dots)))$ with two pointers at different speeds and detects the moment they meet, using a constant amount of storage; Pollard's rho and the distinguished-point technique of van Oorschot and Wiener refine the idea, the latter parallelizing it with an almost linear speedup across machines.

Their limitation is not memory, and it is not parallelism. It is total work. Such a walk explores a single functional graph, whose tail and cycle together have length on the order of $\sqrt{N}$, so roughly $2^{b/2}$ hash evaluations must still be performed — $2^{128}$ for a $256$-bit digest. Spreading them over many machines divides the wall-clock time but not the work, and the figures in the next sections show that the work alone is already out of reach. The hare would need to run from here to the far side of the galaxy and back, and buying a thousand hares only shortens each one's route by a thousandth.

There is a second, more specific obstacle when the target is a commitment rather than a bare collision: a rho-style walk returns whatever pair of chain values happens to meet, with no control over their structure. An attacker against a Merkle commitment needs colliding values that are *valid tree nodes* over chosen data, which these methods do not deliver. I will not go into them further here, though a hybrid between this approach and the next one — trading CPU time against memory — strikes me as the most interesting direction to look at.

### The Memory-Bound Approach

The direct alternative is to maximize $n$ and pay for the comparisons with RAM. Take SHA-256, so $32$-byte digests, and proceed as follows:

1. Fill memory with a long vector of random seeds, first checking that the seeds themselves are all distinct (using the very mechanism described below).
2. At each step, compute `H` on every stored value in parallel.
3. Use the digest itself as a hash-table address: for a new digest `h`, inspect the slot `H_table(h)`.
4. If the value stored there equals `h`, we have found a collision and the search is over. Otherwise overwrite that slot and continue.

Concretely, step 3 reads the previous occupant out of memory and into registers, then computes

```
H(x_prev_state) XOR y_prev_state  <-  read(H_table(y_prev_state))
```

and checks whether the result is $0$. If it is, the two inputs collide; if not, we write `H(x_prev_state)` into the slot. The lookup is $O(1)$, but it is an $O(1)$ that touches main memory on every step, and latency and bandwidth, not arithmetic, set the real pace of the search.

### A Concrete Limit: 1 TB of RAM

Suppose the arithmetic were free, so that only storage limited us. With a generous $1$ TB of RAM, counted as $2^{40}$ bytes:

```math
\frac{2^{40} \text{ B}}{2^{5} \text{ B}} = 2^{35}
```

digests held simultaneously. Against SHA-256, where $N = 2^{256}$, the pair-counting bound gives

```math
\text{Pr}(\text{collision}) \leq \frac{n^{2}}{2N} = \frac{(2^{35})^{2}}{2 \cdot 2^{256}} = \frac{2^{70}}{2^{257}} = 2^{-187} \approx 5 \cdot 10^{-57}
```

and the exponential bound confirms that this ceiling is essentially attained, since $1 - e^{-2^{-187}} \approx 2^{-187}$ to any precision worth printing.

> **This number is not zero, and it should not be written as zero.** A probability of $2^{-187}$ is physically unreachable, but the distinction matters: writing $0$ would be false, and it would hide the structure of the problem, namely that the attacker's position improves as $n^{2}$. The honest statement is that the probability is positive and utterly negligible. For scale, succeeding here is about as likely as naming one specific atom in advance and then picking it at random out of a million Earths.

## Pushing the Scenario: Linked States

What happens if we simply repeat the computation above many times?

The crucial observation is that the procedure **erases its own history**: each step overwrites the previous state, so once `current_state` is written, `next_state` is never compared against `prev_state`. Every round is therefore an independent batch of $2^{35}$ digests, and the quadratic birthday effect applies only within a batch. The mechanism that makes collisions cheap is exactly the one we are throwing away.

So let us hand the attacker the thing he lacks. Suppose every digest ever computed remained available for comparison at no storage cost — not a realistic assumption, but an upper bound on what any bookkeeping scheme could achieve. The accumulated counts then compound:

> - $`\text{Pr}(\text{step } 1) \approx 1 - e^{-(2^{35})^{2} / 2^{257}} = 1 - e^{-2^{70} / 2^{257}}`$
> - $`\text{Pr}(\text{step } 2) \approx 1 - e^{-(2^{35} + 2^{35})^{2} / 2^{257}} = 1 - e^{-(2^{36})^{2} / 2^{257}} = 1 - e^{-2^{72} / 2^{257}}`$
> - $\vdots$
> - $`\text{Pr}(\text{step } 2^{60}) \approx 1 - e^{-(2^{35 + 60})^{2} / 2^{257}} = 1 - e^{-(2^{95})^{2} / 2^{257}} = 1 - e^{-2^{190} / 2^{257}}`$
> - $\vdots$
> - $`\text{Pr}(\text{step } 2^{93}) \approx 1 - e^{-(2^{35 + 93})^{2} / 2^{257}} = 1 - e^{-(2^{128})^{2} / 2^{257}} = 1 - e^{-2^{256} / 2^{257}} = 1 - e^{-1/2} = 1 - \frac{1}{1.648721271} = 1 - 0.60653066 = 0.39346934`$

Even with perfect linkage, then, a $39\\%$ success probability demands the accumulation of $2^{128}$ digests — the birthday bound of the earlier section, reached from the other side. The consistency is the point: no bookkeeping trick moves the bound. Memory determines only whether the bound is reached efficiently, which is also why the cycle-finding methods above, which need almost no memory at all, end at the same figure.

Now put a number on $2^{128}$ hash evaluations. The Bitcoin network is the largest SHA-256 engine ever built, running at roughly $10^{21}$ hashes per second, and a year holds about $3.15 \cdot 10^{7}$ seconds:

```math
10^{21} \cdot 3.15 \cdot 10^{7} \approx 3.2 \cdot 10^{28} \approx 2^{94.7}
```

so humanity performs on the order of $2^{95}$ SHA-256 evaluations per year. Reaching $2^{128}$ would therefore take

```math
\frac{2^{128}}{2^{95}} = 2^{33} \approx 8.6 \cdot 10^{9} \text{ years}
```

of the entire planet's hashing capacity, against an age of the universe of about $13.8 \cdot 10^{9}$ years — and this on top of an assumption, free and unbounded linkage of every intermediate state, that no implementation can honor. A single SHA-256 collision is not a computational target; it is a cosmological one.

## Scaling Out and Repeating Trials

### Many Machines

Suppose we federate $256 = 2^{8}$ such machines, each holding $1$ TB, with a central server checking digests across all of them. The effective $n$ becomes $2^{35} \cdot 2^{8} = 2^{43}$, and

```math
\text{Pr}(\text{collision}) \leq \frac{(2^{43})^{2}}{2^{257}} = \frac{2^{86}}{2^{257}} = 2^{-171}
```

Multiplying the hardware by $256$ bought a factor of $2^{16}$ in probability, since $n$ enters squared. The gain is real, and it leaves us $171$ bits short. This is the quadratic effect working at its best and still losing, because it is working against an exponential.

### Brute Force by Repetition

Finally, suppose we abandon bookkeeping altogether and simply repeat independent trials. A batch succeeding with probability $p$ needs about $\frac{\log_{e}(2)}{p} \approx \frac{0.693}{p}$ repetitions for even odds overall:

| Scenario | $p$ per trial | Trials for $50\\%$ | Total hash evaluations |
|:---:|:---:|:---:|:---:|
| One machine, $n = 2^{35}$ | $\approx 2^{-187}$ | $\approx 2^{186}$ | $\approx 2^{221}$ |
| $256$ machines, $n = 2^{43}$ | $\approx 2^{-171}$ | $\approx 2^{170}$ | $\approx 2^{213}$ |

The last column is the most informative figure in this document. Repetition without linkage costs about $2^{221}$ hash evaluations where perfect linkage costs $2^{128}$: a penalty of some $2^{93}$, which is the price of discarding the pair count at every round. The birthday bound is not merely a limit the attacker cannot beat, it is a target he must work to even reach.

The conclusion is that SHA-256 collisions sit far outside classical computing, by a margin no engineering closes. A genuine threat would have to come from somewhere else: a structural weakness in the function itself, of the kind that broke MD5 and SHA-1, or quantum computation.

## Quantum Considerations

Two quantum results matter here, and they address two different problems.

**Grover's algorithm** searches an unstructured space of size $N$ in $O(\sqrt{N})$ operations. Applied to **preimage** search it brings the cost from $2^{b}$ down to $2^{b/2}$ — for SHA-256, from $2^{256}$ to $2^{128}$, the same wall met above. Grover halves the exponent, and half of $256$ is still $128$. Its speedup also parallelizes poorly: splitting the search across $k$ quantum processors buys a factor of only $\sqrt{k}$, so throwing machines at it helps far less than it would classically.

**BHT** (Brassard–Høyer–Tapp) targets **collisions**, builds on Grover, and reaches $O(\sqrt[3]{N}) = 2^{b/3}$ queries. For SHA-256 that is

```math
\frac{256}{3} \approx 85.3
```

bits, which would be a real reduction from $128$. Two things temper it.

First, the query count is not the cost. BHT needs on the order of $2^{b/3}$ **quantum-accessible** memory, and when the comparison is made on total hardware cost rather than on query count — as Bernstein argued in his cost analysis of hash collisions — classical parallel collision search with the same budget is competitive with or better than the quantum algorithm. A quantum memory of $2^{85}$ addresses is a far more distant prospect than the exponent suggests, which is why most analyses quote Grover and treat BHT as theoretical.

Second, the remedy is simply a longer digest, and it is cheap. For SHA-512,

```math
\frac{512}{3} \approx 170.7
```

bits, comfortably out of range, while SHA-384 already yields $\frac{384}{3} = 128$ bits against BHT and looks like the natural step after SHA-256.

## Merkle Commitments in STARKs

Everything so far concerns a bare hash function. A Merkle commitment inherits that security, and this section checks exactly how — which turns out to be the cleanest result in the document.

### The Commitment Is Exactly as Binding as the Hash

**Claim.** Let a Merkle tree of fixed shape be built by hashing pairs of child labels upward. If an adversary exhibits two **different** leaf assignments producing the **same** root, then from those two trees one can read off two distinct inputs with the same digest, i.e. a collision in the hash function.

**Proof.** Walk down from the root in both trees simultaneously, following any path on which the labels agree. At the root they agree by hypothesis. Consider the deepest node reached this way whose label is the same in both trees but whose two children are not labelled identically in both. Such a node must exist: if no node had differing children, an induction downward would force every leaf to agree, contradicting the assumption that the leaf assignments differ. At that node, the concatenation of the children's labels differs between the two trees, while the hash of that concatenation is the same label in both. Those two concatenations are therefore a collision.

<p align="right">□</p>

The converse direction is immediate, since a collision lets one build two such trees. Breaking the binding property of the commitment is thus **neither harder nor easier** than finding a hash collision, and by the birthday bound that costs $2^{b/2}$. There is no separate weakness to patch: the commitment's security parameter is, by construction, half the digest length.

### What an Attack Would Have to Look Like

It is still worth tracing the hypothetical, because it shows the attacker's position is *worse* than the bare bound.

Consider an adversary holding malicious trees `MMT` and, beside them, "fake honest" trees `FHMT` in which honest leaves have been substituted at the positions the random-oracle challenges will probe. To make the malicious trees pass, the adversary must run a collision search in which every one of the $2^{35}$ digests tested is a **root**, obtained by varying some leaves — or better, some internal nodes, where the structure allows it — in `FHMT` and in `MMT`.

Not every collision is useful. The adversary needs a match **between** the two families, one root from `FHMT` against one from `MMT`, and not a coincidence inside a single family. Splitting $n$ digests into two halves of $m = \frac{n}{2}$, the useful pairs number $m^{2} = \frac{n^{2}}{4}$ rather than $\binom{n}{2} \approx \frac{n^{2}}{2}$: half the pair budget is lost, and the bound halves accordingly,

```math
\text{Pr}(\text{useful collision}) \leq \frac{n^{2}}{4N} = \frac{2^{70}}{2^{258}} = 2^{-188}
```

per trial, against $2^{-187}$ for an unrestricted collision. Every scenario computed earlier was already hopeless; this one is one bit more so.

> **A note on the arithmetic.** Losing half the useful pairs divides the bound by $2$, which corresponds to replacing $n$ with $\frac{n}{\sqrt{2}}$, not with $\frac{n}{2}$. Writing $n = 2^{34}$ would halve $n$ and so divide by $4$, giving $2^{-189}$ and understating the adversary's chances by a bit. Nothing here depends on it, but it is the kind of factor worth keeping straight.

Were such a collision available, the forgery would proceed by swapping `MMT` for `FHMT` once the challenges are fixed, presenting Merkle proofs that mirror the honest ones while shipping malicious state diffs, so that verifiers update their state, check the root, and conclude the proof is sound when it is not. The cost of that first step, however, is $2^{128}$, and the previous sections priced $2^{128}$ in units of the age of the universe.

### Design Requirements That Are Real

Since the reduction above is tight, extra checks do not buy extra security against a root collision; the way to raise the security level is to lengthen the digest. There are, however, two genuine design requirements, and they are requirements rather than mitigations because a tree that ignores them is weaker than its digest length suggests:

1. **Domain separation between leaves and internal nodes.** If both are hashed the same way, an internal node can be reinterpreted as a leaf, which yields second-preimage attacks on the structure without any collision in the compression function. Standard designs prefix a distinguishing tag — Certificate Transparency, in RFC 6962, hashes leaves with a `0x00` byte and internal nodes with `0x01`. The tree shape and leaf count must likewise be fixed or committed, rather than inferred from the proof.
2. **Binding the committed data into the constraint system.** Feeding state diffs into the AIR constraints directly from the data blobs, instead of trusting them against a commitment alone, removes the dependence on the commitment for that part of the statement: defense in depth rather than a patch. Its limit, on its own, is worth naming: an adversary who shapes the diffs to look honest exactly at the sampled positions — the trace rows selected by the random challenges — would not be caught by that check alone, which is why it complements rather than replaces the commitment's own binding property.

So the security of a STARK Merkle commitment reduces, provably and exactly, to the collision resistance of its hash function, which is half the digest length. That is not a weakness; it is the designed security parameter, and it is why the ethSTARK documentation accounts **BLAKE2** truncated to $160$-bit digests as $80$ bits of security: $\frac{160}{2} = 80$, the birthday bound derived above.

## Conclusion

Every avenue examined here — memory-bound search, cycle finding, perfect state linkage, massive parallelism, endless repetition, and quantum speedups — ends against the same exponential wall. The quadratic advantage behind the birthday bound is genuine, and it is why we count $b/2$ bits rather than $b$; but half of an exponential is still an exponential. For $b = 256$ the resulting work factor does not merely exceed what is practical, it exceeds what the observable universe affords.

Two caveats keep the conclusion honest. The figures assume the hash behaves like a random map, so they bound the *generic* attack only: a structural break, of the kind that ended MD5 and SHA-1, is a separate question that no amount of this arithmetic settles, and it is the reason to prefer well-studied functions. And the reduction in the last section is tight in both directions, which means the commitment is exactly as strong as its hash and not one bit stronger.

Within those limits, Merkle commitments are secure because this computation comes out the way it does — and the computation is reproducible by anyone.

## References

- [logarithm-rules](https://github.com/Z323323/logarithm-rules) — the logarithm identities used in the birthday-bound derivation
- [fundamental-limit-of-e](https://github.com/Z323323/fundamental-limit-of-e) — the series definition of $e^{x}$ and the limits behind the bound $1 - x \leq e^{-x}$
- M. Stevens, E. Bursztein, P. Karpman, A. Albertini, Y. Markov, *The First Collision for Full SHA-1*, CRYPTO 2017
- G. Brassard, P. Høyer, A. Tapp, *Quantum Cryptanalysis of Hash and Claw-Free Functions*, LATIN 1998
- D. J. Bernstein, *Cost Analysis of Hash Collisions: Will Quantum Computers Make SHARCS Obsolete?*, SHARCS 2009
- B. Laurie, A. Langley, E. Kasper, *Certificate Transparency*, RFC 6962 (leaf and node domain separation)
