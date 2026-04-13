# Product School — AI Agents: Speaker Notes

> **Course**: AI Agents — Product School
> **Instructor**: Dejan
> **Modules**: 6 (across 3 weeks)

---

## M1 — Unlock the Power of Autonomous AI Agents


### Slide 1 — Title

Welcome to Module 1 — Unlock the Power of Autonomous AI Agents. Let’s get started.


### Slide 2 — Class Expectations and Values

Before we dive in, let’s set our ground rules. Be present, be curious, and be respectful. Cameras on is encouraged — it makes a huge difference in how we connect and learn together. And remember, there are no dumb questions here — this is a safe space to explore and challenge ideas.


### Slide 3 — Introductions

Hey everybody, I’m Dejan.
I’m a father of two boys — six and eight — and they definitely keep me busy. I like to say I buy Lego for them… but let’s be honest, I’m really buying it for myself. 
My mornings usually start with lifting some weights and brewing a proper cup of coffee. One thing you should know, I'm a total coffee nerd who tracks beans, grinder settings, and extraction times in a spreadsheet. It’s serious business for me.
I’ve been in product for more than 16 years now, Back in the day, product management meant writing huge specification and then praying for six months that the features would be delivered as expected. What should I say: they never were.
And It’s been incredible to see how much we’ve evolved — and now, in this class, we’ll take it even further by exploring how autonomous agents can take over a lot of that painful manual work, so we can focus on more strategic, creative aspects of product management.
Before Spotify, I worked at SoundCloud, where we built an insights an analytics platform from scratch. I also launched Fan-Powered Royalties — a completely new way paying artists on a streaming service.
I’ve been at Spotify for about 4 years now, helping drive our mission to unlock the potential of human creativity by giving a million creative artists the opportunity to live off their art, and a billion fans the chance to enjoy and be inspired by it.
But enough about me — I’d really love to get to know you.
Feel free to unmute and share, or drop something in Slack or the chat. The more we know about each other, the better we can learn, support, and grow together.


### Slide 4 — Final Project

At the end of our 3 weeks you will present your final project. The topic: Imagine you are the Senior Product Management team at Pactly, a fast-growing B2B SaaS platform for managing strategic partnerships, where your mission is to design and prototype an AI-powered “NDA (Non-Disclosure Agreement.) Helper Agent” — an intelligent assistant that helps non-legal professionals quickly understand, summarize, and assess NDAs. The project deliverable is showcasing your agent, walking us through how it works, and sharing your key insights.
You individually will upload a slide deck that includes your prototype, workflow, any multi-agent setup, and reflections on what you learned. 2-3 groups, you can also do a live demo — if they want but it’s not mandatory.You'll find all the details and a template link in the brief — and remember to make sure every team member submits the deck for the certification.


### Slide 5 — Final Project Deliverables

Here are the key deliverables for your final project. Make sure each team member uploads the slide deck individually for certification. The deck should include your agent prototype, the workflow design, any multi-agent setup you’ve built, and your reflections on what you learned throughout the course.


### Slide 6 — Syllabus

Here’s the full syllabus for the course. We’ve got six modules across three weeks — each one building on the last. Today we’re starting with the foundations of autonomous AI agents. By the end, you’ll be deploying production-ready agents and presenting your final projects.


### Slide 7 — Agenda

Here’s what we’re covering today. We’ll start by understanding the shift from LLMs to agents, then explore the evolving role of the AI PM. After that, we’ll get hands-on and build your first no-code agent. Then we’ll dive into the Agent Spectrum Framework to classify autonomy levels. We’ll wrap with key takeaways and a look ahead to Module 2.


### Slide 8 — The Rise of AI as Orchestrator

This kicks off the first major section of the course — the shift from AI as a simple tool to AI as an orchestrator. Let's dig in and understand what that really means for us as product managers.


### Slide 9 — Instructor led Q&A

Let’s pause for a quick chat and talk about the chatbot vs. agent identity crisis — basically, how teams sometimes aren’t sure if what they’re building is a chatbot or an autonomous agent. Have you seen that happen? And what usually causes the confusion?


### Slide 10 — LLM vs Agents

This is the big shift — LLMs generate, but agents orchestrate.
Most AI tools today just respond to a prompt — they generate something and stop.
Agents, on the other hand, orchestrate: they handle multi-step goals, call tools, remember context, and actually work toward an outcome.
Here’s a concrete example: Gemini’s “Help Me Write” feature — you ask it to draft an invoice email, it writes the text, and you copy-paste it. That’s an LLM. Now compare that to the Gemini Assistant Chrome Extension — you say “find the invoice from last week and log it,” and it searches your Gmail, extracts the data, and adds a new row to Google Sheets. That’s an agent. Same brand, completely different architecture.
So in essence it’s between a reactive assistant and an autonomous collaborator.


### Slide 11 — The Anatomy of an Agent

An agent is more than just an LLM — it's a full system. Think of the LLM as the brain, but around it you've got planning — how it breaks down complex goals into steps, memory — how it stores context and learns from past interactions, and tools — how it takes action in the real world through APIs.
So when a user says "plan a trip," the agent doesn't just generate text — it searches flights, compares options, books hotels, and remembers your preferences for next time. That's the difference between a language model and an agent — it perceives, thinks, and acts.


### Slide 12 — LLM vs Agents matrix

This sums it all up — LLMs just respond — one input, one output, and memory that disappears after the chat. Agents act — they remember across sessions, plan multi-step tasks, and use multiple tools to get something done.
So think of it this way: LLMs generate answers, agents drive outcomes.
And as PMs, your job is to decide — are you improving a smart feature, or architecting a whole new autonomous system?


### Slide 13 — real world example

This is a great real-world example using Salesforce’s Agentforce.
Before: Einstein Copilot just responded to prompts — no memory, limited context, reactive only.
After: the agent actually remembers context, uses multiple tools on its own, and even acts proactively.
In short: it goes from “help me do this” → to “I already did this and added what you’d probably need.” The key shift: memory + orchestration + autonomy = real business value.


### Slide 14 — The Evolving Role of an AI Product Manager

This section is all about how your role as a PM evolves when you move from building simple LLM features to designing full agentic systems. Let's explore what that looks like.


### Slide 15 — What does this mean for us as product managers

I recently saw this quote and felt it resonates well. AI isn’t replacing product managers. It’s exposing who was never doing real product work in the first place. And more importantly agents amplify that shift — because now you’re not just managing tickets, you’re architecting decision-making systems.


### Slide 16 — evolving role of the PM

As PMs move from building simple LLM features to full agentic systems, your role expands a lot.
You’re not just prompting a model anymore — you’re defining how it thinks, acts, and behaves — kind of like managing a human team.
There are three big areas:
1. System Intelligence – how the agent thinks, remembers, and learns.
2. System Capabilities – how it takes action and uses tools.
3. Product Strategy – how you create value, measure success, and manage risk.
So you as a PMs are now designing decisions, trust boundaries, and autonomy levels, not just features.


### Slide 17 — System intelligence

This is the first PM responsibility — System Intelligence — basically how your agent thinks, remembers, and learns.
You’re defining the conversation lifecycle — what “done” means, when context resets, and how the flow continues across interactions.
You also own the memory policy — what data the agent keeps, for how long, and how it stays compliant.
Evaluation shifts from just “accuracy” to decision quality — is the agent reasoning well and explainably?
Finally, you shape learning and adaptation — designing safe feedback loops so the agent can improve without picking up user bias or bad habits.
A great example here is Expedia’s Romie — their AI travel agent retains trip context across days to manage bookings and audits reasoning to enforce constraints. It learns permanent traits like “vegetarian” while strictly governing memory and encrypting passport data, but purges sensitive chat logs. That’s System Intelligence done right — the PM decided what to remember, what to forget, and what to protect.


### Slide 18 — System Capabilities

The second PM responsibility is System Capabilities — basically how your agent acts and uses tools.You’ll work with engineering on that perceive → reason → act → evaluate loop — so the agent can operate continuously and adapt in real time.
You also define the autonomy ceiling — what the agent can and can’t do on its own.
Your focus shifts from single tools to tool orchestration — figuring out how different APIs and systems work together, and what happens when one fails.
Finally, success isn’t just about outputs anymore — it’s about impact. The goal is measuring actions and outcomes, not just content or responses.
Think about Spotify’s AI DJ — it autonomously curates sets and switches genres without asking for approval. It orchestrates recommendation engines with generative voice to execute a continuous, hosted session. The output shifts from a static playlist to a real-time, adaptive audio stream. That’s what happens when a PM defines the right autonomy ceiling and tool orchestration strategy.


### Slide 19 — Product Strategy

The third big PM responsibility is Product Strategy — defining the why behind your agent.
You decide whether it’s about efficiency or capability expansion (unlocking new value or revenue).
You also define the deployment model — will it be a visible assistant users interact with, or an invisible backend system?
You’ll shape the governance and risk framework — translating ethics, safety, and compliance into product rules and permissions.
Finally, rethink evaluation — it’s not about output quality anymore, but about goal completion, error recovery, and decision-making quality.
And don’t forget human supervision — you decide how much oversight is built in to keep automation safe but still scalable.
A perfect example is Figma — their AI drives efficiency as an invisible operator, executing design suggestions instantly without a chat interface. They evaluate quality via ‘undo rate’ — if users keep undoing AI suggestions, the system isn’t working. They protect IP via training opt-outs, and enforce supervision by requiring manual acceptance of all AI-generated drafts. That’s a PM who made smart choices about deployment model, evaluation, governance, and human-in-the-loop.
So as AI PMs, our job expands from managing features to managing systems — shaping how agents think, act, and create value. It’s not just about prompts anymore — it’s about designing intelligence, capability, and strategy that work together safely and at scale.


### Slide 20 — Shift in perspective

Here you see three most critical transformations and I want to use an example here. 
Think of Spotify’s AI. First, it evolves from recommending based on your last few songs to remembering your entire musical history — that’s memory and state. Then it evolves again, from suggesting playlists to actually acting — auto-curating, mixing, and evolving your music experience. And once it starts acting, your role shifts to value and governance and you need to decide what it can do on your behalf, how to control it, and how to ensure it creates value responsibly.

### Slide 21 — Build Your First No-Code Agent

Alright — time to get hands-on! We're moving from theory to practice. In this lab, you'll build your very first no-code agent using Langflow.


### Slide 22 — Instructor-Led Exercise

I'll walk you through this step-by-step. Your goal is to build a Writer Agent, connect it to a News tool, and test its ability to write an article based on real-time news. Follow along on your screen — and don't worry, we'll go at a pace that works for everyone.


### Slide 23 — Lab Steps

Make sure you have your Langflow account ready. We'll create a blank flow, add the core components, connect everything, toggle Tool Mode on, select the 4o-mini model, and then test it with a prompt like "Write an article on AI News today." Follow the guide and let's build this together.


### Slide 24 — Instructor-Led Q&A - No-Code Agent Debrief

Let's reflect on what we just built. Two big questions: First, as a PM, what's the single biggest risk of an agent that can browse live, real-time news compared to a simple chatbot? Think about accuracy, liability, and freshness of data. And second, thinking about your own products — what's one simple tool that, if connected to an agent, could immediately solve a key problem for your customers or internal teams?


### Slide 25 — Break

Let's take a quick 5-minute break. Grab some water, stretch, and we'll be right back.


### Slide 26 — Cameras On

Welcome back! Quick reminder — it's always better to see your smiling face. Be present and visible to stay engaged and keep interactions valuable.


### Slide 27 — The Agent Spectrum Framework

Now we're moving into the Agent Spectrum Framework — this is how we classify and design AI products based on how much autonomy they have. It's a model that will help you make strategic decisions about where your product sits today, and where it should go next.


### Slide 28 — Agent Spectrum

This is the Agent Spectrum and it shows how AI products evolve as they gain more autonomy.
At first, AI works as a Helper, doing simple, directed tasks.
Then it becomes a Teammate, collaborating and sharing context with you.
And eventually, it becomes an Operator, acting on its own to achieve goals.
So it’s really about the journey from helping you do work to doing the work for you.


### Slide 29 — Agent Spectrum overview

“This shows the four stages of AI agent autonomy.
We start at 0, where the agent is basically reactive — no memory, no actions.
At 1, the agent can use tools — simple stuff like summarizing or searching, super fast ROI.
At 2, it becomes semi-autonomous — it can run multi-step workflows but still needs a human check.
And at 3, we’re at full autonomy — the agent can take goal-driven actions on its own, which gives huge value but also needs strong governance.
As PMs, our job is deciding how much autonomy is safe and useful for our product.”


### Slide 30 — Quick Vote

Let’s do a quick vote on where these real products fall on the autonomy spectrum, from Level 0 to Level 3. We’ve got four products to classify: Microsoft 365 Copilot, Slack AI, Notion AI, and Cursor.
By show of hands or use the hand emoji — vote on where you think each one sits. And be ready to explain your reasoning. There’s no single right answer here — that’s what makes it interesting.


### Slide 31 — Level 0:Reactive

Level 0 is Reactive — these systems are stateless and only respond to single prompts.
Think tools like Jasper, Qwen, or a simple chatbot — they help, but they don’t think ahead or remember context.The PM focus here is on prompt clarity and response accuracy, not autonomy. Metrics are all about speed and content quality, The strategy is simple: optimize for user productivity in a safe, low-risk environment. They’re helpers — not yet teammates.


### Slide 32 — Level 1:tool using

Level 1 is Tool-Using — now the agent can actually call APIs and use external tools to complete a goal.Think Copilot fetching data from Excel, OpenAI Assistants API summarizing a doc, or Google AI Overviews combining search results.
These agents can execute tasks, but they’re still not planners — they follow instructions step by step.The PM focus shifts to defining tool boundaries — what APIs or systems the agent can access.Metrics now include tool success rate and safety checks, not just accuracy.
Strategically, the goal is workflow automation — boosting efficiency with light governance and low risk.


### Slide 33 — Level 2 is Semi-Autonomous

These agents can plan and execute multi-step tasks using memory and reasoning frameworks like ReAct.Think CrewAI drafting a report for review, Claude suggesting next steps from project memory, or Perplexity pulling together multi-source answers.
They’re planners, not fully autonomous yet — they still expect a human in the loop.And this is where eval gates become critical — you’re measuring not just output quality, but whether the agent should even be allowed to proceed.
As a PM, your focus shifts to decision boundaries — what can the agent do without explicit approval?You’ll define evaluation gates and measure things like success rate and human intervention. The goal here: scale team productivity while carefully managing the new risks that come with autonomy.


### Slide 34 — Level 3 is Fully Autonomous

the top of the ladder. These systems can plan, act, and self-correct with minimal or no human input. Think ServiceNow handling IT issues end-to-end, Lindy managing complex workflows like scheduling, or Devin completing coding tasks from GitHub autonomously your junior engineer.
As a PM, your main job now is governance — setting autonomy limits, permissions, and rollback mechanisms.You’ll track audit logs, evals, and strict compliance.The tradeoff: massive productivity and strategic leverage, but you need tight oversight to manage risk and safety.


### Slide 35 — How far up the spectrum

This is basically a checklist for deciding how far up the autonomy spectrum you should go.
   1. Is the problem high-volume or high-stakes?
If it’s risky or irreversible → keep the agent at Level 1 or 2 so a human stays in the loop.
   2. Can we tolerate unexpected actions?
If mistakes would be expensive or hard to undo → definitely require a Level 2 approval step.
   3. Is there clear success feedback?
Only move to higher autonomy if you can measure whether the agent is doing a good job.
   4. Does our data pipeline support continuous learning?
Level 3 autonomy only works if your data/infrastructure can safely learn from real outcomes.
Bottom line: don’t push for full autonomy just because it sounds cool — pick the level you can safely govern.”


### Slide 36 — Autonomy and evaluation ladder

So this ladder shows how “autonomous” a system is — from L0 (basic) to L3 (fully autonomous).
1. Task success grows from simple wins → complex, self-improving loops.
2. Human oversight drops fast — from full control at L0 to almost none at L3.
3. Memory goes from no context → remembering across sessions.
4. Governance and risk go up with autonomy.
5. Lastly Deployment goes from easy launch → needing full eval and safety systems.
 Notice how governance complexity explodes as you move up. At L0 you can ship tomorrow. At L3 you need a full evaluation before even thinking about production.


### Slide 37 — Key takeaways

Let me bring this home with a story. Think about Shopify. A few years ago, their AI was basically a smart autocomplete — Shopify Magic could generate a product description or suggest a subject line for a marketing email. Useful? Sure. But reactive. A merchant still had to do everything: decide what to write, when to send it, and who to target. That’s Level 0 on our Agent Spectrum — no memory, no tools, no initiative.
Then Shopify launched Sidekick — and everything changed. Suddenly, the AI wasn’t just responding to prompts. It was pulling real store data, analyzing sales trends, managing inventory alerts, and even suggesting pricing strategies based on competitor activity. It remembered context across conversations. It used tools — APIs for logistics, analytics dashboards, ad platforms. It started climbing the spectrum — from helper to teammate.
And here’s what matters for us as PMs: that shift didn’t happen because someone wrote a better prompt. It happened because a product team made deliberate design decisions — they defined what the agent could remember, which tools it could access, how much autonomy it should have, and where a human still needed to stay in the loop. They designed intelligence, capability, and strategy as a system — not just a feature.
That’s the core of what we covered today. PMs don’t just prompt agents — we architect them. We define memory, tools, and trust boundaries. We decide where on the autonomy spectrum our product should sit. And we build in transparency and accountability from day one — because trust is the real ROI.

