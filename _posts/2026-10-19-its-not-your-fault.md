---
title: "It's Not Your Fault"
author: Xavier Garceau-Aranda
date: 2026-10-19 09:00:00 +0100
---

<!--
WIP DRAFT — single post (was a 3-part series, now consolidated).
The three former post titles are now the three section headers.
TONE: light, quick, industry audience that's already in on it. No detection-method detail.
ANONYMIZATION:
  - Never name a target company or a specific bug. Use "a large company in vertical X" + size tier.
  - Real NUMBERS are fine and wanted (star/fork counts, day counts, aggregate totals).
  - Bug bounty PLATFORMS (Intigriti / Cantina / HackerOne) are named in the "what programs get right"
    section (confirmed OK: public praise/critique of their models, not a vuln).
THEME: Good Will Hunting. Title "It's Not Your Fault"; "how do you like them apples?" at the reveal;
    close lands on the "it's not your fault" beat aimed at fellow researchers.
OPEN ITEMS:
  - H1 DONE (official hacker API): 35 campaign reports, 3 paid, 11 informative; AWS 12->VDP, 6 fixed, 0 paid.
  - Intigriti DONE (researcher API /payouts): 4 bounties x $1,500 = $6,000, all paid, all one semiconductor program.
    (Researcher API has no submissions endpoint, so no per-report timelines from Intigriti.)
  - Bugcrowd / MSRC: still to pull (no researcher API / replay blocked; need tokens or manual export).
  - Cantina turnaround + Intigriti stuck-slot frequency in the "what programs get right" section.
  - TONE pass applied: funnier/self-deprecating, added AI-slop-vs-out-of-scope argument + threat-actor framing.
  - IMAGES: hero box-score only for now (user choice); no further images yet.
  - DE-SLOP pass applied (2 subagent reviews): cut adverb tics (quietly/exactly/precisely/genuinely),
    broke up stacked "not X, it's Y" closers, tightened act 3, bared the "it's not your fault" close.
-->

*TL;DR: I found a lot of supply-chain bugs. Most companies agreed they were real and declined to pay for them.*

If you've been to a security conference in the last three years, you've seen this keynote. Someone says "software supply chain" in the voice usually reserved for funerals, clicks to a slide of one bad package fanning out into ten thousand builds, and the room nods along. Great slide. Everyone tweets the slide.

Then we all go home and do nothing about the version of that exact problem sitting in our own repos.

I know, because I went looking. Over a few months I built some tooling to find one specific, deeply unglamorous flavor of supply-chain exposure, and then I did the thing where a reasonable hobby curdles into a personality: I filed 816 findings across 421 organizations. This is what I learned, in three acts.

## I Found the Bugs Everyone Says They're Afraid Of

I'm going to be deliberately vague about the how, because I don't particularly want to hand anyone a recipe. The what has never been a secret.

Take any of the ways modern software declares its dependencies: a requirements file, a project manifest, a lockfile, a Dockerfile that installs something during a build. Somewhere in there is a name, and that name gets resolved against a public index at install time. If the name points at something that doesn't exist on that index, anyone can register it. And if anyone can register it, anyone can decide what code runs the next time that project gets installed.

That's the whole trick. It is not clever. It has a tidy writeup on every security blog and it has been behind real breaches you've read about. The interesting question was never "does this work." It was "how many production codebases are holding the door open right now."

The answer was uncomfortable. I expected to find some. I found a lot.

The pattern that stuck with me was how respectable the victims were. This was not a pile of abandoned hobby projects. It was official SDKs. Internal-looking tools that had leaked into public repos. Sample code that vendors publish specifically so customers will copy it, with install instructions that walk you straight into the exposed path. Projects with a company logo in the README and thousands of stars underneath it.

A representative one, with the identity sanded off: an official open-source project from a large consumer-electronics company. Around 2,600 stars, a couple hundred forks, the company's own name on the package. The setup docs ask you to bind your account credentials during install. And one of the packages it pulled in by name, at install time, was simply not registered on the public index. Not reserved. Not typo-protected. Just an open name any stranger could have claimed that afternoon, sitting directly in the credential path of every person who followed the official instructions.

