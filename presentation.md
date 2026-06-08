---
marp: true
paginate: true
class: center
layout: true
html: true
---

# Agent habits with an engineer's mindset
Its the book atomic habits in a world where AI is always waiting for its next instruction. "Agents in practice" is going to be very specific and work through some jargon. Lock in.

## What you'll learn today
* "Do it for fun" as a life-long hack to love learning something new every year
* What to automate because sometimes 'glue code' can waste a lot of time
* Tricks for safety by splitting work into different agents to avoid massive issues
* My guess for the next level for AI "ways of working"... probably 'software factories'

Today's event sponsor is <a href="https://ai-coaching.academy/">ai-coaching.academy</a>
Speaker is Blake Burgess from <a href="https://www.bjb.nz">www.bjb.nz</a> and <a href="https://www.linkedin.com/in/bburg/">linkedin.com/in/bburg</a>
Slides on GitHub at <a href="https://github.com/blbu/agent-habits-june-2026">github.com/blbu/agent-habits-june-2026</a>

---

From <b>Local agents: Replacing vibes and magic with engineering and math</b>

> Super excited to talk about how an agent is just a language model with some tools wrapped in a loop. Let's make one. [...] Coming from 20 years of writing code "pre-LLM", I'll also loop in the serious topics of "outcomes vs fundamentals" and "engineering matters, coding doesn't".