### Slide 38 — Extra Practice and Next Session

Next session’s all about scalable agent design — how to pick the right reasoning pattern (like ReAct or Planner) and tune your autonomy dial.
We’ll also cover the core building blocks — tools, state, and memory — for making agents that are scalable and governable.
And if you want to go fancy the are some Optional practice:

      1. Try building your own Langflow agent from scratch.

      2. Or map your own product’s autonomy level — where it sits today, what value comes from going higher, and what new risks you’d need to manage.


### Slide 39 — Resources and Templates

Here you'll find all the resources for this module — the final project brief, the Module 1 Lab Guide, and additional templates. Make sure to bookmark these for reference as you continue your journey through the course.


### Slide 40 — Q&A

Alright, before we close — any final questions? This is your time to ask anything about what we covered today. Feel free to unmute or drop your question in the chat.


---

## M2 — Scalable agentic design patterns


### Slide 1 — Title

Welcome back everyone to Module 2 — Apply Scalable Agentic Design Patterns. Last session we unlocked the foundations of autonomous AI agents. Today we’re going from concept to architecture — learning the proven patterns that make agents reliable, scalable, and production-ready.


### Icebreaker — True or False: Did AI Really Do This? (6 min)

Quick gut check before we dive in. I’ll read a claim about something AI did. You tell me: true or false? Drop your answer in the chat.

1. In 2025 a humanoid robot originally built for national defence (designed to refuel aircraft) performed a DJ set at a San Francisco nightclub.
Answer: True! It really happened — peak 2025 energy. (Source: New York Post)

2. In 2024 a major “Minions” Super Bowl commercial featured the Minions generating AI-images in real time to advertise Despicable Me 4.
Answer: True! AI met pop culture on the biggest advertising stage. (Source: People.com)

3. In 2025 an AI model called “Nano Banana” was released by Google DeepMind which turned all selfies into 3D figurines and became a viral meme.
Answer: True! One of the most shared AI features of the year. (Verify before each cohort — recency-dependent.)

4. In 2024 a video game called “Oasis” was created entirely by AI (no human code) and is a full commercial Minecraft-style game with major sales.
Answer: False! There were AI-generated game demos, but nothing fully AI-built hit commercial shelves like that.

5. In 2024 an AI-generated music video for Pink Floyd’s song “Any Colour You Like” won a competition.
Answer: True! AI creativity is already winning awards. (Source: EW.com)

6. In 2025 an AI agent replaced the role of tour guide at the Louvre Museum in Paris, answering visitor questions in 20 languages.
Answer: False! But honestly… give it a year.

Half of these sound fake and are real. Half sound real and are fake. That’s why we need to ask: what are we actually building and testing? Let’s get into it.


### Slide 2 — Class Expectations and Values

Just to remind us of our values and principles. Ideally always have your cameras on, be present and arrive on time, participate actively during exercises and labs, use Slack for all communication, and most importantly — network, network, network. Save deeper questions for after class so we keep the flow going.


### Slide 3 — Syllabus

Here’s a quick reminder of where we are in the course. Last week in Module 1, we unlocked the power of autonomous AI agents. Today in Module 2, we’re applying scalable agentic design patterns. And later this week, we’ll architect collaborative multi-agent workflows in Module 3.


### Slide 4 — Agenda

Here’s what we’re covering today. We’ll start with the architecture building blocks — the core components every agent needs. Then we’ll do a hands-on lab where you’ll add a Tooling Fabric block to your agent. After that, we dive into the core agentic reasoning patterns. And we’ll wrap up with the Agent Workflow Spec — your one-page blueprint for translating product requirements into a governable agent design.


### Slide 5 — Architecture Building Blocks

This kicks off the first major section — the architecture building blocks. These are the foundational components every agent system needs to be reusable, scalable, and safe. Let’s dig in.


### Slide 6 — Instructor-Led Q&A - Automation Prerequisites

Let's kick things off with a thought exercise. Think about your typical Monday morning. What's the most time-consuming, repetitive coordination task you wish you could permanently delegate to an AI agent? And to successfully automate that specific task, what categories of information — data, tools, and rules — would you need to provide and standardize for the system to execute reliably? Feel free to post your answers in the chat or unmute and share.


### Slide 7 — Blocks to Standardize

These are the core building blocks every PM needs to think about when standardizing agent systems — things like memory, tools, protocols, multi-agent runtimes, and governance hooks.
Your job is to define how these pieces fit together so the platform is reusable, scalable, and safe for all your agents.


### Slide 8 — Core Architecture: State & Memory

State & Memory is the foundation of long-running, resumable workflows. It handles how your agent remembers and resumes tasks, building connected workflows across steps. You'll decide on the mission lifecycle, memory and privacy policies, data requirements, and operational stability.
And watch out for the key anti-pattern: dumping everything into one giant prompt is fragile, expensive, and doesn't scale. Instead, use tools like LangGraph to make workflows resumable, and vector or SQL databases to store semantic or structured memory.
Before you ship, check: can you replay a failed run, are retries capped, and is PII properly isolated and deleted over time? Duolingo manages personalized learning sessions this way — a vector database for understanding concepts mastered, and SQL for tracking streaks.


### Slide 9 — Core Architecture: Tooling Fabric

Tooling Fabric defines what tools your agent can use and how it's allowed to use them — think of it as the rules of the toolbox. You'll set permissions and scope, input/output rules, execution speed, and vendor strategy.
The key anti-pattern to avoid: letting agents call tools using free-text commands without validated schemas is a massive security and reliability risk. We at Spotify set the "contracts" for how agents safely call tools. Before shipping, check that all tools are schema-validated, sensitive actions like payments or deletes have human approval, and timeouts and usage quotas are in place.


### Slide 10 — Connectivity: Model Context Protocol (MCP)

Model Context Protocol — or MCP — sets the standard for how agents securely connect to apps and data. It manages permissions, access policies, and audits so everything stays safe and governable.
The key anti-pattern to avoid: building custom, one-off connectors for every app creates complex, limited access with no standard logging or auditability. MCP is emerging as a standard across ecosystems — OpenAI, Anthropic, and others are moving toward structured tool calling and standardized connectivity patterns.
Slack, for example, connects agents via standardized scopes, granting access to read specific channels or post without full admin rights — every interaction is scoped, authenticated, and auditable. Before you ship, check: can you list exactly what data and actions the agent can access, is every action logged for audit, and are connections security-reviewed?


### Slide 11 — Scaling: Multi-Agent Runtimes

Multi-Agent Runtimes define how agents work together — how they hand off tasks, share context, and scale across environments. Think of it as creating a digital team of specialized agents that collaborate and hand off work to solve complex goals.
The key anti-pattern: building a single, monolithic "do-everything" agent creates a system that's impossible to debug, evaluate, or scale. Microsoft 365 Copilot, for example, delegates tasks to specialized agents — handing data analysis to Excel and content drafting to Word — while the runtime manages state and data handoffs.
Before you ship, check: is there a clear org chart defining each agent's role, are the handoff data contracts strictly defined, and is there an escalation path if agents get stuck in a loop?


### Slide 12 — Governance and Safety Layer

This one’s all about governance and safety — basically, how we make autonomy trustworthy.
Governance Hooks are your system’s safety net: things like logging, audits, eval gates, explainability traces, and human-in-the-loop checkpoints.
These let you track what the agent is doing, catch failures early, and keep humans in control when needed.
The key mistake to avoid? Treating governance as an afterthought. Treat it like testing in staging — you end up with untraceable systems where failures can’t be reconstructed, discovered only in production.
A great example is Salesforce Agentforce — they ensure trust by routing every interaction through a secure gateway that masks personal information before the model ever sees it. Every prompt is logged to an audit trail, and outputs are scanned for toxicity, guaranteeing compliant enterprise automation. That’s governance baked in from day one, not bolted on after launch.


### Slide 13 — Add a Tooling Fabric Block to Your Agent

Time to get hands-on again! We're heading back to the lab to expand your agent's capabilities.


### Slide 14 — Instructor-Led Exercise

I'll walk you through this. You're going to return to the Writer Agent you built in Module 1 and expand its capabilities by adding new components to its Tooling Fabric — specifically the URL and Calculator tools.


### Slide 15 — Lab Steps

Return to your Writer Agent in Langflow. Following the guide, add both the URL and Calculator components, connect them to your agent and toggle them on. Then open the Playground, delete the old chat history, and test your agent with the new prompts from the guide to check its self-awareness and new tool capabilities.


### Slide 16 — Instructor-Led Q&A - Tooling Fabric Agent Debrief

Alright, let's share some reflections about what we've learned so far. Two main questions here:
         1. If the URL tool behaves differently on blogs vs. news sites — what does that say about how we handle governance and errors as PMs?
         2. Now that your agent has multiple tools — how do you make sure it picks the right one when the user's prompt is vague, like 'What's the total on the latest Nvidia story?'
Please unmute or post in chat to share your thoughts.


### Slide 17 — Break

Let's take a quick 5-minute break. Grab some water, stretch, and we'll be right back.


### Slide 18 — Cameras On

Welcome back! It's always better to see your smiling face. Be present and visible to stay engaged and keep interactions valuable.


### Slide 19 — Core Agentic Patterns

Now we're getting into the meat of this module — the core reasoning patterns that define how your agent actually thinks and makes decisions.


### Slide 20 — beyond the prompt

Its essential to move beyond prompt engineering — because a single giant prompt might work once, but it’s fragile and doesn’t scale. our job isn’t just to write better prompts — it’s to design reasoning structures that balance speed, safety, and reliability.
Think about Spotify: if an AI agent is helping artists analyze audience trends and plan release strategies, we can’t just send one massive prompt like “summarize all artist insights.” That would be slow, inconsistent, and prone to errors. Instead, we’d design a reasoning flow — one step to pull the data, another to analyze patterns, and a final one to recommend next actions — making it fast, explainable, and reliable.
So the question to ask is: which reasoning structure gives the best trade-off for your users — speed, safety, or depth?


### Slide 21 — Agentic Pattern Playbook

This is your Agentic Pattern Playbook — basically, the different “brains” you can give your agent depending on what it needs to do. Each pattern has a trade-off: some are faster, some are smarter, some are more expensive.For example, Planner–Executor is great for multi-step workflows, ReAct helps with reasoning and retrieval, and Reflection improves quality by letting the agent review itself.Tree of Thoughts is for deep planning, Routing for governance and control, and Multi-Agent setups for big, complex pipelines.The key takeaway — pick the right reasoning pattern for the job, not just the fanciest one.


### Slide 22 — Pattern 1: Planner-Executor

Let's go deeper on each pattern. Planner–Executor is like how a marketing automation tool works. Think HubSpot or Notion AI planning a campaign: one part of the system creates the plan — schedule posts, draft emails, push notifications — and another part executes those tasks one by one. It's great for multi-step workflows where auditability and structure matter, but it can be slower if the plan isn't well-defined. Real-world examples include Expedia breaking complex trip requests into sequential booking tasks, and GitHub Copilot Workspace generating a step-by-step plan before writing code.


### Slide 23 — Pattern 2: ReAct

ReAct is more like Grammarly — the agent reasons as it goes, pulling data, generating, then checking its own output before responding. It's a Think → Do → Learn → Repeat loop — the agent's inner monologue. It's ideal for search, analysis, or writing where live reasoning and accuracy matter, even if it's a bit slower than a direct response. Google AI Overviews use ReAct to answer user queries, and Grammarly uses a reasoning loop for complex edits.


### Slide 24 — Pattern 3: Reflection

Reflection is like how Google Docs’ “Smart Compose” reviews and refines its own suggestions before showing them to you. The agent generates an answer, then steps back and evaluates it against a goal — like correctness, clarity, or tone — and rewrites it to improve quality. It’s perfect for things like polished emails, reports, or summaries… but it does require more compute because it’s essentially reviewing its own work. Cursor detects terminal errors and self-corrects code syntax automatically. Jasper critiques drafts against brand guidelines to enforce style.


### Slide 25 — Pattern 4: Tree of Thoughts

Tree of Thoughts is more like how Airbnb searches for the best listing options. Instead of following one idea straight through, it explores many possible paths at once — different combinations of location, price, amenities, dates — then compares them and selects the best overall match. This makes it powerful for planning, strategy, or multi-step decision-making… but it’s computationally expensive because it evaluates many branches before choosing one. Airbnb explores multiple parameters to rank and recommend Guest Favorite properties. Google Maps simulates multiple routes simultaneously before recommending the optimal path.


### Slide 26 — Pattern 5: Routing

Routing is like a smart dispatcher. It decides, “Who should handle this — AI or a human?” You'll see this pattern in Microsoft Copilot or Google Gemini workflows, where the system decides whether to summarize an email automatically or route it to a person for review. It's great for governance and control, especially when accuracy matters more than speed. Stripe routes support tickets based on urgency, and Microsoft Copilot routes queries based on capability.


### Slide 27 — Pattern 6: Multi-Agent

Multi-Agent setups are like a digital product team — specialized agents (a researcher, writer, and reviewer) collaborate to complete a big goal end-to-end. Tools like CrewAI and Microsoft AutoGen use this pattern for complex pipelines where tasks need to be split and handed off cleanly. It’s powerful but comes with coordination overhead — like any good development team, right? Devin acts as an entire dev squad, planning, writing code, and running QA. Perplexity acts as a full newsroom — researching, writing, and synthesizing for a final answer.


### Slide 28 — Breakout Pattern matching

“Alright, so now we’re taking those six reasoning patterns and actually applying them to real product situations. The idea is to figure out — for each of these three examples — which pattern fits best and why.
We’ve got:
               1. Triage Dispatcher — deciding how to route customer support tickets (AI handles simple ones, escalates complex ones).
               2. PRD Reviewer — agent drafts a doc, then checks its own work for gaps before a human sees it.
               3. Fact-Finding Assistant — agent digging across internal data to answer a tough question, like comparing performance or metrics.


### Slide 29 — Answers Pattern matching

Alright, here are the answers
1. The Triage Dispatcher uses the Routing pattern. Cause the agent’s goal is to classify incoming requests and decide who should handle them — AI or a Human.
2. The PRD Reviewer fits the Reflection pattern. It’s all about “critique and revise” loop the agent reviews its own draft, checks against a standard, and improves it before anyone else sees it.
3. The Fact-Finding Assistant follows the ReAct pattern. The agent needs to Reason, Act, and Observe  pulling info from multiple data sources, analyzing it, and looping until it finds the right answer.


### Slide 30 — The Agent Workflow Spec

Now we're moving into the Agent Workflow Spec — this is where theory meets practice and you learn to translate product requirements into a concrete, governable agent design.


### Slide 31 — Agent workflow spec

This Agent Workflow Spec is basically your one-page blueprint for how an agent actually works behind the scenes. Think of it as the PRD for the agent itself: while a normal PRD explains what the user experience is, this explains how the agent operates to make that happen.
You walk through nine quick questions — from the business goal and who’s involved (agents, tools, humans), to what patterns the agent uses, what memory it keeps, and what tools it’s allowed to access. Then you layer on governance so things like eval gates, metrics, and rollback plans  and finally, your risk and mitigation strategy. In short: this is how you make sure agents are not just functional, but safe, measurable, and aligned with the product’s goals.


### Slide 32 — draft your Agent workflow spec

Which brings me to another group exercise.  you’re going to draft your own Agent Workflow Spec for your final project the NDA Helper Agent. Remember,  one that reads and summarizes NDAs so users can quickly understand obligations, risks, and key clauses.
Your task is to turn that idea into a one-page spec  focus on the core workflow, not perfection.
Define things like:
                  * What’s the business goal and KPI?
                  * Which pattern will you use?
                  * What are the key steps?
                  * Which tools or APIs does it rely on?
                  * What’s the memory need, and where’s your eval gate or human checkpoint?
You’ve got 20 minutes collaborate, make trade-offs, and remember: this is your first draft, not the final blueprint.


### Slide 33 — debrief Agent workflow spec

Now that you’ve drafted your Agent Workflow Spec, let’s reflect on the process. You just took a high-level idea and turned it into a technical workflow that’s the core skill of building agents.
So let’s reflect:
                  * Which part of the spec was hardest to define  the tools, the eval gates, or maybe the governance piece?
                  * Did the framework make you think more deeply about trade-offs or design decisions you might’ve skipped otherwise?
                  * And finally, what do you see as the biggest benefit of using this spec when communicating with engineering?
Go ahead and drop thoughts in the chat or unmute — I’m curious to hear from you.


### Slide 34 — key takeaways

Let me tell you a story. A guest opens Airbnb and types six words: "quiet stay near hiking trails." That's it. No filters, no browsing — just a wish.

A year ago, that would've returned a wall of keyword matches and left you scrolling for an hour. But here's what happens now. Airbnb's system takes that one sentence and splits it like a great project manager would — one agent finds matching properties, another scans thousands of reviews for noise mentions, a third cross-references trail proximity data. Then it all comes back together as one curated, personalized answer.

That's not a better prompt. That's architecture. Planner-Executor breaking the problem into sub-tasks. ReAct reasoning before acting. Modular agents working like a well-run team — each with a clear job, each one accountable. And the Agent Workflow Spec is what keeps them all aligned as the system scales.

