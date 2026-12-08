---
title: "Spy vs Spy: The AI Arms Race"
description: If AI can discover vulnerabilities and threaten encryption, can it also protect us? Exploring the emerging AI cybersecurity arms race and the challenges of keeping pace.
pubDate: 'Dec 08 2026'
heroImage: '/src/assets/images/destruction.jpg'
theme: '#fff6a5'
categories:
    - "ai"
cta: "I've spent over 25 years building, maintaining and modernising digital platforms. Talk to me about makeing your digital infrastructure more resilient, adaptable and ready for an AI-driven future."
---
![Spy vs Spy cartoon strip](/images/spy-v-spy.png)

I used to love *Spy vs. Spy* in MAD magazine. Two almost identical characters, one dressed in black and the other in white, endlessly inventing increasingly elaborate ways to outwit one another.

Neither ever really wins. Every technological advantage is temporary, every ingenious invention eventually has a countermeasure, and the whole thing usually ends in an explosion.

It feels like a fairly accurate representation of where we're heading with AI and cybersecurity.

In my previous article, *The AI Apocalypse Doesn't Need Sentience*, I explored the potential for hostile nation-states to use AI to conduct cyberwarfare on an unprecedented scale.

But there's another side to that argument.

If AI is becoming increasingly capable of compromising digital infrastructure, surely it's becoming increasingly capable of protecting it?

## Fighting fire with fire

Much of the conversation surrounding AI and cybersecurity focuses on its offensive capabilities.

AI discovering vulnerabilities, compromising networks, analysing stolen information and automating activities that previously required teams of highly skilled individuals.

But none of those capabilities is inherently offensive.

If an AI can discover a vulnerability in a piece of software, why wouldn't the organisation responsible for that software deploy AI to discover it first?

Why couldn't every major digital platform have AI agents continuously attempting to compromise controlled replicas of its own infrastructure?

Penetration testing has traditionally been something organisations undertake periodically. It's a snapshot of the security of a system at a particular moment in time.

But software doesn't stand still. Dependencies change, new features are introduced, infrastructure evolves and previously undiscovered vulnerabilities emerge.

AI could make penetration testing a continuous activity rather than a scheduled event.

It could also help monitor infrastructure, identify unusual behaviour, investigate incidents and recommend or implement fixes.

Much of this is already happening in various forms. What's interesting is how far we might be able to take it as AI becomes more capable and autonomous.

The same technological advances that are making cyberattacks more sophisticated could make our defences considerably more effective.

## Does the defender actually have the advantage?

There's a well-established argument in cybersecurity that the attacker only needs to find one vulnerability, whereas the defender needs to protect against every possible vulnerability.

It's a fundamentally unfair arrangement.

But the defender has something the attacker doesn't necessarily have: context.

As a developer, if somebody asked me to find a vulnerability in a website, I'd much rather have access to its entire codebase, infrastructure configuration, database architecture and application logs than be restricted to what I could establish from the outside.

An organisation could give a defensive AI access to that context.

It could understand how the application was built, how its components interact, what constitutes normal behaviour and where sensitive information resides.

It could assess proposed changes before they reach production and identify potential security implications that a developer might have overlooked.

An attacker may be using an equally capable AI, but they're potentially working with considerably less information.

For years, we've had access to enormous quantities of information about our own systems without necessarily having the resources to make sense of all of it.

AI could allow us to capitalise on an advantage we've always had.

## What about encryption?

Recent discussions about AI's emerging ability to contribute to cryptographic research have been particularly interesting.

Encryption has always felt like one of the more reassuring aspects of digital security. Properly implemented modern encryption relies on mathematical problems for which there are no known practical solutions without the appropriate key.

An AI can't simply think harder and arrive at a randomly generated encryption key.

But what if it discovers something about the underlying mathematics that we haven't?

AI is beginning to demonstrate an ability to contribute to cryptographic research, including identifying weaknesses in experimental algorithms and simplified versions of established cryptographic systems.

That's not the same as breaking the encryption protecting our bank accounts, but it's a development worth paying attention to.

And again, surely this works both ways?

If AI can discover weaknesses in cryptographic algorithms, can it also help us design stronger ones?

Could we deploy competing AI systems, one proposing new cryptographic techniques and another attempting to find weaknesses in them?

An accelerated cycle of invention, scrutiny and refinement.

It wouldn't be quite as simple as asking ChatGPT to invent some encryption and another AI to break it. The inability of one AI to compromise an algorithm isn't proof that the algorithm is secure.

Cryptography requires rigorous mathematical analysis, independent scrutiny and extensive testing.

But AI could potentially accelerate that research considerably.

The question is whether our ability to develop stronger encryption can keep pace with our ability to discover weaknesses in existing encryption.

And perhaps more importantly, whether we can deploy it quickly enough.

## The problem isn't necessarily finding the solution

I've spent over 25 years developing software, and one of the things that fascinates me about AI-assisted development is how it's exposing the things that actually slow us down.

Writing code is becoming considerably faster.

But agreeing what needs to be done, testing it, approving it and getting it into production hasn't necessarily become any quicker.

