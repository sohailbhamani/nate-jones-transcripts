---
title: "I Tested Sonnet 5.6 vs Opus 5.6: How To Know When to Use Each Model"
video_id: "zoQIBh8mDkA"
youtube_url: "https://www.youtube.com/watch?v=zoQIBh8mDkA"
publish_date: "2026-12-29"
duration: "20:03"
duration_seconds: 1203
view_count: 54
author: "AI News & Strategy Daily | Nate B Jones"
description: |
  I tested Anthropic's new Claude models, Sonnet 5.6 and Opus 5.6, on the same jobs to see which work goes to the cheaper Sonnet, when Opus earns its price, and how to tell whether a second AI is worth paying for. The test kit is in the full post.
  
  Full post:
  https://natesnewsletter.substack.com/p/claude-sonnet-vs-opus-5-6?utm_source=youtube&utm_medium=video&utm_campaign=claude-sonnet-vs-opus-5-6-launch&utm_content=description
  
  Nate's Library MCP (every prompt kit and guide, inside the AI you already use):
  https://unlock-ai.natebjones.com/guides/how-to-connect-nates-library?utm_source=youtube&utm_medium=video&utm_campaign=claude-sonnet-vs-opus-5-6-launch&utm_content=description
  
  My Links 🔗
  👉🏻 Newsletter: https://natesnewsletter.substack.com/?utm_source=youtube&utm_medium=video&utm_campaign=claude-sonnet-vs-opus-5-6-launch&utm_content=description
  👉🏻 X: https://x.com/natebjones
  👉🏻 TikTok: https://www.tiktok.com/@nate.b.jones
  👉🏻 Instagram: https://www.instagram.com/nate.b.jones
  
  Comparing Claude model performance shows that using a more powerful AI model does not always guarantee better results.
  
  Testing Claude Opus 5.6 and Sonnet 5.6 alongside OpenAI Astra reveals a counterintuitive outcome. When Opus provided the orchestration instructions, Astra frequently missed errors, while the less expensive Sonnet model produced more reliable performance. This suggests that the complexity of the larger model can sometimes negatively impact the effectiveness of a secondary checker.
  
  Understanding how to optimize your model selection is critical for building reliable agentic workflows. We break down these findings to help you determine which model to choose when precision and error detection are the priority. Relying on the most advanced AI model is not a substitute for testing how different architectures interact in your specific pipeline.
  
  In this video, I share the inside scoop on what Sonnet and Opus 5.6 are each good for:
  - Why both 5.6 models caught a loading dock mistake the older models missed
  - How Sonnet and Opus did as orchestrators for Astra and Neon reviewing code
  - What a snowstorm film and 94 extension cords show about each model
  - Where I use Sonnet, where I use Opus, and how to switch
  
  Give Sonnet the jobs where you already know the right answer, save Opus for open-ended work, and test any second AI before you pay for it.
  
  Chapters:
  
  00:00 The expensive boss
  00:51 How long did the loading dock sit empty?
  03:07 Who should check the code?
  06:10 The Friday meeting test
  09:40 Opus and the snowstorm film
  11:44 Claude-lish, extension cords and plastic owls
  14:57 How to steer a proactive model
  16:25 When I choose Sonnet or Opus
  17:49 Run the test on your own work
  
  Listen to this video as a podcast.
  
  Spotify: https://open.spotify.com/show/0gkFdjd1wptEKJKLu9LbZ4
  Apple Podcasts: https://podcasts.apple.com/us/podcast/ai-news-strategy-daily-with-nate-b-jones/id1877109372
  
  Subscribe for weekly AI strategy breakdowns, and comment whether you think model size or architecture matters more for your current workflows.

yt_tags:
  - "opus 5.6 vs sonnet 5.6"
  - "Claude model performance"
  - "Opus 5.6"
  - "Sonnet 5.6"
  - "OpenAI Astra"
  - "agentic workflows"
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
  - "claude opus 5.6"
  - "claude sonnet 5.6"
  - "sonnet vs opus"
  - "claude code"
  - "anthropic"
  - "openai astra"
  - "gemini neon"
  - "which claude model to use"
  - "ai code review"
  - "multi model ai workflow"



