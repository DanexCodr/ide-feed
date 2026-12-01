Five years ago I wrote about [making this website come to life by connecting it to social media](https://stephanhagemann.com/posts/2021-11-06-social-media-on-website/). The idea was, and still is, that my writing lives here, and the conversation about it should show up here too. For most of those five years, the connections ran through other people’s services: [webmention.io](https://webmention.io) collected the comments, [Bridgy](https://brid.gy) and later [Bridgy Fed](https://fed.brid.gy) carried my posts out to Twitter, the fediverse and Bluesky, and carried the replies and likes back.

Last week I cut those out. <mark>This site is now its own fediverse account, its own Bluesky account, and it receives its own webmentions.</mark> Nothing sits between you and it except the protocols.

Five years ago I wrote about [making this website come to life by connecting it to social media](https://stephanhagemann.com/posts/2021-11-06-social-media-on-website/). The idea was, and still is, that my writing lives here, and the conversation about it should show up here too. For most of those five years, the connections ran through other people’s services: [webmention.io](https://webmention.io) collected the comments, [Bridgy](https://brid.gy) and later [Bridgy Fed](https://fed.brid.gy) carried my posts out to Twitter, the fediverse and Bluesky, and carried the replies and likes back.

Last week I cut those out. <mark>This site is now its own fediverse account, its own Bluesky account, and it receives its own webmentions.</mark> Nothing sits between you and it except the protocols.

## Why[#](https://stephanhagemann.com/posts/2026-10-15-17-42-00-my-website-is-its-own-social-media-account#why)

I wanted the experience to be self-contained. When somebody replied to a post, the reply went to Bridgy Fed, which turned it into a webmention, which went to webmention.io, which my build picked up on its next run. Every one of those hops was a place where things could go quiet without anybody noticing.

And I wanted to push the boundary of what I can do with self-hosted web publishing and social media on one small server. The site had already grown webmention push notifications and a little mobile posting pipeline. The obvious next question was: how much of the social part can live here too? It turns out, pretty much all of it.

Let me be clear about Bridgy Fed, though: it is a gift to the open web. It did exactly what it promised for a year and a half, and its migration tools are the reason this move was possible at all. If you want your website on the fediverse this afternoon, Bridgy Fed is still the answer.

## The new setup[#](https://stephanhagemann.com/posts/2026-10-15-17-42-00-my-website-is-its-own-social-media-account#the-new-setup)

There is one static website, plus three small services.

![The new setup: a regular build turns the Git repository into the static site and hands posts, profile and follow list to the activitypub service. That service talks to the fediverse and, through its own Bluesky PDS, to Bluesky, and passes replies, likes, reposts and quotes to the webmentions service, which also receives webmentions from other websites. The build reads all interactions back from the webmentions service.](https://stephanhagemann.com/images/posts/2026-10-15-architecture.png)

**A webmention receiver.** A small Rust service now accepts webmentions for stephanhagemann.com, verifies that the source really links to the target, stores the source, and keeps a copy of the author’s photo so comments don’t depend on somebody else’s avatar server. The same service was already sending the push notifications for new comments, so it is now the one place where every interaction lands.

**A fediverse account.** A [Fedify](https://fedify.dev) service makes this site a fediverse actor. The handle is now the short one: `@stephan@stephanhagemann.com`. My favorite part is that a post’s URL *is* the post. Ask for `/posts/<slug>` with a browser and you get the page. Ask for it with an ActivityPub `Accept` header and you get the object that Mastodon sees. There is no second copy somewhere under a bridge’s domain. Replies, likes, boosts and quotes arrive in the service’s inbox and go straight into the webmention store, next to the webmentions proper.

**A Bluesky account on its own PDS.** The [Personal Data Server](https://atproto.com/guides/self-hosting) is Bluesky’s own, unchanged, running as one more container. The account kept its identity (the DID), so the handle, the posts and the followers all came along. An adapter publishes new posts to the PDS and polls its notifications for replies, likes, reposts and mentions, which end up in the same store as everything else.

Then there is the thing that didn’t change: the site itself. <mark>Posts are still Markdown files in a git repository, and the site is still static, rebuilt regularly.</mark> The services read the build’s output and deliver it; they don’t own anything. A reply from Mastodon shows up on the post page at the next build, like it did before. [Slowcial](https://stephanhagemann.com/posts/2025-04-21-05-41-24-post/), as I called it when I tested the posting pipeline last year, is still the right speed for me and this website.

## What moved and what got lost[#](https://stephanhagemann.com/posts/2026-10-15-17-42-00-my-website-is-its-own-social-media-account#what-moved-and-what-got-lost)

The fediverse migration is an ActivityPub `Move`: the old account tells its followers’ servers “I am now over there,” and the servers follow the new account on your behalf. Some of them did. If you followed this site before and the follow didn’t make it, please search for `@stephan@stephanhagemann.com` and follow again. I’d love to see you back!

What the `Move` does not carry is the other direction. The accounts I followed through Bridgy Fed stayed behind, and the Bridgy Fed account is gone now. I rebuilt the list by hand, and in the process gave it a home that cannot get lost again: the people this site follows are a YAML file in the repository. The service follows exactly that list, on whichever network a handle belongs to, and collects what those accounts post into a timeline on a private page. Following somebody now means a git commit. I get more joy out of that than I probably should.

## What this is not[#](https://stephanhagemann.com/posts/2026-10-15-17-42-00-my-website-is-its-own-social-media-account#what-this-is-not)

This is not a Mastodon client. I do not act as the account from a phone app. The private timeline is rudimentary, and there is no reply button (yet). When I want to answer somebody, I write a reply post here, and the services deliver it to the thread it answers, on the fediverse or on Bluesky. The site is the account, and everything the account does is something the site published.

♥ 16
        [![Eric McCarthy](https://webmentions.stephanhagemann.com/avatars/60f851b779aa6105b6f471742ef144b0454189ab96064a2d894d0c0a4d993e59)](https://mastodon.limulus.net/@eric)
[![Joe Steinbring :thisisfine:](https://webmentions.stephanhagemann.com/avatars/64c015a6325c77f646bf1d2bd76bc148cedf5af522b5b7ba839fd038f1baa418)](https://toot.works/@joe)
[![Ullrich Schäfer](https://webmentions.stephanhagemann.com/avatars/984f87f4c3061a06ca1ca5bbd42026f193aaf505399887e6ba7c434b3503ee77)](https://social.ullrich.is/@ullrich)
[![Abraham Williams](https://webmentions.stephanhagemann.com/avatars/0a6b2374816bbe5f52ea4b89a4839c36449939c75bc1132df48adcbcfbead3ef)](https://indieweb.social/@abraham)
[![I_give_u_worms](https://webmentions.stephanhagemann.com/avatars/1a8278fddb68b51ae2dd25e6daf9d385250af7ba0c92ec2db1cc91445fc263ce)](https://beige.party/@i_give_u_worms)
[![MOULE :Logo:](https://webmentions.stephanhagemann.com/avatars/f3681bde1bd457c6565f52cc4f5e5168725b4ec1197d4dec43014c1e54067898)](https://mastodon.moule.world/@MOULE)
[![Jeremiah Lee](https://webmentions.stephanhagemann.com/avatars/a1bbfa5d417697d8419ed8ecee5a46e0843e7a2fadf12ed1f64dbcd319421abf)](https://alpaca.gold/@Jeremiah)
[![洪 民憙 (Hong Minhee) :nonbinary:](https://webmentions.stephanhagemann.com/avatars/3fc07fe5cd78938cc7a25570a8bf8aa6b261c1c3cf18936aae95e2639eb2551c)](https://hollo.social/@hongminhee)
      +8
      ·
      ↻ 5
        [![Abraham Williams](https://webmentions.stephanhagemann.com/avatars/0a6b2374816bbe5f52ea4b89a4839c36449939c75bc1132df48adcbcfbead3ef)](https://indieweb.social/@abraham)
[![MOULE :Logo:](https://webmentions.stephanhagemann.com/avatars/f3681bde1bd457c6565f52cc4f5e5168725b4ec1197d4dec43014c1e54067898)](https://mastodon.moule.world/@MOULE)
[![Marius](https://stephanhagemann.com/images/posts/avatar.svg)](https://brutalinks.tech/~marius)
[![Fedify](https://webmentions.stephanhagemann.com/avatars/1504d50d60ac0525b15e8d838e3e4804586019a154e9549cff3dedacf241f8f3)](https://hackers.pub/@fedify)
[![Dan Peterson - Latent Mirror](https://webmentions.stephanhagemann.com/avatars/cc561081cc006bb003f0bf3b6ceb888a9c64ae3f05043fc1e3614121559799ad)](https://mastodon.social/@HobbyHero)

### Chatter

Replies arrive as [webmentions](https://indieweb.org/Webmention) via the [IndieWeb](https://indieweb.org/).