None of these companies are stupid, and almost none were careless in the movie-villain sense. The exposure is boring precisely because it hides in the boring places. Nobody reviews a dependency list the way they review auth code. The name looks right, the build passes, the thing installs, everyone moves on. The gap between "our code" and "the code we pull in by name" is where attention runs out.

Which is a forgivable human failing. The fun part is what the industry does when you hand them the specific spot where their attention ran out, spelled out, reproducible, with the fix attached.

## Nobody Wants Your Supply-Chain Bug

I'll say the nice thing first, because it's true: some programs were great. Fast, fair, paid, occasionally even grateful. More on them in a minute.

But the median experience of reporting a live supply-chain bug to a large company was a slow, strange, faintly insulting dance that I saw enough times to start naming the moves. Here are the top five.

**1. The silent close.** The purest form. You file a clean, reproducible report. Nothing happens, and then it's closed with no human ever having typed a sentence to you. One company marked a live, reproducible finding as *spam* the same day it landed. There's nothing to argue with. You cannot appeal a shrug.

**2. The "informative" downgrade.** The most common, and the most maddening. The report is accepted as *true*, and also declared not worth paying for. The consumer-electronics case from act one went this way: they marked a live, credential-reachable finding "informative" on the strength of a developer-tooling config that redirects the dependency *locally*. The problem is that redirect never ships. It protects the maintainers' own machines and does nothing for the published package, the plain install path, or the exact script their own README tells real users to run. They closed it informative twelve days after I filed. Last I checked, the name was still claimable.

**3. The quiet fix, then the denial.** My favorite. A company in the crypto-infrastructure space had a squattable, unregistered package name live on their main branch for over a month. During the back-and-forth they quietly *fixed* it. The commit that removed it says, in plain words, that it's removing the unregistered dependency. And then they argued the report wasn't valid. Forty-four days after I filed, it was closed as not applicable. One hand patches the exact bug while the other tells you it was never a bug.

**4. The scope shell game.** "That repo isn't in scope." "Sample code isn't covered." "That's a different business unit." Meanwhile the repo in question has the company's name on it, ships to customers, and carries the install instructions those customers follow. A bug's blast radius does not care which internal team owns the repo.

**5. The mitigation that isn't.** The most technically interesting failure, usually offered in good faith. Someone points at a real piece of config and says "we're protected, see." And they are, from one angle. The workspace override protects local development. The runtime path injection protects the sandbox. The private index is configured, on the machines that have it configured. None of those follow the artifact out the door. The published package, the copied sample, the fresh install all resolve the name the plain way, against the public index, exactly as if the clever mitigation didn't exist. I spent more words than I'd like to admit explaining the difference between "resolves safely in our repo" and "resolves safely everywhere this ships." It's an easy distinction to miss. It's also the entire bug.

Here's the scoreboard from one major platform, where I filed 35 of these. Three paid a bounty. Three. How do you like them apples? The single most common outcome was not "fixed" and not "rejected," it was "informative": yes, this is real, no, we will not be paying for it. Stack up informative, not-applicable, duplicate, and spam and you have the large majority of the reports.

![The bug bounty box score: 35 supply-chain reports filed, 3 paid a bounty, 11 marked informative](/assets/img/blog/supply-chain-scoreboard.svg)

Meanwhile, on a different platform, one semiconductor company paid me $1,500 for this class of bug. Then did it again. Four times, same flat rate, no drama. Same category of finding, same guy reporting it, opposite answer. So the bug was always worth something. Whether anyone paid came down to who was on the other end of the form.

Notice what none of these five are. None of them are "your finding is wrong." I got very few of those, and the ones I got were fair. The dismissals were almost never about *truth*. They were about *appetite*. The bug is real and reproducible; the company just doesn't want to spend a triage slot or a payout on it.

## What the Programs Get Right (and the One Thing They All Get Wrong)

To be fair, bug bounty is in a hard spot, and some of the people running it are handling it well.

AI turned bug bounty into a firehose. Anyone can point a model at a target and generate a plausible-looking report in seconds, and triage teams are drowning in confident nonsense. The programs I respect most are experimenting with the intake problem instead of just complaining about it.

