<h1 align="center">Sebastian Wefers</h1>
<p align="center">
  <img src="assets/sebastian-wefers.png" width="301" alt="Portrait of Sebastian Wefers">
</p>
<p align="center">
  <strong>B.Sc. in Data Science</strong> · XU Exponential University of Applied Sciences, Potsdam · 2025<br>
  <strong>M.Sc. in Artificial Intelligence and Machine Learning</strong> · TU Darmstadt · In progress, part-time
</p>
<p align="center"><strong>Engineer</strong></p>

<p align="center">
  <img alt="Data Scientist" src="https://img.shields.io/badge/Data%20Scientist-2563A0?style=flat-square">
  <img alt="Forward-Deployed Engineer" src="https://img.shields.io/badge/Forward--Deployed%20Engineer-A44617?style=flat-square">
  <img alt="AI Engineer" src="https://img.shields.io/badge/AI%20Engineer-70439B?style=flat-square">
  <img alt="Data Engineer" src="https://img.shields.io/badge/Data%20Engineer-167169?style=flat-square">
  <img alt="Applied Researcher" src="https://img.shields.io/badge/Applied%20Researcher-9A3860?style=flat-square">
  <img alt="Software Engineer" src="https://img.shields.io/badge/Software%20Engineer-435674?style=flat-square">
  <img alt="Deployment Strategist" src="https://img.shields.io/badge/Deployment%20Strategist-856310?style=flat-square">
</p>
<p align="center"><strong><em>Product engineering with measurable impact.</em></strong></p>

> **About me**
>
> I’m a forward-deployed engineer combining AI engineering, software engineering, data engineering, data science, applied research, and deployment strategy. I build products with measurable impact in mind. From day one, I collect and analyze data on how a system performs and use statistical methods to measure what changes for its users. That’s how I put Occam’s razor into practice: I start simple and add complexity when the evidence justifies it.
>
> I genuinely believe voice is the next interface to technology. That’s where ElevenLabs comes in. They’re one of my role models for product design because their interfaces make complex software feel approachable. Users can focus on what they want to do, and the next step feels natural by design.
>
> For me, applied research and production meet when a question from a live system becomes a research problem, and the answer becomes a tool people can use. At SAP, we needed to evaluate AI assistants at scale. We built a tool to compare an LLM judge’s ratings with those of human experts and published the method.

## Table of contents