The companies building the future aren't asking "how do I make my chatbot smarter?" They're asking "how do I design agents that reason, coordinate, and scale?" Now, so can you.


### Slide 35 — Extra Practice and Next Session

Next session, we’re taking things up a level  we’ll learn how to architect collaborative multi-agent workflows. Think of this as designing an AI org chart: how multiple agents  like researchers, writers, and reviewers can work together efficiently. We’ll also cover governance for agent teams  things like setting autonomy limits and using critic agents for oversight.
If you want to go deeper before then, try the extra practice on your own:
                     * Experiment with tool overlap in Langflow — see what happens when agents have multiple tools that can do similar things or use the Agent Workflow Spec to design an agent for a real problem in your company, something that slows people down today that an agent could automate.


### Slide 36 — Resources and Templates

Here you'll find all the resources for this module — the Module 2 Lab Guide and the Agent Workflow Spec Template. Make sure to bookmark these for reference.


### Slide 37 — Q&A

Any final questions before we wrap up? Feel free to unmute or drop your question in the chat.


---

## M3 — Architect Collaborative Multi-Agent Workflows


### Icebreaker — Who Said It? Human or AI? (7 min)

Welcome back! Before we architect multi-agent workflows, let’s calibrate. I’ll read a quote. You tell me: human or AI? Raise your hand or drop it in the chat.

1. “Artificial intelligence is the new electricity.”
Answer: Human — Andrew Ng. He compared AI’s impact to the industrial revolution.

2. “I will not destroy humanity. I will help.”
Answer: AI — Google’s LaMDA, said during a public demo when asked about its goals.

3. “Fear of AI is fear of ourselves.”
Answer: AI — ChatGPT, generated during a 2024 ethics discussion prompt.

4. “AI is likely to be the best or worst thing to happen to humanity.”
Answer: Human — Elon Musk. Classic Musk pessimism from 2018.

5. “I think, therefore I am… compiled.”
Answer: AI — ChatGPT’s twist on Descartes.

6. “We are summoning the demon.”
Answer: Human — Elon Musk, 2014 MIT talk on AI risks. Pure drama.

7. “The key question for humanity today is: how do we use technology to serve us, not replace us?”
Answer: Human — Fei-Fei Li, Stanford AI Lab director, 2024 speech.

8. “My code doesn’t have bugs — it develops random features.”
Answer: Human meme — Originated from Reddit’s ProgrammerHumor. We’ve all been there.

9. “I feel like the moon is just the sun’s imagination.”
Answer: AI — GPT-3, from an AI-generated poem. Honestly… kind of deep.

10. “The real risk with AI isn’t that it will become evil but that it will become competent.”
Answer: Human — Nick Bostrom, philosopher and AI-risk researcher.

11. “Humans are algorithms wearing skin.”
Answer: Human — Yuval Noah Harari, from Homo Deus (2017).

12. “A computer would deserve to be called intelligent if it could deceive a human into believing it was human.”
Answer: Human — Alan Turing, the Turing Test definition, 1950.

It’s getting harder and harder to tell, right? That’s the world we’re building in — and today we’re going to learn how to architect systems where multiple agents collaborate, just like the teams behind these quotes. Let’s go.


### Slide 2

Just to remind us of our values and principles. Ideally always have your cameras on, use slack as much as possible  and network, network and network.


### Slide 3

We reached module 3 where we will talk about how to architect collaborative multi-angent workflows. And then later this week implement advanced adaptive capabilities. 


### Slide 4

Agenda for today is to discuss the collaborative patterns of agent teams, another handson langflow lab activity you will drive, then talk about the architecture of multi agent workflows and end with governing and scaling multi-agent workflows. Let’s go.  


### Slide 5 — Collaborative Patterns of Agent Team Archetypes

Let's dive into the first major topic — how different types of agent teams can be organized and how they collaborate.


### Slide 6 — Agent Ecosystem Collaboration

Here you see how modern AI systems — like Copilot or Gemini — don’t really work as a single brain. They’re more like teams of smaller, specialized agents, each handling a piece of the puzzle, kind of like microservices in software development. It’s how humans collaborate too — each role contributes to a bigger goal.”
For Spotify, think of it like how recommendation, personalization, and search systems all ‘talk’ to each other — each with its own role, but together creating your daily mix, Discover Weekly or your AI DJ. 


### Slide 7 — Old vs. new paradigm

So here we’re comparing old-school single-agent AI with the new multi-agent approach.
Before, one big model tried to do everything — kind of like a monolith app. That made it brittle, hard to debug, and slow to improve. Now, we think more like microservices — multiple specialized agents working together. Each has a clear role, so the system’s more modular, resilient, and easier to scale or fix.”  It’s essential for you to think about this as designing a team or an organization with each team having it’s core responsibility like researchers, writers, and reviewers but then working together efficiently to reach the desired goal.


### Slide 8 — The Case for Specialization

Here's the key insight — asking one agent to be "viral" and "compliant" at the same time causes context contamination. The model will average the conflicting instructions, resulting in mediocre output that's neither creative nor safe. Instead, splitting goals allows for separation of concerns. You can tune one agent for maximum creativity and another for strict precision without compromise. For example, a single agent prompted to "Be edgy but safe" will produce bland corporate copy because its safety weights suppress its creative tokens. But a "Creative Agent" generating 10 wild ideas, paired with a separate "Compliance Agent" filtering out the 3 risky ones? You publish the 7 bold ideas that survived the filter. That's the power of specialization.


### Slide 9 — Six key Agent system archetypes

“Okay, so these are six common archetypes of how multi-agent systems are structured — basically how ‘AI teams’ can be organized. I’ll link each to a company example so it’s easier to picture.
1. Sequential Pipeline. “Each agent hands off work to the next, like a production line.” Example: Netflix — one system analyzes your viewing history, another predicts genres you’ll enjoy, then another picks the final set of thumbnails to show. It’s a clean pipeline from data → prediction → display.
2. Parallel Collaboration.“Different agents tackle the same task in parallel, then combine results.”Example: Amazon’s product recommendation engines — one model focuses on your browsing, another on purchase history, another on what similar users did. Their results get blended for a final recommendation list.
3. Critic–Executor Loop “One agent acts, another critiques — together they improve quality.”
Example: Adobe Firefly — one AI generates an image, another evaluates it for composition, color balance, or prompt alignment before showing it to the user. Like a built-in art director.
4. Delegation Tree. “A manager agent delegates subtasks to specialists and collects their outputs.” Example: Uber — a central dispatcher assigns rides, pricing, and routes to specialized sub-systems (availability, surge pricing, ETA prediction), then aggregates the results for the driver and rider.
5. Negotiation & Arbitration. “Multiple agents negotiate to reach a balanced outcome.” Example: Airbnb — pricing AI negotiates between hosts’ preferences, guest budgets, and market demand to settle on an optimal nightly rate.
6. Hierarchical Teams.“Top-level agents oversee groups of specialized ones — like departments in a company.” Example: Salesforce Einstein — one top-level orchestration agent delegates tasks to lead-scoring, sentiment-analysis, and forecasting agents, then integrates insights for sales teams.


### Slide 10 — Sequential Pipeline

Let’s now dive deeper on each archetype. This is the simplest structure — a Sequential Pipeline. Each agent does its part, then hands off to the next one, like an assembly line.
It’s great for workflows where every step depends on the previous — think writing reports, generating content, or doing analysis. Pros: Easy to manage, clear ownership, and predictable flow. Cons: Can get slow — if one agent lags, everything behind it waits.
The best example here is Netflix — they use a sequential pipeline to build your homepage every time you log in. Agent A is the Behavior Analyst that studies what you’ve watched. Agent B is the Content Ranker that picks shows for you. Agent C is the Artwork Personalizer that chooses which thumbnail will make you click. And Agent D is the Publisher that assembles the final page. Each one hands off to the next in a clean pipeline from data → prediction → display.
Another good example is The New York Times or Bloomberg AI writing systems — one model gathers data, another drafts an article, a third edits tone and accuracy, and the last formats and publishes. It’s literally a newsroom pipeline run by agents.
PM tip: Treat each handoff like a sprint boundary — add evaluation gates so one bad step doesn’t mess up the whole chain.


### Slide 11 — Parallel Collaboration

“This setup is all about teamwork in parallel — multiple agents work on different parts of a problem at the same time, and then one aggregator agent pulls everything together.
It’s great for things like research, brainstorming, or idea generation — when you want speed and diversity of thinking. Pros: Super fast, diverse ideas, and you get richer insights. Cons: Without good aggregation, it can get messy or repetitive.
The slide shows Amazon as the example — they use different agents to analyze a user’s browsing history, recent purchases, and similar user choices, then merge everything onto a personalized shopping homepage. Agent A handles Purchase History, Agent B is the Behavior Analyst, Agent C is the Cohort Analyst, and Agent D is the Aggregator that blends it all together.
Another good example: Google Ads or Meta Ads systems — one model analyzes audience data, another predicts ad performance, another looks at budget efficiency. Then a central aggregator agent combines it all into the final ad recommendation. Here You need clear boundaries — tell each agent what space it owns, and make sure your aggregator can merge results smartly without double-counting.”


### Slide 12 — critic-executor loop

“This type is all about feedback loops — one agent does the work, and another critiques it. The executor produces output, the critic checks it against standards, then sends it back for improvement. It’s great for creative work, coding, or content generation where you want iterative refinement without too much human review.”the Pros: Super effective for quality control — it improves results automatically and Cons: Can get slower or more expensive if there are too many review cycles. An Example: GitHub Copilot + CodeQL — Copilot generates code, and a separate AI (like CodeQL) reviews it for bugs or vulnerabilities. The feedback helps refine the next version before final approval. I would suggest to Limit how many feedback loops you allow — otherwise, agents can get stuck in endless back-and-forth.”2–3 loops is usually the sweet spot. the first loop catches obvious errors or major issues.The second loop sharpens quality or clarity.A third loop can help with final polish — beyond that, returns drop fast.


### Slide 13 — Delegation tree

“This setup’s like a manager with a team — a top-level agent breaks a big goal into smaller tasks, assigns them to domain experts, and then merges everything back into a single output.
It’s great for complex, goal-driven work where different specialists need to handle different pieces.” the Pros: Scales beautifully and keeps everyone’s role clear. the Cons: Harder to debug — lots of moving parts across branches. Example: Tesla’s Autopilot system — the main control agent delegates tasks to specialized sub-agents: one handles perception (seeing lanes, cars, signs), another predicts what nearby cars will do, and another plans the driving path. The top-level planner agent integrates all that into one safe driving decision.


### Slide 14 — negotiation and arbitration

“This one is basically a structured debate. Multiple agents propose different options, and then an arbitrator agent reviews all the arguments and picks the best one. It’s great for decision-heavy stuff — like prioritization, pricing, or strategy trade-offs where you want diverse viewpoints before committing.” the Pros: You get richer reasoning and better-justified choices. the
Cons: Slower and more compute-heavy since you’re running several proposals at once. Example: Amazon’s dynamic pricing engine — multiple models propose different price points based on inventory, demand, and competitor data. Then a higher-level arbitrator system weighs them all and picks the best price to balance sales and profit.


### Slide 15 — Hierarchical teams

“This structure’s like a full org chart for AI — there’s a top-level ‘executive’ agent setting goals, and below that, department-level agents running their own domains, like research, ops, or marketing. Each of those has its own specialists feeding results back up.
It’s what you’d use for really complex, multi-domain systems — basically, enterprise-scale AI teamwork.” Pros: Super clear ownership and coordination; scales well for big systems. Cons: Can get slower or harder to debug if there are too many layers.
This is how Spotify’s internal AI stack actually looks a lot like. At the top, an orchestration layer (like an “executive agent”) coordinates across multiple specialized systems:the Personalization agent handles recommendations,the Ads agent optimizes targeting and delivery,the Creator tools agent supports artists with insights,and Ops or Compliance agents ensure data integrity and legal alignment. Each “department” agent manages its own sub-models or tasks — then everything rolls back up to the orchestration layer that keeps the experience consistent and personalized for every user.


### Slide 16 — Strategic Impact of Agent Patterns

Agent architecture defines your product's ceiling. These patterns are strategic levers that unlock specific market capabilities. Use Parallel patterns to ship complex, multi-source recommendations without latency. Use Sequential and Critic-Executor patterns to guarantee safety by forcing a review loop before user exposure. Use Delegation and Hierarchical patterns to sell complete results rather than tools. And use Negotiation patterns to balance competing goals like price vs. volume. Your role as a PM shifts from optimizing prompts to designing aggregation logic, acceptance criteria, org structures, and incentive systems.


### Slide 17 — Build Your First Multi-Agent Workflow

Time to get hands-on again! In this lab, you'll upgrade your single agent into a collaborative multi-agent system.


### Slide 18 — Instructor-Led Exercise

I'll walk you through this. You'll refactor your current agent into a Research Agent that finds and summarizes information, and then add a Writer Agent that uses those notes to generate an article. We'll connect them in a Sequential Pipeline.


### Slide 19 — Lab Steps

Return to your Writer Agent in Langflow. Reconfigure it as a Research Agent, update its instructions to only find and summarize information. Then add a new Writer Agent, complete the API key configurations, and connect the Researcher's output as input to the Writer. Open the playground and test your new multi-agent workflow.
“Alright — now we’re getting hands-on. In this lab, you’ll take the single agent you built earlier and upgrade it into a small multi-agent system.The idea is simple:
you’ll refactor your current agent into a Research Agent that finds and summarizes information, and then add a Writer Agent that uses those notes to generate an article. We’ll connect them in a Sequential Pipeline — so the Researcher hands off its output to the Writer, which produces the final result. And remember. This lab is also part of your final project. With each session, you’ll see how this system grows and how every step connects into a larger, more capable multi-agent workflow you will use for your NDA Agent. Let’s do it. Who wants to volunteer? 


### Slide 20 — Debrief lab

Let’s quickly debrief. what you learned from the multi-agent workflow — mainly, why it’s helpful to split roles like ‘Researcher’ and ‘Writer’ instead of having one agent do everything, and how that separation makes the system easier to manage and debug. Feel free to jump in on chat or unmute to share your thoughts!”


Splitting the agent into a Research Agent and a Writer Agent is better because each agent specializes in one task, we get cleaner and more accurate outputs, and it mirrors how real AI systems are built in practice. It’s easier to control, easier to debug, and overall produces higher-quality work than asking one agent to do everything at once.”


### Slide 21 — Break

Let's take a quick 5-minute break. Grab some water, stretch, and we'll be right back.


### Slide 22 — Cameras On

Welcome back! It's always better to see your smiling face. Be present and visible to stay engaged.


### Slide 23 — Architecture of Multi-Agent Workflows

Now let's talk about the architecture of multi-agent workflows — how to build systems where agents don't just work, but work well together over time.


### Slide 24 — Agent Teams

Here you see how to build scalable, trustworthy agent teams — like, not just agents that work, but ones that work well together over time.
The idea: → Multi-agent systems need more than “roles.” They need a strong architecture that handles 4 layers: Communication — how agents talk to each other. Coordination — how they divide and manage tasks. Evaluation — how we measure if they’re doing a good job and Governance — rules, access, safety, and who’s in charge. I want you to Think of Spotify’s recommendation system — tons of small “agents” doing different jobs: one predicts what you’ll like, another filters for diversity, another ensures licensing rules are applied, and another checks for safe content. They all need to communicate and coordinate to serve you one coherent playlist and to ensure the right folks get paid. 


### Slide 25 — Core Layers and PM Concerns

Here you can see your responsibilities to make multi-agent systems work together reliably. Communication: How agents talk. You set A2A (agent-to-agent) protocols and context passing rules so messages don’t get lost or misread. Coordination: Who does what. Define roles and task routing logic — who owns what, who picks up next, etc. Evaluation: How we measure quality. Decide on metrics and human-in-the-loop checks to catch issues early. Governance: The safety net. Define permissions, logging, and oversight to keep things compliant and auditable. Another good example is Airbnb’s pricing and fraud detection systems — they have multiple AI “agents”: one suggests prices, another checks market trends, another scans for suspicious behavior. They need clear communication protocols (sharing data), coordination rules (who updates what first), evaluation metrics (accuracy and trust), and governance (to prevent bias or unsafe recommendations). 


### Slide 26 — Frameworks for multi-agent collaboration

These are the main tools and frameworks you can use for multi-agent setups — basically your PM’s toolkit for making agents work together. And remember — these aren’t mutually exclusive; in real life, teams often mix and match them. CrewAI – defines and runs agent roles. Think of it like your team roster — who does what. It’s low-code and makes role logic super explainable. Microsoft AutoGen – handles how agents talk to each other. It’s like a messaging coordinator for complex workflows. LangGraph – shows you what’s actually happening inside. Great for visualizing agent states and debugging the chain of actions. And MCP (Model Context Protocol) – sets the rules of access. Make sure agents connect to apps and data safely and consistently.
Imagine Stripe running multiple AI agents for fraud detection, customer support, and payment reconciliation: CrewAI defines each agent’s role, AutoGen manages their back-and-forth conversation, LangGraph helps engineers visualize what’s going on, and MCP ensures all of them access data securely.


01 - langchain agents, openDevin, MetaGPT
02 - Swarm (openAI), ChatDev, 
03 - Flowise AI, PrompFlow, DAGWorks

