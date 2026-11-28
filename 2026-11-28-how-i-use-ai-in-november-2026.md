# How I'm using AI as a Software Engineer in November 2026

More than a year ago, I published [a blog post](https://akuszyk.com/2025-07-18-how-i-use-ai-in-july-2025.html) about how I used AI as a Software Engineer. At the time, I thought I would be writing a follow-up post in a few months—or even weeks—based on the rapid rate of change in the industry.

Well, it's taken me more than a year to write the sequel, not that there's been any decrease in the pace of change.

Over the last year, my usage of AI has settled into the bedrock of my daily work as a Software Engineer. As I'm sure is true for many people in the industry, it has gone from being a novelty to a tried-and-tested tool in my toolkit. I don't use it for everything, but where I do use it there is no doubt about its amplification of my productivity.

In this post I'll outline the main tools and use cases for AI in my work.


## What was I doing a year ago?

In July 2025, I was using AI for two main things:

1.  Technical question and answer
2.  Interactive code editing

In other words, I was using it as a replacement for searching the web, and for code generation—both at the micro and macro levels.


## What about now?

In November 2026, this usage has changed somewhat. Now, I would say my usage falls into three categories:

1.  Deep research founded in primary sources
2.  Large-scale code generation and task delegation
3.  No-code integration between disparate systems

Let me explain what I mean by those, and describe my use cases in more detail.


### 1. Deep research

Whereas a year ago I would mainly answer questions I had about codebases and systems *manually* with AI as an assistive tool, now I delegate the *entire process* to an AI agent and review the results.

For example, I might want to know how authentication works across a multi-codebase system. Which repos are involved? How do they communicate? How are users, tokens, and passwords stored? How are users authenticated?

I might not know the answer to any of those questions, or where to begin. In November 2026, I'm delegating the entire research task to agents. I do this by:

1.  Creating an empty working directory for the agent to use as a workspace
2.  Seeding it with any resources or code repositories that might be helpful for initial research
3.  Formulating the research goal as a user prompt, along with instructions about *where to find additional sources of context*
4.  Sitting back, and waiting for the agent to formulate a response

Normally, when I provide instructions for additional information I explain how the agent can search GitHub for relevant repositories, and clone them for sub-agents to investigate on the local file system. I might also provide other information sources like Notion, Slack, or Jira.

I explain in my user prompt that I want the agent to assemble all the relevant information sources locally on disk, before analysing them with sub-agents and conducting my research task. I expect the agent to produce one or more files as artifacts of its research (e.g. some Markdown files), and report a summary of its work in the chat.

Sometimes this will answer my research goal in a one-shot prompt, and other times it forms the basis of several subsequent conversations all branched from the initial research prompt.

One of these research tasks might use between $5 and $10 of tokens, and take up to 30 minutes to complete. Despite the cost in tokens and time, this represents a significant saving over my own time and greatly increases my capacity to reason about complex and distributed software systems.


### 2. Code generation

Whereas my usage of AI for code generation was somewhat piecemeal a year ago, I now most commonly use it for *complete task delegation*. I will compose a detailed user prompt with external sources of information (e.g. technical design documents), guidance for the implementation, and success criteria, and expect the agent to complete the task in one shot.

This isn't always successful, but often I only have to follow-up with a handful of small prompts afterwards—mostly based on my manual review of the generated code.

Manually reviewing the code still remains something I do myself. In fact, I will often spend much longer reviewing the code and painstakingly making commits that I did writing the prompt, or the agent spent generating the code. I do this to ensure I still retain a strong understanding of the code changes I'm deploying, and so that I can advocate for—and defend if necessary—the changes during peer review.

This manual review also offers an invaluable learning opportunity for me whenever I spot something the agent did that I don't understand, or whose efficacy I question.


### 3. Integration between systems

Finally, I'm increasingly using AI as a low-effort, no-code integration tool. A year ago I might have been tempted to write a Bash script—or an Emacs package!—for tasks requiring integrating multiple disparate systems. For example, moving data between Notion and Jira, or querying data in GitHub.

However, with the rise of MCP servers AI has now become a very effective general-purpose integration tool that can easily connect external systems with no upfront investment in code. It might not be the most cost-effective approach for repetitive tasks. But for those, it can easily be used to *generate* a deterministic script. Either way, I'm finding myself writing ad-hoc scripts less, and orchestrating multiple MCP servers more.


## And what about tools?

One thing that hasn't changed in my usage over the last year has been *where* I'm running AI. Yep, you guessed it, it's still Emacs!

AI input and output is essentially text, and where better to interact with all that text than in your preferred text editor?

I'm now using [agent-shell](https://github.com/xenodium/agent-shell) exclusively for all AI tasks inside Emacs, connecting it to Claude Code under the hood. I'm no longer using any specialised packages for interacting with LLMs directly—all my usage is via the Claude Code harness.


## Next update?

In July last year I joked that my next update would be in August. In fact, it's taken me more than a year to reflect on how my usage of AI has changed.

One thing that's become clear to me, however, is that the use of AI in software engineering has become normalised, ubiquitous, and—in many ways—necessary. The question for each of us now is not whether or not we will embrace it, but to what extent we will craft tomorrow's tools with it.
