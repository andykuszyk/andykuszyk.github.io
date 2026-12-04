〈 _All posts_ ∣ [Bootstrapping an engineering organisation](./bootstrapping-an-engineering-organisation.md) ∣ [The Art of Text Editing in the AI Age](./the-art-of-text-editing.md) 〉

---

**Welcome to my blog** 👋

I'm Andy Kuszyk, and I work as a Software Engineer. I'm based on the South coast of the UK, and enjoy writing about my experiences.

I currently work with Golang, Terraform, AWS, and Kubernetes at [Typeform](https://www.typeform.com/). I also have experience in .NET, Clojure, and Python. And that's not to mention [Elisp](https://github.com/andykuszyk/noman.el)! 🤓

📓 If you're looking for my CV, you can find it [here](./cv/README.md).

💬 If you'd like to get in touch, please reach out on [LinkedIn](https://www.linkedin.com/in/andy-kuszyk/).

🎤 If you're interested in my conference appearances, you can find them [here](./conferences/README.md)

---
## [The Art of Navigating Files in the AI Age (3/9)](./2026-12-04-the-art-of-navigating-files.md)
Once you know how to [read a file](./2026-08-13-reading-a-file.md) from anywhere (e.g. Vim, Emacs, or the Linux command-line), the next thing you need to know is how to *navigate* that file.

In the age of AI, this is such a basic skill that it's barely even worth thinking about. After all, agents read and write the files, so why would you need to know how to navigate one?!

Well, as I've described in my [previous posts](./the-art-of-text-editing.md), I think a solid understanding of the fundamentals of text editing are as important now as they always have been. Perhaps more so since we're physically editing files less often.

So, if you can open a file using foundational and ubiquitous tools, how do you navigate those files? As per my previous posts, I'll walk through the basics of navigating files in vanilla Vim and Emacs, as well as the Linux command-line.

> ℹ️ This blog post is part of a [series](the-art-of-text-editing.md) about the art of text editing in the AI age.

*Published: 4th December 2026*

---
## [How I'm using AI as a Software Engineer in November 2026](./2026-11-28-how-i-use-ai-in-november-2026.md)
More than a year ago, I published [a blog post](https://akuszyk.com/2025-07-18-how-i-use-ai-in-july-2025.html) about how I used AI as a Software Engineer. At the time, I thought I would be writing a follow-up post in a few months—or even weeks—based on the rapid rate of change in the industry.

Well, it's taken me more than a year to write the sequel, not that there's been any decrease in the pace of change.

Over the last year, my usage of AI has settled into the bedrock of my daily work as a Software Engineer. As I'm sure is true for many people in the industry, it has gone from being a novelty to a tried-and-tested tool in my toolkit. I don't use it for everything, but where I do use it there is no doubt about its amplification of my productivity.

In this post I'll outline the main tools and use cases for AI in my work.

*Published: 28th November 2026*

---
## [The Art of Reading Files in the AI Age (2/9)](./2026-08-13-reading-a-file.md)

Reading a file is probably the most fundamental skill when it comes to editing text files. Before you can insert, search, edit, or otherwise manipulate a file, you need to be able to read it.

In the age of AI, you might be thinking: *"why do I need to worry about reading files?"* You can just open in them in your editor, IDE, or browser—or ask AI questions about the contents. Whilst there are a plethora of ways to open files, understanding how to do so in some foundational tools introduces you to the *bedrock* of the text editing experience.

In this post, I cover how to read files in Vim, Emacs, and the Linux command line.

> ℹ️ This blog post is part of a [series](the-art-of-text-editing.md) about the art of text editing in the AI age.

*Published: 13th August 2026*

---

## [The Art of Text Editing in the AI Age (1/9)](./2026-08-13-the-art-of-text-editing-in-the-ai-age.md)
In the age of AI, agents are the main operator in charge of editing text files. Humans write the prompts; agents write the files. In this AI-centric future, one might wonder: *why should I need to understand how to edit files myself?*

My opinion is that basic text editing skills have always been valuable, and remain valuable today. Where now we have AI, we have previously had the all-powerful IDE. It had menus and GUIs for all sorts of things that provided powerful abstractions over simple operations. Then and now I maintain: there is an *art to text editing* using *foundational tools* that are *available everywhere*.

That's why I've decided to write this blog post series about the *art* of editing text, using Vim, Emacs, and the Linux command-line. I think these skills have always been important, and will remain important—even in the age of AI.

> ℹ️ This blog post is part of a [series](the-art-of-text-editing.md) about the art of text editing in the AI age.

*Published: 12th August 2026*

---
## [The brains behind Typeform AI](./2026-07-13-building-a-multi-agent-architecture.md)
I've spent much of my working time over the first 6 months of 2026 collaborating with a wide group of people at Typeform to reimagine the in-product AI assistant: Typeform AI. This post is about the philosophy behind some of our architectural choices, some of the technical problems we've overcome, and the practical steps we've taken to make this project a success.

*Published: 17th July 2026*

---
## [Building a public MCP server](./2026-03-20-building-a-public-mcp-server.md)
It's 2026, and MCP servers are in the spotlight. *"It's like USB-C, but for LLMs!"* they say, and across the industry MCP servers are popping into existence like stars in the proto-universe ✨

In principle, an MCP server is easy to build. The protocol has a spec, there are official SDKs for most languages, and the overall idea is simple: you build tools *(just functions)*, you add schema *(just types)*, and you put them on the internet *(just HTTP servers)*.

But, in reality, there are some hidden challenges behind the scenes. Your customers just need *one* server to connect to, but you don't just have *one* team building your product. You just need to offer *one* endpoint for clients to connect to, but you don't just have *one* backend server.

These challenges aren't new problems, they're just emerging for MCP. In this post I explore how we've tackled them at Typeform.

*Published: 27th March 2026*

---
## [Getting observability right from day one (9/9)](./2026-03-12-getting-observability-right.md)
When you start building a product, it's easy to get carried away with the experience your end users will see. You want the product to solve their problems, be easy to use, and outclass your competitors--all at the same time!

However, whilst building a *product* it's important to consider that you're also building a *platform*. If you don't build your platform in lock-step with your product, sooner or later you'll start to have problems.

There are many aspects to good platform-building (e.g. testing, secrets management, monitoring & alerting, etc.), but in this blog post I cover *observability*--the *monitoring* in monitoring & alerting.

> ℹ️ This blog post is part of a [series](bootstrapping-an-engineering-organisation.md) about bootstrapping engineering organisations.

*Published: 12th March 2026*

---
## [MCP is the new REST](./2026-02-13-mcp-is-the-new-rest.md)
Over the last 12 months, using an LLM to interact with a system or product has gone from being a novelty&#x2013;a *nice to have*&#x2013;to being a table-stakes feature that many users are starting to expect.

Behind the scenes, this has led to a ~~mad scramble~~ co-ordinated effort by engineering teams to introduce LLM-friendly interfaces in their backend systems. Many of these systems may have originally been designed to work well with JavaScript clients, which probably means that they followed a traditional paradigm of exposing business objects over HTTP&#x2013;likely using the REST pattern.

Unfortunately, LLMs struggle with REST for a number of reasons. In order for an LLM to interact well with a backend system, it has to do so on its own terms&#x2013;using *natural language*. The Model Context Protocol has become an industry standard for how to expose external systems to an LLM in such a way that it can interact with those systems fluidly and naturally, but with the structure necessary for machine-to-machine communication.

In this post I'm going to cover the problem with REST for LLMs in more detail, and also describe how we've risen to this challenge at Typeform&#x2013;making MCP our new REST API.

*Published: 26th February 2026*

---
## [Structuring technical ideation: problems, proposals, and delivery](./2026-02-06-structuring-technical-ideation.md)
I've [previously written](https://akuszyk.com/2025-11-06-three-stages-of-technical-leadership.html) about some of the challenges of technical leadership, in particular the need to conduct deep research, explore your problem space, and negotiate consensus with stakeholders.

I find the *exploration of problems* phase can be particularly daunting&#x2013;especially when the problem space is large or complex.
It's easy to feel overwhelmed by the scale of the research you need to conduct&#x2013;and the prospect of crystallising all the options into a cohesive technical plan can seem impossible.

Despite this challenge in the *technical ideation* phase, a little bit of structure to the way you tackle it can help scaffold your ideas, and allow you to collaborate with a wider group of people.

In this post, I outline some of the ways I tackle this by breaking down large problems into smaller ones, and managing the process of solving them.

*Published: 6th February 2026*

---
## [Debugging the Model Context Protocol with `tcpdump`](./2025-11-28-debugging-mcp-with-tcpdump.md)
Over the last few months I've been researching MCP from a few different angles to understand the best way to use it in an application ecosystem, and also how to build for it at scale. Part of this research has been a deep-dive into the protocol itself, and how clients and servers communicate.

In this post, I'm going to provide an example of a simple MCP server, and then demonstrate how I've been understanding the client/server communication by inspecting their traffic using `tcpdump`.


*Published: 28th November 2025*

---
## [Three stages of technical leadership](./2025-11-06-three-stages-of-technical-leadership.md)

Technical leadership as an individual contributor is a bizarre mix of deep technical research, project management, and *diplomacy*. In order for a software project to be successful, it has to *actually work* and be delivered *on time*. The intersection between these success criteria is all about *shared understanding*, which is where the diplomacy comes in.

Over the last few years I've observed that the initial stages of technical leadership fall into three distinct steps. They're not necessarily linear, and there's a lot of feedback cycles and iteration between them. Nonetheless, I think each phase can be characterised by some key activities. In this post, I explain what I think these stages are, and how to successfully navigate them.

*Published: 6th November 2025*

---
## [Democratising access to AI](./2025-09-05-ai-adoption-in-engineering-orgs.md)
AI usage in software engineering is still a relatively new art--especially when it comes to the use of agentic AI tools. As these tools become more prevalent, it's up to each of us to decide *how, why, and what* we're going to use on a daily basis.

However, it's also rapidly becoming the responsibility of engineering leaders to decide *how, why, and what* their teams are going to be using. I don't mean to say that they need to prescribe specific tools or use-cases for their team members. I think it's quite a personal choice for each of us, much like our selection of a text editor. Despite our personal preferences, in order for AI adoption to be widespread in an engineering organisation, it has to be *democratised* and *federated*.

In this post I illustrate some of the ways I've been helping roll out the use of AI tools within my own team--from both organisational and technical points of view.

*Published: 3rd October 2025*.

---
## [How I use AI tools as a Software Engineer in July 2025](./2025-07-18-how-i-use-ai-in-july-2025.md)
Right now, the AI landscape is rapidly shifting in software engineering. New tools are being published weekly, and what was science fiction yesterday is old news by tomorrow. It's hard to keep up! 😅

I've been on a journey of adopting AI tools into my work as a software engineer this year, and I thought halfway through might be a good time to take stock and write down how, why, and what I'm using AI for. This post will probably be wildly out-of-date in another six months, but I hope it provides some inspiration in the present-day for how you might make use of these tools yourself.

*Published: 18th July 2025*

---
## [Three things all engineering teams need](2025-06-06-three-things-all-engineering-teams-need.md)
Over the last few years, I've seen a few different engineering organisations in a few different roles, and I've observed that all of them have had three essential ingredients in common: the ability to configure their source code estate, a way to measure its health, and a forum for discussing changes to it. In this post, I unpack each of these ideas, and provide some examples of ways to achieve them.

*Published: 9th June 2025*

---
## [Writing an internal Terraform provider from A to Z](./2025-05-21-internal-terraform-providers-from-a-to-z.md)
I recently wrote a Terraform provider for an internal API, and wanted to deploy it simply without requiring an internal Terraform registry. In this post, I describe the basics of writing a Terraform provider, a good way to test providers, and a simple deployment pipeline to get started quickly.

*Published: 23rd May 2025*

---
## [How I write technical documents](2025-04-11-how-i-write-technical-documents.md)
I was recently talking with a colleague about how to write technical documents, and they asked me if I had any tips. Although I enjoy writing technical documents (e.g. design documents), I'm by no means an expert. I shared my thoughts with my colleague, and they found them valuable, so here they are in written form&#x2013;my favourite medium!

*Published: 11th April 2025*

---
## [Dealing with imposter syndrome as a software engineer](2025-02-07-dealing-with-imposter-syndrome.md)
I was recently speaking with a colleague who was explaining how they often work on tasks that require technical knowledge they don't have. I told them that this was a familiar experience to me, and that I frequently feel "out of my depth"! In this post, I explain some of the ways I deal with this, and remain confident and productive when learning new technologies.

*Published: 14th February 2025*

---
## [Entering GPG passphrases with Emacs when signing commits with GPG](./2025-01-10-commit-signing-with-gpg-and-emacs.md)
I recently set-up commit signing with Git for the first time since I've been using Magit in Emacs as my daily-driver Git client. It turns out, if you use a passphrase for your GPG keys, it's a little tricky to setup Emacs as the pinentry client for entering passphrases. I've written down what I did to get this working in the hopes that it will save my future self (and perhaps you!) the effort of finding out how to do it.

*Published: 13th January 2025*

---
## [Running parameterised Jenkins jobs using the Jenkins CLI](./2024-12-05-jenkins-cli.md)
I have used Jenkins on-and-off for many years, but have never really been a power-user. I recently started using it a lot more, and needed to trigger parameterised jobs regularly with a variety of different parameter configurations. Doing this through the UI quickly became cumbersome, and I thought to myself: *there must be a better way!*

It turns out, there is! In this post I explain how to set-up and use the Jenkins CLI, to make working with your builds from a terminal nice and ergonomic.

*Published: 6th December 2024.*

---
## [Hypothesis-driven debugging](./2024-11-29-hypothesis-driven-debugging.md)
Several years ago, I spent some time investigating performance problems in a large distributed system. After a while, I noticed that I was using something akin to the scientific method to track down the root causes. In this post, I explain how to use hypotheses--specifically *falsifiable* hypotheses--to debug problems in software systems.

*Published: 29th November 2024.*

---
## [My three phases of onboarding as a staff engineer](./2024-11-12-my-three-phases-of-onboarding.md)
I recently joined [Typeform](https://www.typeform.com/) as a staff engineer, which marked the third time in as many years that I've either joined a new company, or joined a new team, in this type of role. It's my experience that onboarding as a staff engineer is different to onboarding in other types of engineering roles, and I've noticed that I go three distinct phases of onboarding when I start out in this type of role. In this post, I describe my three phases, and offer some practical examples of how I navigate each one.

*Published: 22nd November 2024.*

---
## [Debugging phantom 400 responses](./2024-10-11-debugging-phantom-400-responses.md)
I recently spent an entire week debugging an unusual situation involving unexplained, intermittent 400 responses to seemingly well-formed HTTP requests. Throughout the week, I tried a variety of things to debug the situation, pulled out more than a little of my hair, and finally stumbled across the solution.

*Published: 11th October 2024.*

---
## [Where do all the senior engineers go?](2024-10-04-where-do-all-they-senior-engineers-go.md)

Earlier in my career, I wondered where all the senior engineers went in technology companies. There didn't seem to be that many in their 40s, 50s, and 60s. Now I'm a little more experienced, I think I've spotted where a lot of them end up.

*Published: 4th October 2024.*


---
## [Editing encrypted files in Emacs](./2024-08-29-editing-encrypted-files-in-emacs.md)
I routinely store note files in Git repos, and use Emacs' native GPG support to encrypt and decrypt sensitive files. In this post I explain how I create and distribute GPG encryption keys, and how I configure Emacs to make the process as ergonomic as possible.

*Published: 3rd September 2024*.

---
## [A practical checklist for building distributed systems](./2024-06-28-practical-checklist-for-distributed-systems.md)
During a period when I was designing a new payments system, I worked with several teams of engineers to design new components in a highly distributed system. As we iterated on our design process, we created a checklist of ideas to consider when designing a new part of the system. In this blog post, I talk through each of the items on our checklist, and why we thought it was an important topic to consider when designing new distributed systems.

*Published: 2nd September 2024*.

---
## [A simple guide for writing good acceptance criteria](./2024-06-28-guidance-for-writing-acceptance-criteria.md)
I recently shared some tips for writing acceptance criteria with a team I'm working with, so I thought I would re-post them here in case anyone else finds them useful.

*Published: 28th June 2024.*

---
## [Securing environment access from day one (4/9)](./2023-11-07-securing-environment-access.md)
This is the third of my follow-up posts about [bootstrapping a successful engineering organisation](./2023-03-15-bootstrapping-an-engineering-organisation.md). In this post, I go into more detail about one way to secure engineering access to your environments from day one; in a way that will scale with the size of both your team, and your estate.

> ℹ️ This blog post is part of a [series](bootstrapping-an-engineering-organisation.md) about bootstrapping engineering organisations.

*Published: 29th May 2024*.

---
## [Using multiple SSH keys for git authentication](./2023-11-23-using-multiple-ssh-keys-for-git-authentication.md)
Although I've been vaguely aware this was possible for many years, I only recently had the need to authenticate with multiple GitHub accounts via SSH from the same machine. In this post, I summarise how to make use of multiple git SSH identities from the same host, with some easy-to-manage configuration tips.

*Published: 27th November 2023*.

---
## [Visualising data analysis in Emacs org-mode](./2023-11-18-using-emacs-org-mode-as-a-jupyter-notebook.md)
I recently wanted to perform some data analysis and visualise the results in a similar way to using a Jupyter Notebook. This post shows a couple of tricks for doing so directly from within Emacs org-mode.

*Published: 23rd November 2023*.

---
## [Decision-making and design in growing engineering organisations (3/9)](./2023-05-17-decision-making-and-design.md)
This is the second of my follow-up posts about [bootstrapping a successful engineering organisation](./2023-03-15-bootstrapping-an-engineering-organisation.md). In this post, I discuss the importance of documenting decisions from early-on, and describe a framework I've found useful for structuring problem-solving and design discussions as engineering teams grow.

> ℹ️ This blog post is part of a [series](bootstrapping-an-engineering-organisation.md) about bootstrapping engineering organisations.

*Published: 17th May 2023*.

---
## [Yet another guide to Mermaid diagrams in GitHub pages](./2023-05-03-yet-another-mermaid-in-github-pages-guide.md)
I've recently published my first blog post on GitHub pages using Mermaid diagrams as plain text in the markup. It was surprisingly difficult to find the annoyingly simple way to do this, so here is yet another guide on how to include Mermaid in GitHub pages.

*Published: 3rd May 2023*

---
## [Secrets management in build and deployment pipelines (2/9)](./2023-05-03-secrets-management-in-build-and-deployment-pipelines.md)
This is the first of my follow-up posts about [bootstrapping a successful engineering organisation](./2023-03-15-bootstrapping-an-engineering-organisation.md). In this post, I discuss some practical ideas for managing secrets in build and deployment pipelines which will scale well as an engineering organisation begins to grow.

> ℹ️ This blog post is part of a [series](bootstrapping-an-engineering-organisation.md) about bootstrapping engineering organisations.

*Published: 3rd May 2023*

---
## [Bootstrapping a successful engineering organisation (1/9)](./2023-03-15-bootstrapping-an-engineering-organisation.md)
I've been reflecting on the most important things to get right when bootstrapping a new engineering organisation, particuarly by thinking about what must have gone well when [Form3](https://www.form3.tech) was founded. This is the first of several posts describing what some of the major challenges might be, and how I think they can be solved.

> ℹ️ This blog post is part of a [series](bootstrapping-an-engineering-organisation.md) about bootstrapping engineering organisations.

*Published: 15th March 2023*

---
## [Remapping modifier keys on a Mac, for Linux](./2023-02-19-xmodmap-for-mac.md)
A description of how I remapped some modifier keys on a Macbook Air running Linux. I swapped `cmd` and `ctrl`, fixed right `alt`, and made `h``j``k``l` behave like arrow keys when caps lock is held.

*Published: 19th February 2023*

---
## [Migrating project v2 boards in GitHub](./2023-02-01-migrating-projectv2-boards.md)
Migrating issues from one project v2 board to another in GitHub can be a little painful. In this blog post I explain how I did it recently using the GitHub GraphQL API, and a smattering of Bash and Python.

*Published: 1st February 2023.*

---
## [What I learned from starting a new project](./2022-10-19-what-i-learned-from-a-new-project.md)
I have spent almost the last two years working on a large, greenfield project first as the lead engineer, and now as the head of engineering. I've learnt a lot about how to grow engineering teams, and build complex systems in this time. This blog post summarises some of my key learnings.

*Published: 19th October 2022.*

---
## [PKI certificate management](./2022-07-06-pki-certificate-management.md)
I have a rough understanding of PKI certificates, how they work, and what TLS is
in general. However, I've always struggled to understand the details,
particularly from the point of view of an operator. How do I check if a
certificate is valid? How do I check who issued it? What does it even mean to
"issue" a certificate? In this blog post I try to cover some of these details,
and lift the shroud of confusion that has always surrounded these topics for me.

*Published: 6th July 2022.*

---
## [Linux fundamentals](./2022-04-20-linux-fundamentals.md)
The Linux kernel has always held a mystical place in my mind. It's the inner sanctum of computer magic which makes programs work. Somehow. In this post I try to suummarise some of the big ideas about the Linux kernel, including what the kernel does, user/kernel space, and the syscalls API surface.

*Published: 20th April 2022.*

---
## [Network Address Translation and Proxies](./2022-03-16-nat-and-proxies.md)
I've always found NAT, forward proxies, and reverse proxies to be somewhat mystical, and I've never understood the fundamentals of how each technique works. This post tries to distil each idea into a simple form, and provides Go code examples where possible.

*Published: 16th March 2022.*

---
## [Tracking time and TODOs using Git](./2021-05-26-git-track.md)
I've recently finished a small project that allows me to track my working time and keep track of a simple TODO list using a Git repo's history. Here's how I did it.

*Published: 26th May 2021.*

---
## [Understanding Prometheus Histograms](2020-07-24-prometheus-histograms.md)
Prometheus histograms have always left me feeling a little confused. I recently used them to instrument a distributed system and this post covers a few of the things I learnt in the process.

*Published: 15th August 2020.*

---
## [A LaTeX Deployment Pipeline](2020-05-19-latex-deployment-pipeline.md)
A run-down of how I organise, build and deploy my personal fiction projects, written in LaTeX.

*Published: 19th May 2020.*

---
## [De-mystifiying i3](2020-02-18-demystifying-i3.md)
I've been using Linux for a couple of years but have always struggled to understand i3, Compton and how some Linux users make me feel like I'm still using Windows! Having finally made the switch from Gnome to i3, this post explains each of the technologies in turn as I understand them - in simple terms!

*Published: 18th February 2020.*

---
## [Running the ELK stack locally](2019-07-03-local-elk.md)
I recently needed to run the ELK stack locally in order to analyse some application specific logs. This post describes how I went about doing it.

*Published: 3rd July 2019.*

---
## [Investigating memory leaks with `jemalloc`](2019-06-14-jemalloc-memory-leak-investigation.md)
Investigating a memory leak using `jemalloc` proved to be difficult, so I've documented the steps I followed to use `jemalloc` with my application.

*Published: 14th June 2019.*

---
## [Heist Planning](2018-07-10-heist-planning.md)
After a recent, challening project, myself and the team I work with tried some novel ideas to help technical people from all disciplines plan a new project's architecture.

*Published: 10th July 2018.*

---
## [Jenkins as a Data Science platform](./2018-06-20-jenkins-as-a-data-science-platform.md)
In this post I discuss how we approach the problem of automating "small-data" Data Science pipelines, using Jenkins as an automation platform.

*Published: 6th June 2018.*

---
