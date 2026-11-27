---
title: "Where should human attention go?"
date: 2026-11-16
draft: true
description: "Code quality when agents write most of the code: which code deserves rigor, how to make rigor cheap, and where a human still needs to read."
categories:
  - "talks"
tags:
  - "code quality"
  - "ai"
  - "agents"
  - "code review"
---

Agents now write a large share of our code, and a growing share of the text we send each other. That raises a question that sounds simple: does code quality still matter? This is the talk I give on that question. Below are the slides, followed by what I say on each one.

The short version: quality still depends on a human understanding the right parts. The talk is about finding those parts, and about making everything else cheap.

<!--more-->

{{< slides src="/talks/where-attention-goes/" pdf="/talks/where-attention-goes/where-attention-goes.pdf" title="Where should human attention go?" theme="dark" >}}

The framework comes from Max Kanat-Alexander's talk [“Does Code Quality Still Matter? It Depends on This”](https://www.youtube.com/watch?v=bU5gDVyu_28). Evidence and pushback come from Joel Spolsky, Martin Fowler and the authors on his site, and Stephen Toub's reports on running coding agents in `dotnet/runtime`. Sources are listed at the end.


{{< slide n="1" title="Where should human attention go?" >}}
The picture is the whole argument. There's a lot of code. Most of it is checked by machines, or by nobody. A few places deserve a human's full attention.

The question isn't whether to use agents. It's where to spend the scarce thing: a human who understands.
{{< /slide >}}

{{< slide n="2" title="Two questions" >}}
The talk has two parts, and they're linked. Attention is how we pay for quality, and quality tells us where attention is worth paying.

- **Part 1, quality:** which code deserves rigor, and how do we make rigor cheap enough to afford?
- **Part 2, attention:** where does a human still need to read, in the code and in what we send each other?
{{< /slide >}}

{{< slide n="3" title="Every outcome is understanding × execution" >}}
Kanat-Alexander starts here: everything you want from software depends on understanding it, and on executing on that understanding.

It's a product, not a sum. Agents make the execution side very tall. If the understanding side stays thin, the result stays small, and can end up smaller than before agents.

Joel Spolsky's *Law of Leaky Abstractions* fits agents well: “the abstractions save us time working, but they don't save us time learning.” An agent is the newest abstraction. Code quality sits on the understanding side. It isn't there to feel nice, and it isn't mainly about correctness.
{{< /slide >}}

{{< slide n="4" title="Structure is the reason we write code at all" >}}
Kanat-Alexander shows a map of the Chromium codebase. Nobody can describe all of Chromium, but anyone can describe its URL parser. In the live deck, toggle between *Instructions* and *Components*: the parts are the same, but only one view can be reasoned about piece by piece. The component labels are real Chromium top-level directories. The layout is an illustration, not a dependency map.

The code shows the same point at small scale. `GURL` is Chromium's URL class, and its name is a promise: give it a URL and it hands back a valid, canonical host, or tells you the URL isn't one. The inline version looks fine and works for the demo. It also gets uppercase schemes, other schemes and IPv6 literals wrong, and a reviewer has to read every line to find that out.

That's why “the agent wrote it and the tests pass” isn't the whole story for durable code. Structure is what lets the next person, or the next agent, understand it. Or, in Fowler's words from *Refactoring*: “Any fool can write code that a computer can understand. Good programmers write code that humans can understand.”
{{< /slide >}}

{{< slide n="5" title="Every change carries two risks" >}}
Kanat-Alexander says every postmortem he has read comes down to two things. The system was too hard to understand, or someone made it harder.

- **Risk 1, now:** the change breaks something. That failure is loud, and we have lots of machinery for it: tests, monitoring, customers.
- **Risk 2, later:** the change makes the system harder to understand. That failure is quiet. Almost no tool tells you a change made the system harder to understand. A human reading the structure does.

The chart redraws Fowler's [Design Stamina Hypothesis](https://martinfowler.com/bliki/DesignStaminaHypothesis.html). Neglecting design gets you further at first, then the curve flattens. Fowler is careful to call it a hypothesis, with no objective proof. But he places the payoff line at “usually weeks not months.” The closest thing to data is the Tornhill and Borg study Fowler added to [Is High Quality Software Worth the Cost?](https://martinfowler.com/articles/is-quality-worth-cost.html) in 2024. Across 39 codebases, issues in low-quality code took more than twice as long to resolve, and that code had 15 times the defect density.
{{< /slide >}}