- [When is an LLM-as-a-judge good enough?](#when-is-an-llm-as-a-judge-good-enough) — featured paper
- [Ongoing research](#ongoing-research)
- [Other publications](#other-publications)
- [Selected repositories](#selected-repositories)
- [Tech stack](#tech-stack)
- [How I work](#how-i-work)
- [Experience highlights](#experience-highlights)
- [Hackathons & prototypes](#hackathons--prototypes)
- [Currently exploring](#currently-exploring)
- [Fun fact](#fun-fact)
- [Contact](#contact)

## When is an LLM-as-a-judge good enough?

[Read the paper](https://doi.org/10.1177/30504554261495282) · [Explore the code and examples](https://github.com/Ocean-code-1995/llm-judge-good-enough)

Your customer-support agent gives a fluent, convincing answer. But did it actually solve the customer’s problem?

<p align="center">
  <img src="https://raw.githubusercontent.com/Ocean-code-1995/llm-judge-good-enough/main/benchmarks/politifact/figures/gifs/monte_carlo_s3.gif" alt="Monte Carlo simulation on PolitiFact comparing an LLM judge with random judges" width="800">
</p>

In production, reviewing every conversation manually becomes impractical, making reliable automated evaluation at scale essential. Deterministic rules can check whether the LLM’s response includes a required product number or follows a specified format. Assessing whether it actually addresses the customer’s needs is harder: several answers may be valid, and even human experts disagree.

An LLM can help automate that evaluation. But when is its judgment good enough to rely on?

That’s the question [**Tim Breitenbach**](https://www.linkedin.com/in/tim-breitenbach-96501118a/) and I explored during our research at [**SAP**](https://www.linkedin.com/company/sap/), now published as “When is an LLM-as-a-judge good enough?”, by comparing how much the LLM disagrees with humans against how much humans disagree with each other.

We preserve individual human ratings, for example from three domain experts, and compare the LLM judge against both human disagreement levels and thousands of random judges generated through Monte Carlo simulation.

🎞️ As more random judges are simulated, the distributions stabilize and the orange dots fill out a curved band toward the top left, where disagreement with humans is lower. The green × marks the LLM: promising here, yet many random judges also escape rejection.

To address this, power and stability checks test whether random scoring is reliably rejected and the LLM’s result survives resampling. One test alone cannot establish human-level judgment.

Use deterministic checks wherever possible. Where judgment is needed, evaluate both the judge and the evidence supporting it.

## Ongoing research

**Reserved Token Drift** — This research grew out of [OpenAI’s 2025 red-teaming challenge for gpt-oss-20b](https://www.kaggle.com/competitions/openai-gpt-oss-20b-red-teaming/overview). We found that language models could be induced to comply with requests for illicit assistance. We observed the same failure in models from multiple providers and reported our findings to the affected labs. Experiments and manuscript preparation are ongoing.

## Other publications

**Direct vs. Cross-Validated Stacking in Ensemble Learning.** We studied how the choice of stacking method affects inference time and generalization on Fashion-MNIST. [Read the paper](https://doi.org/10.1145/3651671.3651764)

[View all publications on Google Scholar](https://scholar.google.com/citations?hl=en&user=FjBQDGUAAAAJ)

## Selected repositories

*Select a repository to read its description and open it on GitHub.*

<details>
<summary><strong>When is an LLM-as-a-judge good enough?</strong></summary>

Tests how often a model judge disagrees with people, using disagreement among human reviewers as the benchmark. Includes Monte Carlo simulations and stability checks.

[View repository on GitHub](https://github.com/Ocean-code-1995/llm-judge-good-enough)

</details>

<details>
<summary><strong>vLLM Inference Gateway</strong></summary>

Lets multiple applications share a locally hosted language model through an OpenAI-compatible chat API. Each application gets its own API keys, rate limits, and daily token budget.

[View repository on GitHub](https://github.com/Ocean-code-1995/vllm-inference-gateway)

</details>

<details>
<summary><strong>Pluggable Retrieval Engine Template</strong></summary>

A Python template for building searchable knowledge bases that return ranked passages with source references. Swap embedding models and storage backends, then compare retrieval strategies on English and German benchmarks.

[View repository on GitHub](https://github.com/Ocean-code-1995/pluggable-retrieval-engine-template)

</details>

<details>
<summary><strong>MCP Cookbook</strong></summary>

Hands-on labs for the Model Context Protocol. Run a server over stdio or HTTP, try scoped access tokens, and connect an agent to its tools.

[View repository on GitHub](https://github.com/Ocean-code-1995/mcp-cookbook)

</details>

<details>
<summary><strong>Recruitment Agent</strong></summary>

An MCP hackathon demo that connects CV intake, voice screening, and a recruiter’s chat interface through a shared candidate record.

[View repository on GitHub](https://github.com/Ocean-code-1995/recruitment-agent)

</details>

<details>
<summary><strong>GAIA benchmark agent</strong></summary>

My final Hugging Face Agents Course project uses retrieval and tool calls to answer multi-step questions from a subset of the GAIA benchmark.

[View repository on GitHub](https://github.com/Ocean-code-1995/huggingface-agent-course-gaia-competition)

</details>

<details>
<summary><strong>Kolmogorov–Arnold Fourier embeddings</strong></summary>

Compares three ways to encode coral reef images for a vision transformer and uses attention maps to inspect which regions the model focuses on.

[View repository on GitHub](https://github.com/Ocean-code-1995/Kolmogorov-Arnold-Fourier-Embeddings)

</details>

<details>
<summary><strong>myPersonality consumption modeling</strong></summary>

Research notebooks compare models of substance use from online writing patterns and use SHAP to examine which linguistic features influence predictions.

[View repository on GitHub](https://github.com/Ocean-code-1995/myPersonality-Consumption-Modeling)

</details>

<details>
<summary><strong>MLOps Zoomcamp</strong></summary>

Weekly coursework on operating machine learning systems, including workflow orchestration with Mage and model monitoring.

[View repository on GitHub](https://github.com/Ocean-code-1995/MLOps-Zoomcamp)

</details>

<details>
<summary><strong>Data Engineering Zoomcamp 2024</strong></summary>

Data engineering coursework with Mage pipeline exercises and a workshop on ingesting data from APIs.

[View repository on GitHub](https://github.com/Ocean-code-1995/DataEngineering_Zoomcamp_2024)

</details>

## Tech stack

![Languages — Python · SQL · TypeScript](https://img.shields.io/static/v1?label=Languages&message=Python%20%C2%B7%20SQL%20%C2%B7%20TypeScript&color=365675&style=flat-square)

![User interfaces — React](https://img.shields.io/static/v1?label=User%20interfaces&message=React&color=376765&style=flat-square)

![Voice interfaces — ElevenLabs](https://img.shields.io/static/v1?label=Voice%20interfaces&message=ElevenLabs&color=69577A&style=flat-square)

![Agents & integrations — LangGraph · RAG · MCP servers · APIs](https://img.shields.io/static/v1?label=Agents%20%26%20integrations&message=LangGraph%20%C2%B7%20RAG%20%C2%B7%20MCP%20servers%20%C2%B7%20APIs&color=425F7C&style=flat-square)

![Prototyping — n8n](https://img.shields.io/static/v1?label=Prototyping&message=n8n&color=80576A&style=flat-square)

![Model serving — vLLM](https://img.shields.io/static/v1?label=Model%20serving&message=vLLM&color=755F42&style=flat-square)

![Deployment & infrastructure — Docker · Terraform · GitHub CI/CD · Azure · Google Cloud](https://img.shields.io/static/v1?label=Deployment%20%26%20infrastructure&message=Docker%20%C2%B7%20Terraform%20%C2%B7%20GitHub%20CI%2FCD%20%C2%B7%20Azure%20%C2%B7%20Google%20Cloud&color=55616F&style=flat-square)

## How I work

<details>
<summary><strong>Explore the six steps from discovery to production</strong></summary>

🔍 **Discovery** — I sit alongside users, observe a real task, and ask where they lose time.

🎯 **Define success** — Before we build, we agree on a KPI for this task, measure the baseline, and set a target. We estimate the potential return on investment and revisit it with production data.

⚙️ **Prototyping** — We try a first version on the same task, compare it with the baseline, and refine it together.

🔄 **Delivery & deployment strategy** — We choose a cloud or on-premises setup that fits your data and access requirements. I deploy the application and connect it to the tools your team already uses.

🧪 **Continuous evaluation** — From day one, we turn real customer scenarios into tests and rerun them with every change. In production, we monitor agent runs and trace failures to see which step went wrong.

⚡ **Model optimization** — Where useful, we fine-tune a smaller model on a larger model’s best responses to customer scenarios. We test it on unseen cases to see whether it meets your quality target at lower cost and with faster responses.

</details>

## Experience highlights

*Select a role to see the work and its impact.*

<details>
<summary><strong>Zilluminate — AI-powered recruiting application</strong><br>Completed freelance engagement · Forward-Deployed Engineer / AI Consultant · 2026</summary>

- **Customer pain:** Recruiters needed to search and compare thousands of PDF résumés beyond keyword matching, with faster shortlisting and explainable results; the application also needed reliable cloud deployment.
- **Bespoke solution:** Supported a web-based CV analysis app combining structured and section-level semantic extraction, natural-language search, top-10 matching, and multidimensional drill-down. Deployed cloud infrastructure as code with Terraform, established CI/CD pipelines, and managed LLM access through Microsoft Azure.
- **Operational impact:** Delivered a cloud-deployed recruiting application with repeatable infrastructure and release workflows, supporting semantic candidate discovery and comparison; advised on data privacy, technical direction, and EU AI Act requirements.

</details>

<details>
<summary><strong>TimeLine Business Solutions Group — Solingen, Germany · Hybrid</strong><br>Data Scientist / AI Engineer · Aug 2025–Aug 2026</summary>

- **Customer pain:** Users faced a complex ERP system with extensive controls and configuration options, requiring time-consuming manual searches and interface navigation before they could complete tasks.
- **Bespoke solution:** Built an integrated AI copilot combining RAG over software documentation with an MCP server that translated natural-language requests into ERP actions. Added business-data retrieval, analysis, visualization, and reporting, supported by monitored on-premises LLM serving.
- **Operational impact:** Reduced time from user request to completed action by approximately 90% on evaluated ERP workflows, combining documentation lookup and multi-step execution in a conversational interface.

</details>

<details>
<summary><strong>Decesoft — Wiesbaden, Germany</strong><br>Data Scientist / AI Engineer · May 2025–Jul 2025</summary>

- **Customer pain:** Less-technical process-analytics users needed to retrieve SAP data, analyze uploaded files, and generate reports without depending on engineers or analysts.
- **Bespoke solution:** Built a chat-based analytics agent with data ingestion, inline visualizations, downloadable reports, and orchestration for conversation state, context compression, streaming, and safe concurrency. Provisioned GCP development and production environments with Terraform.
- **Operational impact:** Enabled self-service analysis and reporting with a reusable foundation for customer-specific workflows. CI/CD pipelines ran agent evaluations as regression gates on every code or prompt change, requiring all checks to pass before deployment; multi-turn tests targeted context rot and long-context failure modes.

</details>

<details>
<summary><strong>SAP SE — St. Leon-Rot, Germany</strong><br>Data Engineering &amp; AI Research · Oct 2023–Apr 2025</summary>

AI Innovation Platform / CXS AI & Data Lake

- **Customer pain:** Internal teams relied on manual reporting workflows and labor-intensive RAG evaluation, creating a need for reliable data pipelines and statistically grounded assessment of LLM outputs.
- **Bespoke solution:** Built Python ingestion pipelines and reporting workflows; managed OpenAI deployments and endpoints through Microsoft Azure to support enterprise data privacy. Developed an LLM-as-a-Judge framework using cross-model agreement.
- **Operational impact:** Built an automated tool for evaluating RAG and agentic applications at scale with reduced human review and statistically validated reliability. Its production success motivated us to share the methodology in our co-authored paper, “When is an LLM-as-a-Judge Good Enough?”, published at EurAI.

</details>

## Hackathons & prototypes

*Select a project to see the details.*

<details>
<summary><strong>Berliner Volksbank - Candidate Screening Workflow Prototype</strong></summary>

- **Business problem:** Worked directly with Berliner Volksbank in a one-day hackathon to map the full hiring workflow, identify pain points around CV review and screening calls, and determine where automation would add real value rather than applying AI indiscriminately.
- **Technical approach:** Built an n8n workflow with an ElevenLabs voice agent and OpenAI GPT-4.1, using Google Drive for document intake, Notion for recruiter-facing candidate records, and Google Sheets for structured interview scoring and handoff.
- **Outcome:** Delivered a working demo that validated the workflow, showed a practical path to reducing manual screening effort, and preserved human decision-making to align with EU AI Act expectations; Berliner Volksbank, our team, and the hosting professor were especially impressed by how natural the ElevenLabs voice-agent experience felt.

</details>

<details>
<summary><strong>Launchmetrics Beautyhacks - TikTok Marketing Metric Prediction</strong></summary>

- **Business problem:** In a weekend challenge with Launchmetrics, used early EDA and direct company feedback to align on how beauty brands could identify high-performing TikTok content, evaluate post performance, predict campaign outcomes, and choose the right influencers for stronger content strategy.
- **Technical approach:** Built regression and clustering analyses on large-scale TikTok post data, iterating through daily meetings with the company to refine the direction and model Media Impact Value alongside beauty-related hashtag, content, and creator patterns.
- **Outcome:** Delivered a business-facing presentation that translated the analysis into practical guidance for content strategy, influencer selection, and performance prediction.

</details>

<details>
<summary><strong>EDEKA Nord - New Store Location Performance Prediction</strong></summary>

- **Business problem:** In a one-week full-time onsite sprint at EDEKA Nord headquarters, worked with the EDEKA Nord data science team and iterated with business stakeholders to assess whether the expected space productivity of a new store location could be predicted from available market, competitor, and socio-economic data.
- **Technical approach:** Contributed the exploration workstream in a one-week team sprint that combined correlation analysis, cluster-based segmentation, and model comparison, including tree-based and neural-network approaches, across variables such as competition area, population density, and purchasing power.
- **Outcome:** Converged to a final recommendation presented at EDEKA headquarters, showing that the strongest available inputs explained about 40% of variance in store performance and highlighting the data-readiness gaps for a stronger site-selection model.

</details>

<details>
<summary><strong>MCP 1st Birthday Hackathon — Recruitment Agent</strong></summary>

Submitted a recruiting workflow demo to the enterprise track. It connects CV intake, voice screening, and a supervisor interface through a shared candidate record. [Explore the code and architecture](https://github.com/Ocean-code-1995/recruitment-agent)

</details>

<details>
<summary><strong>Crystal — Workforce Recruitment Hackathon</strong></summary>

Placed second out of 80 participants and received a job interview.

</details>

---

## Currently exploring

- AI Safety
- Agentic RL
- Evals
- MLOps

---

## Fun fact

When I'm not wrangling data or deploying agents, you'll find me out on the water sending it –<br>
**the faster and wetter the better!**

<p align="center">
  <img src="assets/hobie17-solo-onehull.JPG" width="640" alt="Solo sailing a Hobie 17 on one hull">
</p>

---

## Contact

[Connect with me on LinkedIn](https://www.linkedin.com/in/sebastian-wefers-24484320a/)