# AI-enriched metadata
content_type: "Tutorial"
primary_topic: "AI Strategy"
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
    - "Slack"
  people:
    []
  products:
    - "Claude"
    - "Claude Code"
    - "Gemini"
    - "Make"
    - "Opus"
    - "Sonnet"
  models:
    - "Claude Opus"
    - "Gemini"
concepts:
  []
summary:
  - "6: How To Know When to Use Each Model

You've probably seen people set up Claude Opus as the boss and have another AI check its work"
keywords:
  - "ai-tools"
  - "anthropic"
  - "career"
  - "claude"
  - "claude-code"
  - "coding"
  - "frameworks"
  - "gemini"
  - "google"
  - "make"
  - "openai"
  - "opus"
  - "slack"
  - "sonnet"
  - "tutorials"
---

# I Tested Sonnet 5.6 vs Opus 5.6: How To Know When to Use Each Model

You've probably seen people set up Claude Opus as the boss and have another AI check its work. It feels like a safe move to have the frontier model do that. I tested that with both of Anthropic's new models, Opus 5.6 and the cheaper Sonnet 5.6. When Opus told OpenAI's Astra what to look for, Astra missed a mistake that it caught on its own, whereas when Sonnet wrote the instructions and orchestrated, Astra worked better. So the expensive boss made the checker worse, and the one that cost half as much per token did the orchestration job better. This is why you test people. I've had early access to both for almost two weeks. Claude got a lot smarter. It did not get easier to work with. I'll show you which jobs got the cheaper Claude, where you want to spend the money on Opus, and how to tell in a a test whether a second AI is actually worth paying for. If the models are this smart, how do we think about reviewing? That's going to be a big bottleneck in 2027. When we think about what we do with AI, we have to think about how these models review each other's work and where we come in. We can talk all day about which model did a better job on which thing, but you have to be able to run a review that says, "This model is going to review this task in this way, and I have confidence in this aspect of that review, and this is where I'm going to step in." In other words, if you ask an AI to check a piece of software and it says it looks great, how would you know that it actually looks great? Well, I tested that too. I asked Sonnet and Opus both 5.5 and 5.6 to build the same simulation. If you've got trucks waiting at a loading dock in the morning, how much shorter would the weight be if you opened a second bay? Why did I do this? Because it's not just for trucking, it's actually testing their ability to simulate problem sets and to evaluate multi-dimensional problems using software. And I want to evaluate consistency too. So I had each model build the trucking simulation different times. Both 5.6 models were quite a bit faster, which I experienced anecdotally. If you thought Claude was slow, it is not nearly as slow now. It is a lot faster. Sonnet and Opus both. And on the first try, all four models got the timing right. 5.5 and 5.6 generation both. What interested me was a number every one of them volunteered that I hadn't asked for. And that was this. How much of the morning was the loading dock busy for? If you play this simulation forward, which you can, and you watch the clock when I move every delivery to 9:40 in the morning, I've got one door, one crew, and the morning shift ending in 20 minutes at 10:00. Look how long the dock sits empty. Could it possibly have been busy for most of the morning? No, you can see it. But both older models said it was busy because they counted the work the crew did after 10 as part of the morning, and both new models realized the crew was off at 10 and stopped counting at 10. This is why I love building stuff, because you can get at subtle aspects of correctness in ways it's hard to explain any other way. So we've got four pieces of software, two with exactly the same mistake. Now we can ask other AIs to review the code. Remember, you want separate reviews. And I went farther than just Opus and Sonnet. I checked with other models. I checked with Astra and I checked with Neon. We had each model check the code alone first. The first model got the assignment we'd given the builders. It could not see the code. Its only job was to tell the other model how to check it because I'm testing for orchestration a little bit here as well as for review. The second model was supposed to check each file separately and send its findings back to the first model to make the final call. So we're testing, can the model do the work? Can the model delegate the work? And that makes it easy to understand sort of orchestration capabilities. And remember, we're testing multiple models here. I think one of the things that's important to do is to understand these models in the context of the wider world in which we operate. Most of us have multiple labs that we work with. Look at Google's Gemini Neon results first. On its own, it found the mistake in a single file with Sonnet's instructions to it. When Sonnet was orchestrating Neon, it found both mistakes. So what did Sonnet ask for? Frankly, it was just really specific. Check every caption, try late arrivals. It just pushed Neon to find stuff. And so that was a successful orchestration, but we're not done yet. When we gave the same checklist to Astra from Sonnet, Astra actually proposed the test I just showed you here. Move everyone to the end of the morning. Astra had already found both mistakes on its own, and when I tried to put Opus in charge of Astra, Astra missed a mistake it had caught by itself. And so I'm not sharing these orchestration results with you here to tell you to always orchestrate. My point is to say the labs don't talk about how these models talk to each other. Increasingly, our workflows are multi-model. It really pays to do testing like this, and I'm trying to show you how I'm doing it in a simplified example so you can do it for yourself. And if you want to, that is part of what today's Substack guide is all about, is how you set up and drive that kind of testing in a way you feel confident about for your work. The public benchmarks don't matter nearly as much in 2027 as private benchmarks that help you understand what works for you. And so what did I learn from this little Astra, Neon, Sonnet, Opus exercise? I learned if I'm already using Astra, it it's a great checker. I'm learning if I'm using Neon, Sonnet seems to be a great orchestrator for Neon. I think the takeaway I have from a Claude perspective is that one, we should not sleep on Sonnet. It's cheap, it's specific. That specificity can show up in interesting ways in orchestration patterns, and [gasps] we should take that seriously and test into it. Two, with Opus 5.6, it has great productivity. It has great taste in terms of what it can do. It's an absolute monster for coding. But all of that power does not mean it's automatically the right orchestrator for you. Again, test into it. But this brings me to my next point. If you're testing two models and one of them is a Sonic class model, one is Opus, these are different classes of intelligence. How do you know when to use the lower class model? You want to use it as much as you can because it's cheaper, but you don't want to overuse it. And I tested that too. Let's say it's Friday. You're about to walk into a design review for software. You look at the invite and there's an AI note taker on it because there always is right now. You could have sworn that you guys decided to stop using the feature. And someone says, no, we talked about it Wednesday. We said we were going to use this feature. It's part of the design review. That's why we wrapped it in. Well, who's right? I have seen executives comparing notes on this. I've seen people going back months in meetings. I've seen people going through emails and Slack. It occurred to me that we don't have to do this anymore. We can have the answer to these problems. So I actually built a little solution for this and I gave it to both Sonnet and Opus to work through. I wanted them to work through stuff that I've worked through in these problems, the company wiki, the Slack, the emails. I invented an entire corpus of docs for it to work through. And when I did that, I asked Claude code to build me a page that I could open on the way to the meeting that basically says, this is what happened for this week. This is what the answer was if you're confused. This is where the disagreement comes from. And you can actually see what Sonnet and Opus built. This is what Sonnet built. That's the first one. You can click on Wednesday and you can see exactly what your colleague remembers from the notes. The person running the pilot said you could invite the note taker by hand to an internal design review if everyone in the room agreed. But now if you click Friday, someone had to ask how to get the bot to leave and look at the exact words of the person running the pilot. Let's go back to Monday's arrangement for now. Well, now we have to go back to Monday. You can take your own notes and paste them into the note taker and you can keep the bot out of the meeting. And that's how you sort of resolve it. And I asked a different AI what to sort of check and look at. Well, Open AI's Astra never saw the code. It went straight to a day the note taker's maker announced a feature nobody had approved. It went straight to Thursday in our made up little timeline. And frankly, both models got it right. You can send the same page to two people who remember two different decisions, and you can let them see where the underlying structure of the conversation changed, where they disagreed, why they disagreed. And at least you can have a conversation based on who actually said what, rather than just he said, she said remembering stuff. So that was nice. Resolving disagreements is something we need to be doing faster in the age of AI anyway. So what I found with Sonnet is Sonnet is good at following the instruction, but it misses some of the advanced proactivity that you get that is positive. You miss some of that with Sonnet and you have to be okay with that if you're asking Sonnet to do a task, which many tasks, it's great. Like you don't need that proactivity. So where does all of that net me out? It nets me out as Sonnet was correct. Sonnet solved the problem. Sonnet answered the question given, but Sonnet was not as deeply proactive as a more advanced model. But that's okay because Sonnet costs half as much as Opus and you want to have options that are really intelligence that are cheaper. And so I consider that a win. And that brings me to Opus. Where would I use Opus? Opus is on the frontier as far as ability to code, ability to deliver value, and it does that proactive delight as well. SeaTac had a massive snowstorm. This is why I'm wearing a beanie. Seattle's very cold. We had the whole airport shut down. There was an NWS forecast mess. It was an adventure. I had Opus make a video about all of that. It made a video about a real flight that took 37 minutes to fly in in air and land in Seattle and sat on the ground, I'm not kidding you, for over 11 hours as the snow fell all over the airport. I asked Opus to make a movie about it. Opus made a movie. It tracked every plane into SeaTac. It tracked the layout of the airport. It was able to show the snow accumulating. It followed the story of that particular airplane. It was very photorealistic. And then, and I loved this, it decided to add a beanie to this little kid outline in the window as the kid was just waiting for the airplane to come into the gate. Cuz yes, there were children on the flight. I'm sure that would have been really tough as a parent. But from a delight perspective, I didn't have to say make this simulation more realistic. Opus is a monster at graphics. It just figured out this is [gasps] the view I want of the plane. We want to have a little touch of humanity here. And I frankly tested it lightly. The point is getting a sense for this kind of model smell and proactivity that we can grab and use other places. And so when you look at that, you see one, Opus is great at graphics. Two, Opus can take a relatively short prompt and expand on it with high rigor. It had to map the airport, it had to map the flights and all of that. Three, [gasps] Opus is also really, really strong at being able to put together a narrative or a story around what happened. And so the whole like pacing and the story of the airplane, it did really well. That is distinct from the language that Sonnet and Opus use to communicate with the user. And remember when I opened this and I said the models are not easier to work with, it's because they're using Claude Lish a lot. That has not changed. I have to translate Claude Lish. You have to translate Claude Lish. They are communicating using language that makes sense to them, but they are very sticky to steer. If you want to steer them in a different direction with language, just adding a skill is not going to change the they default, right? You have to steer pretty hard. I gave it hundreds [gasps] of examples of how I write and talk that helped some. You can go farther on that if you want, but it was not easy to steer these models on language. But that doesn't mean they don't understand narrative. That doesn't mean they don't understand pacing. That doesn't mean they don't understand how to think through problems at a very high level. They're very intelligent models. If you've ever asked Claude to write something in your voice, you've probably run into what I call Claudelish. I decided to test this. So when I was testing this model, I made up a volunteer to film club who cleaned out a closet, found 94 extension cords, and wanted to ask the other clubs how many they had. Well, Sonnet and Opus did not score very well. Both of them wrote the number 94 and then spelled it out again, 94. Sonnet gave it an exclamation mark. So you do what everyone tells you to do. You instruct the model about tone and see if that helps, right? Dry sense of humor, keep the hesitations in. Sonnet comes back with, um, how many does your club have? asking for no particular reason. Well, 94 reasons. I don't know. Model humor is not getting better. I think the 94 extension cords are fine on their own. They're pretty funny. What's worked better for me with Claude is to give it samples of someone talking. And so I gave models two samples, two edits, and the reason for the edits, and I gave them something new to write based on the example. And I I want some humor, so we're going to be talking about plastic owls. Why not talk about owls? Why not have some fun? Don't get lost here. The whole thing we're testing is how these models respond when we are pushing them outside their sort of sample like likely training data. We're trying to give them something novel they haven't seen. We're trying to find out how is their language in these situations so we can measure LLM language generality just a little bit. Get a little glimpse of it. And of course, you'll have to test for yourself. And so in this world where we gave models two samples, two edits, and the reasons for the edits, here's what Sonnet wrote. I'm just going to read it to you. It's kind of fun. I opened a cupboard behind the stage and found 83 plastic owls. Do any of them belong to your club? If so, I'd like you to come get them. Yes, we're still in film club world. We're having fun this movie season. Now, that sounds better. Where'd that last sentence come from, though? Well, look at one of the samples I gave Sonnet. It was about coffee pots. The volunteer wanted people to come get their coffee pots. All we asked about the owls was who owned them. Now, it's really, really interesting that Sonnet decided to pull some of that language into a new verbal context and that that was the way it decided to imitate. I think there's an insight there into the way Claude learns our language that scales. Now, back to proactivity. Remember I talked about Opus putting a hat on the kid in the airplane video? Metaphorically speaking, I'd like to be the one who decides whether to ask someone to come pick up my owls, right? I want to kind of shape the proactivity. So, I'm trying giving Claude the assignment. I'm trying giving Claude Opus examples. I'm giving Claude Opus a draft and a fresh chat. Which promises, requests, or claims did the writer add? And show me the ones you can't trace back to the assignment. And so now we're looking at whether the models can understand how writing relates to sources. Both models caught the request. Sonnet caught the request in Sonnet's own writing. And by the way, if you're wondering, should you be doing this? You should absolutely be asking your AI where it got stuff and especially if you're shaping it with your notes, with your meeting transcripts, as so many of us are, make sure it can source stuff back there. In this writing exercise, one of the things I learned is that you can absolutely get that second opinion that's helpful without paying for another subscription. You can give a new chat a specific job as long as you've been clear about what you want Claude to write about in the first place. And so this goes back to like, are you giving Claude access to data that Claude can use to either write like you or accomplish assignments because it has information? That same data will be useful when you ask a fresh Claude session to review. And that's a good general purpose thing that you should take away for other AI tools as well. All right, so you're sitting down with Claude code this evening, tomorrow morning, whatever time it is for you. How do you decide who does what? How do you pick the model? I would start by asking myself, how am I going to know if the work the model does is any good? If I know how I know, if I know the right answer, Sonnet gets the job. And it's really simple because I just want to be in a position where I can say, here's your mistake, Sonnet. Please fix this and run this every time. I want to be that specific with Sonnet. If I can tell you what I want to feel, if I'm open about how I get there, I'm going to Opus to experiment. And obviously, you can use both in the Claude code terminal. You can use both in Claude co-work. If you're in code terminal, just type slash model and figure out which one you want to use. Opus will work out the plan with you if you type slash plan in Claude code, and Opus can delegate to Sonnet and actually go from there. And while you're looking at the plan, ask Opus what somebody who disagrees with you is going to see. You can ask Opus to be a little bit adversarial. And then when you're ready, you can bring in another model to look at the plan that Opus built, and it can be another instance of Opus. It can be a separate model, if like I used Neon, I used Astra in this example, and they can review that as well before you go to Sonnet to build. Okay, we're going to circle all the way back to the example that started all this. Remember I said there's a kind of artifact that's missing where we all disagree, he said, she said, but now we have transcripts and AI notetakers in the middle. And now everyone's like, didn't we already decide this? But there's a lot of data underneath. This is a situation where you want to understand the output and outcome that align to the human goal in the room. The 2027 lesson to take is that these tools are as good as our ability to drive human alignment using the capabilities they demonstrate. And so, in this world, we're trying to reduce the confusion that comes with meetings. We're trying to make human conversations feel more human. And so, the stuff we build, like this little tiny applet, if we build that with Claude like I demonstrated, and you can say, hey, tell me the disagreements we had in this meeting and where they come from, that is only helpful if you have buy-in from the people you are meeting with to align. And so, the thing I want to leave you with is that advancements in coding must support ability of humans to align and drive the business. I picked meeting disagreements because I think human meetings are one, sticking around, two, characterized by disagreement, three, getting worse because of the number of confusing data points we deal with, and four, we need them more than ever. And we need them to be effective to drive AI alignment. So, for all of those reasons, that's why I put together this little exercise. I hope this video has given you a sense of the felt shape of Opus and of Sonnet. I hope you get a sense of why I think these models are important. We should add them to the toolkit, where they fit. If you want to run these tests yourself, I put together a test kit on my Substack. The link's in the description. You can start with Sonnet, save the answer, and then see whether a second AI changes anything about that, whether that's Opus or some other AI. I can't wait to see you and figure out what you're building with Sonnet and Opus. Have a great winter break.
