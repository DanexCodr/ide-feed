> **tl;dr** [tabnet](https://github.com/fzakaria/tabnet) is a private network
> you join by opening a browser tab and leave by closing it. You sign in once
> at the door, and after that every tab on the network knows who you are.
> Try it at [tabnet.exe.xyz](https://tabnet.exe.xyz).

I remember reading the post on [The New Internet](https://tailscale.com/blog/new-internet)
by [Avery Pennarun](https://apenwarr.ca/) co-founder and CEO of Tailscale and thinking
please bring this idea to fruition.

> **Aside**
> Tailscale is hands-down one of the few products I have used and immediately
> felt like the experience was incredibly polished.<sup>[1](https://fzakaria.com/2026/11/30/tabnet-an-intranet-you-join-by-opening-a-tab#fn:exe)</sup>

I loved the idea of bringing back LAN-style networking to the broader internet but I always
wondered why it had to be so small and fragmented.

As the *old Internet* has become incredibly commoditized, the appeal of a new Internet
built upon its ashes appeals to me greatly.

The increase of either paid *shills* or AI-generated content has given a lot of credibility
to the [Dead Internet Theory](https://en.wikipedia.org/wiki/Dead_Internet_theory), priming
us for the rebirth of a more authentic, user-driven internet.

I am ready. Let me in and connect to this new network.

We must make one sacrifice however to join this new network: our privacy at the door.

I appreciate, use and acknowledge the usefulness of anonymous browsing and communication,
but I am willing to trade that for the benefits of a more connected and user-driven network.

The beauty of having two Internets is that I can always go back to the original when I want
to submerge myself in [4chan](https://www.4chan.org/)-style discussions and content.

What if going back were as easy as closing a tab?

Every overlay network, Tailscale included, I have used wants to be installed: a client, a daemon,
or an app on my phone. It’s also pretty coarse generally, making my whole machine part of the network.

Where is the new Internet that was promised? You can join and create small [tailnets](https://tailscale.com/docs/concepts/what-is-tailscale)
but you must be invited and it is a closed ecosystem by design.

Here is my vision for such a network: a single, overlay network that anyone can
join by proving who they are at the door.

In such a network, services would never need to implement their own authentication mechanisms.
You have already logged in at the front door.

I built [https://tabnet.exe.xyz/](https://tabnet.exe.xyz/) a proof-of-concept for this idea.

In tabnet the tab is the member. Open the page, sign in, and that one tab is
on the network. Close it and you are off, and everything you were serving goes
with you. The old Internet is one tab away.<sup>[2](https://fzakaria.com/2026/11/30/tabnet-an-intranet-you-join-by-opening-a-tab#fn:ephemeral)</sup>

[![The sign-in page of tabnet. Under the heading "Sign in to join" are two buttons, "Sign in with GitHub" and "Sign in with exe.dev", each with a line under it saying what the other members will see: a GitHub username, or an email address.](https://fzakaria.com/assets/images/derived/tabnet-door-1404w.webp)](https://fzakaria.com/assets/images/tabnet-door.webp)

The site leverages Tailscale’s client compiled to WebAssembly to
create a temporary network interface within the browser.

A few seconds after signing in, the tab has an address on the network
and can communicate with other tabs.

**Nothing is installed, and closing the tab leaves the network.**<sup>[3](https://fzakaria.com/2026/11/30/tabnet-an-intranet-you-join-by-opening-a-tab#fn:account)</sup>

The design is fairly simple and perhaps not overwhelmingly novel but I have not seen it used in this way before.

I am running a small [Headscale](https://headscale.net) instance on [exe.dev](https://exe.dev) to manage the [Wireguard](https://www.wireguard.com) network: hand-out keys to the tabs as they join.

In order to facilitate communication between tabs, the server is also acting as a relay for the packets,
forwarding them between tabs that cannot connect directly due to browser limitations.<sup>[4](https://fzakaria.com/2026/11/30/tabnet-an-intranet-you-join-by-opening-a-tab#fn:udp)</sup>
The relay is Tailscale’s DERP server and the information proxied is encrypted end-to-end.

> **Aside**
> The tabs are assigned IPv4 address from `100.64.0.0/10` which limits the number of tabs that can be on the network simultaneously to about 4 million.
> Each tab also gets an IPv6 address from a /48, so a v6-only network removes this limitation.

If you are interested in the source code, you can find it on [GitHub](https://github.com/fzakaria/tabnet).

Is this proof-of-concept useful?

It definitely has some warts. Although the premise of authentication at the front-door is appealing,
the current implementation puts a lot of trust onto the coordination server as it can give
out false identities.<sup>[5](https://fzakaria.com/2026/11/30/tabnet-an-intranet-you-join-by-opening-a-tab#fn:lock)</sup>

But don’t let simple warts overshadow potential usefulness of the concept, and *fun*.
LAN parties were fun. We are still allowed to have fun.

Imagine the usefulness of this for ephemeral gatherings, where participants can quickly join a
private network without any setup, share files, and communicate securely, all through their browser tabs.

I’m keen to see what other creative uses people come up with for this concept.

Check it out at [tabnet.exe.xyz](https://tabnet.exe.xyz). Try out the demo apps included and *have fun*.