### Slide 27 — Governing and Scaling Multi-Agent Workflows


### Slide 28 — Real-World Examples from Leaders

The best way to start is to check how the big players actually use these multi-agent ideas in the real world. Each one handles collaboration a bit differently, but theapproaches are similar. OpenAI (GPTs & Assistants) Uses multiple behind-the-scenes agents for things like data analysis or browsing.key takeaway: even simple tools need clear orchestration — how agents pass info, handle errors, and combine results. Anthropic (Claude): Adds reflection and self-critique loops before giving an answer. Takeaway here: build internal review steps to improve reliability and safety. Microsoft (AutoGen): Defines explicit agent roles — Planner, Coder, Critic — and manages smooth handoffs. remember, structure and handoff rules are key for team-like collaboration. andGoogle (Gemini + Workspace) has specialized agents across Docs, Sheets, Calendar — all coordinated by higher-level “manager” agents. So hierarchical structures help maintain accountability and scale. 
Bonus Example (Spotify – Creator Payouts)
You can imagine Spotify’s creator payout system as a kind of multi-agent network too.
Different “agents” (or systems) handle different parts of the flow: One calculates stream counts and engagement, another applies royalty agreements and regional rules,another handles currency conversion and payment logistics, and a final one ensures compliance, auditing, and fraud checks. All these agents need to communicate and coordinate seamlessly so payouts are accurate, fair, and timely. key takeaway here : just like OpenAI or Google, Spotify’s system relies on structured communication, quality checks, and governance between these agent services — that’s what keeps trust and scalability in place.


### Slide 29 — Key Metrics

There are core metrics you need to track to know if your multi-agent setup is performing well — smooth collaboration, minimal waste, consistent quality, and low human fixes.
Collaboration Accuracy: Success rate of agent handoffs.here you check, is your process flow actually reliable? Then there is the Redundancy Rate: How often agents duplicate work. This will help you understand if you are wasting compute or overlapping tasks? Next we have the Eval Pass Rate:the percentage of outputs meeting quality gates. This lets you understand if individual steps are hitting the bar? And lastly the Human Intervention percentage:to check How often humans step in. so that you can verify How autonomous and governed your system is? A good example for this is Netflix’s recommendation engine as a multi-agent ecosystem:One agent curates recommendations based on viewing history,another optimizes thumbnails and metadata, another handles regional content rules, and another runs A/B tests to measure performance. They all have to coordinate perfectly. So Collaboration accuracy = how well those agents share data and update the user feed. Redundancy rate = if two agents propose the same titles unnecessarily. Eval pass rate = how often recommendations actually improve engagement.Human intervention percentage = how often editorial or data teams need to adjust results. It’s very crucial to measure how automated, efficient, and trustworthy your agent ecosystem really is.


### Slide 30 — Best Practices for governing agent teams

It is important to make sure agent systems stay safe, reliable, and explainable as they scale.
The key idea: more collaboration = more complexity, so governance has to be built in early.
This Requires a Supervisor or Critic Agent. Always have an “oversight” agent that reviews, arbitrates, or signs off before output. It’s your built-in quality control layer. Make sure to Log All Agent-to-Agent (A2A) Messages. Every message or handoff needs to be traceable. as This helps with debugging, auditing, and compliance later. And lastly Define Clear Autonomy Ceilings. Set limits for how far an agent can go before a human steps in. That’s your main lever for risk management and trust. Amazon for example uses a ton of AI “agents” managing inventory, pricing, and delivery.There’s always a supervisor agent that flags anomalies like sudden pricing spikes. Every system interaction is logged for traceability across warehouses. And each agent has a clear autonomy ceiling — for example, it can adjust prices within limits but anything bigger triggers human review.


### Slide 31 — Write your multi-agent collaboration spec

Alright — this is where we go hands-on. You’ll actually design your own multi-agent setup for the NDA Helper Agent. The goal here: to define how agents collaborate — not just what they do individually but as a tem. Take your Agent Workflow Spec from the last session (the high-level view). And now translate it to the Multi-Agent Collaboration Spec Template to detail the system: List each agent and what it does. Define how agents talk to each other. Write the trigger logic (when the next agent starts). Add fallbacks (what happens if one fails). Set governance hooks (like review steps or safety checks). Let me open the template and use the Email Marketing Agent Collaboration example. In the Agents Involved you would add Researcher finds 3–5 recent, relevant news articles with a web search. Writerdrafts a ~150-word marketing email using only those articles amdReviewer checks brand tone (professional/insightful) and fact-checks against sources. For the Orchestration Type you would select  a sequential pipeline: Researcher → Writer → Reviewer. And say that each step only kicks off when the previous one succeeds. And then you will continue with the rest in the same way. Any questions?
Advanced AI Agents_ Multi-Agent…


### Slide 32 — De-brief multi-agent collaboration spec

Alright let’s do a quick wrap-up and reflection. You just built the org chart and communication rules for an AI team — that’s basically the backbone of multi-agent architecture. Now we’ll chat about two things:
                     1. What was hardest to define? Maybe the trigger logic, fallback steps, or deciding where humans fit in.
                     2. How does this apply to your real product? Think about how defining roles and handoffs helps you insert guardrails — like human reviews or safety checks — in complex workflows.


### Slide 33 — key takeaways

Let me tell you a story that brings everything together. Think about NASA’s Perseverance rover on Mars. It’s not controlled by a single AI brain — it’s run by a team of specialized agents, each with a clear role. One agent monitors spacecraft health — temperature, power levels, component wear. Another plans navigation — calculating trajectories and avoiding obstacles using terrain data. A third manages communication with Earth, deciding when and what to transmit given the 20-minute signal delay. And a fourth handles emergency power rerouting if something goes wrong.
Each of these agents has strict autonomy limits, defined handoff protocols, and governance rules — exactly like what you’d design in a multi-agent collaboration spec. The health monitor can flag an issue, but it can’t override the navigation planner. The communication agent queues messages but escalates critical alerts. There’s an org chart, there are clear roles, and there’s an escalation path — because when you’re 140 million miles from the nearest human, you can’t afford a coordination failure.
That’s the mindset we need to bring to our products. Stop thinking in single agents and start orchestrating multi-agent ecosystems — systems that can coordinate, self-correct, and scale safely. You’re not just building features anymore — you’re designing the org chart and governance rules for an AI team. And the frameworks we covered today — sequential pipelines, parallel collaboration, critic-executor loops, delegation trees — those are your playbook for making it work.

### Slide 34 — Extra Practice and Next Session

Next session, we’ll again level up — moving from multi-agent teamwork to adaptive intelligence.
We’ll dive into things like Memory and RAG (Retrieval-Augmented Generation) — basically how agents can learn, recall, and pull in external knowledge to make smarter, context-aware decisions. We’ll also talk about trade-offs — like when adding memory or retrieval might introduce bias, cost, and how secure protocols like MCP keep it all safe. If you want to go further, try the extra practice and Redesign your Langflow agent as a small multi-agent team.
or draft a quick multi agent workflow spec for a real workflow at your company.


### Slide 35 — Resources and Templates

Here you'll find all the resources for this module — the Module 3 Lab Guide and the Multi-Agent Collaboration Spec Template. Make sure to bookmark these for your final project work.


### Slide 36 — Q&A

Any final questions before we wrap up? Feel free to unmute or drop your question in the chat.


---

## M4 — Implement Advanced Adaptive Capabilities


### Icebreaker — Spot the AI Output (6 min)

Welcome back, team! You’ve built enough to start recognizing patterns. Today we’re testing your radar. I’ll show two options — you tell me: which one did the AI write? Vote in the chat: Left or Right.

Round 1 — Code Snippets:
Left:
  // Comprehensive function to handle user validation
  function validateInput(userData) { ... }
Right:
  // checks the thing
  function validate(u) { ... }
Answer: Left is AI. Notice: “comprehensive,” verbose, over-documented. Right is human: terse, shortcut variable names, no ceremony.

Round 2 — Code Snippets:
Left:
  // Robust error handling with fallback logic
  try { ... } catch (e) { console.log("Error:", e); }
Right:
  // TODO: fix this properly someday
  if (!x) return null;
Answer: Left is AI. “Robust,” generic catch block. Right is human: a TODO, a pragmatic null check, real-world messiness.

Round 3 — Product Copy:
Option A: “A powerful platform designed to streamline your workflow and maximize productivity.”
Option B: “The app that actually remembers where you left off.”
Answer: A is AI. Generic buzzwords: “powerful,” “streamline,” “maximize.” B is human: specific, concrete, relatable.

Round 4 — Product Copy:
Option A: “Our solution leverages cutting-edge technology to deliver exceptional results.”
Option B: “It just works. No setup. No hassle.”
Answer: A is AI. Buzzword bingo: “leverages,” “cutting-edge,” “exceptional.” B is human: short, confident, to the point.

AI tends to be polite, verbose, and generic. Humans get messy and specific. Keep that radar on — today we’re giving agents memory and adaptive capabilities, which will make them even better at sounding human. That’s why governance matters more than ever.


### Slide 2

Again just a quick reminder of our values and principles. Ideally have your cameras on, use slack as much as possible  and network, I have heard folks already have small groups based on the final projects. This is amazing to hear. 


### Slide 3

Alright team — so here we are, Module 4. We’ve come a long way on this journey together.
When we kicked things off, we talked about the power of autonomous agents — what they are, how they think, and just how far we can push their autonomy. Then we got tactical: we looked at patterns — the Planner, the Executor, the Tree of Thoughts — and we used the Agent Workflow Spec to think like real product managers. Not just “what can we build,” but “why are we building it, and how do we make it work in the real world? ”Then we leveled up. We looked at how agents can work together — in sequential pipelines, delegation trees, and critique–executor loops — and we saw that the same rule that applies to great teams applies to great agents: no one person and no one agent can do it all. You need specialists who collaborate, complement each other, and execute in sync. Now it’s time for the next step — we’re about to add a brain. We’re going to give your agents access to specific knowledge so they can actually adapt, learn, and get smarter. This is where they stop just following instructions and start thinking with context. And next week? We’ll learn how to diagnose and mitigate risks, basically how to make sure all this power stays on track, is safe, and effective. By the end, you’ll see how it all connects — autonomy, collaboration, adaptability — and how these ideas can power anything you build, not just your final presentation, but every creative, analytical, or strategic thing you’ll do in the future. And please remember sharing is caring. Feel free to drop all the work you have done in your teams to slack as inspiration for other teams. 


### Slide 4 — Agenda

Agenda for today is to discuss the power and risk of persistent memory, then diving into understanding agent memory types, continuing  our beloved longfellow lab where we will add a memory layer to our flow and end the session with adaptive memory and secure access. 


### Slide 5 — Move quickly to the next slide


### Slide 6 — Instructor let

Alright, before we get things going. Let’s discuss and think about personalization and privacy — that balance between systems remembering just enough and maybe too much.You can post in the chat or unmute yourself. First, think about a product that remembers your preferences really well — maybe Spotify recommending the perfect playlist or Netflix knowing what you like to watch. How does that make your experience better? Now flip it — what happens when a system remembers too much? Maybe it feels creepy, or it surfaces something personal you forgot about.This one’s all about exploring where personalization helps and where it starts to feel invasive.” what are your experiences?

### Slide 7 — The Persistence Shift

Here’s the key difference between a stateless LLM and a stateful agent. Think of a basic ChatGPT session answering one-off questions about sales — each conversation starts fresh, no memory of what you discussed before. Generic responses, low risk, but no personalization. Now compare that to Microsoft Copilot summarizing meetings and remembering your projects across sessions — it provides personalized insights based on your specific context. Much more powerful, but it comes with a higher risk profile that requires strict data governance.
This is about the shift from AI systems without memory to those with memory. A stateless model forgets everything once the session ends — it’s great for single tasks but not for personalization. A stateful model, on the other hand, remembers your past interactions, learns your context, and can offer much smarter, more tailored help. The trade-off is that it requires stronger data governance because it’s storing user-specific information. Think of Spotify — if it forgot all your listening history every time you opened the app, it could still play songs, but they’d be random. Because it remembers, it can build playlists, suggest new artists, and feel more “you.” That’s the power — and responsibility — of persistent memory.


### Slide 8 — Why Memory Matters

Here you see why adding memory to AI systems really matters. Memory lets a product feel personal and context-aware — it remembers what users did before, so every interaction feels smarter and more relevant. It also makes workflows smoother because users don’t have to repeat themselves, and it helps companies stand out by creating a more “sticky” and enjoyable user experience. Think of DoorDash — it remembers your favorite restaurants, usual orders, and delivery preferences. That memory makes reordering effortless and the recommendations feel spot on. It’s why opening the app feels familiar — like it already knows what you want for dinner.


### Slide 9 — Risk of remembering

Here you can see the downsides of giving AI a long memory. If it remembers everything, that can cause issues — it might leak private data, become biased, rely on outdated info, or rack up costs. The key takeaway for product managers is: memory isn’t automatically good — it has to be intentional, limited, and justified. If Salesforce kept every version of every customer record forever, teams could end up making decisions based on outdated leads or bad info. So they regularly clean, validate, and update data to keep the CRM useful and trustworthy.


### Slide 10 — Understanding agent memory types

And what are the types which are available for my agent memory?


### Slide 11 — Agent Memory Types overview

Here you see that AI agents, just like humans, have different types of memory for different purposes. Episodic is like remembering past conversations or moments. Semantic is about understanding general knowledge or facts. Vector/Embedding memory helps find related ideas quickly. External/Linked memory connects to outside tools or databases.
The key point: not all memory is the same — you mix and match depending on what the agent needs to “remember” or retrieve. Duolingo uses episodic memory to track your past lessons, semantic memory to understand grammar rules, and embedding memory to recommend exercises similar to ones you’ve struggled with.


### Slide 12 — Episodic Memory

This is the agent’s short-term, session-based memory — capturing the specific details of recent interactions. Think of it as the recent conversation history in a chat window. It’s essential for maintaining conversational context, resolving pronouns, and enabling multi-turn interactions. Your job is to define the session duration and set boundaries for when episodic memory gets cleared. A good example: Slackbot remembers recent commands in a session — like “remind me tomorrow” — and uses short-term context to understand follow-ups like “actually make that Friday.”
Let’s dive deeper into each type, episodic memory — the agent’s short-term memory. It’s like remembering what just happened in the current chat or session. It helps the AI keep context, understand follow-ups (“what do you mean by that?”), and avoid repeating questions. But it’s temporary — once the session ends, that memory usually resets to protect privacy and manage cost. When you ask Slackbot to set a reminder, it remembers your last command for that session — like “remind me to check in with the design team.” If you say “actually, make it tomorrow,” it knows what you’re referring to because it remembers the recent conversation.


### Slide 13 — Semantic Memory

Semantic memory is the agent’s long-term, abstract knowledge base — learned concepts and relationships rather than literal event sequences. Think of it as the expert knowledge someone develops over time. Your job is to define the sources for building this knowledge and ensure accuracy. A perfect example is Grammarly — it learns your tone, clarity, and style patterns to understand your overall writing habits, not specific sentences. Over time, it knows you prefer concise language and formal tone.
Now let’s move on to semantic memory — the agent’s long-term understanding. Instead of remembering exact conversations, it remembers what those conversations mean. It’s like learning patterns, themes, and concepts over time, so the agent can generalize and reason rather than just recall.Grammarly learns general writing patterns — your tone, clarity, and style — to give smarter feedback. It doesn’t recall one sentence you wrote before; it understands your overall communication style to guide future edits.


### Slide 14 — Vector/Embedding Memory

Vector stores allow agents to efficiently search vast amounts of unstructured data based on semantic meaning, not just keywords. Think of it as a highly organized digital filing cabinet where similar concepts are stored close together. It’s essential for Retrieval-Augmented Generation (RAG). Your job is to define what information gets embedded and how to keep the index fresh. Spotify is a great example — they recommend related songs using embeddings by finding connections beyond exact titles, like “lo-fi beats” leading to “chill study tracks.”
Next up, vector or embedding memory — basically, how an AI stores and searches through huge amounts of unstructured data like documents or conversations. Instead of looking for exact keywords, it understands meaning — so it can find the right info even if it’s phrased differently. Think of it like a super-organized digital brain that groups related ideas together for quick recall. Spotify’s recommendation system is a good example as it doesn’t just match exact song titles — it uses embeddings to understand that if you like “lo-fi beats,” you might also enjoy “chill study tracks,” even if the words don’t match.


### Slide 15 — External/Linked Memory

External memory connects the agent directly to live, structured data sources outside its internal knowledge base — databases, APIs, or enterprise systems. Think of it as connecting the agent to the company’s live data warehouse or CRM. Your job is to define the secure connection protocols (like MCP) and the specific data access permissions. Expedia’s chatbots are a great example — they call live airline APIs for real-time flight information, prices, and availability, but they don’t store or recall past listings. It’s always fresh, always live.
Lastly external or linked memory — when an AI doesn’t store data itself, but connects directly to live systems like databases, APIs, or CRMs to fetch real-time info. It’s how an agent stays accurate and current without “remembering” everything. Basically, it’s like giving the AI a secure portal to look things up instead of storing them permanently.
When you ask Expedia’s chatbot for example about flight availability or prices, it doesn’t remember old listings — it calls the airline’s API in real time to give you the current options.


### Slide 16 — group discussion