{{< slide n="6" title="Match rigor to durability, then make rigor cheap" >}}
Four things decide where code sits on the scale: the consequences of failure, the cost of replacing it, how many people and systems depend on it, and the cost of maintaining it. If all four are low, the code is disposable. If all four are high, it's durable.

Kanat-Alexander's rule: “We will apply engineering rigor to the degree of disposability of the software.” AI makes disposable software common, and quality doesn't matter for it. Durable software isn't going away. There will be more of it, and quality matters more than ever there. Spolsky drew a similar map in 2002 with [Five Worlds](https://www.joelonsoftware.com/2002/05/06/five-worlds/), where throwaway code is one of the worlds. Agents moved a lot of work into it.

The key move is the bars. Rigor has a human part and an automated part. Making rigor cheap means moving it from the first to the second: the same rigor with less human time. Once rigor is cheap, guessing wrong about where something sits costs little.
{{< /slide >}}

{{< slide n="7" title="Disposable or durable is a lean, not a label" >}}
Disposability belongs to a component, not only to an app. The made-up invoicing platform on the slide leans durable as a system, because it holds money, tax and contracts. Most of its code by volume leans disposable: admin screens, data mapping, templates, scripts.

Context matters in two ways. First, consequences alone can pull something towards durable. Migration scripts are thrown away after they run, but they're irreversible on production data. When unsure, lean durable. Second, things drift. A CSV export is disposable for one analysis, and durable once finance closes the month on it. Code gains dependents and moves towards durable without anyone saying so.

Stephen Toub's data shows how big the difference can be. The same coding agent drew 0.37 review comments per 100 lines in the MCP C# SDK, a greenfield project started in 2025, and 3.73 in `dotnet/runtime`.
{{< /slide >}}

{{< slide n="8" title="Two levers that free up attention" >}}
There's one lever for each end of the scale.

**Lever A: make more things disposable.** Isolate it, let nothing depend on it, keep a durable fallback, and give it an end date. Kanat-Alexander calls this a new discipline of software engineering. Fowler's [Sacrificial Architecture](https://martinfowler.com/bliki/SacrificialArchitecture.html) is an older version of the idea: “often the best code you can write now is code you'll discard in a couple of years time.” His caveat matters too. Knowing code is sacrificial doesn't mean abandoning its internal quality.

**Lever B: make rigor cheap.** Standardize, so there is less to reason about. Run checks in the workflow, so nobody has to opt in. Make testing easy. Turn strictness to the maximum on day one. Toub's [ten-month report](https://devblogs.microsoft.com/dotnet/ten-months-with-cca-in-dotnet-runtime/) is the best evidence for this lever. At launch the agent couldn't build or run tests. Once the team fixed the environment and wrote down their conventions, its success rate went from 38% to 69%. In his words: “preparation matters more than the model.”
{{< /slide >}}

{{< slide n="9" title="A PR nobody upstream understood" >}}
This is a composite scenario, and every step in it is normal on its own. An end user notices a symptom. A model expands it into a confident bug report. A developer pastes that into an agent and writes “fix this.” The agent opens a large PR with a long description. Then someone asks you to take a look.

The amount of text grows at every step. The amount of understanding doesn't, until it all lands on the reviewer at once. More text along the way did not mean more understanding. Often it meant less, because the work looked finished.
{{< /slide >}}

