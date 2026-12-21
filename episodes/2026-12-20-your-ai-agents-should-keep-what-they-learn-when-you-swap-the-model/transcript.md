---
title: "Your AI Agents Should Keep What They Learn When You Swap The Model"
video_id: "yRsUZweHg8c"
youtube_url: "https://www.youtube.com/watch?v=yRsUZweHg8c"
publish_date: "2026-12-20"
duration: "13:56"
duration_seconds: 836
view_count: 7367
author: "AI News & Strategy Daily | Nate B Jones"
description: |
  AI agent memory for the enterprise: MongoDB's Pete Johnson on keeping what your agents learn when you swap AI models, why so much enterprise AI starts with employees, and what governance has to be in place before agents face customers.
  
  Full post:
  https://natesnewsletter.substack.com/p/enterprise-ai-agent-memory?utm_source=youtube&utm_medium=video&utm_campaign=enterprise-ai-agent-memory-launch&utm_content=description
  
  Nate's Library MCP (every prompt kit and guide, inside the AI you already use):
  https://unlock-ai.natebjones.com/guides/how-to-connect-nates-library?utm_source=youtube&utm_medium=video&utm_campaign=enterprise-ai-agent-memory-launch&utm_content=description
  
  My Links 🔗
  👉🏻 Newsletter: https://natesnewsletter.substack.com/?utm_source=youtube&utm_medium=video&utm_campaign=enterprise-ai-agent-memory-launch&utm_content=description
  👉🏻 X: https://x.com/natebjones
  👉🏻 TikTok: https://www.tiktok.com/@nate.b.jones
  👉🏻 Instagram: https://www.instagram.com/nate.b.jones
  
  What's really happening with AI agent memory inside big companies?
  
  The common story is that AI will take everyone's job in 18 months, but the real question is which model your agents will run on 18 months from now, and nobody knows.
  
  In this video, I talk with Pete Johnson, field CTO for AI at MongoDB, about how companies can own what their agents learn:
  - Why the limits of LLMs look like problems web developers already solved
  - Why Pete sees up to 80% of enterprise AI aimed at employees
  - How one large bank let only its best engineers teach its agents
  - What has to be in place before agents can face your customers
  
  The model your agents use will change, so the memory and the rules for who can act on it are the parts worth owning now.
  
  Chapters:
  00:00 Which AI model will be best in 18 months
  00:38 Three LLM limits web developers already solved
  02:12 Sovereign memory and selling choice
  04:00 Headlines vs corporate IT, and why 80% is employee-facing
  06:19 RAG vs memory in a bank's network operations center
  08:29 Confident idiots and agents that don't learn
  10:04 Governance before customer-facing agents
  12:06 We've solved these problems before
  
  Listen to this video as a podcast.
  
  Spotify: https://open.spotify.com/show/0gkFdjd1wptEKJKLu9LbZ4
  Apple Podcasts: https://podcasts.apple.com/us/podcast/ai-news-strategy-daily-with-nate-b-jones/id1877109372

yt_tags:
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
  - "AI agent memory"
  - "enterprise AI"
  - "MongoDB"
  - "Pete Johnson"
  - "AI agents"
  - "RAG"
  - "AI governance"
  - "agent memory for enterprise"
  - "swapping AI models"



# AI-enriched metadata
content_type: "Deep Dive"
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
    - "MongoDB"
  people:
    []
  products:
    - "Claude"
    - "Make"
    - "MCP"
  models:
    []
concepts:
  - "All have three core limitations"
summary:
  - "# Your AI Agents Should Keep What They Learn When You Swap The Model

I sat down with Pete Johnson, Field CTO of AI at MongoDB"
keywords:
  - "ai-agents"
  - "ai-strategy"
  - "ai-tools"
  - "anthropic"
  - "career"
  - "claude"
  - "coding"
  - "frameworks"
  - "leadership"
  - "make"
  - "mcp"
  - "mongodb"
  - "openai"
  - "product-management"
---

# Your AI Agents Should Keep What They Learn When You Swap The Model