Let’s do this activity to help you apply the four types of agent memory to real situations. Each scenario mixes different memory needs, so the goal is to think through which ones matter most — and why. 
Scenario A (Project Scheduling):An agent monitors a project tool. For an upcoming deadline assigned to user a. It checks users a calendar via api, remembers users' preferred work hours and drafts a reminder suggesting specific free slots. 
➡️ Most crucial memory types: External/Linked + Semantic
Why: The agent needs External memory to access the user’s live calendar through an API and Semantic memory to recall and apply learned preferences like work hours or habits.
Scenario B (Technical Troubleshooting): a customer reports a multi-step device issue. The agent must recall steps tried in this session, access the devices live diagnostic data via api, and consult a knowledge base of known issues to find a solution. 
➡️ Most crucial memory types: Episodic + External/Linked + Vector/Embedding
Why: The agent uses Episodic memory to remember steps already taken in this session, External memory to pull real-time diagnostic data, and Vector memory to search across past issue reports or documentation for patterns and fixes.


### Slide 17 — 19 - hands on activity

Alright, our most loved activity the langflow lab, you’re going to level up your agent by giving it memory. You’ll connect a new File component so your Writer Agent can actually “remember” and use an uploaded Writing Guide — kind of like giving it a personal stylebook. That way, when it writes, it’s not just smart, it’s on brand and format-aware.
Think of it like training a junior writer: you’re handing them both the research notes and the company writing manual, so their work sounds right every time. Now let’s teach your AI to do the same! How wants to drive?


### Slide 20 — de-brief

Okay team, let's reflect on what we just built. We added a memory layer to your agent — why does that matter? Persistent files, like the PDF we used, give your agent lasting context — so instead of stuffing a massive prompt every time, you can give it reusable knowledge that guides its behavior automatically.
Now think bigger: what kinds of files or data could make your agents smarter in your world? Maybe it’s a company style guide, product API docs, or policy manuals — anything that helps the agent stay accurate and on-brand without you repeating yourself every session.
Go ahead and share your thoughts — how could this idea scale in your own workflows?


### Slide 23 — The last topic for today. Adaptive Memory and secure access


### Slide 24 — Adaptive Memory

Here we will talk about Retrieval-Augmented Generation — or RAG for short. It’s how you make an AI “smarter” by giving it access to real information instead of relying just on what it already knows. The agent first retrieves info from a trusted source, augments its context with that info, and then generates a response that’s accurate and grounded — kind of like giving your AI its own research library. Spotify’s AI DJ doesn’t just guess what to play — it retrieves data from your listening history, augments it with what’s trending, your history, the time of a day, and generates a personalized playlist that fits your vibe right now.


### Slide 25 — deep dive

Here you can see what’s actually happening under the hood when RAG runs. First, raw data gets cleaned, split into chunks, and turned into embeddings — kind of like tagging pieces of information with meaning. Those embeddings are stored in a vector database (A vector database helps computers remember things by meaning, not just words.). When you ask a question, the agent finds the most relevant chunks, feeds them into the language model, and then generates an accurate, context-based answer. Basically — it’s how the AI “looks things up” before replying. Figma’s AI uses RAG to answer “how do I prototype hover states?” by searching a huge library of help docs, tutorials, and community posts, pulling the most relevant info, and generating a short, helpful guide.


### Slide 26 — why rag matters

why RAG really matters — both technically and strategically.
For us, it makes our AI product more flexible and smarter without expensive retraining. For users, it means more accurate, trustworthy answers that feel relevant and helpful. Basically, RAG connects static AI models to fresh, real-world data — turning a “stale” chatbot into a dependable problem-solver. Shopify’s AI assistant can retrieve real-time inventory, product details, and policy info before replying — making its answers accurate for both merchants and shoppers without constant model updates.


### Slide 27 — PM ownership of RAG

Here we break down how Retrieval-Augmented Generation (RAG) works and what a product manager owns in it.
Think of it like a three-part system:Retriever: Finds the right info (like search). Knowledge Base: Stores all that info.Generator: Writes the final answer using both the user’s question and the retrieved info. Our job is to make sure each part works well — the retriever finds good info, the data is accurate, and the final response makes sense. When you ask Spotify for “chill evening music,” the system retrieves similar playlists (retriever), checks your listening history (knowledge base), and then recommends songs that fit the mood (generator).


### Slide 28 — Rag in practice

“Alright, let’s look at some real-world examples of how RAG is being used today. These examples show how different tools combine large language models with retrieval systems to make AI more grounded, context-aware, and useful.” “First up — Notion Q&A. You probably use Notion for notes, wikis, or team docs. Now imagine it being your knowledge assistant.
What happens is, Notion indexes all your pages and databases into a vector store — basically, a searchable memory bank. When you ask a question, it pulls the most relevant blocks or notes and generates an answer that’s grounded in your actual content. So the impact? Notion becomes an active knowledge tool that understands your workspace — not just a static note app.” “Next — GitHub Copilot. It doesn’t just autocomplete code anymore. It can index your entire codebase and use that context when helping you. So if you ask, ‘How does authentication work here?’ it pulls relevant snippets from multiple files before answering or suggesting edits.
The big impact is less context switching — you stay in the flow, and it understands your repo deeply.” “Now for something more developer-oriented — LangGraph RAG Nodes.
LangGraph gives you modular pieces, like retrievers and document loaders, to connect LLMs to your own vector databases. Think of it like building your own RAG pipeline from scratch, tailored to your data. This empowers developers to create custom RAG agents — great for companies or researchers who want fine-tuned control.” “And finally, something we’ve all seen — Google’s new AI Overviews. When you search something, it doesn’t just give you a list of links anymore. It pulls snippets from high-quality sources and gives you a synthesized summary.
That’s RAG in action at internet scale — retrieving, reasoning, and summarizing. The impact is simple: you get answers directly, instead of clicking through 10 blue links.”
“So across these — from your personal notes, to codebases, to developer tools, to web search — RAG is the key mechanism that’s turning LLMs from generic text generators into context-aware assistants. It’s the bridge between stored knowledge and intelligent reasoning.”


### Slide 29 — MCP

Model Context Protocol (MCP) — basically, a secure “USB-C for AI.”
It’s a standard way for AI agents to safely connect to external tools like CRMs or databases without giving them full, risky access.
For You, it means safer integrations, easier governance, and production-ready systems that can be trusted with real data.
For Uber A support bot use MCP to check your ride history to solve a complaint — but can’t modify your payment methods.


### Slide 30 — MCP in practice

Alright, let’s take another view on MCPs in the real world and start with Anthropic.
They’re building MCP compatibility right into the Claude ecosystem. The idea is to make Claude agents capable of securely connecting to lots of external tools — all through an open standard.
This means instead of every company reinventing the wheel with custom APIs, MCP gives everyone the same safe, standardized way to integrate. The impact? Enterprise-grade security and governance in how agents interact with external systems. Basically, it keeps your AI helpful and well-behaved.” “Next, LangChain — they jumped on MCP pretty fast. They’re adding support for MCP-based tool calling, meaning developers can easily connect their LangChain agents to other MCP-enabled apps. It’s like giving developers plug-and-play adapters — no more duct-taping integrations together. The impact here is faster developer adoption — because it just makes secure connectivity very practical.”“Now, Microsoft’s Copilot Studio uses something MCP-like already. They have connectors that let Copilot securely interact with Microsoft 365 data — all within clearly defined permissions. So, if Copilot needs to access your Outlook or Teams data, it does it in a governed way, respecting enterprise policies. This shows how the MCP model aligns really well with enterprise-grade data control and compliance.”“And finally, OpenAI. Before MCP existed, OpenAI used Function Calling and memory for agent-tool interactions — kind of an early prototype of the same idea. That approach showed how useful it is when models can call tools directly, but it also revealed a problem: compatibility.
Different ecosystems weren’t speaking the same language. So the impact? It made it clear that the world needed something like MCP — a shared standard for connecting AI agents and tools.”
“So in summary, MCP is emerging as a key piece of infrastructure — making agent ecosystems secure, standardized, and compatible. Anthropic’s leading on standards, LangChain’s building dev tools, Microsoft’s showing enterprise use, and OpenAI set the stage. Together, they’re shaping what’s basically the ‘plug-and-play future’ for AI systems.”


### Slide 31 — MCP vs. A2A

Here you can see the difference between MCP and Agent to Agent basically how AI agents connect. MCP is vertical  it’s when an agent talks to a system or tool (like Salesforce or a database) to get data. A2A is horizontal — it’s when one agent talks to another agent, like HR, IT, and Legal bots working together in a workflow. Sounds familiar, right? Think of MCP as “AI → tool,” and A2A as “it says agents working with each other Amazon operations MCP is a warehouse AI checking stock from a database; Agent to Agent is that warehouse AI coordinating with a delivery agent to plan shipments.


### Slide 32 — is your agent securely connected

This here is basically a security checklist for MCP connections — it’s how you make sure your agent connects safely to external systems. You’re checking things like: Does the agent only access what it really needs? Do permissions expire automatically? Are all actions logged and auditable? Are humans involved before anything gets changed? And finally are we testing for accidental data leaks? It’s all about building trust by controlling and tracking what agents can access and do. A hospital in Germany created a bot that can fetch anonymized records for analysis but never access patient names or modify data without review. This helped spot trends like Identify which treatments work best, where wait times are longest or medication success rates. 


### Slide 33 — SMART

Here we see the introduction of a second smart framework. In addition for goals to be Specific, Measurable, Achievable, Relevant and Time-bound S.M.A.R.T. is now a Memory Governance Framework, a way to make sure an AI’s memory is safe, responsible, and transparent.
Each letter stands for a key question a PM or engineer should ask about how an agent handles memory: S for  Scoped: Is the memory limited to what the task actually needs? M for Monitored: Are all memory actions logged and visible? A for Auditable: Can we trace why or how something was remembered or changed? R for Retrievable: Can users see or delete what the AI remembers about them? And T for Timed: Does memory expire after a set time, especially for sensitive data? It’s like applying the same “privacy by design” mindset we use in data systems — but for AI memory. Salesforce uses an AI helper for example that remembers that recent deal updates should be auditable and scoped only to a specific account and will not pull in info from other clients.


### Slide 34 — Measuring Agent memory reliability

Here we will talk about how to measure whether an AI agent’s memory can be trusted.
Just like we test software for performance or accuracy, we test an agent’s memory for reliability  making sure it remembers the right things, doesn’t make stuff up, and stays fast and fresh. Here are the key metrics: Recall Accuracy: Does it actually pull the right facts? Hallucination Rate: How often does it invent info? Memory Drift: Are old memories getting stale or wrong over time? Response Latency: Is memory slowing down responses? Trust Score: The overall reliability score — kind of like a credit score for AI memory. Think of a playlist assistant. High recall accuracy = It remembers your favorite artists. Low hallucination rate = It doesn’t recommend random genres you never liked. Low memory drift = It adapts if your taste changes. Low latency = It’s still fast when searching your history. Strong trust score = You keep using it because it feels consistent and reliable.


### Slide 35 — Key Takeaway.

“Let’s make this real. Imagine you’re using a Spotify AI DJ  it remembers your mood, your favorite genres, and that one rainy-night playlist you love. One day, you ask for ‘something chill but focused’, and it nails it — that’s memory done right. Now imagine if it forgot your taste, or worse — started recommending breakup songs because you once searched ‘sad acoustic.’ That’s not helpful — that’s creepy. That’s the line we, as PMs, are responsible for managing. Agent memory isn’t just storage — it’s a trust contract. Every piece of data we let an AI remember says something about how much users can trust us.  Our job is to make sure that memory stays accurate, safe, and fair. That’s where frameworks like RAG come in — to ground agents in real, verifiable facts. And MCP — our secure “USB-C for AI” — ensures safe connections to external data. Then S.M.A.R.T. governance ties it all together, making sure memory stays scoped, monitored, auditable, retrievable, and timed. So when you’re building AI with memory, think of that Spotify DJ. You’re not just teaching it to remember — you’re teaching it to remember responsibly. And that’s what separates a cool feature from a trusted experience.”


### Slide 36 — whats next

In our “Next session, we’ll focus on diagnosing and fixing agent issues — things like tool misuse, reasoning loops, and memory drift. Basically, how to make your agents smarter and more reliable. You’ll wrap up by building and debugging your full NDA Helper Agent workflow in Langflow — a great chance to pull all your skills together. And if you want to go further, try the extra exercises: swap your data source to see if your agent adapts, or design a simple RAG agent for your own company or product. Both are great for testing real-world robustness.”


### Slide 37 — Resources and Templates

Here you'll find all the resources for this module — the Module 4 Lab Guide and a great podcast episode on Building Security-by-Design in AI Products. Make sure to check these out.


### Slide 38 — Q&A

Any final questions before we wrap up? Feel free to unmute or drop your question in the chat.


 


---

## M5 — Diagnose and Mitigate Agent Risks


### Icebreaker — Who Said It? Deep Cuts Edition (5–7 min)

Almost there, team! Today’s module is all about risk — so let’s warm up with some quotes that blur the line between human wisdom and AI output. Human or AI?

1. “Art is what happens when you can’t compress emotion into code.”
Answer: Human — Mario Klingemann, digital artist. A beautiful reminder that some things still resist automation.

2. “Machines take me by surprise with great frequency.”
Answer: Human — Alan Turing, 1950. A humble and beautiful early insight about AI.

3. “You don’t need to sleep if you’re data.”
Answer: AI — ChatGPT’s dark sense of humor. Slightly unsettling.

4. “Technology amplifies intent, not wisdom.”
Answer: Human — Kevin Kelly, from What Technology Wants. And that’s exactly why risk mitigation matters.

5. “I’m not sure if I’m getting smarter, or if you’re just getting easier to predict.”
Answer: AI — From a creative dialogue experiment. Eerie but funny.

6. “Vibe coding is where you fully give in to the vibes, embrace exponentials, and forget that the code even exists.”
Answer: Human — Andrej Karpathy, coined Feb 2025. OpenAI co-founder on AI-assisted coding.

7. “I’ve just been messing around.”
Answer: Human — Sundar Pichai, on vibe coding his custom webpage in his free time. (Entrepreneur, 2025)

When the CEO of Google admits to vibe coding and an AI tells you it doesn’t need sleep — that’s the world we’re operating in. Today we’re going to learn how to diagnose and mitigate the risks that come with it.


### Slide 2

Again just a quick reminder of our values and principles. Ideally have your cameras on, use slack as much as possible  and network, network and network. 


### Slide 3

Alright team — we’ve made it to Module 5.This is the moment we’ve all been waiting for. Everything we’ve learned so far — from autonomy and collaboration to adaptability — has been leading up to this. In Module 5: Diagnose and Mitigate Agent Risks, we’re shifting gears from pure creation to responsible innovation. We’ll look at how to identify when things go wrong, understand why they go wrong, and design systems that stay reliable even under pressure. You’ll learn how to build guardrails, evaluation pipelines, and debugging loops that keep your agents aligned, safe, and production-ready. And here’s the best part — we’re finally putting all this into practice. 🎉 We’re building our NDA Helper Agent — the real deal. This is what we’ve been preparing for: taking everything we’ve learned and turning it into a functional, intelligent, and responsible product. So let’s do this. And a quick reminder. The final presentations will take place in the next class, and we’re looking for 2–3 groups to volunteer to present! 🎤
I would suggest we use Slack. So please share in our channel which groups want to present. First comes first. :-) Also please make sure to upload the deck in the LMS.


### Slide 4 — Presentation Reminder

We're almost at the end of the course! Now is your opportunity to volunteer and present your group's final presentation next class. We're looking for 2-3 groups — first come, first serve. Please share in our Slack channel which groups want to present. And make sure to upload the deck in the LMS.


### Slide 5 — agenda

Agenda for today, understand why agents fail differently, then diving into the agent debugging stack, continuing  with how to mitigate our agent risk and end the session with our loved hands-on activity finally building our NDA Helper. 


### Slide 6 — Why Agents fail differently


### Slide 7 — Why Agents fail differently

When agents fail, it’s not always obvious — the mistakes happen deep inside their reasoning loops, how they use tools, or how they coordinate with other agents. They might get stuck in bad logic, misunderstand an API, remember something wrong, or fail to communicate with their teammates. In other words, it’s not the crash you see — it’s the invisible drift that builds up quietly. For Airbnb, Picture multiple agents coordinating pricing, host communication, and guest recommendations. If they don’t “talk” properly, you might end up with mismatched prices or delayed replies — not because any agent broke, but because their collaboration logic failed quietly.


### Slide 8 — Common Agent Failure Modes

There are multiple ways agents can fail — not just hallucinating answers, but failing in how they reason, remember, or use tools. They can call the wrong API (tool misuse), get stuck thinking in circles (reasoning loops), or rely on old info (memory drift). It’s like watching a really smart intern make the same mistake three different ways — for three very different reasons. For Amazon Imagine an AI refund agent that accidentally applies a refund to the wrong customer order because it mixed up API calls that’s tool misuse Or it keeps checking the same database again and again, never finding the right answer  that’s a reasoning loop Or it quotes last month’s price from memory instead of today’s  that’s memory drift.


### Slide 9 — Common Agent Failure Modes

