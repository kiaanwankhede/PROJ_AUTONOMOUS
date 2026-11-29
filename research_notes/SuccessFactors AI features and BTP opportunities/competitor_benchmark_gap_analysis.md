# Competitor AI benchmark and SuccessFactors AI gap analysis (state as of 29 Nov 2026)

Reading notes for the report writer. Every claim carries a date and a source tag.
- **[V]**: vendor-published (press release, blog or product page). This is a marketing claim, not independently verified.
- **[I]**: independent third party (trade press or analyst). It may still pass on vendor statements.
- **[I+]**: independent source that tested or criticised the claims, or reports evidence from customers.
- **GA** means the source says "generally available". **"Available now"** is the vendor's own wording, with GA not independently confirmed. **EA** means early access, early adopter, beta or preview.

SuccessFactors itself is catalogued by other researchers. It appears here only to confirm parity or gaps.

---

## Q1. What AI capabilities (generative, predictive, agentic) do competing HCM suites and AI-native HR tools offer as of Nov 2026, and which are GA vs preview? (Output 1: catalogue)

### Takeaway
By November 2026 every major HCM suite has moved from GenAI assistants to agentic models, branded as "autopilots", "command centers" or "agentic applications". Even so, most late-2026 launches are early access or phased into 2027: Workday Rising (Oct 2026), Oracle's Claw apps (Sept–Oct 2026), Dayforce's Agentic HCM Platform (Oct 2026) and SAP Connect (Oct 2026). The most mature GA agent sets are in three areas: (1) recruiting and frontline hiring, (2) employee self-service and HR service deflection, and (3) payroll anomaly detection. AI-native specialists (Eightfold, HireVue, Phenom, Visier, Leena AI) remain ahead in AI interviewing, sourcing and people-analytics Q&A. Consolidation is fast: Workday bought Paradox and Sana, ServiceNow bought Moveworks, Dayforce is buying Ribbon AI, HireVue bought Hireguide technology, and SAP is buying TechWolf.

### Cited Findings

