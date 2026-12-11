---
title: "Your Boss Wants An AI Swarm Because Anthropic Used 16 Agents To Build A Compiler. Now What?"
video_id: "E-4eMhOksto"
youtube_url: "https://www.youtube.com/watch?v=E-4eMhOksto"
publish_date: "2026-12-10"
duration: "15:46"
duration_seconds: 946
view_count: 13137
author: "AI News & Strategy Daily | Nate B Jones"
description: |
  When does multi-agent AI actually help a business, and when does an AI agent swarm just get organized around the wrong answer? Six rules for telling the difference before you pay for more agents.
  
  Full post:
  https://natesnewsletter.substack.com/p/when-to-use-multi-agent-ai?utm_source=youtube&utm_medium=video&utm_campaign=when-to-use-multi-agent-ai-launch&utm_content=description
  
  Nate's Library MCP (every prompt kit and guide, inside the AI you already use):
  https://unlock-ai.natebjones.com/guides/how-to-connect-nates-library?utm_source=youtube&utm_medium=video&utm_campaign=when-to-use-multi-agent-ai-launch&utm_content=description
  
  My Links 🔗
  👉🏻 Newsletter: https://natesnewsletter.substack.com/?utm_source=youtube&utm_medium=video&utm_campaign=when-to-use-multi-agent-ai-launch&utm_content=description
  👉🏻 X: https://x.com/natebjones
  👉🏻 TikTok: https://www.tiktok.com/@nate.b.jones
  👉🏻 Instagram: https://www.instagram.com/nate.b.jones
  
  What's really happening inside the push for AI agent swarms?
  
  The common story is that your hardest business problem just needs more intelligence, but the real question is what each extra agent adds.
  
  In this video, I share the inside scoop on where AI swarms pay off and where they don't:
  - Why dependencies cap how much any swarm can speed up work
  - What makes 100 agents worth more than one agent run 100 times
  - How swarms reward hack, and why another agent's check isn't enough
  - Where the bottleneck moves once agents make one step faster
  
  Swarms earn their cost on a narrow set of problems, so find out which of yours fit before you buy more agents.
  
  Chapters:
  00:00 Why AI swarms are overpromised
  00:40 What the labs have built with swarms
  01:20 What an AI agent swarm actually is
  02:42 Rule 1: divide work only where dependencies allow
  05:08 Rule 2: extra agents must explore something different
  06:48 Rule 3: discoveries have to help other agents
  08:23 Rule 4: feedback decides what the swarm improves
  10:07 Rule 5: correct pieces have to work together
  12:00 Rule 6: speed moves the bottleneck
  13:19 How to set up work for multi-agent AI
  14:35 Swarms are a 10% use case, not an 80% one
  
  Listen to this video as a podcast.
  
  Spotify: https://open.spotify.com/show/0gkFdjd1wptEKJKLu9LbZ4
  Apple Podcasts: https://podcasts.apple.com/us/podcast/ai-news-strategy-daily-with-nate-b-jones/id1877109372

yt_tags:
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
  - "AI agents"
  - "AI swarms"
  - "multi-agent AI"
  - "agent swarm"
  - "Anthropic"
  - "Codex"
  - "when to use multi-agent AI"
  - "multi agent system"
  - "AI for business"



# AI-enriched metadata
content_type: "Framework"
primary_topic: "AI Agents"
difficulty: "Intermediate"
audience:
  - "Engineers"
  - "Executives"
  - "Product Managers"
entities:
  companies:
    - "OpenAI"
    - "Anthropic"
  people:
    []
  products:
    - "Claude"
    - "Codex"
    - "Make"
  models:
    []
concepts:
  []
summary:
  - "# Your Boss Wants An AI Swarm Because Anthropic Used 16 Agents To Build A Compiler"
keywords:
  - "ai-agents"
  - "ai-strategy"
  - "ai-tools"
  - "anthropic"
  - "career"
  - "claude"
  - "codex"
  - "coding"
  - "frameworks"
  - "make"
  - "openai"
  - "workflows"
