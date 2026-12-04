I’ve been happily using Helix (best editor in the world) for a while. I love its “batteries included” approach, because nobody has 30 years before them to craft the perfect configuration file. I love its “every change has to be intentional and fix an actual problem, it’s actually desirable to say no to Pull Requests” philosophy. But it has two major problems:

1. It hasn’t had a release in about a year and a half, despite having significant improvement merged in its master branch.
2. It doesn’t have clearly established governance models or ladder. This means that when the repo went dormant for several months, nobody could pick up the work.

I love Helix (best editor in the world) with all my soul, but it’s also missing some features that would make life much easier, like code folding for example. Its maintainers don’t owe anyone anything, but the project’s structure almost set them for burnout.

Several forks of Helix exist to make up for the lack of release, but most of them are band-aid on a wooden leg. They’re all about merging PRs that haven’t been merged upstream and releasing more often, but they still track upstream and rebase regularly. And that’s a good thing to do! To an extent.

When the upstream has gone dormant, a hard fork allows bolder decisions because you don’t have to worry about eventually rebasing and upstreaming your changes. A significant contributor to Helix, [matoous](https://github.com/matoous), forked it over the summer to create [Mitos](https://mitos.computer/). The reason given is

> Helix built a strong foundation. Mitos is a chance to build on it at a faster pace, experiment with new features and different approaches to the architecture, and see where it can take us. For now, expect less stability and occasional breaking changes. Nevertheless, the end goal is similar - fast, robust, and extensible editor for all your needs.

I liked the idea of keeping Helix’ spirit, but also experimenting more. Early on I opened [a discussion about governance](https://github.com/mitos-editor/mitos/discussions/881) to avoid repeating Helix’s mistake and the response has been positive: the project needs to experiment at a faster pace in its early days, but the maintainer is open to onboarding *properly* new maintainers eventually.

I’m still using Helix for now, but now that [Mitos is available on homebrew](https://github.com/mitos-editor/mitos/issues/810#issuecomment-7346949938) I will give it a proper spin.