#### Workday (Illuminate, agents, Agent System of Record, acquisitions)
- **Event:** Rising 2026 was held 12–15 Oct 2026 in Las Vegas, themed "Agentic HR and Agentic Finance" [V] — [Workday newsroom, 21 Jul 2026](https://newsroom.workday.com/2026-07-21-Workday-Announces-Rising-2026-Where-Agentic-HR-and-Agentic-Finance-Take-Center-Stage-October-12-15-in-Las-Vegas)
- **GA per independent review (17 Oct 2026) [I+]:**
  - Already GA: Recruiting, Talent Mobility, Frontline, Payroll, BP Optimize and Self-Service Agents, plus the **Agent System of Record (ASOR)**.
  - Reached GA on 13 Oct 2026: Agent-Ready Tools, Developer Agent, Custom Agents, Agent Harness and Workday Data Cloud.
  - Decision Intelligence is "available".
  - Source: [UC Today, "Workday Rising Verdict", 17 Oct 2026](https://uctoday.com/workday-rising-verdict-the-latest-promises-tested)
- **Early access, preview or later (Oct 2026):**
  - Talent Acquisition "autopilot" is EA, with GA planned for early 2027.
  - Work Intelligence (breaks jobs into tasks and maps tasks to skills) is EA.
  - The Claude integration is EA. Sana Concierge (AI-native HR/IT service delivery) is EA. Sana Coach (performance, feedback, sentiment and leadership coaching) is EA.
  - Job Architecture and Performance Management Agents are "Early Adopter". Agent Passport is EA. Case Agent is "Coming Soon".
  - Payroll, deployment and accountant autopilots reach early adopters in 2027. Candidate Profile is expected in early 2027.
  - Fuller Sana experiences in Gemini Enterprise, Microsoft Copilot, Teams and Slack are planned for later in 2026.
  - Sources: [UC Today, 17 Oct 2026](https://uctoday.com/workday-rising-verdict-the-latest-promises-tested) [I+]; [Workday Rising 2026 product blog, Oct 2026](https://www.workday.com/content/blog/en-us/posts/2026/10/rising-product-announcements.html) [V]
- **Workday's own caveat (Oct 2026):** "Some of the capabilities mentioned in this blog will be generally available at a later date" [V] — [Workday blog](https://www.workday.com/content/blog/en-us/posts/2026/10/rising-product-announcements.html)
- **Current HR agent roster on Workday's public agents page (undated; no status labels) [V]:**
  - Talent Acquisition Agent: "sources and grades candidates, schedules interviews, and rediscovers past and contingent talent", with the hiring decision left to recruiters.
  - Workforce Management Agent: recommends schedule changes before coverage gaps form, handles bulk time actions and shift swaps, and flags cost and compliance impact.
  - Payroll Agent: works from inputs to pay and catches issues before payday.
  - Organizational Development Agent: models org changes in a sandbox and cleans job profiles, families and grades.
  - Decision Intelligence for HR: what-if scenarios, with changes submitted through approval chains.
  - Also Self-Service Agent, Sana, Sana Concierge and Sana Coach.
  - Source: [Workday AI agents page](https://community-content.workday.com/en-us/public/learn/resources/workday-ai-agents.html)
- **Earlier named agents:**
  - 11 Feb 2025: ASOR announced with new role-based agents including Payroll Agent and Policy Agent. Succession and Talent Mobility agents were listed as previously announced [V] — [Workday newsroom, 11 Feb 2025](https://newsroom.workday.com/2025-02-11-The-Next-Generation-of-Workforce-Management-is-Here-Workday-Unveils-New-Agent-System-of-Record)
  - 19 May 2025: Contract Intelligence and Contract Negotiation agents GA; Self-Service Agent "GA by end of 2025" [V] — [Workday newsroom, 19 May 2025](https://newsroom.workday.com/2025-05-19-Workday-Unveils-Next-Generation-of-Illuminate-Agents-to-Transform-HR-and-Finance-Operations?asPDF=1)
- **Paradox (closed 1 Oct 2025):**
  - Conversational AI ("Olivia") for frontline and high-volume hiring. It runs chat and video interviews and handles scheduling, screening and onboarding.
  - "The Workday Paradox Candidate Experience Agent is available for purchase now". Workday pairs it with HiredScore and Workday Recruiting.
  - Sources: [Workday newsroom, 1 Oct 2025](https://newsroom.workday.com/2025-10-01-Workday-Completes-Acquisition-of-Paradox) [V]. A price of about $1.0B in cash comes from a SEC filing at signing, while other outlets say terms were undisclosed [I] — [Staffing Industry Analysts](https://www.staffingindustry.com/editorial/it-staffing-report/workday-completes-acquisition-of-conversational-ai-firm-paradox)
- **Sana (closed 4 Nov 2025):** an agentic enterprise AI search and learning company [V] — [Workday newsroom, 4 Nov 2025](https://newsroom.workday.com/2025-11-04-Workday-Completes-Acquisition-of-Sana). Price about $1.1B; Workday also acquired Flowise (low-code agent builder) in Aug 2025 [I] — [Computer Weekly](https://www.computerweekly.com/blog/CW-Developer-Network/Workday-acquires-agentic-AI-search-learning-specialist-Sana)
- **Pipedream:** acquisition agreement signed (3,000+ connectors for agents). Closing was not confirmed in the sources found [I] — [IT Brief](https://itbrief.com.au/story/workday-expands-ai-capabilities-with-sana-integration-pipedream-deal)
- **Rising 2026 deals (Oct 2026) [V]:** definitive agreement to acquire C1.ai (agentic identity for people and agents), still pending; a planned acquisition of Honeydew (AI governance); and an Anthropic partnership pairing Claude with Sana agents via MCP — [Workday blog](https://www.workday.com/content/blog/en-us/posts/2026/10/rising-product-announcements.html)
- **Independent critique (Oct 2026) [I+]:**
  - Headline claims are unnamed: 95% of frontline hiring automated, 70% faster time-to-hire, 90% less shift-change time and 75% fewer time-entry errors.
  - Fewer than 900 customers bought an agent in the past year, and about 300 had signed up for Flex Credits by Q2.
  - Workday's own UAE research found 3.6 hours a week saved, but 3.4 of those hours went on correcting or rewriting AI output.
  - An Analyst Day demo showed an unofficial MCP connection bypassing an approval step.
  - Source: [UC Today](https://uctoday.com/workday-rising-verdict-the-latest-promises-tested)

#### Oracle Fusion Cloud HCM (role-based agents, AI Agent Studio, agentic applications, Fusion Claw)
- **Sept 2025:** Fusion HCM had more than 100 AI agents, including 13 new ones [I] — [SiliconANGLE, 16 Sept 2025](https://siliconangle.com/2025/09/16/oracle-expands-fusion-hcm-13-new-ai-agents-hr-automation/)
  - Examples: Job Discovery Agent (skills-based internal role matching), Interview Management Agent (scheduling logistics), Team Goals Assistant, Learning Tutor Agent (course advice, including third-party courses), Payroll Run Analyst (flags pay anomalies and possible causes) and Positions Assistant (backfill or new-position checks against policy and budget).
  - Most agents need RAG or fine-tuning to match internal policies.
- **AI Agent Studio (20 Mar 2025):** launched "at no additional cost" for Fusion customers [V] — [Oracle press release](https://www.oracle.com/news/announcement/oracle-introduces-ai-agent-studio-2025-03-20/). Custom agents that use non-standard models may incur utilisation costs [V] — [Oracle Fusion Insider blog](https://blogs.oracle.com/fusioninsider/2-ways-you-can-adopt-ai-agents-in-fusion-apps)
- **Eight Fusion Agentic Applications for HR (9 Apr 2026), "available now" [V]:**
  - Career Advancement Command Center, Contract Compliance Workspace, Hiring Workspace for Store Managers, Manager Concierge Workspace, My Help Workspace, Team Learning Workspace, Team Talent Calibration and Review Workspace, and Workforce Operations Command Center.
  - All are built on AI Agent Studio, with an "Agentic Applications Builder" for building and running agents, including partner and external ones.
  - Source: [Oracle press release, 9 Apr 2026](https://www.oracle.com/news/announcement/oracle-introduces-fusion-agentic-applications-for-hr-2026-04-09/). The page blocked direct fetch, so this detail comes from search snippets of the release.
- **Fusion Claw (Sept–Oct 2026):**
  - A governed agentic execution runtime. Reports say 25 Claw-powered agentic apps across Fusion are "available now".
  - One example is a workforce staffing agent. It weighs qualifications, availability, labour rules and cost targets, proposes schedules and reopens the plan when someone calls in sick.
  - Oracle "did not provide measured cost savings or evidence of how the applications perform in production" [I] — [SiliconANGLE, 29 Sept 2026](https://siliconangle.com/?p=848522)
  - Oracle's AI World release (dated 26 Oct 2026) also cites 25 Claw-powered apps, plus **Fusion Companion** and **Fusion Agentic Home**. The Companion works through AI tools such as ChatGPT [V] — [Oracle, 26 Oct 2026](https://www.oracle.com/sg/news/announcement/ai-world-oracle-advances-outcome-driven-ai-across-fusion-applications-2026-10-26/)
  - *Date conflict:* SiliconANGLE dates the Claw launch 29 Sept 2026, while Oracle's AI World release is dated 26 Oct 2026.
- **Claw-powered HR apps (20–21 Oct 2026, HR Tech, Las Vegas):**
  - Seven apps: Workforce Orchestration, Positions Command Center, Candidate Sourcing, Recruiting Command Center, Workforce Compensation (weighs budgets, guidelines and "equity considerations"), Payroll Command Center (reviews data, imports, timecards and retros) and Payroll Activity Workspace (period-over-period variances).
  - They carry out "human-approved actions", and customers can configure the level of autonomy.
  - No availability or pricing was given in this coverage [I] — [ERP Today, 22 Oct 2026](https://erp.today/oracle-brings-claw-powered-agentic-applications-to-hr-and-payroll/); primary: [Oracle press release, 20 Oct 2026](https://www.oracle.com/news/announcement/oracle-introduces-claw-powered-fusion-agentic-applications-for-hr-2026-10-20/)
- **Partner AI interviewing:** Eightfold's AI Interviewer was integrated with Oracle Fusion Cloud Recruiting on 7 May 2026 [V] — [Eightfold](https://eightfold.ai/company/press/press-releases/eightfold-ai-announces-integration-of-agentic-interviewing-with-oracle-fusion-cloud-recruiting/)

#### UKG (Bryte AI and agents)
- **Bryte AI for employee help (4 Nov 2025):** helps employees find help and information [V] — [UKG newsroom](https://www.ukg.com/company/newsroom/ukg-bryte-ai-revolutionizes-how-employees-find-help-and-information). There is also a separate release on Bryte AI agents for the UKG Pro HCM suite [V] — [UKG newsroom](https://www.ukg.com/company/newsroom/ukg-unveils-bryte-ai-agents-and-capabilities-transform-employee-experiences-ukg-pro-hcm-suite)
- **Bryte payroll agents (2026):** UKG Pro agents spot payroll errors and anomalies. UKG Ready agents let employees review pay data and set up direct deposit. This follows a collaboration that connects Bryte agents to ServiceNow's AI Agent Fabric [V] — [UKG newsroom](https://www.ukg.com/company/newsroom/ukg-launches-next-generation-payroll-ai-agents-unlock-productivity-efficiency-and-elevated-employee-engagement)
- **Quarterly release (27 Aug 2026):** Bryte Voice (voice actions through Siri or Google Assistant), AI-powered high-volume recruiting and payroll error detection. UKG research claims payroll errors cost "up to 4% of annual revenue" [V; page blocked to fetch, detail from search snippet] — [UKG newsroom](https://www.ukg.com/company/newsroom/ukg-deepens-workforce-operating-platform-ai-built-help-chros-improve-frontline-work)
- **Google Cloud:** chosen as UKG's primary AI and data provider (Gemini models, BigQuery). Integrations were expected in 2026 [V] — [UKG newsroom](https://www.ukg.com/company/newsroom/ukg-and-google-cloud-partner-transform-work-agentic-ai-tens-millions-users)
- **Nucleus analyst-day note (June 2026):** People Fabric is the data foundation and Bryte the intelligence layer. Winners "won't be defined by how many agents they deliver" [I] — [Nucleus Research](https://nucleusresearch.com/wp-content/uploads/2026/06/26107-UKG-Spring-Global-Analyst-Day-2026-updates.pdf)
- **Headless strategy (2026):** Constellation covers UKG's headless platform strategy; an analyst frames 2026 as a "battle of agentic frameworks" for frontline work [I] — [Constellation Research](https://www.constellationr.com/insights/news/ukg-outlines-headless-platform-strategy)

#### Dayforce
- **AI agent portfolio (7 Oct 2025):** a people analytics agent was to follow in 2026, and Dayforce AI Workspace was to be available to new customers from 2026 [V] — [Dayforce newsroom](https://www.dayforce.com/who-we-are/newsroom/dayforce-introduces-new-dayforce-ai-agents-to-accelerate-how-work-gets-done)
- **Agentic HCM Platform (Discover, 27 Oct 2026):**
  - Core pieces: Ask Dayforce (conversational), Dayforce AI Agents ("select capabilities available now", more through 2027), Dayforce Bots (customer-built monitors and automations), Dayforce Build (no-code apps and bots), Marketplace and Build Academy, and Dayforce Deploy (AI-assisted implementation; select capabilities available now).
  - Agentic recruiting: AI sourcing, rediscovery, voice and video interviews, and candidate insights through Ribbon AI.
  - Talent and operations: conversational learning agents, AI-enhanced performance, a Command Center for Frontline Operations (recruiting, onboarding, scheduling and time), Contingent Workforce Management, strategic workforce planning scenarios comparing people and AI agents, and a Forms Agent.
  - Dayforce in Claude is in beta, with GA in 2027.
  - "Availability and timing vary by capability and are subject to change" [V] — [Dayforce release via FinancialContent, 27 Oct 2026](https://www.financialcontent.com/article/gnwcq-2026-10-27-dayforce-unveils-the-agentic-hcm-platform)
- **Ribbon AI:** Dayforce agreed to acquire Ribbon AI and will integrate it into the agentic Talent experience [I] — [IT Brief](https://itbrief.com.au/story/dayforce-launches-agentic-hcm-platform-with-native-ai)
- **Microsoft:** expanded partnership that embeds agents through Copilot Studio [I] — [RTTNews](https://www.rttnews.com/3580389/dayforce-expands-microsoft-partnership-to-embed-ai-agents-into-everyday-workflows.aspx)

#### ADP (Lyric, ADP Assist)
- **ADP Assist agents (28 Jan 2026) [V]:**
  - Payroll agents audit variances and suggest remediations under human oversight.
  - Tax registration agents flag missing or incomplete state and local tax IDs.
  - HR agents carry out talent actions from natural-language requests.
  - Analytics agents build dashboards and presentation-ready reports.
  - ADP claims payroll agents save an average of about 30 minutes per payroll (vendor claim).
  - Source: [ADP media center](https://mediacenter.adp.com/2026-01-28-ADP-R-Accelerates-AI-Leadership-with-Launch-of-New-AI-Agents-Designed-to-Solve-Workforce-Challenges)
- **Global Payroll variance agent (13 Apr 2026):** rollout to mid-market clients in more territories planned for mid-2026 [V] — [ADP UK](https://uk.adp.com/about-adp/press-centre/adp-integrates-new-ai-agent--to-elevate-global-payroll-accuracy-and-efficiency.aspx)
- **ADP Assist for API Central (21 Jul 2026):** natural-language API development across Workforce Now, Lyric and Vantage [V] — [ADP](https://mediacenter.adp.com/adp-api-central-just-got-smarter)
- **Lyric HCM (2026):** runs payroll in more than 140 countries and incorporates ADP Assist agents [V] — [ADP](https://mediacenter.adp.com/adp-lyric-hcm-named-2026-enterprise-hcm-leader-by-nucleus-research)
- **AWS (8 Sept 2026):** agents are built on Amazon Bedrock AgentCore [V] — [AWS press](https://press.aboutamazon.com/aws/2026/9/adp-partners-with-aws-to-accelerate-ai-powered-innovation-in-human-capital-management)
- **MCP:** ADP has expanded MCP integrations [I] — [National CIO Review](https://nationalcioreview.com/?p=81497)

#### ServiceNow HR Service Delivery (Now Assist, AI agents, Moveworks)
- **Knowledge 2026, "Autonomous HR" (5 May 2026) [V]:**
  - HRBP experience (natural-language talent analytics, autonomous workflow orchestration) "arrives in Q3 2026".
  - Next-generation manager experience (proactive recommendations, a 1:1 conversation assistant, in-workflow hiring, conversational policy questions, approvals and escalations) "will begin rolling out in H2 2026".
  - ServiceNow Otto is introduced as the AI experience.
  - Partner integrations: Josh Bersin Company's Galileo, Findem (via MCP) and Phenom.
  - Source: [ServiceNow press release](https://newsroom.servicenow.com/press-releases/details/2026/Autonomous-HR-AI-That-Elevates-Every-Role/default.aspx)
- **Productivity Assistants for HRSD (2026):** includes a new Hiring Assistant inside EmployeeWorks, plus "Autonomous Workforce" AI specialists for HR, legal, finance and procurement [V] — [ServiceNow Knowledge 2026 HR highlights](https://www.servicenow.com/workflow/hr/knowledge-2026-highlights-hr-leaders.html); [Hiring Assistant release](https://newsroom.servicenow.com/press-releases/details/2026/ServiceNow-adds-Hiring-Assistant-to-a-suite-of-Productivity-Assistants-for-HR-leaders-and-managers-/default.aspx)
- **Customer claims (2026, self-reported) [V]:** AI agents generate notes for 14,000 HR incidents a month; HR productivity is up 21%; Robinhood deflects 70% of employee requests using HRSD, ITSM and Moveworks — [ServiceNow](https://www.servicenow.com/workflow/hr/knowledge-2026-highlights-hr-leaders.html)
- **Moveworks:** acquisition completed 15 Dec 2025, citing 5.5 million employee users and about 250 mutual customers [V] — [ServiceNow newsroom](https://newsroom.servicenow.com/press-releases/details/2025/ServiceNow-completes-acquisition-of-Moveworks/default.aspx)
- **Phenom (10 Jun 2026):** Phenom's hiring agents run inside the ServiceNow AI Platform, including Otto. Intake, JD generation, sourcing and screening are covered [V] — [Business Wire](https://www.businesswire.com/news/home/20260610841935/en/Phenom-Partners-with-ServiceNow-to-Introduce-AI-Hiring-Agents)
- **Analyst caution (2026):** HR's foremost concern with agents is legal, compliance and regulatory risk. Nucleus' Evelyn McMullen: HR teams "need to ask whether they should deploy the agent, rather than whether they can" [I] — [TechTarget](https://www.techtarget.com/enterprise-software/news/366642974/ServiceNow-AI-push-exposes-different-priorities-in-HR-and-IT)

#### Microsoft (M365 Copilot Employee Self-Service agent, Viva)
- **Employee Self-Service (ESS) agent GA (Ignite, Nov 2025) [V]:**
  - Covers HR and IT scenarios, with Microsoft-built connectors for **Workday, ServiceNow and SAP SuccessFactors**.
  - Can hand off to a Workday agent for complex tasks such as composing a peer review or updating goals.
  - Access needs a M365 Copilot licence, or Copilot Credits through Copilot Chat.
  - Source: [Microsoft Tech Community GA post](https://techcommunity.microsoft.com/t5/microsoft-365-copilot-blog/announcing-general-availability-of-the-employee-self-service/ba-p/4469413)
- **Internal results:** Microsoft's Inside Track posts cite HR ticket deflections in the hundreds of thousands (400,000 and 600,000 are quoted) at Microsoft itself. These are vendor self-reported [V] — [Microsoft Inside Track](https://www.microsoft.com/insidetrack/blog/deploying-the-employee-self-service-agent-our-blueprint-for-enterprise-scale-success)
- **Known-issues page:** lists an updated multi-agent hub experience (May 2026) [V] — [Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-365/copilot/employee-self-service/known-issues-limitations)
- **Copilot in Viva Glint [V]:** comment summarisation is GA, handling up to 8,000 comments in up to 10 topics and respecting confidentiality thresholds — [Microsoft Learn FAQ](https://learn.microsoft.com/en-us/viva/glint/setup/copilot-faqs). A "Copilot Results Summarization" preview combining scores with comments was in private preview in early Nov 2026 — [Viva Glint News to Know, Oct 2026](https://techcommunity.microsoft.com/blog/viva_glint_blog/news-to-know-%E2%80%93-volume-3-edition-11-october-2026/4567238)
- **Ignite 2026 (17–20 Nov 2026):** Microsoft IQ as the context layer, Copilot as a "work orchestration system", and Copilot Workspaces for frontier testers. No HR-specific Ignite 2026 announcements were found [I] — [Constellation Research](https://www.constellationr.com/insights/news/ignite-2026-microsoft-makes-case-be-your-work-operating-system-intelligence-layer)
- **Ecosystem:** Gloat's agent was published in the Microsoft Agent Store on 27 Apr 2026 [V] — [Business Wire](https://www.businesswire.com/news/home/20260427809347/en/). Workday plans Sana inside M365 Copilot and Teams (later 2026) [V] — [Workday blog](https://www.workday.com/content/blog/en-us/posts/2026/10/rising-product-announcements.html)

#### AI-native specialists
- **Eightfold:**
  - AI Interviewer launched Oct 2025 for high-volume screening [V] — [Eightfold](https://eightfold.ai/company/press/press-releases/eightfold-ai-launches-ai-interviewer-to-deliver-faster-and-more-equitable-hiring/)
  - Apr 2026: AI Interview Companion (supports human-led interviews) plus functional and coding interview types [V] — [Eightfold](https://eightfold.ai/company/press/press-releases/eightfold-ai-expands-talent-agents-across-the-full-interview-journey-introducing-ai-interview-companion-and-new-interview-capabilities/)
  - Mid-2026: Candidate Agent (part of "Talent Agents 2.0") handles candidate questions and scheduling and is available now; Avatar (a digital-human interviewer) and 360 Interview come in a later release [I] — [IT Brief](https://itbrief.com.au/story/eightfold-launches-candidate-agent-for-hiring-chats)
  - Recruiter Agent for "always-on high-volume hiring" [V] — [Eightfold](https://eightfold.ai/company/press/press-releases/eightfold-ai-launches-recruiter-agent-built-for-hyper-personalized-always-on-high-volume-hiring/)
- **Phenom:**
  - IAMPHENOM (Mar 2026) launched **WorkOps** ("Work Operations System"), an expanded agent portfolio and an Orchestration Engine that governs agents in real time [V] — [Phenom](https://www.phenom.com/press-release/phenom-ai-agents-work-operations)
  - WorkOps "business impact results" in Aug 2026 [V] — [Las Vegas Sun/PR](https://lasvegassun.com/news/2026/aug/04/phenom-workops-moves-enterprises-to-multi-agent-so/)
  - Analyst summary of IAMPHENOM [I] — [Nucleus](https://nucleusresearch.com/research/single/iamphenom-2026-announcements/)
- **Beamery:**
  - "Ray" agentic workforce consultant, covering skills-gap hiring, automation potential and redeployment [V] — [Beamery](https://beamery.com/platform/agentic-workforce-consultant/)
  - Task Intelligence launched 29 Jul 2025 [V] — [Business Wire](https://www.businesswire.com/news/home/20250729377534/en/Beamery-Launches-First-to-Market-Task-Intelligence-to-Lead-AI-Era-Workforce-Transformation)
  - Beamery's own Jan 2026 docs label "Ray for Sourcing" beta and many agentic features "planned" [V] — [Beamery support](https://support.beamery.com/hc/en-us/articles/40360654119185-Understanding-Artificial-Intelligence-in-Beamery)
  - An independent index notes quote-only pricing, 4–9 month implementations and no MCP server [I] — [AI Agent Index](https://theaiagentindex.com/agents/beamery)
- **Paradox:** now Workday (see above).
- **HireVue:**
  - Acquired Hireguide technology in Mar 2026 [V] — [HireVue](https://www.hirevue.com/press-release/hirevue-acquires-hireguide-technology-to-accelerate-agentic-ai-hiring)
  - Launched AI Interviewer on 18 Jun 2026: two-way voice interviews 24/7, rubric scoring, explanations, audit trails and candidate consent. It claims 180M assessments and 5–10X ROI, which are unverified [V] — [HireVue](https://www.hirevue.com/press-release/hirevue-launches-ai-interviewer)
- **Gloat:**
  - Agentic HR Platform powered by "Loomra" (a workforce context engine), launched 31 Mar–2 Apr 2026, with agents running inside Copilot, Teams, Slack and Google Chat [V] — [Business Wire](https://www.businesswire.com/news/home/20260331249744/en/Gloat-Introduces-Agentic-HR-The-End-of-Reactive-HR)
  - Josh Bersin lists agents for Workforce Redeployment, Career Development, Internal Talent Sourcing, Succession Planning, and Learning & Reskilling [I] — [Josh Bersin, Mar 2026](https://joshbersin.com/2026/03/gloat-enters-the-crowded-war-for-ai-agents-in-hr/)
  - CB Insights, citing Globes, reported 20% layoffs in Mar 2026 amid some non-renewals. This is secondhand and unconfirmed [I] — [CB Insights](https://www.cbinsights.com/company/workey)
- **Visier:**
  - Vee "Workforce Insights Agent". Diagnostics capabilities, which explain the "why" behind metrics, entered **early access** in Oct 2026 at HR Tech [V] — [TechIntelPro](https://techintelpro.com/news/hr/ai/visier-launches-vee-diagnostics-at-hrtech-2026-bringing-data-rigor)
  - MCP connector (late 2025) bundled with Vee "at no additional license cost" [V] — [SHRM vendor directory](https://vendordirectory.shrm.org/company/918865/news/3720648/visier-launches-mcp-for-ai-agents-delivering-governed-people-data-across-the-enterprise)
- **Lattice:**
  - AI Agent for HR launched Mar 2025 [V] — [Lattice](https://lattice.com/blog/press-release-lattice-debuts-ai-agent-for-hr-as-hris-customer-growth-surges-250)
  - 2026 additions: AI agent in 1:1s, evidence-based review drafts and voice input [V] — [Lattice Spring/Summer 2026 release](https://lattice.com/blog/lattice-spring-summer-2026-product-release)
  - HR helpdesk agent answers from HR documentation [V] — [Lattice AI agent](https://lattice.com/products/ai-agent)
- **Leena AI:** positions itself as the "agentic layer" on top of SuccessFactors, with 30+ SuccessFactors templates. It claims 70%+ of HR tickets auto-resolved (self-reported) [V] — [Leena AI](https://leena.ai/agentic-ai-sap-successfactors); listed as an SAP partner — [SAP partner page](https://www.sap.com/products/hcm/partners/leena-ai-inc-hr-service-delivery.html)
- **Moveworks:** now ServiceNow (closed 15 Dec 2025) [V] — [ServiceNow](https://newsroom.servicenow.com/press-releases/details/2025/ServiceNow-completes-acquisition-of-Moveworks/default.aspx)

### Inferences
- **Agentic labels hide uneven maturity.** In late 2026 the GA lists are dominated by single-task agents (self-service, recruiting, payroll variance). The multi-step "autopilot" or "command center" layers (Workday TA autopilot, Oracle Claw apps, Dayforce agents, SAP connected agents) are mostly EA or 2027. The only independent check found (UC Today on Workday) shows low agent purchase uptake and unnamed results, so treat vendor ROI figures with caution.
- **A "front door" contest is under way:**
  - Workday Sana and Sana Concierge.
  - ServiceNow Otto, EmployeeWorks and Moveworks.
  - Ask Dayforce.
  - Oracle Fusion Companion.
  - Microsoft ESS agent and Copilot.
  - SAP Joule and Joule Work.
- **External AI assistants are becoming delivery channels.** Workday is going into Claude, Copilot and Gemini; Dayforce into Claude; Oracle into ChatGPT; Gloat into Copilot; Visier and ADP through MCP. For SuccessFactors, interoperability (the ESS connector, A2A and MCP) is therefore a competitive requirement, not an extra.
- **Acquisitions point to where suites felt weakest:**
  - Conversational frontline hiring: Workday bought Paradox.
  - AI interviewing: Dayforce is buying Ribbon; HireVue bought Hireguide technology.
  - Employee service front door: ServiceNow bought Moveworks.
  - Learning and knowledge: Workday bought Sana.
  - Work-based skills inference: SAP is buying TechWolf.

### Gaps
- **UKG Aspire 2026:** no announcements found. GA status of UKG Bryte agents was not independently verified, and the UKG pages blocked direct fetch.
- **Oracle HR availability:** the GA status and region availability of the seven Oct 2026 Claw HR apps were not stated in independent coverage. The Claw launch date also conflicts between sources (29 Sept vs 26 Oct 2026).
- **Workday Succession and Policy Agents:** current status was not found. Neither appears on Workday's current agent page, so they may have been folded into Talent Acquisition, Self-Service or Sana.
- **Microsoft Ignite 2026:** no HR-specific announcements (ESS agent updates, Viva) found. The Book of News was not reviewed.
- **Eightfold "AI Recruiting Teammate" (reportedly Nov 2026):** surfaced only in a search summary with no source URL, so it is excluded.
- **ADP Lyric:** GA vs pilot status of individual ADP Assist agents is not stated in sources.
- **Not researched:** SeekOut, Textio, Culture Amp, Qualtrics, Findem and AI role-play specialists.

---

## Q2. Gap matrix: which AI capabilities do two or more major competitors offer as GA that SuccessFactors does not offer natively? (Output 2 + Key Question 1)

### Takeaway
As of Nov 2026, the clearest native gaps are capabilities that at least two major competitors offer as GA (or "available now") while SuccessFactors offers nothing, or only announced or EA items:
- conversational high-volume or frontline hiring;
- automated interview scheduling;
- AI workforce-planning and position or scenario agents.

Partial gaps, where SuccessFactors has announced items or competitor evidence is thinner, are AI interviewing, learning tutors and content generation, time and shift-scheduling agents, onboarding agents, AI employee listening and sentiment, and compliance agents.

SAP has announced most of these. They include Recruiting, Onboarding and Time Assistants, AI workforce planning, AI org modelling, the Workforce Upskilling Assistant and benefits support. However, as of Nov 2026 they either carried no GA date or sat in Early Adopter Care for Q4 2026 to Q1 2027. So the gap is largely about *timing and depth*, not a missing roadmap. The exception is AI interviewing and employee listening, where no native SuccessFactors item was found.

### Cited Findings

#### Legend for the matrix
- **GA**: the source says GA.
- **AN**: vendor says "available now" or "launched"; GA not independently confirmed.
- **EA**: early access, early adopter, beta or preview.
- **PL**: announced or planned (date if known).
- **PT**: via partner or integration only.
- **—**: nothing found in this research. This shows absence of evidence, not evidence of absence.
- **?**: status conflicting or unconfirmed.
- Bracketed codes are source keys, resolved in the list below the matrix.

#### Gap matrix (status as of Nov 2026)

| Capability area | SAP SuccessFactors | Workday | Oracle HCM | UKG | Dayforce | ADP | ServiceNow HRSD | Microsoft | AI-native specialists |
|---|---|---|---|---|---|---|---|---|---|
| **Recruiting: AI sourcing and candidate rediscovery** | PL: Recruiting Assistant "candidate matching" (May 2026, no GA date) [SF2]; SmartRecruiters AI in 1H 2026 [SF3]; rediscovery — | GA: Recruiting Agent [WD2]; EA: Talent Acquisition Agent sources and rediscovers past and contingent talent, GA early 2027 [WD2][WD3] | AN: Candidate Sourcing (Claw, Oct 2026) [OR3] | — | PL: AI sourcing and rediscovery via Ribbon AI (Oct 2026) [DF1] | — | PT: Phenom sourcing agents (Jun 2026) [PH3]; Findem MCP [SN1] | — | Eightfold Recruiter Agent [EF5]; Phenom [PH1]; Beamery Ray for Sourcing (beta) [BM2]; Gloat internal sourcing [GL2] |
| **Recruiting: AI screening and ranking** | ?: SmartRecruiters ("leader in hiring with AI agents" per Bersin, Oct 2025) [SF4]; Recruiting Assistant PL [SF2] | GA: HiredScore grading and Recruiting Agent [WD2][WD4] | AN: Recruiting Command Center (Oct 2026) [OR3]; PT: Eightfold [EF3] | — | PL: candidate insights (Ribbon) [DF1] | — | PT: Phenom screening [PH3] | — | Eightfold [EF1]; HireVue rubric scoring [HV1]; Phenom [PH1] |
| **Recruiting: AI interviewing (async, chat or voice)** | — (no native AI interviewer found) | GA: Paradox chat and video interviews (purchasable since Oct 2025) [WD4] | PT: Eightfold AI Interviewer (May 2026) [EF3] | — | PL: voice and video interviews via Ribbon AI [DF1][DF3] | — | — | — | HireVue voice AI Interviewer (Jun 2026) [HV1]; Eightfold AI Interviewer (Oct 2025) and Companion (Apr 2026) [EF1][EF2] |
| **Recruiting: interview scheduling automation** | PL: Recruiting Assistant "through interview coordination" (May 2026) [SF2] | GA: Paradox scheduling [WD4]; EA: TA Agent schedules interviews [WD3] | AN: Interview Management Agent (Sept 2025) [OR2] | — | — | — | — | — | Eightfold Candidate Agent (available mid-2026) [EF4] |
| **Recruiting: conversational high-volume hiring** | Weak: Bersin says Paradox is "more advanced in high-volume hiring" (Oct 2025) [SF4] | GA: Paradox and Frontline Agent [WD2][WD4] | AN: Hiring Workspace for Store Managers (Apr 2026) [OR1] | AN: AI-powered high-volume recruiting (Aug 2026) [UK1] | PL: Frontline Ops Command Center [DF1] | — | — | — | Eightfold Recruiter Agent [EF5]; Phenom [PH1] |
| **Recruiting: offer and contract document generation** | — | — (Contracts Agent is finance) [WD3] | AN: Contract Compliance Workspace (compliance, not generation) [OR1] | — | PL: Dayforce Build generates documents; Forms Agent [DF1] | — | — | — | not researched |
| **Onboarding agents** | PL: Onboarding Assistant (May 2026) [SF2] | GA: Paradox handles onboarding (frontline) [WD4] | — | — | PL: Frontline Command Center (onboarding) [DF1] | — | AN: HRSD with AI agents (customer-reported onboarding CSAT gain) [SN2] | — | Phenom WorkOps (hiring to onboarding) [PH2]; Leena AI [LN1] |
| **HR policy Q&A and case deflection** | ?: HR Service Agent (GA expected May 2026) [SF1]; HR Service Assistant PL [SF2]; Galileo content in Joule [SF4] | GA: Self-Service Agent [WD2]; EA: Sana Concierge [WD1] | AN: My Help Workspace (Apr 2026) [OR1] | AN: Bryte help and info (Nov 2025) [UK3] | PL: Ask Dayforce [DF1] | AN: ADP Assist HR agents [AD1] | GA: Moveworks (customer 70% deflection claim) [SN2][SN4]; Now Assist HR status not re-verified | GA: ESS agent (Nov 2025) [MS1] | Leena AI [LN1]; Lattice HR helpdesk [LT2] |
| **HR case management (AI-assisted)** | PL: SAP Enterprise Service Management (announced Oct 2025) [SF4]; HR Service Agent raises tickets [SF1] | PL: Case Agent "Coming Soon" [WD2] | — | PT: Bryte connected to ServiceNow AI Agent Fabric [UK2] | — | — | GA: HRSD with AI agents (incident notes claim) [SN2] | PT: ESS routes to ServiceNow [MS1] | Leena AI [LN1] |
| **Employee self-service agents (transactional)** | GA: Joule ("80% of core functionality" accessible, SAP claim, Oct 2025) [SF4]; Payroll Agent explains pay [SF1] | GA: Self-Service Agent [WD2] | AN: Fusion Companion and Agentic Home (Oct 2026) [OR6] | AN: Bryte; Bryte Voice (Aug 2026); employee payroll agents [UK1][UK2] | PL: Ask Dayforce, Forms Agent [DF1] | AN: ADP Assist [AD1] | AN: EmployeeWorks [SN2]; GA: Moveworks (5.5M employee users) [SN4] | GA: ESS agent [MS1] | Leena AI [LN1]; Moveworks [SN4] |
| **Manager copilots (1:1 prep, team insights)** | GA (partial): Performance and Goals Agent (GA Nov 2025) [SF1] | EA: Sana Coach [WD1]; Performance Management Agent (early adopter) [WD2] | AN: Manager Concierge Workspace (Apr 2026); Team Goals Assistant (Sept 2025) [OR1][OR2] | — | — | — | PL: 1:1 conversation assistant (H2 2026) [SN1] | GA (partial): Copilot in Viva Glint for managers [MS3] | Lattice AI agent in 1:1s (2026) [LT1] |
| **Performance review drafting** | GA: AI-assisted writing; Performance and Goals Agent [SF11][SF1] | ?: ESS hands off to Workday agent to compose peer reviews [MS1]; Performance agent EA [WD2] | AN: Team Talent Calibration and Review Workspace (Apr 2026) [OR1] | — | PL: AI-enhanced performance [DF1] | — | — | — | Lattice evidence-based review drafts [LT1] |
| **Calibration bias detection** | GA (phased): Calibration Equity Agent [SF7] | — | AN: Calibration and Review Workspace (bias detection not specified) [OR1] | — | — | — | — | — | — |
| **AI coaching and role-play** | PL: Workforce Upskilling Assistant (May 2026) [SF2]; ?: Career and Talent Development Agent [SF1]; role-play — | EA: Sana Coach [WD1] | AN: Career Advancement Command Center (Apr 2026) [OR1] | — | PL: conversational learning agents [DF1] | — | PL: 1:1 development assistant (H2 2026) [SN1] | — | Lattice coaching in 1:1s [LT1]; Gloat career agent [GL2] |
| **Learning content generation and AI tutors** | GA: Intelligent Q&A in Learning (1H 2026) [SF3]; AI skill tagging (needs AI Units) [SF9]; PL: content creation and micro-learning [SF2]; WalkMe Learning Arc (Oct 2026) [SF5] | GA (standalone): Sana learning platform, acquired Nov 2025 [WD5][WD7] | AN: Learning Tutor Agent (Sept 2025); Team Learning Workspace (Apr 2026) [OR2][OR1] | — | PL: learning agents [DF1] | — | — | — | Gloat Learning and Reskilling agent [GL2] |
| **Skills inference and skills-gap analysis** | GA: Talent Intelligence Hub; skill inference in CPM and Learning [SF8][SF9]; IDC Leader (Nov 2025) [SF12]; TechWolf pending (Oct 2026) [SF5] | EA: Work Intelligence (tasks to skills) [WD1][WD2] | AN: Job Discovery Agent (skills-based) [OR2] | — | PL: SWP skills comparison [DF1] | — | — | — | Beamery Task Intelligence [BM3]; Gloat Loomra [GL1]; Eightfold [EF1] |
| **Internal mobility and talent marketplace** | ?: Career and Talent Development Agent (GA expected May 2026) [SF1] | GA: Talent Mobility Agent [WD2] | AN: Job Discovery Agent; Career Advancement Command Center [OR2][OR1] | — | — | — | — | — | Gloat redeployment and internal sourcing [GL2] |
| **Succession recommendations** | ?: Career and Talent Development Agent "automates succession planning" (GA expected May 2026) [SF1] | ?: Succession Agent (2024–25 announcement; status not found) [WD6] | — | — | — | — | — | — | Gloat Succession Planning agent [GL2] |
| **Compensation recommendations and pay equity** | GA (partial): person insights for compensation discussions [SF10]; pay-transparency insights in People Intelligence (1H 2026; not labelled AI) [SF3] | — | AN: Workforce Compensation with "equity considerations" (Oct 2026) [OR3] | — | — | — | — | — | — |
| **Attrition and flight-risk prediction** | ?: People Intelligence covers retention (needs SAP Business Data Cloud) [SF1][SF4] | — | — | — | — | — | — | — | Visier Vee, plus diagnostics in EA (Oct 2026) [VS1] |
| **Workforce planning and scenario modelling** | EA or PL: workforce planning in SAP Enterprise Planning (May 2026) [SF2]; Connect items in Early Adopter Care Q4 2026 to Q1 2027 [SF5] | GA: Decision Intelligence (what-if) [WD2][WD3]; EA: Work Intelligence [WD2] | AN: Workforce Orchestration (Claw); Workforce Ops Command Center; Positions Assistant [OR3][OR1][OR2] | — | PL: SWP scenarios across people and AI agents [DF1] | — | PL: HRBP experience (Q3 2026) [SN1] | — | Beamery Ray [BM1]; Gloat [GL2] |
| **Org design** | PL: AI-enabled org modelling in Employee Central (May 2026) [SF2] | ?: Organizational Development Agent [WD3]; EA: Job Architecture Agent [WD2] | AN: Positions Command Center (Oct 2026) [OR3] | — | — | — | — | — | — |
| **People analytics natural-language Q&A** | ?: People Intelligence Agent (GA expected May 2026; needs SAP Business Data Cloud) [SF1] | GA: Decision Intelligence [WD2] | — | — | PL: people analytics agent (2026) [DF2] | AN: analytics agents (Jan 2026) [AD1] | PL: HRBP NL analytics (Q3 2026) [SN1] | — | Visier Vee [VS1]; Lattice agent analysis [LT2] |
| **Employee listening and sentiment analysis** | — (no native capability found) | EA: Sana Coach includes sentiment [WD1] | — | — | — | — | — | GA: Copilot in Viva Glint comment summarisation; results summarisation in private preview (Nov 2026) [MS3][MS4] | not researched (Qualtrics, Culture Amp) |
| **Payroll anomaly detection and payroll agents** | ?: Payroll Agent (GA expected May 2026) [SF1]; PL: Payroll Assistant [SF2] | GA: Payroll Agent [WD2]; payroll autopilot EA in 2027 [WD2] | AN: Payroll Run Analyst (2025); Payroll Command Center and Activity Workspace (Oct 2026) [OR2][OR3] | AN: Bryte payroll agents; payroll error detection (Aug 2026) [UK2][UK1] | PL: schedule-to-pay agents (Oct 2026) [DF4] | AN: payroll variance agents (Jan 2026); Global Payroll agent (Apr 2026) [AD1][AD2] | — | — | — |
| **Time and attendance anomalies** | PL: Time Assistant (May 2026) [SF2] | ?: Workforce Management Agent (bulk time actions; early-adopter claims) [WD3][WD2] | AN: Payroll Command Center reviews timecards (Oct 2026) [OR3] | — | PL [DF4] | — | — | — | — |
| **Shift scheduling optimisation** | Product: SF Workforce Scheduling (announced Oct 2025) [SF4]; Gartner WFM MQ Leader (2026) [SF13]; AI optimisation not verified | GA: scheduling suite (named customers); ?: WFM Agent recommends schedule changes [WD2][WD3] | AN: Claw workforce staffing agent [OR4] | — (not verified this session) | PL: Frontline Command Center [DF1][DF4] | — | — | — | — |
| **Benefits advice** | PL: AI benefits support (Connect, Oct 2026; Early Adopter Care Q4 2026 to Q1 2027) [SF5] | — | — | — | — | — | — | — | — |
| **Global mobility** | Partial: G-P and Bersin content in Joule; Joule workforce knowledge network (1H 2026) [SF3][SF4] | — | — | — | — | — | — | — | — |
| **Compliance monitoring** | — | PL: compliance "autopilot" (Rising 2026) [WD1]; WFM Agent flags compliance impact [WD3] | AN: Contract Compliance Workspace (Apr 2026) [OR1] | — | — | AN: tax registration agents (Jan 2026) [AD1] | — | — | — |
| **Contingent workforce** | Existing SAP product: SAP Fieldglass; PL: ERP, Fieldglass and SF workforce planning [SF2] | EA: TA Agent rediscovers contingent talent [WD3] | — | — | PL: Contingent Workforce Management (Oct 2026) [DF1] | — | — | — | — |
| *Platform: agent builder, registry and governance* | GA: Joule Studio, Joule Work, new assistants and agents (Oct 2026, per CIO.com) [SF14]; AI Agent Hub for non-SAP agents [SF15]; Joule A2A GA planned Q4 2026 [SF16] | GA: ASOR and Extend AI [WD2]; EA: Agent Passport [WD1] | GA: AI Agent Studio (Mar 2025) [OR5]; AN: Fusion Claw runtime [OR4] | AN: Bryte with Gemini and BigQuery [UK5] | AN or PL: Build, Bots, Marketplace [DF1] | AN: Bedrock AgentCore [AD4] | AN: AI Platform; Otto (no date given) [SN1] | Copilot Studio (Dayforce embeds agents through it, per [RTTNews](https://www.rttnews.com/3580389/dayforce-expands-microsoft-partnership-to-embed-ai-agents-into-everyday-workflows.aspx)); Microsoft IQ context layer (Ignite 2026) [MS5] | Phenom Orchestration Engine [PH1] |
| *Platform: reach into external AI assistants* | GA: Microsoft ESS connector for SF [MS1]; A2A and MCP interop with Copilot (Oct 2025) [SF4] | PL or EA: Sana in Claude, Copilot, Teams, Slack and Gemini [WD1][WD2] | AN: Fusion Companion via ChatGPT [OR6] | AN: Bryte Voice via Siri and Google Assistant [UK1] | Beta: Dayforce in Claude (GA 2027) [DF1] | AN: MCP integrations ([National CIO Review](https://nationalcioreview.com/?p=81497)) | PT: Phenom, Findem [SN1] | n/a | Gloat in Copilot [GL3]; Visier MCP [VS2] |

#### Source key for the matrix
- **SAP SuccessFactors**
  - [SF1] [SAPinsider, 15 Jan 2026 (Joule agents; GA expected May 2026)](https://sapinsider.org/articles/new-joule-agents-coming-to-bolster-ai-in-sap-successfactors/)
  - [SF2] [SAP News, May 2026 (Autonomous HCM assistants)](https://news.sap.com/2026/05/sap-successfactors-innovations-new-era-autonomous-hcm/)
  - [SF3] [SAP News, Apr 2026 (1H 2026 release)](https://news.sap.com/2026/04/sap-successfactors-1h-2026-release/)
  - [SF4] [Josh Bersin, 8 Oct 2025](https://joshbersin.com/2025/10/sap-jumps-ahead-in-ai-agents-with-joule-hcm-features-and-more/)
  - [SF5] [Constellation Research, 6 Oct 2026 (SAP Connect; TechWolf)](https://www.constellationr.com/insights/news/sap-highlights-its-autonomous-enterprise-joule-agent-vision-acquires-techwolf)
  - [SF7] [SAP Calibration Equity Agent page](https://www.sap.com/finland/products/technology-platform/calibration-equity-agent.html)
  - [SF8] [SAP skill inference for CPM](https://www.sap.com/products/hcm/successfactors-performance-and-goals-skill-inference-for-continuous-performance-mgmt.html)
  - [SF9] [SAP Learning course: AI in SF Learning (AI Units required)](https://learning.sap.com/courses/sap-successfactors-learning-academy/using-ai-features-in-sap-successfactors-learning_d5daea71-b395-4d19-86ed-8d6aba7d4e0d)
  - [SF10] [SAP person insights for compensation](https://www.sap.com/france/products/hcm/successfactors-employee-central-person-insights-for-compensation-discussions.html)
  - [SF11] [SAP AI-assisted writing](https://www.sap.com/africa/products/hcm/successfactors-solutions-aiassisted-writing.html)
  - [SF12] [SAP News, Dec 2025 (IDC Talent Intelligence)](https://news.sap.com/2025/12/sap-named-leader-idc-marketscape-worldwide-talent-intelligence/)
  - [SF13] [SAP News, Sept 2026 (Gartner WFM MQ)](https://news.sap.com/2026/09/sap-recognized-gartner-magic-quadrant-workforce-management-technology/)
  - [SF14] [CIO.com, 6 Oct 2026](https://www.cio.com/article/4231331/sap-advances-its-autonomous-ai-agenda-with-yet-more-joule-assistants-and-agents.html)
  - [SF15] [Josh Bersin, 17 May 2026](https://joshbersin.com/2026/05/saps-autonomous-enterprise-it-now-calls-itself-an-ai-company/)
  - [SF16] [SAP Sapphire 2026 Innovation News Guide](https://www.sap.com/topics/events/sapphire/innovation-news-guide-2026)
- **Workday**
  - [WD1] [Workday Rising 2026 blog](https://www.workday.com/content/blog/en-us/posts/2026/10/rising-product-announcements.html)
  - [WD2] [UC Today, 17 Oct 2026](https://uctoday.com/workday-rising-verdict-the-latest-promises-tested)
  - [WD3] [Workday AI agents page](https://community-content.workday.com/en-us/public/learn/resources/workday-ai-agents.html)
  - [WD4] [Workday: Paradox completion, 1 Oct 2025](https://newsroom.workday.com/2025-10-01-Workday-Completes-Acquisition-of-Paradox)
  - [WD5] [Workday: Sana completion, 4 Nov 2025](https://newsroom.workday.com/2025-11-04-Workday-Completes-Acquisition-of-Sana)
  - [WD6] [Workday, 11 Feb 2025 (ASOR)](https://newsroom.workday.com/2025-02-11-The-Next-Generation-of-Workforce-Management-is-Here-Workday-Unveils-New-Agent-System-of-Record)
  - [WD7] [Computer Weekly (Sana/Flowise)](https://www.computerweekly.com/blog/CW-Developer-Network/Workday-acquires-agentic-AI-search-learning-specialist-Sana)
- **Oracle**
  - [OR1] [Oracle, 9 Apr 2026](https://www.oracle.com/news/announcement/oracle-introduces-fusion-agentic-applications-for-hr-2026-04-09/)
  - [OR2] [SiliconANGLE, 16 Sept 2025](https://siliconangle.com/2025/09/16/oracle-expands-fusion-hcm-13-new-ai-agents-hr-automation/)
  - [OR3] [ERP Today, 22 Oct 2026](https://erp.today/oracle-brings-claw-powered-agentic-applications-to-hr-and-payroll/)
  - [OR4] [SiliconANGLE, 29 Sept 2026](https://siliconangle.com/?p=848522)
  - [OR5] [Oracle, 20 Mar 2025 (AI Agent Studio)](https://www.oracle.com/news/announcement/oracle-introduces-ai-agent-studio-2025-03-20/)
  - [OR6] [Oracle AI World, 26 Oct 2026](https://www.oracle.com/sg/news/announcement/ai-world-oracle-advances-outcome-driven-ai-across-fusion-applications-2026-10-26/)
- **UKG**
  - [UK1] [UKG, 27 Aug 2026 release](https://www.ukg.com/company/newsroom/ukg-deepens-workforce-operating-platform-ai-built-help-chros-improve-frontline-work)
  - [UK2] [UKG payroll agents](https://www.ukg.com/company/newsroom/ukg-launches-next-generation-payroll-ai-agents-unlock-productivity-efficiency-and-elevated-employee-engagement)
  - [UK3] [UKG, 4 Nov 2025](https://www.ukg.com/company/newsroom/ukg-bryte-ai-revolutionizes-how-employees-find-help-and-information)
  - [UK5] [UKG and Google Cloud](https://www.ukg.com/company/newsroom/ukg-and-google-cloud-partner-transform-work-agentic-ai-tens-millions-users)
- **Dayforce**
  - [DF1] [Dayforce, 27 Oct 2026](https://www.financialcontent.com/article/gnwcq-2026-10-27-dayforce-unveils-the-agentic-hcm-platform)
  - [DF2] [Dayforce, 7 Oct 2025](https://www.dayforce.com/who-we-are/newsroom/dayforce-introduces-new-dayforce-ai-agents-to-accelerate-how-work-gets-done)
  - [DF3] [IT Brief (Ribbon AI)](https://itbrief.com.au/story/dayforce-launches-agentic-hcm-platform-with-native-ai)
  - [DF4] [Dayforce, 27 Oct 2026, "schedule to pay" (not fetched; title only)](https://www.financialcontent.com/article/gnwcq-2026-10-27-dayforce-introduces-agentic-innovations-to-simplify-work-from-schedule-to-pay)
- **ADP**
  - [AD1] [ADP, 28 Jan 2026](https://mediacenter.adp.com/2026-01-28-ADP-R-Accelerates-AI-Leadership-with-Launch-of-New-AI-Agents-Designed-to-Solve-Workforce-Challenges)
  - [AD2] [ADP Global Payroll agent, Apr 2026](https://uk.adp.com/about-adp/press-centre/adp-integrates-new-ai-agent--to-elevate-global-payroll-accuracy-and-efficiency.aspx)
  - [AD4] [AWS/ADP, Sept 2026](https://press.aboutamazon.com/aws/2026/9/adp-partners-with-aws-to-accelerate-ai-powered-innovation-in-human-capital-management)
- **ServiceNow**
  - [SN1] [ServiceNow, 5 May 2026](https://newsroom.servicenow.com/press-releases/details/2026/Autonomous-HR-AI-That-Elevates-Every-Role/default.aspx)
  - [SN2] [ServiceNow Knowledge 2026 HR highlights](https://www.servicenow.com/workflow/hr/knowledge-2026-highlights-hr-leaders.html)
  - [SN4] [ServiceNow: Moveworks completion, 15 Dec 2025](https://newsroom.servicenow.com/press-releases/details/2025/ServiceNow-completes-acquisition-of-Moveworks/default.aspx)
  - [PH3] [Phenom and ServiceNow, 10 Jun 2026](https://www.businesswire.com/news/home/20260610841935/en/Phenom-Partners-with-ServiceNow-to-Introduce-AI-Hiring-Agents)
- **Microsoft**
  - [MS1] [Microsoft ESS GA](https://techcommunity.microsoft.com/t5/microsoft-365-copilot-blog/announcing-general-availability-of-the-employee-self-service/ba-p/4469413)
  - [MS3] [Viva Glint Copilot FAQ](https://learn.microsoft.com/en-us/viva/glint/setup/copilot-faqs)
  - [MS4] [Viva Glint News to Know, Oct 2026](https://techcommunity.microsoft.com/blog/viva_glint_blog/news-to-know-%E2%80%93-volume-3-edition-11-october-2026/4567238)
  - [MS5] [Constellation: Ignite 2026](https://www.constellationr.com/insights/news/ignite-2026-microsoft-makes-case-be-your-work-operating-system-intelligence-layer)
- **AI-native specialists**
  - [EF1] [Eightfold AI Interviewer, Oct 2025](https://eightfold.ai/company/press/press-releases/eightfold-ai-launches-ai-interviewer-to-deliver-faster-and-more-equitable-hiring/)
  - [EF2] [Eightfold, Apr 2026](https://eightfold.ai/company/press/press-releases/eightfold-ai-expands-talent-agents-across-the-full-interview-journey-introducing-ai-interview-companion-and-new-interview-capabilities/)
  - [EF3] [Eightfold and Oracle, May 2026](https://eightfold.ai/company/press/press-releases/eightfold-ai-announces-integration-of-agentic-interviewing-with-oracle-fusion-cloud-recruiting/)
  - [EF4] [IT Brief: Eightfold Candidate Agent](https://itbrief.com.au/story/eightfold-launches-candidate-agent-for-hiring-chats)
  - [EF5] [Eightfold Recruiter Agent](https://eightfold.ai/company/press/press-releases/eightfold-ai-launches-recruiter-agent-built-for-hyper-personalized-always-on-high-volume-hiring/)
  - [PH1] [Phenom, Mar 2026](https://www.phenom.com/press-release/phenom-ai-agents-work-operations)
  - [PH2] [Phenom WorkOps results, Aug 2026](https://lasvegassun.com/news/2026/aug/04/phenom-workops-moves-enterprises-to-multi-agent-so/)
  - [BM1] [Beamery Ray](https://beamery.com/platform/agentic-workforce-consultant/)
  - [BM2] [Beamery support doc](https://support.beamery.com/hc/en-us/articles/40360654119185-Understanding-Artificial-Intelligence-in-Beamery)
  - [BM3] [Beamery Task Intelligence](https://www.businesswire.com/news/home/20250729377534/en/Beamery-Launches-First-to-Market-Task-Intelligence-to-Lead-AI-Era-Workforce-Transformation)
  - [HV1] [HireVue AI Interviewer, Jun 2026](https://www.hirevue.com/press-release/hirevue-launches-ai-interviewer)
  - [GL1] [Gloat Agentic HR](https://www.businesswire.com/news/home/20260331249744/en/Gloat-Introduces-Agentic-HR-The-End-of-Reactive-HR)
  - [GL2] [Josh Bersin on Gloat, Mar 2026](https://joshbersin.com/2026/03/gloat-enters-the-crowded-war-for-ai-agents-in-hr/)
  - [GL3] [Gloat Copilot agent, Apr 2026](https://www.businesswire.com/news/home/20260427809347/en/)
  - [VS1] [Visier Vee diagnostics, Oct 2026](https://techintelpro.com/news/hr/ai/visier-launches-vee-diagnostics-at-hrtech-2026-bringing-data-rigor)
  - [VS2] [Visier MCP](https://vendordirectory.shrm.org/company/918865/news/3720648/visier-launches-mcp-for-ai-agents-delivering-governed-people-data-across-the-enterprise)
  - [LT1] [Lattice 2026 release](https://lattice.com/blog/lattice-spring-summer-2026-product-release)
  - [LT2] [Lattice AI agent](https://lattice.com/products/ai-agent)
  - [LN1] [Leena AI for SuccessFactors](https://leena.ai/agentic-ai-sap-successfactors)

#### Key Question 1 answer: capabilities offered GA or "available now" by at least two major competitors, where SuccessFactors has nothing native or only announced/EA items (Nov 2026)
1. **Conversational high-volume and frontline hiring.**
   - Competitors:
     - Workday: Paradox plus Frontline Agent, GA — [Workday](https://newsroom.workday.com/2025-10-01-Workday-Completes-Acquisition-of-Paradox); [UC Today](https://uctoday.com/workday-rising-verdict-the-latest-promises-tested)
     - Oracle: Hiring Workspace for Store Managers, "available now" Apr 2026 — [Oracle](https://www.oracle.com/news/announcement/oracle-introduces-fusion-agentic-applications-for-hr-2026-04-09/)
     - UKG: AI-powered high-volume recruiting, Aug 2026 — [UKG](https://www.ukg.com/company/newsroom/ukg-deepens-workforce-operating-platform-ai-built-help-chros-improve-frontline-work)
   - SuccessFactors: Bersin says Paradox is "more advanced in high-volume hiring" than the SAP/SmartRecruiters offering (Oct 2025) — [Josh Bersin](https://joshbersin.com/2025/10/sap-jumps-ahead-in-ai-agents-with-joule-hcm-features-and-more/)
2. **Automated interview scheduling.**
   - Competitors: Workday (Paradox scheduling GA; TA Agent) and Oracle (Interview Management Agent, Sept 2025) — [Workday](https://newsroom.workday.com/2025-10-01-Workday-Completes-Acquisition-of-Paradox); [SiliconANGLE](https://siliconangle.com/2025/09/16/oracle-expands-fusion-hcm-13-new-ai-agents-hr-automation/)
   - SuccessFactors: the Recruiting Assistant covering "interview coordination" was announced May 2026 with no GA date — [SAP News](https://news.sap.com/2026/05/sap-successfactors-innovations-new-era-autonomous-hcm/)
3. **AI workforce planning, scenario and position agents.**
   - Competitors:
     - Workday: Decision Intelligence "available" — [UC Today](https://uctoday.com/workday-rising-verdict-the-latest-promises-tested)
     - Oracle: Positions Assistant (2025); Workforce Operations Command Center (Apr 2026); Workforce Orchestration and Positions Command Center (Oct 2026) — [SiliconANGLE](https://siliconangle.com/2025/09/16/oracle-expands-fusion-hcm-13-new-ai-agents-hr-automation/); [ERP Today](https://erp.today/oracle-brings-claw-powered-agentic-applications-to-hr-and-payroll/)
   - SuccessFactors: announced May 2026; Connect workforce planning sits mostly in Early Adopter Care Q4 2026 to Q1 2027 — [Constellation](https://www.constellationr.com/insights/news/sap-highlights-its-autonomous-enterprise-joule-agent-vision-acquires-techwolf)
4. **AI interviewing (async, conversational or voice). Partial: one suite natively, plus specialists.**
   - Competitors:
     - Workday: Paradox chat and video interviews, GA — [Workday](https://newsroom.workday.com/2025-10-01-Workday-Completes-Acquisition-of-Paradox)
     - Oracle: through Eightfold — [Eightfold](https://eightfold.ai/company/press/press-releases/eightfold-ai-announces-integration-of-agentic-interviewing-with-oracle-fusion-cloud-recruiting/)
     - Dayforce: announced via Ribbon — [Dayforce](https://www.financialcontent.com/article/gnwcq-2026-10-27-dayforce-unveils-the-agentic-hcm-platform)
     - HireVue and Eightfold: GA specialists — [HireVue](https://www.hirevue.com/press-release/hirevue-launches-ai-interviewer); [Eightfold](https://eightfold.ai/company/press/press-releases/eightfold-ai-launches-ai-interviewer-to-deliver-faster-and-more-equitable-hiring/)
   - SuccessFactors: no native AI interviewer found.
5. **Learning tutors and AI content generation. Partial.**
   - Competitors: Oracle (Learning Tutor Agent, Sept 2025; Team Learning Workspace, Apr 2026) and Workday (Sana, acquired Nov 2025) — [SiliconANGLE](https://siliconangle.com/2025/09/16/oracle-expands-fusion-hcm-13-new-ai-agents-hr-automation/); [Workday](https://newsroom.workday.com/2025-11-04-Workday-Completes-Acquisition-of-Sana)
   - SuccessFactors: Intelligent Q&A in Learning is in the 1H 2026 release — [SAP](https://news.sap.com/2026/04/sap-successfactors-1h-2026-release/). Content creation and micro-learning via the Workforce Upskilling Assistant is only announced — [SAP](https://news.sap.com/2026/05/sap-successfactors-innovations-new-era-autonomous-hcm/)
6. **Time and shift-scheduling agents. Partial; Workday's status is unclear.**
   - Competitors: Oracle's Claw staffing agent ("available now") and Workday's Workforce Management Agent (early-adopter claims) — [SiliconANGLE](https://siliconangle.com/?p=848522); [Workday](https://community-content.workday.com/en-us/public/learn/resources/workday-ai-agents.html)
   - SuccessFactors: Time Assistant announced only — [SAP](https://news.sap.com/2026/05/sap-successfactors-innovations-new-era-autonomous-hcm/)
7. **Onboarding agents. Partial.**
   - Competitors: Workday (Paradox for frontline onboarding) and ServiceNow HRSD — [Workday](https://newsroom.workday.com/2025-10-01-Workday-Completes-Acquisition-of-Paradox); [ServiceNow](https://www.servicenow.com/workflow/hr/knowledge-2026-highlights-hr-leaders.html)
   - SuccessFactors: Onboarding Assistant announced May 2026 — [SAP](https://news.sap.com/2026/05/sap-successfactors-innovations-new-era-autonomous-hcm/)
8. **AI employee listening and sentiment. Partial: one GA verified.**
   - Competitors: Microsoft (Copilot in Viva Glint, GA) and Workday (Sana Coach sentiment, EA) — [Microsoft Learn](https://learn.microsoft.com/en-us/viva/glint/setup/copilot-faqs); [Workday](https://www.workday.com/content/blog/en-us/posts/2026/10/rising-product-announcements.html)
   - SuccessFactors: no native listening capability found.
9. **Compliance agents. Partial; the scopes differ.**
   - Competitors: ADP (tax registration agents) and Oracle (Contract Compliance Workspace) — [ADP](https://mediacenter.adp.com/2026-01-28-ADP-R-Accelerates-AI-Leadership-with-Launch-of-New-AI-Agents-Designed-to-Solve-Workforce-Challenges); [Oracle](https://www.oracle.com/news/announcement/oracle-introduces-fusion-agentic-applications-for-hr-2026-04-09/)
   - SuccessFactors: none found.

**Rows where SuccessFactors looks at parity only if its May 2026 agents actually shipped GA:**
- **The agents:** Payroll Agent, HR Service Agent, People Intelligence Agent, and Career and Talent Development (succession and mobility) Agent. SAPinsider (Jan 2026) said they were "expected to be generally available in May 2026" — [SAPinsider](https://sapinsider.org/articles/new-joule-agents-coming-to-bolster-ai-in-sap-successfactors/)
- **Conflicting third-party claim:** a roundup says five different agents (payroll, recruiting, onboarding, HR service, workforce upskilling) went GA in May 2026, and another source names six [I, low reliability] — [Rework roundup](https://resources.rework.com/tools/ai-agents/best-ai-agents-for-hr-2026)
- **Competitor equivalents:** Workday Payroll, Self-Service and Talent Mobility Agents are GA; ADP and UKG payroll agents are "available now".

### Inferences
- **The pattern is "announced, not shipped".** Most SuccessFactors gaps sit in areas where SAP announced assistants at Sapphire (May 2026) or Connect (Oct 2026). Constellation reports that "little was generally available" at Connect, with much in Early Adopter Care in Q1 2027. Many SuccessFactors parity claims for late 2026 are therefore roadmap parity, not GA parity.
- **Recruiting front-end is the most concentrated weakness.** That covers high-volume conversational hiring, AI interviewing and scheduling. Workday, Dayforce and HireVue all bought capability here (Paradox, Ribbon, Hireguide), and Oracle partners with Eightfold. SuccessFactors relies on SmartRecruiters, which Bersin rates strongly overall but behind Paradox for high-volume hiring.
- **Employee listening looks like a structural gap.** No native SuccessFactors listening or sentiment AI was found in this research. Microsoft (Copilot in Viva Glint, GA) and Workday (Sana Coach sentiment, EA) cover it. See Gaps for the background facts still to verify.
- **Oracle's breadth of "available now" HR agents is high, but unverified.** It claims 100+ agents (2025), 8 agentic apps (Apr 2026) and 7 Claw HR apps (Oct 2026). Independent press notes no production evidence, so Oracle's lead in the matrix is partly a vendor-claims effect.

### Gaps
- **SuccessFactors GA status in Nov 2026:** not confirmed for the May 2026 Joule agents or for the Sapphire and Connect assistants (Recruiting, Onboarding, Time, Payroll Assistant, Upskilling, org modelling, benefits). The SF cataloguing researchers should confirm these via the What's New Viewer and Discovery Center.
- **Not verified this session:** Workday Peakon and Skills Cloud AI features, UKG's AI scheduling and time-anomaly features, Oracle's listening and HR help desk AI, and LinkedIn Hiring Assistant (Microsoft). These were deliberately left as "—" rather than filled from memory.
- **Offer and contract document generation, benefits advice and global mobility:** almost no competitor evidence found, so no gap can be asserted either way.
- **Attrition and flight-risk prediction:** no 2026 competitor sources found for the suites (only Visier), so this row is inconclusive.
- **Employee listening background, still to verify:** whether SAP has any native listening product after its Qualtrics divestiture, and whether Workday's Peakon Employee Voice has GA AI features. Neither was verified this session.

---

## Q3. Where is SuccessFactors at parity or ahead (e.g., skills ontology, Joule's reach across SAP applications such as S/4HANA)? (Key Question 2)

### Takeaway
SuccessFactors is at parity or ahead in three areas:
- **Skills.** The Talent Intelligence Hub carries an IDC Leader rating, and the pending TechWolf deal adds work-based skills inference.
- **Cross-suite AI reach and governance.** SAP says 80% of core functionality is accessible through Joule, and its planning links ERP, Fieldglass and SuccessFactors data. Joule Studio and the AI Agent Hub support non-SAP agents.
- **Specific talent agents.** The Performance and Goals Agent is GA and the Calibration Equity Agent is in phased GA.

It also leads on contingent workforce (Fieldglass) and is credible in workforce management (Gartner WFM MQ Leader). These strengths are mostly assessed by analysts and SAP, not shown in customer production data.

### Cited Findings
- **Skills and talent intelligence:**
  - SAP was a Leader in the inaugural IDC MarketScape for Worldwide Talent Intelligence 2025 (Nov 2025; doc #US52995425). SAP describes the Talent Intelligence Hub as a unified skills framework across the suite [V citing IDC] — [SAP News, Dec 2025](https://news.sap.com/2025/12/sap-named-leader-idc-marketscape-worldwide-talent-intelligence/)
  - SuccessFactors infers employee skills from Continuous Performance Management data; this "replaces the previously rolled-back skill inferencing feature" [V] — [SAP product page](https://www.sap.com/products/hcm/successfactors-performance-and-goals-skill-inference-for-continuous-performance-mgmt.html)
  - SuccessFactors Learning uses AI to tag skills to learning items, which requires an AI Units licence [V] — [SAP Learning](https://learning.sap.com/courses/sap-successfactors-learning-academy/using-ai-features-in-sap-successfactors-learning_d5daea71-b395-4d19-86ed-8d6aba7d4e0d)
  - The 1H 2026 release enhanced skills governance in the hub [V] — [SAP News, Apr 2026](https://news.sap.com/2026/04/sap-successfactors-1h-2026-release/)
- **TechWolf (Oct 2026):**
  - SAP "intends to acquire TechWolf", whose platform infers skills from the work people do. SAP plans to build it into the core of SuccessFactors after close [I] — [ERP Today, 8 Oct 2026](https://erp.today/sap-successfactors-autonomous-hcm-sap-connect/)
  - Holger Mueller (Constellation): "SAP leveled up its skill capabilities with the acquisition of TechWolf" [I] — [Constellation, 6 Oct 2026](https://www.constellationr.com/insights/news/sap-highlights-its-autonomous-enterprise-joule-agent-vision-acquires-techwolf)
- **Joule's reach across SAP:**
  - "SAP says that 80% of all core functionality can now be accessed by Joule" (Oct 2025). Bersin also cites A2A and MCP interoperability with Microsoft Copilot [I relaying V] — [Josh Bersin, 8 Oct 2025](https://joshbersin.com/2025/10/sap-jumps-ahead-in-ai-agents-with-joule-hcm-features-and-more/)
  - Bersin (May 2026) on SAP overall: 224 agents and 51 assistants across four business areas. "So far Joule is the most advanced I've seen" compared with Workday's Sana Studio; Joule Studio "looks like an enterprise class development tool"; AI Agent Hub supports non-SAP agents. Disclosure: Bersin's Galileo sits on top of SAP, so he has a commercial interest [I] — [Josh Bersin, 17 May 2026](https://joshbersin.com/2026/05/saps-autonomous-enterprise-it-now-calls-itself-an-ai-company/)
  - Info-Tech's Thomas Randall (Oct 2026) sees SAP's edge in AI as "a controlled execution layer for back-office operations", based on process depth and installed base [I] — [CIO.com, 6 Oct 2026](https://www.cio.com/article/4231331/sap-advances-its-autonomous-ai-agenda-with-yet-more-joule-assistants-and-agents.html)
  - Joule Studio, Joule Work and the new assistants and agents "become generally available in October 2026 via the SAP for Me portal". SAP says about 110,000 of its own employees use Joule Work, with 20% productivity gains (self-reported) [I relaying V] — [CIO.com](https://www.cio.com/article/4231331/sap-advances-its-autonomous-ai-agenda-with-yet-more-joule-assistants-and-agents.html)
  - The Sapphire guide plans GA of Joule Work and Joule A2A for Q4 2026 [V] — [SAP Sapphire 2026 guide](https://www.sap.com/topics/events/sapphire/innovation-news-guide-2026)
- **Cross-suite workforce planning (May 2026):** combines SAP Cloud ERP, SAP Fieldglass and SuccessFactors data "across employees and contingent labor" [V] — [SAP News](https://news.sap.com/2026/05/sap-successfactors-innovations-new-era-autonomous-hcm/). This is announced, not GA; see Q2.
- **Calibration bias detection:** the Calibration Equity Agent finds "potential inconsistencies in employees' performance ratings before or during calibration" and is "generally available in a phased approach" [V] — [SAP](https://www.sap.com/finland/products/technology-platform/calibration-equity-agent.html). Oracle's Team Talent Calibration and Review Workspace (Apr 2026) is the only competitor equivalent found, and it is not described as bias detection [V] — [Oracle](https://www.oracle.com/news/announcement/oracle-introduces-fusion-agentic-applications-for-hr-2026-04-09/)
- **Performance:** the Performance and Goals Agent has been GA since Nov 2025, and the Career and Talent Development, HR Service, People Intelligence and Payroll Agents were expected GA May 2026 [I] — [SAPinsider, 15 Jan 2026](https://sapinsider.org/articles/new-joule-agents-coming-to-bolster-ai-in-sap-successfactors/). Workday's Performance Management Agent was still "Early Adopter" in Oct 2026 [I+] — [UC Today](https://uctoday.com/workday-rising-verdict-the-latest-promises-tested)
- **Recruiting suite strength:**
  - Bersin: SmartRecruiters "makes Successfactors a leader in hiring with AI agents" (Oct 2025) [I] — [Josh Bersin](https://joshbersin.com/2025/10/sap-jumps-ahead-in-ai-agents-with-joule-hcm-features-and-more/)
  - IDC MarketScape Talent Acquisition 2025 Leader (Mar 2025) [V] — [SAP News](https://news.sap.com/2025/05/sap-successfactors-leader-idc-marketscape-talent-acquisition/)
  - Fosway 9-Grid Talent Acquisition 2026 Strategic Leader (Jun 2026) [V] — [SAP News](https://news.sap.com/2026/06/sap-strategic-leader-2026-fosway-9-grid-talent-acquisition/)
- **Workforce management:** SAP was a Leader in the inaugural Gartner Magic Quadrant for Workforce Management Technology (2026) [V] — [SAP News, Sept 2026](https://news.sap.com/2026/09/sap-recognized-gartner-magic-quadrant-workforce-management-technology/). Bersin said SAP's new Workforce Scheduling product "puts SAP on a collision course" with UKG (Oct 2025) [I] — [Josh Bersin](https://joshbersin.com/2025/10/sap-jumps-ahead-in-ai-agents-with-joule-hcm-features-and-more/)
- **Interoperability:** Microsoft's GA ESS agent ships a Microsoft-built SuccessFactors connector, so SF customers get M365 Copilot HR self-service without building one [V] — [Microsoft](https://techcommunity.microsoft.com/t5/microsoft-365-copilot-blog/announcing-general-availability-of-the-employee-self-service/ba-p/4469413)
- **Expert content:** Galileo (Josh Bersin Company) and G-P content flow into Joule, with upgrades in 2026 [I] — [Josh Bersin](https://joshbersin.com/2025/10/sap-jumps-ahead-in-ai-agents-with-joule-hcm-features-and-more/). The 1H 2026 "Joule workforce knowledge network" adds external employment guidance [V] — [SAP News](https://news.sap.com/2026/04/sap-successfactors-1h-2026-release/)

### Inferences
- **Skills is SuccessFactors' most defensible lead.** It has an IDC Leader rating, native inference in Performance and Learning, and now TechWolf's work-based inference. But Workday (Work Intelligence, EA), Beamery (Task Intelligence) and Gloat (Loomra) are moving to task-level, work-derived skills. TechWolf is SAP's answer, so the lead depends on how fast TechWolf is integrated after close.
- **Joule's cross-application reach helps most where HR touches finance or operations.** Examples are payroll accuracy, position budgets and contingent labour through Fieldglass. Workday and Oracle also run finance suites: Workday lists Accounting, Contracts, Procurement and Travel agents ([Workday agents page](https://community-content.workday.com/en-us/public/learn/resources/workday-ai-agents.html)), and Oracle's Claw apps span ERP, HCM, SCM and CX ([Oracle, Oct 2026](https://www.oracle.com/sg/news/announcement/ai-world-oracle-advances-outcome-driven-ai-across-fusion-applications-2026-10-26/)). So the true differentiator against them is S/4HANA and supply-chain depth plus the installed base (Info-Tech's "back-office execution" point), not ERP reach in itself. Against HCM-only players (UKG, Dayforce, ADP), the ERP reach is a clear differentiator.
- **Interoperability is a practical strength.** The ESS connector, A2A and MCP mean SuccessFactors customers can adopt Microsoft or partner front doors (Leena AI, Moveworks via ServiceNow) without waiting for SAP-native agents.

### Gaps
- No independent benchmark compares skills-ontology quality (accuracy, coverage) across SAP, Workday, Oracle and Eightfold.
- No customer-reported production metrics for SuccessFactors Joule agents were found; SAP's 110,000-employee figure is internal use.
- The TechWolf price and closing timeline were not disclosed as of Oct 2026.

---

## Q4. What do analysts say are SuccessFactors' AI strengths and weaknesses? (Output 3 + Key Question 3)

### Takeaway
SAP consistently stays in the Leader or "Strategic Leader" tier: Gartner MQ for HCM Suites 2026 (11th year running), Fosway Cloud HR 2026, and IDC MarketScapes for talent intelligence and talent acquisition. It is also a Leader in the new Gartner WFM MQ. Nucleus, however, places it as an "Expert" rather than a Leader in 2026. Analyst commentary praises:
- the AI architecture, Joule and Joule Studio;
- the skills foundation;
- ERP and back-office depth.

The criticisms are:
- SAP is "fast-following" rather than breaking ground (Info-Tech);
- the agent strategy is automation-centric (Bersin);
- delivery lags the vision, with most Connect 2026 items in Early Adopter Care into Q1 2027 (Constellation, DSAG);
- AI-units pricing is opaque and may escalate (Gartner).

### Cited Findings
- **Gartner Magic Quadrant for Cloud HCM Suites for 1,000+ Employee Enterprises:**
  - 2026 (report dated 31 Aug 2026): SAP named a Leader for the 11th consecutive time [V] — [SAP News, Sept 2026](https://news.sap.com/2026/09/sap-leader-gartner-magic-quadrant-hcm-suites-1000-employees/). Workday is also a Leader, its 11th consecutive year, and cites the 31 Aug 2026 report date [V] — [Workday blog](https://blog.workday.com/en-us/2026-gartner-magic-quadrant-hcm.html)
  - 2025: SAP Leader, 10th consecutive [V] — [SAP News, Sept 2025](https://news.sap.com/2025/09/sap-leader-gartner-magic-quadrant-cloud-hcm-suites-1000-employee-enterprises/)
- **Gartner MQ for Workforce Management Technology (inaugural, 2026):** SAP named a Leader [V] — [SAP News, Sept 2026](https://news.sap.com/2026/09/sap-recognized-gartner-magic-quadrant-workforce-management-technology/)
- **Gartner First Take on SAP AI pricing (May 2026) [I]:**
  - Title: "First Take: SAP Moves to Higher-Value-Based AI Pricing, but Potential Cautions Remain" (lead analyst Victoria Rowan).
  - Quote: "Depending on how SAP defines an 'action,' the number of events incurring fees risks quickly spiraling upwards."
  - SAP's contracts let it change conversion factors at renewal, and Joule Studio runtime metrics were undisclosed.
  - Source: [The Register, 19 May 2026](https://www.theregister.com/saas/2026/05/19/sap-customers-warned-ai-agents-could-put-costs-on-autopilot/5242646)
- **Gartner finding cited in Rising coverage (Oct 2026):** only 24% of leadership teams agreed on who is accountable for AI agents [I] — [UC Today](https://uctoday.com/workday-rising-verdict-the-latest-promises-tested)
- **IDC MarketScape:**
  - SAP Leader in Worldwide Talent Intelligence 2025 (Nov 2025) [V] — [SAP News](https://news.sap.com/2025/12/sap-named-leader-idc-marketscape-worldwide-talent-intelligence/)
  - SAP Leader in Worldwide Talent Acquisition 2025 (Mar 2025; doc #US53236625) [V] — [SAP News](https://news.sap.com/2025/05/sap-successfactors-leader-idc-marketscape-talent-acquisition/)
- **Forrester Wave: Human Capital Management Solutions, Q4 2025 (21 Oct 2025) [I]:**
  - Forrester says agentic AI is "enterprise-ready" for "a couple of vendors" (unnamed) that embed governance, security, cost-optimisation and KPI frameworks — [Forrester blog](http://www.forrester.com/blogs/introducing-the-forrester-wave-human-capital-management-solutions-q4-2025/)
  - Oracle, ADP (Workforce Now) and UKG publicise Leader placements [V] — [Oracle](https://www.oracle.com/human-capital-management/forrester/); [ADP](https://www.adp.com/resources/what-others-say/analyst-reports/forrester-named-adp-a-leader-in-hcm-wave-2025-evaluation.aspx); [UKG](https://www.ukg.com/learn/resources/analyst-report/forrester-wavetm-human-capital-management-solutions-report)
  - SAP's placement was not found.
- **Fosway 9-Grid:**
  - SAP "Strategic Leader" in the 2026 Cloud HR grid, per SAP [V] — [SAP News](https://news.sap.com/?p=247636)
  - Strategic Leader in the 2025 Cloud HR grid [V] — [SAP News, Sept 2025](https://news.sap.com/2025/09/sap-strategic-leader-fosway-9-grid-cloud-hr/)
  - Strategic Leader in the 2026 Talent Acquisition grid (Jun 2026) [V] — [SAP News](https://news.sap.com/2026/06/sap-strategic-leader-2026-fosway-9-grid-talent-acquisition/)
- **Nucleus Research 2026 Enterprise HCM Technology Value Matrix (10 Mar 2026) [I]:**
  - SAP SuccessFactors is in the **Expert** category with Darwinbox and Workday; the same grouping as 2025.
  - **Leaders** are ADP Lyric HCM, Dayforce, Infor, Oracle and UKG Pro.
  - Nucleus evaluates how vendors cut administrative burden while supporting strategic workforce planning.
  - Source: [Nucleus Research](https://nucleusresearch.com/news/nucleus-research-releases-2026-enterprise-hcm-technology-value-matrix/)
- **Josh Bersin (8 Oct 2025, SAP Connect 2025) [I]:**
  - "one of the most impressive array of enterprise-class AI announcements I've seen to date"; the suite "is about as competitive as I've seen in years".
  - Five HR agents: Performance and Goals, Career and Talent Development, HR Service, Payroll, People Intelligence.
  - Weaknesses: "I'm not saying SuccessFactors does everything"; "tools like Paradox are more advanced in high-volume hiring".
  - People Intelligence "competes with Visier"; Enterprise Service Management targets ServiceNow.
  - Commercial disclosure: Bersin sells Galileo, which is embedded in Joule.
  - Source: [Josh Bersin](https://joshbersin.com/2025/10/sap-jumps-ahead-in-ai-agents-with-joule-hcm-features-and-more/)
- **Josh Bersin (17 May 2026, Sapphire) [I]:**
  - Positive: Joule "the most advanced I've seen"; Joule Studio enterprise-grade.
  - Weaknesses: "a lot of the value is focused on the automation part"; "SAP is a Waymo, not a Zoox"; "the biggest challenge we have is coordinating agent to agent communication".
  - SuccessFactors demos focused on payroll and employee development.
  - Source: [Josh Bersin](https://joshbersin.com/2026/05/saps-autonomous-enterprise-it-now-calls-itself-an-ai-company/)
- **Constellation Research (6 Oct 2026, SAP Connect) [I]:**
  - Much of what SAP announced at Connect "will be in the Early Adopter Care program in Q1 2027", some lands in Q4 2026, and "little was generally available".
  - SuccessFactors adds AI-driven workforce planning, benefits support, learning tools and WalkMe Learning Arc integration.
  - Holger Mueller praised the TechWolf skills move.
  - Source: [Constellation](https://www.constellationr.com/insights/news/sap-highlights-its-autonomous-enterprise-joule-agent-vision-acquires-techwolf)
- **Info-Tech, Moor Insights and others (6 Oct 2026) [I]:**
  - Thomas Randall (Info-Tech): "SAP Connect is not giving us any breakthrough moments"; Oracle and others already offer comparable assistants, so SAP is "fast-following". He still sees an edge in back-office execution.
  - Jason Andersen (Moor Insights & Strategy) was positive on role-driven agents and customisation.
  - Carmi Levy warned of a gap between plans and reality and unaddressed risks such as model injection.
  - Source: [CIO.com](https://www.cio.com/article/4231331/sap-advances-its-autonomous-ai-agenda-with-yet-more-joule-assistants-and-agents.html)
- **ERP Today (8 Oct 2026) [I]:** Connect demos showed Joule handling one task at a time with human approval. Five customers (IBM, John Deere, Swiss Re, Wipro, SAP) will implement connected SuccessFactors agents at scale over the next eight months, as a test of whether connected agents work at enterprise scale — [ERP Today](https://erp.today/sap-successfactors-autonomous-hcm-sap-connect/)
- **SAPinsider (15 Jan 2026) [I]:** agent accuracy depends on data quality. It recommends tightening data, job and position structures and time configurations first, and notes People Intelligence relies on SAP Business Data Cloud, not SuccessFactors alone — [SAPinsider](https://sapinsider.org/articles/new-joule-agents-coming-to-bolster-ai-in-sap-successfactors/)
- **Gartner Hype Cycle for HR Technology, 2026:**
  - A Gartner abstract surfaced in search, dated 26 June 2026 (analyst Ranadip Chandra). It says foundational HR tech nears mainstream productivity while "agentic and generative AI are emerging as key differentiators for CHROs".
  - The document page blocked fetch and its document ID could not be confirmed, so treat the citation as provisional — [Gartner documents (unconfirmed doc ID)](https://www.gartner.com/en/documents/8063533)
  - A separate 2026 Hype Cycle for Talent Management Technology is summarised by a vendor [V] — [Quantum Workplace](https://www.quantumworkplace.com/future-of-work/what-gartners-2026-hype-cycle-tells-us-about-where-the-talent-tech-market-is-headed)

### Inferences
- **Two analyst views, two different measures.** Placement-style evaluations (Gartner, Fosway, IDC) keep SAP in the top tier for suite breadth and vision. Value- and delivery-focused views mark it down on time-to-value and on AI shipped versus announced: Nucleus "Expert, not Leader", Info-Tech "fast-following", Constellation "little GA", and DSAG's vision-vs-benefit gap. The report should present both and not average them.
- **Shared analyst weaknesses:**
  - (a) delivery timing, as agents move to Early Adopter Care into 2027;
  - (b) an automation focus rather than process redesign;
  - (c) dependency on data readiness and SAP Business Data Cloud for analytics agents;
  - (d) pricing opacity.
- **Shared analyst strengths:**
  - (a) architecture and governance (Joule Studio, Agent Hub, A2A and MCP);
  - (b) skills;
  - (c) back-office and ERP execution depth.

### Gaps
- **Gartner MQ 2026 detail:** the "Strengths" and "Cautions" text for SAP is paywalled. No public summary of SAP-specific AI cautions was found.
- **Forrester Q4 2025:** SAP's placement and AI scoring were not found.
- **IDC:** no 2026 IDC MarketScape for HCM suites naming SAP was found.
- **Fosway:** the original 2026 Cloud HR commentary on SAP's AI was not found; only SAP's announcement and a LinkedIn post claiming an "excelling" rating.
- **Constellation:** no Constellation ShortList for HCM 2026 was located.
- **Hype Cycle positioning:** the positioning of SAP-specific technologies on the Gartner Hype Cycle is unknown.

---

## Q5. Which AI features do SuccessFactors customers most often request or complain about? (Output 4 + Key Question 4)

### Takeaway
No public, indexable data on top-voted AI requests on SAP Customer Influence was found; the portal requires login. The strongest customer signals come from user groups:
- DSAG (Feb 2026): among German-speaking SAP customers with AI in use, only **3% rely on SAP AI in production versus 77% on non-SAP AI**, citing "complex licensing models and heterogeneous system landscapes".
- DSAG (Oct 2026): a "gap between the vision, the available solutions, and actual customer benefits".
- ASUG and UKISUG show broad intent but early-stage deployment.

Peer reviews of Joule (TrustRadius, Gartner Peer Insights, G2) are mixed-positive. They praise quick transactional actions and criticise:
- too few out-of-the-box HR scenarios beyond payroll;
- weak document grounding and role-based navigation;
- clunky multi-step actions;
- no voice support.

### Cited Findings
- **DSAG Investment Report 2026 (published 26 Feb 2026; 198 member companies; fieldwork 8 Dec 2025 to 21 Jan 2026) [I+, primary user-group source]:**
  - 43% have implemented AI use cases, 51% have not.
  - Among those with implemented use cases, **3%** rely on SAP for production use, while **77%** run non-SAP solutions in production or use.
  - Testing: 65% non-SAP vs 8% SAP. Proofs of concept: 62% vs 26%.
  - Non-SAP solutions "often enable faster access"; reluctance towards SAP-based AI persists "not least because of complex licensing models and heterogeneous system landscapes".
  - DSAG's Hungershausen: "we would like to see more freedom of choice, transparency, and realistic migration paths".
  - Source: [DSAG press release](https://impulsant.dsag.de/formate/pressemeldung/dsag-investment-report-2026-companies-are-investing-more-selectively-ai-is-becoming-established-cloud-computing-is-being-put-to-the-test/)
  - *Caution:* some outlets restate this as "only 3% use Joule productively" — [Börse Express](https://www.boerse-express.com/news/articles/sap-aktie-nur-3-prozent-nutzen-joule-produktiv-903874). The DSAG text does not name Joule, and the 3% and 77% are subgroup figures (about 33% of all respondents run non-SAP AI).
- **DSAG cost and licence pain (Feb 2026):** 79% cited the cost-effectiveness of SAP software as their biggest challenge, and 70% cited SAP's licence and contract design [I] — [Constellation Research, 26 Feb 2026](https://www.constellationr.com/insights/news/dsag-sap-customer-spending-selective-ai-drags)
- **DSAG at SAP Connect (Oct 2026):** "still a gap between the vision, the available solutions, and actual customer benefits", and "still a lack of reliable customer experiences with Joule Work and Joule Work Desktop" [I] — [Constellation, 6 Oct 2026](https://www.constellationr.com/insights/news/sap-highlights-its-autonomous-enterprise-joule-agent-vision-acquires-techwolf); consistent with [Computerwoche](https://www.computerwoche.de/article/4231721/sap-anwender-die-luecke-zwischen-vision-und-kundennutzen-muss-sich-schliessen.html)
- **ASUG (2026):**
  - Budget constraints are the top challenge, cited by 61% in ASUG's 2026 Pulse of the SAP Customer [I] — [CIO.com](https://www.cio.com/article/4170434/sap-customers-say-migration-is-eating-their-budgets-and-ai-is-next-in-line.html)
  - A Feb 2026 ASUG study (142 members, with Microsoft and Intel) found 41% piloting AI, 39% building foundational knowledge, 24% in active deployment and 10% at enterprise-scale rollout. 72% use "Copilot", and more than half plan to adopt SAP embedded AI and Joule agents.
  - These ASUG study figures came through a search summary, so verify them on the page — [ASUG insights](https://www.asug.com/insights/cloud-and-ai-in-sap-landscapes-key-insights-from-our-asug-member-community)
- **UKISUG:**
  - Dec 2025 survey of 392 organisations: 90% looking to deploy AI, and 3 in 5 say SAP will play an important role [I] — [UKISUG, 1 Dec 2025](https://www.sapusers.org/resource/3-out-of-5-uk-ireland-sap-users-say-sap-will-play-an-important-role-in-deploying-ai-at-their-organisation.html)
  - A Mar 2025 joint study found 30% (DSAG), 32% (ASUG) and 34% (UKISUG) using AI "in many or some areas" [I] — [UKISUG, 25 Mar 2025](https://www.sapusers.org/resource/global-sap-user-group-research-identifies-barriers-to-ai-adoption-but-finds-significant-opportunities.html)
- **Peer reviews of Joule (Oct–Dec 2025, small samples) [I+]:**
  - Gartner Peer Insights rates Joule 4.2 from 49 ratings. Reviewers cite integration growing pains and AI responses that sometimes need refinement — [Gartner Peer Insights: Joule](https://www.gartner.com/reviews/product/joule)
  - TrustRadius reviews from SuccessFactors consultants and implementers say:
    - Joule suits "quick actions", but there are not "many default scenarios", with few HR examples beyond payroll.
    - Weaknesses include document grounding and role-based navigation.
    - Multi-step actions are "done better in the UI".
    - One reviewer wanted voice support.
    - Individual quotes came via search summaries; check attribution against each review — [A Honest Joule Review](https://www.trustradius.com/reviews/joule-2025-12-23-04-17-39); [Great addition to SuccessFactors](https://www.trustradius.com/reviews/joule-2025-12-05-04-36-56); [It will get there, have patience](https://www.trustradius.com/reviews/joule-2025-12-22-15-12-46); [SAP Joule review](https://www.trustradius.com/reviews/joule-2025-11-12-15-44-59)
  - G2: an SAP consultant says Joule for Consultants is "much better for consultants than other chatbots" for configuration steps — [G2 review](https://www.g2.com/survey_responses/joule-review-13218115)
- **Pilot penetration:** Avasant reports that over 60% of SuccessFactors clients are piloting Joule. The report date was not captured [I] — [Avasant](https://avasant.com/?p=231425)
- **SAP Customer Influence:** SAP's knowledge base documents how SuccessFactors improvement requests are searched and voted on. No public listing of AI or Joule requests with vote counts was retrievable [V] — [SAP KBA 2090228](https://userapps.support.sap.com/sap/support/knowledge/en/2090228)
- **Industry context:** a Workday customer, Dow, had not activated agents partly because of funding: "Functionally, HR doesn't pay the bill. IT pays the bill." KPMG data shows only 12% of organisations consistently assess AI value against cost [I+] — [UC Today, Oct 2026](https://uctoday.com/workday-rising-verdict-the-latest-promises-tested)

### Inferences
- **Most frequent themes (synthesised from DSAG, Gartner, reviews and analyst coverage):**
  - (1) Pricing and licensing transparency, and predictable AI costs.
  - (2) More out-of-the-box HR scenarios and multi-step agents in production, not just quick actions.
  - (3) Faster delivery from announcement to GA.
  - (4) Better grounding in company documents and policies, and role-aware navigation.
  - (5) Freedom to use non-SAP AI (Copilot, other LLMs) against SAP data.
  - (6) High-volume hiring depth (Bersin's point). This is an analyst observation, not a customer vote.
- **Customers default to non-SAP AI.** DSAG's 77% non-SAP figure and ASUG's 72% Copilot usage suggest SuccessFactors customers often use non-SAP AI (Microsoft Copilot, ESS agent, Leena AI, ServiceNow) as their HR AI front door. That is both a competitive risk and a BTP integration opportunity (A2A and MCP).

### Gaps
- **SAP Customer Influence:** top-voted AI or Joule improvement requests could not be retrieved (login-gated and not indexed). This needs manual export by someone with an S-user ID.
- **SAP Community, Reddit and LinkedIn:** no SAP Community threads, Reddit (r/SAP, r/SuccessFactors) or consultant LinkedIn commentary on SuccessFactors AI was found by search.
- **G2 and Gartner Peer Insights:** no review sets for SuccessFactors itself, filtered for AI comments, were retrieved; only Joule-level pages.
- **ASUG and UKISUG pricing:** no 2026 survey items specifically on AI pricing or AI units were found. DSAG names licensing complexity but gives no pricing-satisfaction metric.

---

## Q6. What do competitors charge for AI (included vs add-on), compared with SAP's AI units model? (Key Question 5)

### Takeaway
The market has converged on consumption-based AI pricing for agents. The models are:
- **Workday:** Flex Credits.
- **Oracle:** AI units for its separately purchased agentic applications (2026), after a 2025 "no additional cost" stance on embedded agents.
- **ServiceNow:** AI folded into every product, with usage meters from Apr 2026.
- **Microsoft:** a Copilot licence or Copilot Credits.
- **SAP:** "Base" AI included; "Premium" AI and agents consumed from a pooled annual AI Units balance, about 0.02 AI Units per SAP-delivered agent action in 2026.

SAP's model is not unusual in structure. Its weak points are transparency, which DSAG and Gartner both flag, and the lack of a public price per AI unit.

### Cited Findings
- **SAP (2026) [V]:**
  - Three layers: Base AI is included with cloud subscriptions and consumes no AI Units; Premium AI is paid in AI Units; custom-built AI is a third layer.
  - Premium AI is consumed only when it does work, such as agents executing tasks or documents being indexed. AI Units are a single shared, annually purchased pool, and unused units expire after 12 months.
  - Joule Agents are priced per action, and AI features per request or record. SAP-delivered autonomous-enterprise agents in 2026 are listed at **0.02 AI Units per agent action**.
  - Custom agents running in the Joule Studio production runtime are **free until end-2026**.
  - Sources: [SAP AI pricing](https://www.sap.com/products/artificial-intelligence/pricing.html); [SAP AI Units](https://www.sap.com/products/artificial-intelligence/ai-units.html); [SAP Japan pricing page](https://www.sap.com/japan/products/artificial-intelligence/pricing.html?from=%40); [SAP Business AI commercial model whitepaper, Jul 2026](https://www.sap.com/documents/2026/07/68a7db71-5a7f-0010-bca6-c68f7e60039b.html)
  - *These figures were surfaced via search summaries of SAP regional pages and could not be fetched directly; verify them.*
- **SAP, SuccessFactors specifics [V]:**
  - Released SuccessFactors Joule skills are categorised as Base.
  - The SuccessFactors package is sold within "Joule Premium for Human Capital Management", available only through AI Units — [SAP Joule with SuccessFactors](https://www.sap.com/belgie/products/hcm/joule-with-sap-successfactors-solutions.html); [SAP Learning: commercial model](https://learning.sap.com/courses/introducing-joule/understanding-the-commercial-model)
  - SAPinsider describes free Joule messages scaled to licensed SuccessFactors users, then 7 AI Units per 10,000-message block, with GenAI features drawing AI Units from the start. The date is unknown and this may predate 2026 changes [I] — [SAPinsider](https://sapinsider.org/articles/sap-joule-and-successfactors-gen-ai-the-ai-revolution-for-successfactors/)
  - SuccessFactors Learning AI skill tagging "requires an AI Units license" [V] — [SAP Learning](https://learning.sap.com/courses/sap-successfactors-learning-academy/using-ai-features-in-sap-successfactors-learning_d5daea71-b395-4d19-86ed-8d6aba7d4e0d)
- **SAP, Gartner cautions (May 2026) [I]:**
  - Fees may "spiral" depending on how an "action" is defined.
  - SAP can change conversion factors at renewal.
  - SAP promised "Autonomous Domain Blueprints" with "T-shirt size guidance" for estimating costs.
  - Joule Studio runtime metrics were undisclosed.
  - Source: [The Register](https://www.theregister.com/saas/2026/05/19/sap-customers-warned-ai-agents-could-put-costs-on-autopilot/5242646)
- **Workday (2026) [I+]:**
  - Flex Credits are usage-based: a Self-Service Agent lookup costs 1 credit and an autonomous task 5.
  - About 300 customers had signed up for Flex Credits by Q2 2026, and fewer than 900 bought an agent in the past year.
  - Source: [UC Today](https://uctoday.com/workday-rising-verdict-the-latest-promises-tested)
  - Paradox's Candidate Experience Agent is sold separately ("available for purchase") [V] — [Workday](https://newsroom.workday.com/2025-10-01-Workday-Completes-Acquisition-of-Paradox)
- **Oracle, 2025 stance:** "we're embedding at no additional cost our delivered agents", with unlimited use (Yvette Cameron, Sept 2025) [I] — [SiliconANGLE](https://siliconangle.com/2025/09/16/oracle-expands-fusion-hcm-13-new-ai-agents-hr-automation/). AI Agent Studio is at no additional cost [V] — [Oracle](https://www.oracle.com/news/announcement/oracle-introduces-ai-agent-studio-2025-03-20/). Custom agents on non-standard models may incur utilisation costs [V] — [Oracle Fusion Insider](https://blogs.oracle.com/fusioninsider/2-ways-you-can-adopt-ai-agents-in-fusion-apps)
- **Oracle, 2026 shift:** Claw is included at no extra charge with Oracle's "agentic applications product", which "requires a separate purchase from a standard Fusion subscription", and "customers pay for AI units consumed as work is completed" (Sept 2026) [I] — [SiliconANGLE, 29 Sept 2026](https://siliconangle.com/?p=848522)
- **ServiceNow (Apr 2026) [I]:**
  - It "eliminated AI add-ons" and builds AI, data connectivity, workflows and governance into every product, with usage-based meters for assists.
  - Constellation expects base licence prices to rise. Holger Mueller: "Now we have to wait for customer adoption."
  - Source: [Constellation, 9 Apr 2026](https://www.constellationr.com/insights/news/servicenow-ends-ai-add-adds-context-engine-aims-scale-now-platform-usage)
  - HRSD is sold as HR Foundation, Advanced and Prime, by custom quote only [V] — [ServiceNow HRSD pricing](https://www.servicenow.com/products/hr-service-delivery/pricing.html)
  - The legacy Pro Plus AI SKU was a ~60% uplift over Pro, per ServiceNow's CFO [I] — [Constellation](https://www.constellationr.com/index%2ephp/insights/news/servicenow-cfo-outlines-method-pro-plus-sku-pricing)
- **Microsoft (Nov 2025) [V]:** the ESS agent needs a M365 Copilot licence, or Copilot Credits through Copilot Chat — [Microsoft](https://techcommunity.microsoft.com/t5/microsoft-365-copilot-blog/announcing-general-availability-of-the-employee-self-service/ba-p/4469413). List prices were not re-verified in this research.
- **Dayforce (Oct 2026) [V]:** promises "simple and predictable pricing" for AI, with no details published — [Dayforce](https://www.financialcontent.com/article/gnwcq-2026-10-27-dayforce-unveils-the-agentic-hcm-platform)
- **Specialists [V/I]:** Visier bundles its MCP connector with Vee "at no additional license cost" — [SHRM vendor directory](https://vendordirectory.shrm.org/company/918865/news/3720648/visier-launches-mcp-for-ai-agents-delivering-governed-people-data-across-the-enterprise). Beamery is quote-only — [AI Agent Index](https://theaiagentindex.com/agents/beamery)

### Inferences
- **"Included vs add-on" now means "base included, agents metered".**
  - SAP Base vs Premium mirrors Workday's Flex Credits and ServiceNow's usage meters, and now Oracle's AI units for agentic applications.
  - SAP's distinct features are a cross-portfolio pooled currency (useful for customers spanning S/4HANA and SuccessFactors) and the 12-month expiry (a drawback).
  - Free custom-agent runtime until end-2026 is a short-term incentive, and BTP-built SuccessFactors agents may face new charges from 2027.
- **Oracle's 2025 "no additional cost" message was the strongest competitive pricing claim against SAP.** It appears to have softened in 2026 for the advanced (Claw) agentic applications. The report should state both and date them.
- **Who pays is a cross-vendor adoption brake.** Workday's low Flex Credit uptake and the Dow quote suggest that, whatever the model, HR budgets do not own AI consumption. That matches DSAG's licensing-complexity concern for SAP.

### Gaps
- **SAP:** the public price per AI unit (in currency) and the HCM-specific AI-unit consumption rates for each SuccessFactors agent and feature were not found.
- **Not found at all:** UKG Bryte pricing (included or add-on) and ADP Assist and Lyric agent pricing.
- **Workday:** the price per Flex Credit.
- **Microsoft:** M365 Copilot and Copilot Credit list prices for 2026 were not re-verified.
- **Oracle:** whether the Apr 2026 HR agentic apps (pre-Claw) are included in the Fusion HCM subscription, or part of the separately purchased agentic applications product, is unclear.
