# SAP SuccessFactors built-in AI: Talent Acquisition (Recruiting, Recruiting Marketing, SmartRecruiters), Onboarding, Employee Central, Employee Central Payroll, Time, HR Service Delivery and People Analytics (state as of 29 Nov 2026, 2H 2026 release)

*Method and status vocabulary.* Most product facts come from SAP Help Portal pages, read on 29 Nov 2026 in their "2H 2026" (version 2611) or "Cloud" versions, from SAP's What's New (release information) topics, and from public SAP Knowledge Base Articles (KBAs). The status labels are SAP's own lifecycle terms:
- **[GA]**: General Availability.
- **[GA-phased]**: "General Availability in a Phased Approach". SAP warns these features "may not yet be available in your region or environment".
- **[RA/EAC]**: Restricted Availability, i.e. the SAP Early Adopter Care program. These "are not available to users outside of this program".
- **[Announced]**: appears only in SAP press releases or keynotes, not in product documentation.
- **[Roadmap]**: planned.
- **[Deprecated]**: on SAP's deprecation path.

"AI units" means the SAP AI Units license, the consumption credit SAP uses for "Premium AI". Where a fact comes only from a search-engine summary of a page I could not open, it is marked *(search summary)* and should be treated as lower confidence.

---

## 1. Recruiting and Recruiting Marketing: which AI features exist in SAP SuccessFactors Recruiting, what each does, and what each does not do

### Takeaway
SuccessFactors Recruiting (the classic "RCM/RMK" application) ships seven native AI features, all of them Premium and requiring AI units. Each is either generative text (job description enhancement, interview question generation, interview feedback insights, the writing assistant) or AI skills extraction and matching (skills on requisitions, skills on applications, "Skills Compatibility" screening, and career-site resume-to-job matching). Several capabilities are not native to SF Recruiting:
- candidate ranking or shortlisting
- AI sourcing or rediscovery
- a candidate chatbot
- AI interview scheduling
- a dedicated job-posting translation workflow

Those come only through the separately licensed SmartRecruiters Winston. Winston Chat has been available on SF career sites since 23 Feb 2026, and Winston self-scheduling since 15 May 2026. All new 2H 2026 recruiting AI is SmartRecruiters-based.

### Cited Findings