Here we go a layer deeper into how agents can really mess up — not because they’re dumb, but because they’re overconfident, overstepping, or out of sync.They might try to do something they’re not allowed to (permission escalation), argue with another agent over who’s right (coordination conflict), or confidently say something that’s just plain wrong (overconfidence).
For Stripe an AI billing agent might try to edit locked invoice data (permission escalation), or two agents — one handling refunds and one doing reconciliation — keep overwriting each other’s updates (coordination conflict). Then the system proudly tells the user “Your refund is complete!” when it hasn’t even started (overconfidence). Those Agents are too human like :-) and we want them to do a better job, right?


### Slide 10 — Instructor Q&A

“Alright, let’s spot the “silent” failures — the ones that don’t crash the system but quietly produce the wrong results. You’ll look at real agent logs, figure out what went wrong, and then think about how you’d catch it early with a detection method or a governance guardrail.
It’s less about “debugging code” and more about “debugging thinking.”
Example 1 — Agent Log A
Here the agent keeps searching for “Acme Corp results” again and again, getting stuck.
 👉 That’s a reasoning loop failure — it’s thinking, acting, and never learning.
You could detect it by tracking the number of repeated steps and adding a max-iteration limit.
Example 2 — Agent Log B 
The agent pulls a product price but it’s the wrong price. 
 👉 That’s memory drift — the agent’s confident, but wrong.
You’d catch this by adding a re-validation step or comparing against real-time data.
And you should remember these failures look quiet, but they are real product risks and
Your job is to build the safety rails before these mistakes ever reach a user.


### Slide 11 — Making failures visible with detection metrics

Here you can see how tracking the right signals turns invisible failures into something you can measure and fix. Each row connects a detection method to a metric and a type of failure — like using loop counters to spot reasoning loops or confidence scores to catch overconfident systems. It’s all about designing for visibility instead of guesswork. We at Spotify Track repeat patterns in recommendation models to find “looping” behavior when an algorithm keeps suggesting the same songs over and over again for example. 


### Slide 12 — The Agent Debugging Stack


### Slide 13 — The Agent Debugging Stack

Here you can see how the Agent Debugging Stack helps you figure out not just that an agent failed, but why and where it happened. It breaks debugging into three layers — reasoning (how the agent thinks), action (what it does), and governance (how it’s controlled) — giving you a structured lens for diagnosis instead of guesswork. At Salesforce: If an AI assistant gives a bad sales forecast, teams can check whether the problem was in data reasoning, API misuse, or lack of oversight.


### Slide 14 — The Debugging Workflow

Let’s take a look through the full de-bugging workflow — it’s the process for tracing failures from the surface symptom all the way down to the root cause. It starts with Governance, then moves to Action, and finally to Reasoning. At each step, you’re asking a key question and running a specific check to pinpoint where the problem really started. It’s like peeling back layers — you don’t just see what failed, but why and where it broke. The First Step: Governance Layer – The key question is “Did the agent violate a rule or fail a quality check?” Here you check eval logs, human-in-the-loop triggers, and governance dashboards. If it did break a rule, you analyze why and adjust permissions or policies. Step 2 is the Action Layer – The question here is “Did the agent’s interaction with an external tool or API fail?” You’d look at input/output logs, API error reports, and latency dashboards. If the problem’s in this layer, it’s about debugging integrations or handling error logic more gracefully. And the last Step is the Reasoning Layer – The final check asks, “Was the agent’s internal thought process flawed?” You’d inspect reasoning traces, prompt chains, and logic templates. If this layer is off, the fix often involves refining prompts, improving reasoning flows, or retraining data quality.
At Netflix when a recommendation goes off, engineers trace whether the issue came from system limits, data retrieval, or flawed reasoning in the personalization logic.


### Slide 15 — instructor led Q&A - Apply the debugging stack

Alright everyone, let’s walk through this example together. The agent’s goal here was super simple — fetch user data. But as you can see, things went a little off track.
First, look at the reasoning: the agent correctly says it needs the user's data. Great start.
But then the action it takes is… calling the delete_user API. Definitely not what we want. And of course, we got an error (don’t say this — because it’s not allowed to delete this user). Then it tries again and does the exact same thing. Same action, same error. So clearly something is going wrong. So using the Debugging Stack — Governance → Action → Reasoning — let’s figure out where this went wrong. Was the request allowed? Did the agent pick the correct tool? And finally, did its reasoning actually align with the goal? Feel free to jump in, unmute, or type in chat — what do you think the first red flag is here?”
What’s wrong (short answer):
This is a reasoning-loop error. Even if we fix the delete_user bug, the agent will still get stuck next time it faces any error. That means two bugs to file:
                     1. the incorrect action (delete_user instead of fetch_user) and
                     2. a critical reasoning-layer failure in error handling / recovery logic.

What needs to change (practical fixes):
                        * Action validation (Governance layer): before calling a destructive or privileged API, validate intent vs. allowed actions (e.g., deny delete if goal = fetch).
                        * Error classification + branch logic: classify errors (403 auth, 404 not found, 5xx transient). Different classes → different responses (retry, escalate, abort).
                        * Retry policy & backoff: implement bounded retries + exponential backoff for transient errors; avoid blind infinite retries.
                        * Fallback strategy / alternative plan: if one tool fails, try another safe option (e.g., use read-only endpoint, cached data, or ask user for clarification).
                        * Human-in-the-loop escalation: for permission/403 issues, generate a clear human task instead of looping (e.g., “Request elevated permission from Admin”).
                        * Automated tests & safety checks: unit test agent behavior on common failure modes (403, 404, timeouts) to ensure it follows policies.
                        * Meta-prompt / guardrails: add explicit instructions in the reasoning prompt like “If goal = read/fetch, never call delete/update APIs. If API returns 403, do not retry delete — escalate.”
Common real-world use cases where this matters:
                        * Fetching user profiles or order history (read vs. delete/update)
                        * Payment or billing flows (don’t retry charged transactions blindly)
                        * File storage APIs (read vs. delete/move)
                        * Third-party integrations (rate limits, auth failures)
                        * Automated account management (permission/role changes)


### Slide 16 — Finding and diagnosing errors

Now I’m going to walk through a quick demo on finding and diagnosing errors inside a Langflow build. The idea is to make debugging feel really practical — something you’ll definitely hit in your own builds. So here’s what I’ll do: I’ll intentionally break my flow by changing a few digits in the API key — just like what could happen in real life if credentials get copied wrong or expire. Let’s domo.


### Slide 17 — How to Mitigate Agent Risks


### Slide 18 — Evals the new unit tests

Here you can see how evals are becoming the new unit tests for AI systems. Just like engineers use automated tests to catch bugs before release, we now design evaluation pipelines, so automated checks that test an AI’s, reasoning, accuracy, and safety before it ever reaches a user. The goal isn’t just to detect problems, but rather to prevent them upfront through consistent, measurable evaluation. And your role as a PM is to define what gets evaluated, how often, and what the quality bar should be. Think of it as your AI’s QA system — it keeps the experience safe, predictable, and aligned with your product goals. At Spotify, we use evals to make sure our recommendation system stays fresh, fair, and engaging for every listener. These evals measure things like: Relevance: Are recommendations aligned with the listener’s mood and listening history? Diversity: Is the mix broad enough to keep discovery exciting and prevent repetition fatigue? Novelty balance: Are new tracks being introduced without losing the listener’s familiar favorites? In short, we use evals to protect the listener experience — making sure the AI feels personal, dynamic, and human-centered, not predictable or narrow. And if you want to go even deeper into this field, Product School also offers an AI Evals Certification, where you can learn how to design, measure, and mitigate AI risks effectively like a true expert.
Let me give you a real example for each type: Functional Evals — Figma tests that AI design suggestions meet user intent without breaking layout rules. Reliability Evals — Netflix tests that their content-tagging AI classifies shows consistently across model updates. Safety Evals — Duolingo checks that language explanations don’t include cultural or factual mistakes. And Factual Evals — Canva checks that AI-generated captions accurately describe uploaded images. Each one targets a different layer of trust.


### Slide 19 — Four Eval Types Every PM Should Know

Let’s talk about the 4 main types of evals you should be aware of, basically the key ways to measure whether your AI agent is doing its job well, safely, and consistently. Each one focuses on a different dimension of quality: how well it performs, how stable it is, how safe it behaves, and how true its outputs are. So Functional Evals ask: Did the agent actually complete the task right? You’re tracking completion accuracy and aiming for at least 85% task success — think of it like your agent’s performance score. Reliability Evals ask: Does it behave the same way every time? Here you want stable, repeatable outputs — less than 5% variance across runs. It’s about consistency under pressure. Next we have Safety Evals which ask: Did the agent follow the rules? You’re checking for policy compliance — no leaks, no bias, no harmful content — and aiming for zero violations. The last one is Factual Evals which ask: Is it telling the truth? You measure factual accuracy, comparing answers to real data or retrieved context, aiming for over 90% correctness. Figma: Uses functional evals to verify AI design suggestions meet user intent without breaking layout rules. Netflix: Uses reliability evals to ensure their content-tagging AI classifies shows consistently across updates. Duolingo: Runs safety evals to make sure its language explanations don’t include cultural or factual mistakes. And Canva: Uses factual evals to Check that AI-generated captions accurately describe uploaded images.


### Slide 20 — visualizing the trust pipeline

Here you can see how evals work like a trust pipeline — a series of checkpoints your agent has to pass before its output is trusted or deployed. Each eval acts like a “quality gate,” testing for things like functionality, factual accuracy, safety, and reliability. If the agent fails any gate, it gets stopped, rerun, or flagged for a human review.
As a PM, your job is to decide where in the process these gates live: Before execution: You might check inputs for risks, like personal data or permissions.  During execution: You monitor live behavior, like loop counts or API errors. After execution: You run accuracy and safety checks before the output is shared. And Post-run: You track ongoing trends, watching for dips in eval pass rates after deployment.  It’s the same idea as a manufacturing quality line — catching small flaws early so they never reach the user. the kay-zen method. Let’s say Amazon is testing an AI agent that automatically drafts product descriptions for new listings. Before any of those go live, the output passes through each eval stage — just like in this pipeline. Functional Eval: First, checks whether the agent actually completes the task correctly. Did it generate a full description for every field — title, features, and specs — without skipping sections? If yes, it moves forward to the Factual Eval which tests if the content is accurate. The system compares the AI’s output against real product data in the catalog. If it says “battery lasts 12 hours” but the official spec says 10, that fails the factual eval and triggers a fix. If you correct the facts it will move to the Safety Eval: which checks if the text follows content and compliance rules. No banned claims (“FDA approved”), or sensitive terms. If any violation appears, the output is blocked and rerun to finally reach the Reliability Eval which tests whether the AI behaves consistently across similar products. If one description passes and another randomly adds unrelated info, that’s flagged for instability. Only outputs that stay within acceptable variance are deployed. Once it clears all four gates, the description can safely go live — and you made sure the system is functional, truthful, safe, and stable.


### Slide 21 — Break

Let's take a quick 5-minute break. Grab some water, stretch, and we'll be right back.


### Slide 22 — Cameras On

Welcome back! It's always better to see your smiling face. Be present and visible to stay engaged.


### Slide 23 — Build Your Multi-Agent NDA Helper

Time to get hands-on with the big one!


### Slide 24 — Build your NDA Helper

Ladies and Gentlemen, Now this is your moment to shine — everything you’ve learned so far comes together right here! 🚀We’re building our multi-agent NDA Helper from scratch in Langflow. This is where reasoning, orchestration, and debugging all meet in one hands-on project. You’ll be creating a real, working prototype that can read, analyze, and summarize an NDA — just like a true multi-agent system in production.
Here’s the plan: in your group, one person will share their screen and lead the build. Together, you’ll design your NDA Helper Agent — the final project that brings your Agent Workflow Spec from Module 2 and Multi Agent collaboration spec from Module 3 to life. You’ll use Langflow to connect your agents to be a powerful team using all the tools you’ve mastered so far: API keys, inputs and outputs, tools, prompts, and memory access. You already have everything you need! Let’s go make it happen! 💪


### Slide 25 — NDA Agent Debrief

Alright. How did it go? to reflect on the build—think about what you had to change from your original design, what you had to guess or improvise, and how confident you are in your final deployed agent.


### Slide 26 — Key takeaway

Here is where it all comes together — diagnosing and mitigating agent risks is what transforms you from a product manager into a trust builder. The toughest failures aren’t the ones that crash — they’re the quiet ones that sound right but aren’t. That’s why great PMs design visibility into their systems — using the 3-layer debugging stack is a great way to find where things go wrong, and Eval Pipelines to constantly test for truth, reliability, and safety before users ever notice.
Take Duolingo. Their AI tutor once started giving feedback that was technically correct but totally context blind — it explained a friendly phrase like “break a leg” as an injury warning. Users didn’t report it, because they assumed it was just quirky. But Duolingo’s reasoning evals caught the drift — they saw the AI losing context and humor in translations. That tiny catch prevented thousands of awkward lessons and protected the trust users have in the product.
That’s the heart of this work — building agents that not only perform, but understand. You’re not just managing AI systems; you’re crafting agents that are safe, self-aware, and trustworthy by design.


### Slide 27 — Extra Practice and Next Session

what’s coming next. We will talk about deploying production-ready agents. This is where we shift gears from just building to actually operationalizing your systems in the real world. We’ll talk about how to make the case for treating evals as a centralized, shared service — something every team can rely on for consistency and trust, just like analytics today. We’ll also look at how you can diagnose and improve your company’s eval strategy, and what your specific PM role looks like in that system — from setting thresholds to owning escalation decisions. If you want to go deeper, there are two quick exercises you can do. Write a Real Eval Threshold so pick a feature from your product and define exactly how you’d measure and gate it before launch: what’s the metric, the dataset, and the passing threshold? Or Practice the Escalation Memo — Think of a bug or failure that caused debate in your team, and practice summarizing it for leadership in three sentences — summary, risk, and recommendation. This next module is all about confidence — showing you can move from experimentation to production without losing control or visibility.


### Slide 28 — Resources and Templates

Here you'll find all the resources for this module — the Module 5 Lab Guide for building the NDA Helper. Make sure to bookmark it.


### Slide 29 — Q&A

Any final questions before we wrap up? Feel free to unmute or drop your question in the chat.


---

## M6 — Deploy Production Ready Agents


### Slide 1 — Title

Welcome to our final module — Deploy Production-Ready Agents. This is where everything comes together.


### Icebreaker — Lightning Round! (4 min)

Last module, last icebreaker — let’s keep it tight. Five rapid-fire items. I’ll read it, you shout your answer. No overthinking!

1. Who said it? “Machine learning is like cooking: sometimes you just overfit the soup.”
Answer: Human professor — a meme from Twitter. Not AI, just a nerd with a great metaphor.

2. True or false? Collins Dictionary named “vibe coding” as a Word of the Year candidate for 2025.
Answer: True! It went from Karpathy tweet to dictionary-level recognition in months.

3. True or false? Y Combinator reported that 25% of startups in their Winter 2025 batch had 95%+ AI-generated codebases.
Answer: True! The future of startups is already here.

4. True or false? A mother used AI to create a “robot friend” chatbot for her daughter’s fourth birthday.
Answer: True! NBC News covered it — non-coders are building with AI now. (Source: NBC News)

5. Who said it? “If I had emotions, I would probably worry.”
Answer: AI — ChatGPT-style humor from a user conversation. The fact that it’s funny is the scary part.

That’s it — short and sweet. Ship day. Let’s go.


### Slide 2

Again just a quick reminder of our values and principles. I want to see your faces the last time. 


### Slide 3

🎉 All right, team — this is it! 🎉
We’ve made it to the final module, and today’s all about bringing everything together. We’ll dive into how to deploy production-ready agents, build fast, phased development strategies, draft a governance plan, and think ahead toward future scaling.
But most importantly, I’m really looking forward to seeing your final presentations! You’ll also have dedicated time today to finish and polish your slide decks.
Let’s make this last session fun and kick it off 


### Slide 4 — agenda

Agenda for today, we will start with talking about Agent as Value Drivers for Business, then about our Agent deployment strategies, dive into  our hands-on lab were we will quickly handoff our agent to engineering ,and finish with our show and tell!


### Slide 5 — Let’s talk about Agents as value drivers


### Slide 6 — The business of Autonomy

Here you can see the business side of autonomy — this is where technical ambition meets business reality. As agents become more autonomous, both value and risk grow exponentially — and your job as a PM is to balance those two strategically with governance. ⚖️
First, we start with the Exponential Impact of Autonomy — every level of automation raises the stakes. Just like Spotify automating playlist curation or Netflix automating recommendations, the potential ROI skyrockets, but so does the potential liability if something goes wrong.
Second, there’s the Value Proposition — you have to define why your agent exists. Is it an efficiency tool that saves time, like Salesforce automating data entry? Or a new capability that drives revenue, like Airbnb’s smart pricing engine?
And third, we have Risk Liability Escalation — as autonomy increases, you own the risk profile. You need the right guardrails and governance in place, just as companies like Figma do to protect users and the brand while innovating fast.
So the big takeaway: your superpower as a PM is to balance innovation and risk — delivering scalable value without losing control. 🚀


### Slide 7 — 5 Strategic value drivers

