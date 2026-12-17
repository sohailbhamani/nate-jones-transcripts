---
title: "AI Keeps Getting Better At Hacking. Amazon May Have Found A Fix."
video_id: "YJRg0mnzS8k"
youtube_url: "https://www.youtube.com/watch?v=YJRg0mnzS8k"
publish_date: "2026-12-16"
duration: "15:29"
duration_seconds: 929
view_count: 3655
author: "AI News & Strategy Daily | Nate B Jones"
description: |
  AI hacking reached 81 US government servers in under 13 hours, and Reuters says the same wave reached NASA. Here's what the second wave of AI cyber attacks means for software you depend on but don't control, and why formal verification may get us to a more secure internet anyway.
  
  The full article, with the five-step defense plan and five questions for your software provider:
  https://natesnewsletter.substack.com/p/ai-hacking-second-wave?utm_source=youtube&utm_medium=video&utm_campaign=ai-hacking-second-wave-launch&utm_content=description
  
  Nate's Library MCP (every prompt kit and guide, inside the AI you already use):
  https://unlock-ai.natebjones.com/guides/how-to-connect-nates-library?utm_source=youtube&utm_medium=video&utm_campaign=ai-hacking-second-wave-launch&utm_content=description
  
  My Links 🔗
  👉🏻 Newsletter: https://natesnewsletter.substack.com/?utm_source=youtube&utm_medium=video&utm_campaign=ai-hacking-second-wave-launch&utm_content=description
  👉🏻 X: https://x.com/natebjones
  👉🏻 TikTok: https://www.tiktok.com/@nate.b.jones
  👉🏻 Instagram: https://www.instagram.com/nate.b.jones
  
  Videos I mention:
  Black October and the PHP bug: https://www.youtube.com/watch?v=qDYe2eTl_D4
  Patching the world all at once: https://www.youtube.com/watch?v=fFeyE4nINqs
  Lean is the discovery of the year: https://www.youtube.com/watch?v=AXOGHQcxBY0
  
  What's really happening with AI hacking now that the second wave is here?
  
  The common story is that a fix ends the attack, but the real question is whether the fix reached every machine before the attackers did.
  
  In this video, I share the inside scoop on the second wave of AI hacking and how defenders are responding:
  - Why a better AI model changed the risk of unchanged software
  - How attackers reached government servers about a day after Microsoft's fix
  - What Sam Altman's passport and a melted freezer fan have in common
  - Where formal verification at AWS and Microsoft points toward provably secure software
  
  Expect a rough few months for anyone depending on software they don't control, while the tools to make that software provably secure are just beginning to arrive.
  
  Chapters:
  00:00 Five hacks and the software you don't control
  01:08 What Adam Kues found on the second pass
  02:30 81 servers in under 13 hours
  03:55 Why a fix doesn't end the attack
  05:10 Sam Altman's passport and six immigration systems
  06:08 The melted fan in a Swedish grocery store
  07:20 Principal Financial and the cost of losing access
  08:26 How a bank cut response time from four hours to five minutes
  09:17 How OpenAI and Fifth Third handle fixes
  10:45 What AWS proved about permissions
  12:19 Microsoft, Lean and the limits of a proof
  14:04 The case for zero-bug software
  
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
  - "AI hacking"
  - "AI cybersecurity"
  - "formal verification"
  - "Microsoft vulnerability"
  - "NASA hack"
  - "OpenAI"
  - "AWS"
  - "cyber defense AI agents"
  - "Lean proof assistant"



# AI-enriched metadata
content_type: "News Roundup"
primary_topic: "AI Tools"
difficulty: "Intermediate"
audience:
  - "Engineers"
  - "Executives"
  - "Product Managers"
entities:
  companies:
    - "OpenAI"
    - "Anthropic"
    - "Google"
    - "Microsoft"
    - "Amazon"
    - "AWS"
  people:
    - "Sam Altman"
  products:
    - "Codex"
    - "Make"
  models:
    - "SAM"
concepts:
  []
summary:
  - "Hackers using AI got into 81 US government servers in under 13 hours"
