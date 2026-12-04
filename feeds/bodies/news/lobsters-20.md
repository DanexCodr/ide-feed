A 24-year-old memory-safety bug in OCaml, a 21-year-old exponential parsing bug in PostgreSQL, and a 13-year-old database corruption in SQLite had all survived years of extensive testing. Coding agents helped us find them by writing and improving test case generators with [**Ephyra**](https://github.com/datadog-labs/ephyra), our open source testing library. Across 26 well-tested popular open source systems, our experiments uncovered 535 unique and previously unknown bugs, including 313 that maintainers have already fixed.

Coding agents are increasingly better at writing software. Verifying that the software behaves correctly is still difficult: Code review can miss subtle interactions, and traditional testing methods are overwhelmed with the volume of AI-written code. We have been studying how agents can help write **property-based tests**, an established software testing technique. Engineers define rules the code must conform to, such as sorting a list without changing any elements, and a testing framework generates random inputs that try to break those rules. Traditionally, building effective input generators takes significant time and expertise. Ephyra, the open source framework for agentic property-based testing we built, uses coding agents for this task. Agents write and improve generators using feedback from test executions.

The bugs we found span databases such as DataFusion and FoundationDB; language implementations such as OCaml and Lean; developer tools and infrastructure; AI tooling; and formally verified systems. We validated each bug with a minimal reproducer and reported 535 bugs upstream. Maintainers have confirmed 373 so far, including 313 that are already fixed. Our accompanying[research paper](https://arxiv.org/abs/2611.23282), which will appear in the [Future of Property-Based Testing](https://popl27.sigplan.org/home/fpbt-2027) workshop at [POPL 27](https://popl27.sigplan.org/) in January, describes Ephyra’s design in detail. In this post, we show how the approach works in practice and how readers can try it on their own systems.

## [Property-based testing](https://www.datadoghq.com/blog/ai/agentic-property-based-testing-with-ephyra/#property-based-testing)

Programs have rules. For instance, sorting a list should put its elements in order and preserve every element, including duplicates. Such a rule is called a **property**, a general statement about the system that must hold for any state or input. To test this property, we use a **generator **that produces random lists, and Ephyra checks the rule against each one. If the sorting code returns an unsorted list, or drops a duplicate, Ephyra simplifies the failing list until a small example still exposes the bug, such as two equal values reduced to one. This is **property-based testing**.

In Ephyra, software engineers define the properties, and coding agents gradually improve the generators. Properties range from simple rules, such as requiring that the system never produces a memory violation, to highly specialized, domain-specific properties such as[Ternary Logic Partitioning](https://www.manuelrigger.at/preprints/TLP.pdf) (TLP). TLP is a property of SQL’s three-valued logic, in which each predicate evaluates to `TRUE`, `FALSE`, or `NULL`. Researchers have previously used TLP to find hundreds of bugs in production database systems. We used it with Ephyra to test SQLite, Turso, PostgreSQL, DataFusion, and DuckDB.

Below, we present an example of a bug we found in SQLite using TLP. In this example, SQLite silently returns an incorrect result for a query that uses `sum(b ORDER BY a)`:

Once a property such as TLP is written, it is an abstract rule that applies to every possible database and query. To test it, we use random test-case generators and mutators. With Ephyra, we envision software engineers constraining and shaping these generators while coding agents write and optimize them in a continuous optimization loop such as[BitsEvolve](https://www.datadoghq.com/blog/engineering/self-optimizing-system/).

For SQLite, we started by asking the agent to generate valid database files, then guided changes to the testing harness such as adding new properties to test for or new parts of SQLite to explore. Each new feature added to the generator could expose bugs in that feature or in its interactions with features already being tested. The following animation shows how improving the generator during each round enabled testing to reach more of the SQLite codebase and find bugs in previously unreachable regions.

The code regions represent a range of SQLite features. Once a feature is added to the generated input space, it becomes part of the generator’s vocabulary. This can reveal bugs both in the feature’s implementation and in its interactions with the features already under test.

As Ephyra evolves its generator to hill-climb code coverage, the software engineer can choose to remain entirely outside the loop. The agent can then autonomously select new regions and features to cover, as well as triage, deduplicate, locate, and perhaps even fix the bugs it finds.

Ephyra is an open source research project at [datadog-labs/ephyra](https://github.com/datadog-labs/ephyra). It includes the testing library, a variety of case studies, a CLI for running tests and inspecting results, and a Datadog integration. Ephyra is experimental and is not a supported Datadog product offering.

Ephyra is written in Rust, but it can be used to test software in many languages, including C++ and Python. The [startup guide](https://github.com/datadog-labs/ephyra/blob/main/STARTUP.md) explains how to use it with a coding agent.

To try Ephyra, give the following starter prompt to your coding agent:

If you encounter problems using Ephyra or would like to collaborate on future research, contact alp.keles@datadoghq.com or open an issue or pull request in the repository.

We have used Ephyra across a wide range of projects and found many kinds of bugs. The complete list is available in the repository and the [paper’s appendix](https://arxiv.org/abs/2611.23282). Next, we highlight a subset of bugs that illustrate the range of features we tested, followed by a graph showing the bugs’ lifetimes across these projects, ranging from one day to 24 years.

### [SQLite](https://www.datadoghq.com/blog/ai/agentic-property-based-testing-with-ephyra/#sqlite)

Three `DELETE` statements caused SQLite to report its own database as malformed. This database-corruption bug had been in SQLite’s code for nearly 13 years when we found it, and it was the first bug we reported using Ephyra.

Upstream report: [SQLite forum 9d039d4ca7](https://sqlite.org/bugs/forumpost/9d039d4ca7)

### [OCaml](https://www.datadoghq.com/blog/ai/agentic-property-based-testing-with-ephyra/#ocaml)

A non-exhaustive match caused OCaml to jump through a wild pointer. Instead of raising `Match_failure`, the program crashed, revealing a memory-safety issue in plain, safe OCaml code. The bug had been in OCaml for 24 years when we found it.

Upstream report:[ocaml/ocaml#15185](https://github.com/ocaml/ocaml/issues/15185)

### [Lean 4](https://www.datadoghq.com/blog/ai/agentic-property-based-testing-with-ephyra/#lean-4)

Lean 4 treated `5` and `5.0` as different patterns in a `match` on floating-point values, even though they represented the same value. The bug had been in the code for four months when we found it. In the example below, the input `5.0, 1` fails the first branch because `n` is not `0` and should take the second branch, but Lean skips it and returns `0`. Both the compiled program and Lean’s proof checker produce the same incorrect result, so `decide` proves that `f 5.0 1 = 2` is false. Lean fixed the bug the day after we reported it.

Upstream report:[leanprover/lean4#16198](https://github.com/leanprover/lean4/issues/16198)

### [PostgreSQL](https://www.datadoghq.com/blog/ai/agentic-property-based-testing-with-ephyra/#postgresql)

A 670-byte PostgreSQL query required nearly 100 GB of memory to parse. PostgreSQL rewrites `a BETWEEN b AND c` as `a >= b AND a <= c` by copying `a`, causing the work to double with every level of nesting. At 26 levels, the query required nearly 100 GB and could not be canceled. The underlying bug had been in PostgreSQL for at least 21 years when we found it.

Upstream report: [PostgreSQL BUG #19758](https://www.postgresql.org/message-id/19758-d074798b35cc9215%40postgresql.org)

### [QED](https://www.datadoghq.com/blog/ai/agentic-property-based-testing-with-ephyra/#qed)

QED incorrectly proved that `0.1` and `0.100000001` were equal. QED is a SQL prover for query equivalence, but it reads every decimal constant as a 32-bit float. Constants that round to the same float therefore become indistinguishable, causing QED to consider the two queries below equivalent. The bug had been in the code for 4 years when we found it.

Upstream report:[qed-solver/prover#13](https://github.com/qed-solver/prover/issues/13)

### [LiteLLM](https://www.datadoghq.com/blog/ai/agentic-property-based-testing-with-ephyra/#litellm)

Turning on streaming caused a LiteLLM agent to skip a tool call. LiteLLM provides a single OpenAI-style API for many LLM providers. We ran the same agent twice against the same server response, changing only the value of `stream`. With `stream=True`, the server ended the tool call with `finish_reason: "stop"`, so the agent neither answered nor ran the tool. The bug had been in the code for at least 11 months when we found it.

![Stream=false and stream=true animation](https://web-assets.dd-static.net/42588/1794597730-f6-ephyra-litellm-streaming.svg?format=auto&fit=bounds&quality=75&disable=upscale&width=767&dpr=4)

![Stream=false and stream=true animation](https://web-assets.dd-static.net/42588/1794597730-f6-ephyra-litellm-streaming.svg?format=auto&fit=bounds&quality=75&disable=upscale&width=1026&dpr=4)

Upstream report:[BerriAI/litellm#48716](https://github.com/BerriAI/litellm/issues/48716)

### [DuckDB](https://www.datadoghq.com/blog/ai/agentic-property-based-testing-with-ephyra/#duckdb)

A query with `LIMIT 1` returned three rows in DuckDB. `LIMIT X` should return no more than `X` rows, but Ephyra found a case in which DuckDB did not respect that limit. The bug had been in the code for 15 days when we found it.

Upstream report: [duckdb/duckdb#27714](https://github.com/duckdb/duckdb/issues/27714)

Our work so far provides evidence that autonomous generator optimization is an effective testing strategy. It does not yet validate Ephyra’s design choices or establish Ephyra’s place in the broader agentic testing landscape. We plan to investigate three areas:

- **Controlled, isolated, clean-room experiments for agentic testing**: Finding novel bugs in well-tested systems such as SQLite and PostgreSQL is a traditional way to evaluate testing tools, but it leaves many questions unanswered. Controlled experiments will help us measure reliability, or how consistently an approach finds a given bug; cost, or how much time, compute, and tokens it requires; and generality, or what types and proportions of bugs it finds in a given system.
- **Packaging Ephyra Agent as a standalone tool**: Our closed-loop experiments begin with a short description of each system and a fixed budget. They have produced promising results and detailed triage reports, but we still personally validated and submitted every bug report. We want to determine what information autonomous reports should contain so that more teams and projects can use Ephyra without taking on an additional maintenance burden.
- **Optimizing Ephyra itself**: Although Ephyra is a[programmable property-based testing](https://dl.acm.org/doi/10.1145/3828685) library, our experiments so far have used a classical property-based testing loop. Within this setup, the experiments should be reproducible in any PBT library that supports handwritten generators and shrinkers. The differentiating elements of Ephyra’s design will matter more in future experiments, where we envision agents optimizing the entire testing loop. For example, agents could implement[swarm testing](https://users.cs.utah.edu/~regehr/papers/swarm12.pdf) or tune the[power scheduler](https://aflplus.plus/docs/power_schedules/), rather than optimizing only the generator.

Interested in working on AI research and agentic systems like Ephyra?[Explore open roles at Datadog](https://careers.datadoghq.com/all-jobs/?s=ai&parent_department_Engineering%5B0%5D=Engineering&utm_source=engblog&utm_medium=corpsite&utm_campaign=engcommunity-2026-ai-open-source&gh_src=hm4uekgj1us).