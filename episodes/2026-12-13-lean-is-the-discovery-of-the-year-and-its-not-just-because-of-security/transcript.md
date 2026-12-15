---
title: "Lean Is The Discovery Of The Year (And It’s Not Just Because Of Security)"
video_id: "AXOGHQcxBY0"
youtube_url: "https://www.youtube.com/watch?v=AXOGHQcxBY0"
publish_date: "2026-12-13"
duration: "18:57"
duration_seconds: 1137
view_count: 10401
author: "AI News & Strategy Daily | Nate B Jones"
description: |
  AI formal verification is moving fast, from a Lean proof of the Riemann hypothesis to AWS Project C2. Before it can check your business software, someone at your company has to state the rules it checks.
  
  Full post:
  https://natesnewsletter.substack.com/p/ai-formal-verification?utm_source=youtube&utm_medium=video&utm_campaign=ai-formal-verification-launch&utm_content=description
  
  Nate's Library MCP (every prompt kit and guide, inside the AI you already use):
  https://unlock-ai.natebjones.com/guides/how-to-connect-nates-library?utm_source=youtube&utm_medium=video&utm_campaign=ai-formal-verification-launch&utm_content=description
  
  My Links 🔗
  👉🏻 Newsletter: https://natesnewsletter.substack.com/?utm_source=youtube&utm_medium=video&utm_campaign=ai-formal-verification-launch&utm_content=description
  👉🏻 X: https://x.com/natebjones
  👉🏻 TikTok: https://www.tiktok.com/@nate.b.jones
  👉🏻 Instagram: https://www.instagram.com/nate.b.jones
  
  Lean code formalization helps secure your software, but the hidden costs can derail your project. Learn why this tool matters.
  
  Formalizing code is a powerful way to increase security against modern cyber threats, and Lean leads the way in this space. While the technical advantages are clear, many teams fail to account for the heavy implementation expenses that follow the initial setup. This analysis covers why the process is more than just a software upgrade.
  
  I look at the trade-off between rigorous code security and the actual cost of maintenance. You will learn how to balance these formal methods with your budget to avoid common project pitfalls. If you are evaluating new ways to harden your codebase, understanding the true price of these tools is your first step.
  
  Chapters:
  
  00:00 Why Lean is the business discovery of the year
  01:03 A Shopify job offer sent back in Lean
  02:38 The Riemann proof and what Lean can check
  03:32 What the proof checker cannot decide
  05:19 AWS Project C2 and the edge cases tests miss
  07:04 Who decides what correct means
  09:02 Never charge a customer twice
  10:32 Proving your software obeys the wrong thing
  12:20 Lean meets the US tax code
  13:13 What the tooling has to do
  15:52 What would prove me wrong
  16:45 Where to start inside a company
  
  Listen to this video as a podcast.
  
  Spotify: https://open.spotify.com/show/0gkFdjd1wptEKJKLu9LbZ4
  Apple Podcasts: https://podcasts.apple.com/us/podcast/ai-news-strategy-daily-with-nate-b-jones/id1877109372
  
  Subscribe for weekly AI strategy breakdowns, and comment whether you think formal verification is worth the extra engineering time.

yt_tags:
  - "Lean code formalization"
  - "software security"
  - "cyber threats"
  - "implementation expenses"
  - "nate b jones"
  - "nate jones"
  - "artificial intelligence"
  - "AI"
  - "AI news"
  - "AI tools"
  - "machine learning"
  - "generative AI"
  - "ChatGPT"
  - "Claude"
  - "AI prompts"
  - "AI strategy"
  - "tech news"
  - "Lean"
  - "formal verification"
  - "AI formal verification"
  - "AWS Project C2"
  - "Riemann hypothesis"
  - "Anthropic"
  - "business rules"
  - "secure software"
  - "cyber security"
  - "cybersecurity"



# AI-enriched metadata
content_type: "News Roundup"
primary_topic: "AI Strategy"
difficulty: "Intermediate"
audience:
  - "Engineers"
  - "Executives"
entities:
  companies:
    - "OpenAI"
    - "Anthropic"
    - "Shopify"
    - "AWS"
    - "Bolt"
  people:
    - "Toby Lutke"
  products:
    - "Claude"
    - "Make"
    - "Projects"
  models:
    []
concepts:
  []
summary:
  - "# Lean Is The Discovery Of The Year (And It’s Not Just Because Of Security)

