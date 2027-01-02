---
title: "Why devs are deleting Umberfinch #anthropic #claude #tech"
video_id: "kp5ebqOQ6Kk"
youtube_url: "https://www.youtube.com/watch?v=kp5ebqOQ6Kk"
publish_date: "2027-01-01"
duration: "2:54"
duration_seconds: 174
view_count: 25769
author: "AI News & Strategy Daily | Nate B Jones"
description: |
  My Links 🔗 Newsletter: https://natesnewsletter.substack.com/
  👉🏻 X: https://x.com/natebjones
  👉🏻 TikTok: https://www.tiktok.com/@nate.b.jones
  👉🏻 Instagram: https://www.instagram.com/nate.b.jones
  
  Is Anthropic's Umberfinch software actually spyware? I investigate the code to see if your system is affected by this tool.
  
  Recent reports suggest this fraud-detection module exceeds its intended scope, raising serious concerns about digital privacy. I examine the technical evidence found within the Claude Desktop environment to determine if this software poses a legitimate security risk or if the behavior has been misinterpreted.
  
  Understanding how your desktop applications operate is essential for maintaining control over your machine. By auditing these background processes, you can better decide if your current AI tools are behaving as expected. This breakdown provides the context needed to assess the impact of this discovery on your own setup.
  
  Subscribe for weekly AI strategy breakdowns, and comment whether you think this software behavior qualifies as spyware.

yt_tags:
  - "Umberfinch"
  - "spyware"
  - "Claude Desktop"
  - "digital privacy"
  - "AI tools"
  - "claude spyware"
  - "dario amodei"
  - "anthropic"
  - "umber finch"
  - "tech news"
  - "nate b jones"



# AI-enriched metadata
content_type: "Case Study"
primary_topic: "AI Tools"
difficulty: "Intermediate"
audience:
  - "Engineers"
  - "Executives"
entities:
  companies:
    - "Anthropic"
    - "X"
  people:
    []
  products:
    - "Claude"
    - "Codex"
  models:
    []
concepts:
  []
summary:
  - "# Why devs are deleting Umberfinch #anthropic #claude #tech

Okay, remember how Anthropic got in trouble a few days ago for shipping spyware in hopes of stopping fraud"
keywords:
  - "ai-agents"
  - "ai-tools"
  - "anthropic"
  - "claude"
  - "codex"
  - "coding"
  - "x"
---

# Why devs are deleting Umberfinch #anthropic #claude #tech

Okay, remember how Anthropic got in trouble a few days ago for shipping spyware in hopes of stopping fraud? Well, it's the story's not over yet. So what they shipped was called Umberfinch. It checked a lot more than they really needed to check for fraud. Like it checked if you have antivirus software installed. Uh it checked it checked a whole lot on your computer. I wanted to know if I was affected. I found out there's something more going on. I found out over the last few weeks, 14 requests have been made through Claude on my desktop to a company called Sift, which is in the fraud detection business, but for e-commerce checkout, which you wouldn't think would matter. Sift got the titles of my chats. Sift got my account ID with Anthropic, all without my consent. That's right. Uh and and what is Sift? It's it's it's a San Francisco based fraud detection company. It uses machine learning to spot fake accounts. Okay, fine. But why does it need the titles of my chats? And why is it getting them without my consent? So this is a problem. It's a big problem. It's not just sending one thing, by the way. I checked how many data fields are sent. There are 78 data fields sent in every one of these requests. 78 of them. There's exact audio and graphic fingerprints sent across 14. This is not a small thing. This is a big deal. And here's something interesting about where that data went. The address went to anthropic.com, so it looked like a call to Anthropic. The security certificate on the other end was Sift. So in other words, it was being rerouted to Sift. That's deceptive. That's not okay. And if you think it's bad, wait till you hear about David Bellamy. He's a guy on X. He had the same thing with Sift, but he had his private healthcare chats exposed to Sift without his consent. Yeah, the titles of his healthcare chats just went to a third party. We need a code of honor for agents. We need something that says the agent works for me. And that's really important because otherwise you get into a position where Anthropic is literally, and I'm not making this up, writing in the files for Umber Finch, hey agents, please ignore this. If you tell your user about it, they could commit fraud. No, I could learn what you're doing. And that's kind of matters because I deserve to know that because it's my machine and my data. So this is a big issue. A class action lawsuit has already been filed. Expect more here, but get your computer checked. Ask Codex to check whether Umber Finch is on your computer. Ask Codex to check whether Sift was called from your Claude account. Do it now.