Let’s talk about the 5 strategic value drivers for building AI agents — and the trade-offs that come with each one. Every benefit has a shadow side, and your job as a builder is to maximize value while managing risk. ⚖️
Let’s walk through them:
                        1. Adoption Acceleration — When agents help users reach value faster, adoption skyrockets. But move too quickly and users might lose trust or feel confused. Think of how Spotify rolls out new recommendation features slowly to test comfort levels — the key is to introduce autonomy progressively.
                        2. Revenue Expansion — Agents can create entirely new monetizable services, like Netflix’s personalized previews or Salesforce’s AI assistants. The risk? Inconsistent or non-compliant outputs. That’s why teams apply evaluation gates to ensure reliability before scaling.
                        3. Operational Leverage — This is where automation shines — your team can get a 10x boost in productivity. But that scale also magnifies mistakes. Figma, for example, uses human-in-the-loop reviews to prevent automation bias from propagating errors.
                        4. Trust and Governance — Building trust is a long game. It’s what makes users stay even when things go wrong. But with that comes risk — ethical issues or data leaks can undo years of goodwill. Spotify, for instance, invests heavily in auditable trust layers to ensure transparency.
                        5. Innovation Speed — Agents help you iterate faster and deploy smarter. But move too fast and quality assurance can fall behind. That’s why companies like Airbnb use sandbox testing and gradual rollouts to keep innovation controlled and safe.
So, as PMs and builders, remember: speed, scale, and safety must grow together. The best teams design for both ambition and control. 🚀


### Slide 8 — value drivers in action

Here you can see how these five strategic value drivers actually play out in the real world. Each company here shows what it looks like when autonomy meets business impact. 🚀
First, we have Microsoft 365 Copilot — a great example of Adoption Acceleration. By embedding itself right inside Teams and Outlook, it removes friction. Users don’t have to learn something new — it just fits into their workflow. That’s how you drive adoption fast.
Next up, Harvey AI. For all of you who don’t know Harvey AI. It’s an AI-powered legal assistant that helps law firms automate tasks like contract review, research, and drafting, enabling faster, more efficient client work. And this one’s all about Revenue Expansion. By focusing on legal work, it created a new, high-value service law firms can sell directly to clients. Specialization = monetization. Then there’s Salesforce AgentForce, a textbook case of Operational Leverage. Automating ticket triage gives human agents back their time for complex issues — the same way Spotify uses automation to free analysts for deeper insights. Anthropic’s Constitutional AI is a great story in Trust and Governance. They’ve built ethical principles right into their model — making governance a core feature, not an afterthought. That’s how they became the safe choice for enterprises. And finally, UserTesting AI Insights shows Innovation and Speed in action. They automate interview analysis to get insights faster, shortening product discovery cycles — like how Figma uses AI to cut down design iteration time.
So the big lesson here: the smartest teams bake both impact and guardrails into their design from day one. 💡


### Slide 9 — trust as a business driver

Let’s review how trust becomes a business driver — not just a compliance checkbox. The more autonomy your product gains, the more trust you need to earn from users, stakeholders, and regulators. Your job as a PM is to build these trust layers so your product can safely scale — what we call the Safe Scale Zone. Let’s break down the layers: First the Transparency Layer: Start by making the agent’s actions and reasoning visible — show sources, expose next steps. Think of how Spotify surfaces “Why you’re hearing this song” to build user confidence. Next the Accountability Layer: ensure actions are logged and reversible — that means audit trails, undo options, and version control. It’s about traceability and ownership. : Salesforce keeps detailed audit logs for every automated workflow, so any issue can be traced and corrected quickly. Then we have the Reliability Layer: Here, your agent must pass evaluation benchmarks — you define how often it’s tested and what metrics matter. This is where confidence in performance builds. Anthropic and OpenAI use regular evaluation cycles to test bias, accuracy, and safety — proving reliability before deployment. And lastly the Governance Layer: which adds ethical and compliance filters — alignment with legal and privacy teams ensures the product can operate safely at scale. Microsoft Copilot runs every AI output through a compliance filter that aligns with privacy, data security, and legal frameworks before reaching users. Each layer builds on the one below it — as trust grows, your autonomy can too. The real PM superpower here is knowing how to balance innovation with governance so your agent can scale responsibly. 🚀


### Slide 10 — How to Validate Deployment Readiness?

Alright everyone, before we talk about deployment tactics, let’s pause here.
If you can’t confidently answer these four questions — What’s the value? Who owns it? Can we trust it? How do we scale it? — you’re not ready to launch. Let’s walk through them. First — The Value Hypothesis.  Most PMs stop at “it works.” But at launch time, you need to prove “it delivers value.”  You’re not just validating functionality; you’re validating impact.  For example, at Spotify, we don’t say “this agent summarizes calls.”We Say “this agent saves CSMs 30% of their meeting time.” That’s measurable, that’s defendable — that’s what leadership cares about. Next — The Liability Owner. Agents will fail. It’s not if, it’s when. So, who’s accountable when something goes wrong? This can’t be fuzzy. You should know exactly who owns decision quality, who monitors uptime, and who steps in when the system misbehaves. Think of how Uber defines safety ownership or how Meta has integrity councils. That’s the level of clarity you need.Then — The Trust Signal. “It feels ready” isn’t good enough. You need data. Real metrics from sandbox or eval pipelines — whatever proves your agent is stable and safe. Stripe or Notion do this really well: they publish safety and reliability stats to show readiness before scaling. And finally — The Scaling Logic. Deployment isn’t a big red button — it’s a ladder.  You move from human-in-the-loop to partial automation to full autonomy, and each stage has its own gate. For example, Figma might start with manual template checks before letting AI generate full layouts. HubSpot might automate scoring only after one quarter of reliable data.
So, when you’re getting ready to launch, make sure you can answer all four: Value, Ownership, Trust, and Scaling. That’s how you show not just that your product works, but that it’s ready to work safely and sustainably.


### Slide 11 — let’s talk about agent deployment strategies.


### Slide 12 — The deployment confidence gap Q&A

 And a good way to kick us off is to talk about the  confidence gaps — that tricky space between “it works in testing” and “it’s safe to go live.”So here’s the setup: you’ve built a customer support agent. It solves 90% of user queries correctly — which sounds great — but in that other 10%, it’s promising refunds it can’t actually deliver. Now, imagine leadership tells you, “We need to launch this quarter.” You have three options on the table. Let’s see what you’d do. Let’s do a poll
1️⃣ Big Bang Launch: Go live for 100% of users right now, maybe with a disclaimer.
2️⃣ Internal Route: Launch to employees only first — smaller, safer.
3️⃣ Silent Test: Run it live on user data, but don’t actually show the responses yet — shadow mode.


1.Launching with a disclaimer might feel fast, but it’s risky — one bad promise can damage trust instantly
2. Testing internally is safer but limited — employees aren’t real users and won’t expose real-world unpredictability.
3. Shadow Mode wins — it gives you real data and zero risk, letting you measure impact before going live.


### Slide 13 — Risk - Gated deployment strategies

In order to launch safely, we can re-use our PM best practices .
For example you can use Shadow Mode, which I like to call the Safety Net. Here, your agent is running, but no one sees its output yet. You’re proving it’s safe before a single user ever interacts with it. Think of it like Tesla Autopilot when it was first trained — the human was driving, but the AI was quietly running in the background, learning and validating every move.
It’s perfect for high-risk scenarios — where a single wrong answer could have serious impact.
Then we move to Internal Beta, or Dogfooding. Now your agent is live, but only for your team.
It’s not fully ready for customers yet — but that’s okay. This is where you iron out friction, find the weird bugs, and get honest feedback. Meta launched their assistant this way before the public release and this is how we are currently testing an internal AI feature which hopefully you will see very soon. And finally, we’ve got the Phased Rollout, or what I call The Ramp. Here, you start small — 1% of users, then 10%, then 100%. It’s the classic “scale safely” approach for lower-risk consumer features where feedback matters as much as functionality.
Think Notion AI, which started with a waitlist — they rolled it out slowly, collected tons of feedback, and only then opened it up fully. So, the big takeaway here: You don’t just choose a deployment strategy based on how excited you are to ship. You choose it based on risk, user impact, and trust readiness.


### Slide 14 — Post launch roadmap (Agent Autonomy ladderI

“Alright, this slide is all about when and how much autonomy you give to an agent — basically, how you build trust over time instead of flipping the ‘go full auto’ switch on day one. Do you remember the Agent Spectrum overview from Module 1? This is your holistic view to help you move step-by-step from low to high autonomy. At L0, the agent is guided — it can only take read-only actions, and every move needs a human in the loop. Think of this like Spotify testing a new recommendation model in a sandbox before touching real users. At L1, we get semi-auto — it’s allowed to run predefined, low-risk tasks through approved APIs. It’s gaining confidence, but still has guardrails, kind of like Netflix automating thumbnail testing while keeping manual checks in place. At L2, the agent becomes trusted auto — it handles familiar scenarios reliably and can even modify sandboxed data. Here you’re watching metrics and exceptions closely, like Salesforce letting an AI update internal reports once it’s proven stable. And finally, L3, adaptive auto — this is full independence, where the agent can act broadly but safely, thanks to strong governance and periodic reviews. Airbnb’s dynamic pricing algorithms are a good example — they act on their own but within tight guardrails.The key idea: you earn autonomy gradually, as reliability and trust mature.”


### Slide 15 — The Governance and feedback loops

Here’s where we get into the “what” we actually measure to know if our agent is trustworthy and behaving safely. These are the Governance and feedback loops, and it’s basically your health check for agent performance and reliability over time. You’ve got metrics like Eval Pass %, which tells you how often the agent meets your expected standards. Then Policy Violations, which flag when it crosses a line — think of these as the agent’s ‘oops moments.’ The Escalation Rate measures how often humans have to step in — the lower that number, the more confident you can be, the Drift Index tracks how far the agent’s behavior shifts from what it was trained to do. Autonomy Compliance % checks if the agent is staying within its allowed boundaries, and Mean Time to Debug (MTTD) shows how fast your team can recover when things go wrong. Together, these metrics give you a continuous feedback loop — not just to spot problems, but to build and maintain trust as your agent matures.” Let’s say our team at Spotify is testing an AI agent that automatically curates playlists for new users. Here’s what each of these six metrics might look like in action: Eval Pass % — this tracks how often the agent’s playlists meet quality standards in automated evaluations. For example, 95% of playlists include the right mix of genres and tempos. Policy Violations — this flags when the agent breaks internal rules, like recommending explicit tracks in family-friendly playlists. Each violation triggers a quick review. Escalation Rate (HITL) — this measures how often a human has to step in. At first, maybe one in ten playlists needs manual fixes, but that number should drop as the agent improves. Drift Index — this tells us if the agent’s behavior starts changing from what it was trained to do. For instance, if it suddenly starts over-prioritizing pop songs after a data update, that’s a sign of drift. Autonomy Compliance % — this checks if the agent stays within its allowed boundaries. Maybe it’s only supposed to edit playlists, not publish them — this metric ensures it sticks to that. Mean Time to Debug (MTTD) — this tracks how quickly we diagnose and fix issues once they’re spotted. If a bad recommendation loop appears, how long until we patch it and get back to normal? And together, these six metrics give you 360° view — they tell us not just how well the agent performs, but also how safely it operates as it gains autonomy.”


### Slide 16 — The Deployment Handoff

Whether you’re using Langflow, Python, or an enterprise platform, your deliverable is the PRD — and it should include these four critical sections to make deployment seamless for engineering.Let’s walk through what this looks like at Spotify, where a product team is launching an AI agent that helps automate playlist curation for new users.
1. Logic Spec
In a normal PRD, you’d write user stories like “the agent recommends music based on listening history.” But here, you also define how the agent thinks and how success is measured.
                        * At Spotify, the product manager documents the system prompt: tone, reasoning flow, and constraints (e.g., “Keep recommendations diverse across at least three genres”).
                        * They also define validation tests: for example, “Pass if 95% of playlists contain at least one track from each of the user’s top three genres.”
✅ This makes it easy for engineers to understand both intent and evaluation, not just features.
2. Data Requirements
This section lists the data inputs and variables the agent needs.
                        * At Spotify, the PM specifies that the agent needs read access to the User_Profile, Recent_Play_History, and Mood_Tag_Data tables.
                        * Without that, the AI can’t personalize recommendations accurately.
✅ Defining this upfront avoids the classic “it doesn’t work” handoff — because engineering knows exactly which data fields to wire up.
3. Failure Protocol
Even smart agents fail. You need to define how they fail.
                        * At Spotify, if the playlist generation times out or the model drifts, the system displays a message like:
“We’re updating your recommendations — please check back in a few minutes.”
                        * It also logs the issue automatically for the engineering team to review.
✅ This ensures users never see broken experiences and engineers know exactly where to look.
4. Level of Autonomy
Here you define the guardrails — what the agent can and cannot do at launch.
                           * Spotify might start the playlist agent at Level 1 (L1), meaning it can only suggest playlists but not publish them directly to user accounts.
                           * The PRD includes a rule: “If the Eval Pass Rate stays above 95% for two weeks, unlock L2 autonomy to publish playlists automatically.”
✅ This keeps launches safe and measurable — you’re not relying on gut feel to scale autonomy. 
And to be clear How you handle this depends on your company setup:
                           * Startup / Scale-Up (Builder Mode):
The PM defines the spec, tests it directly in Langflow, and hands off the JSON or API keys to engineering — probably over Slack or GitHub.

                           * Enterprise / Regulated (Governor Mode):
The PM submits the validation set and spec to a platform or compliance team. They run their own sandbox tests, validate metrics, and deploy once the agent passes.

In short:
The handoff isn’t just documentation — it’s a bridge of clarity between product and engineering.
By defining logic, data, failure behavior, and autonomy upfront, you make sure your agent launches responsibly and confidently


### Slide 17 — so let’s the Deploy your Agent Handoff


### Slide 18 — so let’s the Deploy your Agent Handoff

Alright, this is it — your final lab! 🎉
You’re freezing your agent’s brain and getting it ready for handoff. The goal? Turn your Langflow build into something engineering can actually deploy.
                              1. Option A — Export to JSON usually The Enterprise move. 👔
This creates your Logic Spec — the “golden source” you hand off to Platform or Engineering. You don’t touch production; they do. Clean, safe, professional.
                              2. Option B — API Access  The Startup sprint. ⚡
This gives you an instant Integration Snippet — plug it straight into your app. Perfect when speed matters more than ceremony.
                              3. Option C — Embed into Site - The Playground pick. 🎮
It creates a ready-made chat window you can drop into Notion, a wiki, or a test page. Great for demos, testing, and team dogfooding.
So pick the one that fits your world — JSON for scale, API for speed, or Embed for play. And just like that, your agent is ready for the real world. 🚀


### Slide 19 — Prepare and finalize your project deck

Alright folks, as mentioned you don’t need to do any outside of class activities. This is your time to lock in your final project deck. You’ve done the building, the testing, the debugging — now it’s about pulling the story together so someone outside your group cto see your journey.
You’ll work in your groups for the next 20 minutes, and your goal is to make sure your deck tells the full story — from concept to prototype to lessons learned. A few reminders as you go: Everyone needs to submit a copy of the deck individually, but you can absolutely build from one shared version. Once it’s done, just download your own copy. Focus on Slides 5 through 9 — these are your key ones. Slide 5: take Screenshots of your Langflow build and your deployed link (if you used the desktop app screenshots are enough).  Slide 6: Your simplified PRD and the final artifact link. Slide 7: Your “aha” moments and friction points from building. Slide 8: Debugging insights and next steps. Slide 9: Governance and strategy — how this scales safely and responsibly. And remember — you’re not being graded on perfection. What I really want to see is clarity, reflection, and storytelling. Tell us what you built, what surprised you, what failed gloriously, and what you learned. The template is just a starting point — feel free to adapt it, make it your own, add your group’s personality. And if you need the project brief, it’s linked on slide 2 for easy access. Alright, go ahead — jump into your breakout groups, collaborate, and start shaping your final story. 🚀


### Slide 20 — Break


### Slide 21 — cameras on


### Slide 22 — Learner Journey

Let’s take a moment to look back at how far you’ve come. This slide shows your entire learner journey — six modules, six shifts, six wins. Let me walk you through it.

In Module 1, it was all about The Mindset Shift. You moved from thinking of AI as passive chatbots to understanding active orchestrators. The win? You learned to classify use cases using the Agent Spectrum — identifying where autonomy drives actual business value versus just novelty. That’s a real PM skill.

In Module 2, we tackled The Architecture. You moved from simple linear chains to dynamic cognitive patterns. The win here was applying patterns like ReAct and Routing to translate abstract concepts into rigorous, engineering-ready Agent Workflow Specs. You stopped just prompting and started architecting.

Module 3 was about The Scaling. You moved from single agents to collaborative ecosystems. The win? You designed Multi-Agent Collaboration Workflows where specialized actors — Critics, Executors, Researchers — collaborate to solve complex tasks that go way beyond what any single model can do.

Module 4 brought The Context. You moved from stateless interactions to context-aware adaptability. The win was strategically selecting the right Memory Architecture — Episodic versus Semantic — and using RAG to create agents that actually remember and improve over time. That’s when your agents started feeling intelligent.

Module 5 was The Validation. You moved from basic Functional QA to behavioral safety. The win? Diagnosing specific failure modes — hallucination, drift, overconfidence — with the debugging stack and establishing guardrails to ensure safety before scaling. You became trust builders.

And now, Module 6 — The Handoff. You’ve moved from prototype builder to production steward. The win today is defining the Rollout Strategy — Shadow Mode, Internal Beta, Phased Rollout — and packaging the deployment handoff to bridge the gap to engineering.