Typical useful agents have three key ingredients. (In parentheses I'll hint at other kinds.)
1. Generate stuff - large language models (or plans, or state transitions)
2. Do stuff - tools (or functions, or API calls)
3. Repetition - loops (or general control flow)

Agents at their most reductive form are fancy versions of boring computer programs.
In my ways of working, I make and use programs all the time... and agents, it seems.

---

Let's say agents have behaviour (phenotype) and structure (genotype). To appreciate the amazing and frustrating behaviour of agents, let's learn a bit about their structure. 

<table>
<tr>
<td>

### Harness
How you interact with AI.
</td>
<td>
Websites like ChatGPT, Claude, Gemini<br>
Apps like Claude Desktop, Gemini<br>
CLIs like Claude Code, Codex, Gemini CLI
</td>
</tr>
<tr>
<td>

### Models
A thing which generates more text.
</td>
<td>
(I know this list is out of date, it's cute.)<br>
Closed e.g., GPT, Gemini, Sonnet, Opus<br>
Open cloud e.g., Qwen, Gemma<br>
Local models e.g., Qwen, Gemma<br>
</td>
</tr>
<tr>
<td>

### Inference engine
"Runs" models for harnesses to  "call" it
</td>
<td>
(Ignore for now.)<br>
E.g., ollama, llama.cpp, vLLM
</td>
</tr>
</table>
<br>

---

This suggests any combination of harness and model is an agent, including all the random one-off tasks I put together. So most of my agents have no name, no preferences, no identity. You should also aim to notice the patterns and habits, rather than anchoring yourself to particular implementation of this idea.

To get closer to useful agents for today's talk, let's add the following restriction:

## Agent
Acts without you in the loop.

(For some part of the loop.)

---

# Be awesome to have a quick recorded demo here
Of the basic ai agents I showed back in March.

To show how trivial it is.

---

# Demos

Models - cloud, local
Harness - cursor agent window, claude code, pi coding agent

Harness in depth: system prompt, tools, memory

My harnesses: voiceauto/agent, nemo/nemo_voice, le, generic_chatter, etc.

How to choose? Many factors. Topic for discussion.

---

# Recap so far

Learned:
* Model - makes more text
* Harness - give model a prompt, implement tool-calling, maintain a memory
* Agent - run in a loop

---

# Levels of AI usage

See gastown diagram:

---

# Agents - next level - changing the relationship

Per previous, moving from copilot to hands off agents to software factories.

Per <a href="https://prognz.wordpress.com/2026/01/22/engineering-matters-coding-doesnt/">Engineering matters, coding doesn't</a>, less time in one stage, more in the other seven stages of typical software development.

Now let's see where I use these things... and let your imagination keep this future of possibilities in mind.

---

# Habits

---

# Habits
* Gaps in existing ways of working - continuous improvement - **Kaizen**
* Brand new ideas - **Kaikaru**

Find something AI could do, wrap it up, and run it.

---

# ...Image of XKCD... "is it worth the time" slide

---

# Habit 1: boring / repeatable / friction work
* Daily standup - pull WIP, calendar, etc
* Basic code review - think of it as a 'lint check'
* Sense-checking completeness of PR description vs diff

---

# Habit 2: wrap the work in AI, then minimise the amount of AI
* "Generate a report..." + paste
* "Generate a python script which makes this report..." + integration
* Watch out for getting stuck on writing glue code
* Run manually for a while to make it better. ("Garbage in, garbage out.")

---

# Habit 3: Tools and permissions are the same. You should define what it can do.
* No tools vs read-only vs can do some stuff vs can do anything
* Wrap local AI agents in sandboxes: docker container + network restrictions

Again, we're here to replace magic with engineering.

---

# Worked examples
* Meeting transcript to actions - no demo today (???)
* Actions DURING a meeting transcript - no demo today (???)
* Work - product
* Personal - game 1
* Personal - game 2

---

# That's agent habits with an engineer's mindset
We saw and heard the following things:
* how the book atomic habits applies to today's world
* some jargon about agents
* how doing things for fun makes it easy to love learning
* automation - and how "glue" is sometimes useful, sometimes not
* some suggestions for safety
* some predictions about the next level of AI ways of working

Today's event sponsor is <a href="https://ai-coaching.academy/">ai-coaching.academy</a>
Speaker is Blake Burgess from <a href="https://www.bjb.nz">www.bjb.nz</a> and <a href="https://www.linkedin.com/in/bburg/">linkedin.com/in/bburg</a>
Slides on GitHub at <a href="https://github.com/blbu/agent-habits-june-2026">github.com/blbu/agent-habits-june-2026</a>

---

# Extra slides if needed

---

# Memory patterns

An aside on memory patterns. I use my own literal memory more than most - files on disk are okay too. Typical approach:
* Script to pull data - has integration, keys, etc
* Script to run LLM prompt - reads and passes file content to LLM (no tools)
* OR script to run LLM prompt - reads files (read only)
* OR script to run LLM prompt - reads files and writes its output somewhere (few tools)

---

# Judgement / 'taste'

An aside on judgement / 'taste'. (Funny: I've seen skills for taste.) But sure, judgement from experience is one of the defendable areas of work at the moment. 

Suggests we keep making "big" decisions, escalations, ownership, direction, etc. We'd delegate repetition, and the small versions of those things.

So (<a href="https://prognz.wordpress.com/2026/01/22/engineering-matters-coding-doesnt/">Engineering matters, coding doesn't</a>) would also suggest you focus on figuring out what "judgement" means.

It is experience from success, and experience from failure.

Do things the hard way.

---

# Agent loops in the background

An aside on agent loops running in the background. My work stops when I finish for the day. I do have a few things I run in literal loops e.g., a time-tracking check ervery ten minutes.

I think the value of true background work is overstated.

Just do the work in the foreground first!

(Big "can you / should you" debate IMO.)

---

# More practices for agent loops

An aside on some best practices for agent loops:
* Ownership - who is responsible for it?
* Logging - what happened, why? etc

These are normal engineering practices. Others apply too.

And a watch-out: always put a delay in your loop somewhere to avoid infinite loops (bad) or infinite slow loops (worse!)

An infinite slow loop is something which takes a while, so you don't necessarily notice something's gone wrong - e.g., an annual email: infinite loop sends 100 emails a minute, slow loop sends 1 email a day. Both are wrong.

---

# Bottleneck is attention

An aside on bottlenecks - theory of constraints - etc. Per previous, most of my time has been thinking about what to type.

Now I'd say attention.

See <a href="https://prognz.wordpress.com/2026/03/29/do-high-value-tasks/">Do high value tasks</a>.

---

# Aside - my work at the frontier

Timeline of stuff we've done at work before it was public or common:
* Context length beyond 4k
* Tool calling before native model support
* RAG
* Others... more to come (this is a partial slide)

---


# Local inference
Start with ollama, move to llama.cpp or one of its forks, maybe vLLM or sglang.

---

# Local models
Gemma and Qwen are fine.

Local models have been good enough since November 2025.

Harnesses since Feb 2026 will get good enough from those models.

---

# Local harnesses
"Local claude": Claude code pointing to a local inference engine - instructions in previous presentatin.

Pi coding agent. No safeties but easy to lock down.

Haven't used opencode in a while. Might be better now.

Suggest avoid goose. No safeties and behaviour (due to its prompts) felt reckless.