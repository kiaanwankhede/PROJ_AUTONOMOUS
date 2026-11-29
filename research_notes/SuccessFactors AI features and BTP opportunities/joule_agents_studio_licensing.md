# Joule, HR Joule Agents, Joule Studio and SAP Business AI licensing for SAP SuccessFactors (state as of 29 Nov 2026)

> How the sources were read: SAP Help pages for SuccessFactors Joule agents ("Setting Up and Using Joule in SAP SuccessFactors", "Joule Agents Overview", the release-information pages on restricted availability) redirect to an SAP login, and SAP Community (community.sap.com) blocks automated fetches. Those items are cited from search-result snippets and labelled "(snippet)". The SAP Help "Joule Capabilities" PDF (v1.0.0, 26 Nov 2026), the "What is Joule" PDF (20 Oct 2026), the Joule Studio documentation, the "Data Centers Supported by Joule" page, the SAP Business AI pricing page, SAP News, SAP Learning and Microsoft Learn were read in full. Use-case counts are my own extraction from the PDF's use-case table and may be off by a few rows.

## 1. What can Joule do in SuccessFactors today (delivered capabilities, HR policy Q&A), and which parts need extra licensing?

### Takeaway
As of the 26 Nov 2026 capability list, SAP delivers about 153 SuccessFactors use cases in Joule: 113 transactional, 39 navigational and 1 informational ("Ask HR Policies"). Every one is labelled commercial model **"Base"**, meaning it is included with the SuccessFactors subscription within an annual free message allowance. Extra licensing in AI Units applies to the agentic layer (Joule Assistants and Agents, Joule Work "Agentic Thinking") and to premium services such as Document Grounding indexing. So HR policy Q&A is a Base use case, but the grounding service behind it consumes AI Units.

### Cited Findings