Imagine an AI discovers a serious vulnerability in a widely used piece of software. Within minutes, another AI has identified the problem and produced a fix.

Brilliant.

Now try deploying that fix across millions of websites, applications, servers and devices.

Some of them are running outdated software. Some rely on dependencies that are no longer maintained. Some are so heavily customised that applying an update could break something else.

Some are running critical infrastructure where taking a system offline, even briefly, has serious consequences.

And some belong to organisations that don't even know they're vulnerable.

We're already confronting a version of this problem with quantum computing. Cryptographic standards designed to resist quantum attacks exist, but migrating the world's digital infrastructure to use them is an enormous undertaking.

AI could accelerate the discovery of vulnerabilities and the development of solutions without necessarily accelerating our ability to deploy those solutions at the same rate.

**The greatest danger might not be that AI discovers vulnerabilities we cannot fix. It might be that AI discovers vulnerabilities faster than we can deploy the fixes.**

## The technical debt time bomb

This makes me wonder whether technical debt is about to become a much more significant security concern.

For decades, organisations have accumulated technical debt because addressing it hasn't always been commercially justifiable.

If something works, why spend money replacing it?

I've encountered countless examples of organisations running software long after its intended lifespan. Often, the cost and disruption associated with replacing it outweigh the perceived risk of leaving it alone.

That calculation could change quite dramatically if AI accelerates the discovery and exploitation of vulnerabilities.

But there's a potentially positive side to this, too.

AI could significantly reduce the cost of addressing technical debt. It could help developers understand undocumented codebases, write automated tests, modernise legacy applications and replace outdated dependencies.

Perhaps AI won't kill off legacy technologies after all. Perhaps it'll make maintaining them economically viable in circumstances where it previously wasn't.

The distinction will be between organisations that actively maintain their software and those that simply hope it continues working.

Technical debt has always been a liability.

AI might make the interest considerably more expensive.

## Who guards the guards?

Of course, there's an obvious problem with deploying autonomous AI to protect our digital infrastructure.

To be genuinely effective, a defensive AI may need access to some of the most sensitive parts of an organisation's systems.

It might need to inspect source code, analyse network traffic, access application logs and make changes to infrastructure.

In other words, we're potentially creating an extraordinarily attractive target for the very people we're trying to defend ourselves against.

What happens if somebody compromises the defensive AI?

What happens if it misinterprets legitimate activity as an attack and starts shutting down essential services?

What happens if it introduces a vulnerability while attempting to fix another one?

Giving an AI unrestricted access to production infrastructure would introduce a whole new category of security risk.

The safeguards would need to exist independently of the AI itself. Restricted permissions, isolated testing environments, independently enforced policies and mechanisms for reversing changes.

We can't simply replace our trust in software with our trust in artificial intelligence.

And we certainly shouldn't assume that because an AI is working on our behalf, everything it does is in our best interests.

## The democratisation of defence

In my previous article, I focused on nation-states because their motivations are fundamentally different from those of conventional cybercriminals.

A hostile government doesn't necessarily need to make money from a cyberattack. Destabilising another country might be sufficient justification for committing enormous resources to an operation.

But what happens to smaller organisations caught up in this arms race?

A multinational bank can afford dedicated cybersecurity teams, sophisticated monitoring systems and significant investment in AI.

A small business running a WordPress website probably can't.

One of the more encouraging possibilities is that AI could democratise access to sophisticated cybersecurity capabilities in much the same way it's democratising access to software development.

Smaller organisations could benefit from security analysis, monitoring and remediation that would previously have been prohibitively expensive.

Hosting companies, software vendors and infrastructure providers could increasingly incorporate these capabilities into their services.

But that outcome isn't guaranteed.

If effective AI-powered defences remain expensive, we could instead see a widening divide between organisations capable of protecting themselves and those that aren't.

And given how interconnected our digital infrastructure is, somebody else's inadequate security can very quickly become our problem.

## Nobody wins Spy vs. Spy

The thing about *Spy vs. Spy* is that neither character ever achieves a permanent advantage.

Every invention prompts another invention. Every successful attack informs the next defence. The sophistication of their technology increases, but the conflict never really ends.

I suspect AI-enabled cybersecurity will look remarkably similar.

Offensive AI will become more capable. Defensive AI will become more capable. Both will learn from the other, and neither side can afford to stand still.

But I don't necessarily think that's a reason to be pessimistic.

There's a genuine possibility that AI could make our digital infrastructure more secure than it has ever been. It could help us identify weaknesses before they're exploited, respond to incidents more quickly and address decades of accumulated technical debt.

What concerns me is whether the organisations responsible for that infrastructure can evolve at the same speed as the technology.

We can develop increasingly sophisticated encryption, but we need to be able to replace it.

We can discover vulnerabilities, but we need to be able to deploy the fixes.

We can automate our defences, but we need to ensure those defences don't become vulnerabilities themselves.

Perhaps the winners of the AI arms race won't be those with the most intelligent AI.

Perhaps they'll be those capable of doing something with what it discovers.

The intelligence might be artificial.

The agility still needs to be human.