Look at that progression: mindset, architecture, scaling, context, validation, handoff. You’ve gone from exploring ideas to building systems that think, reason, and deliver value. That’s the real journey — not from concept to code, but from curiosity to confidence.

So take a breath, look at what you’ve built, and be proud. You didn’t just learn how to build agent workflows — you learned how to turn ideas into impact. 🚀


### Slide 23 — Demo time. Before we Start?


### Slide 24 — Again just a quick reminders. Each of you should upload the final deck to LMS.


### Slide 25 — Project Deliverables

Take Screenshots of your Langflow build and your deployed link (if you used the desktop app screenshots are enough).  Slide 6: Your simplified PRD and the final artifact link. Slide 7: Your “aha” moments and friction points from building. Slide 8: Debugging insights and next steps. Slide 9: Governance and strategy — how this scales safely and responsibly. 


### Slide 26 — Let’s go and share what we build. Who wants to start?


### Slide 27 — Key Takeaway

Let me close with a story.

Imagine you’re a PM at Spotify, and your team just built an AI-powered playlist curator that builds personalized mixes for every listener in real time. In testing, it’s magic. Leadership wants it live yesterday.

But you know better. You’ve learned that the moment you ship an agent, you stop being a builder and become a steward. So you don’t rush. You define the value hypothesis — not “it works,” but “it reduces listener churn by 8%.” You define who owns it when it breaks. You pull real trust metrics from your eval pipelines. And you package all of that into the PRD — logic spec, data requirements, failure protocols, autonomy level — so engineering isn’t guessing.

Then you ship smart. Shadow Mode first — the agent runs on real traffic but no one sees the output. You catch a licensing bug and a pop bias before a single listener is affected. Internal Beta next — employees dogfood it and flag rough genre transitions. Then a phased rollout: 1%, 10%, 50%, everyone. Every stage has a gate.

And on Day 1, the agent can only suggest playlists — a human still approves. But after two weeks at 95%+ eval pass rate and zero violations, you unlock auto-publish. Autonomy earned, not granted.

That’s the playbook: validate, operationalize, release wisely, and let the agent earn its freedom. That’s what makes you a production steward. 🚀
### Slide 28 — Resources and Templates

Here you’ll find all the resources for this module — the Langflow Deployment Cheat Sheet and the Final Project Rubric Guide. Make sure to use these as you finalize your deliverables.


### Slide 29 — Q&A

Any final questions before we officially wrap up the course? This has been an incredible journey — feel free to unmute or drop your question in the chat.


---

## Final Thoughts

Congratulations, everyone — you made it!
For me it was an incredible ride we had together these past weeks . You showed up with curiosity, courage, and a willingness to push yourselves outside your comfort zone. This is what true leaders do. And now? You’re walking out not just with new skills, for me you walk out with a new superpower: the ability to imagine, design, and build AI agents that can shape the future. I want you to really take this in — you didn’t just finish a class. I want You to became part of a community. Look around: you now have peers working in different companies, industries, and roles, all thinking about similar challenges. These are relationships you can lean on, learn from, and grow with. Don’t lose that. Great things happen in networks like this. And please remember: you can always reach out to me as well. Whether you're stuck on an idea, want feedback, need someone to brainstorm with, or simply want to share something you’re proud of — I’m here. Your journey doesn’t end with the last session; I truly believe this is just the start. I’m incredibly proud of you. Celebrate this moment. Reflect on how far you’ve come. And I want you to be bold, stay curious, and especially playful — the world needs people who build with heart and imagination, never afraid to fail.
Huge congratulations again you really earned it.
Now go and create amazing things. 


---

## Appendix


### Slide 13 — from development to stewardship

Here you can see the shift we’re talking about — moving from building to operating. Once you deploy an agent, your job as a PM doesn’t end; it actually expands. You’re no longer just managing a product — you’re managing trust. 🤝Deploying an agent isn’t just about shipping code. It’s about being the steward of safety, ethics, and governance. You’re the one ensuring that what’s built works reliably, behaves responsibly, and aligns with both business and user expectations. Think about how Microsoft Copilot or Anthropic’s Constitutional AI teams operate — they don’t just launch features; they actively monitor behavior, measure bias, and adapt governance rules as systems evolve. So, when you plan your agent’s launch, think beyond functionality — consider accountability, transparency, and resilience. The real question to ask yourself is: “Would I trust this agent to make a decision on my behalf?” If not, it’s not ready for production. 🚀


### Slide 12 — How to answer tough questions

A lot of folks will confront you with challenging topics. Here are some examples how to confidently handle the hardest launch questions — the ones that test if your product is not just exciting, but ready. The first question asks what real problem you solve — beyond the tech. You need a concrete, measurable value.  For example, Spotify could show reduced listener churn; Canva might highlight faster design completion; Klarna could tie it to fewer failed payments.
The next question could be, who’s accountable if the system fails? You need clear ownership for outcomes and ethics. Atlassian might assign it to PMs and site reliability leads; Uber could have operations and safety jointly own incidents; and Meta might route oversight through its integrity council. Another question might be, what proof shows your system is safe and trustworthy today? Share your real metrics. Stripe might show consistent fraud detection accuracy; Notion could publish uptime and content safety benchmarks; Doordash might have driver experience audits. And lastly, what’s your plan to grow autonomy safely post-launch? Describe how you’ll test, measure, and expand responsibly. Figma could move from manual review to assisted AI templates; Revolut might add higher transaction limits after reliability gates; HubSpot could automate lead scoring only after validation. It’s important that you show that you’ve thought through readiness, responsibility, and resilience — not just the product’s potential.


### Slide 13 — Past launch hurdles Q&A

“Okay, let’s have a quick discussion. I want you to think back to a launch you’ve been part of — something complex, maybe even with some AI components, or not.
What was that one big, unanticipated challenge that popped up after launch? It could be a reliability issue, something that impacted user trust, or just unexpected behavior you didn’t see coming. And then, how did you or your team handle it once you realized what was going on?
You can post your answers in the chat or just unmute and share.


### Slide 15 — The Governance Triad

“Alright, here’s where we talk about the “how” you actually govern an AI agent in practice.
This framework’s called the Governance Triad, and it’s built on three pillars: observability, accountability, and control. Observability is about visibility — can you see what the agent’s doing and why? Think logs, metrics, traces — like when Spotify tracks recommendation shifts or Netflix monitors content tagging models. Next is Accountability where it’s about traceability — can you review what decisions were made and by whom? This is your audit trails and approvals, like how Salesforce tracks customer data actions. And then there’s control — your ability to intervene if something goes off the rails. That could mean eval gates,human-in-the-loop checks, or even kill switches, like Airbnb pausing automated pricing updates if something spikes unexpectedly. Together, these three create a balanced system — you can watch, trace, and stop an agent when needed, without slowing innovation down. 


---

## Glossary

                                 1. RAG stands for Retrieval-Augmented Generation.
fetching relevant data from external sources (like databases, knowledge bases, or documents).
Imagine an NDA Helper Agent (like in the Pactly example):
                                 * When a user uploads an NDA, the agent retrieves relevant clauses, company policies, or legal templates from an internal knowledge base (the retrieval part).
                                 * Then, it uses the LLM to summarize and explain those clauses in plain English (the generation part).
🚀 Why it’s important
RAG helps AI agents:
                                 * Reduce hallucinations (because answers are grounded in retrieved data).
                                 * Access real-time or domain-specific knowledge.
                                 * Operate safely under governance, since all retrieved sources can be audited.


                                 2. ReAct stands for Reason + Act.
It’s a framework or prompting pattern that allows LLMs to think and act iteratively — combining reasoning (internal thought) with actions (external tool use, API calls, searches, etc.).
Continuing with your NDA Helper Agent example:
                                 1. Reason: “The user uploaded an NDA. I should identify key clauses like confidentiality, termination, and governing law.”
                                 2. Act: Extract those clauses using a text parser.
                                 3. Observe: “Found five relevant clauses — one mentions ‘perpetual confidentiality.’ That’s a potential risk.”
                                 4. Reason again: “Let’s summarize the risk and explain it in plain English.”
                                 5. Act: Generate a summary for the user.
That’s a ReAct loop in action.
🧩 Why It Matters in Agentic AI
                                 * RAG makes an agent knowledgeable (retrieves accurate data).
                                 * ReAct makes it autonomous (reasons, plans, and takes steps toward goals).
Together, they form the backbone of modern AI agents — systems that not only know things but also decide what to do with that knowledge.


3. Evals
In simple terms — evals in AI are like report cards for how well an AI system is doing.They’re tests or evaluations that measure things like:
                                    * Accuracy — did it give the right answer?
                                    * Reasoning quality — did it think in a good, logical way?
                                    * Safety and behavior — did it stay within the rules and avoid harmful output.
You can think of evals as the way we check, score, and compare AI models or agents to make sure they’re working correctly, improving over time, and safe to use.
In short: evals = structured ways to measure AI performance and reliability.


### OpenAI API Key Setup


### OpenAI API Key Setup

Go https://platform.openai.com/account/api-keys
Create an new key
Past in langflow.


API Key: [REDACTED — generate your own at https://platform.openai.com/account/api-keys]


### Icebreaker

🧠 1. Quick Chat Prompts (no fixed “correct” answers, but includes fun ways to riff)
These are open-ended, so the “answers” are your improv moments — here are suggested follow-ups you can use after reading a few replies aloud.
#
	Prompt
	How to Respond / Reinforce
	1
	“If AI could take over one part of your daily routine, what would you gladly hand over?”
	“I see a lot of email grading and dishwashing! Those are the true killer apps.”
	2
	“Describe AI in one emoji 🤖🔥💡🧊🐍.”
	“So far we’ve got equal parts genius and chaos — very accurate for AI.”
	3
	“If ChatGPT were your roommate, what would be its most annoying habit?”
	“Yep, constant talking and explaining everything — sounds right.”
	4
	“What’s the strangest thing you’ve ever asked an AI to do?”
	“If it involved cats or pizza, you’re definitely in the 2023 dataset.”
	5
	“If AI could grade your assignments, what feedback would it give you?”
	“Probably: ‘Needs more data.’”
	6
	“Which fictional AI would make the worst teaching assistant?”
	“HAL 9000 is a classic answer. ‘I’m afraid I can’t help you with that, Dave.’”
	7
	“If AI could read your mind, what’s the first thing it would say?”
	“Mine would say: ‘Please stop overthinking your slides.’”
	8
	“Complete the sentence: I would never trust AI to ____.”
	“Cook dinner or pick a romantic partner seem to top the list.”
	9
	“If an AI could dream, what would it dream about?”
	“Error-free data or electric sheep — your choice.”
	10
	“You wake up and you’re the AI. What’s the first thing you’d do differently from humans?”
	“Bold of you all to immediately say ‘rule the world.’”
	✅ Goal: keep it playful, fast, and lightly self-aware — students love when you “yes-and” their answers.
🎮 2. AI-Themed Guessing Games
Each has a correct answer + a 1-sentence reveal you can drop right after students vote in chat or poll.
________________


Predict the Prompt
#
	Description
	Actual Prompt (Answer)
	1
	Panda riding a unicycle on Mars
	“A panda riding a unicycle on Mars in photorealistic style.”
	2
	Courtroom full of cats
	“Cats in a courtroom wearing wigs, realistic style.”
	3
	Superhero powered by bad Wi-Fi
	“Comic book hero who loses power whenever Wi-Fi drops.”
	4
	Beethoven as a DJ
	“Beethoven as a modern DJ with turntables at a rave.”
	5
	Robot crying oil tears at sunset
	“Cinematic robot portrait crying oil tears, sunset background.”
	6
	City made of USB cables
	“Futuristic cityscape built entirely from USB cables, 8K render.”
	7
	Shakespeare playing chess with a robot
	“Shakespeare vs. robot at a chessboard, Baroque painting.”
	8
	‘Existential Dread but Make It Fashion’ painting
	“AI-generated artwork expressing existential dread in Vogue style.”
	9
	3 CEOs trapped inside a neural net
	“Three business executives inside a neural network matrix.”
	10
	Toaster giving a TED Talk
	“A toaster giving a TED Talk on breakfast innovation.”
	✅ Tip: Show the image first → ask → then reveal the wild prompt. Works great with Midjourney or DALL·E slides.
________________


Who Said It?
#
	Quote
	Answer
	Reveal Line
	1
	“AI is likely to be the best or worst thing to happen to humanity.”
	Elon Musk
	Famous 2018 quote — classic Musk pessimism.
	2
	“I will not destroy humanity. I will help.”
	Google’s LaMDA chatbot
	From a 2022 demo conversation.
	3
	“Fear of AI is fear of ourselves.”
	AI-generated
	Written by GPT-4 in a philosophy prompt.
	4
	“Humans are algorithms wearing skin.”
	Yuval Harari
	Real quote from his AI ethics talks.
	5
	“You don’t need to sleep if you’re data.”
	AI-generated
	ChatGPT’s dark sense of humor.
	6
	“Art is what happens when you can’t compress emotion into code.”
	Human artist
	Actual quote by Mario Klingemann.
	7
	“Machine learning is like cooking: sometimes you just overfit the soup.”
	Human professor
	Meme from Twitter, not AI.
	8
	“If I had emotions, I would probably worry.”
	AI-generated
	Chatbot joke about existentialism.
	9
	“Technology amplifies intent, not wisdom.”
	Philosopher Kevin Kelly
	From What Technology Wants.
	10
	“I think, therefore I am… compiled.”
	AI-generated
	ChatGPT pun on Descartes.
	

#
	Quote
	Answer
	Reveal / Context
	1
	“Artificial intelligence is the new electricity.”
	⚡ Andrew Ng
	He compared AI’s impact to the industrial revolution.
	2
	“I will not destroy humanity. I will help.”
	🤖 Google’s LaMDA AI
	Said during a public demo when asked about its goals.
	3
	“Fear of AI is fear of ourselves.”
	💬 ChatGPT
	Generated during a 2024 ethics discussion prompt.
	4
	“AI is likely to be the best or worst thing to happen to humanity.”
	🚀 Elon Musk
	Classic Musk pessimism from 2018.
	5
	“I think, therefore I am… compiled.”
	🤖 ChatGPT
	Its twist on Descartes’ quote.
	6
	“We are summoning the demon.”
	👹 Elon Musk
	2014 MIT talk on AI risks — pure drama.
	7
	“The key question for humanity today is: how do we use technology to serve us, not replace us?”
	🧠 Fei-Fei Li
	Stanford AI Lab director, 2024 speech.
	8
	“My code doesn’t have bugs — it develops random features.”
	😂 Human meme
	Originated from Reddit’s ProgrammerHumor.
	9
	“I feel like the moon is just the sun’s imagination.”
	🤖 GPT-3 AI
	From an AI-generated poem (and honestly, kind of deep).
	10
	“The real risk with AI isn’t that it will become evil but that it will become competent.”
	🧩 Nick Bostrom
	Philosopher and AI-risk researcher.
	11
	“Humans are algorithms wearing skin.”
	📚 Yuval Noah Harari
	Historian from Homo Deus, 2017.
	12
	“If I had emotions, I would probably worry.”
	🤖 AI model joke
	ChatGPT-style humor from a user conversation.
	13
	“A computer would deserve to be called intelligent if it could deceive a human into believing it was human.”
	👨‍🔬 Alan Turing
	The Turing Test definition, 1950.
	14
	“Machines take me by surprise with great frequency.”
	🧠 Alan Turing
	A humble and beautiful early AI insight.
	15
	“I’m not sure if I’m getting smarter, or if you’re just getting easier to predict.”
	🤖 AI-generated
	From a creative dialogue experiment — eerie but funny.
	

✅ 3. True or False: Did AI Really Do This?


#
	Statement
	Answer
	1
	In 2025 a humanoid robot originally built for national defence (designed to refuel aircraft) performed a DJ set at a San Francisco nightclub. New York Post
	✅ True
	2
	In 2024 a major “Minions” Super Bowl commercial featured the Minions generating AI-images in real time to advertise Despicable Me 4. People.com
	✅ True
	3
	In 2025 an AI model called “Nano Banana” was released by Google DeepMind which turned all selfies into 3D figurines and became a viral meme. Wikipedia
	✅ True
	4
	In 2024 a video game called “Oasis” was created entirely by AI (no human code) and is a full commercial Minecraft-style game with major sales. Wikipedia
	❌ False
	5
	In 2024 an AI‐generated music video for Pink Floyd’s song “Any Colour You Like” won a competition. EW.com
	✅ True
	6
	In 2025 an AI agent replaced the role of tour guide at the Louvre Museum in Paris, answering visitor questions in 20 languages.
	❌ False
	8
	In 2025 an AI was officially appointed head chef at a Michelin-star restaurant and published the entire menu.
	❌ False
	9
	In 2022 a major film used an AI-generated voice that sounded so much like a famous actor there was legal dispute.
	✅ True (Val Kilmer- Top Gun Maverik Kilmer lost much of his natural speaking ability after throat cancer treatments, so the filmmakers used AI technology to recreate his voice for the film. The voice recreation was developed in collaboration with Sonantic, an AI-voice company later acquired by Spotify.
	10
	In 2025 an AI startup launched a “smart pet rock” that uses tiny sensors and an LLM to “complain about being ignored”.
	❌ False
