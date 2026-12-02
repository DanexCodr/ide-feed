I started designing the language in 2018 with a goal of making an [Elm](https://elm-lang.org/)-inspired experience for "the long tail of use cases." Back then, Elm was focused only on user interfaces, although now with [Acadia](https://acadia.engineering/) its scope has expanded—[check it out](https://elm-lang.org/) if you haven't already! Roc has evolved its own character over time, so although the languages still have much in common, there are some obvious differences too.

Many details in the language's design changed over those years, yet the types in the [standard library](https://www.roc-lang.org/docs/main/) still look about how they did in my 2018 sketches. (One of the reasons for holding off on making a numbered release was to set a clear expectation not to expect stability. Things are much more stable these days!)

One of Roc's goals is to approach the performance of speed-focused languages like Rust and C++, without quite matching it (since Roc does automatic memory management and is stricter about memory safety than Rust, and both of those design choices have runtime performance costs). So how close can Roc get?

Here are some performance benchmarks across four community projects. Each includes a comparison to Rust or C, and all were built with the highest levels of optimization in their respective compilers.

### [roc-deflate](https://rtfeldman.com/roc-0.1.0#roc-deflate)

In [How close can pure FP get to C?](https://rtfeldman.com/fp-vs-c), I compared [Niclas Åhdén](https://roc.zulipchat.com/#user/524503)'s [roc-deflate](https://github.com/niclas-ahden/roc-deflate) with C's libdeflate across 144 compression benchmarks. You can read more about these measurements in that article, but the quick summary is that roc-deflate had a median slowdown (compared to libdeflate) of 2.6% on an M1 MacBook Pro and 8.9% on a Ryzen 3900X. Here's the main chart from that article:

### [roc-regex](https://rtfeldman.com/roc-0.1.0#roc-regex)

[Karl](https://roc.zulipchat.com/#user/705503)'s [roc-regex](https://github.com/grayrest/roc-regex) technically benchmarks faster than the popular [`regex` Rust crate](https://crates.io/crates/regex), but it's not an apples-to-apples comparison. Karl used a matching algorithm based on [RE#](https://github.com/ieviev/resharp-dotnet), which differs from how `regex` is implemented in ways that favor the RE# algorithm on these particular inputs. Still, both packages get identical answers across all inputs in [this benchmark](https://github.com/grayrest/roc-regex/blob/53f50e13a6abd23ee0dd34cf335047e060f7862e/PERFORMANCE.md). (Lower is better.)

[Zak Kohler](https://roc.zulipchat.com/#user/1190255) built [roux](https://github.com/Eldhus/roux) on top of his Zig webserver, [fourneau](https://github.com/Eldhus/fourneau). He benchmarked it against Rust's popular [`axum` crate](https://docs.rs/axum/latest/axum/) as well as a vanilla Go webserver. This chart uses his [November 28 benchmarks](https://fourneau.y2kbugger.com/data/classes/2026-11-28T100029Z-cloud/premium-4.json), and his [Drag Race Page](https://fourneau.y2kbugger.com/?class=premium-4&protocol=tls) updates nightly with fresh measurements using the latest roux and fourneau. (Higher is better.)

## [Fast Feedback Loops](https://rtfeldman.com/roc-0.1.0#fast-feedback-loops)

Roc is designed not only to run fast, but also to provide fast feedback loops.

Instead of sharing laboratory benchmarks on build times, I decided to [ask the community](https://roc.zulipchat.com/#narrow/channel/304902-show-and-tell/topic/community.20showcase.20in.200.2E1.2E0.20blog.20post/with/642730743) what projects of theirs I could share in this post. Some posted their own build times, and others I measured on my own machine. (A few of the projects were commercial and proprietary, so I don't have access to the code.)

> **Terminology note:** a "cold" build has no on-disk cache yet, a "warm" build has been built once before (and so benefits from the cache), "root changed" means a rebuild after only the root module changed (meaning every other module can be loaded from cache; this is almost the best-case scenario for caching), and "import changed" means a rebuild after a heavily-imported module changed, which would invalidate a bunch of cached modules and bring the overall build time closer to the cold build time.

`roc check` does type-checking and [compile-time evaluation](https://www.roc-lang.org/docs/main/langref/compile-time/) and reports errors, `roc build --opt=dev` does everything `roc check` does, and then also outputs a binary (a development build without optimizations, because of `--opt=dev`), and `roc test` runs tests as well.

Here are the results:

I left one outlier out of these charts because it made the y-axes hard to read: [Rocco's village example](https://github.com/Pixelsprout/rocco-engine/tree/88ac6c234b2577778dc93d87027da43afdc58255/examples/village). Its cold-run median build times on an M5 MacBook Pro were 1s for `roc check`, 3.5s for `roc build --opt=dev`, and 7.5s for `roc test`. The example wasn't significantly bigger than the other code bases, but it contained a huge literal which revealed a pathological edge case in the compiler. A fix for that edge case should be in the next release after 0.1.0.

```
spark_cell = |ctx| {
	prices = ctx.row.timeline

	up = match (prices.first(), prices.last()) {
		(Ok(first), Ok(last)) => first < last
		(_, _) => True
	}

	color = if up { Colors.good } else { Colors.bad }

	Sparkline.bars(prices, 100.0, 28.0, color)
		|> View.style(St.width(Grow).height(Fixed(28)))
}
```

A concise example of Roc's user-friendliness is this snippet:

```
if File.exists!(path)
```

Just by looking at this code, I can tell you that `File.exists!` is not a pure function; it performs side effects. That's because Roc's type system gives different types to [pure functions](https://www.roc-lang.org/docs/main/langref/functions/#pure-functions) and [effectful functions](https://www.roc-lang.org/docs/main/langref/functions/#effectful-functions), and the compiler enforces the naming convention that effectful functions' names must end in `!`.

I can also tell that this conditional is inside an effectful function. That's because effectful functions may only be called from other effectful functions (pure functions can be called anywhere), which the compiler infers and enforces. This simple system reliably tells you which parts of your code base are pure (usually most, in real-world Roc code bases), and exactly where the effects are, while keeping function calls as straightforward as they are in mainstream languages.

### [Compile-Time Evaluation](https://rtfeldman.com/roc-0.1.0#compile-time-evaluation)

Pure functions are also evaluated at compile time when possible (that is, when they depend on no runtime inputs), and this happens before exhaustiveness checking. That means this [roc-regex](https://github.com/grayrest/roc-regex) snippet will execute `Regex.compile` when you are compiling your Roc program:

```
Ok(my_regex) = Regex.compile(".*Holmes.*&.*Watson.*")
```

If your regex string contains a syntax error, `Regex.compile` will return an `Err` during compile-time evaluation, making the `Ok` pattern-match fail before your program even runs. Even `roc check` will report an error for this! These functions are safe to evaluate at compile time because the compiler knows they're pure.

### [Friendly People](https://rtfeldman.com/roc-0.1.0#friendly-people)

When I asked for community projects to share in the 0.1.0 announcement post, [I got way too many responses to put here](https://roc.zulipchat.com/#narrow/channel/304902-show-and-tell/topic/community.20showcase.20in.200.2E1.2E0.20blog.20post/with/642730743), so I left some out and limited these to one project per author. Below each featured project, you can find links to other projects that community member has made.

![](https://rtfeldman.com/assets/niclas-ahden.jpg)

*[Niclas Åhdén](https://roc.zulipchat.com/#user/524503)*

An open-source framework for building full-stack web applications in Roc, with an Elm-style architecture and a WebAssembly frontend. Niclas has been [using Joy in paid production work for 2 years](https://youtu.be/FN2VwXFcM1s?si=F3gTKECxu94Zybzg&t=162).

![](https://rtfeldman.com/assets/luke-boswell.jpg)

*[Luke Boswell](https://roc.zulipchat.com/#user/515757)*

Platforms for building native macOS and Windows applications in Roc, using pure functions for rendering and reactive signals for state updates without side effects.

### [Rocco](https://github.com/Pixelsprout/rocco-engine)

![](https://rtfeldman.com/assets/showcase/braeden-foster.jpg)

*[Braeden Foster](https://roc.zulipchat.com/#user/1004992)*

An experimental 3D game engine for native desktop or WebAssembly games, with game logic written in Roc and engine internals written in [Odin](https://odin-lang.org/). It has [a stylish interactive tour](https://pixelsprout.dev/projects/rocco/tour/01-window/) that you can try in your browser.

![](https://rtfeldman.com/assets/showcase/aurelien-geron.jpg)

*[Aurélien Geron](https://roc.zulipchat.com/#user/734214)*

![](https://rtfeldman.com/assets/showcase/drew-lazzeri.jpg)

*[Drew Lazzeri](https://roc.zulipchat.com/#narrow/channel/304902-show-and-tell/topic/community.20showcase.20in.200.2E1.2E0.20blog.20post/near/644415739)*

![](https://rtfeldman.com/assets/showcase/karl.jpg)

*[Karl](https://roc.zulipchat.com/#user/705503)*

![A shorthand practice application running on Karl's e-ink tablet.](https://rtfeldman.com/assets/showcase/kite-eink.jpg)

### [roc-chat](https://github.com/showell/roc-chat)

![](https://rtfeldman.com/assets/showcase/steve-howell.jpg)

*[Steve Howell](https://roc.zulipchat.com/#user/1009034)*

A privately-deployed chat application featuring topics, direct messages, and Markdown for styling. roc-chat uses Roc for its application logic and a custom [platform](https://www.roc-lang.org/docs/main/langref/platforms/) under the hood written in [Zig](https://ziglang.org).

![The roc-chat interface with channels, conversations, and a Roc code block.](https://rtfeldman.com/assets/showcase/roc-chat.png)

![](https://rtfeldman.com/assets/showcase/zhen.jpg)

*[zhen](https://roc.zulipchat.com/#user/1223908)*

![birbGBA displaying a game cutscene with an airship, alongside its terminal output.](https://rtfeldman.com/assets/showcase/birbgba-1.png)

![birbGBA displaying a character and dialogue in a Game Boy Advance game.](https://rtfeldman.com/assets/showcase/birbgba-2.png)

![](https://rtfeldman.com/assets/showcase/ofekd.jpg)

*[ofekd](https://roc.zulipchat.com/#user/1206227)*

Commercial screenwriting software that uses Roc for screenplay layout, pagination, and other application logic, with a custom Rust [platform](https://www.roc-lang.org/docs/main/langref/platforms/) under the hood for managing I/O and collaborative document state.

![Bliss Writer's website preview showing a screenplay with syntax highlighting and a theme selector.](https://rtfeldman.com/assets/showcase/bliss-writer.png)

![](https://rtfeldman.com/assets/showcase/romain-lepert.jpg)

*[Romain Lepert](https://roc.zulipchat.com/#user/680911)*

An immediate-mode GUI library for Roc native applications and games, with a [Clay](https://github.com/nicbarker/clay)-inspired layout system, a Model-View-Update architecture, and [roc-ray](https://github.com/lukewilliamboswell/roc-ray) rendering. You can see its [interactive tutorial](https://github.com/obust/terrocotta/blob/main/examples/tutorial/README.md) in action here:

### [Roux](https://github.com/Eldhus/roux)

![](https://rtfeldman.com/assets/showcase/zak-kohler.jpg)

*[Zak Kohler](https://roc.zulipchat.com/#user/1190255)*

![Roux's live reload demo showing a template rebuild time.](https://rtfeldman.com/assets/showcase/roux-live-reload.png)

![](https://rtfeldman.com/assets/showcase/scott-campbell.jpg)

*[Scott Campbell](https://roc.zulipchat.com/#user/683808)*

![GDExtension-Roc demo screenshot from the project repository.](https://rtfeldman.com/assets/showcase/gdextension-roc.png)

![](https://rtfeldman.com/assets/showcase/brandon-lucas.jpg)

*[Brandon Lucas](https://roc.zulipchat.com/#user/1101104)*

![Kai project banner.](https://rtfeldman.com/assets/showcase/kai-banner.jpg)

![](https://rtfeldman.com/assets/showcase/jared-ramirez.jpg)

*[Jared Ramirez](https://roc.zulipchat.com/#user/341568)*

![](https://rtfeldman.com/assets/showcase/kaza.jpg)

*[kaza](https://roc.zulipchat.com/#narrow/channel/304902-show-and-tell/near/640524587)*

![](https://rtfeldman.com/assets/showcase/jasper-woudenberg.jpg)

*[Jasper Woudenberg](https://sr.ht/~jwoudenberg)*

#### [Niclas Åhdén](https://rtfeldman.com/roc-0.1.0#niclas-ahden)

#### [Karl](https://rtfeldman.com/roc-0.1.0#karl)

#### [Aurélien Geron](https://rtfeldman.com/roc-0.1.0#aurelien-geron)

- **goose-roc** experiments with hosting Roc applications in Goose, including a console example and a work-in-progress mini-Doom port.
- **roc-build** runs build tasks in parallel according to their dependency graph, using a Zig host.
- **roc-platform-patcher** injects middleware into already-distributed platforms, enabling instrumentation, effect interception, and testing even when a platform's source is unavailable.

Beyond the basics [discussed earlier](https://rtfeldman.com/roc-0.1.0#what-is-roc), here are some more details about Roc as a language. This won't be as comprehensive as [the language reference](https://www.roc-lang.org/docs/main/langref/) or as helpful an introduction to the language as [the tutorial](https://www.roc-lang.org/tutorial/) or [Exercism learning track](https://exercism.org/tracks/roc), but it will give you an overview of what you can find in it.

If Roc sounds interesting to you, the [official tutorial](https://www.roc-lang.org/tutorial/) is an easy place to start, and the [language reference](https://www.roc-lang.org/docs/main/langref/) can answer questions you encounter in more detail.

In addition to writing much of the official documentation, Aurélien Geron created [Exercism's Roc track](https://exercism.org/tracks/roc) and has built out 139 different exercises in conjunction with other maintainers.

![Exercism's Roc track, offering 139 exercises with automatic code analysis and free personal mentoring.](https://rtfeldman.com/assets/showcase/exercism-roc.png)

Finally, [Roc Zulip](https://roc.zulipchat.com/) has always been a welcoming place for beginners, and there are plenty of friendly people there who are happy to help you get into the language. Come [say hi in the #introductions channel](https://roc.zulipchat.com/#narrow/stream/387892-1-Introductions/topic/introductions)!

The next release after 0.1.0 will most likely be 0.1.1, with bugfixes and performance improvements based on issues people have already reported on 0.1.0. (It will not take eight years to ship. Most likely sometime in December 2026.) In the meantime, there are automatically-published [nightly releases](https://github.com/roc-lang/nightlies/releases) if you want to try the latest compiler built from the previous day's `main`.

After that, here are some things we're exploring for 2027 and beyond:

- Concurrency primitives in the standard library
- Improved test output, as well as support for simulating effects (and testing real effects) and property-based testing out-the-box
- A built-in debugger (in addition to the DWARF debug info we already emit for third-party debuggers to use)
- Features inspired by theorem provers for additional ways to verify Roc programs
- Improving build times for cold builds and optimized builds. (Minimizing development rebuild times was the priority for 0.1.0, since that's the most common feedback loop.)

It's taken a long time to get this foundation in place, but 0.1.0 is just the beginning for Roc!