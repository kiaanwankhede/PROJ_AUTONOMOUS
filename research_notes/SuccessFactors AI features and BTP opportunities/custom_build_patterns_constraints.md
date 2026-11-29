# Custom AI on SAP BTP for SAP SuccessFactors: real-world builds, architecture patterns, build-vs-buy factors and regulatory/ethical constraints (status as of 29 November 2026)

## 1. Which documented custom BTP AI builds for SuccessFactors exist, and what outcomes did they report?

### Takeaway
Few public, customer-named custom AI builds on SAP BTP for SuccessFactors exist. Most of the evidence falls into three groups:
- partner products on SAP's partner and Store pages, with vendor-claimed metrics such as "up to 85 percent" résumé-screening efficiency;
- SAP missions, samples and demos;
- SAP Innovation Award entries, which mostly showcase SAP-delivered Joule and SuccessFactors AI rather than bespoke BTP builds.

The only concrete customer outcome found is Mitie's "more than 13,000 HR interactions" in Joule's first month (2026 award). Its write-up names only Joule and SuccessFactors, so it is not confirmed to be a custom BTP build.

### Cited Findings

#### SAP Innovation Awards: HR entries, 2024–2026
- **Scale.** The 2026 Innovation Awards recognise up to 44 finalists and 19 winners across 15 entry categories — [SAP Innovation Awards official rules](https://www.sap.com/discover/sap-innovation-awards/official-rules.html)
- **Mitie Group, 2026 UK&I "People Experience Pioneer" award (announced 11 May 2026).**
  - Problem: providing HR support to employees at scale.
  - Solution: Joule, SAP's AI assistant, integrated with SAP SuccessFactors to give employees instant answers.
  - Products named: only Joule and SuccessFactors. There is no mention of document grounding, the Generative AI Hub or SAP Build.
  - Result: "more than 13,000 HR interactions" in the first month — [SAP News UK, 11 May 2026](https://news.sap.com/uk/?p=135793)
- **Mitie's global 2026 Innovation Awards entry** describes an "AI-powered HR assistant integrated with SAP SuccessFactors" that handled over 13,000 interactions in its first month. This figure is self-reported — [Mitie Group – SAP Innovation Awards 2026](https://www.sap.com/documents/2026/02/b81efd6d-3e7f-0010-bca6-c68f7e60039b.html); [alternate entry document](https://www.sap.com/documents/2026/02/a84eca16-3f7f-0010-bca6-c68f7e60039b.html)
- **IBM (2026 entry).** IBM consolidated fragmented HR systems onto SuccessFactors, linking eight core modules and third-party platforms across 80+ countries, with "automation and AI" reshaping the HR function. BTP services are not described in the available summary — [IBM – SAP Innovation Awards 2026](https://www.sap.com/documents/2026/03/580041a5-417f-0010-bca6-c68f7e60039b.html)
- **Capgemini (2026, People Experience Pioneer category)** rebuilt its global HR model on SuccessFactors to support a skills-based workforce — [Capgemini – SAP Innovation Awards 2026](https://www.sap.com/documents/2026/02/6298a51d-407f-0010-bca6-c68f7e60039b.html)
- **RHI Magnesita (2026)** moved its HR processes onto SuccessFactors "with AI added" for a more automated, user-centric ecosystem — [RHI Magnesita – SAP Innovation Awards 2026](https://www.sap.com/documents/2026/02/da4291a7-3e7f-0010-bca6-c68f7e60039b.html)
- **ComfortDelGro (2026 finalist, People Experience Pioneer)** unified HR on cloud SuccessFactors for 13,400+ employees — [ComfortDelGro – SAP Innovation Awards 2026](https://www.sap.com/documents/2026/03/929940a5-417f-0010-bca6-c68f7e60039b.html)
- **BT Group (2025 winner, People Experience).**
  - BT "implemented AI-driven solutions in SAP SuccessFactors", focusing on AI-assisted skills matching for recruitment and on reducing administrative tasks with the Joule copilot. These are SAP-delivered features, not a custom build — [BT Group – SAP Innovation Awards 2025](https://www.sap.com/documents/2025/03/9e3de447-fb7e-0010-bca6-c68f7e60039b.html)
  - Earlier SAP work for BT mapped a skills and job architecture of 83 specialisms and 557 skills — [SAP BT customer story](https://www.sap.com/asset/dynamic/2023/12/f0f30bc4-9f7e-0010-bca6-c68f7e60039b.html)
  - BT's 2024 entry (#4451) covered performance and talent management and becoming a skills-based organisation — [SAP Innovation Awards 2024 – BT Group](https://www.sap.com/documents/2024/01/8a8ab93e-a67e-0010-bca6-c68f7e60039b.html)
- **Saudi Aramco (2025 entry #5463)** upgraded its talent management suite with SuccessFactors. The project "set the stage for incorporating Generative AI in future phases", so no GenAI result is reported — [Saudi Aramco – SAP Innovation Awards 2025](https://www.sap.com/documents/2025/03/9877f54c-fc7e-0010-bca6-c68f7e60039b.html)
- **2024 roundup, "Enhancing HR with SAP BTP".**
  - SAP says BTP customers "performed exceptionally well" in the 2024 awards when combining BTP with SuccessFactors.
  - Named entries: Mercado Libre (winner, "Experience Wizard" category), a people-offboarding hub on SuccessFactors Employee Central; and Piller Blowers & Compressors, an intranet on SuccessFactors Work Zone.
  - No AI component was identifiable in the available summary — [SAP Innovation Awards for 2024: Enhancing HR with SAP BTP](https://www.sap.com/documents/2024/11/0ec017b5-e07e-0010-bca6-c68f7e60039b.html); [2024 SAP Innovation Awards finalists and winners in HR (BTP)](https://www.sap.com/assetdetail/2025/01/f6ee84ce-f27e-0010-bca6-c68f7e60039b.html)

#### Partner solutions built on SAP BTP (SAP partner/Store listings)
- **Integritty SmartHire (Aquaris Ventures Inc. dba Integritty).**
  - Solution: LLM-powered résumé screening, hosted on SAP BTP as a SuccessFactors extension that connects to an existing SuccessFactors system to enhance recruiting workflows.
  - BTP services: SAP AI Core and SAP AI Launchpad.
  - Result: the vendor claims a "resume screening efficiency gain of up to 85 percent". This is a vendor claim, and no independent data was found — [SAP partner listing: SmartHire](https://www.sap.com/turkey/products/hcm/partners/aquaris-ventures-inc-dba-integritty-smarthire-llm-powered-resume-screening-on-sap-successfactors.html)
- **Integritty OfferAutomate** claims to "increase your onboarding efficiency by 3X with advanced offer letter creation". This is a vendor claim, and BTP usage was not confirmed in the retrieved text — [SAP partner listing: OfferAutomate](https://www.sap.com/products/hcm/partners/aquaris-ventures-inc-dba-integritty-offerautomate.html)
- **Indra TalentScan.**
  - Solution: AI résumé classification. Once a résumé is submitted, the AI engine "analyzes, classifies, and summarizes" it, extracts key data and makes it available to recruiters in SuccessFactors Recruiting.
  - Related products listed: SuccessFactors Onboarding, SAP AI Launchpad and SAP BTP.
  - No metrics were found — [SAP partner listing: Indra TalentScan](https://www.sap.com/sweden/products/hcm/partners/indra-soluciones-tecnologas-talentscan.html)
- **Tech Envo LLC "Aura" Joule HR Agent.**
  - Solution: a custom Joule Agent that extends SuccessFactors HCM with Joule Skills on SAP BTP, "enabling secure, real-time HR data access through natural language queries".
  - The listing cites a prebuilt library of 100+ custom Joule Skills for Employee Central.
  - No customer metrics were found — [SAP partner listing: Aura Joule HR Agent](https://www.sap.com/products/hcm/partners/tech-envo-llc-aura-joule-hr-agent-for-sap-successfactors-hcm.html); [Italian listing](https://www.sap.com/italy/products/hcm/partners/tech-envo-llc-aura-joule-hr-agent-for-sap-successfactors-hcm.html)
- **Semos Cloud AI Agent Suite (SAP Discovery Center mission 6063).**
  - Solution: 24 conversational AI agents deployed as a side-by-side extension on SAP BTP and reached inside SAP Joule.
  - Data: the agents draw on the SAP HANA Cloud Knowledge Graph, which unifies Semos "culture signals" with SuccessFactors master data, performance, goals and rewards data.
  - Prerequisites: a BTP account with SAP AI Core and the Generative AI Hub, SAP Joule, and SuccessFactors Employee Central with API access — [SAP Discovery Center mission 6063](https://discovery-center.cloud.sap/missiondetail/6063/)
- **sovanta GenAI DocumentChat (ASUG Tech Connect demo, reported 3 Dec 2024).**
  - Solution: a bot on SAP BTP that answers questions about documents such as HR policies. Documents are "chunked" into the SAP HANA Vector Engine, and customers choose their LLM through the Generative AI Hub (e.g., OpenAI, Mistral). No fine-tuning is needed.
  - Delivery: the vendor calls it "out of the box", deliverable "within one week".
  - Quality controls: the prompt was reworked to restrict answers to the uploaded documents and to say when no answer exists, and answers show the source page.
  - Other features: a Confluence adapter keeps policies current, and the vendor says uploads are GDPR-compliant — [diginomica](https://diginomica.com/asug-tech-connect-brings-clarity-llm-accuracy-and-shows-how-saps-genai-hub-can-bring-ai-all)
- **VersaFile "docuflow AI for SAP"** offers an HR package with "policy-aware retrieval" across HR policies, procedures, onboarding, benefits, leave and compliance content, with grounded answers and source citations. The listing gives no customer metrics — [SAP partner listing: docuflow AI](https://www.sap.com/croatia/products/artificial-intelligence/partners/versafile-inc-docuflow-ai-for-sap.html)
- **Blueprint Technologies BTAAP** is a talent-acquisition agency portal "powered by SAP BTP". It is a portal and process tool, not a GenAI product — [SAP partner listing: BTAAP](https://www.sap.com/products/hcm/partners/blueprint-technologies-private-limited-btaap-talent-acquisition-agency-portal-powered-by-sap-btp.html)
- **Other AI partner apps for SuccessFactors whose BTP dependency was not confirmed:**
  - Kore.ai Recruit Assist: a gen-AI recruiting web app offering FAQs, job search, one-click apply and interview scheduling — [listing](https://www.sap.com/norway/products/hcm/partners/koreai-inc-recruit-assist.html)
  - Leena AI: a gen-AI virtual assistant that fills candidate information into pre-boarding and onboarding forms — [listing](https://www.sap.com/products/hcm/partners/leena-ai-inc-hr-service-delivery.html)
  - retrain.ai: gen-AI talent intelligence for recruiting and internal mobility — [listing](https://www.sap.com/mena/products/hcm/partners/retrainaiinc-retrainai-talent-intelligence-platform-integration-for-sap-successfactors.html)
  - Magneto AI recruitment — [listing](https://www.sap.com/products/hcm/partners/magneto-global-s-a-s-magneto-aipowered-recruitment.html)
  - Talentadore Hire — [listing](https://www.sap.com/products/hcm/partners/talentadore-oy-talentadore-hire-for-sap-successfactors.html)

#### SAP Discovery Center missions and SAP use cases
- **Mission 6063 (Semos Cloud)** is the only Discovery Center mission found that adds custom AI agents to SuccessFactors on BTP (see above) — [Discovery Center mission 6063](https://discovery-center.cloud.sap/missiondetail/6063/)
- **Mission 4451, "Activate Joule for SAP SuccessFactors"**, covers setup of SAP-delivered Joule rather than a custom build — [Discovery Center mission 4451](https://discovery-center.cloud.sap/missiondetail/4451/)
- **BTP use case "Calculate employee seniority with event-driven extensions"** is SAP's reference for event-driven SuccessFactors extensions. It contains no AI — [SAP BTP use case](https://www.sap.com/india/products/technology-platform/use-cases/hr-employee-seniority.html); [SAP blog](https://blogs.sap.com/2021/10/01/btp-use-case-series-calculate-employee-seniority-with-event-driven-extensions/)

#### SAP-samples and other GitHub repositories
- **SAP-samples "smartrecruiters-ai-recruiting-custom-agent" (Apache-2.0).**
  - Purpose: a recruiting agent on SmartRecruiters APIs that flags stalled candidates, disengagement risk and hiring timelines, described as "an art of the possible".
  - Stack: a LangChain/LangGraph ReAct agent, a FastAPI backend, and SAP AI Core (gpt-4o-mini) for language understanding and response generation.
  - Analysis is deterministic Python, and the page states the LLM "doesn't do the analysis":
    - risk scores above 50 mean "reach out this week" and above 80 mean "prioritize today";
    - stage times above 1.5× benchmark are "moderate" and above 2.5× are "critical";
    - forecasting assumes 40% review-to-interview, 50% interview-to-offer and 85% offer-to-hire conversion.
  - Other features: Teams Adaptive Cards, a mock-data mode, and a SuccessFactors-Recruiting-to-SmartRecruiters migration toolkit.
  - Effort: setup is "clone, pip install, run", and it works with mock data. The repo links "Production Improvements" and "Code Review" documents, which suggests it is not production-ready — [GitHub: SAP-samples/smartrecruiters-ai-recruiting-custom-agent](https://github.com/SAP-samples/smartrecruiters-ai-recruiting-custom-agent)
- **SmartRecruiters is SAP-owned.** SAP completed the acquisition on 11 Sept 2025. SmartRecruiters "will continue to operate as a standalone recruiting solution, fully interoperable with SuccessFactors" — [SAP News](https://news.sap.com/2025/09/sap-completes-smartrecruiters-acquisition/); Staffing Industry Analysts reports it will be integrated with the SuccessFactors HCM suite — [SIA](https://www.staffingindustry.com/news/global-daily-news/sap-completes-smartrecruiters-acquisition)
- **No SuccessFactors-specific SAP-samples repo was found.** A GitHub search of the SAP-samples organisation on 29 Nov 2026 found no repositories with "successfactors", "sfsf", "hcm" or "employee" in their name or description. "recruit" returned only the SmartRecruiters agent above — [GitHub search](https://github.com/search?q=org%3ASAP-samples+successfactors&type=repositories)
- **Generic agent samples that SuccessFactors builders reuse:**
  - btp-agentic-ai-use-cases: an escalation assistant and a deep-research agent, neither HR-related, built with Joule Studio and code-based agents — [repo](https://github.com/SAP-samples/btp-agentic-ai-use-cases)
  - btp-joule-a2a-pro-code-agent: Joule integration over A2A — [repo](https://github.com/SAP-samples/btp-joule-a2a-pro-code-agent)
  - codejam-code-based-agents: Python/JS agents on Kyma, orchestrated by Joule — [repo](https://github.com/SAP-samples/codejam-code-based-agents)
  - partner-reference-application-joule-a2a-agent-workshop: code agents for a side-by-side CAP app — [repo](https://github.com/SAP-samples/partner-reference-application-joule-a2a-agent-workshop)
  - agent-interoperability: connects Amazon Quick, Microsoft Copilot and Google Gemini Enterprise to SAP agents through A2A and SAP Agent Gateway — [repo](https://github.com/SAP-samples/agent-interoperability)
  - teched2026-AD165: Joule with SAP Build Work Zone — [repo](https://github.com/SAP-samples/teched2026-AD165)
  - lifecycle-operations-for-joule-studio: git-based deployments — [repo](https://github.com/SAP-samples/lifecycle-operations-for-joule-studio)
  - joule-studio-setup-terraform — [repo](https://github.com/SAP-samples/joule-studio-setup-terraform)
- **SAP's CAP LLM plugin** supports RAG on HANA Cloud's vector engine. It includes an illustrative "Leave Policy Compliance Verification Assistant", which is an example rather than a customer deployment — [SAP blog: CAP LLM plugin](https://blogs.sap.com/t5/technology-blogs-by-sap/cap-llm-plugin-empowering-developers-for-rapid-gen-ai-cap-app-development/ba-p/13667606)

#### SAP Community and SAP-authored content
- **"Joule Skills: Simplifying Employee Data Updates from Chat to Case"** describes HR scenarios, such as employee name changes and HR case creation, where custom Joule skills call SuccessFactors APIs. The full text could not be retrieved — [SAP Community](https://community.sap.com/t5/artificial-intelligence-blogs-posts/joule-skills-simplifying-employee-data-updates-from-chat-to-case/bc-p/14257888)
- **SAP's RAG reference blog** uses a parental-leave policy as its example. An indexing pipeline ingests data from multiple sources, chunks it, generates embeddings and stores them in the SAP HANA Vector Database. At query time it searches for the relevant chunks — [SAP Community: Harness RAG in Joule and Generative AI Hub](https://community.sap.com/t5/technology-blogs-by-sap/harness-retrieval-augmented-generation-in-joule-and-generative-ai-hub/ba-p/13901774)
- **SAPinsider pattern.** Vacation balances come from SuccessFactors or cloud ERP, while vacation policies, "not typically stored in ERP systems", go through BTP RAG that vectorises the policy documents — [SAPinsider PDF](https://sapinsider.org/wp-content/uploads/2024/10/SAP-AI-work-for-your-Business_v3-1.pdf)
- **An unmeasured claim.** One community article says answering an HR question could take "up to 20 minutes", and that RAG answers it "in seconds". It gives no measured before-and-after data — [SAP Community article](https://community.sap.com/t5/artificial-intelligence-and-machine-learning-blogs/unlocking-the-power-of-retrieval-augmented-generation-rag-in-ai-a-game/ba-p/13923299)

#### SAP-delivered equivalents of the same use cases
- **HR policy Q&A.** Joule for SuccessFactors handles tasks "from time-off requests to answers based on HR policy documents", and requires Joule Base or AI Units — [Discovery Center AI feature: Joule for SuccessFactors](https://discovery-center.cloud.sap/ai-feature/d513b99f-7ec5-40ba-9e8d-7d9858ba7dca/); SAP's product page is titled "Get answers about an organization's HR policy documents" — [SAP: Joule Q&A](https://www.sap.com/products/hcm/successfactors-solutions-joule-qa.html)
- **Document grounding.** Joule finds relevant document extracts and answers with sources — [SAP: document grounding](https://www.sap.com/products/artificial-intelligence/document-grounding.html)
- **Screening and résumé skills.** SuccessFactors Recruiting has standard applicant screening and skill identification from résumés — [SAP: applicant screening](https://www.sap.com/swiss/products/hcm/successfactors-recruiting-applicant-screening.html); [SAP: skill identification from resume](https://www.sap.com/suisse/products/hcm/successfactors-solutions-skill-identification-from-resume.html); [Discovery Center AI feature: applicant screening](https://discovery-center.cloud.sap/ai-feature/3ea4fec4-1f6d-4865-9459-54ac5b337641/)
- **Job descriptions.** Standard AI job-description generation requires an SAP AI Unit license and the "AI-Assisted HCM Content Generator" option — [SAP Learning: AI in SuccessFactors Recruiting](https://learning.sap.com/courses/sap-successfactors-recruiting-recruiter-experience-administration/using-ai-to-increase-efficiency-in-sap-successfactors-recruiting)
- **Performance preparation.** SAP's Performance Preparation Agent collects data, generates talking points and suggests next steps before performance discussions — [Discovery Center: Performance Preparation Agent](https://discovery-center.cloud.sap/ai-agent/761a2305-b0a2-4262-b9a3-abd4945ad314/). Managers need an "AI Access" permission, assigned through a SuccessFactors permission role, to use the Performance & Goals agent — [SAP Community: P&G agent activation](https://community.sap.com/t5/human-capital-management-blog-posts-by-sap/successfactors-joule-performance-amp-goals-agent-activation/ba-p/14282073)

### Inferences
- **Three use cases dominate custom-build evidence:**
  - HR-policy Q&A over documents (RAG): sovanta, docuflow, SAP's parental-leave example;
  - résumé screening and classification: SmartHire, TalentScan;
  - conversational read/write access to Employee Central data through Joule skills: Tech Envo, the "Chat to Case" blog, Semos.
- **All three now overlap SAP-delivered features:** Joule HR-policy Q&A and document grounding, standard applicant screening and résumé skill identification, and standard Joule SuccessFactors skills and agents. This is the "roadmap collision" pattern discussed in section 3.
- **Reported results are weak evidence.** They are almost all vendor claims (85%, 3X, "within one week") or adoption counts (13,000 interactions). None reports business outcomes such as ticket deflection, time-to-hire, answer accuracy or bias metrics, and none was independently evaluated.
- **SAP's sample effort is generic.** SAP's GitHub samples focus on Joule Studio, A2A and pro-code agent patterns rather than SuccessFactors scenarios, so SuccessFactors builders must adapt generic patterns themselves.
- **The SmartRecruiters sample is a design precedent.** It keeps scoring in deterministic, auditable code and uses the LLM only for language. This helps explainability and bias-testing, which matter for the high-risk recruiting use cases covered in section 4.
- **Several catalogued products are high-risk under EU law.** SmartHire and TalentScan analyse, filter or classify job applications, which falls squarely under EU AI Act Annex III point 4(a) (section 4).

### Gaps
- **Award decks and partner listings could not be read directly.** Automated fetches of sap.com document and partner pages returned HTTP 403, so the BTP services, metrics and timelines in award entries and listings come from search-engine summaries and could not be verified line by line.
- **No metrics-backed customer build was found** in SAP News for the other target use cases: onboarding assistant, translation, approval automation, HR analytics Q&A or learning assistant.
- **Mitie's build type is unconfirmed.** Its public write-ups do not say whether it used standard Joule only or custom BTP grounding or skills.
- **The Discovery Center catalogue could not be enumerated.** The site is a JavaScript app, and only the Semos and Joule-activation missions surfaced.
- **Effort and timeline data is very sparse.** The only figures are sovanta's vendor claim and the sample setup steps.

## 2. Which patterns does SAP recommend, and what are the pitfalls (API limits, permissions, data privacy, prompt injection, hallucination, evaluation)?

### Takeaway
SAP's current guidance has four parts:
1. Keep SuccessFactors standard and build side-by-side on BTP through released APIs and events.
2. Use Joule Studio skills for simple orchestration, and custom or pro-code (A2A) agents for complex reasoning.
3. Ground answers in documents through HANA Cloud vector search or Joule document grounding.
4. Route model calls through the Generative AI Hub orchestration layer for data masking, content filtering and prompt-injection protection.

The main pitfalls are:
- the new SuccessFactors API rate limits: soft limits on existing tenants since the 2608 release (Aug 2026), and reportedly hard limits on new public APIs from 13 Nov 2026;
- permission design (principal propagation and role-based permissions);
- LLMs ignoring the retrieved context;
- regional availability of SuccessFactors generative AI;
- the absence of SAP-published evaluation or prompt-injection guidance specific to HR.

### Cited Findings

#### Pattern 1: side-by-side extension on BTP (clean core)
- **SAP positions side-by-side as a complement.** Side-by-side extensibility on BTP "in some cases, can complement an In-App extension" for SuccessFactors. This is a 2023 source — [SAP blog: Extending SuccessFactors with SAP BTP](https://blogs.sap.com/2023/03/15/extending-sap-successfactors-with-sap-btp-from-ideation-to-monetization/)
- **SAP's general clean-core guidance (S/4HANA-oriented):**
  - exhaust key-user extensibility first, then move to side-by-side for complex extensions — [SAP Learning: clean core strategy](https://learning.sap.com/courses/exploring-sap-cloud-erp/utilizing-the-clean-core-strategy-and-extensibility-tools);
  - side-by-side apps connect to the core only through released APIs and business events — [SAP Learning: clean-core-compliant extensions](https://learning.sap.com/courses/sap-enterprise-architects/exploring-how-to-make-extensions-clean-core-compliant-1);
  - side-by-side "allows greater flexibility and more complex enhancements but requires a separate hosting environment" — [SAP Learning: extending applications using BTP](https://learning.sap.com/courses/sap-btp-fundamentals-level-2-administration-security-extensibility-data-to-value/extending-applications-using-sap-btp-services)
- **SuccessFactors setup.** A BTP extension is registered in the SuccessFactors Extension Center by pasting a registration token into the "Extensions on SAP BTP" tab — [SAP tutorial](https://developers.sap.com/tutorials/eh-setup-success-factors.html)

#### Pattern 2: RAG over HR documents
- **SAP's reference flow:** ingest from multiple sources, chunk, embed into the SAP HANA Vector Database, then run a similarity search per query — [SAP Community RAG blog](https://community.sap.com/t5/technology-blogs-by-sap/harness-retrieval-augmented-generation-in-joule-and-generative-ai-hub/ba-p/13901774)
- **Recommended split:** transactional data such as balances comes from SuccessFactors APIs, while policy text comes through RAG — [SAPinsider](https://sapinsider.org/wp-content/uploads/2024/10/SAP-AI-work-for-your-Business_v3-1.pdf)
- **Practitioner pitfalls (diginomica, Dec 2024):**
  - an SAP presenter acknowledged that LLMs "at times, ignore the data provided in the context window";
  - SAP's Walter Sun said SAP is building business benchmarks to pick models, and recommended small, focused expert agents (one "doesn't need to know about dinosaurs"), prompt instructions and lower temperature;
  - sovanta restricted answers to the uploaded documents because users "didn't want to have an answer which is hallucinated";
  - Jon Reed notes that vector databases struggle with tabular and transactional data (Sun suggested knowledge graphs), and that policy documents change, so answers are only as good as the source — [diginomica](https://diginomica.com/asug-tech-connect-brings-clarity-llm-accuracy-and-shows-how-saps-genai-hub-can-bring-ai-all)
- **SAP-delivered alternative:** Joule document grounding returns concise answers that cite their sources — [SAP: document grounding](https://www.sap.com/products/artificial-intelligence/document-grounding.html)

#### Pattern 3: an agent with SuccessFactors API tools
- **Identity model (third-party guide).** Joule acts as the user through principal propagation. The BTP Destination Service exchanges the user's Joule token for an application token, so "backend authorisations, not Joule, decide what each request can do". Joule-created transactions then appear under the real user in change documents and security logs — [NHIMG SAP Joule security guide](https://nhimg.org/sap-joule-security-guide)
- **Older SAP pattern** for propagating principals from an external system into SuccessFactors through Integration Suite — [SAP blog](https://blogs.sap.com/2022/04/20/principal-propagation-in-sap-integration-suite-from-external-system-to-successfactors/)
- **Pro-code agents** are deployed on BTP (e.g., Kyma) and orchestrated by Joule over A2A — [SAP-samples codejam-code-based-agents](https://github.com/SAP-samples/codejam-code-based-agents); [SAP-samples btp-joule-a2a-pro-code-agent](https://github.com/SAP-samples/btp-joule-a2a-pro-code-agent)
- **Keep scoring out of the LLM.** SAP's recruiting-agent sample uses deterministic code for scoring and the LLM for language, with a keyword fallback if the LLM is unavailable — [SAP-samples SmartRecruiters agent](https://github.com/SAP-samples/smartrecruiters-ai-recruiting-custom-agent)

#### Pattern 4: event-driven automation through SuccessFactors Intelligent Services
- **Events.** SuccessFactors Intelligent Services emits HTTP-based events such as Employee Hire, Change in Manager and Change in Employee Location for workflow automation — [SAP blog: Intelligent Services](https://blogs.sap.com/2018/01/12/extending-successfactors-using-intelligent-services-and-sap-cloud-platform)
- **Brokers.** SAP Event Mesh or Advanced Event Mesh sits between SuccessFactors and BTP extensions — [SAP Community: event-enabling SuccessFactors with Advanced Event Mesh](https://community.sap.com/t5/technology-blog-posts-by-sap/why-event-enabling-successfactors-with-sap-btp-advanced-event-mesh-is-a/ba-p/14020592)
- **Tutorial.** SAP's tutorial configures a SuccessFactors event that triggers Event Mesh, and a CAP extension, whenever recruitment candidate details are updated — [SAP tutorial](https://developers.sap.com/tutorials/eh-setup-success-factors.html)
- **Integration Suite route.** The Intelligent Services Center can push events to Cloud Integration in real time — [SAP blog: ISC to CPI](https://blogs.sap.com/2023/05/15/how-to-send-successfactors-events-in-real-time-to-cpi-using-intelligent-services-center/)
- **Architecture Center coverage.** The event-driven reference architecture uses a non-SuccessFactors example (SAP Cloud Application Event Hub with Order Management) — [SAP Architecture Center](https://architecture.learning.sap.com/docs/ref-arch/6de922)

#### Pattern 5: custom Joule skill or agent (Joule Studio)
- **Positioning.** SAP presents Joule Studio as the low-code tool for custom Joule skills and agents, with the Joule client as the entry point — [SAP Architecture Center: Extend Joule with Joule Studio](https://architecture.learning.sap.com/docs/ref-arch/ff07b1)
- **SAP "golden path" for Joule skills:**
  - Prerequisites: an SAP BTP / Business AI Platform account (CPEA, BTPEA or subscription) with SAP Build entitlement; an SAP Build Developer License; a Joule entitlement for production; IAM roles; and destinations for backend access.
  - Skills vs agents: skills suit conversational and simple orchestration, while custom agents suit complex reasoning, state across sessions and external models or tools.
  - Long-running operations should use asynchronous APIs to avoid timeouts.
  - Confirmation steps for create, update and delete are called "a critical requirement" tied to user consent and AI ethics.
  - Technical error messages should not be exposed to users, and skills should be tested in the isolated standalone Joule environment.
  - SuccessFactors is listed as a supported backend.
  - The page has no specific guidance on prompt injection or hallucination — [SAP Architecture Center: Joule skills golden path](https://architecture.learning.sap.com/docs/golden-path/ai-golden-path/build-and-deliver/joule-skills)
- **Routing pitfall.** Joule uses each skill's description to decide which skill to select, so description quality affects routing — [SAP tutorial: create a Joule skill](https://developers.sap.com/tutorials/joulestudio-skill-create.html)
- **Availability.** The skill builder has been generally available since July 2025 and the agent builder was slated for GA in December 2025. SAP ran a promotion to run custom agents free during Q1 2026 — [SAP: Joule Studio skill builder](https://www.sap.com/products/technology-platform/joule-studio-skill-builder.html)
- **Runtime and pricing.** SAP's managed Joule Studio runtime handles runtime configuration, cluster management, storage and model access. Design-time access is free through the end of 2026 under fair-use limits — [SAPinsider, 13 Oct 2026](https://sapinsider.org/blogs/when-building-ai-in-house-makes-business-sense/)

#### Pattern 6: Work Zone UI integration
- **Joule in Work Zone.** Joule in SAP Build Work Zone lets employees query SuccessFactors and S/4HANA Cloud in natural language, and requires Joule Base or AI Units — [SAP: Joule with SAP Build Work Zone](https://www.sap.com/products/technology-platform/joule-with-sap-build-work-zone.html); [SAP: Build Work Zone, Joule](https://www.sap.com/products/technology-platform/build-work-zone-joule.html)
- **Product changes.** SAP says Build Work Zone merges the SAP Launchpad service and SAP Work Zone, and that the SuccessFactors Work Zone solution is not changing — [SAP News](https://news.sap.com/?p=230960)
- **Examples:** Piller's 2024 award-entry intranet on SuccessFactors Work Zone — [SAP 2024 HR/BTP awards asset](https://www.sap.com/assetdetail/2025/01/f6ee84ce-f27e-0010-bca6-c68f7e60039b.html); SAP's TechEd 2026 lab "Boost productivity with Joule and SAP Build Work Zone" — [SAP-samples teched2026-AD165](https://github.com/SAP-samples/teched2026-AD165)

#### Pitfalls and controls

**API limits**
- SAP KBA 3792944 says SuccessFactors is rolling out API rate limiting under SAP's API Policy. From the 2608 release (17 Aug 2026), soft rate limits and standardised rate-limit response headers apply to all existing tenants — [SAP KBA 3792944](https://userapps.support.sap.com/sap/support/knowledge/en/3792944)
- A consultancy reading says hard limits, which reject excess requests with HTTP 429, apply to all new public APIs from 13 Nov 2026, with no date yet for hard mode on existing tenants. This is not an SAP primary source — [Redress Compliance research note, Sept 2026](https://redresscompliance.com/research-notes/sap-api-policy-successfactors-rate-limits)
- An older notice says SAP announced SuccessFactors API rate limiting in 2022 and then postponed it indefinitely. This is superseded by the 2026 policy — [SAP KBA 3159263](https://userapps.support.sap.com/sap/support/knowledge/en/3159263)

**Permissions**
- Under principal propagation, backend (SuccessFactors) authorisations govern each call — [NHIMG guide](https://nhimg.org/sap-joule-security-guide)
- SAP's own Performance & Goals agent requires an explicit "AI Access" permission in SuccessFactors role-based permissions — [SAP Community](https://community.sap.com/t5/human-capital-management-blog-posts-by-sap/successfactors-joule-performance-amp-goals-agent-activation/ba-p/14282073)

**Data privacy and masking**
- The Generative AI Hub orchestration layer bundles grounding, prompt templating, data masking, content filtering, prompt protection and LLM access — [SAP Learning: AI guardrails and content safety](https://learning.sap.com/courses/building-confidence-in-ai-with-sap/ai-guardrails-and-content-safety)
- Masking can anonymise identifiers irreversibly, replacing them with placeholders such as MASKED_ENTITY, or pseudonymise them reversibly — [SAP tutorial: orchestration](https://developers.sap.com/tutorials/ai-core-orchestration-consumption-opt-v2.html)
- The Generative AI Hub is not available in the Free or Standard tiers — [SAP tutorial](https://developers.sap.com/tutorials/ai-core-orchestration-consumption-opt-v2.html)

**Prompt injection**
- Input filtering targets "unsafe, malicious, or policy-violating inputs, including prompt injection attempts (for example, through mechanisms such as Prompt Shield)". Output content filtering is also available — [SAP Learning: AI guardrails](https://learning.sap.com/courses/building-confidence-in-ai-with-sap/ai-guardrails-and-content-safety)

**Data residency**
- Residency in SAP Business AI "is not defined by a single rule". It depends on the scenario: the Generative AI Hub routes requests, and processing may run on SAP-managed infrastructure or with approved external model providers — [SAP Learning: data residency and digital sovereignty for AI](https://learning.sap.com/courses/building-confidence-in-ai-with-sap/data-residency-and-digital-sovereignty-for-ai)
- An SAP support note (as surfaced in search; possibly dated) says SuccessFactors generative AI features run on Azure US-East and Azure EU Central, are not supported in China or KSA, and are available in the EU on specific data centres (DC33, DC55, DC57, DC74) — [SAP KBA 3391334](https://userapps.support.sap.com/sap/support/knowledge/en/3391334)
- SAP's EU AI Cloud integrates with the Generative AI Hub, whose catalogue includes Mistral, OpenAI, Gemini and Anthropic models — [SAP News](https://news.sap.com/?p=239691)

**Hallucination and evaluation**
- SAP acknowledges that LLMs sometimes ignore retrieved context and says it is building business benchmarks. Walter Sun advised starting with human-in-the-loop tasks, such as job-description creation or the SuccessFactors feedback tool, before mission-critical ones — [diginomica](https://diginomica.com/asug-tech-connect-brings-clarity-llm-accuracy-and-shows-how-saps-genai-hub-can-bring-ai-all)

**Operating cost**
- About one in five respondents in an SAPinsider survey say AI operating costs, including tokens, already limit their AI use — [SAPinsider, Oct 2026](https://sapinsider.org/blogs/when-building-ai-in-house-makes-business-sense/)

### Inferences
Trade-offs by pattern (analysis based on the findings above):

| Pattern | Best fit | Main advantages | Main risks / costs |
|---|---|---|---|
| Side-by-side BTP app (CAP/UI5) | Bespoke UI and logic, non-SAP data | Clean core; full control over model, prompts and UI | You own hosting, security, upgrades and API-limit handling; a separate UI outside Joule unless it is integrated |
| RAG over HR documents | Policy Q&A, onboarding FAQs | Fast to build (sovanta says one week); cites sources | Collides with Joule HR-policy Q&A and document grounding; stale documents; tables handled poorly; hallucination; per-country document entitlements |
| Agent with SuccessFactors API tools | Data lookup, updates, HR cases | Real-time data; principal propagation keeps backend permissions | Write actions need confirmation; RBP gaps leak data; 429 rate limits; logging may create a monitoring capability that triggers works-council rights |
| Event-driven (Intelligent Services → Event Mesh → BTP) | Hire, transfer or termination triggers; document generation; notifications | Asynchronous and decoupled; no polling against API limits | Event coverage limits; AI that acts on events can become automated decision-making (GDPR Art. 22) |
| Custom Joule skill or agent (Joule Studio) | Extending the Joule conversation inside SuccessFactors and Work Zone | Native UX; SAP-managed runtime; low-code | Needs Build and Joule licences; skill routing depends on descriptions; SAP guidance on prompt injection and evaluation is thin; may duplicate SAP's roadmap |
| Work Zone integration | Single HR entry point that combines custom apps and Joule | Cross-system launchpad; Joule access to SuccessFactors and S/4 | Joule Base or AI Units needed; depends on the Work Zone product direction |

- **Prompt-injection risk is concentrated where documents and tools meet.** No HR-specific SAP guidance was found. RAG over employee-supplied content such as résumés or case attachments, combined with tool-calling agents, is where injection risk sits. Builders therefore have to rely on the generic orchestration filters and their own tests.

### Gaps
- No official SAP Architecture Center reference architecture specific to SuccessFactors plus generative AI was found.
- The exact per-endpoint rate-limit numbers for SuccessFactors OData v2/v4 are not in the sources found.
- No SAP-published evaluation framework for HR use cases was found, such as accuracy test sets, red-teaming or bias metrics.
- Principal-propagation configuration specifics (SAML bearer vs OAuth flows) for Joule Studio skills calling SuccessFactors are documented mainly by third parties.
- Whether customer data is used to train models in SuccessFactors AI could not be confirmed. A related SAP KBA (3580542) on Joule privacy was not retrieved.

## 3. When do practitioners recommend building custom AI, and when waiting for or buying SAP-delivered AI?

### Takeaway
Practitioners and SAP converge on the same rule:
- **Buy:** SAP-delivered (base or premium) AI for standard HR capabilities such as policy Q&A, job descriptions, screening assistance and goal or feedback writing.
- **Build on BTP:** only where the capability encodes proprietary process knowledge, needs non-SAP data or cross-system workflows, or covers a gap SAP has not scheduled.
- **First:** check SAP's roadmap, because SAP says most new Joule capabilities land in Q4 2026 to Q1 2027, and a custom agent "may duplicate a capability SAP delivers within months".

Building adds lasting run costs: monitoring, retesting after each SuccessFactors release, model updates and token usage. It also brings the full regulatory burden of being an AI "provider".

### Cited Findings

#### Roadmap collision
- SAPinsider (13 Oct 2026):
  - "An agent built today may duplicate a capability SAP delivers within months."
  - Compare each proposed agent with SAP's announced delivery dates before approving a build.
  - SAP said most new Joule capabilities arrive "in Q4 2026 or Q1 2027" — [SAPinsider](https://sapinsider.org/blogs/when-building-ai-in-house-makes-business-sense/)
- **Concrete collisions:**
  - Custom HR-policy chatbots on BTP (sovanta 2024, docuflow) now overlap Joule's standard "answers based on HR policy documents" — [diginomica](https://diginomica.com/asug-tech-connect-brings-clarity-llm-accuracy-and-shows-how-saps-genai-hub-can-bring-ai-all); [Discovery Center: Joule for SuccessFactors](https://discovery-center.cloud.sap/ai-feature/d513b99f-7ec5-40ba-9e8d-7d9858ba7dca/)
  - Custom résumé screening (SmartHire, TalentScan) overlaps standard applicant screening and résumé skill identification — [SAP applicant screening](https://www.sap.com/swiss/products/hcm/successfactors-recruiting-applicant-screening.html); [SAP skill identification from resume](https://www.sap.com/suisse/products/hcm/successfactors-solutions-skill-identification-from-resume.html)
  - SAP bought SmartRecruiters in Sept 2025, adding SAP-owned AI recruiting — [SAP News](https://news.sap.com/2025/09/sap-completes-smartrecruiters-acquisition/)
- **Double-licensing risk.** A third-party 2026 article warns of paying twice if one use case is built both as embedded AI and as custom BTP work, and advises one model per use case. This is not verified against SAP licensing documents — [ifactoryapp](https://ifactoryapp.com/sap-integration/on-prem-ai/sap-joule-on-prem-vs-cloud-deployment)
- **Roadmap uncertainty.** Computerwoche reported uncertainty about which AI functions would reach SAP standard for private-cloud editions, singling out hybrid SuccessFactors payroll scenarios as a gap — [Computerwoche](https://www.computerwoche.de/article/4006801/kunstliche-intelligenz-erobert-das-personalwesen.html)

#### Clean core and extensibility guidance
- SAP's general order is key-user extensibility first, then side-by-side on BTP through released APIs and events — [SAP Learning](https://learning.sap.com/courses/exploring-sap-cloud-erp/utilizing-the-clean-core-strategy-and-extensibility-tools); [SAP Learning](https://learning.sap.com/courses/sap-enterprise-architects/exploring-how-to-make-extensions-clean-core-compliant-1)
- A partner (LeverX) argues custom Joule capabilities on BTP reduce modifications to standard apps and ease upgrades. Its comparison says standard Joule is limited to SAP OData services and predefined scenarios, while Joule Studio reaches custom data, APIs and non-SAP systems. This is sales framing — [LeverX](https://leverx.com/en-gb/solutions/joule-studio)

#### Upgrade and maintenance burden, and support boundaries
- Building adds running costs: "monitoring, retesting after SAP releases, model updates, and usage costs". "A vendor spreads integration, updates, and maintenance across many customers", while an internal team carries them alone. "The customer still owns how the agent behaves inside its processes", so name the operating owner before the build — [SAPinsider](https://sapinsider.org/blogs/when-building-ai-in-house-makes-business-sense/)
- SuccessFactors ships half-year releases (e.g., "2H 2025"), each a retest point for custom extensions — [SAP News: SuccessFactors 2H 2025 release](https://news.sap.com/2025/10/sap-successfactors)
- Platform changes outside a customer's control include the 2026 API rate-limit rollout — [SAP KBA 3792944](https://userapps.support.sap.com/sap/support/knowledge/en/3792944)

#### Cost: SAP AI Units for standard features vs BTP consumption for custom builds
- SAP's pricing model has three layers:
  - Base AI (Joule Base) comes with cloud subscriptions and consumes no AI Units;
  - Premium AI (agents, advanced services) is billed on consumption in AI Units;
  - a third layer covers custom-built AI.
- The current English page reportedly says per-user Joule Premium packages for Finance, HCM and other areas are being retired as features move into Base, and that 2026 SAP-delivered agents cost 0.02 AI Units per action. Regional pages conflict on this — [SAP AI plans and pricing](https://www.sap.com/products/artificial-intelligence/pricing.html); [SAP AI Units](https://www.sap.com/uk/products/artificial-intelligence/ai-units.html)
- An undated SAP Learning page says all released SuccessFactors Joule skills are classified as Base — [SAP Learning: commercial model](https://learning.sap.com/courses/introducing-joule/understanding-the-commercial-model)
- Standard AI job-description generation requires an AI Unit licence — [SAP Learning](https://learning.sap.com/courses/sap-successfactors-recruiting-recruiter-experience-administration/using-ai-to-increase-efficiency-in-sap-successfactors-recruiting)
- Custom AI is built on SAP's AI Foundation on BTP, which connects to S/4HANA and SuccessFactors and is priced through BTP credits — [SAP AI Foundation](https://www.sap.com/portugal/products/artificial-intelligence/ai-foundation-os.html)
- The Generative AI Hub needs a non-free, non-standard AI Core tier — [SAP tutorial](https://developers.sap.com/tutorials/ai-core-orchestration-consumption-opt-v2.html)
- Custom Joule skills need an SAP Build Developer License and a Joule entitlement for production — [SAP golden path](https://architecture.learning.sap.com/docs/golden-path/ai-golden-path/build-and-deliver/joule-skills)

#### Model choice and data residency
- Custom builds can choose their LLM through the Generative AI Hub (e.g., OpenAI, Mistral) without fine-tuning — [diginomica](https://diginomica.com/asug-tech-connect-brings-clarity-llm-accuracy-and-shows-how-saps-genai-hub-can-bring-ai-all)
- SAP's EU AI Cloud offers EU residency and "full sovereignty", integrated with the Generative AI Hub — [SAP News](https://news.sap.com/?p=239691)
- SAP-delivered SuccessFactors generative AI runs only in specific regions (Azure US-East and EU Central, not China or KSA, per the KBA as surfaced) — [SAP KBA 3391334](https://userapps.support.sap.com/sap/support/knowledge/en/3391334)
- Residency depends on how each AI scenario is designed — [SAP Learning](https://learning.sap.com/courses/building-confidence-in-ai-with-sap/data-residency-and-digital-sovereignty-for-ai)

#### Customisation, language and integration with non-SAP data
- Semos combines non-SAP "culture signals" with SuccessFactors data in a HANA Cloud Knowledge Graph — [Discovery Center mission 6063](https://discovery-center.cloud.sap/missiondetail/6063/)
- sovanta keeps HR policies synchronised from Confluence — [diginomica](https://diginomica.com/asug-tech-connect-brings-clarity-llm-accuracy-and-shows-how-saps-genai-hub-can-bring-ai-all)
- SAP's agent-interoperability sample connects Microsoft Copilot, Google Gemini Enterprise and Amazon Quick to SAP agents through A2A and SAP Agent Gateway — [SAP-samples agent-interoperability](https://github.com/SAP-samples/agent-interoperability)
- SAP's recruiting sample posts to Microsoft Teams and blends SmartRecruiters and SuccessFactors data — [SAP-samples SmartRecruiters agent](https://github.com/SAP-samples/smartrecruiters-ai-recruiting-custom-agent)

#### Time to value
- Futurum, in an SAP-hosted analysis, frames the choice around time to value, complexity and scalability. It says pre-built AI services deliver faster outcomes and lower initial risk — [Futurum: Intelligence at Scale](https://futurumgroup.com/wp-content/uploads/2025/11/Intelligence-at-Scale-How-SAPs-AI-Platform-Delivers-Enterprise-Wide-Impact.pdf)
- sovanta claims one-week delivery for BTP document chat — [diginomica](https://diginomica.com/asug-tech-connect-brings-clarity-llm-accuracy-and-shows-how-saps-genai-hub-can-bring-ai-all)
- Jon Reed argues a BTP and Generative AI Hub approach lets all customers start with AI now, "not only those on RISE or GROW" — [diginomica](https://diginomica.com/asug-tech-connect-brings-clarity-llm-accuracy-and-shows-how-saps-genai-hub-can-bring-ai-all)

#### Practitioner opinions on when to build and when not to
- **Build when:** "a capability depends on process knowledge competitors cannot buy", and when the company is redesigning how work gets done. Buy the model and platform, and build only the agent logic that encodes your own rules — [SAPinsider](https://sapinsider.org/blogs/when-building-ai-in-house-makes-business-sense/)
- **Don't build when:** "A custom tool that automates an unchanged process adds software to maintain and little the business could not buy." "Standard capabilities, such as document summarization or invoice processing, rarely justify that burden." — [SAPinsider](https://sapinsider.org/blogs/when-building-ai-in-house-makes-business-sense/)
- **Start with human-in-the-loop.** SAP's Walter Sun recommends starting with human-in-the-loop tasks, such as job descriptions or feedback, before mission-critical ones — [diginomica](https://diginomica.com/asug-tech-connect-brings-clarity-llm-accuracy-and-shows-how-saps-genai-hub-can-bring-ai-all)
- **Three-way decision.** REALTECH frames the choice as build vs buy vs embedded, a decision that determines effort, differentiation and operations — [REALTECH](https://www.realtech.com/sap-business-ai/?lang=en)
- **Build only for gaps.** Search summaries of partner and practitioner material consistently recommend building on BTP only for needs that standard Joule and embedded features don't cover, such as cross-system workflows or non-SAP data — [LeverX](https://leverx.com/en-gb/solutions/joule-studio); [ifactoryapp](https://ifactoryapp.com/sap-integration/on-prem-ai/sap-joule-on-prem-vs-cloud-deployment)

### Inferences
A decision checklist for custom SuccessFactors AI, synthesised from the findings above:
- **Wait or buy** when SAP has the capability on its roadmap within about two release cycles. Typical cases are policy Q&A, job descriptions, résumé skill extraction, screening assistance and goal or feedback writing.
- **Wait or buy** when the use case is high-risk under the EU AI Act (section 4). Building it yourself makes you the "provider" with full conformity duties, whereas buying leaves most of those duties with SAP or the vendor.
- **Wait or buy** when the cost of Base or Premium AI Units is lower than BTP plus Build plus Joule entitlements plus run costs.
- **Build** when you need non-SAP data, such as Confluence policies, ticketing, LMS or culture data.
- **Build** for cross-system agents (SuccessFactors plus S/4 plus Microsoft Teams or Copilot).
- **Build** for languages, countries, data residency or model choices that SAP does not cover, such as unsupported regions or a required EU-sovereign model.
- **Build** for company-specific logic such as collective-agreement rules or works-council-specific workflows.
- **Build** when SAP's roadmap is silent or the timeline is too slow for a quantified benefit.
- **Hybrid default:** extend Joule through Joule Studio skills, rather than building separate chat UIs, so a custom feature can be retired when SAP ships the standard one.
- **Avoid the double-licensing trap.** It is real for organisations that hold AI Unit entitlements and also build the same scenario on BTP. They should pick one model per use case.

### Gaps
- No SuccessFactors-specific, SAP-published build-vs-buy guidance was found. Only generic SAP Business AI material and SAPinsider commentary, which covers no HR examples, were available.
- No independent total-cost comparison of AI Units vs BTP consumption for an HR use case was found.
- Live SAP pricing pages could not be fetched (HTTP 403), and regional pages conflict on whether per-user Joule Premium packages have been retired.
- The SuccessFactors-specific AI roadmap for 1H 2027 was not reviewed; other researchers cover standard features and roadmap.

## 4. Which custom HR AI use cases carry high regulatory risk in the EU and the US, and which controls do they require?

### Takeaway
**EU.** Any custom feature that recruits, screens, ranks or evaluates candidates, or that makes or supports decisions on promotion, termination, task allocation, or monitoring and evaluating performance, is high-risk under AI Act Annex III point 4. Because such systems profile people, the Art. 6(3) exemptions are effectively unavailable.
- The Digital Omnibus on AI, Regulation (EU) 2026/1744, in force since 27 Jul 2026, moved Annex III obligations from 2 Aug 2026 to **2 Dec 2027**. It removed no obligations.
- Emotion recognition at work has been prohibited since 2 Feb 2025.
- Chatbot transparency under Art. 50 has applied since 2 Aug 2026.
- GDPR Art. 22 and DPIAs apply now. The GDPR side of the Digital Omnibus was still unfinished at the time of the latest sources found, and the Council dropped the Art. 22 weakening.
- Works councils add co-determination or consultation: Germany §87(1) no. 6 and §95(2a) BetrVG, French CSE consultation, Dutch WOR consent, and Spain's algorithm-information duties, extended to individual workers from 5 Oct 2026.

**US (state and city level).**
- NYC LL 144 requires annual independent bias audits plus notice.
- Illinois HB 3773 (from 1 Jan 2026) bans AI with discriminatory effect and requires notice. Its implementing rules were withdrawn in June 2026.
- Colorado repealed and replaced SB 24-205 with the narrower SB 26-189, effective 1 Jan 2027. It requires notice, adverse-action explanations, human review and three-year records, and is subject to litigation.
- California's Civil Rights Council regulations (from 1 Oct 2025) require four-year records and make anti-bias testing central to the defence. CPPA ADMT rules apply from 1 Jan 2027.

**Lower risk.** Policy Q&A, writing assistance and translation are mostly lower-risk. They need transparency, accuracy and data-protection controls rather than high-risk conformity.

### Cited Findings

#### EU AI Act: classification and obligations
- **Annex III point 4 (high-risk) covers:**
  - (a) AI systems "intended to be used for the recruitment or selection of natural persons, in particular to place targeted job advertisements, to analyse and filter job applications, and to evaluate candidates";
  - (b) AI systems used "to make decisions affecting terms of work-related relationships, the promotion or termination of work-related contractual relationships, to allocate tasks based on individual behaviour or personal traits or characteristics or to monitor and evaluate the performance and behaviour of persons in such relationships" — [AI Act Annex III](https://artificialintelligenceact.eu/annex/3/)
- **Annex III point 3** covers education and vocational training, including systems that determine access or admission and systems that evaluate learning outcomes. This matters for learning tools — [AI Act Annex III](https://artificialintelligenceact.eu/annex/3/)
- **Art. 6(3) exemption.** An Annex III system is not high-risk if it poses no significant risk and is intended to (a) perform a narrow procedural task, (b) improve the result of a previously completed human activity, (c) detect decision-making patterns or deviations, or (d) perform a preparatory task. However, an Annex III system "shall always be considered to be high-risk where the AI system performs profiling of natural persons". A provider relying on the exemption must document its assessment and register under Art. 49(2) — [AI Act Art. 6](https://artificialintelligenceact.eu/article/6/)
- **Art. 25: when a builder becomes the provider.** A deployer or third party "shall be considered to be a provider" of a high-risk system if it:
  - puts its name or trademark on the system;
  - makes a substantial modification; or
  - modifies the intended purpose of an AI system, including a general-purpose AI system, so that it becomes high-risk — [AI Act Art. 25](https://artificialintelligenceact.eu/article/25/)
- **Art. 26 deployer obligations:**
  - use the system per the provider's instructions (para 1);
  - assign human oversight to people with "the necessary competence, training and authority" (para 2);
  - keep input data "relevant and sufficiently representative" (para 4);
  - monitor operation, and inform the provider and suspend use on risk (para 5);
  - keep logs "for a period … of at least six months" (para 6);
  - "deployers who are employers shall inform workers' representatives and the affected workers" before putting a high-risk system into service at the workplace (para 7);
  - use the provider's Art. 13 information for the GDPR Art. 35 DPIA (para 9);
  - inform natural persons that they are subject to an Annex III system that makes or assists decisions about them (para 11);
  - cooperate with authorities (para 12) — [AI Act Art. 26](https://artificialintelligenceact.eu/article/26/)
- **Other provisions in the official text:**
  - provider obligations for high-risk systems: risk management (Art. 9), data governance (Art. 10), technical documentation (Art. 11), record-keeping/logging (Art. 12), transparency and instructions (Art. 13), human-oversight design (Art. 14), accuracy, robustness and cybersecurity (Art. 15), quality management (Art. 17), conformity assessment (Art. 43), registration (Art. 49), post-market monitoring (Art. 72);
  - a fundamental-rights impact assessment (Art. 27) for public-law deployers and private providers of public services, among others;
  - a right to explanation of individual decisions based on Annex III high-risk output (Art. 86);
  - the prohibition of emotion recognition in the workplace except for medical or safety reasons (Art. 5(1)(f)), applicable since 2 Feb 2025 together with AI literacy (Art. 4);
  - chatbot disclosure, informing people they are interacting with AI (Art. 50(1)), applicable from 2 Aug 2026;
  - fines of up to €35m or 7% of turnover for prohibited practices, and up to €15m or 3% for other operator obligations (Art. 99) — [Regulation (EU) 2024/1689, EUR-Lex](https://eur-lex.europa.eu/eli/reg/2024/1689/oj); [consolidated version as of 27 Jul 2026](https://eur-lex.europa.eu/eli/reg/2024/1689/2026-07-27/eng/pdf)
- A DLA Piper related-article teaser notes that transparency obligations "took effect on 2 August 2026" — [DLA Piper](https://knowledge.dlapiper.com/dlapiperknowledge/globalemploymentlatestdevelopments/2026/The-Digital-AI-Omnibus-Proposed-deferral-of-high-risk-AI-obligations-under-the-AI-Act)

#### EU "Digital Omnibus on AI": status as of November 2026 (adopted and in force)
**Timeline**
- **Proposal and provisional deal.** The Commission proposed it on 19 Nov 2025 — [DLA Piper](https://knowledge.dlapiper.com/dlapiperknowledge/globalemploymentlatestdevelopments/2026/The-Digital-AI-Omnibus-Proposed-deferral-of-high-risk-AI-obligations-under-the-AI-Act). The provisional agreement was announced by the Commission on **7 May 2026** — [European Commission, 7 May 2026](https://digital-strategy.ec.europa.eu/en/news/eu-agrees-simplify-ai-rules-boost-innovation-and-ban-nudification-apps-protect-citizens); [Euronews, 10 May 2026](https://www.euronews.com/next/2026/05/10/imperfect-ai-omnibus-arrives-all-eyes-turn-to-digital-omnibus). DLA Piper's page gives "27 May 2026" and mentions a failed trilogue on 28 April 2026; the Commission's own 7 May announcement contradicts the 27 May date — [DLA Piper](https://knowledge.dlapiper.com/dlapiperknowledge/globalemploymentlatestdevelopments/2026/The-Digital-AI-Omnibus-Proposed-deferral-of-high-risk-AI-obligations-under-the-AI-Act)
- **Adoption.** Parliament endorsed the text on 16 June 2026 and the Council gave its "final green light" on 29 June 2026 — [DLA Piper](https://knowledge.dlapiper.com/dlapiperknowledge/globalemploymentlatestdevelopments/2026/The-Digital-AI-Omnibus-Proposed-deferral-of-high-risk-AI-obligations-under-the-AI-Act); [EEAS/Council item](https://www.eeas.europa.eu/delegations/chile/artificial-intelligence-council-gives-final-green-light-simplify-and-streamline-rules_en)
- **Publication.** The act is Regulation (EU) 2026/1744 of 8 July 2026. It was published in the Official Journal on 24 Jul 2026 and entered into force on 27 Jul 2026 — [EUR-Lex](https://eur-lex.europa.eu/eli/reg/2026/1744/oj?locale=en); [Cuatrecasas](https://www.cuatrecasas.com/en/spain/intellectual-property/art/digital-omnibus-ai-has-been-published); [EFTA EEA-Lex](https://www.efta.int/eea-lex/32026r1744)

**Content**
- **New dates.** High-risk rules for systems in areas including "employment" apply from **2 December 2027**. Rules for high-risk AI embedded in products apply from **2 August 2028** — [European Commission](https://digital-strategy.ec.europa.eu/en/news/eu-agrees-simplify-ai-rules-boost-innovation-and-ban-nudification-apps-protect-citizens). Cuatrecasas confirms that Annex III moves from 2 Aug 2026 to 2 Dec 2027. A grace period for systems already lawfully on the market lasts only while their design is unchanged — [Cuatrecasas](https://www.cuatrecasas.com/en/spain/intellectual-property/art/digital-omnibus-ai-has-been-published)
- **AI literacy (Art. 4)** is maintained "in a revised form" that "does not require a specific literacy level of anyone in particular". The Commission is to publish practical examples — [Cuatrecasas](https://www.cuatrecasas.com/en/spain/intellectual-property/art/digital-omnibus-ai-has-been-published)
- **New Art. 4a.** Special-category personal data may be processed exceptionally when "strictly necessary" to detect and correct bias, and must be deleted once the bias is corrected. This extends to providers and deployers, including in specified high-risk deployer cases. It creates no duty to detect bias — [Cuatrecasas](https://www.cuatrecasas.com/en/spain/intellectual-property/art/digital-omnibus-ai-has-been-published)
- **Marking deadline.** Generative AI systems placed on the market before 2 Aug 2026 have until 2 Dec 2026 to meet the Art. 50(2) marking obligation. New Art. 5 prohibitions cover non-consensual intimate deepfakes and CSAM. Small mid-caps gain SME-style privileges — [Cuatrecasas](https://www.cuatrecasas.com/en/spain/intellectual-property/art/digital-omnibus-ai-has-been-published)
- **Characterisation.** One analysis calls the high-risk deadline "deferred, not cancelled" — [Cloud Security Alliance research note](https://labs.cloudsecurityalliance.org/research/csa-research-note-eu-ai-act-high-risk-deadline-omnibus-20260/)

#### GDPR Article 22, DPIAs and the GDPR side of the Digital Omnibus
- **The rules.** GDPR Art. 22 gives a right not to be subject to a decision based solely on automated processing, including profiling, that produces legal or similarly significant effects. The exceptions are contract necessity, Union or Member State law, and explicit consent, with safeguards including human intervention, the right to express a view and the right to contest. Art. 35 requires a DPIA for high-risk processing, including systematic and extensive evaluation based on automated processing. Art. 88 allows national rules on employment data — [GDPR, EUR-Lex](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
- **SCHUFA case law.** The CJEU's SCHUFA judgment (C-634/21, 7 Dec 2023) treated a probability score as an Art. 22 "decision" where third parties rely on it heavily, and rejected the argument that it was only a "preparatory act". The court reasoned this avoids a gap in the right to "meaningful information about the logic involved" — [IAPP](https://iapp.org/news/a/key-takeaways-from-the-cjeus-recent-automated-decision-making-rulings); [Bird & Bird](https://twobirds.com/en/insights/2023/global/key-takeaways-from-the-schufa-case-of-the-cjeu)
- **Legal basis.** Art. 6(1)(f) legitimate interest is not a "law" under Art. 22(2)(b) and cannot authorise automated decision-making — [Helbing summary of SCHUFA](https://www.thomashelbing.com/en/wissen/dsgvo-hub/rechtsprechung/1.4.32-eugh-schufa-scoring)
- **When a DPIA is needed.** WP248 lists nine DPIA criteria, among them evaluation or scoring, automated decision-making, systematic monitoring, vulnerable data subjects and innovative technology. Two criteria usually require a DPIA. Because employees count as vulnerable data subjects, HR processing always meets at least one criterion — [IAPP on EDPB opinions](https://iapp.org/news/a/whats-subject-to-a-dpia-under-the-gdpr-edpb-on-draft-lists-of-22-supervisory-authorities); [Malta IDPC](https://idpc.org.mt/for-organisations/data-protection-impact-assessment/)
- **ICO view.** Innovative technology combined with another criterion, such as evaluation or scoring, triggers a DPIA — [UK ICO](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/accountability-and-governance/data-protection-impact-assessments-dpias/examples-of-processing-likely-to-result-in-high-risk)
- **EDPB template.** The EDPB issued a 2026 DPIA template in April 2026; only fragments were seen — [EDPB DPIA template 2026](https://www.edpb.europa.eu/system/files/2026-04/edpb_dpia_template_2026_v1_en.docx)
- **The Omnibus proposal.** The Commission's Digital Omnibus (Nov 2025) proposed reframing Art. 22 as a permission with conditions, and treating automated decisions as "necessary" for a contract even where a human could decide — [iubenda](https://www.iubenda.com/en/blog/eu-digital-omnibus-gdpr-changes-proposed-amendments-explained); [Gibson Dunn](https://www.gibsondunn.com/eu-digital-omnibus-package-a-first-look-at-the-commission-draft-proposals/)
- **The Council's position.** The Council's text is "once again worded as a right not to be subject to automated decisions"; EDRi says the weakening "is no longer present". The Council also rejected changing the definition of personal data — [EDRi](https://edri.org/our-work/the-digital-omnibus-a-step-back-from-the-brink-but-the-risks-remain/); [Cuatrecasas: Council position](https://www.cuatrecasas.com/en/global/intellectual-property/art/digital-omnibus-eu-council-establishes-position); [IAPP](https://iapp.org/news/a/eu-member-states-finalize-digital-omnibus-negotiating-stance)
- **No adoption yet.** No trilogue agreement or adoption of the GDPR changes was found. Trilogues follow once Parliament fixes its position — [IAPP](https://iapp.org/news/a/eu-member-states-finalize-digital-omnibus-negotiating-stance); [Addleshaw Goddard](https://www.addleshawgoddard.com/en/insights/insights-briefings/2026/data-protection/eu-digital-omnibus-european-council-adopts-its-position/)

#### Works councils

**Germany (BetrVG)**
- **ArbG Hamburg, 16 Jan 2024 (24 BVGa 1/24), an interim proceeding.** The court found no co-determination right under §87(1) nos. 1, 6 and 7 where employees could use ChatGPT only through private accounts, because the employer could not monitor them. The browser itself was a monitoring device, already covered by a group works agreement — [Gleiss Lutz](https://www.gleisslutz.com/de/know-how/arbeitsgericht-hamburg-zu-chatgpt-kein-mitbestimmungsrecht-des-betriebsrats); [CMS](https://cms.law/de/deu/legal-updates/kein-mitbestimmungsrecht-des-betriebsrats-bei-chatgpt-amp-co); [beck-aktuell](https://www.beck-aktuell.de/heute-im-recht/rechtsprechung/arbg-hamburg-keine-mitbestimmung-beim-einsatz-von-chatgpt-2024-02-14)
- **The limits of that ruling.** German commentary surfaced in search warns against generalising the decision. AI tools can create monitoring capability, so §87(1) no. 6 may well apply, and an AI solution provided by the employer itself would be subject to co-determination under no. 6. This is translated and paraphrased, and the exact sentence was not tied to a single page — [KPMG Law](https://kpmg-law.de/arbg-hamburg-erlaubnis-von-chatgpt-ist-nicht-mitbestimmungspflichtig/); [WBS Legal](https://www.wbs.legal/arbeitsrecht/chatgpt-im-unternehmen-welche-mitbestimmungsrechte-hat-der-betriebsrat-75828/); [Dr. Datenschutz](https://www.dr-datenschutz.de/kuenstliche-intelligenz-und-mitbestimmungsrechte-des-betriebsrats/). Taylor Wessing (24 Jun 2026) says the no. 6 right is opened "in einer Vielzahl von KI-Einsatzszenarien" ("in a large number of AI deployment scenarios", translated), and points to the §90 information and consultation duty when AI is introduced — [Taylor Wessing](https://www.taylorwessing.com/de/insights-and-events/insights/2026/06/ki-als-arbeitsmittel-warum-die-mitbestimmung-frueh-mitdenken)
- **The Works Council Modernisation Act (in force since 18 June 2021):**
  - §80(3) says an expert is irrebuttably presumed necessary when the works council must assess AI;
  - §90(1) no. 3 extends information and consultation duties to planned AI use;
  - §95(2a) extends co-determination over personnel-selection guidelines to guidelines created solely or partly with AI — [betriebsrat.de](https://www.betriebsrat.de/fachartikel/kuenstliche-intelligenz/kuenstliche-intelligenz-neue-rechte-fuer-den-betriebsrat-3133662); [Gleiss Lutz](https://www.gleisslutz.com/de/aktuelles/know-how/Das_Betriebsraetemodernisierungsgesetz.html); [Bundestag Drucksache 19/27318](https://dserver.bundestag.de/btd/19/273/1927318.pdf)

**France**
- On 14 Feb 2025 the Nanterre court ordered a company to suspend AI tools, including a pilot, until its CSE (works council) consultation was complete. The court called the premature rollout a "manifestly unlawful disturbance" and awarded €5,000 damages to the CSE.
- Companies with more than 50 employees must inform and consult the CSE before introducing new technologies. The CSE's opinion is not binding — [NatLawReview](https://natlawreview.com/article/deployment-ai-workplace-france-importance-consulting-work-forces); [Ogletree](https://ogletree.com/?p=76772)

**Netherlands**
- An AI tool that monitors employee behaviour, attendance or performance requires works-council consent under the WOR. Advisory rights apply where AI changes how work is done, and the works council is bound by confidentiality (Art. 20 WOR) — [SHRM](https://www.shrm.org/topics-tools/employment-law-compliance/netherlands-what-can-works-council-do-with-ai)

**Spain**
- **Collective right.** Art. 64.4(d) of the Workers' Statute, introduced by the "Rider Law" (RDL 9/2021, later Law 12/2021), gives works councils a right to the "parameters, rules and instructions" of algorithms and AI that affect working conditions, access to and retention of employment, and profiling — [Garrigues](https://www.garrigues.com/en_GB/new/spain-new-rider-law-presumes-employment-status-and-imposes-information-duties-algorithms)
- **Ministry guidance.** The Labour Ministry's June 2022 guidance reads this as also requiring consultation — [Garrigues](https://garrigues.com/en_GB/new/spanish-ministry-labor-interprets-scope-company-obligations-provide-information-algorithms); [IOE](https://industrialrelationsnews.ioe-emp.org/news/article/spain-publishes-guidance-on-the-use-of-algorithms-in-the-workplace)
- **Case law.** A Spanish court treated a refusal to provide this information as a violation of union freedom — [Cuatrecasas](https://www.cuatrecasas.com/es/spain/laboral/art/obligacion-informacion-algoritmica-llega-tribunales)
- **New individual duty.** Royal Decree 723/2026 has applied since 5 Oct 2026. It adds a written, individual duty to inform each worker about algorithmic or automated systems that decide on working time, pay, tasks or dismissal. The decree's concept of an algorithmic system is broader than "AI". Informing the works council does not replace informing individuals, and for existing contracts the employer has 30 working days from a worker's request — [ECIJA](https://www.ecija.com/actualidad-insights/real-decreto-723-2026-nuevas-obligaciones-de-transparencia-algoritmica-en-las-relaciones-laborales/); [Cuatrecasas](https://www.cuatrecasas.com/es/latam/laboral/art/rd723-2026-informacion-laboral-nuevas-obligaciones); [CMS](https://cms.law/en/esp/publication/las-empresas-deberan-proporcionar-mas-informacion-a-sus-trabajadores-principales-novedades-del-rd-723-2026)

#### US: NYC Local Law 144 (automated employment decision tools)
- **Requirements.** An AEDT must have had a bias audit within one year of use. Audit information must be public, and notices must go to candidates and employees. DCWP has enforced the law since 5 Jul 2023, and its June 2023 guidance says notice must be given "10 business days prior to use of an AEDT" — [NYC DCWP](https://www.nyc.gov/site/dca/about/automated-employment-decision-tools.page)
- **State audit.** The NY State Comptroller's audit (2 Dec 2025) called DCWP's enforcement "ineffective":
  - DCWP received only 2 AEDT complaints between July 2023 and June 2025;
  - auditors found at least 17 instances of potential non-compliance among 32 companies reviewed, while DCWP identified one;
  - DCWP agreed to most of the recommendations — [NY OSC audit](https://www.osc.ny.gov/state-agencies/audits/2025/12/02/enforcement-local-law-144-automated-employment-decision-tools)
- **Outlook.** DLA Piper says the audit signals increased risk for employers — [DLA Piper, 30 Jan 2026](https://www.dlapiper.com/en/insights/publications/2026/01/critical-audit-of-nyc-ai-hiring-law-signals-increased-risk-for-employers). No 2026 amendment to LL 144 was found in the sources searched — [DCWP](https://www.nyc.gov/site/dca/about/automated-employment-decision-tools.page)

#### US: Illinois HB 3773 (Public Act 103-0804, effective 1 Jan 2026)
- **What it prohibits.** The Act amends the Illinois Human Rights Act. It makes it a civil-rights violation for an employer to use AI that has the effect of subjecting employees to discrimination on protected bases, across recruitment, hiring, promotion, selection for training, discharge, discipline and terms of employment. It also bars using zip codes as a proxy for protected classes, and requires notice when AI is used for these purposes — [Illinois General Assembly, P.A. 103-0804](https://www.ilga.gov/legislation/publicacts/fulltext.asp?Name=103-0804); [IDHR](https://dhr.illinois.gov/about-us/legislative-updates/artificial-intelligence-in-employment.html); [SHRM](https://shrm.org/topics-tools/tools/express-requests/illinois-amends-the-human-rights-act-to-limit-the-use-of-predict)
- **Proposed rules (15 May 2026).** IDHR's draft "Subpart J" would have required notice whenever AI influences a covered decision, including the AI product's name and its developer or vendor — [Epstein Becker Green](https://www.ebglaw.com/workforce-bulletin/illinois-proposed-notice-rules-for-complying-with-workplace-ai-anti-discrimination-law)
- **Withdrawal (2 June 2026).** IDHR postponed the rulemaking, including the 10 June hearing. The statutory obligations remain in effect — [Seyfarth](https://www.seyfarth.com/news-insights/illinois-department-of-human-rights-temporarily-withdraws-proposed-rules-on-use-of-artificial-intelligence-in-employment.html). The rules had not been refiled as of late September 2026 — [CASRAI](https://casrai.org/guides/illinois-hb-3773-ai-employment-discrimination)
- **Earlier draft.** An earlier draft of the notice rules circulated in December 2025 — [Workplace Privacy Report](https://www.workplaceprivacyreport.com/2025/12/articles/artificial-intelligence/illinois-draft-ai-notice-regulations-what-employers-need-to-know/)

#### US: Colorado (SB 24-205, now replaced by SB 26-189)
- **Delay.** SB 25B-004 (signed 28 Aug 2025) moved SB 24-205's effective date from 1 Feb 2026 to 30 Jun 2026 — [NatLawReview](https://natlawreview.com/article/colorado-delays-comprehensive-ai-law-further-changes-anticipated); [AI Policy Tracker](https://aipolicytracker.org/changes/2025-08-28-colorado-ai-act-delayed)
- **Replacement.** SB 26-189 was signed on 14 May 2026 (Lathrop GPM says 20 May). It takes effect on 1 Jan 2027 and replaces the 2024 law with a narrower ADMT regime — [Paul Hastings](https://www.paulhastings.com/insights/client-alerts/colorado-enacts-new-narrower-less-burdensome-ai-law); [Buchalter](https://www.buchalter.com/insights/colorado-rewrites-its-ai-law-what-employers-must-know-about-sb-26-189/); [Lathrop GPM](https://www.lathropgpm.com/insights/colorado-enacts-new-law-regulating-automated-decision-making-technology/)
- **Obligations removed:** impact assessments, risk-management programmes, annual reviews, reporting discriminatory outcomes to the Attorney General, AI-interaction notices, and the affirmative duty to avoid algorithmic discrimination. That duty is replaced by a prohibition on violating existing anti-discrimination law.
- **Obligations retained for deployers:**
  - clear notice before using ADMT that materially influences a consequential decision (including employment);
  - within 30 days of an adverse decision, a plain-language explanation of the decision and the tool's role;
  - on request, data correction and human review "to the extent commercially reasonable";
  - records kept for at least three years.
- **Exclusions:** tools that "only summarize or organize information for human review", among others. Non-residents and independent contractors are not covered.
- **Enforcement:** by the Attorney General only, at up to $20,000 per violation, with a 60-day cure period. Developer liability is apportioned by fault, and indemnity clauses for a party's own algorithmic discrimination are void — [Littler](https://littler.com/news-analysis/asap/colorado-amends-its-artificial-intelligence-law-substantially-reducing)
- **Rulemaking.** The Attorney General must adopt rules before 1 Jan 2027. Proposed rules (4 CCR 904-6) were noticed on 11 Aug 2026 — [Colorado AG notice](https://coag.gov/app/uploads/2026/08/2026.08.11-Notice-of-Hearing.docx). An interim draft covering the ADMT Act and the Chatbot Safety Act (HB 26-1263) had comments due by 26 Oct 2026 — [Akin Gump, Oct 2026](https://www.akingump.com/en/insights/ai-law-and-regulation-tracker/colorado-attorney-general-releases-interim-draft-rules-implementing-admt-and-chatbot-safety-acts)
- **Litigation.** xAI v. Weiser (D. Colo. No. 1:26-cv-01515) was filed on 9 Apr 2026, and DOJ moved to intervene on 24 Apr 2026. Under a stipulated order, xAI files its preliminary-injunction motion within 28 days of final rule adoption, and there is no enforcement until 14 days after the court rules on it — [Davis Polk](https://www.davispolk.com/insights/client-update/colorado-repeals-and-replaces-landmark-ai-act-publishes-draft-rules-public); [JD Supra](https://www.jdsupra.com/legalnews/colorado-ai-law-in-flux-comprehensive-2107294/)

#### US: California
- **Civil Rights Council FEHA regulations.**
  - Approved June 2025 and effective 1 Oct 2025. An automated-decision system can violate California law if it harms applicants or employees on protected bases. Disability-related assessments, including tests, questions or games, may be unlawful medical inquiries. Employment records, including automated-decision data, must be kept for at least four years — [California Civil Rights Council](https://calcivilrights.ca.gov/2025/06/30/civil-rights-council-secures-approval-for-regulations-to-protect-against-employment-discrimination-related-to-artificial-intelligence/)
  - An ADS is "[a] computational process that makes a decision or facilitates human decision making regarding an employment benefit" — [Mayer Brown](https://www.mayerbrown.com/en/insights/publications/2025/08/california-adopts-new-employment-ai-regulations-effective-october-1-2025)
  - Anti-bias testing, and its quality, recency, scope and results, are relevant to the defence, and the absence of testing can be used against the employer — [Proskauer](https://www.proskauer.com/blog/californias-new-ai-employment-regulations-are-set-to-go-into-effect-on-october-1-2025)
  - Sources disagree on how far testing is required. Bloomberg Government reports no mandatory bias audit — [BGov](https://news.bgov.com/antitrust/california-ai-job-bias-rules-carry-backdoor-mandate-for-audits) — while Littler describes the regulations as requiring anti-bias testing — [Littler](https://www.littler.com/news-analysis/asap/california-approves-landmark-ai-employment-regulations)
- **CPPA ADMT regulations (CCPA).**
  - Employers using ADMT for significant employment decisions must comply by 1 Jan 2027. They must give a pre-use notice and offer an opt-out (with narrow exceptions) and access and appeal rights — [Akin Gump](https://www.akingump.com/en/insights/alerts/new-california-regulations-regarding-employer-use-of-automated-decision-making-technology-compliance-required-by-january-1-2027); [Littler](https://littler.com/news-analysis/asap/californias-long-awaited-final-regulations-automated-decisionmaking-create-new)
  - At least two opt-out methods are required — [Fisher Phillips](https://www.fisherphillips.com/en/news-insights/new-california-regs-will-impact-your-ai-and-privacy-policies.html)
  - Risk-assessment timing conflicts between sources, but submissions for 2026–27 are due 1 Apr 2028 — [White & Case](https://www.whitecase.com/insight-alert/cppa-finalizes-rules-admt-risk-assessments-and-cybersecurity-audits-requirements); [Manatt](https://www.manatt.com/insights/newsletters/client-alert/california-finalizes-rules-on-automated-decisionmaking-risk-assessments-cybersecurity-audits)

#### US: Texas and the federal preemption push
- **Texas TRAIGA (HB 149).** Signed on 22 Jun 2025 and effective 1 Jan 2026. It bars developing or deploying AI "with the intent to unlawfully discriminate", and disparate impact alone is insufficient to show intent. Private employers have no duty to run impact assessments or disclose AI use. Penalties for continuing violations are $2,000–$40,000 per day. Federal disparate-impact exposure remains — [Littler](https://www.littler.com/news-analysis/asap/texas-joins-fray-and-enacts-ai-legislation); [Sheppard Mullin](https://www.sheppard.com/insights/blogs/texas-joins-the-ai-regulation-wave-key-employer-takeaways-from-the-texas-responsible-artificial-intelligence-governance-act); [K&L Gates](https://www.klgates.com/Pared-Back-Version-of-the-Texas-Responsible-Artificial-Intelligence-Governance-Act-Signed-Into-Law-6-24-2025)
- **Federal executive order (December 2025).** "Ensuring a National Policy Framework for Artificial Intelligence" directs the Attorney General to create an AI Litigation Task Force to challenge state AI laws, and names Colorado's law as an example — [White House fact sheet](https://whitehouse.gov/fact-sheets/2025/12/fact-sheet-president-donald-j-trump-ensures-a-national-policy-framework-for-artificial-intelligence); [DLA Piper](https://www.dlapiper.com/en/insights/publications/2025/12/new-executive-order-aims-to-preempt-state-ai-regulation)
- **Legal effect.** Commentators agree employers must keep complying with state laws unless courts invalidate them — [Ropes & Gray, Mar 2026](https://www.ropesgray.com/en/insights/alerts/2026/03/examining-the-landscape-and-limitations-of-the-federal-push-to-override-state-ai-regulation). DOJ's intervention in xAI v. Weiser is the concrete federal action found — [Davis Polk](https://www.davispolk.com/insights/client-update/colorado-repeals-and-replaces-landmark-ai-act-publishes-draft-rules-public)

#### Other notable jurisdictions
- **South Korea.** The AI Basic Act took effect on 22 Jan 2026 and names hiring as a high-impact area. Operators must notify users in advance and manage risk. Workforce management is not covered, unlike under the EU AI Act. Enforcement may have a grace period for fines — [Littler](https://www.littler.com/news-analysis/asap/understanding-south-koreas-new-ai-law-key-considerations-multinational-employers); [Cooley](https://www.cooley.com/news/insight/2026/2026-01-27-south-koreas-ai-basic-act-overview-and-key-takeaways)
- **Ontario.**
  - Since 1 Jan 2026, publicly advertised job postings by employers with 25+ employees must disclose any use of AI to "screen, assess or select applicants" — [Ontario.ca](https://www.ontario.ca/document/your-guide-employment-standards-act-0/requirements-related-publicly-advertised-job)
  - As of Feb 2026, the Ministry had issued no guidance on the broad AI definition — [Osler](https://www.osler.com/en/insights/blogs/employment-and-labour-law-blog/ai-in-hiring-ontario-employers-grappling-with-new-job-posting-disclosure-requirement/)
- **United Kingdom.**
  - DUAA section 80 took effect on 5 Feb 2026 and replaced UK GDPR Art. 22 with Arts. 22A–22D. The general restriction now applies mainly where significant decisions rely on special-category data — [Travers Smith](https://www.traverssmith.com/knowledge/knowledge-container/uks-data-protection-reforms-take-effect-a-new-era-for-automated-decision-making/); [SI 2026/82](https://legislation.gov.uk/uksi/2026/82)
  - Discrimination law and other duties still apply — [DLA Piper](https://privacymatters.dlapiper.com/2026/02/uk-commencement-of-the-data-protection-provisions-in-the-data-use-and-access-act/)

#### SAP Global AI Ethics Policy and AI Ethics Handbook
- **Scope.** The policy "applies to SAP and all its employees worldwide". It defines obligations for employees involved in the "development, deployment and sale of AI systems" — [SAP AI Ethics Handbook, external edition, updated Aug 2023](https://news.sap.com/sea/files/2024/01/11/SAP-AI-Ethics-Handbook.pdf)
- **Red lines.** These are prohibited, and work on them must "immediately stop":
  - Human surveillance: targeting individuals or groups by biometrics, facial recognition or other identifiable features, in disregard or abuse of their rights;
  - Discrimination: purposes that cause individuals or groups to be discriminated against or excluded;
  - Deanonymisation of anonymised data;
  - Manipulation: deception or unfair manipulation through public forums, media or moderation;
  - Undermining human debate or democratic electoral systems;
  - Intentionally harmful impacts on users and those affected;
  - Environmental harm — [SAP AI Ethics Handbook](https://news.sap.com/sea/files/2024/01/11/SAP-AI-Ethics-Handbook.pdf)
- **High-risk criteria:**
  - processing personal data (anonymised data does not qualify);
  - processing sensitive data (e.g., sexual orientation, religion, biometrics);
  - fully or partially automated decision-making without human intervention (recommender systems excluded);
  - negative effects on well-being or fundamental rights;
  - high-risk domains that explicitly include **"Employment/HR"**. The handbook cites "Amazon's case of a discriminating AI recruiting tool" as the rationale.
  - High-risk cases "are not prohibited" but must pass the AI Ethics Steering Committee's assessment before further development, deployment or sale — [SAP AI Ethics Handbook](https://news.sap.com/sea/files/2024/01/11/SAP-AI-Ethics-Handbook.pdf)
- **Product standards** linked to the policy:
  - DPP-350 "Allow human intervention for all automated decision processes";
  - DPP-361 "Provide transparency when using AI during processing of personal data";
  - "Ensure used AI methods do not result in inaccuracies detrimental to data subjects' rights";
  - safeguards for personal data used in training — [SAP AI Ethics Handbook](https://news.sap.com/sea/files/2024/01/11/SAP-AI-Ethics-Handbook.pdf)
- **Newer versions.** Search results indicate a policy Version 3.0 dated 15 Jun 2026 and a handbook "Updated version: May 2026"; their text could not be retrieved — [SAP Global AI Ethics Policy](https://www.sap.com/documents/2022/01/a8431b91-117e-0010-bca6-c68f7e60039b.html); [SAP News on the updated handbook](https://news.sap.com/2024/09/updated-sap-ai-ethics-handbook-helps-create-ethical-ai/)
- **Policy carried into build guidance.** SAP's Joule Studio guidance ties mandatory confirmation steps before create, update or delete actions to "user consent and AI ethics" — [SAP Architecture Center](https://architecture.learning.sap.com/docs/golden-path/ai-golden-path/build-and-deliver/joule-skills)

### Inferences
**Risk map for custom HR AI features**

This is an analysis based on the cited texts: AI Act Annex III and Arts. 5, 6(3), 25, 26 and 50; GDPR Arts. 22 and 35; WP248; BetrVG; and the US laws above.

| Custom feature (examples) | EU AI Act tier | Other EU triggers | US triggers | Key controls |
|---|---|---|---|---|
| Candidate screening, ranking, résumé scoring or classification (SmartHire, TalentScan, recruiting agents) | **High-risk**, Annex III 4(a); profiling rules out 6(3) | GDPR Art. 22 if solely automated; DPIA; DE §95(2a) and §87(1) no. 6; ES Art. 64.4(d) and RD 723/2026 | NYC LL 144 bias audit and notice; IL notice and anti-discrimination; CO notice, explanation and review from 2027; CA FEHA 4-year records and bias testing; CPPA 2027; Ontario posting disclosure; Korea notice | If custom-built, full provider duties (Arts. 9–17, 43, 49); Art. 26 oversight, logs ≥6 months and worker notice; bias testing; human review; explanation |
| Targeted job advertising, candidate sourcing | **High-risk**, Annex III 4(a) explicitly | DPIA | LL 144 if it substantially assists decisions; IL; CA | As above |
| Interview analysis using video, voice or emotion | **Prohibited** where it infers emotions at work (Art. 5(1)(f), since Feb 2025); otherwise high-risk | Biometric data under GDPR Art. 9 | LL 144; IL; CA medical-inquiry risk | Don't build emotion inference; SAP red lines on biometric surveillance |
| Skills inference used for matching, promotion or internal mobility | Likely **high-risk** under 4(a)/(b) (promotion, allocation by traits) | Profiling; DPIA; works council | IL covers promotion and training selection; CO "consequential decision" | Provider or deployer duties; transparency to employees |
| Performance evaluation support, calibration, performance summaries | **High-risk** under 4(b) ("monitor and evaluate performance"); 6(3)(d) "preparatory" is unavailable when profiling | DE §87(1) no. 6 is squarely triggered; NL WOR consent; FR CSE | IL (discipline, terms); CO; CA | Works-council agreement; human decision; logs; employee notice |
| Task allocation or scheduling based on behaviour or traits; productivity monitoring; attrition-risk scores | **High-risk** under 4(b) | §87(1) no. 6; WOR consent; ES individual information | IL; CO; CA | As above, plus purpose limitation |
| Approval automation (leave, overtime, expenses) where AI decides | Potentially **high-risk** (4(b), "decisions affecting terms") if not purely rule-based | GDPR Art. 22 if solely automated; RD 723/2026 covers working time and pay | CO if consequential; CA ADS records | Human-in-the-loop (SAP DPP-350 principle); confirmation steps |
| Employee data lookup or updates through Joule skills or agents | Generally **not Annex III** (no evaluative decision) | GDPR security and RBP; works council if usage logs can monitor behaviour | Low | Principal propagation; confirmation for writes; access logging |
| HR policy Q&A chatbot, onboarding assistant | **Not Annex III**; Art. 50(1) "you are talking to AI" disclosure from 2 Aug 2026 | GDPR if personal data is processed; possibly §87(1) no. 6 via logs (broad Taylor Wessing reading) | CO excludes tools that only summarise or organise for human review; no AI-interaction notice under SB 26-189 | Disclosure; grounding with citations; hallucination testing; escalation to humans |
| Writing assistance (job descriptions, goals, feedback drafts, course descriptions) | Usually **not high-risk** (not a decision about a person); at most 6(3)(b) territory | Low; bias in job-ad language under equality law | Low; CA and IL if output drives decisions | Human review; inclusive-language checks |
| Translation of HR content | Minimal risk | Low | Low | Quality review for legal texts |
| Learning assistant or recommendations | Usually minimal; **high-risk** under Annex III 3 if it determines access to training or evaluates learning outcomes | DPIA if it profiles | IL covers "selection for training" | Keep recommendations advisory |
| HR analytics Q&A over aggregated data | Minimal if aggregated or anonymised; becomes 4(b) profiling if individual predictions drive decisions | DPIA; works council | CO and IL if individual decisions follow | Aggregation thresholds; no individual scoring |

**What this means for builders**
- **Custom high-risk builds carry provider duties.** A customer who builds a candidate-ranking or performance-evaluation tool on BTP, even on a third-party GPAI model such as one routed through the Generative AI Hub, is very likely the "provider" of a high-risk system (Art. 25(1)(c)). That means risk management, data governance, technical documentation, logging, a human-oversight design, conformity assessment and EU database registration by 2 Dec 2027. Buying an SAP-delivered feature leaves most provider duties with SAP and only deployer duties (Art. 26) with the customer. Regulatory burden is therefore a strong build-vs-buy factor.
- **Use the deferral, but not as a reason to stop.** The 2 Dec 2027 date gives about 12 months from today. It removes nothing, and GDPR, works-council and US duties apply now: Illinois since 1 Jan 2026, California FEHA since 1 Oct 2025, NYC since 2023. Colorado SB 26-189 and the CPPA ADMT rules start on 1 Jan 2027, which is only about 5 weeks away.
- **Low-risk work is the safer starting point.** Policy Q&A, writing assistance, translation and data-lookup agents need transparency, accuracy, security and works-council handling, but not high-risk conformity. That fits practitioners' advice to start with human-in-the-loop, low-risk use cases.
- **German deployments need a works-council agreement first.** Most SuccessFactors AI rollouts in Germany will need one because the employer provides the tool and usage logs can monitor behaviour. For screening tools, §95(2a) also applies.
- **SAP's ethics policy binds SAP, not customers.** It governs SAP's own development, deployment and sale; nothing found extends it to customers' own BTP builds. Its red lines (biometric surveillance, discrimination) and its classification of HR as high-risk with mandatory human intervention (DPP-350) are a useful internal benchmark. A custom build that automates HR decisions without human intervention would go beyond what SAP permits itself without Steering Committee review.

### Gaps
- **CJEU Dun & Bradstreet Austria (C-203/22, 2025)** on explaining the "logic involved" could not be verified in this session; the IAPP source found predates it.
- **NYC LL 144 specifics** were not verified against DCWP's final rules: AEDT definition, impact-ratio methodology (sex, race/ethnicity, intersectional), independent-auditor criteria and penalty amounts.
- **Illinois:** it is unknown whether IDHR refiled its AI notice rules after late September 2026.
- **Colorado:** it is unknown whether the Attorney General finally adopted the SB 26-189 rules after the October 2026 comment period. Any xAI preliminary-injunction ruling, which could delay enforcement past 1 Jan 2027, was not found.
- **The GDPR part of the Digital Omnibus:** no source dated November 2026 confirmed whether Parliament has adopted its position or trilogues have concluded.
- **SAP AI Ethics Policy v3.0 (15 Jun 2026) and the May 2026 handbook:** their text could not be retrieved (sap.com returned 403), so any 2026 changes to the red lines or HR provisions are unverified. The red-line and high-risk content above comes from the August 2023 handbook.
- **Other works-council regimes:** Austria (ArbVG §96/96a) and Italy (Workers' Statute Art. 4; Decreto Trasparenza on automated systems) were not researched.
- **Other US items not researched:** the federal EEOC/Title VII disparate-impact posture in 2026, the Illinois AI Video Interview Act and Maryland's interview facial-recognition law.
- **Spain's RD 723/2026:** details come from law-firm summaries; the BOE text, including whether the publication date is 9 or 15 Sept 2026, was not checked.