#### Licensing frame for every Recruiting AI feature
- SAP's 2H 2026 Premium AI table lists seven Recruiting features: AI-assisted job description enhancement, interview questions generation, skills validation for job applicants, skills matching for applicant screening, job skills on career sites, skills validation for job requisitions, and interview feedback insights. — [SAP Help: Premium AI Features in SAP SuccessFactors](https://help.sap.com/docs/successfactors-platform/using-admin-center/premium-ai-features-in-sap-successfactors)
- SAP's definition: "Premium AI capabilities require purchasing of AI units license. All features using generative AI capabilities and Joule messages that exceed a customer's annual usage allocation are considered to be Premium AI." Unit values per feature are published separately in the "SAP AI Services List". — [SAP Help: Premium AI Features](https://help.sap.com/docs/successfactors-platform/using-admin-center/premium-ai-features-in-sap-successfactors)
- The help page of each Recruiting AI feature lists "You've purchased the AI units license" as a prerequisite. — [Enhancing Job Description with AI](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RECRUITING/8477193265ea4172a1dda118505ca631/619d32bc283e42e3891f6e6c73796141.html); [Generating Interview Questions](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RECRUITING/8477193265ea4172a1dda118505ca631/6af6d7bba057431fa2688b4b331e3a7c.html); [Generating Interview Feedback Insights](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RECRUITING/8477193265ea4172a1dda118505ca631/409e1b8c771a467babcf2d2b9110e438.html); [Viewing Skills Compatibility](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RECRUITING/8477193265ea4172a1dda118505ca631/f66993dbe26a433ba88b9f3b2da4b9a9.html); [Extracting Skills from Job Descriptions with AI](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RECRUITING/8477193265ea4172a1dda118505ca631/4bd62a616a274744a2f05bece86fc8b4.html)
- SAP's list of free "Base AI" features contains no Recruiting feature. Its entries are skills standardization, Opportunity Marketplace recommendations, Learning recommendations and skills association, and Career Explorer. — [SAP Help: Base AI Features in SAP SuccessFactors](https://help.sap.com/docs/SAP_SUCCESSFACTORS_PLATFORM/6c9f794920b947648737d914a669f195/07edb5775be5405aab168b155bbcba0f.html)
- SAP Discovery Center has AI-feature entries for "SAP SuccessFactors Recruiting, applicant screening" and "SAP SuccessFactors Recruiting, job skills on career sites", described as Premium. — [Discovery Center: applicant screening](https://discovery-center.cloud.sap/ai-feature/3ea4fec4-1f6d-4865-9459-54ac5b337641/); [Discovery Center: job skills on career sites](https://discovery-center.cloud.sap/ai-feature/fda4fbef-a125-48bf-ade6-6fbf21dc91d9/) *(search summary; JS pages not rendered)*
- SAP's product page for interview question generation says AI Units are required. One regional variant says the offering "can only be bought as part of the package Joule Premium for Customer Experience", which looks like an SAP page error. — [sap.com: Recruiting interview questions generation](https://www.sap.com/products/hcm/successfactors-recruiting-interview-questions-generation.html) *(search summary)*
- Admin enablement goes through Admin Center > AI Services Administration > Feature Settings > Recruiting (e.g., "Assisted Interview Questions"), plus "AI Access" role-based permissions. — [SAP Learning: Using AI to Increase Efficiency in SF Recruiting](https://learning.sap.com/courses/sap-successfactors-recruiting-recruiter-experience-administration/using-ai-to-increase-efficiency-in-sap-successfactors-recruiting) *(search summary)*; [Generating Interview Questions](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RECRUITING/8477193265ea4172a1dda118505ca631/6af6d7bba057431fa2688b4b331e3a7c.html)
- Buying AI units automatically enables two Provisioning switches: "Enable AI-Assisted SAP SuccessFactors HCM Content Generator" and "Enable AI-Assisted SAP SuccessFactors HCM Skills". If these are greyed out, the AI unit purchase has not completed. — [KBA 3595168: How to enable AI features in SuccessFactors](https://userapps.support.sap.com/sap/support/knowledge/en/3595168)
- Technology: SAP points to "Generative AI on SAP BTP" on the SAP Architecture Center as the underlying architecture. Each feature maps to an "SAP AI Services List" service, such as "SAP SuccessFactors AI-assisted content generation" or "SAP SuccessFactors AI-assisted Applicant Screening". — [SAP Help: Premium AI Features](https://help.sap.com/docs/successfactors-platform/using-admin-center/premium-ai-features-in-sap-successfactors)

#### R1. AI-assisted job description enhancement / generation [GA, Premium]
- **What and for whom:** "Recruiters (hiring managers) can enhance and generate job descriptions using generative AI capabilities." — [Enhancing Job Description with AI](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RECRUITING/8477193265ea4172a1dda118505ca631/619d32bc283e42e3891f6e6c73796141.html)
- **Inputs:** By default the AI reads standard fields from the original job requisition. Customers can add other requisition fields as reference sources through the "AI-Enhanced Job Description" Metadata Framework object. — [SAP Help: Premium AI Features](https://help.sap.com/docs/successfactors-platform/using-admin-center/premium-ai-features-in-sap-successfactors) The internal job description and job title are always used as sources. — [Enhancing Job Description with AI](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RECRUITING/8477193265ea4172a1dda118505ca631/619d32bc283e42e3891f6e6c73796141.html)
- **Configuration limits:**
  - These field types are not supported as reference fields: enum, derived, attachment, instruction, jobcode, questions, operator, operator team.
  - "Tokens in the job description aren't supported when you enhance the job description using AI."
  - Admins need MDF permissions on "Recruiting AI Enhanced Job Description".
  
  — [Enhancing Job Description with AI](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RECRUITING/8477193265ea4172a1dda118505ca631/619d32bc283e42e3891f6e6c73796141.html)
- **Human in the loop:**
  - The user sees an AI Usage Acknowledgment and chooses Continue or Decline.
  - The user then picks the Current or the Generated description.
  - With Job Profile Builder enabled, the user chooses Current or Generated for each section.
  - Finally the user chooses Accept or Discard.
  
  — [Enhancing Job Description with AI](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RECRUITING/8477193265ea4172a1dda118505ca631/619d32bc283e42e3891f6e6c73796141.html)
- **Language:** Generated text follows the locale of the job requisition. — [KBA 3396784: SuccessFactors Generative AI Multilingual Creation](https://userapps.support.sap.com/sap/support/knowledge/en/3396784)
- **Release:** The keywords of SAP's generative AI availability KBA tie "job description … enhance using AI" (RCM-117092) and "interview questions" (RCM-117700) to "2H, 2023". This suggests both shipped with 2H 2023. — [KBA 3391334: SuccessFactors Generative AI Availability](https://userapps.support.sap.com/sap/support/knowledge/en/3391334)
- **Feedback:**
  - SAP added Product Experience (PX) Insights surveys for embedded AI, including "Assisted Job Descriptions", in 1H 2026 (valid 15 May 2026). — [SAP What's New: Expanded PX Insights Surveys for AI-Assisted Experiences](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/9440d06f360b47d2bd2ff9a4f1c5a68a.html)
  - LeverX (Oct 2026) notes that hiring managers still need to add site-specific requirements to the draft. — [LeverX: AI Recruiting in SAP SuccessFactors](https://leverx.com/blog/ai-recruiting-in-sap-successfactors)

#### R2. AI-assisted interview question generation [GA, Premium]
- **What:** "Interviewers can generate interview questions based on the job description using generative AI." The scenario reads only the job description. — [SAP Help: Premium AI Features](https://help.sap.com/docs/successfactors-platform/using-admin-center/premium-ai-features-in-sap-successfactors)
- **Channel constraint:** The feature appears only in the SAP SuccessFactors app in Microsoft Teams. Interviewers get a notification 24 hours before the interview. It requires all three of:
  - "Enable Interview Alerts in Microsoft Teams"
  - AI Services Administration > Assisted Interview Questions
  - the "AI Access > Assisted Interview Questions" permission
  
  — [Generating Interview Questions](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RECRUITING/8477193265ea4172a1dda118505ca631/6af6d7bba057431fa2688b4b331e3a7c.html)
- **Human in the loop:** "The AI Usage Acknowledgment dialog is not applicable for generating interview questions". Users are told to "review the results and make the necessary changes." — [Generating Interview Questions](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RECRUITING/8477193265ea4172a1dda118505ca631/6af6d7bba057431fa2688b4b331e3a7c.html)
- **Language:** Questions use the interviewer's default SuccessFactors locale, "not Microsoft Teams". — [KBA 3396784](https://userapps.support.sap.com/sap/support/knowledge/en/3396784)
- **Data centers:** For Recruiting notification cards in the SuccessFactors app, "The Generative AI feature is available only in some of the data centers". — [SAP Help: Recruiting Notification Cards in the SAP SuccessFactors App](https://help.sap.com/docs/SAP_SUCCESSFACTORS_PLATFORM/3adee415c1eb4b918bc0172afc76948c/e14bc15324994085a0bae5d5ebbd2491.html)
- **Vendor claim:** "up to 87%" reduction in interview preparation cost. — [sap.com product page](https://www.sap.com/products/hcm/successfactors-recruiting-interview-questions-generation.html) *(search summary)*

#### R3. AI-assisted skills validation for job requisitions [GA, Premium]
- **What:** Recruiters and hiring managers extract skills from job requisitions and add them with AI, then categorize a job's critical skills. — [SAP Help: Premium AI Features in Onboarding (suite table)](https://help.sap.com/docs/successfactors-onboarding/implementing-onboarding/premium-ai-features-in-sap-successfactors-onboarding); [SAP Help: Premium AI Features](https://help.sap.com/docs/successfactors-platform/using-admin-center/premium-ai-features-in-sap-successfactors) Recruiters classify skills as primary or secondary and can add or remove them. — [LeverX](https://leverx.com/blog/ai-recruiting-in-sap-successfactors)
- **Skills Unification [GA, valid 12 Dec 2025, 2H 2025 / 1H 2026]:** A unified skills picker adds AI-extracted skills and Talent Intelligence Hub skills to the job requisition, the job profile and Interview Central. — [SAP What's New: Skills Unification for Job Requisition and Interview Central](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/c4a15500ddd548d898f91ee5175f91ac.html)
- **Automatic transfer of recruiting skills to Growth Portfolio [GA, 2H 2025, 14 Nov 2025; requires AI units]:** When a candidate reaches Hired, the skills matched and assessed during recruiting move into the employee's Growth Portfolio. — [SAP What's New: Automatic Transfer of Recruiting Skills to Growth Portfolio](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/8bd1370af5bf429fb8fa068f034c1d79.html)

#### R4. AI-assisted skills validation for job applicants [GA, Premium]
- **What:** AI extracts the applicant's skills from the resume. The applicant can then search for, add or remove skills on the career site. — [SAP Help: Premium AI Features](https://help.sap.com/docs/successfactors-platform/using-admin-center/premium-ai-features-in-sap-successfactors)

#### R5. AI-assisted skills matching for applicant screening ("Skills Compatibility") [GA, Premium]
- **What:** AI extracts job skills from the job description and applicant skills from the resume. Recruiters and hiring managers see the compatibility in Applicant Management. — [SAP Help: Premium AI Features](https://help.sap.com/docs/successfactors-platform/using-admin-center/premium-ai-features-in-sap-successfactors); [Viewing Skills Compatibility](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RECRUITING/8477193265ea4172a1dda118505ca631/f66993dbe26a433ba88b9f3b2da4b9a9.html)
- **Configuration:** Enable "Assisted Applicant Screening" in AI Services Administration. A business-rule scenario, "Configure AI-Assisted Skills Matching Eligibility for Job Requisition", controls which requisitions use the feature; "Without any rule, the functionality will be active for all job requisitions by default." — [Viewing Skills Compatibility](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RECRUITING/8477193265ea4172a1dda118505ca631/f66993dbe26a433ba88b9f3b2da4b9a9.html)
- **Limitation:** "Skills Compatibility isn't evaluated for a job requisition if it has already been receiving applications before the Assisted Applicant Screening option was enabled." — [Viewing Skills Compatibility](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RECRUITING/8477193265ea4172a1dda118505ca631/f66993dbe26a433ba88b9f3b2da4b9a9.html)
- **Consultant feedback (LeverX):**
  - The score "should not be treated as a definitive measure of proficiency or overall candidate suitability".
  - Unsupported resume languages can prevent the score from being calculated.
  - Customers should test the languages candidates actually use.
  - Results depend on data quality.
  
  — [LeverX](https://leverx.com/blog/ai-recruiting-in-sap-successfactors)

#### R6. AI-assisted job skills on career sites (Recruiting Marketing / Career Site Builder) [GA, Premium]
- **What:** Candidates upload a resume on the career site and get jobs that match their skills. — [SAP Help: Premium AI Features](https://help.sap.com/docs/successfactors-platform/using-admin-center/premium-ai-features-in-sap-successfactors)
- **Prerequisites and mechanics:**
  - AI units and the Unified Data Model are required.
  - Turn on "Assisted Job Skills for Career Site Builder".
  - Run the scheduled job "Extract Skills from Job Description Using AI" for existing postings.
  - Skills are extracted only when a job is posted, and only for active requisitions with internal, external, internal-private or external-private postings.
  
  — [Extracting Skills from Job Descriptions with AI](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RECRUITING/8477193265ea4172a1dda118505ca631/4bd62a616a274744a2f05bece86fc8b4.html) In Career Site Builder, enable "Enable AI-Assisted Skills Matching for Resumes". An optional candidate consent agreement, the Upload Resume component and the Skills Cloud component are available. — [SAP Help: Premium AI Features for Recruiting](https://help.sap.com/docs/successfactors-recruiting/setting-up-and-maintaining-sap-successfactors-recruiting/premium-ai-features-for-recruiting)
- **Limitation:** The uploaded resume and extracted skills are "retained for 30 minutes and are not associated with a job application", so candidates must upload again when they apply. — [LeverX (citing SAP)](https://leverx.com/blog/ai-recruiting-in-sap-successfactors)

#### R7. AI-assisted interview feedback insights [GA, Premium]
- **What:** Recruiters and hiring managers generate one consolidated insight from multiple interviewers. It draws on:
  - skill and competency assessments, comments, notes, skill-specific feedback and the final recommendation
  - context fields: requisition title, description and locale; the candidate's current role and locale; the interviewer's name, department, locale and role
  
  — [SAP Help: Premium AI Features](https://help.sap.com/docs/successfactors-platform/using-admin-center/premium-ai-features-in-sap-successfactors)
- **Prerequisites:** AI units; the "Assisted Interview Feedback Insights" permission and its AI Services Administration toggle; the "View Candidate Rating" permission in the requisition template. — [Generating Interview Feedback Insights](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RECRUITING/8477193265ea4172a1dda118505ca631/409e1b8c771a467babcf2d2b9110e438.html)
- **Limits and human in the loop:**
  - "At least one interviewer must provide at least one input."
  - Audit data is kept in the Applicant Information Change History.
  - SAP cautions that AI "may have limitations in fully understanding context, complex human emotions, and nuanced feedback."
  
  — [Generating Interview Feedback Insights](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RECRUITING/8477193265ea4172a1dda118505ca631/409e1b8c771a467babcf2d2b9110e438.html) Insights can be regenerated. — [LeverX](https://leverx.com/blog/ai-recruiting-in-sap-successfactors)
- **Vendor claim:** "Reduce recruiter time on interview feedback by 70%". — [sap.com use case](https://www.sap.com/use-cases/reduce-recuiter-time-on-interview-feedback) *(search summary)*

#### R8. AI-assisted writing in Recruiting (includes the only "translation" capability) [GA, generative AI and therefore Premium by SAP's definition]
- **Where:** All Rich Text Editor fields, including job description fields (with or without a job profile), offer letters, interview scheduling, contacting candidates, job posting agency comments, and "all email functionalities". — [SAP Help: Premium AI Features for Recruiting](https://help.sap.com/docs/successfactors-recruiting/setting-up-and-maintaining-sap-successfactors-recruiting/premium-ai-features-for-recruiting)
- **Actions:** Enhance Writing, Change Tone, Make Shorter, Make Longer, Make Bulleted List, Analyze Text (a "safety scan … to detect bias" with suggested replacements) and Translate. — [SAP Help: Premium AI Features for Recruiting](https://help.sap.com/docs/successfactors-recruiting/setting-up-and-maintaining-sap-successfactors-recruiting/premium-ai-features-for-recruiting)
- **Translate scope:** From en-US to "all 46 languages supported in SAP SuccessFactors". Full translation in any direction only between English (US), German, French, Spanish, Portuguese, Chinese (Simplified) and Japanese. — [SAP Help: Premium AI Features for Recruiting](https://help.sap.com/docs/successfactors-recruiting/setting-up-and-maintaining-sap-successfactors-recruiting/premium-ai-features-for-recruiting)

#### R9. Joule use cases in Recruiting [GA, Joule Base]
- The transactional use case "Give interview feedback" arrived in April 2025. — [SAP What's New: New Use Cases Available in Joule – April 2025](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/e9989dc2e5b046ec929e2ad5e8305d24/b6a4f8ccc571496f97c76e025ed136f7.html)
- "All released SFSF Joule use cases are Joule Base", meaning no AI units are needed unless the customer exceeds its message allocation. — [KBA 3390798: Joule availability in SAP SuccessFactors](https://userapps.support.sap.com/sap/support/knowledge/en/3390798)

#### R10. AI an SF Recruiting customer can get only through SmartRecruiters Winston (separate licenses)
- **Winston Chat on an SF Recruiting career site [GA, 23 Feb 2026, SMR-725]:**
  - It is a conversational overlay embedded with Career Site Builder, fed by syncing requisitions from SF Recruiting.
  - It requires "a separate license for SmartRecruiters Winston for SAP SuccessFactors", SAP Cloud Identity Services and OAuth 2.0.
  
  — [SAP What's New: Integration with SmartRecruiters Winston](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/86eacce9a2ad4aa09a47618133e7b233.html)
- **Interview self-scheduling via Winston [GA, 15 May 2026, SMR-735]:** "Only candidates who've applied with Winston can use interview scheduling with Winston." It requires the Winston license and calendar integration in SmartRecruiters. — [SAP What's New: SmartRecruiters Winston Integration with Interview Scheduling](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/7f31bbcd0e974da0a1aa6df835cbae3d.html)
- **Consultant note:** Joule access "does not automatically make every Winston function available". The Winston Chat option in Career Site Builder "requires separate licensing". — [LeverX](https://leverx.com/blog/ai-recruiting-in-sap-successfactors)

### Inferences
- From the Premium list and the feature pages, SF Recruiting has no native:
  - ranking or shortlisting (Skills Compatibility is a per-applicant view, not a stack rank)
  - AI sourcing or rediscovery
  - candidate chatbot
  - AI scheduling
  - candidate profile or resume summarization (only interview feedback is summarized)
  - bulk job-posting translation (translation is a per-field action in the writing assistant)
  
  These are the natural BTP extension candidates *if* a customer stays on SF Recruiting. SAP is steering recruiting AI into SmartRecruiters (see Q2), so custom AI built on SF Recruiting probably has a 3–5-year useful life.
- Interview question generation works only through the Teams app. Customers on Slack, Google Workspace or Zoom, or those who do not use the Teams app, cannot use it. A BTP-built generator embedded in Interview Central would close this gap.
- AI skills features are "fully supported" in only 6 languages (see Q10). Multinationals recruiting in, for example, Korean, Arabic, Thai, Vietnamese or Hindi get weak or no skill matching, which is a clear BTP opportunity: a custom extraction model on the generative AI hub.
- No document I read lets customers change prompts, pick models or tune matching weights for any Recruiting AI feature. Configuration stops at on/off toggles, permissions, reference-field selection (job descriptions only) and requisition-eligibility rules (skills matching only).

### Gaps
- I could not confirm the exact first release of the skills features (R3–R6) or of interview feedback insights. The What's New topics I could reach covered mostly 2H 2025 onward.
- The AI unit consumption per Recruiting feature (from the SAP AI Services List) was not accessible.
- No source names the LLM behind any Recruiting feature.
- I found no AI in Recruiting Marketing beyond R6 and Winston Chat, such as CRM campaign or talent-community AI. This may mean none exists, but I could not confirm.
- The platform Premium table has no explicit Recruiting row for AI-assisted writing, while the Recruiting page documents it. Whether it consumes AI units separately is unconfirmed.

---

## 2. SmartRecruiters: acquisition status, the AI it brings, and SAP's plan for combining it with SuccessFactors Recruiting

### Takeaway
SAP announced the acquisition on 1 Aug 2025 and closed it on 11 Sep 2025. By November 2026 SmartRecruiters is sold under its own license as "SmartRecruiters for SAP SuccessFactors", generally available since 23 Feb 2026 and integrated with Employee Central, Onboarding, Position Org Chart, Career Site Builder and SAP identity. SAP documents a "coexistence" model "to transition to SmartRecruiters": both applicant tracking systems (ATSs) can run in one tenant, with phased roll-out by region, a dual-ATS career site and a Migration Hub.

The Winston AI family is SmartRecruiters' recruiting AI and has effectively become SAP's:
- Winston Match, Screen, Chat and Companion; Winston Interview; and an announced Interview Summary Agent.
- Through Joule it surfaces as the "Recruiting Assistant (SmartRecruiters Winston)", GA in a phased approach from 27 Oct 2026.

SAP has not published, in what I could access, a firm end-of-maintenance date for SF Recruiting. Reporting conflicts on whether migration will be forced: CIO (Oct 2025) says "required to move" within 3–5 years, while 2026 partner sources say there is no forced migration.

### Cited Findings

#### Deal status
- Announced 1 Aug 2025. — [MergerLinks transaction record](https://app.mergerlinks.com/transactions/2025-08-01-smartrecruiters); CIO: "announced in August 2025". — [CIO, 6 Oct 2025](https://www.cio.com/article/4068172/sap-sets-timeline-to-replace-successfactors-recruiting-module-with-smartrecruiters.html)
- SAP announced completion on 11 Sep 2025. SmartRecruiters "will now be integrated with the SAP SuccessFactors Human Capital Management (HCM) suite", and its customers can keep using it "with SAP or with other HCM solutions". SAP cites more than 4,000 customer organizations. — [SAP News: SAP completes SmartRecruiters acquisition](https://news.sap.com/2025/09/sap-completes-smartrecruiters-acquisition/)
- **Leadership integration:** the 2H 2026 release article is bylined by Rebecca Carr, "president of HCM Products, SAP SuccessFactors, and CEO of SmartRecruiters". — [SAP News: 2H 2026 Release, 12 Oct 2026](https://news.sap.com/2026/10/sap-successfactors-2h-2026-release/)

#### The AI SmartRecruiters brings (Winston family; vendor descriptions)
- **Winston (Oct 2024):** SmartRecruiters unveiled Winston as its AI recruiting companion. — [SmartRecruiters news: Winston unveiled](https://www.smartrecruiters.com/news/smartrecruiters-unveils-winston-the-ai-that-keeps-hiring-human) *(search summary)*
- **June 2025 platform launch:** SmartRecruiters launched its full AI platform on 10 Jun 2025. Winston is "an agentic AI companion built on large language models"; no model vendor is named. The products:

  | Product | What it does | Availability (10 Jun 2025) | Vendor-claimed metrics |
  |---|---|---|---|
  | Winston Chat | Conversational apply, Q&A and scheduling for candidates, replacing forms and portals | "Already live" | 2× candidate conversion; +35% mobile application completion |
  | Winston Match | Multi-model scoring of relevance, fit and "inferred potential", shown as a four-star scale with explanations | Available for purchase | With Screen: 75% less manual screening |
  | Winston Screen | Sends job-specific questions and ranks candidates by their answers | Available for purchase | Shared 75% figure |
  | Winston Companion | Hiring-manager assistant in Slack, Teams, SMS, WhatsApp, desktop and mobile; prompts feedback, suggests next steps, summarizes candidates, handles scheduling | Available for purchase | None stated |
  | SmartOS | Workflow builder and embedded analytics; enables an "AI Control Center" for "transparency, auditability, and governance" | "Live today" | None stated |

  Pricing is "outcome-aligned". — [SmartRecruiters news, 10 Jun 2025](https://smartrecruiters.com/news/smartrecruiters-unveils-ai-powered-platform-that-ends-the-ats-era/)
- **Winston Chat as an add-on (Apr 2025):** SmartRecruiters' April 2025 release note described Winston Chat as a candidate-facing paid add-on, initially "available to a limited selection of customers". — [SmartRecruiters community: April product release](https://customers.smartrecruiters.com/discussion/2391/april-product-release) *(search summary)*
- **Winston Interview:** described as an on-demand agentic interviewer for first-round screening, producing reviewable, scored answers. — [HRTechCube](https://hrtechcube.com/?p=91216) *(search summary; article date not shown)* SmartRecruiters demoed Winston Screen, including AI-assisted interviews, at HR Tech 2025. — [GlobeNewswire via AAP](https://www.aap.com.au/aapreleases/globenewswire1001128271/)

#### SAP product deliverables combining SmartRecruiters with SuccessFactors (from SAP What's New)
- **SmartRecruiters for SAP SuccessFactors [GA, 23 Feb 2026, SMR-724; included in 1H 2026 communications]:** It provides:
  - provisioning with SSO and user sync through SAP Cloud Identity Services
  - access from the main navigation and the Position Org Chart
  - foundational data sync, with EC as the system of record for picklists and foundation objects
  - position-led hiring
  
  It requires "A separate license for SmartRecruiters for SAP SuccessFactors". — [SAP What's New: Integration with SmartRecruiters](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/2b6c582929db4ea0b1f7c62388170f18.html)
- **Winston for SAP SuccessFactors (Winston Chat for SF Recruiting customers) [GA, 23 Feb 2026]:** separate license. — [SAP What's New: Integration with SmartRecruiters Winston](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/86eacce9a2ad4aa09a47618133e7b233.html)
- **Coexistence permission [GA, 15 May 2026]:** "Hide Recruiting in Main Navigation Menu" "supports customers using a 'coexistence' model to transition to SmartRecruiters, such as a phased rollout by region". It hides only the menu link; action search and deep links still work. — [SAP What's New: Hide Recruiting Link](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/3432103bc16a4ef387a391375af07742.html)
- **June 2026:**
  - a centralized integration menu
  - externally managed application fields built from SF picklists and objects
  - automatic prefill of job and hiring-manager data when creating SmartRecruiters jobs from SF positions
  - pre-population of candidate and job data into EC and Onboarding at hire
  
  — [SAP What's New: Enhancements to SmartRecruiters Integration (June 2026)](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/d564c326f1b842a6a897ae3d949fa62a.html)
- **August 2026:** internal applicant identification, internal hires in EC, crossboarding through Onboarding, and a configurable event reason. — [SAP What's New: Enhancements to SmartRecruiters Integration (August 2026)](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/6f29fe20fc184f959b484b60a298261f.html)
- **Career Site Builder for SmartRecruiters [GA, valid 28 Aug 2026]:** one career site can serve both ATSs, to "maintain your existing career site during a phased transition from Recruiting ATS to SmartRecruiters ATS". — [SAP What's New: Career Site Builder for SmartRecruiters](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/ab47eebfccf34c798fe0c2efb550d81d.html)
- **October 2026:**
  - Winston Companion gains "context-aware conversations and proactive priority cards" for stalled hiring actions.
  - Winston Chat adds Chinese (Simplified), Czech, French Canadian and Slovenian, with in-conversation language switching.
  - "Existing Jobs Migrated to the Latest Winston Match Scoring Algorithm": existing jobs and applicants are rescored.
  - Winston Companion responds in 14 more profile languages.
  - Recruiters can add custom interview slots.
  - Real-time status of transfers to Onboarding and EC.
  - SF Check Tool shows user-sync failure logs.
  - Automated anonymization.
  - SAP now publishes "all SmartRecruiters enhancements" in its What's New Viewer, on SmartRecruiters' monthly cadence.
  
  — [SAP What's New: Enhancements to SmartRecruiters (October 2026)](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/75daba65b6164a64ba0e06a2ad35e770.html)
- **November 2026:**
  - SmartRecruiters access is controlled by the SF role-based permission "Access to SmartRecruiters".
  - System roles and access groups can be bulk-assigned through SAP Integration Center.
  - Migration Hub gains CSV exports, technical field metadata and a migration checklist.
  - SAP removed "the Report Builder feature" from the list on 27 Nov 2026 because "The feature is not applicable to SAP license customers."
  
  — [SAP What's New: Enhancements to SmartRecruiters (November 2026)](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/70500ec957084023aed387fed637ee1c.html)
- **Joule: "Recruiting Assistant (SmartRecruiters Winston)" [GA-phased, 27 Oct 2026]:** It covers "Recruitment Companion and Recruitment Q&A with Winston Companion", "Talent Matching with Winston Match" and "Candidate Conversational Assistant with Winston Chat (Agentic Layer)". SAP notes that "SmartRecruiters customers with a license had access to SmartRecruiters Winston and continue to have access as before". — [SAP What's New: Joule Assistants and Agents in Phased Rollout – 27 Oct 2026](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/e9989dc2e5b046ec929e2ad5e8305d24/5486d5cca092499881643b2f87ecc5e6.html)
- **2H 2026 announcements (12 Oct 2026) [Announced; per-feature status not given]:**
  - Winston Screen: "configurable, repeatable screening" to a shortlist.
  - Winston Match: results "fully reportable in Report Builder".
  - Winston Companion: monitors pipelines and "books interviews through agentic scheduling".
  - Winston Interview: "conversational, AI-led candidate screening".
  - Interview Summary Agent: captures interviews and posts a structured summary to the candidate profile.
  
  — [SAP News: 2H 2026 Release](https://news.sap.com/2026/10/sap-successfactors-2h-2026-release/)
- **Partner and consultant readings of the 2H 2026 items:**
  - Veritas Prime: several 2H 2026 assistants and agents are "restricted availability or are planned for later in 2026". — [Veritas Prime: 2H 2026 What's New](https://veritasprime.com/sap-successfactors-2h-2026-release-whats-new/)
  - LeverX: Winston Interview and the Interview Summary Agent are "part of SAP's H2 2026 innovation roadmap" and availability "may vary". — [LeverX](https://leverx.com/blog/ai-recruiting-in-sap-successfactors)

#### SAP's stated plan: positioning, timeline, licensing (sources conflict)
- **CIO, 6 Oct 2025:** SmartRecruiters "will entirely replace" SF Recruiting, and customers "will have 3 to 5 years to migrate". Existing users "will be required to move". SuccessFactors president Daniel Beck aimed to signal a migration contract by "the end of Q1" and said "I'm hoping we can pull this forward". SAP is building migration tooling. Winston will be brought "into the family" with Joule. About one-third of SmartRecruiters customers already use SuccessFactors. — [CIO](https://www.cio.com/article/4068172/sap-sets-timeline-to-replace-successfactors-recruiting-module-with-smartrecruiters.html)
- **SAP Connect, 7 Oct 2025:** SAP combines SuccessFactors, SAP Business AI and SmartRecruiters into "an intelligent, end-to-end global hiring solution". — [SAP News, 7 Oct 2025](https://news.sap.com/2025/10/sap-connect-new-sap-successfactors-innovations/)
- **SAP Sapphire, 14 May 2026:** a Joule "Recruiting Assistant" supports hiring "from candidate matching through interview coordination". Joule Assistants "connect talent acquisition processes between" SmartRecruiters for SAP SuccessFactors and the HCM suite. — [SAP News, 14 May 2026](https://news.sap.com/2026/05/sap-successfactors-innovations-new-era-autonomous-hcm/)
- **Partner view of positioning (2H 2026):** hr-campus says SAP positions SmartRecruiters as the strategic solution for new customers, while existing SF Recruiting customers can keep their current solution. — [hr-campus: 2H 2026 highlights](https://www.hr-campus.ch/en/products-news/sap-successfactors-release-h2-2026-key-highlights-you-should-know-about/) A search summary of 2H 2026 coverage says existing customers "are not required to migrate". — [Veritas Prime](https://veritasprime.com/sap-successfactors-2h-2026-release-whats-new/) *(search summary)*
- **Licensing conflicts:**
  - SAP's own documentation requires a separate SmartRecruiters license. — [SAP What's New: Integration with SmartRecruiters](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/2b6c582929db4ea0b1f7c62388170f18.html)
  - Talenteam says SF Recruiting licenses do not transfer, convert or include SmartRecruiters. — [Talenteam](https://talenteam.com/blog/from-sap-successfactors-recruiting-to-smartrecruiters-all-you-need-to-know/) *(search summary)*
  - An SAP Community practitioner guide says the existing SF Recruiting license is kept for up to 24 months after buying SmartRecruiters, with a month 18–24 "drain-down". — [SAP Community: From SF Recruiting to SmartRecruiters – Practitioner's Transition Guide](https://community.sap.com/t5/human-capital-management-blog-posts-by-sap/from-sap-successfactors-recruiting-to-smartrecruiters-a-practitioner-s/ba-p/14501626) *(search summary; page returned 403)*
  - A pricing blog claims per-hire-block pricing for Winston. — [Pin.com](https://www.pin.com/blog/sap-successfactors-pricing/) *(unverified secondary)*
  - Glozo says a revised licensing structure has been "flagged" but SAP has not confirmed it. — [Glozo](https://www.glozo.com/blog/smartrecruiters-pricing-guide-2025) *(search summary)*
- **Consultant-reported functional gaps in the transition:**
  - SF Recruiting configuration does not carry over.
  - SF's field-level role-based permission (RBP) security model does not exist in SmartRecruiters.
  - SmartRecruiters data does not yet flow into SF Story reports.
  - EC is a hard dependency.
  
  — [SAP Community practitioner guide](https://community.sap.com/t5/human-capital-management-blog-posts-by-sap/from-sap-successfactors-recruiting-to-smartrecruiters-a-practitioner-s/ba-p/14501626) *(search summary)* SF requisitions, candidate profiles, templates and route maps do not map directly; customers should move only active requisitions and in-flight candidates and archive history. — [SAP Community Q&A](https://community.sap.com/t5/human-capital-management-q-a/smartrecruiter-transition-from-sap-successfactors-rcm-to-smartrecruiter/qaq-p/14418941) *(search summary)* The move is "a full implementation rather than a technical migration". — [Arago Consulting](https://www.aragoconsulting.com/en/news/insights/smartrecruiters-sap-migration-successfactors) *(search summary)*
- **TTS (28 May 2026):** both systems "can be active in parallel within a SuccessFactors instance". Customers should not switch hastily, should check whether candidates need to give fresh consent, and should archive old data. — [TTS Insights](https://insights.tt-s.com/en/smartrecruiters-in-sap-successfactors-implement-or-wait)
- **Analyst (Josh Bersin, 8 Oct 2025):** SmartRecruiters makes SuccessFactors "a leader in hiring with AI agents", while Paradox is stronger in high-volume hiring. Bersin's firm sells Galileo, which is integrated into Joule, so his view carries a potential conflict of interest. — [Josh Bersin](https://joshbersin.com/2025/10/sap-jumps-ahead-in-ai-agents-with-joule-hcm-features-and-more/)

### Inferences
- SAP's own documentation describes the coexistence features as tools "to transition to SmartRecruiters", and all new recruiting AI in 2H 2026 is Winston-based. SmartRecruiters is therefore the strategic ATS, whatever the contractual migration terms turn out to be.
- The Report Builder note (not applicable to SAP-paper customers) and the reporting gap noted by practitioners point to a likely BTP or Business Data Cloud (BDC) opportunity: a reporting bridge that brings SmartRecruiters and Winston scoring data into SF Story reports or People Intelligence. AI-ranking auditability, for example under the EU AI Act, would also need this.
- Licensing is layered:
  - SmartRecruiters license
  - Winston license
  - AI units for SF Premium AI
  - Joule agent actions
  
  Customers comparing build and buy should model all four.
- Winston's governance ("AI Control Center") and the SF Joule governance (RBP, AI Services Administration) are separate stacks today. Unified AI governance across both is a gap.

### Gaps
- No SAP primary source was found that states an end-of-maintenance or end-of-sale date for SF Recruiting, or the terms of the migration contract Beck promised for Q1 2026.
- No source states the LLM providers behind Winston, the data-center or data-residency options for SmartRecruiters and Winston, or whether Winston is available in China or for regulated public sector customers.
- No source confirms whether Winston Interview and the Interview Summary Agent are GA for customers buying through SAP. One search summary claimed the Interview Summary Agent integrates with Zoom, Google Meet, Teams and Gong; I could not verify this in any fetched page.
- SmartRecruiters' older "SmartAssistant" AI brand did not appear in any 2025–2026 source. Winston appears to have superseded it, but this is unverified.
- No independent customer feedback on Winston quality or bias was found.

---

## 3. Onboarding: which AI features exist

### Takeaway
SF Onboarding has three AI capabilities:
- **Premium AI-assisted writing** for messages, nudges, goals and checklists, documented since 2H 2024.
- **Premium National ID extraction** using SAP Document AI, GA in 2H 2025.
- **The Onboarding Assistant** in Joule, with an Onboarding Task Management Agent and a Task Creation Agent. It moved from Early Adopter Care (17 Sep 2026) to GA in a phased approach on 27 Nov 2026.

No AI is documented for form or document generation, extraction of other documents (work permits, tax or bank forms), compliance validation, or new-hire Q&A. The "custom form conversion" mentioned in SAP's 2H 2026 press release does not appear in the product documentation I read.

### Cited Findings
- **O1. AI-assisted writing in Onboarding [GA, Premium]:** Available for:
  - welcome, farewell and buddy messages
  - the Nudge Assignee quick action and the Nudge button on new-hire tasks
  - goals in the new-hire goal plan
  - recommended links and recommended-people comments
  - checklist items
  - day-1 preparation and location notes
  
  — [SAP Help: Premium AI Features in SAP SuccessFactors Onboarding](https://help.sap.com/docs/successfactors-onboarding/implementing-onboarding/premium-ai-features-in-sap-successfactors-onboarding) Translation and bias-checking ("analyze text") are also available in Onboarding. — [SAP Help: Premium AI Features](https://help.sap.com/docs/successfactors-platform/using-admin-center/premium-ai-features-in-sap-successfactors) SAP added the Onboarding AI-assisted features to its documentation on 15 Nov 2024 (2H 2024). — [SAP Help: Admin Center Change History](https://help.sap.com/docs/SAP_SUCCESSFACTORS_PLATFORM/6c9f794920b947648737d914a669f195/9fe9a212d0d54b6d9caa19108de02f99.html)
- **O2. AI-assisted National ID information extraction [GA, 2H 2025, valid 14 Nov 2025, Premium, consumes AI units]:**
  - Technology: SAP Document AI, embedded edition.
  - Fields extracted: Country/Region, National ID card type, ID number, Valid from, Valid to.
  - Trigger: the new hire uploads the ID in the Personal Data Collection step, or the hiring manager uploads it during New Hire Data Review.
  - Human in the loop: "The system prompts the new hire to validate their information"; on extraction errors the data can be entered manually.
  
  — [SAP What's New: Automate National ID Information Extraction in Onboarding](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/238d5318df0d4e368f4cc240f48512cf.html) A later update simplified enablement. — [SAP What's New: Simplified Enablement of Automatic National ID Information Extraction](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/bf3a2b0de9b3423d8620546b5aabf631.html)
- **O3. Onboarding Assistant [RA/EAC 17 Sep 2026; then GA-phased 27 Nov 2026]:**
  - For hiring managers, administrators and HR participants: prioritize open tasks by risk, dependencies, compliance and deadlines; create, assign and track tasks; see at-risk new hires; send follow-up notifications.
  - Requires the assistant to be enabled in SAP for Me ("Set Up Joule Assistants for SAP Autonomous Suite"), agent permissions, and an active Onboarding.
  
  — [SAP Help (Autonomous HCM): Onboarding Assistant](https://help.sap.com/docs/AUTONOMOUS_HCM/94c6cb79a8e14527ad20c5ee4ccd62df/ebe85dad93b348fb9ac62b352877d78f.html); [SAP What's New: Restricted Availability – 17 Sep 2026](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/e9989dc2e5b046ec929e2ad5e8305d24/d063455001fa4de7b70beb78106b08cf.html); [SAP What's New: HCM Assistants and Agents in Phased Rollout – 27 Nov 2026](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/e9989dc2e5b046ec929e2ad5e8305d24/d8467cc0cd0d4ce886854330bbde154e.html)
  - **Onboarding Task Management Agent:** ranks open tasks across active new hires "using a composite risk score that factors in task dependencies, SLA proximity, compliance requirements, and task category". It scans tasks for new hires "within a ±15 day window" and offers today's priorities, an at-risk summary, tasks due this week and nudges. — [SAP Help: Onboarding Task Management Agent](https://help.sap.com/docs/AUTONOMOUS_HCM/94c6cb79a8e14527ad20c5ee4ccd62df/9bbcc285b27f4a82a23cdd42ad23c019.html)
  - **Task Creation Agent:** creates, assigns and tracks ad hoc onboarding tasks from natural language. It "checks for duplicate tasks before creating new ones" and asks only for missing information. — [SAP Help: Task Creation Agent](https://help.sap.com/docs/AUTONOMOUS_HCM/94c6cb79a8e14527ad20c5ee4ccd62df/5b16d08efda44e6b84a509cfad325a0d.html)
  - **Licensing:** "Agents are Premium AI capabilities. They are charged based on agent actions." — [SAP Help: Joule Agents Overview](https://help.sap.com/docs/AUTONOMOUS_HCM/94c6cb79a8e14527ad20c5ee4ccd62df/674bef89433049c39fb01f851cfaa030.html)
- **O4. Joule Base use case:** "Complete onboarding tasks" for HR managers, available in the SuccessFactors mobile app in May 2025. — [SAP What's New: Joule Available in SAP SuccessFactors Mobile – May 2025](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/e9989dc2e5b046ec929e2ad5e8305d24/de22c78b4cfd41a2ab16236b7c41365d.html)
- **O5. Announcements:**
  - 2H 2026 press release: the Onboarding Assistant offers "personalized onboarding, task prioritization, task creation, and custom form conversion". — [SAP News: 2H 2026 Release](https://news.sap.com/2026/10/sap-successfactors-2h-2026-release/)
  - Sapphire 2026: it "takes over once a candidate accepts an offer". — [SAP News, 14 May 2026](https://news.sap.com/2026/05/sap-successfactors-innovations-new-era-autonomous-hcm/)
- **O6. Related non-generative items:**
  - People Intelligence added an Onboarding insight on 13 Jan 2026. — [SAP What's New: New Insights and Data Products Available for People Intelligence](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/19970ba22a0d48d8b95699a7d08c93e4.html)
  - SmartRecruiters pre-populates data into Onboarding (June 2026) and supports crossboarding of internal hires (August 2026). — [SAP What's New: June 2026](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/d564c326f1b842a6a897ae3d949fa62a.html); [SAP What's New: August 2026](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/6f29fe20fc184f959b484b60a298261f.html)

### Inferences
- BTP opportunities that SAP's Onboarding AI does not cover:
  - extraction from documents other than national IDs (work permits, visas, bank and tax forms, certificates)
  - new-hire Q&A over onboarding content (partly possible by grounding the HR Service Assistant on onboarding documents)
  - AI-generated personalized onboarding plans
  - conversion of legacy PDF forms into digital forms, unless "custom form conversion" ships
- The Task Management agent is a prioritization and nudging layer. It does not auto-complete tasks or validate submitted data.

### Gaps
- Status, scope and date of "custom form conversion" are unknown.
- Country and ID-type coverage of the National ID extraction is not documented in what I read.
- AI unit consumption for Onboarding features is unknown.
- Languages supported by Onboarding AI-assisted writing beyond the general writing-tool rules (see Q10) are unknown.

---

## 4. Employee Central core HR: which AI features exist for data entry, position and job management, workflows, document generation and data validation

### Takeaway
Embedded generative AI in Employee Central is modest and entirely Premium. It covers:
- manager **compensation insights**
- **AI-assisted writing** for workflow comments, Manage Data and Configurable UI text fields, with translation and a bias check
- **AI-generated People Profile self-descriptions** (2H 2026)
- **Bulk Translate and Extended AI Locales**
- **natural-language HR transactions in the Microsoft Teams app**
- **AI root-cause analysis for failed Integration Center jobs** (2H 2026)

Classic Joule transactional use cases, such as quick actions, working-time and address changes, are Joule Base.

The agentic core HR is all in Early Adopter Care as of Nov 2026:
- the "HR Operations Assistant", with the Employee Data Integration, Job Change Request (Workforce Change Request), Position Optimization, Compensation Guidance, Job Architecture Maintenance and Skills Governance agents

Only the HR Workflow Accelerator Agent and the admin-side HR System Assistant reached GA (phased, 27 Oct 2026). I found no AI for HR document generation and no general AI data validation or anomaly detection in EC.

### Cited Findings
- **E1. AI-assisted compensation insights (managers) [GA, Premium]:**
  - What: generates insights into an employee's compensation and talking points for compensation discussions.
  - Grounding data: compensation (salary, pay range, compa-ratio, notes), job information and performance ratings.
  - Privacy: "The system does not use any identifiable employee data when generating the insights."
  
  — [SAP Help: Premium AI Features](https://help.sap.com/docs/successfactors-platform/using-admin-center/premium-ai-features-in-sap-successfactors)
  - 2H 2025: performance-form data added to the inputs. — [SAP What's New: Enhanced AI-Assisted Person Insights for Compensation Data](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/bd9f63ba08b847808ea76d3565131f00.html)
  - 1H 2026 (valid 15 May 2026): renamed from "Assisted Person Insights" to "Compensation Insights" and moved to a new Employee Central category in AI Services Administration. — [SAP What's New: Enhanced Compensation Insights](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/4b801ee17d5e45f0b2a800712a76c02a.html)
  - 2H 2026 (13 Nov 2026): available in mobile apps. — [SAP What's New: AI-Generated Compensation Insights Available in Mobile Apps](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/5fc55ee585e5475b81b60276267f5518.html)
  - Output language follows the user's locale. — [KBA 3396784](https://userapps.support.sap.com/sap/support/knowledge/en/3396784)
- **E2. AI-assisted writing in EC workflows [GA, Premium]:** Improves comments when initiating or processing a workflow request. It is "not available for Foundation Object (FO) and MDF workflows." — [SAP Help: Premium AI Features](https://help.sap.com/docs/successfactors-platform/using-admin-center/premium-ai-features-in-sap-successfactors)
- **E3. AI-assisted writing in Manage Data and Manage Configurable UI [GA, Premium]:** Applies only to text fields "with a minimum 256 characters". EC also has translation and "analyze text" (bias) rows. — [SAP Help: Premium AI Features](https://help.sap.com/docs/successfactors-platform/using-admin-center/premium-ai-features-in-sap-successfactors)
- **E4. AI-generated self-descriptions on People Profile [GA, 2H 2026, 13 Nov 2026, requires AI units]:** Generated from the employee's input plus education, certifications and work experience. — [SAP What's New: AI-Generated Self-Descriptions for People Profile](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/f441712de0b3443e883b229a315107d7.html) The mobile version came in 1H 2026. — [SAP What's New: AI-Generated Self-Descriptions for Mobile Profiles](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/03dfde238fda4e1e85216ce675d4bbab.html)
- **E5. Bulk Translate [GA, Premium, requires AI units]:** AI translation of admin-maintained content into several target languages at once. — [SAP Help: Premium AI Features](https://help.sap.com/docs/successfactors-platform/using-admin-center/premium-ai-features-in-sap-successfactors) Scope over time:
  - async mode and more areas (2H 2025) — [SAP What's New: Bulk Translate Enhanced and Available in More Areas](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/90a2f105adb44b43bd40945e9ebc655d.html)
  - job profile short and long descriptions (1H 2026) — [SAP What's New: Bulk Translate Available in Job Profile Page](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/ad358085f01b42e389839f03ad9462a5.html)
  - rich-text content and a "Manage Translations" tab (1H 2026) — [SAP What's New: Enhancements to Bulk Translate](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/bdb0da03231f4a87b70876cc8770d068.html)
  - Latest People Profile admin tool (1H 2026) — [SAP What's New: Bulk Translate Available in Latest People Profile Admin Tool](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/d098b9636fe4480087af6fb2fffd4ac9.html)
  - Manage Documents category names (2H 2026) — [SAP What's New: Localized Name Field and Bulk Translation in Manage Documents](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/55a5332857e54a728ddde272d290a338.html)
- **E6. Extended AI Locales [GA, Premium]:** AI translates default English UI labels into locales SAP does not preload. Admins review and edit translations before approving the locale. — [SAP Help: Premium AI Features](https://help.sap.com/docs/successfactors-platform/using-admin-center/premium-ai-features-in-sap-successfactors) New locales:
  - 1H 2026: Bengali, Khmer, Lao, Maori and others — [SAP What's New: Updates to Extended AI Locales](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/d9a180847a0b4c4d93b0423dcad06a25.html)
  - 2H 2026: Georgian, Armenian, Kannada, Gujarati, Marathi, Tamil and others — [SAP What's New: New Extended AI Locales Added](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/8235436f64a045b483ccd2b03f240f19.html)
  - available in mobile apps from 16 Feb 2026 — [SAP What's New: Extended AI Locales Now Supported in Mobile Apps](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/92340d2c8df14f7a901e75af7ca50fd2.html)
- **E7. AI-assisted Microsoft Teams app chat [GA, Premium]:** Users "initiate HR transactions or view personal data using natural language through a built-in AI engine" in the SF Teams app. — [SAP Help: Premium AI Features](https://help.sap.com/docs/successfactors-platform/using-admin-center/premium-ai-features-in-sap-successfactors)
- **E8. AI-assisted insights for integrations in the Execution Manager [GA, 2H 2026, 13 Nov 2026, requires AI units]:** When an Integration Center run fails, an on-demand AI analysis reads the job's event logs, identifies the root cause and recommends fixes. — [SAP What's New: AI-Assisted Insights for Integrations in the Execution Manager](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/9b2746f6ade54328b7c2fa6ad658cd18.html)
- **E9. Joule Base EC use cases [GA]:**
  - Joule has run in SF since the 2H 2023 release and went live in selected data centers on 17 Nov 2023. "All released SFSF Joule use cases are Joule Base." — [KBA 3390798](https://userapps.support.sap.com/sap/support/knowledge/en/3390798)
  - Examples: "Change Working Time for Position" (managers, March 2025) — [SAP What's New: New Use Cases – March 2025](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/e9989dc2e5b046ec929e2ad5e8305d24/795f443332b0499f8e6ba7c88c453803.html); "View auto-delegation" (April 2025) — [SAP What's New: April 2025](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/e9989dc2e5b046ec929e2ad5e8305d24/b6a4f8ccc571496f97c76e025ed136f7.html)
  - EC Quick Actions run inside Joule, for example updating an emergency contact, a home address or working hours. — [SAP Help: HR Service Orchestration Agent](https://help.sap.com/docs/successfactors-platform/setting-up-and-using-joule-in-sap-successfactors/hr-service-agent)
- **E10. HR Operations Assistant [RA/EAC]:** Described as "a group of autonomous, AI-powered agents" for keeping HR data compliant and consistent "from hire to retire", AI-guided promotions and transfers, compensation recommendations and reuse of vacant positions. The page carries the EAC notice. — [SAP Help: HR Operations Assistant](https://help.sap.com/docs/AUTONOMOUS_HCM/94c6cb79a8e14527ad20c5ee4ccd62df/4f712d1c19394093a6ef5ce13d083474.html) It went into Restricted Availability in two batches:
  - August 2026: Employee Data Integration, Position Optimization, Job Change Request and Compensation Guidance agents — [SAP What's New: Restricted Availability – August 2026](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/e9989dc2e5b046ec929e2ad5e8305d24/436aa5f220414cc89dcf805b6ceb10a1.html)
  - 25 Sep 2026: Job Architecture Maintenance and Skills Governance agents — [SAP What's New: Restricted Availability – 25 Sep 2026](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/e9989dc2e5b046ec929e2ad5e8305d24/4a45546d175843449e9f6f83ea641a7e.html)
  - **Workforce Change Request Agent** (documented as covering the Job Change Request scenario):
    - Invocation: users must add "@HR Operations Assistant" to the prompt, e.g. "Promote <user> to <job title> effective <date>".
    - It "automatically determines which data fields must be changed (based on policy documents grounded to the agent and historical data analysis)" and "proposes values leveraging predictions". For a transfer it proposes manager, department, cost center and whether to move the position.
    - It updates Job Information, Compensation Information and recurring pay components, and can call the Compensation Guidance Agent for merit, promotion and off-cycle increases.
    - Supported: business rules (onSave, onChange, onView, and onLoad for Position only), workflows, custom fields, cascading picklists.
    - Limitations: it updates the position only if the prompt explicitly asks, and "Using Configurable UIs for the Position object is not supported".
    - Human in the loop: "managers and HR retain decision-making authority and final approval".
    - Technology and privacy: "The agent only uses LLMs provided by SAP AI Core, and customer data is processed within the SAP infrastructure". The data "is not used for profiling, automated decision-making".
    
    — [SAP Help: Workforce Change Request Agent](https://help.sap.com/docs/AUTONOMOUS_HCM/94c6cb79a8e14527ad20c5ee4ccd62df/acc585f4f2904768a1abf6167be82589.html)
  - **Position Optimization Agent:** "Identifies the best matching vacant position, updates individual position fields … and creates a new position by copying a same-level position while ensuring a human is still in the loop." — [SAP What's New: Restricted Availability – August 2026](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/e9989dc2e5b046ec929e2ad5e8305d24/436aa5f220414cc89dcf805b6ceb10a1.html)
  - **Job Architecture Maintenance Agent [EAC]:** Compares Growth Portfolio skills with Job Profile Builder role mappings and active requisitions to find "drift", and detects orphaned or obsolete roles. Changes are applied "with explicit confirmation". — [SAP Help: Job Architecture Maintenance Agent](https://help.sap.com/docs/AUTONOMOUS_HCM/94c6cb79a8e14527ad20c5ee4ccd62df/0ebcf14a1c134c819a24888d9eea141e.html)
  - **Employee Data Integration Agent [EAC]:** see Q5.
- **E11. HR Workflow Accelerator Agent [GA-phased, 27 Oct 2026]:**
  - Shows workflows the employee initiated that are pending, with the current approver and how long it has waited.
  - Sends reminder emails and forwards workflows.
  - Limits: "Each workflow can be forwarded once"; forwarding always goes to the first delegatee; "Reminding or forwarding isn't supported when a step approver is a group of people."
  
  — [SAP Help: HR Workflow Accelerator Agent](https://help.sap.com/docs/AUTONOMOUS_HCM/94c6cb79a8e14527ad20c5ee4ccd62df/46a96a2267694ee9a9b29d55ded4b20d.html); [SAP What's New: Phased Rollout – 27 Oct 2026](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/e9989dc2e5b046ec929e2ad5e8305d24/5486d5cca092499881643b2f87ecc5e6.html)
- **E12. HR System Assistant (administrators) [GA-phased, 27 Oct 2026]:** Includes the Role-Based Permissions Agent ("diagnose and fix user access"), the Configuration Transport Agent and the HCM Audit Agent. — [SAP What's New: Phased Rollout – 27 Oct 2026](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/e9989dc2e5b046ec929e2ad5e8305d24/5486d5cca092499881643b2f87ecc5e6.html) SAP's 2H 2026 press release says it also supports "audit readiness, compliance tracking, and time and benefits configuration". — [SAP News: 2H 2026](https://news.sap.com/2026/10/sap-successfactors-2h-2026-release/)
- **E13. Announced, without dates:**
  - Sapphire 2026: "AI-enabled organizational modeling" in EC (scenario planning and impact analysis of alternative structures) and a "Core HR Assistant". — [SAP News, 14 May 2026](https://news.sap.com/2026/05/sap-successfactors-innovations-new-era-autonomous-hcm/)
  - 2H 2026: HR Operations Assistant "resolves data issues, automates employee and job changes, detects approval bottlenecks, and recommends next steps". — [SAP News: 2H 2026](https://news.sap.com/2026/10/sap-successfactors-2h-2026-release/)
- **Agent explainability:** Joule responses include a "Source and AI Reasoning" section showing at most "30 data items for each data source". — [SAP Help: Joule Agents Overview](https://help.sap.com/docs/AUTONOMOUS_HCM/94c6cb79a8e14527ad20c5ee4ccd62df/674bef89433049c39fb01f851cfaa030.html)

### Inferences
- **Document generation:** no AI capability was found for drafting HR letters, contracts or certificates in EC's document generation. This is a clear BTP build candidate, for example generative AI hub plus EC Document Generation templates and APIs.
- **Data validation:** SAP's AI data-quality story is the Employee Data Integration Agent (replication errors only) plus EAC agents. General anomaly detection on EC data has no GA SAP offering, for example inconsistent job and comp combinations, outlier salaries or missing mandatory country fields.
- **Position and job management:** AI exists only in EAC (Position Optimization, Job Change Request). Customers who rely heavily on Configurable UIs for Position cannot use the Job Change agent as designed.
- The "Core HR Assistant" (Sapphire, May 2026) appears to correspond to the "HR Operations Assistant" in the documentation. This is an inference from the overlapping scope; SAP has not confirmed a rename.

### Gaps
- I found no first-release date for the original "Assisted Person Insights" (compensation insights).
- The release status of "AI-enabled organizational modeling" is unknown.
- No information was found on AI in EC Intelligent Services or Time-off/Global Benefits workflows beyond the agents listed.
- No GA date is published for the HR Operations Assistant.

---

## 5. Employee Central Payroll and Payroll Control Center: which AI features exist

### Takeaway
One payroll AI feature is GA: the Premium "AI-assisted Explain My Pay Statement" in Joule, which explains an employee's own pay statement. Its scope is narrow:
- only Employee Central Payroll based on SAP HCM for S/4HANA
- marked "available for selected customers"
- countries: Australia, UK and US (English); then Germany, Mexico and the Netherlands (2H 2025); then Brazil and Canada (1H 2026)

Everything agentic is still in Early Adopter Care as of Nov 2026:
- the Payroll Assistant, with the Payroll Validation Rule Agent and the Payroll Alert Resolution Agent in Payroll Control Center (PCC)
- the Payroll Explanation Agent, which is US only
- the Employee Data Integration Agent

This is later than SAP's October 2025 promise of a Payroll Agent in 1H 2026. I found no documented machine-learning anomaly detection in PCC.

### Cited Findings
- **P1. AI-assisted Explain My Pay Statement [GA, Premium]:**
  - What: "Employees can use the AI-assisted explain pay tool to ask questions to help them understand their pay statement." It uses gross and net pay, benefits (company car, stock options, health and pension plans), allowances and travel items. — [SAP Help: Premium AI Features](https://help.sap.com/docs/successfactors-platform/using-admin-center/premium-ai-features-in-sap-successfactors)
  - 2H 2025 (valid 14 Nov 2025): explains the latest statement or compares it with the previous one for Germany, Mexico and the Netherlands, with wage-type texts in German, Spanish and Dutch. "Previously, the feature was available only in English for Australia, the United Kingdom, and the United States." The feature "is available for selected customers".
  - Prerequisites: AI units; "Explain Pay" enabled in AI Services Administration; Joule; a Microsoft SharePoint connection in Manage Document Grounding; pay statement (direct) integration; and SP 27 of S4HCM 101 installed in ECP.
  
  — [SAP What's New: Enhancements to AI-Assisted Explain My Pay Statement (2H 2025)](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/096caea2cc6e4a16a36608c867c47301.html)
  - 1H 2026: added Brazil (Portuguese) and Canada (English and French). — [SAP What's New: Enhancements to AI-Assisted Explain My Pay Statement (1H 2026)](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/9c94fa42ae0a448c9565bb206e74fea0.html)
  - Explain Pay Statement has its own metadata management on the Manage Document Grounding page. — [SAP Help: Document Grounding for Joule Use Cases and Supported HCM Agents](https://help.sap.com/docs/AUTONOMOUS_HCM/94c6cb79a8e14527ad20c5ee4ccd62df/679743f7a2f040de86e8f0450c4cdee4.html)
- **P2. Payroll Explanation Agent [RA/EAC, 29 Sep 2026; part of the HR Service Assistant]:**
  - Persona: employees.
  - Capabilities: "Show my payout"; compares pay periods using pay statement, time sheet and overtime data; explains tax and social-insurance deductions "grounded in the employee's country-specific policy documentation using Document Grounding Service (DGS) with direct citations".
  - Grounding: "All explanations are grounded in company policy documents, not general (LLM) knowledge". For items not covered by the documents, it recommends contacting HR.
  - Limits: no access to another employee's pay; overtime not yet approved or recorded is excluded; it flags missing or pending time entries when EC Time Management is used.
  - "The Payroll Explanation Agent is available for the United States only."
  
  — [SAP Help: Payroll Explanation Agent](https://help.sap.com/docs/AUTONOMOUS_HCM/94c6cb79a8e14527ad20c5ee4ccd62df/b5339d4814fc4c509d8fad1ea5ed1001.html); [SAP What's New: Restricted Availability – 29 Sep 2026](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/e9989dc2e5b046ec929e2ad5e8305d24/e37cd6b94aa046fb8e17f0729a7cb0d5.html)
  - Detailed overtime explanations need integration with a Time Management Agent. — [SAP Learning: Introducing Payroll Assistants and Agents](https://learning.sap.com/courses/exploring-joule-and-ai-agents-in-sap-successfactors/introducing-payroll-assistants-and-agents_ce7346e3-0f4b-42b1-b375-1c793d17849b)
- **P3. Payroll Assistant [RA/EAC, 25 Sep 2026]:** "An AI‑powered set of agents embedded in SAP SuccessFactors Employee Central Payroll" that "continuously reasons over payroll data", with the Payroll Validation Rule Agent and the Payroll Alert Resolution Agent. — [SAP What's New: Restricted Availability – 25 Sep 2026](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/e9989dc2e5b046ec929e2ad5e8305d24/4a45546d175843449e9f6f83ea641a7e.html); [SAP Help: Payroll Assistant](https://help.sap.com/docs/AUTONOMOUS_HCM/94c6cb79a8e14527ad20c5ee4ccd62df/884a15068efd444bbbf07c5138339420.html)
  - **Payroll Validation Rule Agent:**
    - Creates and edits PCC validation rules in "Manage Payroll Activities" from natural language, e.g. "flags employees with overtime exceeding 60 hours" or "checks for missing tax withholding amounts".
    - Human in the loop: the result is a draft "ready for review"; administrators "modify or confirm the proposed rule drafts"; "Once confirmed, the rule can be activated directly in PCC."
    
    — [SAP Help: Payroll Validation Rule Agent](https://help.sap.com/docs/AUTONOMOUS_HCM/94c6cb79a8e14527ad20c5ee4ccd62df/6bdd0d57df0946ee8bf359f056582d97.html) It can also search, explain and compare rules, and Joule confirms intent before saving. — [SAP Learning](https://learning.sap.com/courses/exploring-joule-and-ai-agents-in-sap-successfactors/introducing-payroll-assistants-and-agents_ce7346e3-0f4b-42b1-b375-1c793d17849b)
  - **Payroll Alert Resolution Agent:**
    - Investigates PCC alerts by inspecting "payroll data, wage types, and employee master records" to explain the root cause and which employees are affected.
    - It "enriches [alert data] with Large Language Model (LLM) generated analysis" and processes employee name and personnel number.
    - Requires PCC permissions and the "AI Access > Payroll Alert Resolution Agent" permission.
    
    — [SAP Help: Payroll Alert Resolution Agent](https://help.sap.com/docs/AUTONOMOUS_HCM/94c6cb79a8e14527ad20c5ee4ccd62df/71f89e721949452291e64889eb6a9388.html)
    - It handles alerts after they occur, not prevention; supports cross-alert correlation. Vendor claim: "up to 50% faster error resolution". — [SAP Learning](https://learning.sap.com/courses/exploring-joule-and-ai-agents-in-sap-successfactors/introducing-payroll-assistants-and-agents_ce7346e3-0f4b-42b1-b375-1c793d17849b)
- **P4. Employee Data Integration Agent [RA/EAC, August 2026; HR Operations Assistant]:** "Automates the resolution of data inconsistencies in Employee Central by proposing resolution steps and applying corrections in a human-in-the-loop process, ensuring accuracy for payroll integration." It needs EC plus ECP or SAP S/4HANA, and Data Replication Monitor permissions. — [SAP Help: Employee Data Integration Agent](https://help.sap.com/docs/AUTONOMOUS_HCM/94c6cb79a8e14527ad20c5ee4ccd62df/4f8ac01194e24d478f406dd4835cec78.html); [SAP Help: Joule Agents Overview](https://help.sap.com/docs/AUTONOMOUS_HCM/94c6cb79a8e14527ad20c5ee4ccd62df/674bef89433049c39fb01f851cfaa030.html)
- **P5. Unconfirmed agent:** SAP Learning names a "Payroll Anomaly Detection Agent" coordinated by the Payroll Assistant. — [SAP Learning](https://learning.sap.com/courses/exploring-joule-and-ai-agents-in-sap-successfactors/introducing-payroll-assistants-and-agents_ce7346e3-0f4b-42b1-b375-1c793d17849b) It does not appear in SAP Help's full list of SF agents (Nov 2026). — [SAP Help: Joule Agents Overview](https://help.sap.com/docs/AUTONOMOUS_HCM/94c6cb79a8e14527ad20c5ee4ccd62df/674bef89433049c39fb01f851cfaa030.html) An SAP Community blog calls the admin agent a "Payroll Resolution Agent". — [SAP Community: 1H2026 Release – A journey to Autonomous Payroll](https://community.sap.com/t5/human-capital-management-blog-posts-by-sap/1h2026-release-a-journey-to-autonomous-payroll-with-sap-successfactors/ba-p/14385817) *(search summary)*
- **P6. Promise versus delivery:**
  - SAP Connect (7 Oct 2025): a "Payroll Agent" was promised for 1H 2026, combining paycheck details with time data to explain pay. — [SAP News, 7 Oct 2025](https://news.sap.com/2025/10/sap-connect-new-sap-successfactors-innovations/)
  - 2H 2026 press release: the Payroll Assistant "flags payroll anomalies and compliance issues" and answers employee pay questions. — [SAP News: 2H 2026](https://news.sap.com/2026/10/sap-successfactors-2h-2026-release/)
  - Zalaris says the Payroll Assistant is still limited to EAC. — [Zalaris: 2026 release schedule](https://zalaris.com/resources/blog/sap-successfactors-release-schedule-2026-everything-you-need-to-know) *(search summary)*
- **P7. PCC "anomaly detection":** SAP's ECP product page positions "continuous payroll with real-time processing, anomaly detection, and guided resolution". — [sap.com: Employee Central Payroll](https://www.sap.com/products/hcm/employee-central-payroll.html) *(search summary)* A secondary blog says built-in detection runs in the background, while agents explain and resolve. — [Integritty](https://integritty.com/sap-successfactors-payroll-self-service/) *(search summary)* The PCC validation rules described in SAP Best Practices are rule-based checks run as "policies", not machine learning. — [SAP Best Practices: Executing Payroll using PCC Integrated in EC](https://help.sap.com/docs/SAP_Best_Practices/ceb856ad38b544d0bf13abb147744776/67fa031f9e2a456d83c70974c39ba653.html)

### Inferences
- For customers on classic ECP, or in countries outside AU, UK, US, DE, MX, NL, BR and CA, there is no SAP pay-explanation AI. A BTP-grounded payslip explainer (ECP pay results plus policy documents in generative AI hub or Document Grounding) is a realistic gap filler.
- PCC root-cause analysis, natural-language rule authoring and replication-error resolution all exist only in EAC. A customer who needs them in production in 2026 would be building ahead of SAP, at risk of later overlap. A thin BTP layer that can be swapped out later is advisable.
- I found no ML-based anomaly detection for PCC, for example statistical outlier detection on net pay or wage types. That remains a BTP opportunity (e.g., SAP AI Core or HANA PAL on replicated pay results).

### Gaps
- No GA date is published for the payroll agents.
- AI unit consumption per explanation or agent action is unknown.
- I could not confirm whether Explain My Pay works with "classic" ECP rather than ECP based on S/4HANA HCM; the documentation names only the S/4HANA variant.
- The status of the "Payroll Anomaly Detection Agent" is unconfirmed.

---

## 6. Time Tracking and Time Management: which AI features exist

### Takeaway
Time AI consists of two layers. The first is Joule Base conversational use cases: create, edit and cancel time off, and view leave balances, steadily enhanced through 2025. The second is two Premium agents in the HR Service Assistant, the Time Off Service Agent and the Time Sheet Service Agent. These were in Early Adopter Care from 29 Sep 2026 and became GA in a phased approach on 27 Oct 2026.

SAP documents no machine-learning anomaly detection, scheduling optimization, time-fraud detection or AI rostering. The 2H 2026 shift-allocation features are not labelled AI. The "Time Assistant" announced at Sapphire 2026 is not in the November 2026 assistant list.

### Cited Findings
- **T1. Joule Base time-off use cases [GA]:**
  - "Create time off" upgraded to the new conversational experience. — [SAP What's New: All Use Cases Upgraded – January 2025](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/e9989dc2e5b046ec929e2ad5e8305d24/9236d604acbd4799aa8e560627649c4e.html)
  - Half-day absences added in August 2025. — [SAP What's New: Enhancement to Create Time Off – August 2025](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/e9989dc2e5b046ec929e2ad5e8305d24/634db87e193b497dba15176eba07b808.html)
  - Attachments in October 2025. — [SAP What's New: Enhancements to Use Cases – October 2025](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/e9989dc2e5b046ec929e2ad5e8305d24/9697339af7fe4d4298e4465ef54c1af6.html)
  - Up to 12 fields per update in December 2025. — [SAP What's New: December 2025](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/e9989dc2e5b046ec929e2ad5e8305d24/1174adbd19ee4ee4ab8403143decba53.html)
  - "View leave balance" enhanced in September 2025. — [SAP What's New: Enhancement to View Leave Balance – September 2025](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/e9989dc2e5b046ec929e2ad5e8305d24/4e77ef9d9e804072989699255b6a5cea.html)
  - **[Deprecated]** "View Time Off Instructions" use case, 23 Sep 2026. — [SAP What's New: Deprecation of View Time Off Instructions](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/e9989dc2e5b046ec929e2ad5e8305d24/3139a609197a433f9f212b660d35b197.html)
- **T2. Time Off Service Agent [RA 29 Sep 2026; then GA-phased 27 Oct 2026; Premium (agent actions)]:**
  - Capabilities:
    - employees and managers create, edit and cancel absences in conversation
    - explanations of local policies and balances, e.g. "Why is my available leave balance different from my accrued balance?"
    - proactive "healthy leave usage" prompts, such as expiring balances
    - drafts of out-of-office and Teams messages for the employee to review
  - Limits:
    - "Entering country-specific fields during time off creating or editing scenarios is not supported"
    - managers can use only the time types enabled for employee self-service
    - "A global manager can't access the local policies of their direct reports who are not in the same country/legal entity"
  - Access setup: permissions are needed in SF *and* in SAP Cloud Identity Services.
  
  — [SAP Help: Time Off Service Agent](https://help.sap.com/docs/AUTONOMOUS_HCM/94c6cb79a8e14527ad20c5ee4ccd62df/0aa6f330c0f144de83b3df7aaae3788e.html); [SAP What's New: Phased Rollout – 27 Oct 2026](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/e9989dc2e5b046ec929e2ad5e8305d24/5486d5cca092499881643b2f87ecc5e6.html)
- **T3. Time Sheet Service Agent [RA 29 Sep 2026; then GA-phased 27 Oct 2026; Premium]:**
  - Capabilities:
    - explains time recording, flex-time and overtime policies "tailored to their location"
    - suggests entries "based on work schedules, previous submissions, and common patterns", including on-call and allowance entries
    - natural-language entry
    - a summary for review before submission
  - Limits: "Copying of time sheets is currently not supported"; "Time recording against custom fields is currently not supported".
  
  — [SAP Help: Time Sheet Service Agent](https://help.sap.com/docs/AUTONOMOUS_HCM/94c6cb79a8e14527ad20c5ee4ccd62df/58f25710028d484ab3863cefaa313290.html); [SAP What's New: Restricted Availability – 29 Sep 2026](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/e9989dc2e5b046ec929e2ad5e8305d24/e37cd6b94aa046fb8e17f0729a7cb0d5.html)
- **T4. Announced "Time Assistant":** Sapphire 2026 announced a Time Assistant to "track time and attendance", working with the Payroll and Core HR Assistants. — [SAP News, 14 May 2026](https://news.sap.com/2026/05/sap-successfactors-innovations-new-era-autonomous-hcm/) The November 2026 assistant catalogue has no Time Assistant; the time agents sit in the HR Service Assistant. — [SAP Help: Joule Assistants Overview](https://help.sap.com/docs/AUTONOMOUS_HCM/94c6cb79a8e14527ad20c5ee4ccd62df/55e5bf3aab3147e3915c52a52db8d839.html)
- **T5. Non-AI 2H 2026 time items:** Partner coverage describes automatic shift allocation and workforce scheduling, and more flexible time valuation, without labelling them AI. — [hr-campus](https://www.hr-campus.ch/en/products-news/sap-successfactors-release-h2-2026-key-highlights-you-should-know-about/); [Veritas Prime](https://veritasprime.com/sap-successfactors-2h-2026-release-whats-new/)
- **T6. Analytics:** People Intelligence added a Time insight on 13 Jan 2026. — [SAP What's New: New Insights and Data Products for People Intelligence](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/19970ba22a0d48d8b95699a7d08c93e4.html)

### Inferences
- Several time capabilities are BTP or partner opportunities, because SAP documents none of them for SF Time Tracking:
  - anomaly detection on time records (unusual overtime, buddy punching, missing clock-outs)
  - predictive absence or overtime forecasting
  - AI shift optimization
- The agents are conversational front-ends. Their gaps, such as country-specific fields, custom time-sheet fields and copying, matter for heavily localized deployments.

### Gaps
- Whether "Time Assistant" will ship as a separate assistant or was folded into the HR Service Assistant is unknown.
- No documentation was found on AI in Time Management (Time Sheet valuation, Clock In Clock Out).
- AI unit consumption per time agent action is unknown.

---

## 7. HR service delivery: native case management, its AI, and how policy Q&A over HR documents works and where it stops

### Takeaway
SuccessFactors now has native HR case and ticket management: **SAP SuccessFactors Enterprise Service Management (ESM)**, GA since October 2025. It replaces the C4C-era **Employee Central Service Center**, which reached end of development on 31 Dec 2024 and will be deleted on 31 Dec 2028.

ESM is documented on SAP's CX "Enterprise Service Management" stack. Its generative AI (case summary, account synopsis, email-reply drafting, backend entity extraction) needs AI units, is enabled by support ticket, and is tested only in English, German, French and Spanish.

Employee-facing AI is Joule:
- **"Ask HR Policies"** answers from documents in SharePoint *or* Google Drive (one repository at a time), personalized with metadata mapped to user fields such as country and legal entity.
- **HR Service Assistant / HR Service Orchestration Agent** (GA in a phased approach since 27 Oct 2026) routes requests, answers policy questions and runs EC quick actions to "avoid the need for case creation where possible".

The Galileo-based HR Knowledge Assistant is in Early Adopter Care.

### Cited Findings
- **H1. Employee Central Service Center [Deprecated]:** "End of Development on Dec 31, 2024 and will be Deleted on December 31 2028". SAP describes it as "a standalone ticketing solution" and recommends ESM, "a new HR service delivery solution that enables employees and HR teams to create and manage service requests, automate workflows, and access support within the SAP SuccessFactors HCM suite". — [SAP What's New: Deprecation of Employee Central Service Center](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/b27cb996c19645bc8bee10ecf7612c1f.html)
- **H2. ESM availability:** "Generally available now" (7 Oct 2025). — [SAP News, 7 Oct 2025](https://news.sap.com/2025/10/sap-connect-new-sap-successfactors-innovations/) Josh Bersin calls it "an integrated application for call center, case management, incident management, and other service delivery functions", based on a demo. — [Josh Bersin](https://joshbersin.com/2025/10/sap-jumps-ahead-in-ai-agents-with-joule-hcm-features-and-more/)
- **H3. ESM architecture and integration:**
  - ESM registers in SAP BTP and connects to SF HCM through SAP Cloud Application Event Hub, so case events appear as SF home-page cards. — [SAP Help (SF ESM): Configuring an Event-Based Connection](https://help.sap.com/docs/SAP_SUCCESSFACTORS_ENTERPRISE_SERVICE_MANAGEMENT/5849835c9b0b4f9fa2eacab3a2cd18a9/8036aab2fa3d4d3fbc841488091686e8.html)
  - Cases can be managed from Microsoft Teams with the "Manage My Cases" quick action, which keyword chat can trigger when AI-Assisted Teams App Chat is on. This came in 1H 2026 (15 May 2026); it is "optimized for desktop and is not available in the mobile client of Microsoft Teams". — [SAP What's New: Manage HR Service Cases from Microsoft Teams](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/8a772c1d0c584cd199ef10b14a52e0a9.html)
  - Downloadable ESM content packages came in July 2026. — [SAP What's New: Downloadable Content Packages for ESM](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/5ce50ff3b97a4880801e240f8ebc0d5c.html)
  - Mobile HR support. — [SAP What's New: Get HR Support Within the iOS and Android Mobile Apps](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/627be23342614ad19a03f9466d429d80.html)
- **H4. ESM generative AI [Premium]:**
  - Features: "account synopsis, case summary, draft email response for cases, and … backend entity extraction".
  - Licensing: available "only when you have a valid license for usage of SAP AI Units", activated by raising a case on component CEC-CRM-ML. Each synopsis, draft, summary or extraction is one transaction, and "Every regeneration … also counts as a transaction".
  - Languages: "Generative AI features are tested only for English, German, French, and Spanish language texts."
  
  — [SAP Help (SAP Enterprise Service Management): Generative AI](https://help.sap.com/docs/CX_CNS_ESM/f1437ed0c63b464983503b1a1dc6af8a/bd9d187188f040d3bb9b45d1d11cf296.html)
- **H5. ESM and Joule (SAP marketing):**
  - For employees, Joule "deflects common employee queries, guides ticket creation, and answers HR policy questions".
  - For HR representatives, it "auto-classifies cases, drafts responses, suggests next-best actions, and performs real-time translation. HR professionals remain accountable for every decision."
  - Vendor claim: "Up to 70% less HR time spent on ticket handling".
  
  — [sap.com: SAP SuccessFactors Enterprise Service Management](https://www.sap.com/products/hcm/enterprise-service-management.html) *(search summary; page returned 403)* An SAP blog describes Joule creating a service request only for complex issues, "capturing the conversation's context". — [SAP Community: How Joule Enhances Employee Experience in SF ESM](https://community.sap.com/t5/human-capital-management-blog-posts-by-sap/how-joule-enhances-employee-experience-in-sap-successfactors-enterprise/ba-p/14168437) *(search summary)*
- **H6. HR Service Assistant [GA-phased, 27 Oct 2026]:** It "answers HR questions and resolves employees' and managers' HR service requests … avoiding the need for case creation where possible". It contains:
  - the HR Service Orchestration Agent
  - the HR Workflow Accelerator Agent
  - the Time Off Service Agent
  - the Time Sheet Service Agent
  - the Payroll Explanation Agent, still EAC
  
  — [SAP Help: HR Service Assistant](https://help.sap.com/docs/AUTONOMOUS_HCM/94c6cb79a8e14527ad20c5ee4ccd62df/8e56e9af0418402c9f0edcdc7c0475c0.html); [SAP What's New: Phased Rollout – 27 Oct 2026](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/e9989dc2e5b046ec929e2ad5e8305d24/5486d5cca092499881643b2f87ecc5e6.html); [SAP What's New: Restricted Availability – 29 Sep 2026](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/e9989dc2e5b046ec929e2ad5e8305d24/e37cd6b94aa046fb8e17f0729a7cb0d5.html)
  - **HR Service Orchestration Agent:**
    - Natural-language routing to the right agent or skill, e.g. the Time Off agent.
    - HR policy Q&A, such as leave entitlements, benefits and compliance ("How much paid parental leave am I entitled to in California?").
    - EC Quick Actions inside the conversation.
    - Configuration: enable "Agent Knowledge Sources", which "creates the Document Grounding Service pipeline in AI Core", and "Ask HR Policies", both in AI Services Administration; configure Manage Document Grounding; grant the permission "AI Access > HR Service Orchestration Agent".
    - The documentation carries the phased-availability notice.
    
    — [SAP Help: HR Service Orchestration Agent](https://help.sap.com/docs/successfactors-platform/setting-up-and-using-joule-in-sap-successfactors/hr-service-agent)
- **H7. How policy Q&A ("Ask HR Policies") works and its limits:**
  - **Sources:** HR policy documents in Microsoft SharePoint or Google Drive, personal and shared drives. "Only one data repository site (Microsoft SharePoint or Google Drive) can be connected at a time for Ask HR Policy." SharePoint documents are "ingested into the Document Grounding Service, configured specifically for your tenant".
  - **Personalization:** admins add metadata to documents and map each metadata field to an SF data-model field, such as location, country or region, and legal entity. The mapping applies across repositories.
  - **Pipeline:** new customers must set up the content-ingestion pipeline. "Agent Knowledge Sources" must be enabled first.
  
  — [SAP Help: Adding Metadata to Your HR Policy Documents](https://help.sap.com/docs/SAP_SUCCESSFACTORS_PLATFORM/6c9f794920b947648737d914a669f195/1f29a3ec09f9474eae5584474b14c8d6.html)
  - Later changes: enhanced Google Drive metadata support — [SAP What's New: Enhanced Metadata Support for HR Policy Documents in Google Drive](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/b88e7913bfd54ff1a4218daace649a0e.html); automatic default metadata updates — [SAP What's New: Automatic Default Metadata Updates for HR Policy Documents](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/eeeb0817961843c3bb588a9ae0e81abb.html)
  - Separate metadata management exists for Ask HR Policies, Explain Pay Statement, and Agent Knowledge Resources. Agent Knowledge Resources currently supports SharePoint only. — [SAP Help: Document Grounding for Joule Use Cases and Supported HCM Agents](https://help.sap.com/docs/AUTONOMOUS_HCM/94c6cb79a8e14527ad20c5ee4ccd62df/679743f7a2f040de86e8f0450c4cdee4.html)
  - Document grounding for Joule *agents* was RA/EAC as of 31 Jul 2026. — [SAP What's New: Document Grounding for SAP SuccessFactors Joule Agents in Restricted Availability – July 2026](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/e9989dc2e5b046ec929e2ad5e8305d24/6ec6111afeb343f5a9b8100dd0ecd062.html)
  - SAP keeps a KBA of FAQs and tips for HR Policy Q&A contextualization; its full text requires login. — [KBA 3679918](https://userapps.support.sap.com/sap/support/knowledge/en/3679918)
  - **Other limits that apply to policy answers:**
    - A global manager cannot see the local policies of reports in another country or legal entity. — [SAP Help: Time Off Service Agent](https://help.sap.com/docs/AUTONOMOUS_HCM/94c6cb79a8e14527ad20c5ee4ccd62df/0aa6f330c0f144de83b3df7aaae3788e.html)
    - When documentation does not cover a question, Joule says so and refers the user to HR. — [SAP Help: Payroll Explanation Agent](https://help.sap.com/docs/AUTONOMOUS_HCM/94c6cb79a8e14527ad20c5ee4ccd62df/b5339d4814fc4c509d8fad1ea5ed1001.html)
    - Because Joule "relies on a Large Language Model, it is possible to experience errors". — [SAP Help: Joule Multi Language Support](https://help.sap.com/docs/JOULE/82a14f108cfa4d4788244d81371e072b/8d44120a69844638ad160569b8bdd60e.html)
- **H8. HR Knowledge Assistant and HR Knowledge Agent [RA/EAC, 31 Jul 2026]:**
  - Gives access to "Galileo, The Josh Bersin Company's knowledge base" with citations, for employees, managers, admins and HR.
  - Requires the "AI Access > Galileo" permission.
  - "HR Knowledge Assistant isn't listed as a standalone assistant in SAP Discovery Center."
  
  — [SAP Help: HR Knowledge Agent](https://help.sap.com/docs/AUTONOMOUS_HCM/94c6cb79a8e14527ad20c5ee4ccd62df/ea9294bc8f8749d1bf424f4518d788ad.html); [SAP What's New: HR Knowledge Assistant and HR Knowledge Agent – July 2026](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/e9989dc2e5b046ec929e2ad5e8305d24/fc92f2e777c948c0be1684de1c5537ec.html)
- **H9. Discovery Center:** SAP lists an AI feature "SAP SuccessFactors solutions, Joule Q&A", described as powered by Joule's Document Grounding. — [SAP Discovery Center: SF solutions, Joule Q&A](https://discovery-center.cloud.sap/ai-feature/a1bff183-cd0b-4671-bf79-989b9bae42a2/) *(search summary)*

### Inferences
- ESM's AI is the CX-stack "case" AI (summaries, drafts, extraction). The Joule deflection and policy layer is the SF-stack AI. They are licensed and enabled separately: AI units plus a support ticket for ESM, and Joule plus AI Services Administration for SF. Teams should plan both.
- Gaps where BTP could add value:
  - Policy Q&A over more than one repository at once.
  - Agent knowledge sources beyond SharePoint.
  - Sources such as Confluence, ServiceNow knowledge bases or intranets.
  - ESM generative AI in languages other than English, German, French and Spanish.
  - Analytics on deflection quality.
  - Customer-tuned retrieval: chunking, re-ranking, answer-confidence thresholds. None of these settings is exposed in the SF documentation I read.
- Customers still on Employee Central Service Center must migrate by end of 2028. Any AI added to ECSC now would be throw-away.

### Gaps
- No public documentation was found on ESM language coverage beyond its gen-AI testing note.
- ESM pricing and licensing and the date ESM AI reached GA are unknown.
- Whether "Ask HR Policies" consumes AI units or counts as Joule Base is unconfirmed. KBA 3390798 says released Joule use cases are Joule Base, but document grounding is an SAP AI service.
- Document limits (file types, sizes, number of documents), freshness and re-ingestion cadence for document grounding were not found; KBA 3679918 requires login.
- No independent customer feedback on ESM or Joule deflection rates was found.

---

## 8. People analytics: AI in Story reports, SAP Analytics Cloud "Just Ask" / Joule, and People Intelligence in SAP Business Data Cloud

### Takeaway
SAP retired the "SAP SuccessFactors People Analytics" name in 2H 2025; "Stories in People Analytics" became "Story reports". The reporting tools remain in the SF Platform license, and I found no documented embedded generative AI in them.

The AI-era analytics product is **People Intelligence**, a separately licensed intelligent application in SAP Business Data Cloud. It became GA on 6 Oct 2025 and gained insights in January and June 2026. Joule reaches it through SAP Analytics Cloud "Just Ask", which requires a Joule license and a BTP account.

The "People Intelligence Agent" that SAP announced for 1H 2026 is not in SAP's November 2026 list of SF agents. Its status is unconfirmed.

### Cited Findings
- **A1. Rename [GA, 2H 2025, 14 Nov 2025]:** "The phrase 'SAP SuccessFactors People Analytics' no longer represents the Reporting and Analytics portfolio … 'Stories in People Analytics' is changed to 'Story reports'." The reporting tools "were and still are available with the SAP SuccessFactors Platform license." — [SAP What's New: "People Analytics" Product Name Is No Longer in Use](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/b9839adca542415a9c33879dd7647098.html)
- **A2. People Intelligence [GA, 6 Oct 2025]:**
  - What: "a people analytics solution that automatically brings together your workforce, skills, and business data, from SAP SuccessFactors and other sources (SAP and third-party applications)".
  - Prerequisites: a People Intelligence license; SAP Business Data Cloud provisioned in SAP for Me; Datasphere and SAP Analytics Cloud tenants; and a Unified Customer Landscape formation linking SF, BDC, Datasphere and SAC.
  
  — [SAP What's New: Introducing People Intelligence](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/94451104c47843b9a6c618e95d4b9a19.html)
  - SAP describes it as a "fully managed SaaS application within BDC" that delivers "AI-powered workforce insights". — [sap.com: People Intelligence](https://www.sap.com/uk/products/hcm/people-intelligence.html) *(search summary)*
  - **13 Jan 2026:** insights, data products and data packages from Onboarding, Recruiting, Time and Learning, including two new insights for Onboarding and Time. — [SAP What's New: New Insights and Data Products Available for People Intelligence](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/19970ba22a0d48d8b95699a7d08c93e4.html)
  - **12 Jun 2026:** Compensation Planning, Rewards and Recognition, Benefits, Pay Transparency (gender pay gaps), Outlier Analysis and employee-availability insights. Restriction: Outlier Analysis "show[s] data only after you configure two local tables (in SAP Datasphere)". — [SAP What's New: Additional Set of Insights and Data Products Available for People Intelligence](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/71628ca452a74e7085adda796bea922f.html)
  - SAP's 1H 2026 announcement presents pay-transparency insights in People Intelligence as analytics, not AI. — [SAP News: 1H 2026 Release](https://news.sap.com/2026/04/sap-successfactors-1h-2026-release/)
- **A3. Joule over People Intelligence (via SAC "Just Ask"):**
  - Prerequisites: "You've bought the Joule license and configured Joule"; "an active SAP Business Technology Platform account".
  - Setup: integrate Joule with the SAC tenant used in the People Intelligence formation, then add the People Intelligence data models in Just Ask's "Manage Models". "Repeat this step for adding the newly released data models."
  
  — [SAP Help (People Intelligence): Integrating SAP Joule with People Intelligence](https://help.sap.com/docs/PEOPLE_INTELLIGENCE/2e4208869d8c40359aac93cf2f071e48/78f8aa1135e44e219031ef478ba5b1ed.html)
- **A4. People Intelligence Agent:**
  - [Announced] SAP Connect (Oct 2025): planned for 1H 2026, connecting People Intelligence with Joule and SF. — [SAP News, 7 Oct 2025](https://news.sap.com/2025/10/sap-connect-new-sap-successfactors-innovations/)
  - SAPinsider: it runs on BDC and was expected GA in May 2026. — [SAPinsider: New Joule Agents Coming to Bolster AI in SAP SuccessFactors](https://sapinsider.org/articles/new-joule-agents-coming-to-bolster-ai-in-sap-successfactors/) *(search summary)*
  - It is absent from SAP Help's November 2026 list of "All Joule Agents Available in SAP SuccessFactors". — [SAP Help: Joule Agents Overview](https://help.sap.com/docs/AUTONOMOUS_HCM/94c6cb79a8e14527ad20c5ee4ccd62df/674bef89433049c39fb01f851cfaa030.html)
- **A5. Analyst view:** Bersin says People Intelligence "replaces years of products for People Analytics, with a Joule interface" and "competes with Visier". — [Josh Bersin](https://joshbersin.com/2025/10/sap-jumps-ahead-in-ai-agents-with-joule-hcm-features-and-more/)
- **A6. SmartRecruiters reporting:**
  - SmartRecruiters data does not yet flow into SF Story reports. — [SAP Community practitioner guide](https://community.sap.com/t5/human-capital-management-blog-posts-by-sap/from-sap-successfactors-recruiting-to-smartrecruiters-a-practitioner-s/ba-p/14501626) *(search summary)*
  - The SmartRecruiters "Report Builder" feature is "not applicable to SAP license customers". — [SAP What's New: Enhancements to SmartRecruiters (November 2026)](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/70500ec957084023aed387fed637ee1c.html)

### Inferences
- For customers without BDC, People Intelligence and a Joule license, SF analytics has no generative or natural-language AI. Natural-language querying, narrative generation and anomaly flags on Story reports are therefore open opportunities, though overlap with SAC Just Ask should be checked first.
- People Intelligence's AI is mostly prebuilt insight content plus Joule via Just Ask. Predictive models such as attrition risk are claimed only in secondary marketing (see Gaps). Customers wanting attrition or flight-risk models may need Datasphere and SAP AI Core builds on the People Intelligence data products.

### Gaps
- No primary SAP source confirms ML or predictive models (e.g., attrition forecasting) inside People Intelligence. One search summary attributed department-level attrition forecasting to a secondary page, but I could not verify which.
- Legacy Workforce Analytics (WFA): no AI information was found, and I could not confirm its 2026 status.
- No primary SAP source was found on whether SAC Just Ask works directly on SF Story reports, as opposed to People Intelligence.
- People Intelligence pricing, and whether its AI consumes AI units, are unknown.
- The fate of the People Intelligence Agent is unknown.

---

## 9. What arrived in 1H 2026 and 2H 2026, and what is planned for 2027

### Takeaway
1H 2026 delivered the SmartRecruiters and Winston integrations (23 Feb 2026) and incremental Premium AI: compensation insights renamed, Explain Pay extended to Brazil and Canada, Bulk Translate and Extended AI Locales, and ESM in Teams. Production was around 15 May 2026.

From mid-2026 SAP moved to monthly drops of Joule assistants and agents. Each batch went first to Restricted Availability / Early Adopter Care (July–September 2026), and some batches then went to GA in a phased approach on 27 Oct and 27 Nov 2026.

2H 2026 (preview 12 Oct 2026; production about 13–14 Nov 2026) added:
- AI-generated profile self-descriptions
- mobile compensation insights
- integration-failure AI
- more AI locales
- an announced wave of Winston agents

The Payroll and HR Operations assistants and the HR Knowledge assistant remained in Early Adopter Care at month-end. Public 2027 roadmap items specific to these modules are thin.

### Cited Findings
- **Release dates:**
  - 2H 2026 preview on 12 Oct 2026 and production on 13–14 Nov 2026. — [Veritas Prime](https://veritasprime.com/sap-successfactors-2h-2026-release-whats-new/)
  - What's New "valid as of" dates of 2026-05-15 (1H 2026) and 2026-11-13 (2H 2026). — e.g., [SAP What's New: Enhanced Compensation Insights](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/4b801ee17d5e45f0b2a800712a76c02a.html); [SAP What's New: AI-Generated Self-Descriptions for People Profile](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/f441712de0b3443e883b229a315107d7.html)
  - SAP now releases Joule assistants and agents monthly. — [Zalaris](https://zalaris.com/resources/blog/sap-successfactors-release-schedule-2026-everything-you-need-to-know) *(search summary)*
- **1H 2026 in scope (GA unless noted):**
  - SmartRecruiters for SAP SuccessFactors and Winston for SAP SuccessFactors (23 Feb 2026). — [SAP What's New: Integration with SmartRecruiters](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/2b6c582929db4ea0b1f7c62388170f18.html); [SAP What's New: Integration with SmartRecruiters Winston](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/86eacce9a2ad4aa09a47618133e7b233.html)
  - Winston self-scheduling and the Hide Recruiting link (15 May 2026). — [SAP What's New: Winston Interview Scheduling](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/7f31bbcd0e974da0a1aa6df835cbae3d.html); [SAP What's New: Hide Recruiting Link](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/3432103bc16a4ef387a391375af07742.html)
  - Compensation Insights rename. — [SAP What's New: Enhanced Compensation Insights](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/4b801ee17d5e45f0b2a800712a76c02a.html)
  - Explain Pay for Brazil and Canada. — [SAP What's New: Explain My Pay Statement (1H 2026)](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/9c94fa42ae0a448c9565bb206e74fea0.html)
  - Bulk Translate for job profiles. — [SAP What's New: Bulk Translate in Job Profile Page](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/ad358085f01b42e389839f03ad9462a5.html)
  - ESM case management in Teams. — [SAP What's New: Manage HR Service Cases from Microsoft Teams](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/8a772c1d0c584cd199ef10b14a52e0a9.html)
  - PX surveys for AI features. — [SAP What's New: Expanded PX Insights Surveys](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/9440d06f360b47d2bd2ff9a4f1c5a68a.html)
  - SAP's 1H 2026 article (13 Apr 2026) headlines "suite-wide agentic AI", "a connected network of AI agents" spanning recruiting, workforce administration and payroll, an "Employee Data Integration Agent" (in an image caption), a Joule "workforce knowledge network", and "AI-enabled recruiting" through SmartRecruiters. No statuses are given. — [SAP News: 1H 2026 Release](https://news.sap.com/2026/04/sap-successfactors-1h-2026-release/)
- **Mid-2026 Restricted Availability / EAC batches:**
  - HR Knowledge Assistant and document grounding for agents (31 Jul 2026). — [SAP What's New: HR Knowledge Assistant – July 2026](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/e9989dc2e5b046ec929e2ad5e8305d24/fc92f2e777c948c0be1684de1c5537ec.html); [SAP What's New: Document Grounding for Agents – July 2026](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/e9989dc2e5b046ec929e2ad5e8305d24/6ec6111afeb343f5a9b8100dd0ecd062.html)
  - HR Operations Assistant (August 2026). — [SAP What's New: RA – August 2026](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/e9989dc2e5b046ec929e2ad5e8305d24/436aa5f220414cc89dcf805b6ceb10a1.html)
  - Onboarding Assistant (17 Sep 2026). — [SAP What's New: RA – 17 Sep 2026](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/e9989dc2e5b046ec929e2ad5e8305d24/d063455001fa4de7b70beb78106b08cf.html)
  - Payroll Assistant, Job Architecture and Skills Governance agents (25 Sep 2026). — [SAP What's New: RA – 25 Sep 2026](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/e9989dc2e5b046ec929e2ad5e8305d24/4a45546d175843449e9f6f83ea641a7e.html)
  - HR Service Assistant with Payroll Explanation and the time agents (29 Sep 2026). — [SAP What's New: RA – 29 Sep 2026](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/e9989dc2e5b046ec929e2ad5e8305d24/e37cd6b94aa046fb8e17f0729a7cb0d5.html)
- **2H 2026:**
  - Joule GA-phased, 27 Oct 2026: HR Service Assistant (HR Service Orchestration, HR Workflow Accelerator, Time Off Service, Time Sheet Service), HR System Assistant, Performance and Goals Assistant, and Recruiting Assistant (Winston). The Payroll Explanation Agent is not in this GA list. — [SAP What's New: Phased Rollout – 27 Oct 2026](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/e9989dc2e5b046ec929e2ad5e8305d24/5486d5cca092499881643b2f87ecc5e6.html)
  - Joule GA-phased, 27 Nov 2026: Onboarding Assistant, plus Learning and Career and Talent Development. These were "previously in Restricted Availability … They are now Generally Available to customers who meet the technical and licensing prerequisites." — [SAP What's New: HCM Assistants and Agents in Phased Rollout – 27 Nov 2026](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/e9989dc2e5b046ec929e2ad5e8305d24/d8467cc0cd0d4ce886854330bbde154e.html)
  - Production on 13 Nov 2026 also brought:
    - AI-generated People Profile self-descriptions — [SAP What's New](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/f441712de0b3443e883b229a315107d7.html)
    - mobile compensation insights — [SAP What's New](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/5fc55ee585e5475b81b60276267f5518.html)
    - new Extended AI Locales — [SAP What's New](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/8235436f64a045b483ccd2b03f240f19.html)
    - Manage Documents bulk translation — [SAP What's New](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/55a5332857e54a728ddde272d290a338.html)
    - integration-failure AI insights — [SAP What's New](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/9b2746f6ade54328b7c2fa6ad658cd18.html)
  - SmartRecruiters monthly enhancements in October and November 2026 (see Q2). — [SAP What's New: October 2026](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/75daba65b6164a64ba0e06a2ad35e770.html); [SAP What's New: November 2026](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/70500ec957084023aed387fed637ee1c.html)
  - SAP's 2H 2026 article (12 Oct 2026) also introduces "Joule Work", a single workspace in which Joule Assistants work across SAP applications on end-to-end HR processes. — [SAP News: 2H 2026](https://news.sap.com/2026/10/sap-successfactors-2h-2026-release/)
- **Still RA/EAC at the end of November 2026:**
  - Payroll Assistant and its agents — [SAP Help: Payroll Assistant](https://help.sap.com/docs/AUTONOMOUS_HCM/94c6cb79a8e14527ad20c5ee4ccd62df/884a15068efd444bbbf07c5138339420.html)
  - Payroll Explanation Agent — [SAP Help](https://help.sap.com/docs/AUTONOMOUS_HCM/94c6cb79a8e14527ad20c5ee4ccd62df/b5339d4814fc4c509d8fad1ea5ed1001.html)
  - HR Operations Assistant and its agents — [SAP Help](https://help.sap.com/docs/AUTONOMOUS_HCM/94c6cb79a8e14527ad20c5ee4ccd62df/4f712d1c19394093a6ef5ce13d083474.html)
  - HR Knowledge Assistant — [SAP Help](https://help.sap.com/docs/AUTONOMOUS_HCM/94c6cb79a8e14527ad20c5ee4ccd62df/ea9294bc8f8749d1bf424f4518d788ad.html)
- **Promised in October 2025 for 1H 2026, and the outcome by Nov 2026:**

  | Promised item (Oct 2025) | Status at end of Nov 2026 |
  |---|---|
  | HR Service Agent | Delivered as the HR Service Orchestration Agent, GA-phased from 27 Oct 2026 |
  | Payroll Agent | Still Early Adopter Care |
  | People Intelligence Agent | Not listed in SAP's agent catalogue |

  — [SAP News, 7 Oct 2025](https://news.sap.com/2025/10/sap-connect-new-sap-successfactors-innovations/); [SAP Help: Joule Agents Overview](https://help.sap.com/docs/AUTONOMOUS_HCM/94c6cb79a8e14527ad20c5ee4ccd62df/674bef89433049c39fb01f851cfaa030.html)
- **2027 and later (roadmap and deprecation items found):**
  - [Roadmap] "Enable AI-Assisted SAP SuccessFactors HCM Content Generator" and "Enable AI-Assisted SAP SuccessFactors HCM Skills" are listed under "Business AI – Deprecate from Provisioning" in the "1H 2027 Batch" of Provisioning settings that move to Admin Center. — [SAP What's New: Replacement and Removal of Provisioning Settings with Admin Center Settings: 1H 2027 Batch](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/9eccf2cfa4d242eaa39bf22a08a6c15e.html)
  - [Roadmap] An "Access Governance and Security Assistant: Q1 2027", an admin and HR-system item. — [SAP Community: SuccessConnect 2026 – Joule Agents Are Here](https://community.sap.com/t5/human-capital-management-blog-posts-by-members/successconnect-2026-joule-agents-are-here-is-your-sap-successfactors/ba-p/14502879) *(search summary)*
  - 1H 2027 preview and production dates were still to be confirmed. — [Zalaris](https://zalaris.com/resources/blog/sap-successfactors-release-schedule-2026-everything-you-need-to-know) *(search summary)*
  - [Deprecated] Employee Central Service Center will be deleted on 31 Dec 2028. — [SAP What's New: Deprecation of ECSC](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/b27cb996c19645bc8bee10ecf7612c1f.html)
- **Superseded and renamed items:**
  - "Assisted Person Insights" became "Compensation Insights" (1H 2026). — [SAP What's New](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/4b801ee17d5e45f0b2a800712a76c02a.html)
  - "People Analytics" became the SF Platform reporting tools, and "Stories" became "Story reports" (2H 2025). — [SAP What's New](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/b9839adca542415a9c33879dd7647098.html)
  - Joule "agents" announced in 2025 are now grouped under "Assistants" ("Configuration is managed through assistants"), with assistant enablement in SAP for Me under "SAP Autonomous Suite". — [SAP Help: Joule Assistants Overview](https://help.sap.com/docs/AUTONOMOUS_HCM/94c6cb79a8e14527ad20c5ee4ccd62df/55e5bf3aab3147e3915c52a52db8d839.html)
  - The legacy Performance Preparation Agent was retired on 30 Sep 2026 and replaced on 13 Nov 2026. This is outside my scope but shows SAP is churning agent versions. — [SAP What's New: Performance Preparation Agent Available in Joule – October 2025](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/e9989dc2e5b046ec929e2ad5e8305d24/0e2dbd9b04534dcb9ef8a41e50bdc109.html); [SAP What's New: Deletion of the Legacy Performance Preparation Agent – 30 Sep 2026](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/e9989dc2e5b046ec929e2ad5e8305d24/83db63c2d4954e9faeeaa259c46851f1.html)

### Inferences
- SAP's release cadence for AI has decoupled from the half-yearly releases. Features move from press announcement, to Restricted Availability / Early Adopter Care, to GA in a phased approach over 3–12 months. "Announced in 2H 2026" therefore does not mean usable in a given tenant in November 2026.
- Payroll and core-HR agents running 6–9 months later than promised suggests BTP stopgaps for these areas will have a meaningful but limited window. It is reasonable to expect SAP GA in 2027, but no date is published.

### Gaps
- I could not access SAP Road Map Explorer (roadmaps.sap.com), which is a JavaScript application, so I have no list of 2027 planned items for Recruiting, Onboarding, EC, ECP, Time, ESM or People Intelligence from it.
- No primary SAP source was found on Sapphire 2026's commercial "reset" claims.
- No TechEd 2026 announcements specific to these modules were found.

---

## 10. Cross-cutting constraints: which features need specific licenses, or are unavailable in some data centers or languages

### Takeaway
- **Licenses:**
  - In my scope, every embedded generative or skills AI feature is Premium and needs AI units.
  - Joule agents are Premium, charged "based on agent actions".
  - Only classic Joule use cases are Joule Base.
  - SmartRecruiters, Winston, People Intelligence (with BDC) and ESM each need their own license.
- **Data centers:**
  - SF generative AI is "not supported in China and KSA (Regulated Customers DC 82)".
  - Most non-EU data centers, including Tokyo, Singapore, Sydney, Mumbai, São Paulo and Canada, send AI processing to SAP AI Core in the US (cf-us10).
  - EU-hosted tenants stay in Frankfurt, and EU Access is supported only on DC33, DC55, DC57 and DC74.
- **Languages:**
  - Skills AI is fully supported in only 6 languages.
  - The writing assistant translates from English into 46 languages, but full bidirectional translation covers only 7.
  - Joule officially supports 14 languages plus US English.
  - ESM gen AI is tested in 4 languages.
  - Payroll explanation covers a short country list (and is US-only for the agent).

### Cited Findings
- **License model:**
  - "Premium AI capabilities require purchasing of AI units license. All features using generative AI capabilities and Joule messages that exceed a customer's annual usage allocation are considered to be Premium AI." — [SAP Help: Premium AI Features](https://help.sap.com/docs/successfactors-platform/using-admin-center/premium-ai-features-in-sap-successfactors)
  - Base AI is "available for free". None of its listed features is in Recruiting, Onboarding, EC, Payroll, Time or analytics. — [SAP Help: Base AI Features](https://help.sap.com/docs/SAP_SUCCESSFACTORS_PLATFORM/6c9f794920b947648737d914a669f195/07edb5775be5405aab168b155bbcba0f.html)
  - "Agents are Premium AI capabilities. They are charged based on agent actions." — [SAP Help: Joule Agents Overview](https://help.sap.com/docs/AUTONOMOUS_HCM/94c6cb79a8e14527ad20c5ee4ccd62df/674bef89433049c39fb01f851cfaa030.html)
  - "All released SFSF Joule use cases are Joule Base." — [KBA 3390798](https://userapps.support.sap.com/sap/support/knowledge/en/3390798)
  - Assistants are enabled in SAP for Me. Users need the "Access to Joule" permission and permissions for each agent. — [SAP Help: Joule Assistants Overview](https://help.sap.com/docs/AUTONOMOUS_HCM/94c6cb79a8e14527ad20c5ee4ccd62df/55e5bf3aab3147e3915c52a52db8d839.html)
  - Separate licenses:
    - SmartRecruiters for SAP SuccessFactors — [SAP What's New](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/2b6c582929db4ea0b1f7c62388170f18.html)
    - SmartRecruiters Winston for SAP SuccessFactors — [SAP What's New](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/86eacce9a2ad4aa09a47618133e7b233.html)
    - People Intelligence plus BDC, Datasphere and SAC — [SAP What's New](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/94451104c47843b9a6c618e95d4b9a19.html)
    - Joule license plus a BTP account for Joule over People Intelligence — [SAP Help](https://help.sap.com/docs/PEOPLE_INTELLIGENCE/2e4208869d8c40359aac93cf2f071e48/78f8aa1135e44e219031ef478ba5b1ed.html)
    - AI units for ESM gen AI — [SAP Help](https://help.sap.com/docs/CX_CNS_ESM/f1437ed0c63b464983503b1a1dc6af8a/bd9d187188f040d3bb9b45d1d11cf296.html)
  - **Cost and predictability (secondary sources):**
    - Consumption pricing is "hard to forecast"; one advisory cites a typical minimum of about 100 AI units (about €700 a year), and SAP "does not publish a consolidated AI-unit rate card". — [ERP Research: SAP Joule](https://www.erpresearch.com/en-us/sap-joule) *(search summary; unverified)*
    - "The recruiting agent launched only months ago" and agents ship narrowly on a rolling basis. — [The AI Agent Index](https://theaiagentindex.com/agents/sap-successfactors) *(search summary)*
- **Data centers (KBA 3391334, public):** SF generative AI DC to BTP region mapping:

  | SF data center | Location | BTP AI region |
  |---|---|---|
  | DC22 | Dubai | cf-eu10 |
  | DC33 | SAP Converged Cloud Frankfurt | cf-eu11 |
  | DC41 | Azure US | cf-us10 |
  | DC47 | Azure Canada | cf-us10 |
  | DC50 | GCP Tokyo | cf-us10 |
  | DC52 | GCP Singapore | cf-us10 |
  | DC55 | GCP Frankfurt | cf-eu11 |
  | DC57 | GCP Eemshaven | cf-eu11 |
  | DC60 | Canada Central | cf-us10 |
  | DC62 | São Paulo | cf-us10 |
  | DC66 | Azure Sydney | cf-us10 |
  | DC68 | Azure Virginia | cf-us10 |
  | DC70 | Virginia Azure | cf-us10 |
  | DC74 | Azure Switzerland North | cf-eu11 |
  | DC80 | GCP Mumbai | cf-us10 |
  | DC23 | KSA | cf-eu10 and cf-eu11 |
  | DC84 | KSA (non-regulated / private sector) | cf-eu10 and cf-eu11 |

  - "Customer Data processed (hosted) in the EU are not transferred outside the EU" (DC33 and DC55 to EU11 Frankfurt).
  - "SuccessFactors Generative AI features are not supported in China and KSA (Regulated Customers DC 82). EU Access is currently supported … on DC33, DC55, DC57 & DC74."
  - "Joule is separate from SuccessFactors Generative AI": Joule availability is covered by KBA 3390798.
  
  — [KBA 3391334: SuccessFactors Generative AI Availability](https://userapps.support.sap.com/sap/support/knowledge/en/3391334)
  - In-product notice: "Using AI features may involve international transfers of Customer Data … By enabling AI features, you acknowledge these transfers." — [SAP Help: Premium AI Features](https://help.sap.com/docs/successfactors-platform/using-admin-center/premium-ai-features-in-sap-successfactors) SAP added an info message about this to the AI Services Administration page. — [SAP What's New: New Info Message About International Data Transfers](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/0eaf6303533c4bd9abb71418e694f69f.html)
  - Joule launched in "selected data centers" on 17 Nov 2023. Its data-center list is on a separate help page, "Data Centers Supported by Joule". — [KBA 3390798](https://userapps.support.sap.com/sap/support/knowledge/en/3390798)
  - Agents and assistants in a phased rollout "may not yet be available in your region or environment". — [SAP What's New: Phased Rollout – 27 Oct 2026](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/e9989dc2e5b046ec929e2ad5e8305d24/5486d5cca092499881643b2f87ecc5e6.html)
- **Languages:**
  - **AI skills features** ("The AI technology we use may not fully support all of the languages"). Fully supported: Dutch, English, French, German, Italian and Spanish. Partially supported: Chinese (Simplified and Traditional), Croatian, Czech, Danish, Finnish, Greek, Hebrew, Hungarian, Japanese, Norwegian, Polish, Portuguese, Romanian, Russian, Slovak, Slovenian, Swedish and Turkish. — [SAP Help: Premium AI Features for Recruiting](https://help.sap.com/docs/successfactors-recruiting/setting-up-and-maintaining-sap-successfactors-recruiting/premium-ai-features-for-recruiting)
  - **Writing-assistant Translate:** from en-US into 46 languages, with full translation among English (US), German, French, Spanish, Portuguese, Chinese (Simplified) and Japanese. Language support for the writing tool is governed by SAP Note 3396784. — [SAP Help: Premium AI Features for Recruiting](https://help.sap.com/docs/successfactors-recruiting/setting-up-and-maintaining-sap-successfactors-recruiting/premium-ai-features-for-recruiting)
  - **Generative quality:** SAP grades about 45 SF languages into higher, moderate and lower "confidence" tiers and warns of "errors of omission … or … stylistic changes". Output locale varies by feature: the requisition locale for job descriptions, the user's locale for compensation insights, and the text's own language for writing. — [KBA 3396784](https://userapps.support.sap.com/sap/support/knowledge/en/3396784)
  - **Joule:** officially supports US English plus German, French, Spanish (Spain), Portuguese (Brazil), Japanese, Korean, Chinese (Simplified), Vietnamese, Greek, Polish, Arabic, Indonesian, Thai and Dutch. Other languages may be understood, but the reply comes in the application's language. — [SAP Help: Joule Multi Language Support](https://help.sap.com/docs/JOULE/82a14f108cfa4d4788244d81371e072b/8d44120a69844638ad160569b8bdd60e.html) Multi-language Joule arrived in April 2025. — [SAP What's New: Multi-Language Support for Joule – April 2025](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/e9989dc2e5b046ec929e2ad5e8305d24/53fd71dce06646eeb7c36e4728bf7df2.html)
  - **ESM gen AI:** tested only for English, German, French and Spanish. — [SAP Help: ESM Generative AI](https://help.sap.com/docs/CX_CNS_ESM/f1437ed0c63b464983503b1a1dc6af8a/bd9d187188f040d3bb9b45d1d11cf296.html)
  - **Explain Pay:**
    - countries: AU, UK and US (English); DE, MX and NL (2H 2025); BR and CA (1H 2026)
    - the Payroll Explanation Agent is US only
    
    — [SAP What's New: Explain My Pay (2H 2025)](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/096caea2cc6e4a16a36608c867c47301.html); [SAP What's New: Explain My Pay (1H 2026)](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/9c94fa42ae0a448c9565bb206e74fea0.html); [SAP Help: Payroll Explanation Agent](https://help.sap.com/docs/AUTONOMOUS_HCM/94c6cb79a8e14527ad20c5ee4ccd62df/b5339d4814fc4c509d8fad1ea5ed1001.html)
  - **Winston:** Winston Chat added Chinese (Simplified), Czech, French Canadian and Slovenian in October 2026, and Winston Companion added 14 languages. — [SAP What's New: Enhancements to SmartRecruiters (October 2026)](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/75daba65b6164a64ba0e06a2ad35e770.html)
- **Underlying technology (as disclosed):**
  - SF generative AI runs on SAP BTP (SAP AI Core) in the cf-eu10, cf-eu11 and cf-us10 regions. — [KBA 3391334](https://userapps.support.sap.com/sap/support/knowledge/en/3391334); see also "Generative AI on SAP BTP" — [SAP Help: Premium AI Features](https://help.sap.com/docs/successfactors-platform/using-admin-center/premium-ai-features-in-sap-successfactors)
  - Agents follow the "AI Agents & Agent Builder" architecture. — [SAP Help: Joule Agents Overview](https://help.sap.com/docs/AUTONOMOUS_HCM/94c6cb79a8e14527ad20c5ee4ccd62df/674bef89433049c39fb01f851cfaa030.html)
  - "The agent only uses LLMs provided by SAP AI Core" (Workforce Change Request Agent). — [SAP Help](https://help.sap.com/docs/AUTONOMOUS_HCM/94c6cb79a8e14527ad20c5ee4ccd62df/acc585f4f2904768a1abf6167be82589.html)
  - Policy Q&A uses the Document Grounding Service pipeline in AI Core. — [SAP Help: HR Service Orchestration Agent](https://help.sap.com/docs/successfactors-platform/setting-up-and-using-joule-in-sap-successfactors/hr-service-agent)
  - National ID extraction uses SAP Document AI, embedded edition. — [SAP What's New](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RELEASE_INFORMATION/8e0d540f96474717bbf18df51e54e522/238d5318df0d4e368f4cc240f48512cf.html)
  - Learning's ML recommendations use "SAP AI Business Services" (out of scope, for contrast). — [SAP Help: Base AI Features](https://help.sap.com/docs/SAP_SUCCESSFACTORS_PLATFORM/6c9f794920b947648737d914a669f195/07edb5775be5405aab168b155bbcba0f.html)
- **Admin controls common to all features:**
  - Each feature is switched on in Admin Center > AI Services Administration and granted through "AI Access" role-based permissions. — [SAP Help: Accessing the AI Services Administration Page](https://help.sap.com/docs/SAP_SUCCESSFACTORS_PLATFORM/6c9f794920b947648737d914a669f195/4535258651e9484192275f52d21a0545.html); e.g. [Generating Interview Feedback Insights](https://help.sap.com/docs/SAP_SUCCESSFACTORS_RECRUITING/8477193265ea4172a1dda118505ca631/409e1b8c771a467babcf2d2b9110e438.html)
  - Some agents also need access granted in SAP Cloud Identity Services. — [SAP Help: Time Off Service Agent](https://help.sap.com/docs/AUTONOMOUS_HCM/94c6cb79a8e14527ad20c5ee4ccd62df/0aa6f330c0f144de83b3df7aaae3788e.html)

### Inferences
- **China and KSA-regulated tenants** have no SF generative AI at all, and so none of the Premium features in Q1 and Q3–Q5. They would need a separately hosted, compliant AI stack. Whether SAP BTP AI services exist in those regions is outside this research.
- **APAC, LatAm and Canadian tenants** get AI processing in the US (cf-us10). Customers with data-residency rules, such as Australia's public sector, India's Digital Personal Data Protection (DPDP) Act or Brazil's LGPD, may prefer a BTP build in a local region where SAP AI Core offers models. Check the actual model availability per region.
- **Customer control:** across all Premium features and agents I found no option to choose the LLM, edit system prompts or bring your own model. Customers can only toggle features, assign permissions, supply grounding documents and metadata, and in a few cases pick reference fields or eligibility rules. Any requirement for tuned prompts, domain models or explainability beyond the "Source and AI Reasoning" panel points to a BTP build, for example generative AI hub, Joule Studio or custom agents. Joule Studio is covered by another researcher.

### Gaps
- Per-feature AI unit consumption values (SAP AI Services List) and SAP's AI-unit price list were not accessible.
- The Joule data-center list ("Data Centers Supported by Joule" page) and data-center availability of Joule agents were not retrieved.
- No source names the specific LLMs (vendors or versions) behind SF generative features or agents.
- Availability for US public sector or sovereign clouds (e.g., SAP NS2) is not in KBA 3391334; I assume it is not available, but this is unconfirmed.
- Language support for each agent beyond Joule's general list was not documented in the pages read.
