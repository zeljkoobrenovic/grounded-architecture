---
layout: post
title: "Data Foundations: Lightweight Architectural Analytics"
section: "Grounded Architecture Framework: Foundations"
position: 3004
podcast: analytics.mp3
spotify: https://open.spotify.com/episode/00DKKmGoLhditLNCvbHTBW?si=31c33a1d8c4e4fef
date:   2021-10-21 21:12:01 +0100
author: by Željko Obrenović (obren.io)
permalink: analytics
icon: curation.png
timetoread: 15 min
excerpt: Lightweight Architectural Analytics serves as a medium to create a complete, up-to-date picture of critical elements of the technology landscapes of big organizations. The platform provides an architecture-centric view of data about a technology landscape based on source code analyses, public cloud billing reports, vibrancy reports, or incident tickets.

---
<img src="assets/images/istock/iStock-1414981473.jpg" 
style="margin-top: -20px; width: 100%; height: 400px; object-fit: cover">
<div style="font-size: 70%; margin-top: -16px; color: grey; margin-bottom: 12px">
Image by <a target="_blank" href="https://www.istockphoto.com/en/portfolio/ko_orn">ko_orn</a> from <a target="_blank" href="https://www.istockphoto.com/">iStock</a>
</div>
> **IN THIS SECTION, YOU WILL:**  Understand how to use diverse data sources to support architecture decision-making processes and get concrete tips on creating architecture-centric data tools.
>
> **KEY POINTS:**
>
> * **Lightweight Architectural Analytics** creates **a complete, up-to-date picture** of critical elements of the organization's technology landscape. 
> * Such analytics provides **an architecture-centric view of data** based on source code analyses, cloud billing reports, vibrancy reports, and incident tickets.
> * To facilitate **Lightweight Architectural Analytics**, I have been creating **open-source tools** that help derive architectural insights from data sources such as source code repositories. Check out [architecture dashboard examples](https://zeljkoobrenovic.github.io/grounded-architecture-dashboard-examples/), [lightweight data explorers](https://zeljkoobrenovic.github.io/lightweight-data-explorers/start/index.html) and [Sokrates](https://sokrates.dev).
<style>
 .quote {
     border-left: 8px solid #d9ead3;
     padding-left: 36px;
     margin-top: 30px;
     margin-bottom: 40px;
     font-size: 140%;
     font-style: normal;
     color:#888;
 }
    @media only screen and (max-width: 768px) {
        [class="quote"] {
            display: none;
        }
    }
    h3 {
        margin-top: 30px;
    }
    h4 {
        margin-top: 30px;
    }
</style>
<br>
> *"If we have data, let's look at data. If all we have are opinions, let's go with mine."* -— Jim Barksdale

<br>

In large organizations, architecture often suffers from a simple problem: people make important decisions with only a partial view of reality. They rely on memory, anecdotes, local spreadsheets, outdated documentation, or whichever team happens to speak the loudest. That is a weak foundation for guiding complex technology landscapes.

That is why one of my first steps in building an architecture practice is to establish **Lightweight Architectural Analytics** (Figure 1). In practice, this means I prioritize getting a good grip on reality before I try to accelerate other aspects of the architecture practice. If architects want to influence decisions at scale, they first need a current, shared, and credible picture of the technology landscape. They need to see where complexity is growing, where costs are rising, where risks are accumulating, and where teams are struggling.

Only after that foundation is in place does it make sense to scale broader architectural work more aggressively. Without a reliable view of reality, activities such as governance, strategic planning, standards setting, or transformation support can become detached from the actual system and the actual organization. Data does not solve those problems on its own, but it helps ensure that the rest of the practice is anchored in something real.

The point is not to replace judgment with dashboards. The point is to give judgment something stronger to stand on. Grounded Architecture starts with data because architecture becomes fragile when it depends only on opinion, heroic memory, and manual reporting.

<br>

![](assets/images/model-data.png)
***Figure 1:** Grounded Architecture Framework — Lightweight Architectural Analytics*

<br>
## Why I Start with Data


Manual documentation does not scale well. It goes stale quickly, depends heavily on discipline, and consumes time that most teams do not have. Data is not automatically better, but it is far easier to refresh, compare, and reuse. When it is curated properly, it becomes a much stronger basis for architectural judgment.

### The Good News: You Already Have the Data

Most large organizations already have a large amount of useful data. The real problem is not absence but fragmentation across tools, teams, and formats.

With the right combination of:

* **Automation** to collect and refresh data
* **Curation** to clean, interpret, and contextualize it

...you can unlock architectural insight far faster than most teams expect.

### Why "Lightweight"?

I use the term **lightweight** deliberately. This approach does not begin with an expensive platform program. It begins with:

* **Starting small and simple**
* Using **open-source or low-cost tools**
* Focusing on **what is actionable rather than what is merely impressive**

A handful of scripts, clear dashboards, and a willingness to experiment can already create meaningful value. The goal is to **introduce just enough structure and visibility** to support better decisions without creating a new bureaucracy.

This section looks at what data is useful, how to collect it, how to share it, and how to use it to reduce waste and improve alignment at scale.

If architecture is about guiding complex systems through change, then good data is one of the most practical orientation tools available.

<br>
## Examples of Lightweight Architectural Analytics Tools

To make the idea concrete, I will share examples from recent work. These tools were part of a modular dashboard we developed and used extensively at **AVIV Group**.

<br>

<img src="assets/images/apps.png" style="padding: 4px; padding-top: 8px; padding-bottom: 8px; box-shadow: rgba(0, 0, 0, 0.16) 0px 1px 4px; margin-bottom: 6px">  
**Figure 2:** *Start page of the architecture analytics dashboard used at AVIV Group.*


I usually implement **Lightweight Architectural Analytics** as a **collection of focused data applications** gathered into a simple dashboard. These tools sit on top of **existing organizational data** and provide accessible insight with limited setup and maintenance.

Each application typically draws from one or more of the following **data streams**, which are often already available in large organizations:

<br>

<img src="assets/images/figures/architecture-dashboard-data-sources.png" style="padding: 4px; padding-top: 8px; padding-bottom: 8px; box-shadow: rgba(0, 0, 0, 0.16) 0px 1px 4px; margin-bottom: 6px">  
**Figure 3:** *Overview of core data sources powering the architecture dashboard.*


**Source Code Repositories**: Your source code is a valuable source of architectural signals. By analyzing:

* Commit histories
* Complexity trends
* Contributor patterns
  
...you can uncover valuable insights into **technical debt**, **team interactions**, and **system hotspots**.

**Public Cloud Billing Reports**: Cloud billing data reveals:

* Which services are being utilized
* Areas of potential inefficiency
* Cost trends across **regions, teams, and services**

This information supports more accountable cloud usage and budget-conscious design decisions.

**Incident Reports**: Incident data highlights:

* Recurring issues
* Weak points in system design
* Dependencies between systems and teams

Analyzing these trends can improve **reliability**, **resilience**, and **incident response planning**.

**Business & Product Metrics (e.g., User Activity)**: By tracking core usage metrics, such as **user activity** or **system vibrancy**, architects gain visibility into how systems support real-world business outcomes, providing an essential link between technology and products.

**Messaging & Collaboration Tools**: Platforms like **Slack** offer insights into:

* Team collaboration patterns
* Frequent technical discussions
* Emerging pain points or themes

These insights help architects stay connected to the operational realities without the need for constant meetings.



In the following sections, I will guide you through a selection of these **data-driven architecture tools**, explaining how they were built, the insights they offer, and how they have facilitated architectural decision-making at scale.


<br>
### Example 1: Source Code and Commit History Analytics

Your **source code** and **commit history** are one of the richest and most overlooked sources of architectural insight. They contain signals about your **technology stack**, **team dynamics**, **dependencies**, and the **quality and structure of systems**.

#### Meet Sokrates: An Architect’s X-Ray Vision

To make this practical, I developed and maintain an open-source tool called **[Sokrates](https://sokrates.dev)**.

**Sokrates** is a free, lightweight tool that analyzes codebases across multiple repositories and generates intuitive, visual reports that are:

* **Easy to explore**, even for non-developers.
* **High-level and strategic**, ideal for CTOs and architecture reviews.
* **Detailed and tactical**, useful for in-depth analyses and code critiques.

It lets you **zoom out** for a broad overview of the code landscape and **zoom in** on specific teams, technologies, or problem areas. It is effectively **an architectural x-ray** into the source code ecosystem.

<br>

<img src="assets/images/sokrates-example-1.png" style="padding: 4px; padding-top: 8px; padding-bottom: 8px; box-shadow: rgba(0, 0, 0, 0.16) 0px 1px 4px; margin-bottom: 6px">  
**Figure 4:** *Screenshot from a Sokrates report dashboard.*

#### Show Me, Don’t Just Tell Me

Here are a few examples of **Sokrates in action** across large open-source landscapes:

* **[Apache Software Foundation](https://d3axxy9bcycpv7.cloudfront.net/asf/_sokrates_landscape/index.html)**
  - 1,000+ repos · 180M+ lines of code · 22,000+ contributors
* **[Facebook / Meta](https://d3axxy9bcycpv7.cloudfront.net/meta/_sokrates_landscape/index.html)**
  - 800+ repos · 120M+ lines of code · 20,000+ contributors
* **[Microsoft OSS](https://d3axxy9bcycpv7.cloudfront.net/microsoft/_sokrates_landscape/index.html)**
  - 2,400+ repos · 100M+ lines of code · 18,000+ contributors
* **[Google OSS](https://d3axxy9bcycpv7.cloudfront.net/google/_sokrates_landscape/index.html)**
  - 1,600+ repos · 200M+ lines of code · 27,000+ contributors
* **[Linux](https://d3axxy9bcycpv7.cloudfront.net/asf/_sokrates_landscape/index.html)**
  - 178 folders · 23M+ lines of code · 17,000+ contributors
* **[Amazon OSS](https://d3axxy9bcycpv7.cloudfront.net/amzn/_sokrates_landscape/index.html)**
  - 2,700+ repos · 130M+ lines of code · 13,000+ contributors

These reports show how code analytics can reveal patterns across thousands of projects and provide insight into code health, ownership, and evolution.

#### Specialized Analyses for Architecture Insights

In addition to standard commit and repository analysis, I’ve developed several **specialized tools** that extract architecture-relevant signals from code and tooling:

* **CI/CD Insights** (via Travis & Jenkins Analyzers): Understand how teams build, test, and deploy.
* **Dockerfile Scanner**: Create a real-time **tech radar** of the runtime technologies used across teams.
* **GitHub PR Activity Monitor**: Measure deployment frequency and identify bottlenecks or silos.

#### Build Your Own

Sokrates is open-source and ready to use, but even if you choose to build your own tools or pipelines, I would still recommend the same basic approach:

* Experiment with **what matters most** to your organization.
* Connect **code signals to business context**.
* Share insights **visually** to maximize their impact.

Start small, automate early, and let the data shape better architectural decisions.

<br>
### Example 2: Public Cloud Usage Analytics

One of the key advantages of using public cloud platforms is the **built-in visibility and standardization** they provide. With **uniform automation and monitoring**, public cloud environments offer a level of **transparency** that is challenging to replicate in traditional infrastructures.

Providers like [**Amazon Web Services (AWS)**](https://aws.amazon.com), [**Google Cloud Platform (GCP)**](https://cloud.google.com/), and [**Microsoft Azure**](https://azure.microsoft.com/) make **detailed usage data readily available**. This includes insights into:

* **Which services are used** and by whom
* **What resource types** and regions are consuming the most
* **Team or project-level billing and budget trends**
* **Access permissions and ownership breakdowns**

This data is invaluable for architects looking to **understand usage patterns, manage costs**, and **enhance architectural efficiency** across the organization.

To capitalize on this, I developed several open-source custom tools called **Cloud Usage Explorer**, which visualizes data from standard **cloud usage reports**. It transforms raw billing data into **clear, actionable dashboards** that track consumption, trends, and anomalies in near real-time.

<br>


![](assets/images/archdata/cloud-usage-explorer.png)
<br>
***Figure 5:** An example of a cloud usage explorer.*

By leveraging this type of cloud usage data through Lightweight Architectural Analytics, you can:

* Identify **underutilized or misconfigured resources**
* Encourage **cost-aware decision-making** among teams
* Promote **more efficient architectural design patterns**
* Track the evolution of platform usage over time
* Detect **siloed or duplicated efforts** across teams

Importantly, you can accomplish all of this using **data you already have**, through **simple automation and smart visualization**—there’s no need for enterprise-scale tooling right from the start.


<br>
### Example 3: Business & Finance Data — A Hidden Gem

**Finance departments** are often underrated sources of enterprise data. They are usually disciplined, structured, and highly data-driven. While they are best known for tracking **costs, budgets, and forecasts**, they often monitor much more than these core financial figures.

In my experience, finance teams often track **vibrancy**, **usage levels**, and **system engagement metrics** as a way to connect financial performance with system usage. This data can be extremely valuable for architects.

#### Why It Matters

By linking **financial data** (such as cloud costs) with **usage and vibrancy metrics**, you can:

* Uncover **underutilized systems** that are still incurring high costs.
* Identify platforms that have a **high business impact** and warrant further investment.
* Highlight **inefficiencies** in scaling, infrastructure, or usage patterns.
* Strengthen business cases for **optimization or redesign**.

![](assets/images/arch/cross-data.png)
<br>
***Figure 6:** Combining data from different sources (e.g., cloud billing reports and vibrancy or revenue can lead to new insights (e.g., identifying inefficiencies in the application portfolio).*


<br>

#### A Real-World Tip

When you’re deep into architectural planning—whether mapping platforms, defining investment strategies, or discussing redesigns—**don’t forget to consult the finance team**. They likely possess insights that can enhance your strategy and **anchor your architecture in real business value**.

While finance may not be present in architecture meetings, they hold some of the **most actionable data in the organization**. Integrating this data into your architecture discussions will enable you to make decisions that are not only technically sound but also economically and strategically aligned.

<br>
### Example 4: Leveraging Generative AI

Once you've established a solid foundation of **curated, up-to-date, and accessible data**, you unlock a powerful new layer of value through **Generative AI tools**—such as **ChatGPT**, **Gemini**, or various **open-source LLMs**. These models serve as **intelligent companions** for architectural work, transforming your data into **interactive, dynamic conversations**.

Instead of relying solely on static dashboards or one-time reports, you can now ask natural language questions, such as:

* “Which teams are contributing the most to legacy systems?”
* “Which services have the worst cost-to-vibrancy ratio?”
* “Can you cluster microservices by team ownership and code churn?”
* “What anomalies occurred in our incident patterns over the past quarter?”

#### Why It Works

This approach is effective only when your **underlying data is well-structured and readily available**, which is precisely what **Lightweight Architectural Analytics** is designed to provide. Without that foundation, Generative AI lacks meaningful data to work with.

#### Practical Use Cases

Here are several ways I’ve utilized Generative AI tools in conjunction with architectural data:

**Source Code Insights**: Upload Sokrates reports or raw commit logs and prompt the AI with questions about:

* Code complexity hotspots
* Ownership overlaps or silos
* Changes in deployment frequency over time

**Cloud Usage & Cost Optimization**: Feed in cloud billing reports and ask the AI to:

* Detect underutilized services
* Highlight high-cost/low-impact areas
* Summarize team-specific cloud trends

**Incident Pattern Detection**: Analyze incident ticket data to:

* Identify frequent root causes
* Recognize recurring impacted services
* Discover trends in team-specific incident ownership

**Business Metrics Correlation**: Correlate system **vibrancy**, **uptime**, or **adoption** with:

* Team sizes
* Architectural changes
* Operational costs

**Communication & Collaboration Trends**: Use logs from tools like Slack to:

* Uncover dominant discussion themes
* Track inter-team collaboration patterns
* Identify shifts in focus over time

In each case, Generative AI serves as a **first-pass analyst**, revealing patterns, anomalies, or new ways of framing problems. This enables architects to **move faster, dig deeper, and think broader**.

#### Prompts as Reusable Thinking Tools

Prompts aren't merely one-time commands; they are a **reusable, transparent expression of architectural intent**. Over time, prompts can become:

* A form of **lightweight documentation** for common questions and analyses
* A **repeatable template** for querying new datasets
* A method to **share architectural reasoning** across teams
* A **teaching tool** to assist junior team members facing real-world architectural challenges

Consider prompts as **scripts for architectural sensemaking**—fast, flexible, and easy to refine as your practice evolves.

For examples, please refer to the [**Appendix on Generative AI Prompts**](gen-ai-prompts), where I’ve included ready-to-use prompt templates and sample datasets to help you get started.

Generative AI doesn't replace architectural judgment; it **amplifies** it. When paired with good data and clear thinking, it becomes a powerful ally in addressing complexity, accelerating insight, and enhancing your practice.


<br>
## Requirements for Lightweight Architectural Analytics

**Lightweight Architectural Analytics** should serve as a central, trusted resource—your organization’s **source of truth** for architectural insights. It’s not merely a storage bin for random metrics; it’s a curated space of **authoritative, relevant, and accessible data** that enables informed decisions and confident actions.

Technically, you can start small. I’ve seen organizations build early versions using **Google Drive**, **Confluence**, or even **documents pinned to a wall**. However, I strongly recommend investing in a **better user experience and infrastructure**. When executed well, Lightweight Architectural Analytics becomes a **valuable organizational asset**—not a digital junk drawer.

Collecting data isn’t enough. To make your analytics useful, it must meet **several key requirements**.

### Single Point of Truth

People need to know exactly where to go. Your analytics hub should serve as the **central reference** for all relevant architectural data—no guessing, no scattered files, and no contradictory versions. Ask yourself: *If someone starts tomorrow, would they be able to find what they need in one place?*

### Curated for Quality

Data without trust is simply noise. You must take ownership of **curation**, ensuring that the data is accurate, meaningful, and transparent. Whenever possible, link back to **original data sources** so others can verify the facts.

### Curated for Usability

People need focus, not friction. Filter out irrelevant information. Highlight what matters. Design your tools and dashboards with **clarity in mind**—investing in **user experience (UX)** isn’t a luxury; it’s essential for making the data usable. It’s not about having all the data; it’s about having the **right data, clearly presented**.

### Kept Up to Date

Stale data is dangerous. Your system should refresh data **automatically** or through **repeatable, lightweight processes**. When people see that the data is fresh, they’ll be more likely to trust and use it.

### Accessible to the Whole Organization

Architectural data shouldn’t be restricted to a select few. When you give teams access to insights that were once reserved for “architects” or “leadership,” you empower them to act more quickly, make better decisions, and reduce dependency. Transparency accelerates performance.

### Used in Decision-Making

Curated data that sits unused is a wasted effort. Your analytics must be incorporated into **actual decision-making processes**—in design reviews, strategy sessions, prioritization meetings, and product planning. Good architecture is informed by data.

### Built Maps

The best metaphor for this type of analytics is a **map**. A good map provides **orientation** in a complex landscape. It shows where the treasure is and warns you of where dangers lie. Your architectural data should do the same—helping people understand:

* What exists
* How things are connected
* Where things are healthy or broken
* Who is responsible
* What is at risk
* What should be done next

Like real maps, it should have **layers**—views that reveal **different dimensions** of your systems: performance, quality, dependencies, cost, ownership, activity, and more.

By meeting these requirements, **Lightweight Architectural Analytics** becomes more than just a tool; it becomes a **strategic capability**—something that makes your entire organization smarter, faster, and more aligned.


### Do Not Confure Maps With Dashboards

When creating Lightweight Architectural Analytics, it is easy to mix up two related but different things: **maps** and **dashboards**. Both are helpful. Both can show data. Both can help make better decisions. But they have different roles.

A **map** helps people understand the overall situation. It usually **does not focus on one specific goal** and is useful for many purposes. A good architecture map helps people explore what is there, how systems connect, where teams are working, where dependencies are forming, and where things are getting complicated. It helps people get their bearings. It helps people see the big picture before choosing a direction.

A **dashboard**, on the other hand, usually **focuses on specific goals**. It is designed to help people work toward certain results. A dashboard highlights the key measures that matter for that goal: reliability, cost reduction, migration progress, platform usage, risk reduction, security status, and delivery performance. It helps people follow progress, spot problems, and adjust their actions.

<br>

<img src="assets/images/figures/maps-and-dashboards.png" style="padding: 4px; padding-top: 8px; padding-bottom: 8px; box-shadow: rgba(0, 0, 0, 0.16) 0px 1px 4px; margin-bottom: 6px">  
**Figure 7:** *Maps provide orientation and context; dashboards help people move toward specific goals.*


This difference is important because using one as if it were the other leads to bad results.

If you use a **map like a dashboard**, you might fill it with targets, color-coded indicators, rankings, and pressure to perform. This can make people stop exploring. They focus on the visible numbers instead of understanding the bigger picture. A map should encourage curiosity, not just judgment.

If you use a **dashboard like a map**, you might give too much background and not enough clear guidance. People may find many interesting details but still not know what to do. A dashboard should make the goal clear. It should help people see what success looks like and what needs fixing.

In practice, the two should work together.

A map can help people **set better goals**. For example, an architecture map might show duplicated platforms, cost-increasing cloud areas, overlooked systems, or weak dependencies. These insights can lead to clear improvement goals.

A dashboard can then show **what success looks like** for one of those goals. If the goal is to cut cloud waste, the dashboard might focus on cost trends, unused resources, who owns what, and chances to save money. If the goal is to update an old system, the dashboard might focus on migration progress, leftover dependencies, team ownership, and risks.

The map also gives **background information** for the dashboard. Without this background, dashboard numbers can be confusing. A high-cost service might be wasteful or very important to the business. A repository with many changes might be unstable or a healthy product being actively worked on. The map helps explain the numbers before people take action.

A useful rule of thumb is:

> Use maps to understand the landscape. Use dashboards to move toward a goal.

For Lightweight Architectural Analytics, this means you should purposely build both types of views. Make maps that are complete, detailed, and open to exploration. Make dashboards that are focused, goal-specific, and designed to help take action. Do not try to make one tool do both jobs well.

When teams, and leaders understand this difference, they are less likely to **misuse architectural analytics**. They can first get their bearings with maps, then use dashboards to guide focused changes. This combination keeps architecture both realistic and linked to important actions.

<br>
## Tips for Building Lightweight Architectural Analytics

Every organization has its own quirks when it comes to data, but after establishing architectural practices across several companies, I’ve noticed some common patterns and practical strategies. If you're starting (or rebooting) a **Lightweight Architectural Analytics** initiative, here are some key tips to make your journey smoother—and perhaps even enjoyable:

### Start With the Source Code

My motto is: ***"Talk is expensive. Show me the code."***

Why? Because **code is usually the most current and most honest description of what a system actually does**. People forget details and reinterpret history, but repositories preserve what changed and where.

Modern IT systems store nearly everything in code: infrastructure, pipelines, configurations, and documentation. This makes source code the **richest and most reliable source of architectural insight**.

I use tools like [**Sokrates**](https://sokrates.dev) to scan repositories early on. You’d be surprised how often these scans reveal that a “simple legacy service” is, in fact, a **spaghetti monster in disguise**.

### Connect With Finance and Governance

Another motto: ***"Follow the money!"***

Finance and governance teams often collect **high-quality, structured, and underutilized data**—from cloud billing reports to technology cost breakdowns. This data is already being tracked for compliance and budget forecasting, so why not utilize it for architecture?

You don’t need revenue projections or sensitive figures. Just access to usage and cost data can unlock **unexpected insights** about system efficiency, platform sprawl, and ROI blind spots.

### Maintain a Culture of Transparency

Transparency isn’t just a nice-to-have; it’s a **strategic enabler**.

A transparent organization shares information freely, trusts its people with data, and reduces red tape. When you eliminate the need for complex access control mechanisms or bureaucratic workflows, your architecture practice can move faster and remain better aligned with reality.

Transparency also **fosters trust**—people are more likely to use and contribute to your analytics when they see it is open and well-intentioned.

### Own the Curation

Raw data doesn’t generate value. **Curation does.**

You need to thoroughly understand your data sources, filter out the noise, and present the **most relevant and trustworthy insights** in a clear and consistent manner. This isn’t just a backend task; it’s a **UX design problem**.

As the curator of your Lightweight Architectural Analytics, think of yourself as:

* An editor, not just an aggregator
* A guide, not just a dashboard builder
* A storyteller, helping teams navigate their complex systems with clarity

### Use Simple, Maintainable Infrastructure

Keep it light. Keep it lean.

I publish most analytics, such as Sokrates reports, as **static resources hosted on GitHub Pages**. This removes the need for a backend, databases, and most maintenance overhead.

Check out the [**Architecture Dashboard Examples repository**](https://github.com/zeljkoobrenovic/grounded-architecture-dashboard-examples), which includes:

* The dashboard source code (HTML + JSON)
* Lightweight visualizations
* A live demo hosted [here](https://zeljkoobrenovic.github.io/grounded-architecture-dashboard-examples/)

This design is simple—easy to deploy, easy to share, and easy to trust.

### Final Thought: Don’t Drown in Data

With these tips, you can avoid the pitfalls of data chaos. Lightweight Architectural Analytics doesn’t have to be expensive or overly complex. It just needs to be:

* Honest
* Relevant
* Usable
* And *maintained with care*

If nothing else, these practices may save you from your next “How did this get so bad?” meeting—or at least provide you with a few laughs along the way.

<br>
## Tips for Using Lightweight Architectural Analytics

Lightweight Architectural Analytics can generate vast amounts of data. It’s akin to having an **atlas of your entire digital landscape**—great for orienting yourself and identifying opportunities. However, maps alone don’t provide direction; it’s the mindset you adopt while interpreting them that truly matters.

<br>

![](assets/images/istock/iStock-2166193783.jpg)

<div style="font-size: 70%; margin-top: -16px; color: grey; margin-bottom: 12px">
Image by <a target="_blank" href="https://www.istockphoto.com/en/portfolio/cofotoisme">cofotoisme</a> from <a target="_blank" href="https://www.istockphoto.com/">iStock</a>
</div>

<br>
Using analytics is like solving a mystery. The data contains answers—but **only if you ask the right questions**. With the right mindset, you can transform *information overload* into *architecture superpowers*.

Here are some detective-style questions to help make sense of architectural data:

### Are We All Rowing in the Same Direction?

Utilize code overviews, cloud usage explorers, or tech radars to identify **misalignments among teams and systems**. Diverging technology stacks, inconsistent platform usage, or duplicated functionality can lead to **productive debates** and drive real improvements.

### Are We Making the Most of Our Technology?

By comparing usage trends across teams, you may uncover **hidden virtuosos**—those who innovate with limited resources—and **bottlenecks**, where adoption is low despite high investment. Both reveal valuable insights.

### Do Our Systems Need a Little TLC?

Analytics can highlight:

* **Oversized systems**
* **Rampant duplication**
* **"God files"** that dominate commit histories

These are indicators that part of your architecture may be **due for a health check—or a rewrite**.

### Is More Really More?

For example, if the number of Git merges increases proportionally with team size, while delivery speed does not improve—something is amiss. Scaling can lead to better output, but sometimes it just creates **a larger digital mosh pit**.

### Are We Collaborating the Way We Want To?

Analyzing repository and commit data can reveal **team dynamics** and **coupling patterns**. You’ll discover who is truly collaborating—and who might be unintentionally stepping on each other's toes.

### Are We Working on What We *Want* to Work On?

We often claim we want to **innovate**, but if the data shows we are bogged down in **legacy maintenance**, it's a wake-up call. Analytics provides the evidence needed to **challenge strategy with facts**, rather than just opinions.

### The Final Question

The data is available, and the story is waiting to be uncovered.
**So, what’s your question?**

For the broader argument of the book, Lightweight Architectural Analytics is not simply a tooling idea. It is one of the main ways architecture stays grounded in reality. It gives teams and leaders a shared factual base from which the later elements of the framework, collaborative networks and the operating model, can work more effectively.

<br>
## To Probe Further

* Online Appendix [Software Tools: Examples and Screenshots](https://grounded-architecture.io/screenshots) screenshots of concrete tools I built as a part of Lightweight Architectural Analytics websites.
* Online Appendix [Building Lightweight Architectural Analytics](https://grounded-architecture.io/data-website) a few practical tips on building lean architecture dashboards and documents using simple, widely available tools.
* Open-source [architecture dashboard examples](https://zeljkoobrenovic.github.io/grounded-architecture-dashboard-examples/)
* [Sokrates](https://sokrates.dev), an open-source polyglot source code examination tool
* [Grounded Architecture: Turning Everyday Data into Strategic Insights](https://docs.google.com/presentation/d/1P4-gUqgZZY_kzimcDnvULS-TVdY3VCyl/edit?usp=sharing&ouid=106420046363714651268&rtpof=true&sd=true), Chief Architect Network (CAN) London 2025 presentation
* [Beyond the Cloud Bill: Leveraging AWS FinOps Data and Metrics for Smarter Architecture](https://docs.google.com/presentation/d/15BtMU99zfqnMXFoeWnQBlxd339BSimu0/edit?usp=sharing&ouid=106420046363714651268&rtpof=true&sd=true), AWS Community Day Adria 2025 presentation


<br>
## Questions to Consider
Use the following questions to reflect on how well your architecture practice is grounded in shared, credible data.

* *What steps would you take to create an Lightweight Architectural Analytics in your organization?*
* *Are there untapped data sources within your organization that could inform your architectural decisions?*
* *How could you automate gathering data for architectural insights in your organization?*
* *What examples can you provide of the data you've used to gain reliable information about technology in your organization?*
* *How would you examine public cloud billing reports, incident reports, or key business metrics for architectural insights?*
* *How can you ensure your data is reliable and up-to-date?*
* *Do you collaborate with finance and governance teams to incorporate financial and vibrancy data into your data analysis?*
* *Is there a culture of transparency in your organization?*