**Capability types and how SuccessFactors uses them**
- Joule has four capability types. Transactional covers creating, retrieving and updating data and completing tasks. Navigational links to apps and pages. Informational is "Conversational search" over the SAP Help Portal "or documents uploaded to the Joule service if you've Set Up Document Grounding". Analytical insights are "powered by SAP Analytics Cloud". — [SAP Help, Joule Capabilities PDF v1.0.0, 2026-11-26](https://help.sap.com/doc/1b82af8383e2443eaa95a034a70beb1b/CLOUD/en-US/c0bb884c3e27438695f4750b547aac77.pdf)
- The SuccessFactors chapter says "Joule supports three types of capabilities: transactional, navigational, and informational". SAP's examples: "I want to request feedback from my manager" (Joule collects the questions and sends the request), a link to the Time Off page (navigational), and retrieving the organisation's HR policies (informational). — [SAP Help, Joule Capabilities PDF](https://help.sap.com/doc/1b82af8383e2443eaa95a034a70beb1b/CLOUD/en-US/c0bb884c3e27438695f4750b547aac77.pdf)
- SAP recommends permission scenarios per use case: ESS, MSS, Worker (view colleagues' information) and Administrator. They are "just recommendations". — [SAP Help, Joule Capabilities PDF](https://help.sap.com/doc/1b82af8383e2443eaa95a034a70beb1b/CLOUD/en-US/c0bb884c3e27438695f4750b547aac77.pdf)
- "Use cases in Joule follow the same configurations and permissions as those on the Web… It is not supported to disable a use case only in Joule while keeping it enabled on the Web, and vice versa." — [SAP Help, Joule Capabilities PDF](https://help.sap.com/doc/1b82af8383e2443eaa95a034a70beb1b/CLOUD/en-US/c0bb884c3e27438695f4750b547aac77.pdf)
- "Joule follows an independent monthly release schedule, which differs from the release timeline of SAP SuccessFactors." — [SAP Help, Joule Capabilities PDF](https://help.sap.com/doc/1b82af8383e2443eaa95a034a70beb1b/CLOUD/en-US/c0bb884c3e27438695f4750b547aac77.pdf)

**Delivered SuccessFactors use cases ("All Use Cases Available in Joule" table, pp. 36–251, my extraction)**
- Totals: about 153 use cases (113 transactional, 39 navigational, 1 informational). All have Commercial Model = "Base". 131 work in the mobile app and 22 do not. — [SAP Help, Joule Capabilities PDF](https://help.sap.com/doc/1b82af8383e2443eaa95a034a70beb1b/CLOUD/en-US/c0bb884c3e27438695f4750b547aac77.pdf)
- By product: Employee Central 62 (57 T / 5 N); Career & Talent Development 24 (11 T / 13 N); Platform 23 (20 T / 2 N / 1 I); Performance & Goals 15 (6 T / 9 N); Recruiting 10 (3 T / 7 N); Learning 7 (T); Compensation 4; Onboarding 4; EC Payroll 3 (T); Time Tracking 1 (T). — [SAP Help, Joule Capabilities PDF](https://help.sap.com/doc/1b82af8383e2443eaa95a034a70beb1b/CLOUD/en-US/c0bb884c3e27438695f4750b547aac77.pdf)
- Full list (T = transactional, N = navigational, I = informational), all from the same PDF ([source](https://help.sap.com/doc/1b82af8383e2443eaa95a034a70beb1b/CLOUD/en-US/c0bb884c3e27438695f4750b547aac77.pdf)):
  - Compensation / Rewards and Recognition: Approve Spot Awards (T); Create Spot Awards (T); View Award Balance (N). Compensation / Compensation: View Compensation Forms (N, no mobile).
  - Employee Central / Employee Data: Generate Compensation Insights (T, MSS); View/Change/Create/Delete Addresses, Email Addresses, Emergency Contacts, Phone Numbers (T); View/Change/Create/Delete Job Relationships (T); Change Cost Center, Chosen Name, Contract End Date, Job, Legal Name, Location, Probation, Pronouns, Working Time (T); Promotion (T); Transfer (T); View Cost Center, Job, Legal Name, Location, Marital Status (T); View Employment Information (N, no mobile); View Compensation Information (N, no mobile).
  - Employee Central / Company Organization: Create Same-Level Position (Copy Rule / Copy All Fields); Change Location, Job Details, Organizational Data, "To Be Hired" Status and Working Time of Position; Deactivate Position (all T, MSS).
  - Employee Central / Global Benefits: View Enrolled Benefits (T).
  - Employee Central / Process Automation: Approve EC Workflow Requests; Approve Foundation Object Workflow Requests; View, Configure and Turn Off Auto-Delegation (T).
  - Employee Central / Time Management: Approve Time Off Requests; Approve Time Sheets; View Holiday Calendar; View Time Off; View Leave Balance; Create Time Off (T); View Time Sheet, Team Absence Calendar, My Calendar (N).
  - EC Payroll: View Pay Statement; Explain Pay Statement; View Pay Statement (PDF) (T, ESS).
  - Learning: View Required Learning; Approve Internal Training, Internal Class, External Training and User Account Requests; Approve Course Completions with and without E-Signature (T).
  - Onboarding: Complete Required Onboarding Tasks; Assign Buddy; View Offboarding Tasks (T); Assist New Hires (N, no mobile).
  - Performance & Goals: View 360 Review Forms (N, no mobile); Create Activity, Give Feedback, Request Feedback (T); View Continuous Feedback (N); View, Edit and Add Comments to Performance Goals (T); Create/Delete Performance Goals, Cascade Goals, Create/Assign Team Goals (N); Assess Team Performance and View Performance Review Forms (N, no mobile).
  - Platform: Ask HR Policies (I); Fix Login Issues (T, Administrator); View Company, Worker, Birthday, Department, Division, Direct Manager, Display Name, Direct Reports, Email Addresses, Hire Date, Job Code, Location, Peers, Pronouns, Phone Numbers, Title, Timezone (T); Approve MDF Workflow Requests (T); View Job Profile Approvals (T); View Org Chart (N); Go to Home Page (N).
  - Recruiting: View job requisition approvals and job offer approvals (T); Give interview feedback (T); View job requisitions, job alerts, saved jobs, saved applications, job applications, my candidate profile and career opportunities (N, none on mobile).
  - Career & Talent Development: Approve Mentors; Approve Mentoring Requests; View, Edit and Add Comments to Development Goals; View Current Roles; View Target Roles (T); Create/Delete Development Goals, Add Learning Activities to Development Goals (no mobile), Sign Up for Mentoring Programs, View/Edit Mentoring Activities (N); Succession: Go to Position Tile, Go to Talent Search, View Succession Org Chart, View Succession Lineage Chart, View Performance-Potential and How-vs-What Matrix Grid Reports (N, no mobile); View Talent Pool Nominee Approvals (T); Opportunity Marketplace: Approve Acceptance of Assignment Offers, Assignment Applications and Assignment Publishing (T); View Opportunity Marketplace (N, no mobile).
  - Time Tracking: Clock In Clock Out (T).
- Sample prompts: "I'd like to create a spot award" and "Help me send an Appreciate Card to Aanya" (Create Spot Awards). "I need to fix a login issue for <login name>" (Fix Login Issues), where "Joule only addresses login issues caused by SAP SuccessFactors. IAS-related login issues are not yet supported." — [SAP Help, Joule Capabilities PDF](https://help.sap.com/doc/1b82af8383e2443eaa95a034a70beb1b/CLOUD/en-US/c0bb884c3e27438695f4750b547aac77.pdf)

**HR policy Q&A through document grounding ("Ask HR Policies")**
- The Ask HR Policies entry reads: Platform module, Informational, Commercial Model "Base", on mobile = Yes, best practice ESS. "When users ask Joule questions, Joule searches available documentation and its own knowledge base to find more personalized and contextualized answers based on the user profile data. It provides the summarization as the answer… along with the top three search results." Configuration is described in "Adding Metadata to Your HR Policy Documents". Sample prompts: "I am going to take maternity leave, and how many days off can I get at most?" and "What's the on-call and weekend policy?" — [SAP Help, Joule Capabilities PDF](https://help.sap.com/doc/1b82af8383e2443eaa95a034a70beb1b/CLOUD/en-US/c0bb884c3e27438695f4750b547aac77.pdf)
- Conversational search searches documents added through document grounding plus the SAP Help Portal. "If no documentation can be found, Joule will provide a response based on it's own knowledge base." For grounded documents it searches "English default documents and documents in the language defined in the settings". — [SAP Help, Joule Capabilities PDF](https://help.sap.com/doc/1b82af8383e2443eaa95a034a70beb1b/CLOUD/en-US/c0bb884c3e27438695f4750b547aac77.pdf)
- "Only responses that contain links to the source content contain SAP content." — [SAP Help, Joule Capabilities PDF](https://help.sap.com/doc/1b82af8383e2443eaa95a034a70beb1b/CLOUD/en-US/c0bb884c3e27438695f4750b547aac77.pdf)
- Setup sequence (snippet): activate Ask HR Policies in SuccessFactors Admin Settings; assign the "Manage Document Grounding" role-based permission; register an application in SAP Cloud Identity Services (IAS); fetch the SharePoint site ID and grant read access; configure destinations; create the metadata pipeline. Metadata such as location, country and legal entity is added on the "Manage Document Grounding" page so answers fit the user's profile. — [SAP Community, Joule Document Grounding with Contextualization – Setup Guide (snippet)](https://community.sap.com/t5/technology-blog-posts-by-sap/joule-document-grounding-with-contextualization-aka-metadata-to-your/ba-p/14304077)
- In 1H 2026, metadata support was extended to HR policy documents stored in Google Drive as well as Microsoft SharePoint (third-party release summary). — [clarity-solutions, SuccessFactors 1H 2026 Business AI & Joule guide](https://clarity-solutions.de/en/insight/sap-successfactors-1h-2026-release-business-ai-joule-guide/)
- Licensing: SAP lists "Document Grounding" among Premium AI "high-value AI services". AI Units are consumed when "documents being indexed", and AI features "consume AI Units per request or per record processed". — [SAP Business AI pricing page](https://www.sap.com/products/artificial-intelligence/pricing.html)
- An SAP-authored community post (snippet, undated in the snippet): "Document Grounding Service Indexing costs AI Unit". It "need[s] Joule to run" in the same BTP account. The minimum AI Unit purchase is 100 units "with a list price of 700 euro in Europe". — [SAP Community, Document Grounding: a (hidden) gem… (snippet)](https://community.sap.com/t5/technology-blog-posts-by-sap/document-grounding-a-hidden-gem-in-sap-business-ai-s-portfolio-for-smaller/ba-p/14232864)
- Older material, Oct 2024: SAP asset "Set up Joule to answer questions in your own policy documents". — [SAP asset (2024)](https://www.sap.com/assetdetail/2024/10/52fe48e8-db7e-0010-bca6-c68f7e60039b.html)

**What is included and what needs extra licensing**
- "Joule Base is included with the SuccessFactors license" with an annual allowance of free messages that does not carry over. Premium AI features need purchased AI Units once the free allocation is exceeded. SKUs: Joule Base 8019544; AI Unit (premium) 8019164. "The older SKU 8017178 is no longer sold." TDD SKUs are 8020592 (Base) and 8019670 (AI Unit). — [SAP KBA 3390798, Joule availability in SAP SuccessFactors](https://userapps.support.sap.com/sap/support/knowledge/en/3390798)
- Base AI is "available with every SAP cloud subscription at no additional cost—no AI Units required" and combines "Joule Work, base" with "Embedded AI". Premium AI covers "Joule Work, Agentic Thinking", Joule Assistants coordinating Joule Agents, and high-value services ("SAP Joule for Consultants, Document AI, Document Grounding, and more"). — [SAP Business AI pricing page](https://www.sap.com/products/artificial-intelligence/pricing.html)
- Activation runs through the AI Activation Dashboard in SAP for Me. It requires "the new AI Unit SKU (8019164) which was released on May 20th, 2025". On the legacy AI Unit SKU 8018592, features can be activated one by one but not as packages. "If the feature is a transactional based feature that is not a part of a package, charging will take place with the consumption of AI Units once the feature is used." — [SAP Help, Joule Capabilities PDF](https://help.sap.com/doc/1b82af8383e2443eaa95a034a70beb1b/CLOUD/en-US/c0bb884c3e27438695f4750b547aac77.pdf)
- Customer-managed Joule for SuccessFactors also needs an SAP BTP global account and subaccount, SAP Build Work Zone (standard edition), SAP Cloud Identity Services (IAS/IPS) and SuccessFactors already integrated with IAS. SAP recommends Employee Central with Quick Actions configured. — [SAP KBA 3390798](https://userapps.support.sap.com/sap/support/knowledge/en/3390798)

### Inferences
- In the 26 Nov 2026 list, every delivered Joule use case in SuccessFactors is Base. Paid AI in SuccessFactors therefore sits in two places: the agent/assistant layer and the premium AI services (grounding, Document AI). Embedded SuccessFactors AI features also sat there historically (see section 4). A plain Joule chat skill is not a paid item.
- Coverage is heavily weighted to Employee Central self-service (CRUD on personal and job data), approvals and navigation. Recruiting, succession and performance reviews are mostly navigational deep links, and many of those do not work on mobile.
- Ask HR Policies is Base as a Joule use case, but the grounding pipeline behind it (indexing, retrieval) is a metered Premium service. Budget for AI Units even for "plain" policy Q&A.
- No SuccessFactors use case is labelled "Analytical insights", although Joule supports that type through SAP Analytics Cloud. Analytical HR Q&A appears instead as the People Intelligence assistant/agent on the roadmap (section 2).

### Gaps
- Some rows may be lost to page splits. The PDF repeats the table per module, and I counted the consolidated table only.
- I found no SAP figure for the size of the annual "free message allowance" included with Joule Base for SuccessFactors.
- There is no SAP-published rate per document or per query for Document Grounding. A third-party figure of 0.005 AI Units per record processed appeared only in a search summary of non-SAP sites, so it is unverified.
- The SAP Help page "Adding Metadata to Your HR Policy Documents" (and the SuccessFactors Joule setup guide generally) requires login and could not be read.

## 2. Which HR Joule Agents and Joule Assistants has SAP announced or shipped, and which are GA, restricted, or planned?

### Takeaway
SAP's HR agent story has gone through three framings. First came a single GA agent (Performance and Goals, Nov 2025). Then four "Joule Agents" were announced for May 2026 (Jan 2026). From Sapphire (May 2026) onward the model is domain **Joule Assistants** that orchestrate many agents: SAP Learning lists 14 HR assistants with about 75 unique agent names (some agents serve several assistants). As of 1 Nov 2026, SAP marks 9 assistants (HR Operations, Career & Talent Development, HR Service, HR System, Learning, Onboarding, Payroll, Performance & Goals, Recruiting/Winston) and about 19 unique agents as "available" (my count). SAP's "available" label merges restricted availability (RA/Early Adopter Care) with phased GA. People Intelligence, Compensation, Workforce Planning, Workforce Management and Workforce Upskilling remain roadmap items. Assistants are not priced. Agents are metered at 0.02 (standard) or 0.05 (advanced) AI Units per action.

### Cited Findings

**Timeline (oldest first; earlier items are superseded framing)**
- **Nov 2025 (GA):** the Performance and Goals Agent was "the first SuccessFactors Joule Agent, generally available since November 2025". — [SAPinsider, 15 Jan 2026](https://sapinsider.org/articles/new-joule-agents-coming-to-bolster-ai-in-sap-successfactors/)
  - Activation (snippet, SAP-authored blog): Admin Center > AI Services Administration, plus the "AI Access" permission for the relevant roles, with Performance Management, Goal Management and Continuous Performance Management enabled. — [SAP Community, SuccessFactors Joule – Performance & Goals Agent Activation (snippet)](https://community.sap.com/t5/human-capital-management-blog-posts-by-sap/successfactors-joule-performance-amp-goals-agent-activation/ba-p/14282073)
  - Function (snippet): helps managers prepare performance conversations with "tailored insights, goal progress updates, and personalized talking points". — [SAP Innovation Guide H2 2025 (snippet)](https://www.sap.com/topics/innovation-guide/h2)
- **15 Jan 2026 (announced; superseded framing):** four new SuccessFactors Joule Agents were announced:
  - Career and Talent Development Agent (succession, future-leader development).
  - HR Service Agent (answers policy questions or opens a ticket).
  - People Intelligence Agent (runs in SAP Business Data Cloud and gives workforce analytics).
  - Payroll Agent (explains pay and flags issues before payroll runs).
  - "All newly announced SAP SuccessFactors Joule Agents are expected to be generally available in May 2026." — [SAPinsider, 15 Jan 2026](https://sapinsider.org/articles/new-joule-agents-coming-to-bolster-ai-in-sap-successfactors/)
- **14 May 2026 (Sapphire, announced):** SAP named Payroll, Core HR, Time, Recruiting, Onboarding, HR Service and Workforce Upskilling assistants. Assistants "orchestrate" Joule Agents. No status labels or dates were given. — [SAP News, Dan Beck, 14 May 2026](https://news.sap.com/2026/05/sap-successfactors-innovations-new-era-autonomous-hcm/)
  - SAP's Sapphire guide: "General availability for the following Joule Assistants is planned for June 2026." The list: Core HR, Payroll, Time, HR Service, Compensation, Recruiting, Onboarding, Learning, Performance and Goals, Career and Talent Development, Skills, HR System, and HR Knowledge Assistant (13).
  - The same guide gives GA November 2026 for the Workforce Upskilling Assistant, AI-enabled Workforce Planning (SAP Enterprise Planning) and AI-enabled Organizational Modeling (Employee Central), and Q3 2026 for AI Agent Hub org-chart and skills mapping. — [SAP Sapphire Innovation News Guide 2026](https://www.sap.com/topics/events/sapphire/innovation-news-guide-2026)
  - Counts differ by source: Constellation reports the same 13 (snippet), while Brandon Hall reports "15 new HR Joule Assistants" (snippet). — [Constellation Research (snippet)](https://www.constellationr.com/insights/news/sap-sapphire-2026-sap-makes-its-case-it-should-your-autonomous-enterprise-platform); [Brandon Hall Group (snippet)](https://brandonhall.com/sap-sapphire-2026-the-shift-from-automated-hr-to-autonomous-work-2/)
- **Aug–Sep 2026 (restricted availability):** SAP release-information pages are titled "Joule Assistants and Agents in Restricted Availability – August 2026" (dated 26 Aug 2026) and "– September 17, 2026". The latter includes an Onboarding Assistant with a Task Creation Agent (snippet). — [SAP Help, RA August 2026 (snippet)](https://help.sap.com/docs/successfactors-release-information/e9989dc2e5b046ec929e2ad5e8305d24/436aa5f220414cc89dcf805b6ceb10a1.html); [SAP Help, RA September 17, 2026 (snippet)](https://help.sap.com/docs/successfactors-release-information/e9989dc2e5b046ec929e2ad5e8305d24/d063455001fa4de7b70beb78106b08cf.html?ai=true)
  - "As part of the September 25, 2026 release, SAP introduced the Payroll Assistant in restricted availability." It includes the Payroll Alert Resolution Agent, which helps payroll administrators resolve Payroll Control Center alerts (snippet). — [SAP Community member blog, 2H 2026 EC Payroll (snippet)](https://community.sap.com/t5/human-capital-management-blog-posts-by-members/sap-successfactors-2h-2026-what-s-new-in-employee-central-payroll/ba-p/14496998)
  - Zalaris says the Payroll Assistant is limited to SAP's Early Adopter Care programme (snippet). — [Zalaris (snippet)](https://zalaris.com/resources/blog/sap-successfactors-release-schedule-2026-everything-you-need-to-know)
- **Oct 2026 (2H 2026 release, no status labels):** SAP lists the Onboarding Assistant (task prioritisation, onboarding task creation, custom form conversion), Payroll Assistant, HR Operations Assistant, HR System Assistant, Learning Assistant and Career and Talent Development Assistant, all working in "Joule Work". It also names an Interview Summary Agent and the SmartRecruiters Winston Companion, Winston Interview, Winston Screen and Winston Match. Winston Match results are now reportable in Report Builder. Delivery is "throughout the second half of 2026". — [SAP News, SuccessFactors 2H 2026 release (Oct 2026)](https://news.sap.com/2026/10/sap-successfactors-2h-2026-release/)
  - The 2H 2026 release reached preview on 12 Oct 2026 and production on 13–15 Nov 2026 (snippet). — [Zalaris (snippet)](https://zalaris.com/resources/blog/sap-successfactors-release-schedule-2026-everything-you-need-to-know)

**Authoritative structured list (SAP Learning, status "as of November 1, 2026")**
- On this page, bold marks items that are available, either as Restricted Availability or as GA with phased rollout. Other items are roadmap for 2026–2027, "indicative of product roadmap and are subject to change". Assistants and agents are many-to-many, and users invoke an assistant with "@<Assistant Name>". — [SAP Learning, Advancing HCM with Joule Assistants and AI Agents](https://learning.sap.com/courses/exploring-joule-and-ai-agents-in-sap-successfactors/advancing-hcm-with-joule-assistants-and-ai-agents_a191095f-4104-4f31-a93e-c41aee7646fc)
- Every row of the table below comes from that SAP Learning page ([source](https://learning.sap.com/courses/exploring-joule-and-ai-agents-in-sap-successfactors/advancing-hcm-with-joule-assistants-and-ai-agents_a191095f-4104-4f31-a93e-c41aee7646fc)). The bold flags were read through an automated extraction, so verify them before quoting.

| Assistant (status 1 Nov 2026) | Purpose (SAP wording, abridged) | Agents marked available | Agents on roadmap |
|---|---|---|---|
| HR Operations Assistant (available) | Consistent, compliant HR data hire-to-retire | Employee Data Integration; Workforce Change Request; Job Architecture Maintenance; Compensation Guidance; Skills Governance; Pay Equity*; HR Workflow Accelerator | HR Data Issue Resolution; Payment Fraud Prevention; Time Exception Management |
| Career & Talent Development Assistant (available) | Development plans, career paths, talent pipelines | (none bold) | Succession Planning; Career Development; Development Goal Creation; Talent Scouting; Mentor Match; Skills Evidence; Dynamic Talent Pool; Strategic Growth; Talent Review |
| People Intelligence Assistant (roadmap) | Monitors workforce KPIs, explains drivers | — | People Intelligence; Analytics Reasoning; People Intelligence Recommendations |
| Compensation Assistant (roadmap) | Comp planning, equity checks, budget decisions | Compensation Guidance | Pay Equity*; Compensation Planning |
| HR Service Assistant (available) | Answers HR questions, routes to self-service/agents | Payroll Explanation; HR Workflow Accelerator; Time Sheet Service; Time Off Service | HR Service Orchestration; AI Evidence |
| HR System Assistant (available) | Permissions, configuration transports, audits | (none bold) | Configuration Transport; Role-Based Permissions; HCM Audit; Time Configuration; HCM Security Check & Remediation; Mobile Adoption & Growth; Benefits Configuration; HR Task Scheduling; Core Configuration Recommendation; Theme |
| Learning Assistant (available) | Personalised journeys, compliance monitoring | (none bold) | Learning Compliance; Learning Assignment; Learning Skills; Learning Journey |
| Onboarding Assistant (available) | Guides new hires, tracks tasks | (none bold) | Onboarding Task Management; Task Creation; Onboarding Custom Form; Onboarding Orientation |
| Payroll Assistant (available) | Payroll readiness, alerts, rules, pay explanations | Payroll Explanation; Payroll Validation Rule; Payroll Alert Resolution; Employee Data Integration | Timesheet Reminder; Payroll Anomaly Detection; Payroll Readiness Orchestrator; Payroll Master Data |
| Workforce Planning Assistant (roadmap) | KPI monitoring, persona-aware actions | — | Strategy-to-Workforce Demand; AI Impact & Productivity; Supply Forecasting; Workforce Gap Closure; Skills Gap |
| Performance & Goals Assistant (available) | Align goals, track progress, prepare reviews | Goal Creation; Goal Progress; Calibration Equity; Performance Preparation Agent (New Version) | Feedback Discovery; Feedback Request; Performance Intelligence; Impact Intelligence |
| Recruiting Assistant – SmartRecruiters Winston (available) | Candidates and hiring teams | Winston Companion (Recruitment Companion/Q&A); Winston Match (Talent Matching); Candidate Conversational Assistant with Winston Chat | Knowledge Base; Scheduling; Shortlisting |
| Workforce Management Assistant (roadmap) | Time and absence, nudges on missing entries | — | Time Sheet Service; Time Off Service; Time Configuration; Time Sheet Reminder; Time Exception Management; Shift Planning |
| Workforce Upskilling Assistant (roadmap) | In-the-flow learning, skill gaps | — | Microlearning Generation; Adaptive Workforce Intelligence; HR Task Scheduling; Workforce Upskilling Orchestration |

\*The Pay Equity Agent is bold under HR Operations but not under Compensation, so the extraction is inconsistent. SAP Discovery Center listings put a "pay equity agent" in Q4 2026 (section 7).

**Corroborating agent lists and descriptions**
- KBA "[SAP-Managed Joule] SuccessFactors Joule Agents Overview and deepLinkActivationPermission Group Names". The visible part says "General availability for Autonomous Enterprise agents, Joule Work, and Joule Studio is now underway in a phased approach".
  - The keywords name: HR Knowledge Assistant, Position Optimizer Agent, Employee Data Integration Agent, Learning Assignment / Learning Compliance Management / Learning Skills Agents, Goal Progress Agent, Goal Creation Agent, Calibration Equity Agent, Configuration Transport Agent, HCM Audit Agent, Career Development Agent, Development Goal Creation Agent, Succession Planning Agent.
  - The full text requires login. — [SAP KBA 3810045 (preview)](https://userapps.support.sap.com/sap/support/knowledge/en/3810045)
- The SAP Help "Joule Agents Overview" lists the Job Architecture Maintenance Agent under Platform: "Analyze role-skill mappings and identify job architecture drift" (snippet). A community post names Job Profile Builder and Talent Intelligence Hub as prerequisites (snippet). — [SAP Help, Joule Agents Overview (snippet)](https://help.sap.com/docs/successfactors-platform/setting-up-and-using-joule-in-sap-successfactors/joule-agents-overview); [SAP Community, SuccessConnect 2026 member blog (snippet)](https://community.sap.com/t5/human-capital-management-blog-posts-by-members/successconnect-2026-joule-agents-are-here-is-your-sap-successfactors/ba-p/14502879)
- SAP Help has a page titled "HR Service Orchestration Agent"; its content was not accessible. — [SAP Help (title only)](https://help.sap.com/docs/successfactors-platform/setting-up-and-using-joule-in-sap-successfactors/hr-service-agent)
- A partner commentary (AKT Global) describes 14 agents as "SAP Early Adopter Care (EAC) with restricted availability". It gives one-line functions: RBP Agent (analyses access and recommends or applies permission changes); HCM Audit Agent (correlates change/read audit data); Payroll Explanation, Payroll Validation Rule and Payroll Alert Resolution; Learning Skills, Learning Assignment and Learning Compliance Management; Career Development; Development Goal Creation; Succession Planning ("assesses succession health"); Goal Creation; Goal Progress; and Calibration Equity ("flags potential rating inconsistencies"). — [AKT Global, SuccessFactors 2H 2026](https://aktglobal.com/sap_successfactors_2h_2026/)

**Configuration and licensing of HR agents**
- Business AI packages and agents are activated in SAP for Me (Portfolio & Products > Business AI). Features are then activated per tenant through SAP Central Business Configuration (automated) or by ticket. Support component: CA-JOULE-BAI.
- "This new process is available starting on April 1st, 2026, and the Identity Authentication Service process will be deprecated starting May 1st."
- During package activation the admin adjusts "the number of users… who will be using any of the underlying features or agents within the package". — [SAP Help, Joule Capabilities PDF](https://help.sap.com/doc/1b82af8383e2443eaa95a034a70beb1b/CLOUD/en-US/c0bb884c3e27438695f4750b547aac77.pdf)
- "Joule Assistants aren't sold or priced separately—all commercial measurement happens at the Joule Agent level." "Standard agents are priced at 0.02 AI Units per agent action. Advanced agents are priced at .05 AI Units per agent action." An action is "a single step an agent takes… such as calling a service, triggering a workflow, or generating a response". "When an agent is not running, no AI Units are consumed." Agents "can be extended with textual instructions without incremental charges". — [SAP Business AI pricing page](https://www.sap.com/products/artificial-intelligence/pricing.html)
- "SmartRecruiters customers with a license had access to SmartRecruiters Winston and continue to have access as before." — [SAP Learning](https://learning.sap.com/courses/exploring-joule-and-ai-agents-in-sap-successfactors/advancing-hcm-with-joule-assistants-and-ai-agents_a191095f-4104-4f31-a93e-c41aee7646fc)
- Autonomous HCM AI assistant packages for TDD (test/demo/dev) instances are being rolled out in phases to selected partners. — [SAP KBA 3390798](https://userapps.support.sap.com/sap/support/knowledge/en/3390798)
- Scale claim (analyst, May 2026, snippet): SAP "has shipped 224 agents with various levels of autonomy and 51 assistants across four major business areas". — [Josh Bersin, May 2026 (snippet)](https://joshbersin.com/2026/05/saps-autonomous-enterprise-it-now-calls-itself-an-ai-company/)

### Inferences
- The May 2026 GA promise for the four agents (Jan 2026) and the June 2026 GA plan for 13 assistants (Sapphire) were not met as first framed. By November 2026 most HR capability is labelled "available" through restricted availability or EAC and phased rollouts, and several promised items (People Intelligence, Compensation, Workforce Upskilling) are still roadmap. The report should not describe the June list as "GA".
- Names shifted between announcements. "Core HR Assistant" appears to have become "HR Operations Assistant", "Time Assistant" appears to map to "Workforce Management Assistant", and the "HR Service Agent" became the "HR Service Assistant" plus an "HR Service Orchestration Agent". "Skills Assistant" and "HR Knowledge Assistant" (the latter still in KBA keywords) do not appear in SAP Learning's list. This is my mapping, not SAP's.
- The KBA title "[SAP-Managed Joule]" and the permission-group activation suggest the new agents depend on SAP-managed Joule provisioning. That is an extra adoption step for customers on customer-managed Joule.
- The per-action price makes cost depend on agent design (number of steps), not on users. For an HR service desk handling many employee questions, the per-action count is the main cost driver.

### Gaps
- I could not read SAP's own per-agent status table: the SuccessFactors Joule Agents Overview and RA pages need login, and SAP Community is blocked. RA cannot be cleanly separated from phased GA for each agent.
- I found no source classifying each HR agent as "standard" (0.02) or "advanced" (0.05).
- The People Intelligence agent's dependency on SAP Business Data Cloud, and its licensing (whether BDC is required), is not confirmed beyond SAPinsider's description.

## 3. How can customers and partners extend Joule with Joule Studio for SuccessFactors (GA, connectivity and authentication, grounding, models, MCP/A2A, limits, lifecycle, costs)?

### Takeaway
There are two generations of Joule Studio:
- **Classic edition (in SAP Build):** the skill builder went GA in July 2025 and the agent builder in December 2025. It uses BTP destinations to SuccessFactors OData APIs, and SAP publishes SuccessFactors tutorials for it.
- **New Joule Studio (on the SAP Business AI Platform, accessed through Joule Work):** in early adoption from May 2026 and in phased GA since TechEd on 27 Oct 2026. Agents are pro-code-generated Python (LangGraph/LiteLLM). They reach SAP systems only through MCP tools behind SAP's Agent Gateway, with principal propagation as the only backend authentication method. A2A covers agent-to-agent calls.

The new Studio has material current limits: no third-party APIs or external MCP servers, no document grounding, in-process memory, extensions by instruction only, no Private Cloud ERP, and agent access policies possibly not yet enabled. Design time is free under fair use, runtime is billed on BTP consumption (free promotion through Dec 2026), and models come from SAP's catalogue (custom models are not supported).

### Cited Findings

**Editions and GA status**
- The Joule Studio skill builder has been "generally available since July 2025", with the agent builder to follow "later in the year" (snippet). — [SAP Joule Studio product page (snippet)](https://www.sap.com/canada/products/artificial-intelligence/joule-studio.html)
- Agent builder GA was announced on SAP Community. An SAP activation guide gives "19th Dec 2025" as GA for the agent builder and skill builder (snippet). A GenAI Hub blog series says January 2026 (conflict). — [SAP Community, Agent builder in Joule Studio is now GA (snippet)](https://community.sap.com/t5/artificial-intelligence-blogs-posts/agent-builder-in-joule-studio-is-now-generally-available-build-your-own/ba-p/14289282); [SAP Community, Activate Joule Studio in 5 steps (snippet)](https://community.sap.com/t5/technology-blog-posts-by-sap/activate-joule-studio-in-5-simple-steps/ba-p/14252945); [SAP Community, GenAI Hub series part 6 (snippet)](https://community.sap.com/t5/artificial-intelligence-blogs-posts/sap-generative-ai-hub-extending-joule-with-custom-skills-amp-ai-agents-part/ba-p/14354559)
- The classic edition requires the SAP Build developer license (SKU 8019311) and Joule enabled in SuccessFactors, according to a member blog (snippet). — [SAP Community, Leveraging Joule Studio for SAP SuccessFactors (snippet)](https://community.sap.com/t5/human-capital-management-blog-posts-by-members/leveraging-joule-studio-for-sap-successfactors/ba-p/14483628)
- Sapphire, May 2026: "Joule Studio is available via an early customer adoption program now", with GA planned for Q3 2026. Also planned for Q3 2026: the Joule Studio runtime and persistent agent memory, n8n, and SAP Domain Models GA. Vercel was planned for H2 2026. NVIDIA OpenShell is embedded in the runtime. Joule Studio agents "natively support MCP". — [SAP Sapphire Innovation News Guide 2026](https://www.sap.com/topics/events/sapphire/innovation-news-guide-2026)
- TechEd, 27 Oct 2026: Joule Studio is "AI-first", accessible through Joule Work, with no-code and pro-code tools, "more than 70 AI models", and observability of "agent behavior, model usage and spend". Early adopters can run n8n workflows, "broader availability to follow". — [SAP News, TechEd 2026, 27 Oct 2026](https://news.sap.com/2026/10/sap-teched-ai-developers-build-what-matters-autonomous-execution/)
- A secondary, AI-generated table of the TechEd guide gives these statuses:
  - "Now (phased)": Joule Studio overall, intent-based development, agent extensions, deployment on the Joule Studio runtime, role-based access, pre-deployment testing, and NVIDIA governance.
  - "Late Q4 2026": offline evaluations.
  - "Q1 2027": n8n design/run and tighter Business Data Cloud integration. — [itsfullofstars, TechEd 2026 News Guide](https://www.itsfullofstars.de/2026/10/sap-teched-2026-news-guide/)

**What the new Joule Studio is and how agents are built (SAP Help)**
- Joule Studio follows intent-based development: Intent → Requirements (a PRD) → Specification (which "discovers relevant SAP APIs from SAP Business Accelerator Hub") → Solution → Testing → deployment. It is used through the Joule Work "Develop" area or the `jl` CLI for pro-code developers. — [SAP Help, What Is Joule Studio?](https://help.sap.com/docs/joule-studio/joule-studio/what-is-joule-studio)
- Agents access "SAP S/4HANA and other systems through MCP (Model Context Protocol) tools via Agent Gateway" and discover and invoke other agents "via the A2A (Agent-to-Agent) protocol". They need "an SAP S/4HANA system configured with a BTP destination, functional Agent Gateway connectivity, and the appropriate authorizations".
- Generated code: `main.py` holds the Agent Card, Skills and A2A server config; `agent.py` holds the system prompt, a "LangGraph state machine" and "LLM integration via LiteLLM". Deployed agents "are automatically discoverable through Joule". — [SAP Help, Joule Studio Agents](https://help.sap.com/docs/joule-studio/joule-studio/agents)
- A customer-created MCP server "is not a running program". It is a description file (translation.json plus api-spec.json) that the Agent Gateway reads.
- APIs are found by traversing the SAP Knowledge Graph from business process to API (ORD IDs). Only OData or REST APIs are usable.
- "Path A – Customer-created MCP servers for SAP APIs: Available now. Path B – External APIs and external MCP servers: Available in a later release." — [SAP Help, Joule Studio MCP Servers](https://help.sap.com/docs/joule-studio/joule-studio/mcp-servers)
- Runtime authentication: "The Agent Gateway handles backend authentication". It requires that "A formation connecting your agent to the backend system exists" and "SPII (SAP's identity pass-through) is enabled". "Restriction: Principal propagation is the only backend authentication method currently available. Other methods, such as API keys or stored credentials, are not yet available." — [SAP Help, Joule Studio MCP Servers](https://help.sap.com/docs/joule-studio/joule-studio/mcp-servers)
- The n8n "SAP Application" node connects workflows to SAP systems exposed as MCP servers through the Agent Gateway, with Bearer token authentication and dynamic tool discovery. — [SAP Help, SAP Application node](https://help.sap.com/docs/joule-studio/joule-studio/sap-application)

**Permissions and user access**
- Granting a user access to an agent "does not expand their data permissions — the agent accesses SAP data using the invoking user's own credentials (principal propagation)". Runtime access is granted in SAP Cloud Identity Services (Agents tile > Manage Access). "Agent access policies for custom agents may not yet be available in your landscape. Until this feature is enabled, any user with access to Joule can invoke a deployed agent." — [SAP Help, Granting User Access to a Deployed Agent](https://help.sap.com/docs/joule-studio/joule-studio/testing-extension)
- Roles: JouleStudioDeveloper and JouleStudioAdministrator (the administrator also controls which models are enabled), plus solution roles Owner, Member and Viewer. All Joule-connected apps must authenticate through "a single SAP Cloud Identity Services tenant". — [SAP Help, Joule Studio Security](https://help.sap.com/docs/joule-studio/joule-studio/security)
- For delivered Joule in SuccessFactors, use cases follow the same configuration and permissions (RBP) as the web UI. — [SAP Help, Joule Capabilities PDF](https://help.sap.com/doc/1b82af8383e2443eaa95a034a70beb1b/CLOUD/en-US/c0bb884c3e27438695f4750b547aac77.pdf)

**SuccessFactors-specific connectivity (classic skills, tutorials, identity)**
- Architecture Center (updated 26 Oct 2026): Joule Studio skills use "Action Projects" that wrap OData APIs. Named targets are SAP S/4HANA, SAP SuccessFactors and SAP Ariba, with "destinations in SAP Business AI Platform Cockpit". Standalone (test) and shared (production) environments exist, and production needs deployment time and a Joule entitlement. "Always implement confirmation dialogs for transactional operations (create, update, delete)", and use async APIs for long-running operations. Custom agents are preferred over skill chaining for complex reasoning or state. — [SAP Architecture Center, Joule Skills with Joule Studio](https://architecture.learning.sap.com/docs/golden-path/ai-golden-path/build-and-deliver/joule-skills)
- SAP Developer tutorials that use SuccessFactors:
  - "Build a Sales Goal Advisor Agent with Joule Studio, CRM, and SAP SuccessFactors", where the agent "writes the goals directly into SAP SuccessFactors once confirmed" (snippet).
  - "Build a Performance and Goals Recommendations Agent with Joule Studio, CRM, and SAP SuccessFactors".
  - Related: "Create an HR Onboarding Assistant" and "Create an Extension for a Standard Agent". 32 Joule Studio tutorials in total. — [SAP Developers, Joule Studio topic hub](https://developers.sap.com/concepts/joule-studio/)
- Identity propagation from Joule to SuccessFactors (SAP-authored blog, snippet):
  - Joule "executes user identity propagation (principal propagation) down to SAP SuccessFactors".
  - IAS is the IdP for both the BTP subaccount and SuccessFactors (OIDC/SAML), and users need a matching Global ID in IAS.
  - "Enabling Joule does not give the user unrestricted access to SuccessFactors."
  - A related post describes the SAML 2.0 bearer-assertion and X-user-token pattern. — [SAP Community, Identity Propagation from Joule to SAP SuccessFactors (snippet)](https://community.sap.com/t5/technology-blog-posts-by-sap/identity-propagation-from-joule-to-sap-successfactors/ba-p/14511457)
- "The LPS_SFSF_dt destination still uses Basic Authentication… Accessing SAP SuccessFactors APIs using Basic Authentication will be deprecated in the future." — [SAP KBA 3390798](https://userapps.support.sap.com/sap/support/knowledge/en/3390798)

**Bring your own agent (pro-code on BTP) through A2A**
- Pro-code agents "integrated with Joule using the open Agent2Agent (A2A) protocol", described as "Bring Your Own Agent". Joule expects a reply within 60 seconds and needs an IAS App2App trust. The agent is registered through a Joule Scenario with a Dialog Function (action type `agent-request`) (snippet). — [SAP Architecture Center, Integrating AI Agents with Joule (A2A) (snippet)](https://architecture.learning.sap.com/docs/ref-arch/ae6821)

**Grounding and model choice**
- The LLM Models admin page lists models "provided through the platform catalog (for example, SAP, Anthropic, Google, or Cohere)" with a relative cost indicator and an enable toggle. "Custom models are not supported." Disabling a model does not affect agents already deployed. — [SAP Help, LLM Model Definition](https://help.sap.com/docs/joule-studio/joule-studio/llm-model-definition)
- Known issue: "Consumption of third-party APIs and MCP servers is not supported. Document grounding is not supported." — [SAP Help, Joule Studio Known Issues](https://help.sap.com/docs/joule-studio/joule-studio/known-issues)
- SAP says it does not share customer data to train or improve LLMs. — [SAP News, TechEd 2026](https://news.sap.com/2026/10/sap-teched-ai-developers-build-what-matters-autonomous-execution/)

**Limits (official)**
- Known issues ([SAP Help, Joule Studio Known Issues](https://help.sap.com/docs/joule-studio/joule-studio/known-issues)):
  - No attachments in the intent-based development web flow.
  - "Memory is limited."
  - Extensions: an agent can be extended "only by using instructions", "only once per tenant", with "no per-user targeting". Stacking is not supported, deployment needs the Admin and Developer roles, and pro-code extension capabilities are limited.
  - Users must log out and back in to invoke an agent after deployment.
  - Preview session data is not retained.
  - "Deployment with integration can take up to 30 minutes."
  - "Traces are retained for 90 days only."
  - "Joule Studio does not support the SAP S/4HANA Cloud Private Edition yet."
- Agent memory: "Conversation state is held in process memory. A process restart clears all conversation history. There is no persistence to an external store in this release." Thread TTL defaults to 3,600 seconds. — [SAP Help, Agent Memory](https://help.sap.com/docs/joule-studio/joule-studio/agent-memory)
- Promotional usage caps from 27 Oct to 31 Dec 2026: design time 300,000,000 tokens per user per month; runtime 2,500,000,000 tokens per customer per month and 500,000 workflow executions per customer per month. SAP may suspend the feature for the rest of the month once a cap is reached. — [SAP Help, Usage Caps for the Promotional Period](https://help.sap.com/docs/joule-studio/joule-studio/usage-caps-for-promotional-period)

**Deployment and lifecycle**
- SAP-managed provisioning runs in SAP for Me as a wizard (systems, formations), separately for each environment. Dev and Prod are recommended, and non-prod is "required before you can set up the productive environment".
- Prerequisites: an SAP product supporting Joule in a supported region; "AI Unit SKU (8019164) or Joule Base"; BTPEA, CPEA or PAYG; "the Joule Studio SKU (8021813)"; SAP for Me admin.
- "Applications support only one embedded Joule tenant at a time", and SAP recommends switching fully to SAP-managed Joule. — [SAP Help, SAP-Managed Provisioning for Joule Studio](https://help.sap.com/docs/joule-studio/joule-studio/sap-managed-provisioning-for-joule-studio)
- Releases are cut by bumping `solution.yaml` metadata.version and tagging in Git. An administrator runs a GitHub Actions or GitLab pipeline (`jl solution build`, `jl solution deploy --force`) to deploy to production. A reference pipeline is in SAP-samples/lifecycle-operations-for-joule-studio. — [SAP Help, Preparing for Deployment](https://help.sap.com/docs/joule-studio/joule-studio/promoting-solution-to-production); [SAP Help, Deploying a Solution to Production](https://help.sap.com/docs/joule-studio/joule-studio/deploy-solution-to-production)

**Costs**
- Custom-built AI is "FREE TO DESIGN, PAID AT RUNTIME". Production runtime "is billed on actual resource consumption—compute, storage, agent memory, workflow execution, and AI tokens—through the SAP BTP Enterprise Agreement (BTPEA), Cloud Platform Enterprise Agreement (CPEA), or PAYG". Joule Studio is available to customers who deployed Joule "via AI Units entitlement or zero-cost Joule Base SKU" and have BTPEA, CPEA or PAYG. — [SAP Business AI pricing page](https://www.sap.com/products/artificial-intelligence/pricing.html)
- "For select customers", running custom agents on the SAP-managed Joule Studio runtime is free "through December 2026". Design-time tooling is free "under fair-use limits". — [SAP News, TechEd 2026](https://news.sap.com/2026/10/sap-teched-ai-developers-build-what-matters-autonomous-execution/)
- As of May 2026, SAP said runtime metrics for Joule Studio had not yet been disclosed. Gartner flagged a lack of "clear definitions of how the customer-built agents' work will be measured". — [The Register, 19 May 2026](https://www.theregister.com/saas/2026/05/19/sap-customers-warned-ai-agents-could-put-costs-on-autopilot/5242646)

### Inferences
- For SuccessFactors, the proven path today is classic Joule Studio skills and agents calling SuccessFactors OData through BTP destinations with principal propagation (IAS, SAML bearer), for which SAP has published tutorials. The new Joule Studio documentation uses S/4HANA examples throughout. Whether SuccessFactors APIs can already be bound through the Knowledge Graph → MCP → Agent Gateway path is not documented in what I read.
- The new Studio only supports SAP APIs (Path A) and principal propagation, and does not support document grounding. A custom HR agent that needs external content (HR policy repositories, third-party HR tools, ticketing) or service-account access cannot currently be built in the new Studio alone. Pro-code BYOA on BTP through A2A, or the classic edition, fills that gap.
- If agent access policies are not enabled, a deployed custom HR agent can be invoked by any Joule user, although data access stays limited by the user's own SuccessFactors permissions through principal propagation. That combination matters for HR data governance.
- The intended way to customise SAP-delivered agents is instruction-only extension, once per tenant, applying to all users. The delivered SuccessFactors Joule use cases themselves are not customisable beyond their web configuration.

### Gaps
- I found no SAP-published numeric limits on skills per agent, tools per MCP server, or response formats for the new Studio. The classic-edition limits page was not reviewed.
- There is no SAP-provided, SuccessFactors-specific MCP server in Joule Studio or Integration Suite in the sources found.
- I found no per-request cost figure for custom agents (tokens to price) beyond "billed on BTP consumption". The promotional caps give scale only.
- The classic Joule Studio documentation (destinations, auth types such as OAuth2SAMLBearerAssertion for SuccessFactors) was not read directly. The details come from community snippets and the Architecture Center.

## 4. How does SAP Business AI licensing (AI Units, Base vs Premium) apply to SuccessFactors, what changed in 2025–2026, and how does it compare with BTP consumption for custom builds?

### Takeaway
AI Units are SAP's single prepaid virtual currency for Premium AI. They are bought annually (SKU 8019164, minimum 100 units, no public currency price), pooled per customer, consumed only when Premium AI runs, expire after 12 months, and overage is billed at the contract's excess rate. Since Sapphire (May 2026) SAP prices agents per action (0.02 or 0.05 AI Units) rather than per user. SAP says most generative AI features move into Base at no extra cost "later in 2026" and that per-user packages retire, except Joule for Consultants. SuccessFactors customers get Joule Base (all delivered Joule use cases) included. Agents, Joule Work Agentic Thinking and Document Grounding consume AI Units. Custom agents are billed as BTP consumption.

### Cited Findings

**Official SAP model (pricing page, read 29 Nov 2026)**
- Three tiers: Base AI ("available with every SAP cloud subscription"), Premium AI ("available with AI Units") and Custom-built AI ("free to design, paid at runtime"). — [SAP Business AI pricing page](https://www.sap.com/products/artificial-intelligence/pricing.html)
- "AI Units are SAP's single virtual currency for accessing and running Premium AI capabilities across SAP solutions. Purchased annually via SKU 8019164, they sit in one shared pool… consumed only when Premium AI actively performs work—such as multi-agent orchestration, agents executing workflows or documents being indexed. Unused AI Units expire after 12 months. Base AI does not consume AI Units." — [SAP Business AI pricing page](https://www.sap.com/products/artificial-intelligence/pricing.html)
- SAP for Me is "your central hub for activating AI capabilities and tracking AI Unit consumption, balances, and billing in near real time". — [SAP Business AI pricing page](https://www.sap.com/products/artificial-intelligence/pricing.html)
- Agents: standard 0.02 and advanced 0.05 AI Units per agent action. AI Features consume units "per request or per record processed". Joule for Consultants costs 35 AI Units per assigned user per month, with 22,900 pooled requests per user per month and 2 AI Units per 1,000 requests over the allowance. — [SAP Business AI pricing page](https://www.sap.com/products/artificial-intelligence/pricing.html)
- Overage: "you may continue using Premium AI services, with additional usage charged at the applicable AI Unit rate per the excess use terms of the contract". Pricing is "subject to change without notice". — [SAP Business AI pricing page](https://www.sap.com/products/artificial-intelligence/pricing.html)

**SuccessFactors specifics**
- Joule Base is included with the SuccessFactors licence, with an annual free-message allowance and no carry-over. AI Units are needed for Premium AI beyond that allowance. Joule Base SKU 8019544; older Joule SKU 8017178 is no longer sold. — [SAP KBA 3390798](https://userapps.support.sap.com/sap/support/knowledge/en/3390798)
- All 153 delivered Joule use cases in SuccessFactors are labelled "Base". — [SAP Help, Joule Capabilities PDF](https://help.sap.com/doc/1b82af8383e2443eaa95a034a70beb1b/CLOUD/en-US/c0bb884c3e27438695f4750b547aac77.pdf)
- KBA 3498931 "AI Availabilities in SuccessFactors" covers generative AI, Joule, Skills Inference, Opportunity Marketplace recommendations and Job Analyzer, but its full text (any Base/Premium mapping) needs login. — [SAP KBA 3498931 (preview)](https://userapps.support.sap.com/sap/support/knowledge/en/3498931)

**2025–2026 changes (dated)**
- **20 May 2025:** the new AI Unit SKU 8019164 was released, replacing the legacy SKU 8018592 for package activation. — [SAP Help, Joule Capabilities PDF](https://help.sap.com/doc/1b82af8383e2443eaa95a034a70beb1b/CLOUD/en-US/c0bb884c3e27438695f4750b547aac77.pdf)
- **2025 era (superseded):** Document Grounding was described as "very different than the other AI features in the PUPM packages", which confirms that per-user-per-month premium AI packages existed. The post gives a minimum purchase of 100 AI Units at about €700 list in Europe (snippet). — [SAP Community, Document Grounding hidden gem (snippet)](https://community.sap.com/t5/technology-blog-posts-by-sap/document-grounding-a-hidden-gem-in-sap-business-ai-s-portfolio-for-smaller/ba-p/14232864)
- **1 Apr 2026:** a new simplified activation flow through SAP for Me and Central Business Configuration; the IAS-based activation was deprecated from 1 May 2026. — [SAP Help, Joule Capabilities PDF](https://help.sap.com/doc/1b82af8383e2443eaa95a034a70beb1b/CLOUD/en-US/c0bb884c3e27438695f4750b547aac77.pdf)
- **Sapphire, May 2026:** SAP announced pricing changes that "make generative AI available at no extra cost while shifting monetization to tasks executed by agentic AI" (snippet of the Gartner First Take). — [Gartner, First Take: SAP Moves to Higher-Value-Based AI Pricing… (snippet)](https://www.gartner.com/en/documents/7843381)
  - SAP "no longer charges by the number of authorized users" but by agent "actions". AI Unit purchases are estimated from expected agent actions per "autonomous domain", supported by "Autonomous Domain Blueprints" and "T-shirt size guidance". — [The Register, 19 May 2026](https://www.theregister.com/saas/2026/05/19/sap-customers-warned-ai-agents-could-put-costs-on-autopilot/5242646)
- **Later in 2026 (SAP-stated via third party):** "most generative AI capabilities that now need AI Units will move into Base AI at no extra cost 'later in 2026'". Per-user packages retire, except Joule for Consultants. Minimum purchase is 100 AI Units annually. SAP publishes no currency price per unit, which is set in the order form. 0.02 per action means one unit covers 50 standard actions. — [Redress Compliance, SAP AI Units explained (26 Jun 2026, updated 25 Sep 2026)](https://redresscompliance.com/sap-ai-units-explained)
  - Dates conflict: other third-party sources cite Q3 2026, or January 2027 for the move to Base (search summaries only). — [Redress Compliance, Joule pricing pillar 2026](https://redresscompliance.com/sap-joule-ai-units-licensing-pillar-2026)
- **Oct 2026:** Joule Studio runtime is free "through December 2026" for select customers. — [SAP News, TechEd 2026](https://news.sap.com/2026/10/sap-teched-ai-developers-build-what-matters-autonomous-execution/)
- SAP CTO Philipp Herzig reportedly confirmed that the SAP AI Agent Hub is included in the Business AI Platform at no additional charge (secondary, snippet). — [SAPinsider, Sapphire 2026 (snippet)](https://sapinsider.org/blogs/sap-sapphire-2026-autonomous-enterprise-ai-agents/)

**Analysts, user groups and advisors on pricing**
- Gartner (Victoria Rowan) warns that "Depending on how SAP defines an 'action,' the number of events incurring fees risks quickly spiraling upwards". SAP charges higher unit prices for AI Units used beyond commitment, and "SAP's contracts give SAP the ability to alter the conversion factors". SAP replied: "Any changes to conversion rates would only take effect upon renewal for existing customers." Gartner advises checking price protection and getting the current SAP AI Services List from the SAP Trust Center. — [The Register, 19 May 2026](https://www.theregister.com/saas/2026/05/19/sap-customers-warned-ai-agents-could-put-costs-on-autopilot/5242646)
- DSAG Technology Days 2026, as reported by NextLytics (snippet): AI Units bill per request, and the key missing prerequisite is cost transparency. "Without a clear, accessible pricing model, no CIO will allow their team to work exploratively with these features." — [NextLytics on DSAG Technology Days 2026 (snippet)](https://www.nextlytics.com/blog/dsag-technology-days-2026-saps-ai-strategy-in-the-reality-check)
- DSAG Investment Report 2026 (secondary, snippet): only 3% of SAP customers run SAP Business AI in production, and 77% of AI-active firms rely on non-SAP tools such as Microsoft Copilot. Pricing structure is cited as one reason. — [change-orchestration.com on DSAG Investment Report 2026 (snippet)](https://change-orchestration.com/en/articles/dsag-investitionsreport-2026-sap-ai)
- Advisor observations (not SAP): in quotes reviewed, roughly 200 AI actions per Advanced FUE were bundled (an S/4HANA metric), and overage ran about $0.08–0.18 per action. — [Redress Compliance](https://redresscompliance.com/sap-ai-units-explained)

**Comparison with a custom build on BTP / Generative AI Hub**
- Custom-built agents, apps and n8n workflows run on Joule Studio runtime. Usage is billed on compute, storage, agent memory, workflow execution and AI tokens through BTPEA, CPEA or PAYG, not in AI Units. — [SAP Business AI pricing page](https://www.sap.com/products/artificial-intelligence/pricing.html)
- Joule Studio provisioning needs the Joule Studio SKU (8021813), linked to BTPEA, CPEA or PAYG, plus AI Units or Joule Base. — [SAP Help, SAP-Managed Provisioning for Joule Studio](https://help.sap.com/docs/joule-studio/joule-studio/sap-managed-provisioning-for-joule-studio)
- Pro-code BYOA agents run "in their own independent runtime environments" and are integrated with Joule via A2A (snippet). — [SAP Architecture Center (snippet)](https://architecture.learning.sap.com/docs/ref-arch/ae6821)

### Inferences
- SuccessFactors cost has three layers:
  1. Joule Base: free within the message allowance; covers all delivered use cases.
  2. AI Units: SAP HR agents per action, Joule Work agentic thinking, and Document Grounding indexing.
  3. BTP consumption: custom agents' tokens and compute.

  A custom HR agent built in Joule Studio avoids AI Unit per-action fees but takes on BTP token and compute costs. Those costs are zero until 31 Dec 2026 for promotion participants and cannot yet be forecast reliably.
- At an illustrative €7 per AI Unit (the 2025 list figure above; actual prices are negotiated), a standard agent action costs about €0.14 and an advanced one about €0.35. A 10-step advanced HR agent task would then cost about €3.50. This is arithmetic from cited figures, not an SAP quote, and it shows why per-action design matters.
- The planned move of most generative AI into Base (later in 2026) should cut the cost of embedded SuccessFactors AI (writing assistance and similar). Monetisation then concentrates on agents, which is exactly where Gartner and DSAG flag forecasting risk.

### Gaps
- I found no SAP list of which SuccessFactors embedded AI features moved, or will move, from Premium to Base, and no confirmed effective date (Q3 2026 vs "later in 2026" vs January 2027).
- There is no official currency price per AI Unit (SAP says contract-specific), and current regional list prices are unconfirmed.
- I found no ASUG statement on AI Unit pricing; the only ASUG item found was a Nov 2026 A2A webcast.
- The Business Data Cloud commercial tie-in for People Intelligence (whether BDC is required and how it is priced) was not found.
- No IDC or diginomica analysis specific to SuccessFactors AI pricing was found.

## 5. How does Joule interoperate with Microsoft 365 Copilot/Teams, Google, and other agent ecosystems?

### Takeaway
Joule and Microsoft 365 Copilot/Teams have a managed, bidirectional integration (GA since Q2 2025). SuccessFactors self-service, such as leave balance, can be asked as "@Joule" inside Copilot, and Joule can pull Microsoft 365 context. It requires a Copilot licence plus Joule, covers built-in Joule capabilities only, and has UI limits. Google interoperability is A2A-based: Gemini Enterprise can call Joule agents through SAP's Agent Gateway. It is CX- and marketing-led so far, and HR-specific Google items are minor (Google Drive grounding; a "Gemini Notebook" indication for 2027). SAP now positions A2A and MCP plus a governed Agent Gateway as the general way to work with third-party agents.

### Cited Findings

**Microsoft 365 Copilot and Teams**
- The integration is "bidirectional". In Copilot or Teams, "@Joule What is my remaining leave balance?" is "answered from SAP SuccessFactors". In Joule, users can use Microsoft 365 context (emails, Teams chats). It is based on trust between SAP Cloud Identity Services and Microsoft Entra ID. — [Microsoft Learn, Joule & Microsoft Copilot integration (updated 11 Sep 2026)](https://learn.microsoft.com/en-us/azure/sap/microsoft-ai/joule/joule-copilot-overview)
- Supported apps include SAP SuccessFactors, S/4HANA Cloud Public and Private, and Ariba (selected scenarios). Prerequisites: "A Microsoft 365 Copilot license for users and the corresponding SAP licenses for Joule", BTP with IAS, and Entra ID admin. — [Microsoft Learn](https://learn.microsoft.com/en-us/azure/sap/microsoft-ai/joule/joule-copilot-overview)
- Limits: "The integration is limited to SAP Joule built-in capabilities. Custom skills or agents built in Copilot Studio aren't routed through this integration." Known issues are tracked in SAP Note 3722273. — [Microsoft Learn](https://learn.microsoft.com/en-us/azure/sap/microsoft-ai/joule/joule-copilot-overview)
- UI limits in Copilot:
  - About 28 KB per chat post.
  - Lists and tables show only the first 10 items.
  - No SAP icons; Teams cannot show SVG.
  - Adaptive Cards allow at most six actions.
  - Some advanced cards (analytical, calendar) are unavailable.
  - Copilot answers inside Joule arrive as markdown text. — [SAP Help, What is Joule PDF (2026-10-20)](https://help.sap.com/doc/75f5965fbb514fbcb89f1e47c094ea3f/CLOUD/en-US/9d8c0ef2443b49f993a27de8f38f83af.pdf)
- SAP listed Joule within Microsoft 365 Copilot and Teams as generally available in its Q2 2025 highlights (July 2025, snippet). — [SAP News, Business AI release highlights Q2 2025 (snippet)](https://news.sap.com/2025/07/sap-business-ai-release-highlights-q2-2025/)
- Discovery Center lists the feature as included with Joule Base at no additional cost; it still requires a Joule Base or AI Units subscription (snippet). — [SAP Discovery Center, Joule and Microsoft 365 Copilot (snippet)](https://discovery-center.cloud.sap/ai-feature/4dfa3fea-c5d2-40e3-959d-317b07b6b64e/)
- The Workforce Upskilling Assistant was planned to deliver content through "Joule, Microsoft Teams, Slack, SMS, mobile push, Google Chrome, and email" (GA November 2026 per Sapphire). SAP Learning still listed it as roadmap on 1 Nov 2026. — [SAP Sapphire Innovation News Guide 2026](https://www.sap.com/topics/events/sapphire/innovation-news-guide-2026); [SAP Learning](https://learning.sap.com/courses/exploring-joule-and-ai-agents-in-sap-successfactors/advancing-hcm-with-joule-assistants-and-ai-agents_a191095f-4104-4f31-a93e-c41aee7646fc)

**Google**
- 22 Apr 2026: SAP and Google Cloud expanded their partnership for multi-agent AI. Joule Agents run in SAP CX, Gemini Enterprise acts as a hub across both platforms, and SAP BDC Connect for BigQuery provides zero-copy access. The marketing use case is expected in H2 2026 (snippet). — [SAP News, SAP and Google Cloud expand partnership (snippet)](https://news.sap.com/2026/04/sap-google-cloud-expand-partnership-deploy-multi-agent-ai/)
- The Sapphire guide says the Google Cloud integration (April 2026) "integrates SAP Engagement Cloud, SAP CX, Joule and Gemini Enterprise for cross-platform marketing agents", with no GA date. — [SAP Sapphire Innovation News Guide 2026](https://www.sap.com/topics/events/sapphire/innovation-news-guide-2026)
- A TechEd 2026 hands-on lab shows a Gemini Enterprise agent calling a Joule agent through the Agent Gateway using three-legged OAuth (snippet). — [GitHub, SAP-samples/teched2026-XP268 (snippet)](https://github.com/SAP-samples/teched2026-XP268)
- ASUG ran a session on A2A between Joule and Gemini Enterprise on 11 Nov 2026 (snippet). — [ASUG event page (snippet)](https://www.asug.com/events/agent-to-agent-interoperability-connecting-sap-joule-and-google-clouds-gemini-enterprise-for-autonomous-workflows)
- HR-specific: Google Drive is supported as an HR-policy source for grounding metadata (1H 2026, third-party). A "Gemini Notebook" item is only "a 2027 roadmap indication from a conference slide" (snippet). — [clarity-solutions](https://clarity-solutions.de/en/insight/sap-successfactors-1h-2026-release-business-ai-joule-guide/); [SuccessConnect 2026 member blog (snippet)](https://community.sap.com/t5/human-capital-management-blog-posts-by-members/successconnect-2026-joule-agents-are-here-is-your-sap-successfactors/ba-p/14502879)

**Other agent ecosystems and the protocols underneath**
- TechEd 2026: open protocols "including Agent2Agent (A2A) and Model Context Protocol (MCP)". Third-party agents "invoke Joule Agents through a governed agent gateway". A new SAP Enterprise AI Gateway handles authentication, policy, routing and usage tracking (future tense; Q1 2027 per the secondary table). Also announced: a Joule–Databricks Genie integration and Docusign, Parloa and Redwood extensions. — [SAP News, TechEd 2026](https://news.sap.com/2026/10/sap-teched-ai-developers-build-what-matters-autonomous-execution/); [itsfullofstars](https://www.itsfullofstars.de/2026/10/sap-teched-2026-news-guide/)
- Sapphire 2026 statuses:
  - "Bi-directional A2A in Joule": GA planned Q4 2026; "Joule Work and Joule A2A interoperability": GA planned Q4 2026.
  - The AI Agent Hub registry (covering MCP servers): GA now.
  - Integration Suite curated MCP server exposure: GA planned Q2 2026. — [SAP Sapphire Innovation News Guide 2026](https://www.sap.com/topics/events/sapphire/innovation-news-guide-2026)
- SmartRecruiters' Winston is the agentic layer behind the SuccessFactors Recruiting Assistant (Companion, Match, Chat available; Scheduling and Shortlisting on the roadmap). — [SAP Learning](https://learning.sap.com/courses/exploring-joule-and-ai-agents-in-sap-successfactors/advancing-hcm-with-joule-assistants-and-ai-agents_a191095f-4104-4f31-a93e-c41aee7646fc); [SAP News 2H 2026](https://news.sap.com/2026/10/sap-successfactors-2h-2026-release/)

### Inferences
- For a SuccessFactors customer on Microsoft 365, the Copilot route is the quickest way to put Joule's Base HR self-service in front of employees. It cannot surface customer-built Joule Studio agents or Copilot Studio agents through the managed connector, so custom HR agents need their own channel or A2A.
- Google interoperability is real at the protocol level (A2A through the Agent Gateway) but is productised for CX, not HR. Any HR scenario with Gemini would currently be a custom A2A build.

### Gaps
- There is no SuccessFactors-specific statement on whether Joule HR assistants or agents (as opposed to Base use cases) can be invoked from Microsoft 365 Copilot.
- The Joule-in-Copilot GA date is reported inconsistently: SAP says Q2 2025, and one secondary source says "earlier in 2026". SAP's own release note was seen only as a snippet.
- I found no information on Slack-native Joule for SuccessFactors beyond the Upskilling Assistant's planned channels.

## 6. What are the known limitations of Joule in SuccessFactors (languages, data centers, mobile, coverage, accuracy, customer feedback)?

### Takeaway
Joule supports 14 languages beyond US English (Czech, Italian and Turkish in preview) and runs in 19 BTP data centres. It does not support Global Assignment or Concurrent Employment, proxy access, parallel sessions, or voice in SuccessFactors Mobile, and 22 of 153 use cases do not work in the mobile app. Coverage is mostly Employee Central self-service and approvals. Recruiting, succession, compensation planning and analytics are thin or navigational only. Public customer evidence on accuracy is sparse. The strongest signals are DSAG's finding that 3% run SAP Business AI in production, analyst cost-risk warnings, SAP's own LLM caveats, and partner warnings that agent value depends on data quality.

### Cited Findings

**Languages**
- "Joule currently supports fourteen languages (other than English US)": German, French, Spanish (Spain), Portuguese (Brazil), Japanese, Korean, Chinese (Simplified), Vietnamese, Greek, Polish, Arabic, Indonesian, Thai, Dutch. Czech, Italian and Turkish are "preview" and "not yet officially supported". Date formats have only partial support. Joule falls back to English, and "it is possible to experience errors or the incorrect use of language rules". — [SAP Help, Joule Capabilities PDF](https://help.sap.com/doc/1b82af8383e2443eaa95a034a70beb1b/CLOUD/en-US/c0bb884c3e27438695f4750b547aac77.pdf)
- "Any language [that] is not listed in above guide is not supported yet in Joule." — [SAP KBA 3390798](https://userapps.support.sap.com/sap/support/knowledge/en/3390798)

**Data centres**
- Joule-supported data centres are AE01 (Converge Cloud), AP10, AP11, AP12 (AWS), AP20, AP21 (Azure), AP30 (GCP), BR10 (AWS), EU01 (Converge, SAP Live), EU10 (AWS, preview landscape), EU11 (AWS, EU access only), EU20 (Azure), EU30 (GCP, preview landscape), IN30 (GCP), JP10 (AWS), JP31 (GCP), US10 (AWS), US21 (Azure) and US30 (GCP). Joule "runs in an iframe… and communicates to business applications through destination service", which allows cross-data-centre consumption. — [SAP Help, Data Centers Supported by Joule](https://help.sap.com/docs/JOULE/3fdd7b321eb24d1b9d40605dce822e84/8b4d8708f6d646a995fdc50f8c508f1f.html)
- Joule reached the first selected data centres for SuccessFactors on 17 Nov 2023. "We currently do not have a confirmed timeline for Joule availability on the unsupported data centers." See also SAP Note 3519499. — [SAP KBA 3390798](https://userapps.support.sap.com/sap/support/knowledge/en/3390798)
- SAP AI Core, Joule and SAP Datasphere on SAP Sovereign Cloud (UK, Australia, Canada) are expected in Q4 2026 (secondary table of the TechEd guide). — [itsfullofstars](https://www.itsfullofstars.de/2026/10/sap-teched-2026-news-guide/)

**Mobile**
- 22 delivered use cases are not available in the mobile app, including compensation forms, employment information, all candidate-side recruiting views, succession charts and matrix reports, and performance review forms. "Joule Voice mode… is not supported in SAP SuccessFactors Mobile." Siri can launch Joule on iOS. — [SAP Help, Joule Capabilities PDF](https://help.sap.com/doc/1b82af8383e2443eaa95a034a70beb1b/CLOUD/en-US/c0bb884c3e27438695f4750b547aac77.pdf)
- "The Joule Work mobile app is generally available now". The desktop app's GA was planned for H2 2026, and LiveKit voice in the mobile app for H2 2026 (May 2026). — [SAP Sapphire Innovation News Guide 2026](https://www.sap.com/topics/events/sapphire/innovation-news-guide-2026)

**Functional constraints (official)**
- No Global Assignment or Concurrent Employment support: data is based on the primary employment. One chat session at a time. No proxy access, although auto-delegation is supported. A use case cannot be disabled only in Joule. Conversational search over SAP Help does not support SuccessFactors content (KBA 3504802). — [SAP Help, Joule Capabilities PDF](https://help.sap.com/doc/1b82af8383e2443eaa95a034a70beb1b/CLOUD/en-US/c0bb884c3e27438695f4750b547aac77.pdf)
- File uploads in Joule are limited to 10 MB per file and 10 files, of listed types. — [SAP Help, What is Joule PDF](https://help.sap.com/doc/75f5965fbb514fbcb89f1e47c094ea3f/CLOUD/en-US/9d8c0ef2443b49f993a27de8f38f83af.pdf)
- Joule Studio constraints (no third-party APIs or MCP servers, no document grounding, in-process memory, extension rules, 90-day traces, up to 30 minutes per deployment) — see section 3. — [SAP Help, Joule Studio Known Issues](https://help.sap.com/docs/joule-studio/joule-studio/known-issues)

**Accuracy and customer feedback**
- Grounded HR Q&A falls back to Joule's "own knowledge base" when no document is found, and only answers with source links contain SAP content. — [SAP Help, Joule Capabilities PDF](https://help.sap.com/doc/1b82af8383e2443eaa95a034a70beb1b/CLOUD/en-US/c0bb884c3e27438695f4750b547aac77.pdf)
- A customer on SAP Community reported that after goal-setting went well, "not all our process are under standar and Joule is not providing answers" (snippet). — [SAP Community Q&A, Integrating SAP Joule with SuccessFactors (snippet)](https://community.sap.com/t5/human-capital-management-q-a/integrating-sap-joule-with-successfactors/qaq-p/14475352)
- Partner assessment: payroll agents need configuration and validation work ("pilot with experienced payroll reviewers"). Succession and career agents depend on "credible role, skills, and talent data". A calibration flag "is a prompt for judgment, not a decision". — [AKT Global](https://aktglobal.com/sap_successfactors_2h_2026/)
- DSAG 2026: 3% of SAP customers run SAP Business AI in production, and 77% of AI-active firms use non-SAP tools (secondary, snippet). — [change-orchestration.com (snippet)](https://change-orchestration.com/en/articles/dsag-investitionsreport-2026-sap-ai)
- Josh Bersin (May 2026, snippet): "after 3+ years of effort with Joule, agents, and various business data layers, the company has made a major pivot". — [Josh Bersin (snippet)](https://joshbersin.com/2026/05/saps-autonomous-enterprise-it-now-calls-itself-an-ai-company/)
- A third-party review site calls SuccessFactors one of the more polished Joule scenarios (snippet). — [ERP Research (snippet)](https://www.erpresearch.com/en-us/sap-joule)
- Joule-for-Consultants reviews on TrustRadius cite accuracy (5%) and generic answers (6%). That is a different product, used here only as a proxy (snippet). — [TrustRadius (snippet)](https://www.trustradius.com/products/sap-joule-for-consultants/reviews/review-insights)

### Inferences
- Modules and objects with no or minimal delivered Joule use cases (from the 26 Nov 2026 list):
  - Compensation planning and merit transactions (navigational only).
  - Succession, calibration and talent reviews (navigational only, no mobile).
  - Recruiting operations: no requisition creation or candidate actions beyond interview feedback and approvals.
  - Benefits beyond viewing enrolment.
  - Time Tracking beyond clock-in/out.
  - EC Payroll beyond pay statements.
  - Workforce analytics, People Analytics and reporting: no analytical use cases.
  - HR service delivery and case management: roadmap agents only.
  - Admin and configuration tasks apart from "Fix Login Issues".

  Several of these are exactly where the roadmap assistants sit (People Intelligence, Compensation, HR System, HR Service Orchestration). That sets a clear "gap until roadmap delivers" window for custom builds.
- The lack of Global Assignment / Concurrent Employment support is significant for multinational SuccessFactors tenants. Global mobility populations get answers based only on primary employment.
- I found no independent, quantitative accuracy study of Joule in SuccessFactors. Reported problems are anecdotal or structural (non-standard processes, data quality, English fallback).

### Gaps
- No ASUG survey on Joule in SuccessFactors was found.
- No Gartner, IDC or Constellation research specific to SuccessFactors Joule accuracy was found.
- Customer feedback specifically on HR Joule assistants and agents in restricted availability is not public.
- The China data centre situation is not stated: there is no Chinese DC in the Joule list, and I found no explicit SAP statement on it.

## 7. What is the 2026–2027 roadmap for Joule and agents in SuccessFactors?

### Takeaway
For SuccessFactors, the near-term roadmap (late 2026 to 2027) covers three things:
- Finishing the assistant and agent catalogue: People Intelligence, Compensation, Workforce Planning, Workforce Management and Workforce Upskilling assistants, plus about 55 not-yet-available agent names (my count from SAP Learning).
- Governance and admin assistants: a Governance Assistant in Q4 2026 and an Access Governance & Security Assistant in Q1 2027.
- Platform pieces for builders: bidirectional A2A, the Enterprise AI Gateway, n8n, Business Data Cloud integration, external MCP/API support in Joule Studio, and agent access policies.

SAP now ships Joule assistants and agents monthly, separate from the twice-yearly SuccessFactors releases. Every roadmap item is subject to change, and none of the items below should be treated as shipped.

### Cited Findings
- SAP Learning (as of 1 Nov 2026) lists roadmap (non-available) HR items: People Intelligence, Compensation, Workforce Planning, Workforce Management and Workforce Upskilling assistants. Roadmap agents include HR Data Issue Resolution, Payment Fraud Prevention, Talent Scouting, Mentor Match, Dynamic Talent Pool, Talent Review, Analytics Reasoning, Compensation Planning, HR Service Orchestration, AI Evidence, Configuration Transport, HCM Security Check & Remediation, Benefits Configuration, Learning Journey, Onboarding Orientation, Payroll Anomaly Detection, Payroll Readiness Orchestrator, Supply Forecasting, Skills Gap, Feedback Discovery, Performance Intelligence, Scheduling, Shortlisting and Shift Planning. They are "indicative of product roadmap and are subject to change". — [SAP Learning](https://learning.sap.com/courses/exploring-joule-and-ai-agents-in-sap-successfactors/advancing-hcm-with-joule-assistants-and-ai-agents_a191095f-4104-4f31-a93e-c41aee7646fc)
- SAP Discovery Center listings by quarter (snippet):
  - Q4 2026: a time sheet reminder agent and a pay equity agent.
  - Q1 2027: an insurance benefit configuration agent.
  - Q2 2027: compensation planning and onboarding orientation agents.
  - Q4 2027: AI-assisted error handling for position budgeting. — [SAP Discovery Center, SuccessFactors solutions – Joule (snippet)](https://discovery-center.cloud.sap/ai-feature/d513b99f-7ec5-40ba-9e8d-7d9858ba7dca/)
- A SuccessConnect 2026 member blog (snippet) reports GA targets of Q4 2026 for a Governance Assistant and Q1 2027 for an "Access Governance and Security Assistant". It reports an agentic administration console for U.S. benefits targeted for GA in Q4 2026. — [SAP Community, SuccessConnect 2026 member blog (snippet)](https://community.sap.com/t5/human-capital-management-blog-posts-by-members/successconnect-2026-joule-agents-are-here-is-your-sap-successfactors/ba-p/14502879)
- Planned in the Sapphire 2026 guide (May 2026):
  - GA November 2026 for the Workforce Upskilling Assistant, AI-enabled Workforce Planning (SAP Enterprise Planning, using SuccessFactors data products) and AI-enabled Organizational Modeling.
  - H2 2026 for Joule Work desktop GA.
  - Q4 2026 for bidirectional A2A in Joule. — [SAP Sapphire Innovation News Guide 2026](https://www.sap.com/topics/events/sapphire/innovation-news-guide-2026)
- TechEd 2026 platform roadmap (secondary table of SAP's guide):
  - Late Q4 2026: offline evaluations in Joule Studio.
  - Q4 2026: AI Governance Assistant (EU AI Act).
  - Q1 2027: SAP Enterprise AI Gateway, n8n design/run, tighter Joule Studio–BDC integration, expanded SAP Knowledge Graph and an enterprise knowledge repository. — [itsfullofstars](https://www.itsfullofstars.de/2026/10/sap-teched-2026-news-guide/)
  - SAP's press release adds that the Knowledge Graph "will add data from more SAP and non-SAP sources". — [SAP News, TechEd 2026](https://news.sap.com/2026/10/sap-teched-ai-developers-build-what-matters-autonomous-execution/)
- Joule Studio planned changes: external APIs and external MCP servers in "a later release" (Path B), and agent access policies "may not yet be available". — [SAP Help, MCP Servers](https://help.sap.com/docs/joule-studio/joule-studio/mcp-servers); [SAP Help, Granting User Access](https://help.sap.com/docs/joule-studio/joule-studio/testing-extension)
- Release cadence: Joule follows "an independent monthly release schedule". — [SAP Help, Joule Capabilities PDF](https://help.sap.com/doc/1b82af8383e2443eaa95a034a70beb1b/CLOUD/en-US/c0bb884c3e27438695f4750b547aac77.pdf)
  - Zalaris says assistants and agents are released monthly and that 1H 2027 release dates had not been published (snippet). — [Zalaris (snippet)](https://zalaris.com/resources/blog/sap-successfactors-release-schedule-2026-everything-you-need-to-know)
- SAP published a road-map asset titled "Road map: Unlocking the value of AI in SAP SuccessFactors HCM" (Oct 2026). It was not retrievable (HTTP 403). — [SAP asset (title only)](https://www.sap.com/assetdetail/2026/10/debde77f-6d7f-0010-bca6-c68f7e60039b.html)
- A partner page describes Joule Work and a "planned TechWolf acquisition" (skills intelligence) as strategic direction, not delivered 2H 2026 features. This is third-party and not verified with SAP. — [AKT Global](https://aktglobal.com/sap_successfactors_2h_2026/)

### Inferences
- SAP repeatedly slipped GA promises during 2026 (May 2026 for the agents, June 2026 for the assistants), so 2027 dates should be read as targets. Plan custom builds so they can be retired once SAP's equivalent ships. The most likely overlaps are People Intelligence (analytics Q&A), HR Service Orchestration (case handling), Compensation Planning and Workforce Planning.
- Platform items scheduled for Q1 2027 (Enterprise AI Gateway, Joule Studio Path B for external APIs and MCP, BDC integration) are the ones that would make custom SuccessFactors agents easier to build in the new Studio. Until they ship, BYOA through A2A or classic Joule Studio remains the practical route for anything beyond SAP APIs.

### Gaps
- SAP Road Map Explorer (roadmaps.sap.com) could not be queried. Quarter-level dates for most HR agents come only from Discovery Center snippets and secondary blogs.
- No SAP-published 2027 SuccessFactors release plan for Joule (1H or 2H 2027) was found.
- The status of the SAP–TechWolf transaction could not be confirmed from a primary source.