{{< slide n="10" title="Writing got cheap. Reading didn't." >}}
In 2000, Spolsky called it “a cardinal, fundamental law of programming”: [it's harder to read code than to write it](https://www.joelonsoftware.com/2000/04/06/things-you-should-never-do-part-i/). Agents widened that gap. Writing is now nearly free, and reading costs what it always did.

Toub describes opening nine agent PRs from his phone before a flight. Each one needed at least 30 to 60 minutes of careful review, from colleagues who had their own work to do. “One person with good judgment and a phone can generate PRs faster than a team can review them.”

His `dotnet/runtime` numbers over ten months:

- 878 agent PRs.
- A success rate of 67.9% for the agent, against 87.1% for Microsoft engineers.
- 16.5 review comments per merged agent PR, against 12.4 for human PRs.
- A revert rate of 0.6%, against 0.8% for other PRs.

Quality held because humans carried the review.

The ground rule I propose is the cheapest fix for the chain on the previous slide: **the author can explain the intent and what the change does, without the agent in the room.** Using an agent is fine. Handing the understanding to the reviewer is not.
{{< /slide >}}

{{< slide n="11" title="When does a human need to read the code?" >}}
Two questions decide how much reading a change needs: how bad is it if this is wrong, and would we notice? Birgitta Böckeler uses the same factors in [To vibe or not to vibe](https://martinfowler.com/articles/exploring-gen-ai/to-vibe-or-not-vibe.html): probability, impact and detectability. Her sanity check: “Would you ship this if you were on call tonight?”

Each cell gets a review mode from Rouan Wilsenach's [Ship / Show / Ask](https://martinfowler.com/articles/ship-show-ask.html):

- **Low impact, fails loudly → Ship.** Let machines check it, and generate it all the way.
- **Low impact, fails silently → Show.** Sample the output instead of reading the code.
- **High impact, fails loudly → Ask.** Check that the tests that would catch a failure exist, then read the diff.
- **High impact, fails silently → Ask, and read every line.** A human owns the specification and the test cases.

Silent failures are where human reading pays off most. Toub's warning belongs here: agents write tests that assert the current, wrong behaviour, and “such tests create false confidence and will cause future correct fixes to appear as regressions.”

In every cell, read the structure: new dependencies, new patterns and crossed boundaries. You can skip generated lines. You can't skip the shape they give the system.
{{< /slide >}}

{{< slide n="12" title="Who is this text actually for?" >}}
The same chain happens in chat. A wall of text pasted from a model won't be read. It'll be fed into another model. You end up with two experts and two models, and no expertise exchanged.

This isn't anti-AI. Using a model to think something through is great. The agreement is about what we hand to each other:

1. Lead with your own words.
2. Link the conversation instead of pasting it.
3. Say what you didn't verify.
4. Don't send what you wouldn't read yourself. That includes tickets and PR descriptions.

Fowler put the reason well: “I want understanding to grow in my brain, not the LLM's transient session.” HBR's 2025 [“workslop” survey](https://hbr.org/2025/09/ai-generated-workslop-is-destroying-productivity) suggests the problem is common. Its numbers are self-reported and its method [has been criticised](https://www.jasoncollins.blog/posts/is-there-an-ai-workslop-problem), so treat it as a signal, not a measurement.
{{< /slide >}}

{{< slide n="13" title="What this means for…" >}}
- **Developers:** explain the change without the agent. Write the PR description yourself. Spend your reading on silent, high-impact code and on anything that changes the structure.
- **Team leads:** plan for review capacity, not output. Name owners for the code that must be read. Model the communication norm in your own messages.
- **Decision makers:** decide which systems are durable, and fund them like it. Invest in cheap rigor through standards, tooling and test infrastructure. Build safe places for disposable work.
{{< /slide >}}

{{< slide n="14" title="So, does code quality still matter?" >}}
Kanat-Alexander's answer is more than “it depends”. It depends on one thing: how durable the code is.

- **For disposable code: no.** Generate it, check that it does the job, and throw it away.
- **For durable code: yes**, more than ever. That's where human reading belongs.
- **Does it have to be expensive? No.** Standards, checks in the workflow, easy tests and strictness make it cheap.

Questions to take home:

1. Which parts of your system would you want a human to have read line by line?
2. Could the author of your last merged PR explain it without the agent?
3. Where is disposable code quietly becoming durable?
4. What one check could run in your workflow tomorrow, so nobody has to remember it?
{{< /slide >}}

{{< slide n="15" title="Sources" >}}
**The frame**

- Max Kanat-Alexander, [“Does Code Quality Still Matter? It Depends on This”](https://www.youtube.com/watch?v=bU5gDVyu_28), AI Engineer, 2026. Part 1 and the closing answer summarise and paraphrase this talk.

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

**Stephen Toub**

- [Ten Months with Copilot Coding Agent in dotnet/runtime](https://devblogs.microsoft.com/dotnet/ten-months-with-cca-in-dotnet-runtime/), .NET Blog, March 2026
- [Migrating the GitHub Copilot runtime to Rust, using Copilot](https://github.blog/ai-and-ml/generative-ai/migrating-the-github-copilot-runtime-to-rust-using-copilot/), GitHub Blog, September 2026

**Also**

- K. Niederhoffer et al., [AI-Generated “Workslop” Is Destroying Productivity](https://hbr.org/2025/09/ai-generated-workslop-is-destroying-productivity), HBR, 2025, and the critique by Jason Collins, [Is there an AI workslop problem?](https://www.jasoncollins.blog/posts/is-there-an-ai-workslop-problem)
- Chromium source: [url/gurl.h](https://source.chromium.org/chromium/chromium/src/+/main:url/gurl.h)

The understanding × execution panels, the rigor bars, the invoicing platform and the PR chain are illustrations made for this talk, not measurements.
{{< /slide >}}