keywords:
  - "ai-agents"
  - "ai-news"
  - "ai-tools"
  - "amazon"
  - "anthropic"
  - "aws"
  - "codex"
  - "coding"
  - "frameworks"
  - "google"
  - "leadership"
  - "make"
  - "microsoft"
  - "openai"
---

# AI Keeps Getting Better At Hacking. Amazon May Have Found A Fix.

Hackers using AI got into 81 US government servers in under 13 hours. Two-thirds of them did not belong to the federal government. They belonged to cities, to counties, to towns. And Reuters says the same wave reached NASA. Meanwhile, Sam Altman had to replace his passport after a researcher found flaws in six different countries' immigration systems. A grocery store in Sweden had its freezer room get so hot a fan melted. Their security update was booked on a Wednesday and the attack came two days earlier. But we're not done yet. Principal Financial customers could not get into their retirement accounts for almost two weeks. That has spawned a wave of lawsuits. And on the bright side, Amazon proved something about its own code that next year's AI models cannot break, which is a nice refreshing change of pace after all those hacks. All of those five stories connect. In every single one, your security and my security depends on software that we don't control, and the AI looking at that software keeps getting better and better. Four of them show how we're exposed, and the last story is why I think we're going to get to a more secure internet anyway. All right, let's get into the first four stories. In August, a researcher named Adam Cuse went through Microsoft's web server software partly by hand and partly with an OpenAI model. The bug that made the news in December did not turn up in that examination. Just two months later, OpenAI invited him to test a more capable private security model. He went right back to the software that he'd looked at initially in August that passed. With a lot of direction from Cuse, the new model helped him find the bug. It let someone run code on a vulnerable server without logging in. It was very obscure. It was difficult to spot. Here's the takeaway. Your risk can change dramatically even if you haven't touched the software. Someone changed the model and the risk profile of that software change. One of the things we need to get used to is that the intelligence we can bring to a problem is improving while we are still working it. That has profound implications for cybersecurity. Imagine you run that software team. You just paid a very good researcher to review a complicated piece of software. Two months later, it makes sense to pay him to do it all over again. By the time you fix what he found, it may make sense to go back a third time. Google's Chrome team is already building the ability to go back over the same code as the models improve. Everything's getting faster and the singularity moves faster than a lot of our traditional institutions are ready for. Hackers used the bug that Q's found to break into US government servers. Sure, the attacker was already inside when the logs began, so we don't know when the first break-in happened. What we do know is how fast the attack spread. In less than 13 hours, the attacker recorded access to 81 servers, according to Infowatch. Look at how much time defenders had just last week. Q's and OpenAI reported the bug on December the 2nd. Microsoft issued a fix on the 8th, and on the 9th, an attacker's own logs already showed access to government servers. Infowatch estimates about 23 hours from the release of the fix to the access that they documented. And that hackers left their files exposed online, so we could all see that they really got in where they said they did. The researchers believe they used an AI agent that could evaluate the response from each server that it was attacking and decide what to do next. It was semi-autonomous. The records Reuters reviewed indicated the hackers took credentials and mailbox files at NASA. NASA declined to discuss specifics. Department of Energy said that they were still assessing things, and the patent office confirmed that something had happened, an intrusion, but they had no evidence, they say, of sensitive data being compromised. Don't forget that some of those servers were not the federal government. They were local servers. And those 54 local servers belong to 45 different local governments, each of which will have their own investigation to get into. And if you've been wondering, how is it possible that a fix got deployed and we still hear about these hacks? Well, the answer is that systems this big are complex. One company managing hundreds of servers found for its clients, there were machines reporting successful updates that hadn't actually taken effect. And so even a working fix might leave someone who got in earlier with access, and sometimes working fixes aren't even applied. Anyway, on Thursday, Microsoft issued an emergency update for a different bug that attackers were already using. Yes, another one. That night, the team started installing the second fix while still checking the first. If you're feeling breathless, so am I. In October, we talked about governments taking websites offline over those PHP bugs. In November, we talked about patching the world all at once. But now, what happens when the second wave hits before everyone's recovered from that first wave of hacking? This is the second wave. We are living through it. Look, I get it. No one has time to keep up with all of this. You've got a job. You've got a life. You're not reading Microsoft security bulletins and court filings at 11:00 at night. That's my job. I keep up with this stuff so you don't have to, and I try to tell you what it actually means for you. So if that's useful, subscribe to the channel and I'll keep you up to date on the AI news that matters. And the passport leak story takes us all the way out to the edges of our institutions globally. On December 10th, a researcher published partially redacted passport images after discovering flaws in six countries' immigration systems that exposed millions of people's records. Open AI confirmed to Wired that Sam Altman was affected and had already replaced his passport. Now, this researcher found those flaws himself. He also told Wired he'd seen evidence suggesting someone had already used the Nigerian system's own AI assistant to download visas. Nigeria dates that breach all the way back to 2025. Nigeria's immigration service has the power to decide who enters Nigeria, and if you're responsible for security at Open AI, there's very little you can do about the software holding a copy of your CEO's passport in another country like that. Your security depends on software you do not control. Sometimes the software is running in your own building and sometimes it's not. In November, getting back to software running inside the building, a suspected cyber attack affected refrigeration at 30 grocery stores across Sweden. Seven belonged to Coop. In Gävle, a store manager showed a Swedish television a fan that melted in the freezer room. Coop knew about the risk after a similar incident in France and they'd scheduled a security update for Wednesday. Guess what, guys? The singularity comes at you fast. The attack came Monday. If you're running a grocery store on a tight IT budget, you're depending on someone else to secure that equipment. Even at a big chain like Coop in Sweden, responsibility can sit locally or at headquarters at an outside company. There's a lot of different voices in the room and most of those voices are focused on groceries. They're not focused on IT security. And moving that update takes someone with authority to make the call and people who can get it done at every store when it's not core business. In other words, attacks are hitting places with divided stakeholders, challenging IT budgets, and where the core business is not cybersecurity. And once you've been hit, the decision to come back online is just as consequential as your response to the original hack. On the same day we learned which federal agencies have been hit, Principal Financial said customers could go log back in and see their retirement accounts once again. Principal says that retirement savings are secure and still invested, but we don't know what happened and we don't know whether AI was involved. One of the people suing Principal Life says he tried to change his investments on December 2nd or 3rd and could not log in and still couldn't make his change on the 8th. There are going to be a lot of lawsuits out of this. Principal had not reported losing account records, but you could restore every record you had when the outage began and you still wouldn't have a record of that instruction that your client had made to you while the system was out and down. And so the plaintiffs are suing because they want to secure a way to send instructions and get confirmation, and that ends up testing the way institutions handle recovery plans in situations like this. You have to find customer value and customer utility and keep it online even in situations where there's catastrophic risk. On Sunday, 60 Minutes covered the risks of Anthropic's model 7 in its interview with Dario Amade. Two days earlier, Anthropic wrote that defenders are finding problems faster than they can verify and fix them. Here is one place that AI is going to help us catch up. Australia's Commonwealth Bank divides an investigation among five AI agents. They gather evidence, they write up what happened, they check for things they missed, and people decide what to do. The bank says it was able to cut the time from warning to action from 4 hours to 5 minutes. I think increasingly we need to start thinking about multi-agent cyber defense solutions that enable us to start to aggressively patch and fix solutions. The bot wars that are coming are going to be increasingly autonomous, and we are going to need more and more autonomous cyber defenders to keep up with cyber attackers. At OpenAI, Codex is obviously a part of cyber defense. They use Codex to help identify systems and teams responsible when there are vulnerabilities. Agents test proposed fixes. Follow-up checks reveal when changes have been rolled out, but maybe not to all of the affected systems. Yes, even at OpenAI, you've got the same question we had at Microsoft. Did the fix reach all of the machines? Meanwhile, Fifth Third Bank's CEO estimated last week that vendors supply 60 to 70% of the software at most banks. That's obviously a vulnerability in the age of AI. Fifth Third uses advanced AI models, it says, to scan its code, and it also limits custom code in vendor applications to 5%. Essentially, their thinking is the more you've changed, the more you have to check when a supplier sends a fix. The bank's chief information officer says they've cut a 30-day patching cycle to 1 day for urgent vulnerabilities, and he credited years of modernization to get there. One day still feels slow these days, but one day is a lot faster than 30. And one of the things that we're going to see in real time is the degree to which institutions like banks are able to update their infrastructure and patching capabilities so they can respond in real time when vulnerabilities hit their software, vulnerabilities hit their vendors, and they're going to have to be able to certify that those vulnerabilities are fully patched on all of their machines. And that's not a new thing, to be clear. We've always had to certify that patches roll out on all of our servers, but we had more time before. We have less time now. So what does the future look like? How do we get from everything's being hacked all the time, which is the reality we've lived in since October, to, okay, we actually have a more secure internet? What does that look like? I think that we got a picture of it from AWS when they described on Thursday how they rewrote the software that handles permissions. AWS makes more than a billion decisions a second about things like whether you're allowed to read a particular file. Those decisions have to be correct. A billion decisions a second. So engineers compared the old and new version of their permissions infrastructure on trillions of real requests and got the same answer every single time. They they verified it. Now, think about how you verify something when there's a new request. No one's ever made this kind of request before, the one that next year's model comes up with. Suppose a rule lets you read a file and another one explicitly says you can't. Under the rules at AWS, the explicit denial would win because it's a conservative permission pattern. Well, the engineers thought about how you prove that when you can't ask all the questions in the world. And what they did was they proved mathematically that in the code they run, if a trusted policy explicitly denies a request, no combination of permissions can get that code to say yes. That covers every possible request within the rules defined. That's called formal verification of code, and it's an emerging trend in secure software. The expense of writing proofs for formal verification of code has put a lot of this out of reach for most software. But increasingly, we're going to have to find ways to get it done anyway. Meanwhile, over at Microsoft, AI agents now help write proofs for cryptographic software. It's the same kind of verification and repair those proofs when code changes. Engineers end up reviewing rules and assumptions and the system itself guarantees the code. A proof assistant called Lean independently checks the math that's involved cryptographically. Yes, it's the same Lean involved in the famous Riemann hypothesis proof. In the Lean video I made, we talked about Anthropic and Theorem's work on 123 open source libraries around formal verification. For 239 specific tests, they proved that no input under 64 megabytes could cause the kinds of crashes they checked for in the environment that they modeled. A typical proof that was formally verified ran to 600,000 lines. Now, back up. Remember what happened when Adam Qs went back to the same software with a better model and rechecked it and found bugs? What if that didn't have to happen? Give someone next year's model and a whole year to find an input under that limit that causes one of those crashes. Whatever input that model comes up with, the proof already covered it. It was formally verified. Now, of course, the attacker might look for a different surface. There could be a mistake in the rule. There might be a bug in the code that no one wrote a rule about. So these proofs are not foolproof. They work for a particular kind of processor running in Linux, and most of us run those libraries on different hardware. But the trend that we're seeing in formal verification is much bigger than Lean. The point is we are getting to a level of security where we are going to be able to formally guarantee the code that we are putting into production, and increasingly it will be required, especially for hyper secure systems like banks. Everything that's broken in software is breaking now. All of these software bugs are coming to light now. It's going to be rough. How we fix them matters. Think about 45 local governments. If a supplier fixes the code, proves that it rules out a whole class of failures and rechecks that proof with every update, then every town running that version of that software benefits. And think back to the grocery store in Sweden. They don't have the IT budget for robust cyber security. They need an answer rolled out in software that is provably secure. So the question that I am going to be asking is, are we going to start to take the zero bug mindset that we've had for a long time in military software and bring that into the civilian side? Ultimately, I think we need something close to that to have secure software that runs in an age when cyber attacks are this good. We need provably zero vulnerability software, and we are just at the beginning of getting that done. There's a lot of tools that are in what I call the formal verification lane that are either being built now or have just rolled out, and within three months, we're going to see a much more mature market in this space. In the meantime, it may be a little bit rocky, but that's what we're going to have to do to get to a more secure internet.