I am so excited about Lean"
keywords:
  - "ai-agents"
  - "ai-news"
  - "ai-tools"
  - "anthropic"
  - "aws"
  - "bolt"
  - "career"
  - "claude"
  - "coding"
  - "frameworks"
  - "leadership"
  - "make"
  - "openai"
  - "projects"
  - "shopify"
  - "tutorials"
  - "workflows"
---

# Lean Is The Discovery Of The Year (And It’s Not Just Because Of Security)

I am so excited about Lean. Lean is the business discovery of the year. I cannot get excited enough about a tool that allows you to formalize code and operate in a more secure way. That is the most important thing we could be thinking about in a world with Black October and now Black November and now Black December. But, but, but, we are really overlooking a problem. We are really overlooking the cost of formalizing that code. And I don't mean the expense of implementing Lean. I mean that we have incredibly messy business intent that we are now trying to bolt into a Lean process at some companies. We have some early tooling out there. AWS announced some. The tooling will formalize code. What it does not do, what it cannot do, is formalize business intent without human involvement. You need humans. They got to talk. This is not something you can blog code and not something you can do in front of Claude. If you don't believe me, ask different departments at a big company how to define an order. I kid you not, that is not always agreed upon. So we're going to get into it here. Shopify sent a candidate a job offer, as happens lots of times. They sent it back as formalized code in Lean. As Toby Lutke tells it, they translated the offer into Lean and flagged invariance, which is the rules that can never break in a Lean formalization. That's an ordinary business agreement turned into something that a machine can actually check. If you scale that across a company, what you hand to agents starts to change. An agent could audit a contract against your terms. It could process refunds strictly under policy. It could update payment software while proving that your rules still hold. Work that still needs a veteran person who knows all the rules in their head becomes delegable. But there's a catch. There's a big catch we're not talking about. You have to know what your rules actually are. That's why Lean is the discovery of the year and also why think that Anthropic, OpenAI, and others who are really leaning into Lean are missing some of the complexity of the business story here. Lean absolutely checks proofs. We know it from math and we're starting to apply it to code. At root though, it formalizes logic, which means the real prize is not verified code, although that's very valuable in the age of insecure software. It's verified business intent. The whole bet hinges on knowing down to the edge cases what your software is actually supposed to do, and most companies don't know that. The math really is extraordinary. A few weeks ago, a mathematician working with Claude released a lean proof of the Riemann hypothesis, as we all heard about, right? A problem that has stood for 167 years. The original proof ran to 17 million lines and the first full independent checks came back clean the next day because Lean allows anyone in the world to compile and check a result. And so no human read 17 million lines of math. That's not how it was checked. 5 days later, an Anthropic team using Claude was able to condense it into a very readable version of roughly 300,000 lines, more than 50 times shorter than the original, proving the exact same statements. This is what got my attention. We have a verifiable extensible way to attack extremely hard problems that humans can't fully understand. We can compress the work and we can keep building on it. Look closely at how the verification actually worked. There is a devil in the details. It relied on the math library's existing definition of the hypothesis and the human read the statement to confirm it said what it was supposed to say. Once the statement of the original hypothesis was correct, an agent could grind through many attempts until a proof passes. And if a proof passes, you actually don't have to have a human to verify that it because it's all logical statements. But, but here's the catch. What the checker can't decide is whether you asked it to prove the thing that actually matters. In this case, it was simple. Everyone wanted the Riemann hypothesis solved except some mathematicians. But with business intent, it's a lot more complicated. If you ask it to prove something, you have to decide, what is it going to prove? And that conversation is already shifting toward code. And to Anthropic's credit, they're pushing it there, too. In October, they reported proving security properties across 123 open source libraries using another proof system that's similar called Rock, ROCQ. So this is bigger than Lean alone. Formally establishing that a program cannot crash in specific ways under specific condition beats running a test suite and hoping for the best, right? And so I think we're going to see a wave of code formalization. And that's great because it means fewer bugs, it means tighter security, it means cleaner software. But my concern here is that we are in danger of treating that really awesome progress on secure software as if it gets us most of the way to real reliable business software by itself. AWS leaned really hard into this with Project C2, which pairs AI with automated reasoning, including Lean. If you want to understand how this works, picture a bunch of servers coordinating on a transaction. One message arrives late, another retries, and the machine starts acting against a state that may be stale, that may not be reliable, that may not be what was intended. Each piece of that transaction looks okay isolated, but one unlucky sequence could end up double charging a customer or dropping data. Mathematical reasoning helps us cover whole families of those edge cases instead of asking someone to imagine and test every single one. AWS says C2 found more than 800 bugs across 22 open source projects and generated tests that was able to reproduce them in a real implementation. It also is able to read code and documentation to infer what a system is supposed to do. And when it finds a mismatch, either there's a bug or, and this is the catch, its understanding of the intent is wrong. That second possibility is where I think we as an industry need to spend a lot more time. Lauren Tan at XAI, better known as Potato, is also pushing to move expectations into deterministic checks backed by formal verification. I love the instinct. You hear this same instinct in the Evals conversation. We are trying to make what we expect software to do explicit enough to check. It is a big part of how we get to more secure software that protects all of us. Now, an Eval isn't a proof, but the problem is no individual Eval, no individual lean proof can by itself solve the specification problem. In an enterprise, the problem is who decides whether the business intent is actually correct. A rule like this program doesn't crash travels really well through human communities. We all understand that that's supposed to be the case. A rule for refunding a customer after a late delivery has a lot of variables, right? It depends on your contract, what you sold, what you promised, sometimes an exception, someone granted on the phone at some point. Uh, and another company's rule on this may be the rule that you don't want to follow, so you can't use a universal. Proving more code correct doesn't touch the part of the problem that belongs uniquely to you in what you're working on, in your business. Stating what software is supposed to do at scale is just ontologically hard. Before you formalize anything, you're going to have to agree on what basic things in your business actually mean. And I've seen people debate this. You might laugh, okay? I get it. I've seen people debate this. What is an order? An order means one thing to the customer who clicked pay, another to finance waiting for funds to settle, a third thing to the warehouse deciding whether to ship. Every single department can run a working process without ever reconciling on those definitions. I've seen it. Formalizing a business domain is going to force us to make those relationships precise enough to specify which changes are allowed and what has to stay true. In other words, all of the writing lean excitement that we have right now is only a small part of the job we have to do to get to secure software. After all, software is mostly an interface for reading and writing data. But the data ends up standing for promises that we make, promises to people, and changing it ripples across the whole rest of the business. Look at a payment system. Tell the team never to charge a customer twice. It sounds crystal clear. A system that never charges anyone satisfies that rule, by the way, and it puts you out of business. So you add a second rule. You must collect payment when an order is approved. Now you have to define what counts as an approved order, how you recognize the same purchase across three tries, how you address fraud, what evidence proves money actually moved. Now, if you start to get into an even messier version, a customer can click pay and the processor takes the money and the network drops before confirmation gets back to your app. I used to work in payments, can you tell? What if the customer sees the spinning wheel of death and they click again and again and again because they have a slow internet connection? Do you retry? Do you wait? What does the screen show while you figure out whether the order went through? Now layer in a partial refund, a 10-minute process strategy. Are you getting the idea here? I could go on. Every one of those situations needs an answer shaped by your customer promise, shaped by your systems and what you trust anyone to do with your systems, any legitimate user. We have to get much better at stating at high fidelity what our software is meant to do and how the unhappy paths work. Some of those answers may never have been written down or may have been written down in competing ways. Maybe one person has been fixing stuck orders by hand for three years while engineering has no idea support even has a workaround. I've seen that. Letting AI read the code and draft a spec absolutely helps, but it cannot recover a business decision that never got made properly and turn it into working code. You need access to people, you need access to records showing what actually happens. Otherwise, you turn an incomplete picture, and a low fidelity picture of how the system works into an imaginary precise rule and end up proving that your software faithfully obeys the wrong thing. You formalized everything's core, but the accidental behavior of the old system became the default rule and you never even realized it. And when you put generative AI in the middle of all of that, it gets even trickier. You can prove a payment tool cannot issue a refund, which is a useful thing to prove if you formalize it right, but you can't prove that the model understood the customer or approved the correct amount without going through all of the agent traces and auditing them. And even then, you're relying on the traces account to understand ambiguous customer intent. This is not just an imaginary issue. Maybe the customer is disputing one item in a basket of three items that they ordered. Maybe they're asking about an earlier refund or describing a problem that calls for a replacement, but not doing it very clearly. The model's interpretation of whatever the customer said feeds a decision that feeds a tool call, and you have to understand all of those handoffs to know which part you've made actually reliable and useful and where you are still trusting judgment that might go wrong. Look what happens when a team at Lexafina recently pointed Lean at the US law code. The results, I admit, were pretty funny. References to provisions that no longer exist, duplicate numbering, parentheses that never close, and comparisons with other calculators exposed mistakes in their own tax model as well. So this is the picture of what work looks like when we start to figure out how to write secure systems. There's a ton of work that is sitting between formal representation of software and how we have business intent today. If it takes that much work for laws that you can point to on a page that are supposed to be logical, imagine how complicated a messy, fast-moving business process is. How scattered across software and people's memories and contracts and support tickets. Tooling can close some of this gap, which is the big reason that I am leaning in and I think we're going to see a lot more formalization of lean and lean type stuff in the new year. We will have proof checkers. We will have agents. We will have ways to connect agent traces into proof checkers. We will have ways to start to formalize business intent earlier in the process. But the tools have to bring people together who actually know at a very deep level what the system is supposed to do. You have to actually think through each formal rule and the policy or the promise behind it. You have to deliberately expose contradictions. You have to surface unhappy paths really proactively. And all of that work has to then be evolvable so that you can then evolve the system as you write more software. If you change your refund policy, that has to flow through, right? So useful tooling needs to be developed that shows what needs revisiting, how we can carry the new decision through specification, how we make sure the specification we've put together actually reliably reflects business intent. Otherwise, our formal model is going to rot and turn into something else that is just a wasted artifact along the way to work. And this is why the missing tooling around this whole domain matters so much. Because the real cost here, it's not about the meaning, it's not about a formal proof. It's about keeping the promises that we make to people even as we evolve the business to serve them better. And that hasn't changed in the age of AI. That's still what we have to do. It's still important. So, in that world, the extra rigor that we put in up front, understanding business intent, the extra rigor we put in to understand unhappy paths, to reconcile competing definitions across departments, that's all really, really important because it allows us to carry our understanding forward and to work more efficiently with engineers who are going to be thinking more and more often and should be thinking more and more often about how they can formally verify their code. That is a good thing. We want code that is bug free. I think we have no other choice because of the risk that we are all under from a cyber attack perspective. We have got to get to a more secure code landscape yesterday. And so it's really important for us to lean in here, but we have to understand the business intent piece better. Now, it's possible that we will look back on this at the end of next year and say, you know what? This just didn't happen. It is possible that domain formalization may simply be too hard for enterprise teams to pull off with the technical talent they have on the table. I think tooling helps close some of that gap, but it's not perfect. And companies may end up aspiring to this and managing it only for their most sophisticated and high reliability systems where the stakes justify scarce experts, expensive upkeep, etc. It's not that the technology doesn't work. The proof technology works perfectly for what it does. The problem is getting the system into a place where you can explain business intent in a way that the proof can work against code and say, I verify this, this matches business intent. Now, if I were sitting inside a company right now, and I do, I would look for spaces where we have very expensive business rules. Business rules where a mistake is critical, where correct behavior can be stated precisely, where logic tends to get reused and reused. Those feel like low hanging fruit, right? Then you want to pull in the people who have to actually deal with these failures day to day. The people who wrestle across multiple departments, across finance, across ops, across support, the folks whose knowledge may never have reached engineering docs. Have them walk through that payment timeout and explain what ought to happen. Have those domain experts dig into what actually happens. There's so much value in getting everybody around a whiteboard and saying, this is what actually happens and this is what should happen. It doesn't happen enough at big companies. The disagreements you have around that whiteboard point toward missing business decisions, disagreements about intent. They give engineering something concrete enough to go investigate and eventually propose a formalized approach. If this sounds like a lot of human work, it is. There's not a vibe coded substitute. You can't talk to your Claude in a corner at a real company and get to this. Now, I am so happy we even are talking about this. I am so happy Anthropic can show us an extraordinary proof like the Reman and we can verify that code. Lean is a fantastic tool. Code formalization is something I'm incredibly excited about, but we're not talking enough about the messy bit in the front of all of that, the business process that has to be formalized to even make that useful. The real question in 2027 is which rules for business we can actually establish and keep current as we operate in a hyper secure environment. That's what matters. So I'm curious, tell me, where do you see opportunity for lean type code formalization to extend and where do you see the pitfalls? Let me know in the comments.