I sat down with Pete Johnson, Field CTO of AI at MongoDB. Now, Pete asks IT leaders a question that I absolutely love. He says, what's the best model for your agents going to be 18 months from now? Well, nobody knows, right? So his advice is to own what your agents learn, to keep it in memory you control, which I love, and to assume you're going to have to swap your models out, of course. We got into how agent memory is changing, why a big bank only lets its best engineers teach agents, and why governance is the thing that matters before you go in front of customers. These are just the highlights. You can check out the full interview on Substack. If you had to pick your top two or three things that surprised you, especially as we get into the second half of 2026 and you're thinking about what customers told you about where they'at on their AI journey, what pops out as what's most surprising? >> Um, I think what's most surprising is how similar some of the limitations that we're running into with agentic development are so similar to things that I saw earlier in my career with things like web development. And I'll give you an example. Like the LLMs fundamentally all have three core limitations. Number one, when you get down to the API call, the context window is stateless, right? And so we use things like short-term and long-term memory to overcome the statelessness of that part of the API call. The frontier LLMs are all trained on public data. So how do you get proprietary data into them? And typically that's with some kind of RAG pipeline, which which really caught on fire in about 2024. And then because there's a knowledge cutoff, right? There's a point at which the frontier labs have to stop training and have to put them in inferencing. So there's a knowledge cutoff. There's a date past which the LLMs don't know anything about the world. And that's what things like MCP tools have overcome. So in particular, like the statelessness, if you go back far enough in web development like I do, I mean, we take for granted now that successive calls, HTTP calls to a website and it remembers who were, like you don't get that for free because HTTP is stateless as well. So there's a lot of similarities to what we saw, like there was web before there was LAMP stack and that's about where we are right now in agentic development. >> One of the things I've heard consistently is that companies are interested in what I call sovereign memory, right? Memory that they control, that they manage, that they don't have to give away to anybody else. In that world, they also want sort of a buffet style choose your own solution that slots into their whatever harness they've got, uh whatever other tools they're using. Is it very much like that's the philosophy that MongoDB is approaching things with? >> Yeah, I mean, the philosophy we've had for a long time has been, you know, A, listen to customers and B, give you options. One of the ways that I put it to IT decision makers a lot is like we're selling choice. Like you pick. Do you want to run it on-prem? Do you want to run it in your hyper scaler of choice? Do you, you know, do you want to use Anthropic models on bedrock or do you want to use OpenAI, you know, directly with their endpoints? It's too early to make choices now that will limit your flexibility 18 months from now. I mean, we've both been around corporate IT long enough to know that the biggest fear an IT decision maker has is something I decide today going to limit my choice when the market shifts 18 months from now, and now I'm locked into a three-year contract, and there, there's nothing I can do other than spend more money. And one of the ways that I flip it around and question what I'll ask an IT decision maker is what's the best model for your agents going to be 18 months from now? That is an unanswerable question, right? Nobody knows the answer to that. You can't answer. And similarly, should you run your agents closer to your users? Should you run closer to your data or would you necessarily have the same answer for all your agents? So those are just some examples of why flexibility and being able to preserve choice is so important at this point in the market right now. We're somewhat influenced, I should say, by the story the mainstream media tells about AI. And you hear it like, you know, all jobs disappearing in the next 18 months and those sorts of things. Anybody who says that has never worked in corporate IT. It doesn't work that fast, right? Any of these adoption cycles take time. And as we've seen with a a variety of different things in the last six months, like the security is paramount for an enterprise because they have to protect their intellectual property in different ways. And you can't just flip a switch and make that work. And that's where that limitation I talked about before, that they're trained on public data. So what happens when I want to apply it to a proprietary problem? I have to be very careful about how I do those interactions. >> There's no way to guarantee security unless you know exactly where the memory is sitting, you know the retrieval layer, you know kind of how the model is eating and feeding, you know what your zero uh data retention policy looks like, all of that stuff. >> Tell me if this is what you're seeing. So there there's exceptions. There's things like uh more sophisticated customer service chatbots and there's things like recommendation engines for retail. But by and large, I would say as many as 80% of AI deployments right now in the enterprise in Fortune 500s are employee facing. They're not customer facing. And the reason they're employee facing has two reasons to it. One of them is the the data security that you just mentioned. If you and I work for the same company and you see my salary, that's not a great outcome. But if you and I are customers of a third party and I see your customer data, that is a objectively worse outcome. That's a VP has to get on a plane kind of outcome. So so that's reason number one. Reason number two is every employee on the planet has some key performance indicators that is used to judge their productivity and they're often bonus on those key performance indicators. If you take AI and you put it in their workflow and you see a sudden jump in that productivity, you can attribute it to the AI and then you can a back of the envelope ROI calculation. So, I see a ton of employee facing AI use cases both because the data security reason and because it's easier to compute ROI. It's way riskier for either of those things to do customer facing right now. RAG is great for the knowledge in your enterprise that you've recorded, but what about the knowledge you haven't recorded? And that's where you need a more sophisticated memory. So, uh when we were first testing this out with customers, we had a a large international bank that you would know that had a global network and they tried it out in their network operations center, their knock. So, think about there's certain things, there's certain runbooks and troubleshooting that those things are written down and that's great for RAG. But what about the things that you figure out while you're doing the troubleshooting? Those things don't often get documented, but they're still worth capturing in a more sophisticated agentic memory session. Further, another access of of this is if you and I are both NOC engineers, maybe you're way better at the job than I am. So, even though you're better at the job, we're we're both parts of the same IM groups because we have the same job classification. Shouldn't I be able to reuse your better memories to make me better at the job? So, there's an access of this where you're trying to capture the things that aren't written down and there's an access of this where you're trying to make it so that the high performers can share their knowledge with the others. So, what this bank did was they turned on writing for new memories to just the top 10% of their NOC engineers and everybody had read access. So, now you start to get this group think where not only do you have better memories that you can use to either not engage in the agentic loop at all because you've got a prior answer or when you do engage with the agentic loop, you can do so in a more lean fashion because now you don't have to ask for a new plan every time. You've got this set of plans that you're developing through the agentic loops over time and then reusing. And the difference there compared to long-term and short-term is long-term and short-term store that data based on when it was collected, not based on how you might use it in the future. And this sort of second generation of memories that we're seeing do the latter. They start to store the information based on how you might use it for future agentic loops. >> Yeah, they're storing it based on utility, right? I don't know about you, but one of the things I run into is a very persistent defect when I'm interacting with AI is the AI will tell me it knows. The AI will tell me it understands. The AI will tell me it listens to my critique of whatever it's doing. But then I come back next time, time after that, it's doing the same darn thing. It hasn't actually learned. >> I mean, we've all worked with confident idiots, right? When it comes to like human beings and now agents are also sometimes they have this false confidence that maybe they shouldn't. And I remember distinctly, you know, seeing like a mainstream news report, one of the ones about how jobs were going to go away. And then the next day, Claude couldn't tell me what day of the week it was. Like that still happens. Um, so you still need this reinforcement and that's where this sort of next level sophistication with the memory ends up being critically important because that's where you store the goodness is in these new memory systems so that you can swap out the LLMs as they become better or as you find a cheaper alternative. It gives you optionality to to not be beholden to a particular LLM if you store things in rag pipelines and if you store things in more more sophisticated memory systems. You make the LLM more portable in a way that it's not if you rely more on the LLM for all the details. >> Yeah, you basically get to have your cake and eat it too, right? You get control over the memory system and then you can pick whatever the LLM of the day is and go after the intelligence the way you want. So, one of the things that I want to touch on you talked a little bit earlier, and I think this is perceptive about the idea that what you see is a big trend toward internal facing AI applications and much more cautious walking toward facing the end customer, and what that looks like because the liability is higher, the stakes are higher etc. To what extent do you think that trend is going to flip or change next year? >> Yeah, I think in order to get there, what you the biggest piece you need is governance. And so a lot of what that boils down to is what agent gets access to what tool under what set of circumstances? And then do you have enough auditing in place to be able to backtrack and understand why it made that decision? Once you have that, that's when you can start to do customer facing use cases at scale. So I think it largely comes down to getting the governance right and that governance needs to be tied into your existing IAM in some way. So like one of the examples that we talked about at a show that we just did in Toronto was this idea of suppose you and I work for a grocery store chain and an unexpected heat wave comes that might change our inventory. Um I'm the assistant manager and you're the manager. So when an agent runs and it's running with my identity, maybe I have the ability to change an inventory order up to $1,000, but because you're the manager, you have the ability to do it up to $5,000, let's say. So it's the same code, it's the same LLMs, it's the same memory. What distinguishes those two situations and the way that the system works is under whose identity and under what set of governance rules dictate who is allowed to do what? Because at the end of the day, if something goes wrong with that $1,000 order, it's on me, the assistant manager, because it's running as my identity, whereas, you know, you're higher up the hierarchy than I am, so you can take more risk. >> If you could say one thing that doesn't get talked enough about to an audience of builders, of leaders who are listening to and watching this show, what would it be? >> What doesn't get talked about enough? I I think I'm incredibly biased here. It's understanding like the history and the limitations of what we've overcome before. We've touched on this a couple of times, right? Like memory and HTTP session are the exact same conversation, right? Things like business teams running models or building agents and you know, shadow IT in the cloud era, it's the exact same conversation. We see the same things happening over and over again, and it always comes down to whatever the scarce resource is or whatever the limitation is. And as we talked about at the very beginning, for the models, it's statelessness of them. It's that they uh are trained on public data and that they uh have this knowledge cut off. It's understanding how that maps to things we've already solved with previous evolutions. Like that doesn't get talked about enough. >> No, it really doesn't. And I feel like, instead, we have this sort of "Chicken Little" world where everyone is running around saying the sky is falling all of the time, and no one has the ability to remember back and say, "We have 50 years of computer science that we can reliably draw on to understand what is going on here." We don't have to pretend that this is all denovo, brand new. It's never happened before. No, these problems have analogies. We've solved a lot of them before. >> You can look to the past to find solutions for the future for a lot of this stuff, right? >> Yeah. You really can. Yeah, that sounds like a book that you should write. >> I'm too busy with the Legos. >> All right. Well, thank you for coming on the show. This has been so much fun, Pete. >> Thank you. I've had a lot of fun as well.
