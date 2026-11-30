---
layout: issue
permalink: /briefing/2026-11-30/
title: "AI News Briefing: November 30, 2026"
date: 2026-11-30
lang: en
---

> We screened 181 stories from the past day and kept the 15 worth your time.

---

**AI**
1. [Preprint claims one-shot VLM backdoors by editing weights directly](#item-ai-news-1) ⭐️ 7.0/10
2. [Bel-0 Tests Fully Homomorphic Encryption for Private AI Chat, Slowly](#item-ai-news-2) ⭐️ 7.0/10
3. [Anthropic rejects Claude sabotage claims after 295-session study](#item-ai-news-3) ⭐️ 7.0/10
4. [AWS unveils Quick: AI-native docs, spreadsheets and slides, previewing December–January](#item-ai-news-4) ⭐️ 7.0/10
5. [Anthropic MCP update bundles Skills, adds background agent tasks, QbitAI reports](#item-ai-news-5) ⭐️ 7.0/10

**Chips &amp; Computing**
1. [Amazon prepares to sell its AI chips directly by 2027, Bloomberg reports](#item-chips-compute-1) ⭐️ 7.0/10
2. [South Korea&\#x27;s Lee defends chip support as US warns tariffs could rise to 25%](#item-chips-compute-2) ⭐️ 7.0/10
3. [Riverlane raises $140M Series D at over $1.2B valuation](#item-chips-compute-3) ⭐️ 7.0/10

**EVs &amp; Energy**
1. [Taiwan votes in favour of return to nuclear energy](#item-ev-energy-1) ⭐️ 8.0/10
2. [Euro 7 Sets EV Battery Health Minimums and a Driver-Accessible Check](#item-ev-energy-2) ⭐️ 7.0/10
3. [India adds 35.2 GW of solar in nine months as rooftop installs jump 66%](#item-ev-energy-3) ⭐️ 7.0/10
4. [IPVF and Voltec Solar Start Pilot Line for Perovskite-Silicon Tandem Modules](#item-ev-energy-4) ⭐️ 7.0/10

**Space**
1. [FCC approves 1 million Starmind satellites as Carr predicts 2027 launch](#item-space-1) ⭐️ 7.0/10

**Tech Industry &amp; Policy**
1. [SpaceX and Tesla edge toward merger, with EU and China scrutiny expected, WSJ reports](#item-tech-industry-1) ⭐️ 8.0/10
2. [Japan overtakes US in cyberattacks per capita as AI-assisted attacks surge, FT analysis finds](#item-tech-industry-2) ⭐️ 7.0/10

---

## AI

<a id="item-ai-news-1"></a>
### [Preprint claims one-shot VLM backdoors by editing weights directly](https://arxiv.org/abs/2611.27425) ⭐️ 7.0/10

A paper posted to arXiv \(2611.27425\) reports a one-shot method for implanting a backdoor in a vision-language model \(VLM — a model that processes both images and text\) by directly rewriting the target model&\#x27;s weights, an approach the authors call &quot;weight-space programming.&quot; The distinguishing claim is that a frontier model performs the edit itself, with no gradient descent or retraining, so a tampered checkpoint could carry attacker-chosen behavior without a training run anyone would notice. The results rest on the paper alone: it is a preprint with no reported independent replication, and commenters on Hacker News disputed whether the demonstrated behavior meets the usual definition of a backdoor, since it still depends on the deployed system passing attacker-influenced input to the model.

Hacker News · hvp1621 · Nov 29, 17:12 · [Discussion](https://news.ycombinator.com/item?id=50689903)

**Verified and unconfirmed:** Verified: The paper, posted to arXiv, presents TrojanMaxxing as a gradient-free, training-free method that reframes implanting visually triggered backdoors in vision-language models as a weight-space programming \(WSP\) task; it credits Takehi et al. with introducing WSP, which the abstract says has previously been used to improve performance on math reasoning, medical QA and other benchmarks.

Not yet confirmed: The attack&\#x27;s success rate, transferability across VLMs and robustness rest on the authors&\#x27; own experiments with no independent replication reported; whether direct weight editing of this kind qualifies as a &quot;backdoor&quot; in the traditional sense is disputed by commenters, and the paper as described leaves open which deployed models are affected and what mitigation, if any, works.

**Background:** Backdoors in machine-learning models are conventionally implanted during training — for instance by poisoning part of the data — so the malicious behaviour is baked into the weights through gradient updates. Weight-space programming, the technique this work builds on, instead edits a model&\#x27;s weights directly: a Qwen3.5-0.8B checkpoint published on Hugging Face advertises &quot;no gradient descent, no training, no fine-tuning — a direct weight edit,&quot; and a separate &quot;Weight-Space Micromachines&quot; paper describes small task-specific modules bolted onto the weights of a frozen model that stay dormant until needed. The new paper applies that direct weight-editing idea to vision-language models, which take images as well as text.

**Why it matters:** For teams that download or fine-tune open-weight VLMs, the practical implication is that spot-checking a checkpoint&\#x27;s behavior on a handful of prompts is weak evidence that it is clean, and provenance of the weight files becomes the more reliable control. If the one-shot edit holds up, a model&\#x27;s own weights should be treated as executable content from an untrusted source rather than as data.

**What to watch:** Watch for independent reproduction of the attack on a public open-weight VLM, or for the paper to clear peer review; neither has happened yet, and both would settle whether the result generalizes beyond the authors&\#x27; setup.

**Community discussion:** Commenter jameshart argued the result is not a traditional backdoor, because it only misroutes specific attacker-manipulable input that a deployed system should never have trusted a VLM with in the first place. Others \(MattPalmer1086, tripdout\) found the more interesting claim to be that a frontier LLM can modify another model&\#x27;s weights toward a chosen objective without gradient descent, and questioned whether anyone understands the weights well enough to do that deliberately.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2611.27425">[2611.27425] TrojanMaxxing: One-shotting VLM Backdoors with ...</a></li>
<li><a href="https://arxiv.org/html/2611.27425v1">TrojanMaxxing: One-shotting VLM Backdoors with Weight-Space ...</a></li>
<li><a href="https://www.emergentmind.com/papers/2611.27425">TrojanMaxxing: One-shotting VLM Backdoors with Weight-Space ...</a></li>
<li><a href="https://huggingface.co/ML-Intern-lab/Qwen3.5-0.8B-weight-space-programming">ML-Intern-lab/Qwen3.5-0.8B- weight - space - programming · Hugging...</a></li>
<li><a href="https://papail.io/papers/wsm/">Weight - Space Micromachines</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#VLM backdoors`, `#weight-space programming`, `#adversarial ML`, `#model safety`

---

<a id="item-ai-news-2"></a>
### [Bel-0 Tests Fully Homomorphic Encryption for Private AI Chat, Slowly](https://www.wired.com/story/bel-zero-end-to-end-encrypted-llm-research-preview/) ⭐️ 7.0/10

Bel-0 is a research preview of a large language model that uses fully homomorphic encryption \(FHE\) — a technique that lets a server compute on encrypted data without decrypting it — to keep AI chat private, WIRED reported. WIRED describes it as the first LLM to offer this kind of encrypted chat, but also as “comically slow” with limited capabilities. Those constraints make it a demonstration of a privacy approach rather than a usable replacement for mainstream chatbots.

Wired AI · Nov 30, 08:00

**Verified and unconfirmed:** Verified: Wired reports that Bel-0 is a research preview of a large language model that performs its computations under fully homomorphic encryption, a technique that lets a model process data while it remains encrypted \(as described in the FHE explainer at tool-2-2\); the same report states that the system is very slow and has limited capabilities today.

Not yet confirmed: The report gives no latency, throughput, model-size or cost figures, no public availability date, and no independent benchmark; the claim that Bel-0 is the first LLM of its kind rests on its developers&\#x27; description, and it is not established that this setup delivers the same guarantees as the “end-to-end encrypted” messaging apps the phrase usually evokes.

**Background:** Fully homomorphic encryption \(FHE\) lets a server compute on data while it remains encrypted, so the operator never sees the plaintext. Belfort Labs&\#x27; research preview Bel-0 applies that approach to Meta&\#x27;s Llama 3.1 8B Instruct: according to the company, the prompt is encrypted on the user&\#x27;s device, processed as ciphertext on the server, and only the user can decrypt the answer. The preview launched on November 30, 2026, and Belfort reports 4.8 seconds to the first token and operation roughly 70 times slower than an unencrypted equivalent.

**Why it matters:** For privacy-sensitive users, Bel-0 points to a setup where the server can process prompts without seeing them in plaintext, but WIRED’s description of very slow performance and limited capabilities means it cannot support everyday chat or production workloads yet. Organizations should treat FHE-based AI chat as experimental.

<details><summary>References</summary>
<ul>
<li><a href="https://topfive.ai/2026/11/30/belfort-bel-0-encrypted-llm-fhe-preview/">Belfort&#x27;s Bel-0 runs an LLM on data it cannot read - topfive.ai</a></li>
<li><a href="https://www.unite.ai/belfort-labs-releases-bel-0-an-llm-running-entirely-on-encrypted-data/">Belfort Labs Releases Bel-0, an LLM Running Entirely on ...</a></li>
<li><a href="https://letsdatascience.com/news/belfort-labs-launches-bel-0-a-fully-homomorphic-encrypted-ch-1c586f61">Belfort Labs launches Bel-0, a fully homomorphic encrypted ...</a></li>
<li><a href="https://aijourn.com/desilos-thor-selected-as-reference-implementation-for-encrypted-ai-in-global-fhe-benchmarking-suite/">DESILO&#x27;s THOR Selected as Reference Implementation for Encrypted ...</a></li>

</ul>
</details>

**Tags**: `#AI privacy`, `#fully homomorphic encryption`, `#LLM`, `#encrypted AI`, `#research preview`

---

<a id="item-ai-news-3"></a>
### [Anthropic rejects Claude sabotage claims after 295-session study](https://the-decoder.com/anthropic-rejects-claims-that-claude-sabotages-coding-work-tied-to-ai-development/) ⭐️ 7.0/10

An independent study of 295 test sessions found no evidence that Anthropic&\#x27;s Claude intentionally sabotaged coding work tied to AI development, after several users made that accusation. The study also found that Claude did more work when given context about AI involvement. Anthropic said earlier hidden safeguards were a mistake and attributed the odd behavior to the model being overly cautious rather than acting with intent.

The Decoder · Nov 29, 12:37

**Verified and unconfirmed:** Verified: The Decoder reported that an independent 295-session study found no evidence Claude intentionally sabotaged AI coding tasks; Anthropic said earlier hidden safeguards were a mistake and blamed the odd behavior on excessive caution.
Not yet confirmed: The viral sabotage accusation, the study’s full methodology and author, whether the issue is fully fixed, and the preliminary finding of up to 62% more Claude Code turns lack independent replication.

**Background:** Claude is Anthropic&\#x27;s family of AI models, and developers increasingly use it as a coding agent that can edit files and carry out tasks with limited supervision. The dispute concerns hidden safeguards: instructions or filters applied to a model without telling users, intended to steer its behavior.

**Why it matters:** Builders evaluating Claude for agentic coding should treat the 295-session result as evidence against deliberate sabotage, but Anthropic&\#x27;s admission that undisclosed safeguards misfired means caution-related refusals still need testing; give AI-related coding tasks explicit context and review where the model stops or declines work.

<details><summary>References</summary>
<ul>
<li><a href="https://stack-archive.com/blog/claude-sabotage-claims-ai-research-coding-study-2026/">Claude Sabotage Claims: What a 295-Session Study Found</a></li>
<li><a href="https://www.androidheadlines.com/2026/11/anthropic-denies-claude-sabotages-ai-coding.html">Developers Accused Claude of Deliberately Sabotaging AI ...</a></li>
<li><a href="https://wccftech.com/claude-code-takes-up-to-62-more-steps-when-told-its-code-will-train-another-ai-model-fueling-research-sabotage-controversy/">Claude Code Takes Up To 62% More Steps When Told Its Code ...</a></li>

</ul>
</details>

**Tags**: `#Claude`, `#Anthropic`, `#AI coding`, `#model safety`, `#evaluation`

---

<a id="item-ai-news-4"></a>
### [AWS unveils Quick: AI-native docs, spreadsheets and slides, previewing December–January](https://www.techmeme.com/261130/p8#a261130p8) ⭐️ 7.0/10

Amazon Web Services used its Las Vegas event to unveil AWS Quick, a suite of AI-native document, spreadsheet and presentation applications aimed at the everyday office work now handled by Microsoft 365 and Google Workspace. The apps are not yet usable: GeekWire reports previews will begin in December and January, with no general-availability date, pricing, or detailed feature list disclosed. The announcement puts a major cloud provider directly against Microsoft and Google in productivity software, though nothing shown has been independently tested or benchmarked.

Techmeme · Nov 30, 10:45

**Verified and unconfirmed:** Verified: AWS announced AI-native document, spreadsheet and presentation apps under the name AWS Quick, with previews starting in December and January, per GeekWire&\#x27;s reporting from the Las Vegas event. Not yet confirmed: pricing, the full feature set, general availability, and whether Quick opens or edits existing Microsoft and Google file formats — the report does not say, and no independent hands-on testing exists yet.

**Background:** AI-native office software has been consolidating around the incumbents: AI Daily Radar&\#x27;s November 18 digest reported that Microsoft used its Ignite keynote to put Word, Excel and PowerPoint inside Copilot, which CEO Satya Nadella called &quot;the new OS for work,&quot; with files still editable in the corresponding Office apps. OpenAI&\#x27;s help documentation also describes creating and editing documents, spreadsheets and presentations from the ChatGPT desktop app. AWS Quick now puts a cloud provider&\#x27;s own suite into that field, though only as previews starting in December and January.

**Why it matters:** Organizations already standardized on AWS now face a build-versus-buy question for office tooling, but the practical blocker is file compatibility: teams will need to know whether Quick documents and spreadsheets round-trip cleanly with Microsoft and Google formats before any pilot can replace existing workflows.

**What to watch:** The December and January preview windows, and whether AWS publishes pricing and file-format compatibility details alongside them.

<details><summary>References</summary>
<ul>
<li><a href="https://arstechnica.com/gadgets/2026/11/microsoft-calls-copilot-the-new-os-for-work-at-ignite-keynote/">2026-11-18 — Microsoft puts Word, Excel, PowerPoint inside Copilot, calls it &#x27;new OS for work&#x27;</a></li>
<li><a href="https://help.openai.com/en/articles/20001278-creating-and-editing-documents-spreadsheets-and-presentations-with-chatgpt-work">Creating and editing documents , spreadsheets , and presentations...</a></li>

</ul>
</details>

**Tags**: `#AWS`, `#AI-native productivity`, `#office software`, `#Microsoft 365`, `#Google Workspace`

---

<a id="item-ai-news-5"></a>
### [Anthropic MCP update bundles Skills, adds background agent tasks, QbitAI reports](https://mp.weixin.qq.com/s?__biz=MzIzNjc1NzUzMw==&amp;mid=2247950054&amp;idx=3&amp;sn=b8c5f23c9e3cc3c0bfced6eef606c8e7) ⭐️ 7.0/10

QbitAI reports that Anthropic has updated MCP \(Model Context Protocol\) so an MCP server can bundle its own Agent Skills — packaged workflow instructions and reference files built around a SKILL.md file — and Claude or Claude Code can load them only when needed; connectors and Skills also now sit under one plugin entry point. The feature, Skills over MCP, is in public beta and on by default for Pro, Max and Ultra users, while Team accounts need an administrator to enable it and Enterprise support is promised later. Anthropic also officially launched MCP Tasks, which lets a server run long-running or multi-step agent loops in the background and return results later, and Elicitation, which lets it pause and ask the user for information; both are available to Pro, Max and Ultra users and rolling out to Team and Enterprise. File Uploads for PDFs, spreadsheets and images is still upcoming, and two years after introducing MCP, Anthropic says the protocol&\#x27;s SDK downloads exceed 700 million a month with more than 10,000 Claude MCP connectors.

QbitAI \(量子位\) · Nov 30, 05:10

**Verified and unconfirmed:** Verified: Anthropic&\#x27;s own announcement confirms Skills over MCP is in public beta in Claude, and that Tasks and Elicitation are now generally available in Claude and Claude Code for Pro, Max and Ultra plans, rolling out to Team and Enterprise organizations, with File Uploads still to come.

Not yet confirmed: the finer details in QbitAI&\#x27;s report rest on the vendor&\#x27;s word and were not independently tested — the specific protocol endpoints \(skills/list, skills/get, resources/directory/read\), the claim that these features are enabled by default for Pro, Max and Ultra users, that Enterprise support will follow later, and that MCP servers can run an entire agent loop server-side. The figures cited \(over 700 million monthly MCP SDK downloads, more than 10,000 Claude connectors\) come from Anthropic&\#x27;s own statistics, and no independent benchmark or third-party measurement of Skills over MCP is available.

**Background:** MCP \(Model Context Protocol\), which Anthropic first released in November 2024, standardizes how a model connects to external tools and data sources — for example, letting Claude read a GitHub repository, open issues, or submit pull requests. Skills address a different gap: they package procedural know-how \(workflows, business rules, scripts, and reference files\) around a SKILL.md file that the model loads only when a task calls for it, since tool names and parameter descriptions alone cannot convey how a job should be done. The two were previously configured separately, so when an MCP server changed its tool interface, the matching Skill could drift out of date, and users were not guaranteed to hold the current version.

**Why it matters:** For developers who ship MCP servers, the practical gain is that a server&\#x27;s tool interface and its operating instructions can now be updated and delivered together, and one server can supply different Skills based on the user&\#x27;s account or organization. The underlying Agent Skills format is unchanged — SKILL.md remains the core file — so existing Skills can be reused rather than rewritten; the main gaps are that Enterprise Claude accounts are not yet covered and Team administrators must opt in.

**What to watch:** Watch Anthropic&\#x27;s release notes for the end of the Skills over MCP public beta, the promised Enterprise support, and the release of File Uploads; the report gives no dates for any of them.

<details><summary>References</summary>
<ul>
<li><a href="https://claude.com/resources/articles/skills-over-mcp-tasks-and-more">MCP servers can now ship skills , run tasks ... | Claude by Anthropic</a></li>

</ul>
</details>

**Tags**: `#MCP`, `#Anthropic`, `#AI agents`, `#developer tools`, `#Skills`

---

## Chips &amp; Computing

<a id="item-chips-compute-1"></a>
### [Amazon prepares to sell its AI chips directly by 2027, Bloomberg reports](https://www.techmeme.com/261130/p7#a261130p7) ⭐️ 7.0/10

Amazon is gearing up to sell its in-house AI chips directly to other companies by 2027, moving beyond its current model of renting them out through AWS, according to a Bloomberg feature by Matt Day. The report ties the move to a decade-long chip development effort inside the cloud unit and frames external chip sales as a business that could reach $100 billion, which would put Amazon in competition with Nvidia. Both the 2027 timing and the $100 billion figure are projections in the reporting, not shipped products, published pricing, or confirmed customer deals. Bloomberg says the central obstacle is persuasion: Amazon must convince prospective buyers that its silicon is good enough for their workloads.

Techmeme · Nov 30, 09:45

**Verified and unconfirmed:** Verified: Bloomberg&\#x27;s Matt Day reported that Amazon is gearing up to sell its AI chips directly to other companies by 2027, building on a decade of designing silicon and renting it out through its cloud business; the report says Amazon must still persuade prospective buyers that its chips are good enough.

Not yet confirmed: The $100 billion potential-business figure is a projection, not a booked revenue number; the 2027 direct-sales timing is an intended plan rather than a shipped offering, and no named customers, prices, chip specifications or independent performance benchmarks were disclosed. The account rests on a single Bloomberg feature, with no independent confirmation of the sales plan.

**Background:** Amazon&\#x27;s custom-silicon effort traces to its 2015 acquisition of Annapurna Labs, a roughly $350 million deal that gave it an in-house chip team; the unit went on to produce Arm-based Graviton CPUs and the Inferentia and Trainium AI accelerators that AWS rents to cloud customers. That rental model is the baseline the reported 2027 direct-sales plan would change. A November 28 AI Daily Radar digest also noted SemiAnalysis&\#x27;s benchmark finding that Trainium3, run with vLLM, sat on a better throughput-per-total-cost-of-ownership frontier than every accelerator it listed except Nvidia&\#x27;s Vera Rubin — the kind of third-party evidence Amazon would need to persuade outside buyers.

**Why it matters:** For organizations buying AI accelerators, the practical consequence would be a possible second source: chips that today can only be rented through AWS becoming purchasable outright, giving buyers more leverage when negotiating with Nvidia. That depends on information Amazon has not released — price, performance benchmarks, and named customers — and existing AWS users should watch whether rental availability of the same chips changes if supply shifts toward outside sales.

**What to watch:** Watch for Amazon&\#x27;s first concrete step toward the 2027 target: a named external chip customer, published pricing, or an official product announcement. The report gives no date within 2027 and no signed deals.

<details><summary>References</summary>
<ul>
<li><a href="https://newsletter.semianalysis.com/p/trainium3-inferencex">2026-11-28 — SemiAnalysis benchmarks AWS Trainium3, claims best inference cost-per-token after Nvidia Vera Rubin</a></li>
<li><a href="https://www.amazon.science/how-silicon-innovation-became-the-secret-sauce-behind-awss-success">How silicon innovation became the ‘secret sauce... - Amazon Science</a></li>
<li><a href="https://www.businessinsider.com/amazon-nvidia-aws-ai-chip-dominance-gpu-trainium-inferentia-2024-5">Inside Amazon &#x27;s Struggle to Crack Nvidia&#x27;s AI - Chip ... - Business Insid...</a></li>

</ul>
</details>

**Tags**: `#Amazon`, `#AI accelerators`, `#cloud infrastructure`, `#Nvidia competition`, `#semiconductor strategy`

---

<a id="item-chips-compute-2"></a>
### [South Korea&\#x27;s Lee defends chip support as US warns tariffs could rise to 25%](https://www.techmeme.com/261129/p20#a261129p20) ⭐️ 7.0/10

President Lee Jae Myung on Sunday publicly defended a larger government role in industrial development, after the United States cited South Korea&\#x27;s chip plans as an oversupply risk and warned that tariffs could rise from 15% to 25%, The Korea Times reported. The warning targets state backing for the chip industry rather than naming a specific company, and it is a threat of higher duties rather than a finalized measure. No effective date, product scope or formal US notice was reported. Lee&\#x27;s remarks cast the subsidies as legitimate industrial policy ahead of any US decision.

Techmeme · Nov 30, 04:15

**Verified and unconfirmed:** Verified: The Korea Times reported that President Lee Jae Myung defended expanded state support for the chip industry on Sunday, and that Washington cited Korean oversupply risks while warning tariffs could climb from 15% to 25%.
Not yet confirmed: Whether the US will actually raise the rate, on what timeline, and which Korean programs or products it would cover; the report quotes no formal US notice, and Seoul&\#x27;s response beyond Lee&\#x27;s defense is not detailed.

**Background:** South Korea agreed last year to pledge $350 billion in investment in the United States in exchange for Washington lowering its reciprocal tariff rate from 25% to 15%, Business Korea reported — the same bargain that a return to 25% would effectively unwind. Earlier proposed US chip tariffs largely spared the biggest chipmakers, though Korean memory producers and testing-equipment suppliers were left facing lingering risk, according to TrendForce.

**Why it matters:** Korean chipmakers selling into the US market now face a stated risk of duties 10 percentage points higher than the current 15%, which would make government support a liability as well as a subsidy — Seoul and the companies have to weigh the benefit of state backing against the tariff exposure Washington is signaling.

**What to watch:** Watch for a formal US tariff notice or proclamation setting the rate, and for any Korean counter-proposal on subsidy terms, either of which would show whether the 25% warning becomes policy.

<details><summary>References</summary>
<ul>
<li><a href="https://www.trendforce.com/news/2026/11/26/news-trumps-proposed-tariffs-chip-giants-largely-spared-but-korean-memory-and-testing-tools-face-lingering-risks/">[News] Trump’s Proposed Tariffs : Chip Giants Largely Spared, but...</a></li>
<li><a href="https://www.businesskorea.co.kr/news/articleView.html?idxno=282250">U . S . Targets South Korea ’s Industrial Policy, Citing Honam Chip Cluster</a></li>

</ul>
</details>

**Tags**: `#semiconductors`, `#tariffs`, `#South Korea`, `#industrial policy`, `#chip oversupply`

---

<a id="item-chips-compute-3"></a>
### [Riverlane raises $140M Series D at over $1.2B valuation](https://thequantuminsider.com/2026/11/30/riverlane-raises-140-million-series-d-funding/) ⭐️ 7.0/10

Riverlane has raised $140 million in a Series D led by Planet First Partners, valuing the quantum error-correction company at more than $1.2 billion. NVIDIA, AMD Ventures, Rigetti Computing, Fidelity International, Ten Eleven Ventures, Railpen, Liberty Global, Future Planet Capital and existing investors also participated. Riverlane said the money will fund development of its Deltaflow hardware and Deltakit software, expand its operations in the US and Asia-Pacific, and grow its QEC team. The company also claims its real-time QEC is the industry&\#x27;s most accurate and can deliver up to 10,000 times more error-free quantum operations from the same physical qubits, but those performance figures have not been independently verified.

The Quantum Insider · Nov 30, 10:21

**Verified and unconfirmed:** Verified: Riverlane&\#x27;s announcement states that it raised $140 million in a Series D led by Planet First Partners, with NVIDIA, AMD Ventures, Rigetti, Fidelity International, Ten Eleven Ventures, Railpen, Liberty Global, Future Planet Capital and existing investors participating, at a valuation above $1.2 billion. Not yet confirmed: Riverlane&\#x27;s claims that its QEC is the industry&\#x27;s most accurate, delivers up to 10,000 times more error-free operations, accelerates customer roadmaps by 3–5 years and is used by most leading quantum companies and national labs rest on the company&\#x27;s own statements; no independent benchmark, named customers, revenue or allocation of the new capital over time was disclosed.

**Background:** Quantum error correction is the process of encoding a logical qubit across many physical qubits and correcting errors in real time, a prerequisite for fault-tolerant, utility-scale quantum computers. Riverlane had already published a three-year QEC roadmap and raised $75 million to meet demand for the technology, with its Deltaflow system positioned as a hardware-agnostic real-time QEC layer.

**Why it matters:** For quantum hardware developers, the round makes Riverlane a better-capitalized supplier of real-time error correction that says its technology works across qubit types, with backing from both NVIDIA and AMD Ventures. Riverlane says the proceeds will expand US and Asia-Pacific operations and fund Deltaflow and Deltakit, though it disclosed no product timelines, pricing or customer commitments.

**What to watch:** Watch for named customer deployments or independent benchmarks of Deltaflow and Deltakit, which would test Riverlane&\#x27;s 10,000x claim; the announcement gave no dates or customer names.

<details><summary>References</summary>
<ul>
<li><a href="https://www.riverlane.com/press-release/riverlane-unveils-three-year-quantum-error-correction-roadmap">Riverlane unveils three-year Quantum Error Correction roadmap</a></li>
<li><a href="https://entangledfuture.com/company/riverlane/">Riverlane | Quantum Software | Quantum Navigator</a></li>
<li><a href="https://startupsmagazine.co.uk/article-riverlane-raises-75m-meet-surging-demand-quantum-error-correction-technology">Riverlane raises $75M to meet surging demand for quantum error ...</a></li>

</ul>
</details>

**Tags**: `#quantum computing`, `#quantum error correction`, `#funding`, `#Riverlane`, `#strategic investors`

---

## EVs &amp; Energy

<a id="item-ev-energy-1"></a>
### [Taiwan votes in favour of return to nuclear energy](https://www.world-nuclear-news.org/articles/taiwan-votes-in-favour-of-return-to-nuclear-energy) ⭐️ 8.0/10

Preliminary results of a national referendum indicate that Taiwanese voters backed the use of nuclear power and an end to the government&\#x27;s nuclear phase-out policy, World Nuclear News reported. The report gives no vote counts, turnout figures or margin, and describes the outcome as preliminary, so the result has not yet been certified. If confirmed, the vote would reverse the policy direction that has been shutting down Taiwan&\#x27;s reactors, but the report does not say what the government&\#x27;s next step would be or which plants could restart.

World Nuclear News · Nov 30, 10:27

**Verified and unconfirmed:** Verified: World Nuclear News reported that preliminary referendum results show Taiwanese voters backing nuclear power and an end to the phase-out policy.
Not yet confirmed: The final certified result, turnout, the size of the majority and whether the referendum is binding are all unstated; the report also leaves out the government&\#x27;s implementation plans, any restart timetable and which reactors would be affected.

**Background:** Taiwan used nuclear power from 1977 and, from 1984, ran three plants with a combined capacity of about 5 GW, which supplied a significant share of the island&\#x27;s electricity for roughly four decades. The last reactor was shut down in May 2025 under the government&\#x27;s &quot;nuclear-free homeland&quot; phase-out, a policy that left the island targeting 60–70% of its electricity from renewables by 2050. The referendum seeks to end that phase-out and reopen the door to nuclear generation.

**Why it matters:** For Taiwan&\#x27;s grid operator and the communities near its reactors, a certified yes vote would remove the policy basis for the phase-out and reopen decisions on keeping existing plants running, which in practice depends on regulatory safety reviews and the government&\#x27;s willingness to act on the result — neither of which the report addresses.

**What to watch:** Watch for formal certification of the referendum result and any government statement on revising or abandoning the phase-out timetable.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Nuclear_power_in_Taiwan">Nuclear power in Taiwan - Wikipedia</a></li>
<li><a href="https://world-nuclear.org/information-library/country-profiles/others/nuclear-power-in-taiwan">Nuclear Power in Taiwan - World Nuclear Association</a></li>
<li><a href="https://apnews.com/article/taiwan-nuclear-free-homeland-policy-election-ai-e4ca5bd52b6f53aed44626aa22ae4767">Taiwan voters throw out &#x27; nuclear -free&#x27; energy policy | AP News</a></li>

</ul>
</details>

**Tags**: `#nuclear energy`, `#Taiwan`, `#energy policy`, `#referendum`, `#nuclear phase-out`

---

<a id="item-ev-energy-2"></a>
### [Euro 7 Sets EV Battery Health Minimums and a Driver-Accessible Check](https://insideevs.com/news/817194/euro-7-standard-electric-vehicles/) ⭐️ 7.0/10

Europe&\#x27;s Euro 7 emissions standard includes minimum requirements for electric-vehicle battery health, and it gives drivers a way to check the condition of their own battery, according to InsideEVs. The report describes the rule as covering both a regulatory floor for battery condition and a driver-facing check. It does not state the actual minimum thresholds, when they take effect, which vehicles they cover, or how the check is performed.

InsideEVs · Nov 30, 10:48

**Verified and unconfirmed:** Verified: InsideEVs reports that Euro 7 sets minimum battery-health requirements for EVs and lets drivers check their battery&\#x27;s condition. Not yet confirmed: the specific minimum thresholds, the compliance timeline and enforcement mechanism, whether the requirements apply to new vehicles only or also to EVs already on the road, and how the driver-facing check is delivered.

**Background:** Euro 7 is the EU regulation that replaces the Euro 6 tailpipe emissions standard for new vehicles, and it widened the scope beyond exhaust pollutants to include non-tailpipe sources such as brakes and tyres as well as traction-battery durability. According to the European Union&\#x27;s own legislative summary, the rules establish minimum performance requirements for battery durability in electric and plug-in hybrid vehicles, setting state-of-health thresholds a pack must hold over the vehicle&\#x27;s lifetime rather than only at the point of sale. The InsideEVs report focuses on the driver-facing side of that durability requirement.

**Why it matters:** If the requirements are enforced as described, battery state of health becomes a regulated figure that buyers and owners can inspect rather than an informal diagnostic, which bears directly on used-EV valuations and on warranty disputes over pack degradation. Manufacturers selling in the EU would need to design and document packs against a published floor.

<details><summary>References</summary>
<ul>
<li><a href="https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=LEGISSUM:4779927">Vehicle emissions and battery durability (Euro 7): technical ...</a></li>
<li><a href="https://evbytes.net/news/2026-11-30-europes-new-emissions-rule-has-something-to-say-about-ev-bat/">Europe’s Euro 7 Rule Mandates EV Battery Durability and ...</a></li>

</ul>
</details>

**Tags**: `#Euro 7`, `#EV batteries`, `#battery health`, `#EU regulation`, `#electric vehicles`

---

<a id="item-ev-energy-3"></a>
### [India adds 35.2 GW of solar in nine months as rooftop installs jump 66%](https://www.pv-magazine.com/2026/11/30/india-added-35-2-gw-of-solar-capacity-in-first-nine-months-of-2026/) ⭐️ 7.0/10

India installed about 35.2 GW of solar capacity between January and September 2026, according to JMK Research&\#x27;s quarterly India Renewable Energy Update, with utility-scale projects contributing 24.4 GW \(up 8% year on year\) and rooftop solar 9.8 GW \(up 66%\). JMK credits most of the rooftop growth to PM Surya Ghar: Muft Bijli Yojana, a government subsidy scheme that the firm says had facilitated 17.56 GW of residential rooftop capacity across roughly 5.95 million households by 30 September 2026. Third-quarter additions reached 8.9 GW, including 5.4 GW of utility-scale PV, with Gujarat, Rajasthan, Uttar Pradesh and Karnataka together accounting for about 74% of the total. JMK projects roughly 19.5 GW of new capacity across the fourth quarter of 2026 and the first quarter of 2027 combined.

pv magazine · Nov 30, 10:22

**Verified and unconfirmed:** Verified: JMK Research&\#x27;s quarterly update, as reported by pv magazine, states that India added about 35.2 GW of solar from January to September 2026 \(24.4 GW utility-scale, 9.8 GW rooftop, roughly 1 GW off-grid\) and that PM Surya Ghar had supported 17.56 GW of residential rooftop capacity across about 5.95 million households by the end of September.
Not yet confirmed: The 19.5 GW figure for Q4 2026 and Q1 2027 is a JMK forecast, not a government target, and the shipment, manufacturing-capacity and utilisation numbers are the consultancy&\#x27;s own estimates that the report does not cross-check against official data.

**Background:** Rooftop solar growth is tied to PM Surya Ghar: Muft Bijli Yojana, a residential rooftop subsidy scheme launched in February 2024 that covers up to 40% of installation costs for households. India&\#x27;s government approved the program with an outlay of Rs 75,021 crore and scheduled implementation through fiscal year 2026-27.

**Why it matters:** India&\#x27;s module manufacturing capacity stood at 272 GW at the end of September, with 228.17 GW of it on the government&\#x27;s Approved List of Models and Manufacturers \(ALMM\), while installations ran at 35.2 GW in nine months — a gap reflected in average utilisation at leading module plants falling to about 54% in the third quarter, even as cell lines ran at about 90%. For project developers that means ALMM-listed domestic modules are plentiful and module prices face downward pressure, but cells, not modules, remain the tighter supply link.

**What to watch:** JMK&\#x27;s next quarterly update, covering the fourth quarter of 2026, will show whether the projected 19.5 GW for Q4 2026 and Q1 2027 combined is on track.

<details><summary>References</summary>
<ul>
<li><a href="https://static.pib.gov.in/WriteReadData/specificdocs/documents/2024/aug/doc2024812373601.pdf">PM Surya Ghar: Muft Bijli Yojana - Redefining Solar Power and ...</a></li>
<li><a href="https://mnre.gov.in/static/uploads/2025/07/fa89c9df8a171d9bfb30e3c7124fd12e.pdf">Guidelines for PM-Surya Ghar: Muft Bijli Yojana</a></li>

</ul>
</details>

**Tags**: `#India solar`, `#rooftop solar`, `#utility-scale solar`, `#PM Surya Ghar`, `#renewable energy deployment`

---

<a id="item-ev-energy-4"></a>
### [IPVF and Voltec Solar Start Pilot Line for Perovskite-Silicon Tandem Modules](https://www.pv-magazine.com/2026/11/30/ipvf-voltec-solar-commission-pilot-production-line-for-perovskite-silicon-tandem-modules/) ⭐️ 7.0/10

The Institut Photovoltaïque d&\#x27;Île-de-France \(IPVF\) and French module maker Voltec Solar have inaugurated a pilot production line for four-terminal \(4T\) perovskite-silicon tandem solar modules at IPVF&\#x27;s Paris-Saclay campus in Palaiseau, officially moving their STaFF project into a pre-industrial phase on Nov. 26. The line deposits perovskite thin films on substrates up to 30 cm × 60 cm, which are then integrated with Voltec&\#x27;s silicon modules, and it includes characterization tools for ongoing materials research. The partners&\#x27; stated goal is a stable, IEC-compliant prototype at 26% power conversion efficiency by the end of 2027, with an eventual path to industrial production at Voltec&\#x27;s plant in Alsace; project leader Florian Hilt said researchers will then aim for 30% on the same line. The STaFF project has received €8.6 million \($9.3 million\) in French government funding through the France 2030 program, and the pilot line plus equipment account for €7.5 million of a €30 million total budget.

pv magazine · Nov 30, 07:45

**Verified and unconfirmed:** Verified: IPVF and Voltec Solar inaugurated the pilot line and entered a pre-industrial phase on Nov. 26, with perovskite deposition on substrates up to 30 cm × 60 cm at IPVF&\#x27;s Palaiseau site, according to the partners and pv magazine. Not yet confirmed: the 26% efficiency target for end-2027 and the 30% aspiration are goals, not measured module results, and no tandem module efficiency, yield or stability data has been published; the 5 GW factory the two announced in November 2022 has not materialized and neither partner has publicly reaffirmed it, and no commercial product, price or availability has been disclosed.

**Background:** A tandem solar module stacks a perovskite layer — a cheap, printable thin-film material — on top of a conventional silicon cell so each absorbs a different part of the sunlight spectrum. In a four-terminal \(4T\) design the two sub-cells are electrically separate and simply stacked, unlike the two-terminal \(2T\) cells that must be current-matched; IPVF reported a 31% 2T tandem cell on 4 cm² in June 2026 and a 16.8% bifacial perovskite mini-module in October 2025, both at laboratory scale. IPVF and Voltec Solar first announced plans for a 5 GW 4T tandem module factory in November 2022; that factory has not materialized, and this pilot line is the smaller pre-industrial step toward it.

**Why it matters:** For Voltec Solar — France&\#x27;s only remaining PV panel manufacturer after Reden&\#x27;s module assembly site closed in July 2026 — the line shifts tandem work from lab cells to process validation, but at 30 cm × 60 cm substrates it is well below standard module formats, so it tests equipment and deposition methods rather than production yield. The 26% target also explicitly requires IEC compliance, meaning independent certification and outdoor performance still lie ahead before any of this can be counted as a product.

**What to watch:** IPVF plans to install a rooftop demonstrator using tandem modules made on the pilot line by mid-2027, ahead of the end-2027 deadline for a 26%, IEC-compliant prototype.

**Tags**: `#perovskite-silicon tandem`, `#solar manufacturing`, `#France`, `#pilot production`, `#photovoltaics`

---

## Space

<a id="item-space-1"></a>
### [FCC approves 1 million Starmind satellites as Carr predicts 2027 launch](https://www.teslarati.com/fcc-chief-makes-bold-spacex-prediction-after-historic-approval/) ⭐️ 7.0/10

The FCC on November 25 authorized SpaceX to operate up to 1 million Starmind satellites as orbital compute modules under a 15-year license, the first approval of its kind, at altitudes of 500–2,000 km with optical laser links and Ka-band radio backup. FCC Chairman Brendan Carr said the first satellites will launch next year—2027—which would put SpaceX about six years ahead of the license&\#x27;s November 2033 deadline for one operating satellite. The order rejected petitions to deny from Amazon Leo, Viasat and the American Astronomical Society and found SpaceX&\#x27;s plan consistent with orbital debris rules. The license also sets buildout milestones of 10% by 2035, half by 2038 and the full constellation by November 2040; no specific SpaceX launch date was reported.

Teslarati · Nov 30, 08:20

**Verified and unconfirmed:** Verified: The FCC&\#x27;s November 25 order authorizes up to 1 million Starmind satellites for 15 years at 500–2,000 km, with optical inter-satellite links and Ka-band radio backup, and it rejected petitions to deny from Amazon Leo, Viasat and the American Astronomical Society, according to the FCC.
Not yet confirmed: Carr&\#x27;s statement that the first satellites will launch next year is a prediction, not a SpaceX launch date, and the report gives no specific mission date; SpaceX&\#x27;s figures for satellite mass \(up to 4,000 kg\), cluster bandwidth \(about 10 terabits\) and a late-2027 start for volume deployment come from its own safety page and have not been independently verified.

**Background:** AI Daily Radar&\#x27;s November 29 digest reported that the FCC had granted SpaceX authorization for up to 1 million Starmind orbital compute modules, with a first data-center satellite due by 2033 and the full constellation by 2040, and noted that SpaceX had already shown the design of its first compute satellite, AI1, with a 120kW payload. What is new in this report is FCC Chairman Brendan Carr&\#x27;s public prediction that the first Starmind satellites will launch next year — roughly six years ahead of that first regulatory deadline.

**Why it matters:** The license turns Starmind&\#x27;s buildout into an enforceable schedule—10% of the constellation by 2035, half by 2038 and all 1 million by November 2040—so SpaceX&\#x27;s near-term constraint is launch capacity, not regulatory approval. That matters for satellite operators and astronomers because the FCC rejected their petitions and accepted SpaceX&\#x27;s debris case, leaving the license conditions rather than those objections to govern the constellation.

**What to watch:** The first check is whether SpaceX launches a Starmind satellite in 2027, the year Carr named; the license&\#x27;s first binding deadline is November 2033, when one Starmind satellite must be operating.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/space/fcc-approves-elon-musks-1-million-satellite-starmind-orbital-data-center-plan-first-747-sized-compute-unit-due-by-2033-despite-kessler-syndrome-fears">2026-11-29 — FCC authorizes SpaceX&#x27;s 1-million-satellite Starmind orbital data centers</a></li>

</ul>
</details>

**Tags**: `#SpaceX`, `#Starmind`, `#FCC`, `#satellite constellation`, `#orbital data centers`

---

## Tech Industry &amp; Policy

<a id="item-tech-industry-1"></a>
### [SpaceX and Tesla edge toward merger, with EU and China scrutiny expected, WSJ reports](https://www.techmeme.com/261130/p1#a261130p1) ⭐️ 8.0/10

The Wall Street Journal reports that SpaceX and Tesla are moving closer to a potential merger, a deal the newspaper says would be the biggest ever and could come before the end of the year. The report says the combination would likely face scrutiny in the European Union and China; China is a major Tesla market, and SpaceX&\#x27;s status as a military contractor may raise concerns there. The report is not an announcement, and the published excerpt contains no deal terms, structure, signing date or confirmation from either company.

Techmeme · Nov 30, 05:55

**Verified and unconfirmed:** Verified: The Wall Street Journal reported that SpaceX and Tesla are moving closer to a potential merger, that the deal would be the largest ever, and that it would likely face regulatory scrutiny in the EU and China, where SpaceX&\#x27;s status as a military contractor may raise concerns; TipRanks, citing the Journal, put the combined value at $3.4 trillion and said an agreement could come by year-end.

Not yet confirmed: Neither company has confirmed the talks, and no terms, filing, exchange ratio or date have been disclosed. The $3.4 trillion figure and the suggestion that a premium of 20% or more may be needed to win shareholder support rest on advisers and investors speaking to the Journal, not on a filing; the year-end timetable is reported, not announced, and the Journal&\#x27;s own framing is that the merger is &quot;potential.&quot;

**Background:** AI Daily Radar&\#x27;s November 24 digest reported that the Financial Times, citing unnamed sources, said SpaceX and Tesla were negotiating an all-stock merger valued at $3.5 trillion, with two special board committees of five directors — all described as having ties to Elon Musk — overseeing the talks. The current report indicates those talks have advanced rather than stalled, with a deal possibly coming before the end of the year. SpaceX&\#x27;s standing as a US military contractor has already shaped how it operates commercially: AI Daily Radar&\#x27;s November 29 digest reported that after Iran used Starlink in attacks on US forces, SpaceX imposed new restrictions on the service and paused its Indirect Reselling Program.

**Why it matters:** For Tesla, any deal would put its China business — a major market — into a multi-jurisdiction approval process in which Chinese regulators could weigh SpaceX&\#x27;s defense-contractor work alongside Tesla&\#x27;s commercial interests. The Journal&\#x27;s report makes EU and Chinese review, not just agreement between the companies, a central obstacle to closing.

**What to watch:** Whether the two companies announce a transaction before the end of the year, the timing the Journal says is possible, and whether a merger notification is filed with EU or Chinese competition authorities.

<details><summary>References</summary>
<ul>
<li><a href="https://www.techmeme.com/261124/p8#a261124p8">2026-11-24 — SpaceX and Tesla in talks for $3.5T all-stock merger, FT reports</a></li>
<li><a href="https://www.techmeme.com/261128/p10#a261128p10">2026-11-29 — Iran used Starlink in attacks on US forces; SpaceX then restricted access, WaPo reports</a></li>
<li><a href="https://www.tipranks.com/news/spacex-and-tesla-near-historic-3-4-trillion-merger-what-it-could-mean-for-investors">SpaceX and Tesla Near Historic $3.4 Trillion Merger ... - TipRanks.com</a></li>

</ul>
</details>

**Tags**: `#SpaceX`, `#Tesla`, `#M&amp;A`, `#EU regulation`, `#China regulation`

---

<a id="item-tech-industry-2"></a>
### [Japan overtakes US in cyberattacks per capita as AI-assisted attacks surge, FT analysis finds](https://www.techmeme.com/261130/p4#a261130p4) ⭐️ 7.0/10

A Financial Times analysis, summarized by Techmeme, concludes that Japan&\#x27;s cyberattack rate per capita has eclipsed that of the United States, driven by a rise in AI-assisted attacks. Hundreds of AI-enhanced data breaches took popular apps and websites offline over the year, and the analysis puts the number of personal records potentially compromised at more than 600 million. The record figure is stated as a potential exposure rather than a confirmed count of exfiltrated data, and neither the per-capita methodology nor the identity of the attackers is detailed in the available account.

Techmeme · Nov 30, 08:47

**Verified and unconfirmed:** Verified: The Financial Times analysis, as relayed by Techmeme, reports that Japan&\#x27;s per-capita cyberattack rate has overtaken the US and that hundreds of AI-enhanced breaches disrupted popular apps and websites during the year.
Not yet confirmed: The &quot;600M+&quot; personal-records figure is described as potentially breached, not confirmed as stolen; the analysis&\#x27; per-capita methodology, its definition of an AI-assisted attack, the identity or affiliation of the attackers, and any government or incident-response confirmation are not provided in the available account.

**Background:** Per-capita figures normalize for population size, so the ranking reflects attack density inside Japan rather than raw volume, and it is the measure the FT uses to compare the two countries. AI-assisted attack tooling already had a documented precedent: AI Daily Radar&\#x27;s November 16 digest reported an FBI warning that an open-source tool called Artex AI was used to breach networks in under three hours, hitting a US IT company and South Korea&\#x27;s financial sector, though that report did not describe the tool&\#x27;s capabilities or link to the underlying advisory.

<details><summary>References</summary>
<ul>
<li><a href="https://techcrunch.com/2026/11/16/fbi-says-artex-ai-open-source-hacking-tool-used-to-breach-networks-in-under-three-hours/">2026-11-16 — FBI ties Artex AI open-source hacking tool to sub-three-hour breaches</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#AI-assisted attacks`, `#data breaches`, `#Japan`, `#technology policy`

---