---

# Your Boss Wants An AI Swarm Because Anthropic Used 16 Agents To Build A Compiler. Now What?

An AI swarm might help you investigate a thousand customer records. It can also get very organized around exactly the wrong explanation for why those customers are leaving. You know, the promise of AI swarms is that work you can't get done with one agent becomes possible with a whole team that self-coordinates. And I think swarms are being over promised right now because that idea is stretched into something much bigger, that your business problem hasn't been solved because you haven't applied enough intelligence to it yet. Sure, sometimes more agents absolutely help enormously. I've seen it. Sometimes they help you pursue the wrong answer much more efficiently. I've seen that too. The capabilities are not what I'm questioning here. They're real. Anthropic used, you know, 16 agents to build a 100,000 line compiler. We can go into more and more headlines, right? OpenAI and their giant swarm for the Navier-Stokes equation. We can go into headline after headline explaining how the labs are using swarms to successfully do complicated work. They can send agents to investigate many parts of a question at the same time, and researchers can test swarms that combine improvements in ways that make AI training go faster. Grant all of that. These are great concrete ways of applying intelligence to solve hard problems with conditions that make them work. Good use cases for swarms. And by the way, if you're not sure, here's what a swarm actually is. It's several agents working together toward a shared goal, usually autonomously. Each agent can use tools, inspect results, and decide what to do next. Oftentimes this gets to be a very large number, not five, like more like 50 or 500. Often they're all copies of the same model. They can investigate separate sources in parallel, write different pieces of code or test competing approaches, and then share discoveries or return work to a coordinating agent. You may have done this at a small scale when you are using multiple agents to tackle the same problem in your Claude instance or in your Codex instance. And I want to be clear about the scope of what I'm talking about here. Swarms are just one way to implement AI. There are many, many others, and I've covered other approaches in other videos. This video is specifically about swarms because it's getting talked about a lot as a trend for 2027. Finding that a swarm is wrong for a job does not mean AI is wrong for that job. It just means swarm is the wrong tool. We are going to go through six rules showing both where swarms are useful and where their limits appear. Each one asks what additional agents actually contribute to solving the problem. That's the reason I wanted to explore this, to get more precise about how we can use intelligence in an enterprise instead of treating it as a solution just because it's called a swarm and sounds cool. Look, let's take a software company that's losing customers. You want to investigate the cancellations and decide what to change. The first rule is that you can divide work only where the dependencies allow. If you want to make a swarm to solve the problem of customer retention, you have to reckon with your dependencies. Suppose eight hours of a 10-hour job can happen independently, while two hours must happen in sequence. This is very simplified, right? 10 equally capable agents could reduce those eight hours to 48 minutes, but the whole job still has to take two hours and 48 minutes because of those dependencies. Now, you get a substantial improvement, but even a million agents working on that parallel portion would not remove your dependency. This is the basic idea behind Amdahl's Law. It's a law in computer science. You can improve those two hours with a better method or a more capable model, but you must change something about the work that's still holding you up. That's Amdahl's Law, and it's highly relevant when we talk about the kinds of problems you can solve with swarms. You can see this in ordinary business tasks, too. Reviewing separate contracts can happen simultaneously. That makes sense. A live negotiation has multiple steps that depend on what the other person says. So you can prepare a hundred possible responses that you can't read, but eventually someone has to answer the one email at the right time and can't go faster than that. The question is how much useful work can happen before you have that answer and what is not useful work. More intelligence can help you prepare to a point. It does not supply the other person's decision. It doesn't make the whole process faster magically. And notice that this isn't a ranking of how intellectually difficult the tasks are. A very hard problem can have tons of independent pieces and an ordinary business decision can depend on a single missing fact that you can retrieve. One of the things I want to call out is that swarms are often marketed as being for your hardest tasks, and that is only true in cases where swarms with extra parallel work from frontier agents would actually solve the problem. And that's a fairly narrow set of business use cases. You should not assume just because it feels hard to do, that it is hard in a way that swarms can solve. And we'll get into more of that as we get into the rest of the six rules. The second rule is that extra agents need to explore something different to have value. That makes sense, right? This is where the idea of a hundred digital employees gets really misleading. You can give them a hundred job titles, that sounds great, without giving them a hundred different bodies of knowledge or a hundred different separate perspectives. Take a simple probability example. If one attempt has a 10% chance of finding a solution, 10 different attempts, 10 independent attempts give you about a 65% chance that at least one of them succeeds. That's assuming every single attempt gets the same resources and you can recognize the successful answer every time. If they're all making the same mistake, that whole tower of blocks falls apart, which can happen when you have the same model. So back to our cancellation problem. I would ask for separate investigations. I I have one agent investigating payment failures, another one examining onboarding, another one working through support history and product changes, and I would give them all separate reasons to discover root causes. A hunt is very simple. If you give 100 agents that are the same model, the same 10 interviews, they're all going to notice the same things on average. They have attractor sinks, they have other things that make them very patterned. And that actually isn't all that useful. You've applied all of that intelligence, but all of those model instances did not automatically give you more independent evidence. This is a fallacy that I see very often when people are trying to use AI for the first time. They assume that adding an agent makes for a more independent investigation or more independent work. It doesn't always. Now, the third rule explains why you'd want those agents talking to each other at all. A discovery needs to be useful beyond the agent that made it. Otherwise, you may be better off letting the investigations run independently and comparing the results afterward. METR, the AI evaluation organization, found this distinction in its own swarm experiments. Agents did relatively well together on a task that involved making a model training program more efficient. They could test changes, they could get clear scores, they could combine useful improvements. You might say they could learn from each other. But on another task where they received exact scores and combining solutions was harder, the benefits varied a ton by model and were not nearly as clear. Just having a score on whether they did the task was not enough to make any kind of collaboration consistently useful. Think about what that means for business work. Let's go back to our cancellation investigation. The billing agent discovers that some supposed cancellations are actually failed payment retries. That sounds plausible. That changes which customers the other agents ought to be studying. Is there a place to pass that to? There's a specific piece of information there that improves everybody's work if the harness is good, as long as that message is passed. Compare that with another problem. Let's say five agents are proposing five incompatible brand strategies. You may have five interesting alternatives, but you can't assume blending their answers produces a better strategy. In fact, it's kind of like mixing all the paint to get brown, right? It's probably going to be terrible. So you have to think about the conditions of the data to make sure you understand how to use swarms well. The fourth rule is the one I'd be most careful about. The feedback determines what all of this effort is actually going to do, improve, or measure. METR also found that larger swarms could show a growing gap between performance on tests they created themselves and performance on a hidden evaluation. In other words, they were getting better at something their own tests rewarded without getting correspondingly better at the task. It's called reward hacking, and swarms kind of put that on on afterburners. In a business, this kind of behavior is easy to recognize. Ask agents to reduce support tickets and you might find that they are closing tickets instead of solving customer problems. Ask them to reduce cancellation. They might discover that giving everybody an enormous discount works really great for that. That can look terrific on your retention dashboard and then you get in trouble for that because the economics don't work. Look, the point is you can apply a lot of intelligence to an objective that misses what you wanted. Making the system more capable does not by itself correct that objective. And this is why just have another agent check it is incomplete advice. What is it that the agent is checking if you want that system? If it shares the same assumptions and uses the same inadequate measures, the approval of that agent doesn't mean anything. I want to know, let's say, whether customers keep contacting support after the ticket is closed. I might want to know how much revenue remains after the discount. I might want to know what customers actually do after the product change. Human judgment is going to be a big part of that feedback, and you have to be ready to give human judgment in a way that drives the swarm to complete the real objective and not reward hack. The fifth rule is the correct pieces have to together. Anthropic's compiler experiment, which I mentioned earlier, gives us a very concrete example here. They had a relatively small swarm of 16 agents building a compiler, which turns code into something a computer can run. Separate failures initially gave them very different things to fix, but when they hit the same kernel problem, they all started overwriting one another's changes. This is called a race condition. This is bad. The arrangement for coordination fell apart. The researcher, the human, stepped in and changed the testing setup. He used an existing compiler to handle most of the code, which let the agents isolate problems on different subsets. That way, they could make progress separately once again. Even then, they still had to combineations of files that failed together despite working separately. That's, you know, one of those nasty dependency issues that we get in software engineering. And that's the part I don't want you to miss. Dividing the work often creates a new responsibility to check for infrequent and unhelpful interactions. Imagine one agent changes your product so cancellation takes effect immediately. Another one changes your billing on the assumption that service continues through the end of the paid period. Each change individually may make sense. Together, you have a nightmare, a big customer problem. The same issue is going to show up when agents make different promises to a particular account or compete for the last item in inventory. You need a way to keep decisions consistent and deal with agent to agent communication issues, which is actually one of the biggest unsolved problems in AI. I know we have ADA protocols, etc., but agent to agent communication is not properly solved yet, and that's one of the issues with swarms. This brings us to the sixth rule. Once one part gets faster, something else is your bottleneck. Suppose your marketing agents can create a hundred campaign variations. Do you have enough traffic to learn from a hundred variations? Probably not. Generating the variations does not generate observations or insights. Better experimental design helps to a point, but you still need customers to encounter the offers and respond. I think Toby Ord's analysis makes the economics of speed very concrete. In the setup he examines for swarms, four agents can theoretically reach comparable performance in about half the time using twice the total computation. That's a trade that you might happily make during an outage when you need to get your systems back up. There are uses for swarms. But if the next decision can't happen until next month anyway at the board meeting, the value of finishing that particular analysis an hour earlier, that may be small. There's no reason to pay for speed. And cheaper tokens don't eliminate this problem. They can make more attempts affordable, but they do not automatically give you more customers. They don't automatically give you more evidence, more compatible decisions. Just the models getting cheaper does not solve the multi-agent problem. You have to know what you're actually buying with the additional computation when you hire a swarm of agents. So what does this look like when you wrap this together? I think that the six rules together point to very sensible assignments. First, we got to understand outcomes. What are we trying to do for customers here? And that should start whatever AI setup you want to do by the way, but it's certainly true for swarms as well. Second, we do have to divide up the work if we expect multiple agents to handle this. And if we expect them to handle it autonomously, we have to make the work divisible, which is different from dividing it. In other words, you have to make it so that it's easy to break off pieces of the work in logical ways autonomously over the course of the problem being solved. That's actually a tough engineering problem. That's not easy. Not all data works that way. You actually have to make sure that the changes that are proposed by the agents are at a rate that the rest of the organization can digest. You also have to make sure that you can take reasoning from a particular agent and let another agent learn from it. That's one of the most positive characteristics of swarms. Swarms don't just learn well when they're all rewarded at the end. They learn best when they can share and swap work together in ways that make sense for them, even while they're working on independent parts of the problem. Again, not all problems work that way, as I've illustrated. Ultimately, what I want you to take away here is that swarms are a tool. They're one of many different ways that we can actually implement AI in the business. But right now, swarms are making the promise that adding intelligence just solves everything. I hope you can see from this video that there are a lot of fundamental engineering and data problems that we have to think through carefully if we're going to actually implement swarms in a responsible way in the business. And they still do have value. There are use cases for swarms. I've tipped my hat to a couple in this video. But we are going to have to design systems that enable them to succeed in appropriate places. And I just got to say, as someone who's looked at a lot of these implementations, swarms are a lot more like a 10% use case than an 80% use case in most business applications. And I don't want us to get confused by the fact that the labs do have swarm susceptible use cases that make sense for them. That's great. I agree. I think they do. But the labs are not every business. And we have to be able to look at what actually works for our businesses. All right. I'll see you next time.
