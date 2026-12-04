Transcript of **one of the most important tech talks ever given for Pascal: **What could the Pascal language look like in 2030?

*Watch or read David's talk from EKON 2026 on the **current state** of Object Pascal, our **vision,** and a **call to action **to keep it relevant for the future of software development.*

*Dave Millington · *[*EKON 2026*](https://entwickler-konferenz.de/program-eng/?ref=blogs.remobjects.com)* · RemObjects  
Text has been lightly edited for clarity. *[*Watch the original here*](https://www.youtube.com/watch?v=P_mHggIp91U&ref=blogs.remobjects.com)*. We’d love to hear your feedback on our *[*forum*](https://talk.remobjects.com/?ref=blogs.remobjects.com) *or at support@remobjects.com!*

## Introduction

Thanks for coming. I'm Dave Millington. I work at RemObjects, and we want to look at a potential vision for Pascal, starting with where it is now and what it could be in a few years' time. We have a lot to get through. This deck has the most slides of any I have ever put together, and we have an hour.

And I hope that you will find it challenging, but inspirational and hopeful.

![We will not change the language](https://blogs.remobjects.com/content/images/2026/12/slide-002-click-00.webp)

> We will not change the language, because Pascal has proven to have all of the characteristics it needs.

This is a statement that I read a few weeks ago. I was wondering if we just have a straw poll. There are three major Pascals: There's RemObjects Oxygene that I work on, Free Pascal, and Delphi.

Who thinks that Oxygene, or someone from or related in any way to Oxygene, said this? *[no apparent votes]*

Who reckons that someone from Free Pascal said this? Two, three, four. *[counting votes]*

Who reckons someone from Delphi said this? Okay, that's 12 or something. *[by recollection, a clear majority of the votes]*

It was in fact someone associated with **Free Pascal.**

![We will not change the language](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-002-click-02.webp)

I'm avoiding all names here because I want to talk about the culture of Pascal. I do not want to ever mention any individual.

But this statement, 'We will *not* change the language, because Pascal has proven to have all the characteristics it needs,' I read a few weeks ago in the [general roadmap for Free Pascal and Lazarus from 2024.](https://web.archive.org/web/20260413011111/https://www.blaisepascalmagazine.eu/general-roadmap-for-freepascal-and-lazarus/)

Now, this talk looks at every Pascal, including Delphi, Free Pascal, and Oxygene, where they are today and where Pascal could go. It's not really about any of them specifically. It's about Pascal in general.

![This talk looks at every Pascal: Delphi, Free Pascal, Oxygene. — Where each is today, and where Pascal could go.](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-003-click-02.webp)

And to tell you where this is going, at RemObjects, we think that the principles, the characteristics behind a language can be timeless and they can be wise, but that doesn't mean that the current answers in that language are the final answers.

![Why quote this sentence?](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-004-click-02.webp)

Now, I'm quoting that sentence not because of which of the Pascals it's about, but because of the question it poses, which is that: if Pascal has all the characteristics it needs, then needs *for what?*

## Another community: Haskell

And Pascal is not the only programming community asking.

In fact, right now there are several programming communities facing their own questions. I'm not even going to get into what's going on in C++ right now, but I'm going to go look at Haskell. Haskell, many of you will have heard of it. It's a functional programming language. It's slightly older than Delphi, but younger than Pascal itself.

![Haskell](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-005-click-01.webp)

It is extremely influential. Many of the concepts that you will have come across in other languages came from Haskell.

And in July this year, Avi Press, who was a member of the Haskell Foundation board and the Haskell committee, and who described himself as a 'huge fan' of Haskell, describing it as, and this is a massive quote, 'undeniably the most important programming language in my life,' wrote the following about stopping using Haskell.

![Haskell](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-006-click-00.webp)

He began [a blog](https://avi.press/posts/2026-07-10-after-7-years-in-production-scarf-has-reluctantly-moved-away-from-haskell.html?ref=blogs.remobjects.com) with, 'This is a hard post to write,' and 'I prefer to build and promote,' but that he 'cares about Haskell enough to be honest about why Scarf,' that's his company, he's the founder and CEO, 'has reluctantly moved away from it, and in the hopes that *sways people in the community to take this feedback seriously.'*

You know, when you read a blog like that, you're about to read something serious.

![Haskell (Avi Press)](https://blogs.remobjects.com/content/images/2026/12/slide-007-click-05.webp)

Let's see what he wrote. He wrote, of the Haskell ecosystem problem, his words, 'Haskell is in real danger.'

> Though plenty of people in the Haskell world who want Haskell to move faster, but net net, the progress of the Haskell toolchain ecosystem is not where I think it needs to be.

> I want Haskell to grow. I want it to matter.

> I want the things Haskell is good at to be part of the next era of software.

> But these things have to be a priority

he said.

> From what I can see, Haskell's growth looks modest at best compared to what is happening elsewhere. And directionally, the story is not hard to see. A lot of developer ecosystems are accelerating in the AI era, and Haskell does not feel like one of them.

This is a man who is deeply worried.

> The opportunity cost of this stagnation...

he is not pulling words,

> has never been higher.

And then he ends,

> the answer is to make Haskell the best version of itself.

Now, I love this quote. 'I want Haskell to grow, and I want it to matter.' And I think that we, and certainly I and RemObjects are here today for the same reason about Pascal. We want it to grow, and we want it to matter.

![I want Haskell to grow.](https://blogs.remobjects.com/content/images/2026/12/slide-008-click-01.webp)

And the question that we've been thinking about is, **could we, the Pascal community, have a similar conversation?**

![Could we have this conversation?](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-009-click-01.webp)

The way he wrote it, I'm reading emotion into text, but I think he had a lot of love behind that post and quite a lot of grief. And, you know, his honesty is healthy, as it is in any community, and his love for it is what keeps him wanting growth, and the same for us. But we turn to the question, could we have the same conversation about Pascal?

Now, there is a new clear direction for Haskell after this, and remember that was written by someone very influential in their community, because just a couple of months later, about 10 days ago now, the Haskell Foundation responded with what they call a [technical vision](https://discourse.haskell.org/t/a-technical-vision-for-the-haskell-ecosystem/15078?ref=blogs.remobjects.com). It's not only technical, though. It talks about non-technical things, about onboarding and beginners. And they begin,

> we believe that Haskell is awesome and it can provide great value.

![Haskell: a Technical Vision](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-010-click-03.webp)

And then they talk about how it's good for humans, how it's good for reviewing. How there's no better language of human in the loop. And they've identified an answer here to the AI problem of how a language and its programmers belong in the era of AI. They have an answer.

They talk about beginners, how they want to change the onboarding experience, and they talk about the productivity vision. They talk about the iteration of Go, the debugging of C#, and the onboarding experience of Rust.

And they say they want to **build a reputation for Haskell as a modern language.** I love this.

And what I particularly love is I think that Haskell responded and is moving forward, and I think that is fantastic. Good for them.

And I asked, could we have a similar conversation about Pascal?

And I think that many people who have used Pascal have used it for a very long time. You know, we know it and we love it. So the question we need to ask is also, *what about growth?*

Growth of Pascal.

You see, growth comes from outside. It has to, by definition. It comes from other people who then join something, and then the number of people in general is larger, comes from outside.

![Haskell & Pascal](https://blogs.remobjects.com/content/images/2026/12/slide-011-click-01.webp)

What would make an outsider to our community -- all of us who have used Pascal for a long time -- what would make an outsider write a brand new app in Pascal?

I feel this is a key question.

Now look, asking these questions, I share that I feel a little nervous, and I want to point out that I think critique is very different from criticism.

![Growth](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-012-click-00.webp)

And Olaf Monien, who is an MVP, just a few days ago, encountered this. He wrote a blog post that, in his terms, was 'all real.' But that he then had to respond to, he said it 'caused quite a stir', and apparently also 'a few unhealthy blood pressure readings'.

Now look, I empathise. I empathise with the people responding there. They read something they didn't like.

And I empathise with Olaf, who wrote something not wanting a negative response, but something that he felt was real.

And it's very human. Both those responses are very human. Human to be defensive, and human to want to say things and move things forward. And I have a feeling that as Pascal may have gotten smaller, we might be a little more sensitive in how we react to things.

But Olaf [responded with something](https://web.archive.org/web/20261201160244/https://www.developer-experts.net/en/blog/einordnung-delphi-datenbanken) very wise, and I messaged him to ask if I could quote him. He doesn't know the contents of this talk. I'm not saying that he is behind this talk. I just messaged him and said, Mate, you responded really wisely. Can I quote you? And he said,

> We need to be careful in every area not to sit in a bubble and to forget to look at what is happening around us.

> Outside, a lot has changed in the last 10 years, whether in .NET, TypeScript, or languages like Go and Rust. We should look closely at what happens there instead of simply saying that [our Pascal] is better anyway, which is stay alert. Keep checking in our own development. What alternatives exist and whether they do something better.

Then he said that,

> it's an opportunity for [vendor] and for us as a community.

*[Wording adapted on the slides.]*

![Growth](https://blogs.remobjects.com/content/images/2026/12/slide-013-click-02.webp)

Look, I wrote earlier that honesty is healthy in any community and that love is what keeps us wanting growth, and I really believe both of those. And he wrote, 'We need to be careful not to sit in a bubble, that we should look carefully.' And he said two words that I really like, which are 'opportunity' and 'community.'

You see, I feel the Pascal community is very strong. Everyone knows each other, whichever Pascal we use.

And this talk does address problems before talking about solutions, but it does talk about solutions. And most of all, it is a talk about opportunity and community.

Now, I would not be here today if I did not believe in Pascal as a language, as a language I have used for a quarter of a century, and I love it. And I believe in Pascal, and both that it *can* grow and that it *should* grow.

## What does an outsider see?

![I would not be here today if I did not believe in Pascal, — and that it both can grow, and should grow.](https://blogs.remobjects.com/content/images/2026/12/slide-014-click-00.webp)

So I'm going to return to the question: what does an outsider see when they look at Pascal?

So I wanted to get some data, and I chose 11 other languages to compare against. For time, I won't list them all, but I looked at a bunch of mainstream ones. You know, C#, obviously very comparable to Delphi for obvious reasons. C++, probably the most powerful beast of a language out there today. Swift, you know, has Apple behind it, now open source, very modern and well known. Rust, probably the language that people are, in a sense, most excited about because of how it handles particular important problems. Go, which is light and modern and reminds me of Pascal in many ways. And that includes some really big companies and open source.

![Let's get solid data](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-015-click-03.webp)

Some niche languages. Zig, which is really high-salience language, and I'll get to that in a moment, but one that people often hear about and know about even though almost no one uses it. It gets people excited. Nim, which is very under the radar, but it's a very Pascal-like language. It's been strongly inspired by the whole Pascal, Modula, Oberon history and by Niklaus Wirth. It's a very interesting language. And D, which is pre-Rust competitor to C++

And some legacy languages, but all of which still have updates. They're all still used. Ada, which I really didn't know much about before this talk, but is quite Pascal-like, and it's used for safety-critical systems. It's really commonly used in the defense industry. You have to get your code right in the defense industry. COBOL, of course, which is very old from 1959, and Fortran, which I think is the world's oldest still used language today. It still is used, in fact, by some Python libraries.

I thought we can get some data against all of these, but I want to see what we're really looking for, because data on its own is useless.

![What are we actually looking for?](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-016-click-01.webp)

You need to interpret data and you need to have a framework for what you're looking at. And we wanted to find out a few things.

Are people actually writing software with these languages?

Is there momentum in the community? Because you can have a mature old language that is just fairly static and it's healthy, but it might not have an upwards trajectory. It might not have momentum forward.

Reputation. What do people think when Pascal is mentioned?

And salience. And this is an important one. When someone thinks about programming languages, is Pascal one that they remember? Okay, are people aware that Pascal is around? Now I think of Swift here because everyone has their own tastes and preferences with programming. I'm not a particular fan of Swift, but I *know that it exists,* and that's the question we're asking about Pascal.

And I think salience is the one that really matters because it is *more important to be remembered at all than to be forgotten.*

![Salience](https://blogs.remobjects.com/content/images/2026/12/slide-017-click-00.webp)

Now, two nights ago, it takes me a long time to travel here, I stopped over before catching the plane, and the evening before catching the plane, I had a beer with a friend who is a very experienced developer. I told him I was coming here and I was giving a few talks, and he asked what language, and I said Pascal, and he said, Oh, I'd forgotten that exists.

And I told him that I had a slide saying that it is more important to be remembered at all than to be forgotten.

![Salience](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-018-click-00.webp)

Salience means, is a language used for new things, you know, where other languages are. So if someone writes a new syntax highlighter, do they put Pascal in it because they know that Pascal exists? Okay, they might not use Pascal. But they know Pascal is there, so they will add Pascal to their new syntax highlighter.

And support for something is not the same as salience. Your presence is not the same as people actively adopting it or using it. Salience is the why. You see, if people forget that a language exists, they will never think of it when they start writing a new application.

Okay, you have to be remembered.

![What we'll see](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-019-click-00.webp)

So I'm going to look at a few things very quickly. Visibility, activity, analyzing GitHub, more activity, analyzing code tooling, and more on presence and salience. I'm going to go through this as fast as I can.

### Visibility: TIOBE (and why we should stop using it!)

![Data: visibility (TIOBE)](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-021-click-00.webp)

Mostly I want to start with TIOBE because it's commonly quoted. This is their historical data on Object Pascal. In 2001, they say it was the 35th most used language that they measured. I'm highly skeptical of this because 2001 is when Delphi and Pascal was on a real high. You know, why is it less used in 2001 than in 2006? I'm skeptical of this. I don't know, of course, but it doesn't quite make sense.

![Data: visibility (TIOBE)](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-024-click-00.webp)

And then you look at a bunch of their other data. This is the most recent data that I got of theirs, and there are a few oddities. Visual Basic is number nine. Okay, maybe. Scratch, which is a children's programming language, is still well ahead of Pascal, and I'm glad kids are learning programming, but is it really that much more popular than Pascal, a child's programming language that I have never actually seen? I just know exists.

![Is TIOBE a good measure?](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-025-click-00.webp)

Yet Kotlin. Okay, Google's sanctioned Android language. The one that all Android apps are built in is down at number 33 with under half a percent. I am skeptical here. And TypeScript is down at number 41. I am skeptical that this data matches reality. And I'm going to show you TypeScript and Kotlin alone in a moment, but I fully believe that TIOBE is very hard to connect with reality

And I want to ask you, we just collectively stop looking at TIOBE.

### Activity

![GitHub: top 70 languages (2026 Q2)](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-026-click-00.webp)

Let's look at something else like GitHub. This chart is obviously in small text and is not meant to read, but these are the top 70 languages of the second quarter 2026, and you will see that I have coloured by the same languages that I mentioned earlier. A lot of the mainstream ones are up here. You can see C++, for example, number five.

Interestingly, TypeScript, which is number 41 on TIOBE, is the third most common language according to GitHub. That makes more sense. A few other interesting ones: Haskell, the language that we were looking at earlier, is sort of way down here at number 47. Pascal is down here at number 43. Fortran up here at number 31. And there are some numbers here *[developer counts shown beside the language rankings]*. So this is what GitHub automatically analyzes languages, and it's not necessarily fully accurate.

It also looks at number of developers, and it tries to cut out bots and spam, and it tries to give what it represents as the number of developers. So what we're looking at here with Fortran, for example, is that in Q2 this year, over that whole three-month period, GitHub counted 49,955 developers contributing or writing open source, making commits to Fortran code. 50,000, roughly.

Yet in the same period, it's counted 21,409 Pascal developers contributing to open source code in Q2.

I am uncomfortable with this.

I don't like this in a language that I want to use and I want others to use and that I want to grow and that I want to be strong. I don't like this.

Now that one about Fortran really stuck out to me, and I'm aware that I may be slightly a language snob and that snobbishness is awful and I should respect all languages, and Fortran is a language to respect because it was foundational.

It is also a language *from 1957* that, yes, is still used today, but is not really a modern language.

And when I see numbers like this from GitHub, I wonder what's going on. Just as I questioned TIOBE, I decided I want to question GitHub.

#### Fortran and Pascal

So I'm going to go through this fast, but GitHub counts anyone who pushed to a repo containing the language, not just whether it was that language.

![Aside: Fortran above Pascal?](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-027-click-01.webp)

And so what you really want to do to analyze this is you want to look at every commit. Then you want to look at every file. Then you want to see what language that file is actually in. And this is a lot of data to analyze over GitHub, so I picked one day, and I picked Tuesday because I figured it is one of the most boring days of the week and should be therefore representative. People would just be at work on Tuesday, just doing their job. And sample a full 24 hour in UTC, so if it overlaps one day, you're in different time zones, it will at least come back to that time in that time zone. So it is still a representative 24 hour sample in whichever time zone it's in on a weekday. I found a day that's not a holiday in any major region except for India, exams were upcoming, so people might be studying rather than writing code. But other than that, I could not find that there's any reason students wouldn't be represented.

And so we check every commit to see whether it changed actual Fortran code or actual Pascal code. And we're not counting files that are not in the language. We're not counting other bundled code, like for example, LLVM has Fortran code with it. We're not counting merges, which double count.

We're not counting syncs that duplicate different repositories. We're not counting mirrors. We're trying to look at actual commits that actual human beings, as far as we can tell, have actually made to get a more accurate number of developers that actually changed Fortran or Pascal code that day. And this is me just trying to be diligent with numbers that I didn't like. These are the results.

On that single 24 hour period, there were 163 people committing actual Fortran code and 82 committing actual Pascal code, roughly two to one balance.

![Aside: Fortran above Pascal?](https://blogs.remobjects.com/content/images/2026/12/slide-028-click-00.webp)

You were one of them *[speaking to an audience member]* because I looked at an awful lot of the commits. You happened to have two accounts.

And, yeah, I looked at this to try and see whether I could trust this. I'm not promising, because I'm human, but I wanted to see.

I also asked Codex. That was me arguing with Claude, and you know what it's like with an AI when you ask it to analyze stuff and rerun scripts and say, okay, well, look, what if you look at it in this way or the other way and re-download this data and then look at this and analyze it this way and so forth. I thought a good control would be just to ask Codex for a one-shot.

You've a completely independent question, did not give it the same data, just gave it the same task. Same rules: find the number of developers and ignore merges and mirrors and deleted repositories and that kind of thing. To start with GitHub's Innovation Graph, start with the ones that GitHub guessed was probably, you know, a language or other, and then just winnow down from there.

![Aside: Fortran above Pascal?](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-029-click-01.webp)

It's a huge amount of data, but we can still do it. Here's a screenshot.

For the same day, it came up with 151 Fortran developers and Pascal on 80.

So it's not the same number, but it's very close to the same proportion, as well as the same small number.

As a bit of an aside, you might wonder what these people were writing.

![Aside: what were they writing?](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-030-click-00.webp)

A lot of the Fortran people were research institutes or national laboratories, whereas Pascal was extremely varied, and I think that's a really healthy thing for Pascal. A lot of it was really community-driven as well, as I suppose you would expect for open source code. We saw people committing to Free Pascal and Lazarus. I saw you, *[speaking to the same audience member]* as I mentioned. There were JavaScript engines. There were various graphics APIs. There were all sorts of things, and I really liked the spread that people were using Pascal for, which I think is really healthy.

But I didn't like the result.

### GitHub Innovation Graph

So I want to look more at GitHub's Innovation Graph, and I think we need to question all the data, and we saw that with Fortran. Look, there are all sorts of ways to question this kind of thing.

Is GitHub used by Pascal developers? And the excuse is, well, no, they all use Subversion instead. And I was okay with that in 2016... 2026, I don't know.

Do they use other Git repositories? Well, yes, of course they do, things like GitLab. But GitHub is the world's main one, and if you're going to go somewhere for data, that seems hopefully representative.

Is it a good measurement? Well, there are all sorts of qualifications to that. GitHub excludes when it thinks there are less than 100 developers in a particular country for a particular language, and it does automatic classification for languages. I don't know how accurate that is. It might be much better to count the actual files, as I did for one whole day, but I cannot do that for a year or several years.

So I don't have that data. What I just do have is what GitHub makes available. You know, is there a lot of non-open source code? And of course there is, but there is for other languages as well.

![GitHub's Innovation Graph](https://blogs.remobjects.com/content/images/2026/12/slide-032-click-00.webp)

You can always dig further, and I think the way I want to put this is that data is just what it is. Trying to read more into it than is there, you make a mistake.

And that when I encounter data and I try to analyze it, I always feel a little lost because there's always so much further to go in understanding something. But I want to understand where Pascal is, and so this is sort of sharing a journey, not trying to make a claim. Everything here in this talk is like that.

![GitHub's Innovation Graph](https://blogs.remobjects.com/content/images/2026/12/slide-032-click-05.webp)

But GitHub has other things.

There's the momentum of growth. Now, this is a positive one. The number of Pascal developers went up 50%. That's fantastic. And so that is a good indicator of momentum. You can look at that quantitatively rather than as a percent, and you can see that a language like C++ grew immensely. Over half a million developers since Q1 2020. And some of the others like Rust, which show up as growing 900% or so, grew by 260,000 developers.

So the percentage as momentum versus your actual numbers are different. But Pascal grew in that time, and I like that.

![Activity: momentum of growth — Momentum](https://blogs.remobjects.com/content/images/2026/12/slide-033-click-00.webp)

And you can also look at the reach of where Pascal is. So for all of those languages that we were looking at, this is a world map where GitHub thinks there are over 100 developers committing code in that language. Pascal is about there in the middle. And you can see it's strong in the Americas and Europe, pretty much everywhere except Africa.

### Tooling: Where is Pascal support being added?

![VS Code](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-038-click-00.webp)

![Tooling: VS Code](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-039-click-00.webp)

But I also want to look at tooling to see in the outside world where Pascal support is being added. So let's look at Visual Studio Code, for example, at the extensions. Okay, this is really rough, but it's a sort of rough, very rough go at how many people tried using a language using Visual Studio Code. Again, you can question this. Lazarus comes with its own IDE. Delphi comes with its own IDE. Oxygene comes with its own IDE. Why Visual Studio Code? Well, lots of people use it, and that's about as good as you can get with the data, but it doesn't really mean anything. But it's actually quite strong. There's been almost half a million downloads of the most popular Pascal extension, about 44,000 a year, which is a decent number of developers.

Or popular syntax highlighters. And I thought this was going to be one of the most interesting points because it shows whether we are remembered or whether we are forgotten.

![Syntax highlighters](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-040-click-00.webp)

Because syntax highlighters are maintained by people *outside* the language. If you have a syntax highlighter written in JavaScript or Python, they are a JavaScript or Python person. Do they remember Pascal?

![Tooling: syntax highlighters](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-041-click-02.webp)

And I tested a bunch of the popular syntax highlighters to see what kind of language features they supported that we could put against a particular date, like strict private from 2005, or reference to to a method, or multiline strings.

And you can see that a lot of them, not all, support some of the older syntax, but as the syntax gets newer and newer, fewer and fewer of the well-known syntax highlighters support it. And the question that we wondered is, Pascal is clearly present in all these places, but is it up to date? Is it current in all of these places?

And what does that mean about memory?

![GitHub doesn't support D2005 syntax?!](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-042-click-00.webp)

The one that stood out to me is whether GitHub supports Delphi 2005 syntax, and I thought this cannot possibly be true that it does not. So I went and found a very popular and very good Pascal library and found some Delphi 2005 syntax in it, and it's not highlighted.

### Anecdotal: Recent projects where I’d hope to see Pascal

![Anecdotal projects](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-046-click-00.webp)

And then there's the anecdotal. So there are a few recent projects where I had wanted to find Pascal. This is completely anecdotal, okay? The rest of it, we're trying to do fairly comprehensive surveys within the limits of whatever place I looked. But these are completely anecdotal.

Ghostty. It's a terminal app, but it's become a terminal emulator library that's got a lot of attention. It's increasingly widely used. There's language bindings, and, you know, there's all sorts of stuff there, including something called MoonBit, which I've never heard of.

But what's *not* there is Pascal.

gpu-lexer. I found this really interesting because I find, you know, shaders and writing on the GPU is very interesting, and they trained something to syntax highlight on a GPU. And I found this fascinating.

It highlights 98 different languages, and *Pascal isn't one of them*.

An AI coding model. Now we write CodeBot for Delphi, which has a whole bunch of... in it to try to help upskill and help people learn Delphi, because the idea is that if you're a company and you have had trouble hiring Delphi developers, you can use CodeBot and use its tutoring system to help your people get up to date. So we keep a close eye on all new models.

It has a coding benchmark that covers 33 languages, and Pascal *is not one of them*.

![Presence: libghostty — libghostty](https://blogs.remobjects.com/content/images/2026/12/slide-047-click-01.webp)

And so I wonder, what would an outsider see looking at Pascal?

![The data](https://blogs.remobjects.com/content/images/2026/12/slide-050-click-00.webp)

![Recap](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-051-click-00.webp)

There's a recap here that Pascal is at number 43 on GitHub, but it is growing, okay, by 50%, which is decent. But the syntax highlighters, which I think are maintained by outside the community, didn't show much sort of up-to-dateness. And the completely anecdotal stuff, which are just, you know, things I found interesting, and it wasn't there.

## Why is Pascal where it is?

![Pascal is used: it’s #43 on GitHub and their numbers are growing. — It also seems far less used than I had hoped to prove.](https://blogs.remobjects.com/content/images/2026/12/slide-052-click-01.webp)

We know that Pascal is used, and we can see just from the enormously wide variety of projects on GitHub how widely used, but it's far less used than I had hoped to prove before we began analyzing this. So whatever you make of this, we need to ask, *why is Pascal where it is?*

And I want to return to this question.

From the Haskell community, the answer is to make Haskell the best version of itself.

![The answer is to make Haskell the best version of itself.](https://blogs.remobjects.com/content/images/2026/12/slide-053-click-01.webp)

So how can we make Pascal the best version of itself?

## Language design

![Language design](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-056-click-01.webp)

I want to look for a moment at language design. My view of language design is that it is about solving problems, and that every decade, and this is obviously enormously broad, 'decade', but we collectively as an industry find new things that we think the compiler can handle, things that the programmers used to do and that now you make a compiler do.

And there is a very long history of this. But effectively, that *language design is the ongoing transfer of responsibility.* From the programmer to the compiler.

A couple of examples where Pascal was really strong:

So in the 1970s, data organization. In that era, coming out of the 60s, data was roughly raw memory. You often worked out what was where, what was located where by hand.

![Language design is a transfer of responsibility](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-057-click-01.webp)

And so Pascal came in with records and strong typing, and it led the industry here in 1970 with the compiler handling layout and offsets and field locations. Something that a person could perfectly well do by hand, often on paper, and move it to the compiler.

![Language design is a transfer of responsibility](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-058-click-01.webp)

Goto, or spaghetti code. People had a lot of code that was just written with lots of jumps. And so again, Pascal had a solution to that. Niklaus Wirth really, you know, wanted to solve this problem, brought in structured programming. Again, 1970, you still jump, but the compiler generates the jumps for you. You don't manage control flow by hand.

![Language design is a transfer of responsibility](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-060-click-01.webp)

In the 1980s, we had a problem, which was modeling data along with its behavior. And we used to have what are effectively records or structs, and then have flat methods, or you might have tables of function pointers that you dispatched through.

You can write this by hand, but our solution was object orientation. Classes define behavior, and you subclass. You have deduplication of code rather than trying to copy code to work on something similar. Polymorphism is the compiler making the dispatch work correctly. Objects: the association of data with its behavior.

We shifted something you could write manually to the compiler through a new way of modeling the language.

![Language design is a transfer of responsibility](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-061-click-01.webp)

Now all of these can be achieved without language support, but it's a lot easier with the compiler handling it.

And this is the history of language design.

### Even if something can be done, that doesn't mean the language has a good solution

There's another principle to come out of this, which is that just because you can do something in a language, even if it requires complex code, that is *not evidence that the language has a good solution to that problem.*

You can do something, but that doesn't mean the language has a good solution to the problem.

### Solutions already exist

The other thing that's interesting is that by the time we become aware of what these industry problems are, solutions already exist.

So we moved collectively to object-oriented programming languages in the 80s, but that was 20 years - it was in the 60s that object orientation was invented. By the time we became aware of it as a problem that we needed to help programmers with, we already knew the answer.

And became applied - you know, you can trace this across many programming languages, not collectively in the 1980s. You might talk about Smalltalk starting in the 70s, perhaps. You might do all sorts of things. There's always a progression and a gradient.

![Language design: other principles](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-062-click-01.webp)

But the point is, by the time we become aware of these problems, we know the solutions already. It's very rare we need to invent an answer.

### Library vs Language

![Language design: a library is not an answer](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-063-click-00.webp)

The next thing is that libraries are not an answer. A library can prototype behavior. But it's not a replacement for the language enabling that behavior, or more specifically, *a language enables libraries,* not the other way around.

![Language design: a library is not an answer](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-064-click-00.webp)

For example, string manipulation in C, that is a library area because you have your strcpy methods and so forth, whereas in Pascal you have string as a primary language type.

And Pascal has followed this itself with things like the property method event model, and it's documented why.

![Language design: a library is not an answer](https://blogs.remobjects.com/content/images/2026/12/slide-065-click-01.webp)

So libraries provide functionality using a language, but they don't replace the lack of language capabilities. It's the other way around. Languages enable you to write libraries.

### Some problems require the compiler's semantic info

The final thing is that some problems can't be solved at the library level because you need the semantic info that the compiler has.

![Language design: a library is not an answer](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-066-click-00.webp)

You can imagine, for example, trying to write a library that handled types. Pascal is a strongly typed language. You'd get lots of runtime errors, but you could never achieve what you can by putting it in the compiler itself.

### Simplicity vs complexity is a false dilemma

And so this means that balancing simplicity with complexity is a false dilemma. Keeping a language simple by omitting features is a false win because things that are complex remain complex.

![Language design: balancing simplicity with complexity is a false dilemma](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-067-click-04.webp)

And real simplicity in a language is by taking complex things and making them simple.

And I think that Pascal is a clear and readable and simple language, and that we should retain that simplicity by design. And its principles are that it takes difficult and complicated but real problems, and it turns them into understandable code.

## Languages and solutions

![Returning to: Language design](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-069-click-00.webp)

And so returning to language design, I want to look at the history of solving problems. And whether Pascal as a whole has a solution.

We looked at some of the early ones in this table: your control flow and your type confusion and memory layouts and so forth. And you can see that I put the three main Pascals here, and a lot of them solved something in the language.

![Does Pascal give a solution? (1970-1990s)](https://blogs.remobjects.com/content/images/2026/12/slide-070-click-00.webp)

One of the interesting ones is handwritten UI code, where Lazarus and Delphi have fantastic solutions. The Pascal that I work on today did not, and that's a problem from the *1990s* that was not solved right now. We are fixing that. We have looked at this and thought we need to do something about it, and we have a bunch of prototype designers.

Freeing memory: your leaks and double frees. That's one that came in roughly at the end of the 90s, your Java in 1996 or .NET in 2001, 2002. There's partial support for that in Pascal with ref-counted interfaces and strings, but not for the vast majority of it. Programmers still do that manually.

![Does Pascal give a solution? (2000s-now)](https://blogs.remobjects.com/content/images/2026/12/slide-071-click-00.webp)

And then you look at your casts and copy-paste duplication. We solved that collectively with generics in the industry. Of course, Pascal has that.

A lot of multi-core stuff. There is a very famous [paper written by Herb Sutter of C++ fame back in 2005](https://queue.acm.org/doi/10.1145/1095408.1095421?ref=blogs.remobjects.com), who said, identified, as multi-core became stronger, we collectively, the industry, need new paradigms for expressing parallel programs.

2005.

And other languages brought that in in various ways. Go with its goroutines or async/await in C# or Python and JavaScript have different implementations. Pascal generally has libraries.

But then there are others like unit mixups. This is something Pascal should be able to solve because a unit, like seconds or milliseconds, is a kind of typing. And we have a strongly typed language. The thing is important. It's caused spacecraft to crash.

Null references, once identified as one of the biggest mistakes, is now solved with nullables and non-nullable types.

Contracts is coming in C++26, but it has a long history, and it's a way of enforcing invariants, again a way to make sure your code is correct.

And the biggest industry problem that we have right now is safety. Compiler-managed tracking of ownership and references to make code secure. That is the biggest problem that we have as an industry right now.

![Does Pascal give a solution? (2000s-now)](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-071-click-01.webp)

And what I want to look at here is that you may or may not agree with the entries in this table. For example, maybe units are too minor. I think that because it caused a spacecraft to crash and someone like Microsoft adds a solution in one of their languages is worthwhile, but you can validly disagree. As I said, this is a journey, not a map.

But I come up with this as a picture, and I think about things like async await, which has been in JavaScript and Python for, what, nine and eleven years respectively, enormously influential languages. If people come to Pascal, they will very likely have used them. They expect a model of programming. They're going to hit Pascal and it won't exist.

And I ask, *what would make an outsider to our community write a new app in Pascal?*

![Does Pascal give a solution? (2000s-now)](https://blogs.remobjects.com/content/images/2026/12/slide-071-click-02.webp)

Well, I mentioned I would talk problems before I talk solutions.

I find this a little depressing, and this is an awkward question to ask, but I think it's an important question to ask.

## Things are changing!

I do think that things are changing.

Now, there's been a lot of community effort in Pascal to come up with new ideas and push for things in the language. One of the earliest ones I found was from 2007. But there's a whole heap of really interesting things. This covers 2007 to 2024, which is a long range of time.

![Community movement, 2007–2024](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-074-click-00.webp)

There's a Pascal that I had never heard of called PascalABC, which is for .NET and has a whole bunch of really interesting things, tuples and lambdas and LINQ-style sequences.

There's a Free Pascal fork from 2016, which I wasn't aware of, that introduces smart pointers and nullable types.

There's Quartex, which is Object Pascal for the web, along with Delphi Web Script. But DWScript, as far as I understand, also brings in contracts and other things like that.

There's something called NitroPascal, which avoids things like your interface and implementation and deals with imports and exports instead.

All these are really interesting, and this is a huge span of time up until 2024.

But what's really interesting is that starting in 2025, there are *just as many* other efforts to bring in new ideas for Pascal.

![Community movement, 2025–2026](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-075-click-00.webp)

There was a Free Pascal Unleashed, which I think *[speaking to an audience member]* you mentioned to me just before the talk, which adds async and await, and pattern matching and tuples and string interpolation.

Jarrod Davis of tinyBigGAMES has about four or so different languages that he's experimenting with, of extending Pascal in various ways, whether it's compatibility with other languages or its language features.

There's something called Kylix, which is Chinese and probably has a trademark problem. It's unrelated to Borland's, but it is a really interesting web page. It brings in pattern matching and lambdas and a map type, an inbuilt map type, which I think really builds on Pascal's typing, the inbuilt ideas of strings and sets. Maps are something we find really valuable, and it builds one in

Paul McGee in Australia has a couple, actually. If you keep an eye on the ADUG user groups, he's really active there with ideas.

![Community movement, year by year](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-077-click-00.webp)

And what's really interesting is that you see this huge spike. And I thought to myself when I originally saw this before I graphed this out, okay, I thought to myself, sure, I see a spike. Is it actually real? Am I seeing this because, you know, I and we are worried about Pascal and I'm just looking for something and feeling hopeful, or is it genuine? Is it genuine movement? And I think it is genuine.

And the other criticism, of course, is, is it AI, and therefore should we ignore it?

And yes, a lot of these projects show signs that people are using AI to build it.

![The community solutions](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-078-click-02.webp)

But I don't think that disqualifies it because I view AI as a tool for empowerment. Compilers are not easy to work on. People don't have the time. And I think that AI lets people build things that they wanted to build. And if I see a spike like this, and I see that AI is used to do it, then I see that perhaps people have an area where they had gaps and now they feel empowered to take their worries about that and actually build something positive out of it. AI empowers people in that sense.

I also quoted Free Pascal. Now, I am an outsider to Free Pascal. I don't know it very well, but I quoted their roadmap before: 'We will not change the language.' And the most recent download, official download of Free Pascal that I can find is 3.2.2 on their website from either 2021 or 2022. It doesn't give the view to an outsider of a particularly active project, which is worrying to me because I like and respect Free Pascal, and I want it to grow.

![Free Pascal: movement inside the project](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-079-click-00.webp)

Yet there's a bunch of stuff in various branches, especially in the development branch, that simply hasn't been released in an official build. And this seems to me to directly contrast the roadmap statement.

The other interesting thing is that I have perhaps been a bit harsh on that roadmap statement because I'm looking at the language. That statement that I quoted was the 26th item out of 26, and the other 25 are mostly about other things, Lazarus in the browser and a UI framework.

Now, they are not the language. And I think the language is important because the language that enables libraries is the language that you use. The language is the core. So I'm not counting those other 25 items, but those other 25 items are really innovative and really interesting. This is clearly a lot of movement somewhere in Free Pascal, and I think that really needs to be applauded.

## How to Build a Renaissance

And to me, I think a lot about renaissances. You see, for me personally, I felt that Pascal was kind of in a renaissance sort of post-2011. I personally at least was feeling really excited. And I looked back at my own history of what I had done, and, you know, I was posting about various graphics techniques in 2011. I was talking about different UI libraries and things you could achieve.

![How to get a renaissance](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-083-click-00.webp)

I wrote a FireMonkey client for DWS as - like a server that they did. I started writing the plugins that eventually became part of Delphi. And what struck me is that there's a delay because I sort of saw a bunch of movement in the language, but it took me a few years before I started really getting excited about the language, and I started doing stuff in it.

And I can track all the stuff I was doing, and I remember my excitement and my interest.

![How to get a renaissance](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-084-click-00.webp)

And I think this shows that excitement takes time and work to build. You have to build things, and you have to build the right things, and they have to be exciting and impactful things, and it takes time and dedication, and people have to use them, and people have to come to know about them and have to appreciate them, and it can take years, and then suddenly you find that there are all these people who are excited.

But it doesn't just happen overnight. You have to do it consistently.

And my feeling is that if we want to look at where Pascal is going to be at 2030, and if we want it to grow. Then, 2030 is really only about three years away. It's November 2026 now. 2027, 28, 29, and then we're going to have it. So we should build out Pascal, and we should do it now.

## What other languages are doing

So I want to look at what other languages are doing, because again, it's very rare that we need to invent an answer. So I want to have some kind of speculative things about how other concepts from other languages could look in Pascal.

![Other languages have answers](https://blogs.remobjects.com/content/images/2026/12/slide-086-click-00.webp)

![Other languages have answers: concurrency (Swift)](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-087-click-00.webp)

Concurrency, for example. Swift has actors, but they also have disallowed parallel access within tasks. Now, for Pascal, we could do something very similar, I think, and I have some code there with a parallel for loop where you have input with a item, your ticket that is accessed in parallel. If you try to write to it, it would just be a compiler error, compiler detected compiler error, and that's more on the later slide.

![Other languages have answers: flow typing (Kotlin)](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-088-click-00.webp)

Or, for example, flow typing in Kotlin. Now, Kotlin does something very interesting where it will check a type, and then if a variable is of a particular type, you can access it later as though it is of that type without casting it.

Now, I'm not completely certain that's very Pascalish, but people love it. Something I found interesting learning Oxygene is that it has two solutions to this. It has 'if is'. As you can see here, you write if something is of a particular type, declaring a new name for it, then you can use it straight away. It's not the same as Kotlin because Kotlin lets you use the same identifier, but it's the same concept.

Or soft interfaces, where if a class simply declares the right things, you can treat it as though it is of a particular type. Again, Kotlin-like, but not exactly what Kotlin does.

![Other languages have answers: generators (Python)](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-089-click-00.webp)

Generators are really big in Python. A generator yields a value and execution will resume at that point. And this is a little difficult to wrap your head around if you're used to simple returning, because a method will then resume from halfway through where it was.

Now this is something that you can use today! Here, for example, where you have a for loop and you can yield it, and then you will have that code resume at that point next time you call it. It doesn't start again from scratch.

![Other languages have answers: performance in the language (Mojo)](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-091-click-00.webp)

![Other languages have answers: errors as values (Gleam)](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-092-click-00.webp)

Mojo, which is a Python-like language made by Chris Lattner, who designed Swift, has inbuilt SIMD. Okay, Delphi is going in this direction as well through its LLVM and its optimization. Oxygene does as well. We have really high performance, and we've been looking at should we add SIMD types.

Errors as values in Gleam. This ties into the table, by the way, with safety. You know, what would that look like in Pascal? There is no Pascal that can do this today, but you could *[create]* something. So this is where you have a result that a call has to handle, so instead of throwing an exception, you can have a result or another type, which is often used to carry an error.

And so you force handling errors. So you might define a particular result that has either the result you want or an error, and then you're forced to handle it. And I think this is speculative code of how that could look very Pascalish. So you get the result as you normally would, and then you have a case statement of what is it. It might be an integer or a string, and then you cast it.

Now, in Oxygene, you can do case type of already, but you cannot get access internally without casting. Okay, but Pascal could if we built it out.

These are all sort of just ideas, and I want to go through these quickly, but the point here is that other languages have answers to all these problems, and that they can map to Pascalish syntax quite well and quite easily. All of them can look like Pascal.

And then I return to Haskell because I think that their attitude shows something. The same person who wrote with such grief about quitting Haskell wrote -- there's a long quote, and I'm going to pick out bits of it -- but that Haskell should be, in his view, unusually well positioned to be relevant to both AI-enabled engineers and agents. He's worried about AI, and he talks about type safety as a huge advantage, which is spot on for Pascal.

![Other languages have answers: Haskell](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-093-click-00.webp)

And he talks about how agents have different bottlenecks. They're cheaper at generating code and expensive when blocked. They benefit from fast feedback and examples and errors.

And he says that if Haskell wants to be great in the AI era, it needs to optimize for that world on purpose. And he's looking at what characteristics make his language the language that he loves. And he's finding existing patterns in that language, existing strengths, and he's building for the world that he can foresee coming, building on those strengths.

![Other languages have answers](https://blogs.remobjects.com/content/images/2026/12/slide-094-click-04.webp)

You see, I come back to this quote: Let's erase 'that we will not change the language.' But the interesting thing is that Pascal has proven to have all the characteristics it needs, because Pascal does have the characteristics it needs. Pascal is a really powerful language in its concepts, in the way it is designed. It is very clear. It is very readable. It can make complex things simple.

It can give very good error messages. It can be very good for AI agents to write. It has strong typing, which is increasingly becoming immensely useful with AI especially. It has the characteristics it needs. And all those set up Pascal, we think, to move ahead and to answer all the things that we can see coming in the industry. Also, other Pascals have answers.

![Other languages have answers: so do other Pascals](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-095-click-00.webp)

And this is another slide on many of those same experimental Pascals that we see out there.

I have spoken to a lot of people preparing those talks, including two of the people on this slide. But all of these Pascals show modern concepts which answer the problems that have arisen since the 2000s, the industry problems that collectively the industry is moving away from putting on the programmer to putting on the compiler, and they show all of them.

That there are ways to do this in Pascal, in a very Pascal-like way.

## Oxygene shows what is possible

I also think that Oxygene shows what is possible, and I was uncertain how to present this slide because, of course, this is a RemObjects talk, and therefore I'm representing the company.

And we spoke about this, and we are not marketing; we are trying to express worry.

And we thought there are two ways we can approach the things, for example, that Oxygene can do: the *competitive* and the *inspirational.*

And we think that it is much better to be one of those Pascals that can show what is possible.

![Other Pascals: Oxygene shows what is possible](https://blogs.remobjects.com/content/images/2026/12/slide-096-click-03.webp)

You know, the Pascal community is really small. We saw, what, 21,000 people committing to open source code on GitHub in one quarter this year. That is obviously not nothing. There must be many more programmers than that out there, including in commercial code bases, but it's not gigantic.

And we don't think that within the ecosystem, sort of competitiveness inside is helpful in any sense.

So we think that we can demonstrate possibility here, and that we want to show again that Pascal can provide answers. We think this is a bit similar to our relationship with Embarcadero, where we're a tech partner. Now we can do things like link to the VCL and build VCL apps. And we position that as supportive, that we are taking the component model where people have always replaced and used different components inside Delphi, and that the toolchain is a different component, but you still need to use Embarcadero tech, and we still support Delphi, and that we just enable more.

![Oxygene shows what is possible](https://blogs.remobjects.com/content/images/2026/12/slide-097-click-02.webp)

It's an assurance that the code can meet tomorrow's problems, but using the code and the libraries and the vendors that you use today.

And we really want to offer cooperation. And we want to say that our tech is open to collaboration, and we really hope there is interest there. We'd welcome working together.

### Rust-style safety in Pascal

![Rust-style Safety in Oxygene Pascal (prototype)](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-098-click-00.webp)

I want to show an example of the kind of thing that we are doing that we want to use to try to inspire what is possible with Pascal, and that is Rust-style safety.

Now, Rust is answering the industry's problems right now because safety --  compiler-guaranteed safety -- compiler guarantees that you cannot use after free, compiler guarantees of ownership, compiler guarantees of all sorts of things in Rust, and that is why everyone is moving to it.

But it is a difficult language, a really difficult language. I find Rust very hard to write. And the fact that people are moving to it anyway really shows the need.

And I think that Pascal can apply these principles: It's rare that we need to invent an answer. We need to apply what we know today, and the industry knows. It knows how to build Rust.

We know what the algorithms are. We know how to track these things in a compiler. We also think about simplicity making complex things simple. So what if you could take the way that Rust is doing its things, its safety and its compiler analysis, and look at it and do a version two with a Pascal eye and make it more comprehensible to ordinary people like me?

![Rust-style Safety in Oxygene Pascal (prototype)](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-099-click-01.webp)

I could give an entire talk on Rust-style safety and what it enables: your liveness and ownership and usage and tracking access and whether something is mutable and whether threads are there and whether data is being written to something that a thread relies on while it is trying to access it, or memory bounds, or whether your code is able to free something because it is responsible for it, or whether you're going to end up with double frees, and all this kind of stuff that Rust does.

I'd love to give a talk on it, but it would be an entire talk on itself.

But we have a prototype, which I want to show you, which brings in Rust-style safety into Pascal, and I want to show you that this is possible in Pascal, in a Pascal feeling.

We actually had four keywords, and I've only put two on the slide because ownership is the one that Rust is most famous for, where in our prototype we have 'owns' for a variable and 'take'.

This is about representing responsibility for an object's lifetime and transferring responsibility. So, for example, in this code snippet, you might have 'var FBar', for example, the way you would, but you say 'owns var FBar'. It owns FBar. All of this is up in the air as a prototype. This has gone round many designs on paper before we even touched the compiler, and many designs in the compiler.

Then if you have a method that should be responsible for freeing something, our current syntax is that that method, you know, it's going to free something, *takes* an object. And you can track this in the compiler so that once something has been taken, you know what owns it, and you know that it has freed it, and you know that you cannot double free.

![Rust-style Safety in Oxygene Pascal (prototype)](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-100-click-00.webp)

So what I'm going to show you is a prototype, and I really want to qualify that because it will not ship. This isn't one of those prototypes that turns into something that you ship. It is a prototype that is an exploration. We want to inspire and see what is possible in Pascal, what can be put in Pascal in a modern way, and it won't ship as is.

What it might do is that it might be used for version two. We have another language called Myth where we are exploring what happens when AI is given a language it has no training on, and to see what makes a language innately good for an AI. And it turns out that this kind of thing, this kind of ownership and messages, is really valuable for AIs, and they love it.

So some form of this is probably going to go into our toolchain simply for that. But it's a prototype, and I would love to see this in Pascal.

So I want to show you a really simple demo, and this is a live demo, and I'm going to run our actual compiler here and see what happens. So I have some code here which simply accesses an object, a customer, and you can see it's pretty much untouched. You don't put any weird keywords in or anything. It's the same code that you always have, which is a good principle. You don't want to make people change stuff very much.

But if we're freeing something... Then we have to transfer ownership. Currently it takes that parameter and it owns it. And so here we have some code where we create a customer object and we say that it's owned, so we know the responsibility for freeing it. And we have an alias to it. We have another variable that points at the same thing. Okay, big opportunity for confusion and for double freeing there. And then we use it. You know, we do something to it, and then we free it. And we do something and we free it with different references to the same object. And then we do something again with the same object via the different reference than the one that was freed.

![Safety: use after handing over ownership](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-102-run-safety-use-after-move.webp)

So this is the kind of thing that Rust excels at. Now I'm building here, and it will take a few seconds, and you can see the prototype quality in the error messages. But it says here that we have some safety rules. You know, the transfer here is referring to this line, FreeCustomer. The transfer, you can see, it is taking customer. And so it says: *the transfer invalidates the future use of the alias Customer2.*

So it knows that customer has been taken and used here to be freed, and so that when you do something via the other alias is not valid anymore.

Here is another example with threading. So we use a parallel for loop, and we are writing to a shared value, the customer here, inside, you know, the four of these things, all writing to the customer.

This is a major problem. This is really unsafe code. Pascal today does not catch it. You can write it. You'll get in all sorts of a mess if you write code like this, and there's nothing stopping you, which is why Rust exists.

So let's see what happens if we run it here. You again will get prototype error messages. For example, there's a message saying that we have not fully built out anonymous methods yet.

![Safety: threads](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-105-run-safety-threading.webp)

But the second one there says there's a safety rule broken, that the mutation overlaps--it's a horrible term--a retained frozen observation. But it's saying that it has to be static because all these threads are reading from it. It has to be frozen; you're constant, read-only, and that you're mutating it, you're changing it, and it *won't let you write this code.*

And this shows, I think, what is possible.

### async/await

I want to go back to async/await very briefly. In that big table where we saw none, none, none, none, none, none, the prototype that I've just shown you addresses compiler-enforced safety.

There was another big one that I spoke about, which was your JavaScript and Python having async/await. And this one is really personal to me because I love async/await code. You know, threading is really hard, and I've written a lot of threaded code, and I particularly love async/await. And if you're not used to it, it is a different way of expressing parallel code that lets you reason about parallel code in an almost serial-like way.

We humans think about things in ordered steps very well, and that's why we can write single-threaded code very well. Async/await's power, in my view, is that it lets you express something really complex and error-prone like multithreaded code in a way that is easy to reason about.

And there's a thread here: easy to reason about is making something complex simple. Now, async/await is hard to read if you have never read it before, and it can be really confusing until you get it, and then it is simple. So I'm not saying that it is simple; it is perhaps simpler, but it is something that takes some understanding to become simple. But it is something I particularly like myself.

![async/await](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-106-run-main-method.webp)

And so we have here some async-await code, where we have our main method that is doing a bunch of stuff and sleeping and printing out messages, and you will see 'main:' and doing something.

And then you will see these other methods that are called, where it will do something asynchronously that is slow and await it and print out messages as it goes. And that slow calculation takes some time as it works. Now this is not traditional Pascal-style multithreaded code. But it's easier to read about because each one of these is simply a linear sequence. Yet it is going to happen in parallel, and I could give a whole talk about async-await as well, and this is my five-minute pitch on why it's such a fantastic feature.

And this works today. This is not a prototype compiler, and I can run that. And we all remember from university our threading demos where we saw lots of messages come in all at once from something similar. You have just seen the same thing run just there, with both the main method and the calculating asynchronous methods all coming in interleaved. In a completely different programming model, and that exists today and it works in Pascal.

And we feel that this is a kind of, we really want to inspire the Pascal community with this kind of thing.

### Oxygene as modernism

![Oxygene as Modernism](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-107-click-00.webp)

We try to pitch Oxygene as modernism because we have IDEs for Mac and Linux, for example, and has compatibility with many object models. You can use Cocoa code directly. There's no mapping. Same with all sorts of other things. You can do the same with Delphi. That's how you can create a VCL app.

And it has a lot of the critical language features that shift responsibility, but of course not all of them, because we are progressing, we are building.

We view this as a shape that we want people to be inspired by. The real question that we think is, can all the 20-year-old code that people have not just build today, but can it handle today's and tomorrow's problems?

Safety really worries me because of the legal frameworks around it that we're increasingly seeing, where critical infrastructure is increasingly becoming required to be written in a safe language.

How are we going to meet that with our 20-year-old code?

![Earth, the Linux IDE, with the FMX designer](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-108-click-00.webp)

Here are some screenshots, and I wish I had time to demo, but this is our Linux IDE, and you can design FireMonkey in it. If you happen to use Linux and write a Linux app, just do it on your Linux box. None of this sort of cross-operating system kind of thing. This is all still in prototype.

![Demo: Water, with the VCL designer](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-109-click-00.webp)

Some of it has landed in our developer branch just a couple of weeks ago. VCL, the same in Windows, still heavily in development, but again shows the way that we are trying to bridge different languages and different technologies, whether it's Cocoa or Delphi or anything else, trying to bridge them and connect them so that they can work. You can write C# code along with your Pascal code.

![Demo: Oxygene and C# components, in a Delphi app](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-110-click-00.webp)

If you have trouble hiring a Pascal developer, hire a C# one and just teach them Pascal on the way. I want to give this demo, but frankly it's there *[indicating screenshot on slide]*. This is a component written in C#, okay, and you can load it in a Delphi app.

## Salience: Reasons to choose

All of this is about bridging and about bringing modernity, because the real thing that we worry about is the memory, salience. It's more important to be remembered at all than be forgotten, and we want not just differentiation, something like about catching up. We need Pascal to have something special that makes it remembered and be thought of by all these other developers.

![Salience: reasons to choose](https://blogs.remobjects.com/content/images/2026/12/slide-111-click-01.webp)

What I've just shown you is not a pitch to you to use Oxygene; it's a pitch of the kind of things that we hope will be interesting to *other* developers to use Pascal as well.

![Salience: 2030's unique value](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-112-click-04.webp)

And salience is the unique value that makes you memorable, and we are wondering what is it going to be in three or four years' time. And I think a lot of this comes back to Pascal's strengths. Maybe a lot of it is the clarity of intent. You can write code and you can be certain that it really expresses what it should, that you can trust the language, that if an AI writes it, you can audit it.

It's very much like Haskell's own pitch about rapid design, AIs love fast iteration. Well, in the '90s, RAD was where Pascal was, but in 2030, what is the rapid application development equivalent? It's not going to be UIs; it's going to be something else, probably highly related to AI and fast iteration. What is going to be the equivalent that is really valuable to the whole dev ecosystem in 2030?

And it's easy to reason about, and this is why we love Rust-style safety, because we think we can bring some code that is easy to reason and think about complex things and make it simple.

## MVP program

We're opening Oxygene to MVPs. All you need to do is just be *inspired* by any of what you have just seen.

If you find *any* of that interesting for Pascal at all, just [join and become an MVP](https://www.remobjects.com/mvp/?ref=blogs.remobjects.com). You access everything, and our rule is this: you can talk about any Pascal, okay, if you end up as a RemObjects MVP and Delphi sells a thousand new copies, that is fantastic.

The rule that we want for our MVP program is this: that *you communicate outwards.*

![MVP program](https://blogs.remobjects.com/content/images/2026/12/slide-113-click-02.webp)

We are a small community. Let's be remembered, and the only way being remembered is going to happen is by people talking about it. And so if you're an MVP where the usual deal is that you blog about something or talk at conferences or whatever, our thing is you talk about Pascal and you talk outwards. That's all we want. [We want those numbers to go up, and we want Pascal to be remembered.](https://www.remobjects.com/mvp/?ref=blogs.remobjects.com)

And --

## Object Pascal Foundation

![Moving Pascal Forward](https://blogs.remobjects.com/content/images/size/w600/2026/12/slide-114-click-00.webp)

Completely independently of RemObjects, Jim McKeeth and I have been talking about some of the same problems. You might remember Jim used to be the developer advocate. Jim is a wise man, and he gave me a bunch of slides he wanted me to present, and I'm already 10 minutes over time, for which I apologize. But I knew I would run into trouble, and I picked out the single wisest thing that he has ever told me, I think.

And he said that

> What is good for any Pascal is good for all Pascals.

I think this is brilliant, and we love it. And he is starting, and he's been kind enough to let me speak about an Object Pascal foundation where this is its principle. It's not about any Pascal; it is about all Pascals.

Right now, you should email us if you have any interest, just on our personal emails. We don't even have the email set up at the domain, but there is a landing website.

![Object Pascal Foundation](https://blogs.remobjects.com/content/images/2026/12/slide-115-click-01.webp)

And the only thing about this is you don't have to be associated with any Pascal. You don't have to be an MVP or anything. The only thing is if you're interested in Pascal growing and living, and if you want to be part of an Object Pascal foundation, then email us.

## Pascal 2030: A Vision

And finally, I want to share a bit of a vision.

Because Haskell came out with a vision. One of their foundation members publicly left with an expression of real problems and grief, and they met that, and they came back with a vision for Haskell. And this is what I want for Pascal, and you'll forgive me if I'm a little poetic here, because I really care about Pascal.

But I think that we should have a Pascal that is known by the developer community and known and respected by the developer community. And I want it to be salient, which is that I want it to be thought of. I want it to come to mind. We should have a Pascal that lets its unique strengths be seen. And we should take the best parts of Pascal and grow it.

It has the right principles, and we can grow it, and we can extend them, and should meet 2030 solving 2030's problems the way it has solved problems in the past.

And above all, we should do so together. I think we are a small community, and we should do so together, whichever Pascal we use. I think we should grow as a community, and we should do this as a Pascal community, because we think that all of us, all of Free Pascal and Oxygene and everything else, all those wonderful variants, everyone should work on making Pascal grow and become the best version of itself.

![Pascal 2030: A Vision](https://blogs.remobjects.com/content/images/2026/12/slide-116-click-01.webp)

So that's our vision for Pascal 2030. Thank you.

More links:

- We’d love to hear your feedback on our forum or at support@remobjects.com!
- Inspired by anything you saw? Join our MVP program
- Read more about Oxygene