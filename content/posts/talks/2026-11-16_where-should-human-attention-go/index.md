---
title: "Where should human attention go?"
date: 2026-11-16
draft: false
description: "Agents write more of our code. Which of it deserves a human's careful reading, what that reading can catch, and what an author owes the person they ask to review."
categories:
  - "talks"
tags:
  - "code quality"
  - "ai"
  - "agents"
  - "code review"
---

Say Finance asks us for a CSV so they can look into something. I'd probably write the query, check the numbers with whoever asked for it and leave the script somewhere in case they ask again. I've no particular reason to build anything more elaborate than that.

Now suppose they do ask again, and eventually someone uses that file to close the books. If I'm reviewing a change to the export at that point, I'd like to know one thing. If the query leaves out a customer, how would we notice?

That's roughly what I want to know whenever an agent's pull request lands in my queue. I'll admit I skim the code that puts commas in the right places. I want to read the query that decides who gets a row.

<!--more-->

## What deserves scrutiny?

The export didn't change. What changed is that someone started depending on it.

Max Kanat-Alexander has a name for that in his talk [“Does Code Quality Still Matter? It Depends on This”](https://www.youtube.com/watch?v=bU5gDVyu_28). Software sits somewhere between *disposable* and *durable*, and “we will apply engineering rigor to the degree of disposability of the software.” The first month, the export was disposable. Once Finance closed the books on it, it was durable, and nobody told us.

Durability tells me how much to invest in the component: its structure, its tests, someone who owns it. It doesn't tell me how closely to read the change in front of me, and I think those are two different questions. A one-shot migration against production data runs for seconds and nobody will ever maintain it, so there's little point investing in its design. It's still the change I'd read most carefully that day, because it can't be undone.

For the change itself, I end up asking two other things: how bad is it if this is wrong, and would we notice? Those happen to be two of the three risk factors Birgitta Böckeler uses in [To vibe or not to vibe](https://martinfowler.com/articles/exploring-gen-ai/to-vibe-or-not-vibe.html), impact and detectability. Her third is probability. A rounding bug on an admin screen fails loudly and costs little. A filter that drops one customer from the export fails silently, and Finance closes the month on it.

And for the first, one-off version of the export, I'd happily skip a reusable interface, a tidy module structure and tests for cases nobody will hit. I wouldn't skip checking the numbers before they went to Finance. Spending less on a disposable thing means less structure, not unchecked results.

## What can scrutiny catch?

In October 2025, Stephen Toub assigned GitHub's Copilot coding agent an issue in `dotnet/runtime`. The .NET regex parser accepted quantifiers on anchors, patterns like `^*` and `$+`, and the issue proposed rejecting them as invalid. The agent [opened a PR](https://github.com/dotnet/runtime/pull/120638) that did exactly that. Among the test updates in its description is a line saying it had commented out patterns like `(?m)^*` in a file called `RegexRustTests.cs`.

If you've ever reviewed compatibility tests, you can probably guess where this goes.

Toub quoted the line about `RegexRustTests.cs` and asked: “does this mean there are mainstream engines that permit this?” The agent said yes, Rust's engine does, and the tests had been ported from Rust's own suite. Toub's answer: “In that case, we should leave the behavior as-is.” A quantifier on an anchor doesn't hurt anything, follows reasonable rules and is supported by other engines, and the existing tests already covered it. He closed the PR and the issue.

Nothing in the diff looked broken. The parser did what the issue asked. What stopped it was someone reading a filename and asking one question.

There's a smaller version of the same thing in that thread. The agent's description says most major engines, “JavaScript, Python, Java, PCRE”, reject these patterns. That one is easy to check, so I tried it: Python, JavaScript and PCRE2 reject `(?m)^*`, but Java and Perl accept it. It doesn't change the outcome, if anything it strengthens Toub's case, but it's exactly the sort of confident detail nobody checks once the conversation has moved on.

In Toub's [ten-month report](https://devblogs.microsoft.com/dotnet/ten-months-with-cca-in-dotnet-runtime/), 67.9% of the agent's completed PRs in `dotnet/runtime` were merged, against 87.1% for Microsoft engineers. That PR counts against the agent's merge rate. I'd still have wanted it closed.

## What do I owe the person I ask to review?

Here's a pull request that arrives in a lot of queues now. A user writes that tax on some invoices looks wrong after the year change. A model turns that sentence into a full bug report with impact, reproduction steps and likely root causes. A developer pastes the report into an agent and writes “fix this”. The agent opens a large PR with a long, confident description. Then: “Can you take a look?”

Every step was reasonable. The text grew at each one, but the understanding didn't, until all of it landed on the reviewer, who now has to judge both the problem and the fix. Joel Spolsky called it [“a cardinal, fundamental law of programming”](https://www.joelonsoftware.com/2000/04/06/things-you-should-never-do-part-i/) back in 2000: it's harder to read code than to write it. Agents made writing nearly free. Reading costs what it always did.

Toub describes the same cost from the author's side. On a cross-country flight in January he opened nine agent PRs from his phone. Each needed careful review, “the kind that takes at least 30 to 60 minutes per PR”, from colleagues with their own work to do. “A week later, three of those PRs were still open.”

So what would I rather receive? Something like this:

> I can reproduce it with an invoice for work done in December and billed in January. The patch picks the rate from the service date. What I haven't checked is whether that's actually the rule Finance uses. Could we settle that before we merge it?

That's four sentences. The author has reproduced the problem, knows where their knowledge ends and asks for one specific thing. Whether an agent wrote the patch doesn't really matter. The author can explain it, and the line doing most of the work is “what I haven't checked”.

Chat works the same way. If I get a long message pasted from a model and still have to ask what the sender actually wants, the work has moved to me.

The next time I ask someone to take a look, I'd like to be able to tell them what I checked and what I'm still unsure about. Otherwise, what exactly am I asking them to review?

## The talk, slide by slide

This post grew out of a talk. If you saw it, here are the slides and what I say on each. Click into the deck and use the arrow keys, or download the PDF.

I generated the presentation with help from Claude, ChatGPT and OpenCode. It draws on the sources listed below, notes I’ve kept over the years, and input from friends and colleagues.

{{< slides src="/talks/where-attention-goes/" pdf="/talks/where-attention-goes/where-attention-goes.pdf" title="Where should human attention go?" theme="dark" >}}

{{< slide n="1" title="Where should human attention go?" >}}
There's a lot of code. Most of it is checked by machines, or by nobody. A few places deserve a human's full attention.

The question isn't whether to use agents. It's where to spend the scarce thing: a human who understands.
{{< /slide >}}

{{< slide n="2" title="Two questions" >}}
The talk has two parts, and they're linked. Attention is how we pay for quality, and quality tells us where attention is worth paying.

- **Part 1, quality:** which code deserves rigor, and how do we make rigor cheap enough to afford?
- **Part 2, attention:** where does a human still need to read, in the code and in what we send each other?
{{< /slide >}}

{{< slide n="3" title="Every outcome is understanding × execution" >}}
Kanat-Alexander starts here: everything you want from software depends on understanding it, and on executing on that understanding.

Treat the multiplication as an illustration, not a formula. Agents make the execution side very tall. The same height is worth much more on a wider base, so how much you gain from agents depends on how well the code is understood.

Spolsky's [Law of Leaky Abstractions](https://www.joelonsoftware.com/2002/11/11/the-law-of-leaky-abstractions/) fits agents well: “the abstractions save us time working, but they don't save us time learning.” An agent is the newest abstraction. Code quality sits on the understanding side. It isn't there to feel nice, and it isn't mainly about correctness.
{{< /slide >}}

{{< slide n="4" title="Structure is the reason we write code at all" >}}
Kanat-Alexander shows a map of the Chromium codebase. Nobody can describe all of Chromium, but anyone can describe its URL parser. The deck lets you toggle between *Instructions* and *Components*: the parts are the same, but only one view can be reasoned about piece by piece. The component labels are real Chromium top-level directories. The layout is an illustration, not a dependency map.

The code makes the same point at small scale. Both snippets try to pull the host out of a URL. Give them `http://[::1]:8080/`. [`GURL`](https://source.chromium.org/chromium/chromium/src/+/main:url/gurl.h), Chromium's URL class, returns `[::1]`. The inline version cuts at the first colon and returns `[`. It also accepts any scheme and doesn't lowercase the host. For the http and https URLs this code accepts, `GURL` hands back a canonical host or says the URL isn't valid, and you can know that without reading its implementation. With the inline version, a reviewer has to read every line to find out what it does.

That's why “the agent wrote it and the tests pass” isn't the whole story for durable code. Structure is what lets the next person, or the next agent, understand it. In Fowler's words from *Refactoring*: “Any fool can write code that a computer can understand. Good programmers write code that humans can understand.”
{{< /slide >}}

{{< slide n="5" title="Every change carries two risks" >}}
Kanat-Alexander says every postmortem he has read comes down to two things. The system was too hard to understand, or someone made it harder.

- **Risk 1, now:** the change breaks something. That failure is loud, and we have lots of machinery for it: tests, monitoring, customers.
- **Risk 2, later:** the change makes the system harder to understand. That failure is quiet. Almost no tool tells you a change made the system harder to understand. A human reading the structure does.

The chart redraws Fowler's [Design Stamina Hypothesis](https://martinfowler.com/bliki/DesignStaminaHypothesis.html). Neglecting design gets you further at first, then the curve flattens. Fowler is careful to call it a hypothesis, with no objective proof, and he places the payoff line at “usually weeks not months.” That's his judgment.

The numbers come from a separate study, Tornhill and Borg's [Code Red](https://arxiv.org/abs/2203.04374), which Fowler later added to [Is High Quality Software Worth the Cost?](https://martinfowler.com/articles/is-quality-worth-cost.html) Across 39 proprietary codebases, files that CodeScene rated *Alert* averaged 15 times as many reported Jira defects per file as files rated *Healthy*, and 124% more time in development. That's an association in those codebases. It doesn't test where Fowler's payoff line sits.
{{< /slide >}}

{{< slide n="6" title="Match rigor to durability, then make rigor cheap" >}}
Four things decide where code sits on the scale: the consequences of failure, the cost of replacing it, how many people and systems depend on it, and the cost of maintaining it. If all four are low, the code is disposable. If all four are high, it's durable.

Kanat-Alexander's rule: “We will apply engineering rigor to the degree of disposability of the software.” AI makes disposable software common, and there you can spend less on structure. You still check the answer. Durable software isn't going away. There will be more of it, and its structure matters more than ever. Spolsky drew a similar map in 2002 with [Five Worlds](https://www.joelonsoftware.com/2002/05/06/five-worlds/), where throwaway code is one of the worlds. Agents moved a lot of work into it.

Rigor has a human part and an automated part, shown as the two halves of each bar. Making rigor cheap means moving it from the first to the second: the same rigor with less human time. Once rigor is cheap, guessing wrong about where something sits costs little.
{{< /slide >}}

{{< slide n="7" title="Disposable or durable is a scale, not a label" >}}
Disposability belongs to a component, not only to an app. The made-up invoicing platform on the slide leans durable as a system, because it holds money, tax and contracts. Most of its code by volume leans disposable: admin screens, data mapping, templates, scripts.

Context matters in two ways. First, consequences alone can pull something towards durable. Migration scripts are thrown away after they run, but they're irreversible on production data. When unsure, lean durable. Second, things drift. A CSV export is disposable for one analysis, and durable once finance closes the month on it. Code gains dependents and moves towards durable without anyone saying so.

Review demands vary by repository too. In Toub's report, agent PRs drew 3.73 review comments per 100 changed lines in `dotnet/runtime` and 0.37 in the MCP C# SDK, a greenfield project started in 2025. These are two different repositories, and a young SDK still has a durable public API, so I read it as how much review depends on context, not as a measure of durability.
{{< /slide >}}

{{< slide n="8" title="Two levers that free up attention" >}}
**Lever A: make more things disposable.** Isolate it, let nothing depend on it, keep a durable fallback, and give it an end date. Kanat-Alexander calls this a new discipline of software engineering. Fowler's [Sacrificial Architecture](https://martinfowler.com/bliki/SacrificialArchitecture.html) is an older version of the idea: “often the best code you can write now is code you'll discard in a couple of years time.” His caveat matters too. Knowing code is sacrificial doesn't mean abandoning its internal quality.

**Lever B: make rigor cheap.** Standardize, so there is less to reason about. Run checks in the workflow, so nobody has to opt in. Make testing easy. Turn strictness to the maximum on day one. Toub's [ten-month report](https://devblogs.microsoft.com/dotnet/ten-months-with-cca-in-dotnet-runtime/) is the best evidence for this lever. At launch the agent couldn't build or run tests. The team opened the firewall to its package feeds, wrote down its conventions and added setup steps. Agent PRs created before those changes merged 38% of the time, and 69% after. Several things changed at once, but Toub's own conclusion is that “preparation matters more than the model.”
{{< /slide >}}

{{< slide n="9" title="A PR nobody upstream understood" >}}
This is a composite scenario, and every step in it is normal on its own. An end user notices a symptom. A model expands it into a confident bug report. A developer pastes that into an agent and writes “fix this.” The agent opens a large PR with a long description. Then someone asks you to take a look.

The amount of text grows at every step. The amount of understanding doesn't, until it all lands on the reviewer at once. More text along the way did not mean more understanding. Often it meant less, because the work looked finished.
{{< /slide >}}

{{< slide n="10" title="Writing got cheap. Reading didn't." >}}
In 2000, Spolsky called it “a cardinal, fundamental law of programming”: [it's harder to read code than to write it](https://www.joelonsoftware.com/2000/04/06/things-you-should-never-do-part-i/). Agents widened that gap. Writing is now nearly free, and reading costs what it always did.

Toub opened nine agent PRs from his phone during a flight. Each needed at least 30 to 60 minutes of careful review, from colleagues who had their own work to do. A week later, three were still open. “One person with good judgment and a phone can generate PRs faster than a team can review them.”

His `dotnet/runtime` numbers over ten months:

- 878 agent PRs.
- 67.9% of the agent's completed PRs merged, against 87.1% for Microsoft engineers.
- 16.5 comments on the average merged agent PR, against 12.4 for human PRs. The count includes the agent's replies and bot messages.
- 3 of 535 merged agent PRs reverted, against 33 of 4,251 other merged PRs. Toub notes that the samples are too small for the difference to mean much.

These numbers describe review workload. They can't tell us why quality held. That workload also lands on a few people: the top two reviewers wrote 36% of all human feedback on agent PRs.

The ground rule I propose is the cheapest fix for the chain on the previous slide: **the author can explain the intent and what the change does, without the agent in the room.** Using an agent is fine. Handing the understanding to the reviewer is not.
{{< /slide >}}

{{< slide n="11" title="When does a human need to read the code?" >}}
Two questions decide how much reading a change needs: how bad is it if this is wrong, and would we notice? Those are two of the three risk factors Birgitta Böckeler uses in [To vibe or not to vibe](https://martinfowler.com/articles/exploring-gen-ai/to-vibe-or-not-vibe.html): probability, impact and detectability. The matrix leaves out probability. Her sanity check: “Would you ship this if you were on call tonight?”

Each cell gets a review mode adapted from Rouan Wilsenach's [Ship / Show / Ask](https://martinfowler.com/articles/ship-show-ask.html). In his version, Ship merges directly, Show merges and invites feedback afterwards, and Ask waits for review before merging. Pairing the modes with the risk factors, and sampling the output under Show, are my additions:

- **Low impact, fails loudly → Ship.** Let machines check it, and generate it all the way.
- **Low impact, fails silently → Show.** Merge, then sample what it produces instead of reading the code first.
- **High impact, fails loudly → Ask.** Check that the tests that would catch a failure exist, then read the diff.
- **High impact, fails silently → Ask, and read every line.** A human owns the specification and the test cases.

Silent failures are where human reading pays off most. Toub's warning belongs here: agents can write tests that assert the current, wrong behaviour, and “such tests create false confidence and will cause future correct fixes to appear as regressions.”

In every cell, read the structure: new dependencies, new patterns and crossed boundaries. You can skip generated lines. You can't skip the shape they give the system.
{{< /slide >}}

{{< slide n="12" title="Who is this text actually for?" >}}
The same chain happens in chat. You get a long message pasted from a model, and you still have to ask what the sender wants. Often it won't be read at all. It'll be fed into another model. You end up with two experts and two models, and no expertise exchanged.

This isn't anti-AI. Using a model to think something through is great. The agreement is about what we hand to each other:

1. Lead with your own words.
2. Link the conversation instead of pasting it.
3. Say what you didn't verify.
4. Don't send what you wouldn't read yourself. That includes tickets and PR descriptions.

Fowler put the reason well: “I want understanding to grow in my brain, not the LLM's transient session.”
{{< /slide >}}

{{< slide n="13" title="What this means for…" >}}
In the room, I pick the column for whoever is listening.

- **Developers:** explain the change without the agent. Write the PR description yourself. Spend your reading on silent, high-impact code and on anything that changes the structure.
- **Team leads:** plan for review capacity, not output. Name owners for the code that must be read. Model the communication norm in your own messages.
- **Decision makers:** decide which systems are durable, and fund them like it. Invest in cheap rigor through standards, tooling and test infrastructure. Build safe places for disposable work.
{{< /slide >}}

{{< slide n="14" title="So, does code quality still matter?" >}}
Kanat-Alexander's answer is durability: how long the code will need looking after decides how much to invest in the component. I add a second question: how closely to read each change, which depends on impact and detectability.

- **Disposable code: less.** Skip the reusable design. Still check the answer.
- **Durable code: yes.** Structure matters more than ever. Someone has to understand it next year.
- **Each change: it depends** on the impact if it's wrong and whether you'd notice. A one-shot migration deserves the closest read of the day.
- **Does it have to be expensive? No.** Standards, checks in the workflow, easy tests and strictness make it cheap.

Questions to take home:

1. Which parts of your system would you want a human to have read line by line?
2. Could the author of your last merged PR explain it without the agent?
3. Where is disposable code quietly becoming durable?
4. What one check could run in your workflow tomorrow, so nobody has to remember it?
{{< /slide >}}

{{< slide n="15" title="Sources" >}}
**The frame**

- Max Kanat-Alexander, [“Does Code Quality Still Matter? It Depends on This”](https://www.youtube.com/watch?v=bU5gDVyu_28), AI Engineer, 2026. The durability framework, Part 1 and Kanat-Alexander's part of the closing answer summarise and paraphrase this talk.

**Joel Spolsky**

- [Things You Should Never Do, Part I](https://www.joelonsoftware.com/2000/04/06/things-you-should-never-do-part-i/), 2000
- [Five Worlds](https://www.joelonsoftware.com/2002/05/06/five-worlds/), 2002
- [The Law of Leaky Abstractions](https://www.joelonsoftware.com/2002/11/11/the-law-of-leaky-abstractions/), 2002

**Martin Fowler and martinfowler.com**

- Martin Fowler, *Refactoring*, Addison-Wesley, 1999
- Martin Fowler, [Design Stamina Hypothesis](https://martinfowler.com/bliki/DesignStaminaHypothesis.html), 2007
- Martin Fowler, [Is High Quality Software Worth the Cost?](https://martinfowler.com/articles/is-quality-worth-cost.html), 2019, with the 2024 addendum on Tornhill & Borg
- Martin Fowler, [Sacrificial Architecture](https://martinfowler.com/bliki/SacrificialArchitecture.html), 2014
- Martin Fowler, [Fragments: April 29, 2026](https://martinfowler.com/fragments/2026-04-29.html)
- Birgitta Böckeler, [To vibe or not to vibe](https://martinfowler.com/articles/exploring-gen-ai/to-vibe-or-not-vibe.html), 2025
- Rouan Wilsenach, [Ship / Show / Ask](https://martinfowler.com/articles/ship-show-ask.html), 2021
- Margaret-Anne Storey on cognitive debt, in Fowler's [Fragments: April 2, 2026](https://martinfowler.com/fragments/2026-04-02.html)

**Stephen Toub and dotnet/runtime**

- [Ten Months with Copilot Coding Agent in dotnet/runtime](https://devblogs.microsoft.com/dotnet/ten-months-with-cca-in-dotnet-runtime/), .NET Blog, March 2026
- [Migrating the GitHub Copilot runtime to Rust, using Copilot](https://github.blog/ai-and-ml/generative-ai/migrating-the-github-copilot-runtime-to-rust-using-copilot/), GitHub Blog, September 2026
- [dotnet/runtime#120638](https://github.com/dotnet/runtime/pull/120638), the closed regex PR and its review, October 2025

**Research**

- Adam Tornhill and Markus Borg, [Code Red: The Business Impact of Code Quality](https://arxiv.org/abs/2203.04374), TechDebt 2022

**Also**

- K. Niederhoffer et al., [AI-Generated “Workslop” Is Destroying Productivity](https://hbr.org/2025/09/ai-generated-workslop-is-destroying-productivity), HBR, 2025, and the critique by Jason Collins, [Is there an AI workslop problem?](https://blog.jcx.au/posts/is-there-an-ai-workslop-problem) The talk mentions the survey as a signal, not a measurement.
- Chromium source: [url/gurl.h](https://source.chromium.org/chromium/chromium/src/+/main:url/gurl.h)

The understanding × execution panels, the rigor bars, the invoicing platform and the PR chain are illustrations made for this talk, not measurements.
{{< /slide >}}