**Intigriti caps you at three active submissions across the whole platform.** In the moment this is annoying, especially when a slow program sits on a report and one of your three slots is just gone. But the incentive is right: it makes *me* care about my own signal-to-noise. You don't spray low-effort reports when you only have three chips on the table.

**Cantina asks you to put money up front.** I know how that sounds. But in my experience it works, because their process has been fast. A small stake filters out the drive-by volume without punishing anyone serious, and when turnaround is quick you get it back with a decision in a reasonable window. The catch is that it only stays fair if the speed holds; a stake plus slow triage would be the worst of both worlds.

**HackerOne keeps the front end light and lets triage carry the weight.** Fewer hard restrictions than the others, and the triage holds up under that volume. It's the counter-example to the caps: you don't strictly need to ration submissions if your triage is good enough to sort the firehose.

Now the criticism, and it's the same everywhere: **triage is too slow.** AI is well integrated at the *intake filter*: dedup, spam suppression, first-pass validity, the stuff that protects the program's inbox. That part is fast and getting faster. But actual *triage*, where a human decides whether your real finding is real and what it's worth, still moves at the old pace. On one platform my reports usually drew a first response within a day, and then the decision that mattered could take three months. A couple are still in limbo, accepted but unresolved, half a year on. The industry raced to automate the half of the pipeline that protects the *program* from noise, and left the half that respects the *reporter's* time almost untouched.

AI slop is the industry's favorite excuse right now, and the slop is real. But the story falls apart the moment a recognized vulnerability class, the kind that maps to what supply-chain attackers are doing in the wild right now, lands in the queue reproducible and verified and gets waved through with an "out of scope." That's not a slop problem. You don't get to say the firehose of AI noise is drowning out the signal and then, when the signal shows up clean and hand-delivered, decide it wasn't worth getting wet for. The slop is a real headache. It's also a convenient story for not resourcing triage and not paying for the messy, real, boring bugs that don't fit a tidy web-app template.

There's a cousin of this in web3. Crypto programs, Immunefi and the like, are built almost entirely around on-chain risk, smart-contract logic, protocol math, fund drainage, the stuff that pays six figures. Hand them a CI or supply-chain bug in the same project, the kind that owns the pipeline shipping those very contracts, and suddenly it's "out of scope." A poisoned build step that decides what gets deployed on-chain is, apparently, somebody else's problem.

Then there's the structural trick. A huge share of supply-chain findings get ruled out of the *paid* scope and rerouted to a Vulnerability Disclosure Program. A bug bounty pays you; a VDP thanks you. Same report, same fix, same company now measurably safer, and the only variable is whether they feel like opening their wallet.

The tell is that some of the largest companies in the world run both at once. One of the biggest cloud-and-retail companies on the planet operates a well-funded paid bounty *and* a separate unpaid disclosure track on the same platform. I sent a dozen of these findings into the unpaid track. They fixed six of them and paid for none. The single report that reached the paid program next door came back marked informative. Fixing six supply-chain bugs for free while the paid queue waves the whole category through isn't a budget problem at that scale. Their own keynotes call this existential. Their payout table disagrees.

And that's still better than the companies with no front door at all. Some enormous organizations, including a legacy enterprise-software giant whose products sit underneath half the systems you'll touch today, have no paid program and no obvious way to even tell them something is wrong. You end up doing the security equivalent of knocking on a locked office at night because the building is on fire and there's no doorbell.

Everyone agrees supply-chain attacks are the nightmare scenario, and they're how real intrusions happen right now, by the threat actors these same companies name in their own reports. Almost nobody has priced the fix.

The fix is boring. Bring supply-chain findings into paid scope; they're as serious as the keynotes say. Point the AI you already trust for intake at triage too, so real reports reach a human in days. And if you're a company large enough to have a keynote's worth of opinions about supply-chain security, be large enough to have a doorbell.

If you've done this work, you know the move: it comes back "informative," or "out of scope," or spam within the hour, and you go reread your own report looking for the mistake.

It's not your fault. It's not your fault. The bug was real, the fix was free, and somebody decided it wasn't worth the trouble.

The slide was right. We just never funded it.
