# Gnuxie & Draupnir: Capitulation Address. Jetzt erst recht! Realise Software for Social Need

## Capitulation

Draupnir was a social and political mission to keep openly federating
Matrix rooms free from abuse with a tool that is foremost considerate
about who is using it and who it is used against. I did this at great
personal cost to myself, cost that was paid in different dimensions. I
also did this without the support of the Matrix.org foundation, and
for much of the project's history I did this in defiant opposition to
some of its figureheads.<sup>[1](https://marewolf.me/posts/draupnir/26/realise-software-for-social-need.html#fn.1)</sup> Working on Draupnir now feels
overwhelming to me. And each time I've tried to get back involved, bad
feelings escalate like a dull tinnitus drone that winds up being
wholly intolerable.

To continue to work on Draupnir would be degrading and would risk the
infliction of further damage on to myself. We were able to hold the
obligation of protecting the open federation with responsibility, but
as time went on and structural problems remained unsolved, signals for
me to move on increased in number, and I struggled to let go. I became
a broken mare who pushed too hard and would not to give up. I have
been searching for a graceful resolve for this situation for over a
year. And now I am unable to find one. I can no longer lead
Draupnir. I cannot continue to neither develop or maintain it, and I
cannot bear further responsibility for its future. I capitulate.<sup>[2](https://marewolf.me/posts/draupnir/26/realise-software-for-social-need.html#fn.2)</sup>

Draupnir was a personal responsibility, and it could not become a
professional responsibility because Draupnir did not become an
institution capable of sustaining the beings responsible for it.

## Why working on Draupnir now feels so overwhelming

Draupnir provides essential infrastructure to the open federation, it
is really important work and how it is handled has huge consequences
for the Matrix project as a whole. Draupnir remains the most
significant safety-related project and is a major dependency of the
floss projects that do have a public presence on Matrix.

The project has faced many difficulties, and I have made many mistakes
of my own. But what made work entirely unbearable was the way the
project was treated by those responsible for the technical direction
of Matrix.

Draupnir was not treated as a serious stakeholder in the development
of the protocol, despite being essential infrastructure for a majority
of the open federation.<sup>[4](https://marewolf.me/posts/draupnir/26/realise-software-for-social-need.html#fn.4)</sup> And this mattered in a lot of ways, but
the handling of project Hydra brought this issue to a head. For
context, project Hydra is a three phase project aiming to improve the
security of the Matrix protocol that necessitates invasive fundamental
changes to the room model. We were not included in the initial embargo
for phase one, circa summer 2025, and when we raised a security issue
post-disclosure, we were not included or even informed of the
subsequent work to resolve it.

It should be noted at this point that changes to the Matrix
specification are made through "Matrix Spec Changes", and that the MSC
process is at odds with iterative engineering practice that we would
otherwise expect. An MSC is effectively a waterfall artefact where
fundametnal assumptions and design decisions are made before wider
review. And by the time a proposal is complete, new information about
the problem is treated as some kind of objection to be resolved
retroactively rather than, duh, new information about a problem and an
opportunity to rethink. Of course, the entire process is wrong, but
being unable to change that, early collaboration is extremely
important in the MSC process. Being invited to review an almost
complete proposal is not a substitute for participating in its design
and creation.

A major part of Hydra is to change public keys and identity. These
changes were first publicly proposed in [MSC4243](https://github.com/matrix-org/matrix-spec-proposals/pull/4243) during early
Autumn 2025,<sup>[5](https://marewolf.me/posts/draupnir/26/realise-software-for-social-need.html#fn.5)</sup> concerns that we raised in the MSC about its
undersight in protecting public rooms were dismissed. We had to write
an entire proposal of our own ([MSC4345](https://github.com/matrix-org/matrix-spec-proposals/pull/4345)), something that took
weeks of work, for our concerns to be taken seriously. When our
concerns were acknowledged, Element wanted to create an MSC that
derived from both [MSC4243](https://github.com/matrix-org/matrix-spec-proposals/pull/4243) and [MSC4345](https://github.com/matrix-org/matrix-spec-proposals/pull/4345). I desperately
and repeatedly sought collaboration on the MSC, appealing to both the
author and to members of the SCT. The subsequent MSC was then produced
without my involvement despite my requests to collaborate, I was sent
a link to the completed MSC, and my own contribution to the problem
space was downlplayed.<sup>[6](https://marewolf.me/posts/draupnir/26/realise-software-for-social-need.html#fn.6)</sup> I vehemently refuse to read this MSC and
identify if there are issues with it.<sup>[7](https://marewolf.me/posts/draupnir/26/realise-software-for-social-need.html#fn.7)</sup>

Through Draupnir I've ended up in a position where I am a responsible
party for safety in the open federation, and it is not formally
recognised. Regardless of whether I was included in desinging these
changes, the responsibility for their consequences would still land on
me and the project. We would have to adapt Draupnir to the new room
versions, understand the security assumptions, and ensure that the
communities depending on us could continue to operate safely. But I
was excluded from the development of changes that would fundamentally
affect my ability to carry out this responsibility.

I don't feel like I can express just how significant this is, and just
how long this has gone on for. There is an absoloute arrogance in
assuming that people responsible for these changes can anticipate the
problems that need to be solved without involving those who are
responsible for dealing with them in the fallout. The initial proposal
of [MSC4243](https://github.com/matrix-org/matrix-spec-proposals/pull/4243) advocated for a doomsday scenario that would have
made the minting of new identities for abusive accounts considerably
easier and without the ownership of a domain name. The assumption that
the consequences of fundamental changes to the room model can be
adequately understood without involving the beings who have to protect
communities from abuse is fucking extraordinary. And Matrix's
technical leadership are still deriving proposals this way.

This isn't even about the hypothetical screwing of the Draupnir
Project. In October 2026, the security issue I had reported after the
Hydra phase one embargo, which we were excluded from, had been
referenced in changes to Synapse that actually broke Draupnir's
ability to handle invitations. I had already raised concerns about the
relevant MSC a year earlier, and I thought things were going to be
fixed in a specific way that wouldn't break anything. For once I
decided not to be a cynical pessimist, and left it alone. Only to
discover a year later that Draupnir was broken, with no
straightforward fix except to refactor the way events are ingressed
into Draupnir.

I stopped intentionally to take the time to myself what I could have
been doing differently, like y'know what was my own mistake in this?
But I realise that keeping one eye open on every MSC to prevent this
shit from happening is just unreasonable. And I shouldn't have to feel
like I'm being trampled on ALL OF THE TIME. Yet here I was again, left
responsible for the consequences of decisions I trusted that I
shouldn't have, concerning a security issue that I reported in the
fricking first place that they didn't bother to even talk to me about
because they obviously knew everything already. Frick.

This moment really was the final straw. I was already kind of
depressed as shit and burnt out but like, mare, what the fuck. I
couldn't actually be made to care anymore because I felt actually
fucking powerless now. And [this](https://github.com/the-draupnir-project/Draupnir/issues/1192#issuecomment-6190730727) is when I realised that I just
couldn't do this anymore.

And all of this would come while we were already struggling to make
Matrix safer within the current room versions, and realise our
ambitions and plans to address that. We had a vision for what Draupnir
would become and how to make the open federation safer. It was
expected of me to accomodate for the consequences I had been denied
the opportunity to maningfully influence or be consulted on, while
essential work remained unfinished, and we were freeing an enormous
burden from their shoulders.

It's clear to me now that all of this treatement is unfortunately an
ordinary part of the culture surrounding Matrix's technical
development. The exclusion of contributors, the unwillingness of
figureheads to collaborate, and the lack of recognition for other
beings' work is not seen as failure but instead how things are
done. And I have many friends who have experienced this first paw.

Draupnir's success has contributed, and still contributes immeasurably
to the credibility to Matrix itself, and by association the people
responsible for its direction. And because of these experiences I now
see working on Draupnir, and Matrix in general, as working to the
direct benefit of people who do not respect me or value my
contributions. They might still see the work as useful, they might
even enjoy me as a personality, but my participation as a peer is not
wanted, and regardless of their intentions they continue to make my
work considerably harder. They continue to benefit from what I have
built even after I am no longer able to work on it. And I have worked
on Matrix with all my heart becasue I believe in it. But I can no
longer sacrifice my dignity and wellbeing for a project whose
direction is decided by people who treat me this way.<sup>[8](https://marewolf.me/posts/draupnir/26/realise-software-for-social-need.html#fn.8)</sup>

## FLOSS Projects Are Organisations

> By private firms, I mean firms that organise production through
> private ownership and control of capital, regardless of whether they
> are profitable and can accumulate more of it. An enterprise that
> orbits a venture commune is still a capitalist firm because it still
> organises production through wage labour and market exchange, even
> though its capital is held in common rather than privately owned and
> controlled.

It may have been possible for Draupnir to have continued in defiance
of this treatment, and to some degree, the project was always acting
in defiance of treatment of this kind.<sup>[9](https://marewolf.me/posts/draupnir/26/realise-software-for-social-need.html#fn.9)</sup> I think the biggest help
would have been to reject the handling of Draupnir as only a *software
artefact* and embrace the project as a social one a lot sooner.

We were already an organisation responsible for identifying and
triaging the needs of open Matrix communities, and producing software
to keep their spaces free from abuse. But we didn't conciously
recognise this until much later, or that we already were an
organisation fulfilling social need. So we didn't take ourselves
seriously enough to reach out and organise the communities depending
on us, who we were already delivering for. We didn't feel important
enough to formally develop the relationships that already existed.<sup>[12](https://marewolf.me/posts/draupnir/26/realise-software-for-social-need.html#fn.12)</sup> And
what we could have done is made distribution a checkpoint through
which we could establish these relationships, and organise the
funding, labour, and participation necessary to sustain and reproduce
the work of the project.

We should have also operated our own deployments and gone further to
take control of community management on Matrix end to end. Fulfilling
our mission depended on homeservers, clients, and the protocol itself,
whose development we left to other organisations. We've shown how some
of those organisations were not acting responsibly towards community
safety, and their decisions were fundamentally compromising our
ability to fulfil our mission. With the resources to act
independently, we could have taken responsibility for keeping
communities safe regardless of these organisations, and in the worst
case by literally forking the room model if we had to, or migrating
them to another ecosystem entirely that didn't have all this
baggage.<sup>[13](https://marewolf.me/posts/draupnir/26/realise-software-for-social-need.html#fn.13)</sup>

But even then, we might not have been able to organise the resources
necessary to continue. But at least the communities that depend upon
draupnir could have confronted this problem together, rather than it
being something that I've been left to carry personally.

Too many software projects either neglect or struggle to rise to both
of these responsibilities because of this culture of handling software
projects as only artefacts. As projects acquire dependents, they
acquire relationships and responsibilities whose significance often
are unrecognised, but are hugely influencial and demanding in the
project's priorities. Furthermore, continuitiy of the project through
open governance is scarcely considered beyond the freedom to modify
and fork.

## The FLOSS Organisations We Have Are Inadequate

Even when FLOSS projects do recognise themselves as organisations,
they limit their responsibilities to the software artefacts that they
produce, rather than organising everything necessary to fulfil the
social need that led them to produce those artefacts in the first
place.

The MIT-AI Group, the GNU Project, the Free Software Foundation, the
Debian Project, and the Open Source Initiative have all shaped the
ideas and culture of FLOSS. In the expression of their fundamental
ideas they mainly refer to software as a frozen artefact, disjoint to
any being or organisation that produces the artefact. And equally
FLOSS contributors frequently treat the maintenance of software
artefacts as the end itself, maintaining artefacts becomes the purpose
of the work, with little ambition to organise around the social needs
that the software is supposed to fulfill. And what the software could
do for other beings.

The GNU Project was Stallman's reaction to the collapse of the MIT-AI
Group, and was centred on the freedom to use, modify, and share
*software artefacts*, rather than the material conditions necessary to
sustain the communities producing them. The social need that the
project needed to fulfill was for beings to be able to use computers
within the principles of *free software*. But the GNU Project never
secured the independent resources that were neccesary to deliver and
sustain software freedom in the project's own terms and original
ambition. That opportunity was left to other organisations, who would
fundamentally compromise the project's independence in organising the
production necessary to deliver software freedom. Private firms like
Cygnus took on the work and accumulated the capital from doing so,
quickly becoming responsible for sustaining most of the GNU Toolchain
themselves.<sup>[14](https://marewolf.me/posts/draupnir/26/realise-software-for-social-need.html#fn.14)</sup>

The GNU Project became *software productive infrastructure* for the
private firms that came to control the project's own
reproduction.<sup>[15](https://marewolf.me/posts/draupnir/26/realise-software-for-social-need.html#fn.15)</sup> And it is through the GNU Project's utility as
*software productive infrastructure* that it became the important and
influential software that we know it by today. The parts of GNU (and
later GNU/Linux) that capitalists needed found the resources to
flourish, while the work of delivering a high-quality operating system
that respected everycreature's freedom was left behind. Its original
mission was never fulfilled with anything like the same ambition,
precisely because material security was left as an open opportunity.

The Matrix Foundation organises the development of an instant
messaging protocol, but the social need that the project needed to
fulfill was for beings to be able to communicate with each other
privately, and with control over their data and communities. This
requires clients, homeservers, moderation, support, and the
orgnisations to sustain that infrastructure. Yet the work in
fulfilling the explicit social mission of the project, along with the
opportunity to accumulate capital from doing so, is left to private
firms. The FLOSS organisation must then ask those same private firms
to fund its continued existence. This is literally the horse and
sparrow theory of FLOSS. The responsibility of meeting the social need
for which the orgniasation is responsible is left to opportunists, who
accumulate the wealth and power in doing so and then dominate us in
return.

Refusing to organise production and engage in commerce is not just a
refusal to challenge the capitalists who control it, it is enabling
them to accumulate the power to dominate us.

## The LLM Apocalypse Exposed FLOSS's Pre-existing Organisational Failures

The vulnerabilities and compromisation of FLOSS projects pre-existed
the LLM apocalypse. But it did make them all the more apparent, and
the opportunists more powerful than ever. When projects see
maintenance as the end itself, rather than the fulfillment of social
need, it blindsides the governance of the project to the
responsibilities that it has to its dependents and the unwritten
social mission. And allows opportunists to set the direction of the
project.<sup>[16](https://marewolf.me/posts/draupnir/26/realise-software-for-social-need.html#fn.16)</sup> Because the adoption of LLMs becomes just antoher
technical decision about how to maintain the software, rather than a
question about how production is organised and the responsibility that
the project has to other beings.

Smaller projects are left fighting alone because they don't take
themselves seriously, either as or part of, organisations to fulfill
social need. Beings become fixated on artefacts rather than
organisation, and superficial arguments about programming language,
frameworks, technical decisions become reasons beings avoid working
together,<sup>[17](https://marewolf.me/posts/draupnir/26/realise-software-for-social-need.html#fn.17)</sup> even when contributors are trying to fulfill the very
same social need.  So our work becomes fragemented across projects,
each struggling to organise resources. And not working together for
these reasons in light of the huge challenges we face is entirely
inappropriate. The social mission is far more important than our
personal preferences and doesn't disappear when it hasn't been
recognised, conciously or not.

## Jetzt erst recht! Realise Software for Social Need

## Key takeaways

### For FLOSS Projects

- FLOSS Projects are already social organisations, not software artefacts. Whether we recognise it or not, we already use these organisations to identify needs, allocate resources, coordinate labour, and distribute products for each other. This is precisely the kind of organisation required of communist society,[23](https://marewolf.me/posts/draupnir/26/realise-software-for-social-need.html#fn.23) yet we fixate on the reproducibility and maintenance of software artefacts rather than the organisation of their production. We leave the work of fulfilling the social need, and the opportunity to accumulate capital from doing so, to private firms, only to become dependent on those same firms to sustain our work, and become wholly subordinate to them.
- Take the FLOSS projects you contribute to or depend upon seriously as organisations for social need, and get others to do the same. Reach out to their contributors and dependent communities, show them this rallying cry, and organise together to identify the social need that the project already exists to fulfil. Don't limit the problems that you will explore to problems with the existing software artefact. Ask what is preventing the project from fulfilling its social mission. Organise the relationships, labour, resources, and governance necessary to fulfil the mission and reproduce the work of the organisation. Don't leave this responsibility to individual maintainers, and if you cannot secure the resources to continue, confront that problem together.
- Don't leave the responsibility for reproducing FLOSS projects to individual contributors. Draupnir could not become a professional responsibility because the organisation could not materially sustain the beings responsible for it. No matter how many communities depend on a project, that responsibility remains personal until we organise the material conditions to sustain the work.
- Make distribution an opportunity to establish relationships with the beings and organisations depending on your work. Don't just distribute software artefacts and leave these relationships unrecognised. Take yourselves seriously enough to ask for a point of contact, collect the information necessary to understand who depends on your work, and organise their participation in the project. Draupnir should have seriously considered refusing to start without an organisational point of contact, rather than shying away from even asking for an email address or collecting deployment metrics. These relationships are necessary to understand the needs of your dependents, organise funding and labour, and reproduce the work of the organisation.
- We MUST organise the ownership and accumulation of capital in common. This is NOT OPTIONAL, it is MANDATORY. The reproduction of software artefacts is not the reproduction of the organisations producing them. And reproducing our own organisations is not enough either. The capital our institutions own and accumulate MUST belong to a common stock, and their surplus MUST accrue to it Just as the maintenance of software artefacts became an end in itself, the accumulation of the common stock MUST NOT become an end in itself. We MUST use this common stock to enable other beings to found and sustain institutions to meet social needs that we cannot anticipate ourselves. And we MUST use these institutions to bring more and more of the production and infrastructure we depend upon under common organisation, progressively making the fulfilment of social need independent of private firms and market exchange. If you build an institution for social need but retain private ownership of its capital and the right to appropriate its surplus, then you've built another private firm, and you are the opportunist we're trying to make irrelevant.

### For Hackers

- Read Jetzt erst recht! Realise Software for Social Need because it's based
- Stop leaving the responsibility of organising our institutions to capitalist opportunists. If you enjoy extraordinary material security working for private firms, I'm speaking to you. You refuse to confront the uncomfortable responsibility of organising institutions yourself. As a hacker you pride yourself on seeing every technical limitation as a challenge, but the moral responsibility of organising your own institutions is somehow too much. You MUST start building venture communes that compete with private firms rather than sitting comfortably within them. Not just to replace their products and services, but to make our dependence on them unnecessary.

### For projects like The Matrix Foundation

- Replace solution-first development with modern, collective, and iterative problem exploration. Bring the beings affected by proposed changes into understanding the problems before committing to solutions. Make this participation part of the development process, not something contributors have to beg for. Ecosystem collaboration should be exactly that, collaborative. The MSC process institutionalises the assumption that its authors know better than the beings affected by their decisions. They get to define the problem and design the solution before everypony else is invited to participate.
- Matrix was explicitly a political social mission, but Matrix was organised around producing a protocol rather than fulfilling the social need for instant messaging itself. The opportunity to deliver instant messaging was taken by its own founders through their own private firm, placing the capital necessary to fulfil the social mission under private ownership and control. And this arrangement is presented as the only reasonable means of sustaining the project and fulfilling its mission. These people get to decide what is economically realistic for the rest of us, and somehow the answer is always private ownership.[24](https://marewolf.me/posts/draupnir/26/realise-software-for-social-need.html#fn.24) Whether or not the firm is profitable is also irrelevant, the capital remains privately controlled while the FLOSS organisation is left dependent and hostage to the very firm established by its own founders.

## Closing

There's a lot of work to do mare. If you want to support my writing
and whatever comes next, please, please consider sponsoring me on
[GitHub](https://github.com/Gnuxie) or [Ko-fi](https://ko-fi.com/Gnuxie). Also, I'm out the job and I'm gonna soon be out of
money so please do find my [résumé](https://marewolf.me/documents/gnuxie-resume.pdf).

Thank you to everycreature who has already supported me, it does help
me out 💜

## Footnotes:

I MUST note that the first and only independent managing
director of the matrix.org foundation, Robin Riley, tried to and went
above and beyond to support me. But could only materially do so
through personal means due to the complex situations that the
matrix.org foundation has found itself in.

Handover of Draupnir began in Summer, [Cat](https://github.com/FSG-Cat) has already taken
over maintenance of Draupnir and intends to continue. However,
Draupnir continuing to exist is not in any way at all a resolution to
the problems outlined in this post, so fucking read it.<sup>[3](https://marewolf.me/posts/draupnir/26/realise-software-for-social-need.html#fn.3)</sup>

I'm not sure that any project that is not Element, even some of
their own customers, are treated appropriately. But they'll probably
fucking deny how important Draupnir is. Which would itself be an
embodiment of the disrespect that they have for me and this project.

Note that the dates on Element MSCs are inaccurate because
those are when the PR were created, not when they were made public.

Critically the most consequential decisions happen at the
conceputalisation phase while the problem that needs to be solved is
being explored and understood. As well as assumptions being made,
before a solution is even explored. By the time a proposal is mostly
complete all of these things are a lot firmer and the assumptions have
already shaped the design. Matrix doesn't do problem exploration
properly and that's why it's a bit of shit show. So new information
discovered in the middle of the MSC process is not treated as
seriously as it should be. I wanted to contribute to the development
and design of the solution, not identify defects in it after someone.

By the way the use of *people* here is deliberately
anti-anthropic, I'm referring specifically to humans that are
responsible for bullshit.

There are countless things left unmentioned. We've only really
talked about the Hydra stuff. We Neglect to mention how the Draupnir
project began and our treatement preceeding and during its
establishment. We can't do a full history now, but it is important to
note that during the project's establishment we were extremely
antagonistic towards Element. And this was because its figureheads
consistently presented a picture of Matrix that was at odds with what
we were experiencing, and what we understood about the state of the
project. We felt obligated to challenge this, because it would have
been a disservice to the communities and beings we were building for
and representing to leave them misinformed.

It has taken me about a year and a half to properly identify the cause
of my burn out. I first tried this at the beginning of the year
(2026). Unfortunately during this time I was serving on The Matrix.org
Foundation's Governing Board, and I was extremely committed to
understanding how Element thought and operated. And because of this I
internalised their own assumptions about how EVERYTHING works, and how
they think. And used that perspective on myself, which is rotten, and
this completly fucking destroyed my mental health to do that. I spent
so long thinking and reasoning with and within how they think, that I
began to distrust my own thought.

And worse, after years of being treated as though Draupnir was
irrelevant, I began to project that judgement onto the project
myself. I knew how important Draupnir was to the communities depending
on it, but I struggled to take the project and my own responsibility
seriously enough to exercise the organisational power that we already
had.

It wasn't until the Synapse incident, and interacting with other
beings working on similar projects in and outside of Matrix in
meatspace, both during and immediately after the development of [Queer
Hacker Affinity Pride](https://marewolf.me/queer-hacker-affinity-pride.html),<sup>[10](https://marewolf.me/posts/draupnir/26/realise-software-for-social-need.html#fn.10)</sup> that I was finally able to understand
the situation without accepting the assumptions of Element.

Element's own rhetoric and the way it represents its own conduct is
extraordinarily effective at making contributors doubt their own
judgement. During my final call as a member of the Governing Board, I
hesitantly asked whether the Foundation would be transparent about an
issue we were discussing, and nervously laughed. The response was
absoloute disbelief that I even suggested otherwise, and made it out
that I was entirely out of order.<sup>[11](https://marewolf.me/posts/draupnir/26/realise-software-for-social-need.html#fn.11)</sup>

I left the Governing Board for genuine mental health reasons.  And you
can see that I simply stopped working at some point this year from my
GitHub commit history. But that final call and the issue we discussed
was what finally allowed me to walk away and I'm glad that it
happened, because now I've been able to put things behind me, and I've
actually been happy.

I couldn't write about why I left the board, and didn't talk about it
publically until now because it was all tied up in Draupnir and this
series on Software for Social Need.

Seriously this has probably been one of the most important
turning points in how I engage with other beings and my life in
general. Though a lot has happened since starting HRT, meeting a
kindered soul in the sage of all time in Seattle, and embracing her
batpony girlfriend whose soul nuzzled the batshit out of mine.

Because in my experience, Element has repeatedly withheld
information that would otherwise require difficult explanation. I had,
and still have, very good reasons to question their transparency
because they have effected me personally even before Draupnir, and I'm
happy to discuss these experiences privately.

This wasn't helped at all by the fact that we were treated as
irrelevant by the leaders of Matrix.

I certainly have not in any way been literally flirting with
multiple creatures that have their own established answers to Matrix.
But yes i'm totally serious about this. Most of Matrix is absoloute
jank for the communities that Draupnir supports and is entirely
unnecessary. They don't deserve to have been held hostage by bullshit
for the best part of a decade.

Seriously I was disapointed in the number of beings who
reacted to the apocalypse as though everything became compromised
after it and wasn't already. I think it is fair to say that it was
something new though.

By this, I mean that the main attraction to other projects in
FLOSS ecosystems for contributions, such as Matrix, is not the
project. Or really anything about the project. It's the platform the
programming language they use.  Which is so shallow, and stupid, and I
hate it. The reason for this is also because as alluded earlier, for
many contributors the maintenance of the software is the end
itself. They're less interested in fulfilling social need.

Capitalist would be the word here, but like, idk how you fit the line
most tech employees are probably capitalists and Lenninists are also just
like queing up to run the lottery on whether they can play boss too.

For the imagined larp critic, we're well aware that we don't
know how far this works or what other institutions are
required.

Literally venture communism. The ability to organise and get
hold of capital is itself a social need that we need to collectively
reproduce. And it's so fricking important. We can't have beings just
founding shit for themselves with a veneer of doing something
different and ethical. They have to contribute to a commons that
liberates beings to meet needs that the parent organisation can't
anticipate.

This is critically what everypony gets wrong when they talk
about FLOSS as though it is communism. It kind of is, but not in the
way that the *free software* movement presents itself. Because *free
software* is only concerned with the artefact, not the organisation of
production. This is also exactly why ESR's views, *free software*, and
*open source* work for buisnesses without contradiction.

I would go as far to talk about how like, they're so
privilidged that drama, crises, and failures, can become things that
add to the grand story of their own lives, they don't *really* matter
in the same way that they matter to the beings who face the
consequences they are responsible for, even when they feel they care
about them.  And that's so fucking dangerous.