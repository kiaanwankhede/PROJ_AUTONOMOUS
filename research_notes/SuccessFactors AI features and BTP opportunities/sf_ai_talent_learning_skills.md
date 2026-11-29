# SAP SuccessFactors AI in Talent Management, Learning, Careers and Skills: feature catalogue as of 29 Nov 2026 (2H 2026 release)

Reading conventions (not a section). Status labels:
- **GA**: generally available.
- **GA-phased**: SAP's wording is "generally available in a phased approach".
- **EAC**: Early Adoption Care, open only to eligible enrolled customers.
- **Restricted**: restricted availability.
- **Planned**: on SAP's roadmap. SAP's disclaimer says this is not a commitment.
- **Vision**: named on SAP's agent "vision" slides with no date.

"(via search snippet)" means the fact comes from the search engine's rendering of that page. The direct fetch failed for SAP Community posts (HTTP 403), sap.com product pages (403), SAP Help Portal and Discovery Center (both JavaScript-only, so they render empty) and SAP for Me KBAs (login required). Treat these facts as slightly lower confidence.

2H 2026 release dates: preview on 12 Oct 2026, production on 13–15 Nov 2026 ([Zalaris release schedule (via search snippet)](https://zalaris.com/resources/blog/sap-successfactors-release-schedule-2026-everything-you-need-to-know)). The 2H 2026 SAP News release post was published on 12 Oct 2026 by Rebecca Carr ([SAP News](https://news.sap.com/2026/10/sap-successfactors-2h-2026-release/)).

## 1. Performance & Goals (incl. CPM, 360, calibration): what does the AI do, are there AI summaries, is there AI in calibration and 360, and are there bias or tone checks?

### Takeaway
Performance & Goals has the most mature AI stack of the talent modules. GA today:
- generative writing assistance (since 1H 2024);
- generative goal creation (1H 2024), which replaced the SMART Goal Wizard;
- feedback-based "performance insights" plus 360 summaries and sentiment analysis (1H 2025), extended to all form steps in 1H 2026;
- a manager-facing Joule **Performance and Goals Agent** (GA November 2025).

In 2H 2026 SAP added a **Performance & Goals Assistant** that runs the Goal Creation and Goal Progress agents. Calibration AI is limited to a **Calibration Equity Agent**, and SAP's own pages disagree on whether it is EAC-only or "GA-phased". Bias checking is a lexical Text Analyzer inside assisted writing, plus sentiment flags on 360 reviews.

### Cited Findings

#### AI-Assisted Writing in goals, performance forms, 360 and feedback (GA since 1H 2024; employees and managers)
- **Release:** introduced in 1H 2024 "across a variety of performance and goal-related interactions". It improves the quality and tone of goals and makes feedback actionable. SAP's recap lists goals, performance forms, 360 reviews, Opportunity Marketplace (OMP) assignments and giving feedback — [SAP Community 1H 2024 P&G highlights (via search snippet)](https://blogs.sap.com/t5/human-capital-management-blogs-by-members/1h-2024-release-highlights-of-successfactors-performance-and-goals/ba-p/13677544); [SAP News, Jun 2024 (via search snippet)](https://news.sap.com/2024/06/sap-successfactors-accelerates-ai-capabilities/)
- **Form behaviour:** in performance form comment boxes the menu depends on state. "Generate Comments" appears when the box is empty; "Improve My Feedback" appears when text exists.
- **Admin setup:** the admin turns on "Assisted Writing with Text Analyzer" in AI Services Administration. "The usage of AI capabilities in SAP SuccessFactors requires an SAP AI Units license" — [SAP Learning, PM administration course (via search snippet)](https://learning.sap.com/courses/sap-successfactors-performance-management-administration/exploring-ai-assisted-features-in-performance-management)
- **Global feature setup:** AI Services Administration → Global Features → Assisted Writing. Translation and Text Analyzer are separate sub-settings. Admins need the role-based permission (RBP) Administrator Permissions → Manage AI Capabilities → AI Services Administration. The feature works in text and textarea fields across SuccessFactors — [SAP Learning, Succession PTO](https://learning.sap.com/courses/sap-successfactors-succession-management-project-team-orientation/exploring-ai-capabilities-for-succession-management)
- **Options (as documented for the shared tool):**
  - Enhance Writing;
  - Change Tone (professional, personable or constructive);
  - Make Shorter or Longer;
  - Make Bulleted List;
  - Analyze Text, which flags "biased, discriminatory, or harmful language" and suggests alternatives;
  - Translate.

  Source: [SAP Learning, Learning academy](https://learning.sap.com/courses/sap-successfactors-learning-academy/using-ai-features-in-sap-successfactors-learning_d5daea71-b395-4d19-86ed-8d6aba7d4e0d)
- **CPM:** SAP Learning has a lesson titled "Using AI-Assisted Writing in Continuous Performance and Feedback". Only the title was retrievable; the page returned 404 — [SAP Learning](https://learning.sap.com/courses/sap-successfactors-performance-management-administration/using-ai-assisted-writing-in-continuous-performance-and-feedback)
- **Known limitation:** the "Generate Comments" and "Improve My Feedback" actions do not appear in custom textarea fields. The fix is to use a standard comment box — [KBA 3711302 (via search snippet)](https://userapps.support.sap.com/sap/support/knowledge/en/3711302)
- **Licensing conflict (three SAP sources disagree):**
  - The SAP Learning Succession lesson says it requires an SAP AI Units license — [SAP Learning, Succession PTO](https://learning.sap.com/courses/sap-successfactors-succession-management-project-team-orientation/exploring-ai-capabilities-for-succession-management)
  - The SAP Learning Career Development Planning (CDP) lesson says "No SAP AI Units license is required" — [SAP Learning, CDP PTO](https://learning.sap.com/courses/sap-successfactors-career-development-planning-and-mentoring-project-team-orientation/configuring-ai-capabilities-for-development-goal-management_dd359034-b37c-441f-b4d4-4fa07e007ad5)
  - A regional sap.com page says it "can only be bought as part of the package Joule Premium for Human Capital Management" — [sap.com AI-assisted writing (via search snippet)](https://www.sap.com/africa/products/hcm/successfactors-solutions-aiassisted-writing.html)

#### Comment suggestions by skill and rating (1H 2025; evaluators)
- Suggests evaluator comments "based on the selected skill and rating", "helping evaluators provide constructive, growth-centric feedback". Announced in the 1H 2025 release post by Bianka Woelke, 15 Apr 2025 — [SAP News](https://news.sap.com/2025/04/sap-successfactors-1h-2025-release-new-ai-enabled-innovations/)

#### Generative goal creation, "create goals with AI" (GA since 1H 2024; employees and managers) — answers the SMART goals question
- **What it does:** employees create personal performance and development goals with generative AI. The AI can fill name, description, metric, start date, due date and milestones. AI-filled fields are tagged "AI-enhanced content".
- **Vendor claim:** saves "up to 60%" of time on goal creation.

  Sources: [SAP Community 1H 2024 (via search snippet)](https://blogs.sap.com/t5/human-capital-management-blogs-by-members/1h-2024-release-highlights-of-successfactors-performance-and-goals/ba-p/13677544); [SAP News, Jun 2024 (via search snippet)](https://news.sap.com/2024/06/sap-successfactors-accelerates-ai-capabilities/)
- **How suggestions are generated:** it generates personal or team goals from employee input. It "applies your goal plan's configurations and analyzes field descriptions to generate relevant, contextual suggestions" — [sap.com use case "creating performance goals" (via search snippet)](https://www.sap.com/use-cases/creating-performance-goals)
- **SUPERSEDED:** the older SMART Goal Wizard was replaced by goal creation with generative AI, and Latest Goal Management became opt-out in 1H 2024 — [SAP Community, deprecated features in Latest Goal Management (via search snippet)](https://blogs.sap.com/t5/human-capital-management-blogs-by-sap/deprecated-features-in-latest-goal-management/bc-p/13680150)

#### Goal Creation Agent (1H 2026 release highlight; GA-phased; part of the P&G Assistant in 2H 2026; employees and managers)
- **What it does:** generates "personalized SMART goals" aligned to the organization. It draws on job role, prior-year goals, uploaded strategy documents and Continuous Performance Management (CPM) feedback — [sap.com Goal Creation Agent (via search snippet)](https://www.sap.com/products/hcm/goal-creation-agent.html)
- **Status:** "generally available in a phased approach" — [sap.com Italy (via search snippet)](https://www.sap.com/italy/products/hcm/goal-creation-agent.html). It was a 1H 2026 release highlight — [SAP asset, 1H 2026 Goal Creation Agent](https://www.sap.com/assetdetail/2026/04/581dea61-4b7f-0010-bca6-c68f7e60039b.html)
- **2H 2026 description:** a conversational agent that analyzes job role, previous goals and uploaded guidance such as strategy briefs. Managers can cascade goals and personalize them per team member. When goals are saved, the agent can identify skill gaps that could affect achievement — [SAP Community, 2H 2026 What's New (via search snippet)](https://community.sap.com/t5/human-capital-management-blog-posts-by-sap/second-half-2026-release-what-s-new-in-sap-successfactors-hcm/ba-p/14509247)

#### Goal Progress Agent (2H 2026; managers; availability to verify)
- **What it does:** tracks progress and flags risk. Managers ask Joule about goal completion and delays across their teams. SAP claims at-risk goals are caught "months earlier" — [sap.com Goal Progress Agent (via search snippet)](https://www.sap.com/latinamerica/products/hcm/goal-progress-agent.html)
- **Status:** it sits inside the Performance & Goals Assistant in 2H 2026 — [SAP Community, 2H 2026 What's New (via search snippet)](https://community.sap.com/t5/human-capital-management-blog-posts-by-sap/second-half-2026-release-what-s-new-in-sap-successfactors-hcm/ba-p/14509247). A Discovery Center listing marked the Goal Progress Agent, the Performance Intelligence Agent and an "AI-assisted succession planning health check" as Q4 2026 "FUTURE RELEASE" — [Discovery Center AI feature page (via search snippet)](https://discovery-center.cloud.sap/ai-feature/a2a77a5f-3ce0-4257-bbac-51de82b90f91/)

#### Performance & Goals Assistant (2H 2026)
- **Role:** the assistant "orchestrates specialized AI agents", including the Goal Creation and Goal Progress agents — [sap.com P&G AI use case (via search snippet)](https://www.sap.com/use-cases/joule-assistant/performance-goals-ai). One vendor describes it as creating strategically aligned goals and monitoring progress and business impact — [Veritas Prime (via search snippet)](https://veritasprime.com/sap-successfactors-2h-2026-release-whats-new/)
- **Other agents in SAP's listing (status not stated):**
  - Performance Intelligence Agent: "continuously captures and formalizes evidence of contributions".
  - Feedback Discovery Agent: captures "praise and growth areas from daily collaboration".

  Source: [sap.com listings (via search snippet)](https://www.sap.com/use-cases/joule-assistant/performance-goals-ai)
- **Performance Preparation Agent:** has its own product page; status not retrievable — [sap.com](https://www.sap.com/products/hcm/performance-preparation-agent.html). SAP's April 2026 vision deck says it helps managers deploy and develop teams "through skill heatmaps, development plans, and coaching agendas" — [SAP HR Connect deck, 2 Apr 2026](https://assets.dm.ux.sap.com/noam-sap-connect-days-na-chicago/pdfs/5_HCM%20-%20Boosting%20Learning%20and%20Talent%20with%20AI%20Agents%20with%20a%20focus%20on%20Skills-HRC%20Chicago.pdf)

#### Performance and Goals Agent (Joule agent; GA November 2025; managers)
- **What it does:** analyzes goals, activities, achievements and feedback to create conversation prompts. Through Joule it gives goal progress summaries, key accomplishments, growth focus areas and development recommendations, and accepts follow-up questions. Described as "now available" — [SAP News 2H 2025, 13 Oct 2025](https://news.sap.com/?p=237852)
- **Announcement:** announced at SuccessConnect on 7 Oct 2025 as "generally available next month", with tailored insights and personalized talking points — [SAP News](https://news.sap.com/?p=237189). Called the first SuccessFactors Joule agent, which "became generally available in November 2025" — [SAPinsider, 15 Jan 2026](https://sapinsider.org/articles/new-joule-agents-coming-to-bolster-ai-in-sap-successfactors/)

#### Performance insights: AI summary from feedback (1H 2025; all form steps from 1H 2026; managers)
- **1H 2025:** "analyzes talent data and summarizes employee's strengths, achievements, and areas for improvement" — [SAP News, 15 Apr 2025](https://news.sap.com/2025/04/sap-successfactors-1h-2025-release-new-ai-enabled-innovations/)
- **sap.com description:** managers generate review insights "based on the feedback received". The feature summarises feedback into actionable insights and connects qualitative feedback with quantitative ratings. It requires AI Units (some pages show an "Activate with AI Units" button) — [sap.com Performance insights (via search snippet)](https://www.sap.com/products/hcm/successfactors-performance-and-goals-performance-insights.html); [sap.com use case](https://www.sap.com/use-cases/generate-performance-insights-to-simplify-reviews-and-coaching)
- **1H 2026:** "New AI assisted performance insights are now available in all performance form steps". They help managers "interpret rating patterns and calibrate feedback" — [SAPinsider, 14 Apr 2026](https://sapinsider.org/articles/successfactors-1h-release-deepens-ai-across-hr-suite/)

#### 360 reviews: detailed-report insights (about 2H 2024) and sentiment analysis (1H 2025)
- **Detailed 360 report insights:** organizes a detailed 360 report into an employee summary, key points and suggestions for improvement. It requires AI Units.
- **Packaging conflict:** one regional page says it is sold only in "Joule Premium for Customer Experience"; another says "Joule Premium for Human Capital Management".

  Source: [sap.com 360 report insights (via search snippet)](https://www.sap.com/products/hcm/successfactors-performance-and-goals-insights-into-detailed-360-report.html)
- **Release timing:** Bersin's coverage of the 2H 2024 release lists "AI-assisted 360 reviews" — [Josh Bersin, 28 Oct 2024](https://joshbersin.com/2024/10/successfactors-leapfrogs-hcm-capabilities-ai-skills-talent-intelligence-and-more/)
- **Known limitation:** the "Overall Insight" button does not appear when the 360 form template has no Summary section — [KBA 3546659 (via search snippet)](https://userapps.support.sap.com/sap/support/knowledge/en/3546659)
- **Sentiment analysis (1H 2025):** "Sentiment analysis for 360-degree reviews to help employees quickly identify negative or mixed feedback" — [SAP News, Apr 2025](https://news.sap.com/2025/04/sap-successfactors-1h-2025-release-new-ai-enabled-innovations/)
- **Roadmap:** 360 reviews are listed as a future source for Growth Portfolio skill updates, labelled "Roadmap" with no date — [SAP HR Connect deck](https://assets.dm.ux.sap.com/noam-sap-connect-days-na-chicago/pdfs/5_HCM%20-%20Boosting%20Learning%20and%20Talent%20with%20AI%20Agents%20with%20a%20focus%20on%20Skills-HRC%20Chicago.pdf)

#### CPM skill inference (Premium AI; employees review, admins confirm)
- **How it works:** generative AI extracts skills from the Achievements, Activities and Feedback sections of CPM.
  - Skills that exactly match the Attributes Library appear as a "Recommended Skill" in the Growth Portfolio. "Only exact matches are shown as recommendations."
  - Unmatched skills land in Manage Talent Intelligence Hub with status INFERRED, and an admin job promotes them to CONFIRMED.
  - Skill descriptions can also be inferred.

  Source: [SAP Learning, TIH Academy](https://learning.sap.com/courses/sap-successfactors-platform-advanced-and-talent-intelligence-hub-academy/sap-business-ai-capabilities-in-talent-intelligence-hub_e6363966-c428-4f0d-9d06-6e86b73d2cc4)
- **History:** it "replaces the previously rolled-back skill inferencing feature" — [Discovery Center, CPM skill inference (via search snippet)](https://discovery-center.cloud.sap/ai-feature/0b01a305-b10b-4891-82ad-7be208aadf7b/)
- **Related non-AI change:** activity sharing between line and matrix managers in CPM was delivered in 2H 2025 — [SAP HR Connect deck](https://assets.dm.ux.sap.com/noam-sap-connect-days-na-chicago/pdfs/5_HCM%20-%20Boosting%20Learning%20and%20Talent%20with%20AI%20Agents%20with%20a%20focus%20on%20Skills-HRC%20Chicago.pdf)

#### Calibration
- **Calibration Equity Agent:** flags possible rating inconsistencies before or during calibration. It analyzes reviewer patterns and rating quality in the session and notifies the relevant direct managers.
- **Status conflict:** one SAP page says EAC-only ("currently only available for eligible customers enrolled within a corresponding Early Adoption Care (EAC) program"); another says "generally available in a phased approach".

  Sources: [sap.com (via search snippet)](https://www.sap.com/products/technology-platform/calibration-equity-agent.html); [sap.com Finland (via search snippet)](https://www.sap.com/finland/products/technology-platform/calibration-equity-agent.html)
- **SAP's vision wording:** "Surfaces performance rating inconsistencies across teams, ensuring leaders can defend decisions with data and rationale". The only other 2H 2025 calibration innovation is "Auto-activate Calibration sessions in bulk", which is not AI — [SAP HR Connect deck](https://assets.dm.ux.sap.com/noam-sap-connect-days-na-chicago/pdfs/5_HCM%20-%20Boosting%20Learning%20and%20Talent%20with%20AI%20Agents%20with%20a%20focus%20on%20Skills-HRC%20Chicago.pdf)

#### Bias and tone checks
- **Text Analyzer:** "searches for potential bias and removes harmful language". It is a sub-setting of global Assisted Writing — [SAP Learning, Succession PTO](https://learning.sap.com/courses/sap-successfactors-succession-management-project-team-orientation/exploring-ai-capabilities-for-succession-management)
- **Other tone and bias features:**
  - a "Change Tone" option in assisted writing — [SAP Learning, Learning academy](https://learning.sap.com/courses/sap-successfactors-learning-academy/using-ai-features-in-sap-successfactors-learning_d5daea71-b395-4d19-86ed-8d6aba7d4e0d)
  - 360 sentiment flags — [SAP News, Apr 2025](https://news.sap.com/2025/04/sap-successfactors-1h-2025-release-new-ai-enabled-innovations/)
  - the Calibration Equity Agent's checks for rating inconsistency (status disputed) — [sap.com](https://www.sap.com/products/technology-platform/calibration-equity-agent.html)

#### Legacy forms retirement (determines where the AI runs)
- The legacy Performance Management form experience reaches End of Maintenance on 13 Nov 2026 and is scheduled for deletion on 19 May 2028. A Universal Push is planned for 1H 2027, and the forms are replaced by the Latest Experience — [Zalaris 2H 2026 highlights](https://zalaris.com/resources/resource-library/sap-successfactors-2h-2026-release-highlights-from-hcm-modules)

#### P&G agents on SAP's vision slides only (2 Apr 2026, no dates, "not a commitment" disclaimer)
- **Feedback Intelligence Agent:** "Detects feedback in work channels and formalizes it without duplicative effort".
- **Feedback Request Agent:** "Recommends when to request feedback and who to ask, with drafts".
- **Performance Intelligence Agent:** "captures evidence not just at review time".
- **Workforce Impact Agent.**

Source: [SAP HR Connect deck](https://assets.dm.ux.sap.com/noam-sap-connect-days-na-chicago/pdfs/5_HCM%20-%20Boosting%20Learning%20and%20Talent%20with%20AI%20Agents%20with%20a%20focus%20on%20Skills-HRC%20Chicago.pdf)

### Inferences
- "SMART goals" in SuccessFactors means generative drafting. It is constrained by the goal plan's field configuration (1H 2024), and the agent (1H 2026) adds context from role, prior goals, strategy documents and CPM. No source describes a validator that scores goals users write themselves against SMART criteria. A BTP add-on could provide deterministic quality scoring of goals and checks on goal alignment.
- AI summaries exist at three levels: the form (performance insights), the 360 report, and Joule talking points (Performance and Goals Agent). No shipped GA feature analyzes rating distributions across a whole calibration session, apart from the disputed Calibration Equity Agent. This is the most obvious P&G gap for BTP (for example, rating-distribution and outlier analysis, or a narrative for calibration sessions).
- The bias controls are mostly lexical: the Text Analyzer works on text as it is written, and 360 reviews get sentiment analysis. Statistical analysis of rater bias is in the Calibration Equity Agent only.
- The URL path of the Calibration Equity Agent (/products/technology-platform/) differs from the other HCM agents (/products/hcm/). This may mean it is delivered or sold differently, for example built on BTP or Joule Studio. That is unconfirmed.
- AI features target the Latest form experience. Customers still on legacy forms have to migrate before mid-2027 to use them.

### Gaps
- The exact release of the detailed 360 report insights. Bersin implies 2H 2024; the SAP page is undated.
- GA versus EAC status, as of Nov 2026, for the Calibration Equity Agent, Goal Progress Agent, Performance Intelligence Agent, Feedback Discovery Agent and Performance Preparation Agent. The What's New Viewer and SAP Community were not accessible.
- Which languages the P&G generative features support, and whether admins can edit prompts. No source found.
- Whether AI-generated review text is labelled or audited after it is saved. Only goal fields are known to carry the "AI-enhanced content" tag.

## 2. Learning: AI recommendations, AI content creation and summarization, skills tagging, AI tutors and assistants, third-party content

### Takeaway
Most of the AI shipped in SAP SuccessFactors Learning is for admins:
- assisted writing and image generation;
- skills inference with proficiency ratings for learning items and programs;
- AI skills association for Open Content Network (OCN) items (1H 2026);
- in 2H 2026, Assisted Course Generation from a short description plus PDFs.

For learners there are skills-based personalized recommendations, Intelligent Q&A over learning content (1H 2026) and the Joule **Learning Assistant** (2H 2026). No GA native AI tutor or coach was found. Third-party content comes in through OCN. AI-authored courses come through partners such as WalkMe Learning Arc, which is targeted for December 2026.

### Cited Findings

#### AI-Assisted Writing (Learning admins; AI Units)
- **Where:** title and description fields of learning assets.
- **Options:** Enhance Writing, Change Tone, Shorter/Longer, Bulleted List, Analyze Text (bias) and Translate "into one of 46 supported languages". "Full translation capability" covers English (US), German, French, Spanish, Portuguese, Chinese (Simplified) and Japanese.
- **Licensing and review:** requires an AI Units license. The admin applies the output; there is no formal approval step.

Source: [SAP Learning, Learning academy](https://learning.sap.com/courses/sap-successfactors-learning-academy/using-ai-features-in-sap-successfactors-learning_d5daea71-b395-4d19-86ed-8d6aba7d4e0d)

#### AI-Assisted Image Generation (Learning admins; AI Units)
- **What it does:** a "Generate Image" option creates images from a text prompt for custom cards, banners, items, programs and curricula. The admin decides whether to apply the image. No limitations are stated — [SAP Learning, Learning academy](https://learning.sap.com/courses/sap-successfactors-learning-academy/using-ai-features-in-sap-successfactors-learning_d5daea71-b395-4d19-86ed-8d6aba7d4e0d)

#### AI-Assisted Skills Inference for learning items and programs, with skill ratings (admins; AI Units; delivered by 2H 2025)
- **Inputs:** titles and descriptions of the selected items or programs, up to 500 entries per request.
- **Outputs:** skill names, descriptions and suggested proficiency ratings aligned to the Attributes Library. Results appear on the "Assisted Skills Inference" page.
- **Timing and retention:** inference takes up to about an hour. Requests are kept for up to six months and cannot be deleted manually.
- **Mandatory human review:** the admin toggles skills off, adjusts ratings and can add up to 20 attributes by hand. Once an entry is marked Reviewed, the step "cannot be reverted".
- **Limitations:** results depend on clear titles and descriptions. Ratings may be blank if assisted rating is off or the text is unclear. A "Not Applicable" status means no skills were inferred.

  Source: [SAP Learning, Learning academy](https://learning.sap.com/courses/sap-successfactors-learning-academy/using-ai-features-in-sap-successfactors-learning_d5daea71-b395-4d19-86ed-8d6aba7d4e0d)
- **Delivery date:** SAP lists "Learning skills inference" in the "Skills Intelligence" bundle, "Delivered 2H 2025", marked "Premium AI required" — [SAP HR Connect deck](https://assets.dm.ux.sap.com/noam-sap-connect-days-na-chicago/pdfs/5_HCM%20-%20Boosting%20Learning%20and%20Talent%20with%20AI%20Agents%20with%20a%20focus%20on%20Skills-HRC%20Chicago.pdf). The admin course also lists "Assisted Skills Inference for Learning" and "Assisted Image Generation" — [SAP Learning, Learning administration (via search snippet)](https://learning.sap.com/courses/sap-successfactors-learning-administration/enabling-ai-services-for-sap-successfactors-learning)

#### AI-Assisted Proficiency Ratings for inferred skills (1H 2026)
- **What it does:** generative AI suggests "a rating aligned with the Talent Intelligence Hub (TIH) rating scale".
- **Review:** skills not already in the TIH library must be verified by a TIH admin before they can be tagged for Learning.
- **Cost:** AI Units are consumed when skills are inferred, even if nobody reviews them afterwards.

Sources: [Nagesh Polu, 16 Sep 2026, citing KBA 3735668](https://www.nageshpolu.com/2026/09/managing-sap-successfactors-learning-1h.html); [KBA 3735668](https://userapps.support.sap.com/sap/support/knowledge/en/3735668)

#### AI-Assisted Skills Association for Open Content Network items (1H 2026)
- **What it does:** associates relevant skills with OCN items "based on the predefined skills provided by the OCN providers". Some regional pages carry a notice that the offering is not available in every country — [sap.com OCN skills inference (via search snippet)](https://www.sap.com/products/hcm/successfactors-learning-skills-inference-for-open-content-network.html)
- **Limitation:** it applies only to courses sent after the feature is enabled. It does not retroactively tag existing OCN items — [Nagesh Polu](https://www.nageshpolu.com/2026/09/managing-sap-successfactors-learning-1h.html)

#### Assisted Course Generation (2H 2026; Learning admins)
- **What it does:** drafts course details, task checklists or both from a short description and an item classification. Admins can upload supporting PDFs of up to 10 MB, then review and save. Admins remain "responsible for reviewing the final material". Status and licensing were not stated — [Zalaris 2H 2026](https://zalaris.com/resources/resource-library/sap-successfactors-2h-2026-release-highlights-from-hcm-modules)
- **Related:** a live SAP Learning session is titled "Using AI to Enhance Item Creation in SAP SuccessFactors Learning". Only the title is known — [SAP Learning live session](https://learning.sap.com/live-sessions/using-ai-to-enhance-item-creation-in-sap-successfactors-learning)

#### Personalized and skills-based learning recommendations (learners)
- **What it does:** AI-driven recommendations based on skills and role. "The system analyzes profile data and learning activity to surface relevant courses and content."
- **Licensing conflict:** most regional pages say "AI Units are not currently required" (subject to change); the Lithuanian page says they are required.

  Source: [sap.com personalized learning recommendations (via search snippet)](https://www.sap.com/westbalkans/products/hcm/successfactors-learning-personalized-learning-recommendations.html)
- **Skills source:** skills in Learning come from TIH ("use the skills from the Talent Intelligence Hub within Learning") — [sap.com Learning features (via search snippet)](https://www.sap.com/products/hcm/corporate-lms/features.html)
- **Related, not labelled AI:**
  - 1H 2025 "skills-focused learning", a curated and filterable list for upskilling — [SAP News, Apr 2025](https://news.sap.com/2025/04/sap-successfactors-1h-2025-release-new-ai-enabled-innovations/)
  - 2H 2025 "Skills-based learning opportunities" shown in context of development goals — [SAP HR Connect deck](https://assets.dm.ux.sap.com/noam-sap-connect-days-na-chicago/pdfs/5_HCM%20-%20Boosting%20Learning%20and%20Talent%20with%20AI%20Agents%20with%20a%20focus%20on%20Skills-HRC%20Chicago.pdf)
  - the Growth Portfolio "Advance My Proficiency" learning suggestions — [SAP Learning, Growth Portfolio](https://learning.sap.com/courses/sap-successfactors-platform-advanced-and-talent-intelligence-hub-academy/describing-the-growth-portfolio_fddc687e-67a1-4fb5-ab6b-f9033e925687)

#### Intelligent Q&A in Learning (1H 2026; employees)
- **What it does:** "instant, context-aware answers drawn from the organization's learning content" with links and resources. Status and licensing were not stated — [SAP News 1H 2026, Bianka Woelke, 13 Apr 2026](https://news.sap.com/2026/04/sap-successfactors-1h-2026-release/). It was listed alongside a new "Learning Compliance Agent" as a 1H 2026 highlight — [SAP asset, Learning 1H 2026 (via search snippet)](https://www.sap.com/assetdetail/2026/05/9e15a7ca-507f-0010-bca6-c68f7e60039b.html)

#### Learning Compliance Agent, Learning Skills Agent, dynamic learning journeys
- **Discovery Center status:** the Learning Skills Agent is "DELIVERED". The Learning Compliance Agent and a "Dynamic and personalized SAP Learning Journey" are Q4 2026 "FUTURE RELEASE". This conflicts with the 1H 2026 highlight for the Compliance Agent — [Discovery Center (via search snippet)](https://discovery-center.cloud.sap/ai-feature/a2a77a5f-3ce0-4257-bbac-51de82b90f91/)
- **SAP's vision description of the Compliance Agent:** "Monitors regulations, tracks individual compliance, auto-enrolls users, manages prerequisites, sends proactive alerts" — [SAP HR Connect deck](https://assets.dm.ux.sap.com/noam-sap-connect-days-na-chicago/pdfs/5_HCM%20-%20Boosting%20Learning%20and%20Talent%20with%20AI%20Agents%20with%20a%20focus%20on%20Skills-HRC%20Chicago.pdf)

#### Learning Assistant (Joule; 2H 2026; employees, managers, admins)
- **What it does:** combines compliance monitoring, upskilling and development. It flags compliance deadlines, identifies skill gaps and recommends targeted learning. Status and licensing were not stated — [SAP News 2H 2026](https://news.sap.com/2026/10/sap-successfactors-2h-2026-release/)
- **Further detail:** "proactive compliance monitoring, assignment creation, learning journeys, and skills-based recommendations" — [Expertum, 4 Nov 2026](https://expertum.net/sap-successfactors-2h-2026-release/)

#### Workforce Upskilling Assistant (announced at SAP Sapphire, 14 May 2026)
- **What it does:** "delivers personalized, AI-driven learning directly where work happens". It orchestrates Joule agents for content creation, adaptive micro-learning and reinforcement, and helps leaders find critical skill gaps, for example in AI skills. Status and licensing were not stated — [SAP News, Dan Beck](https://news.sap.com/2026/05/sap-successfactors-innovations-new-era-autonomous-hcm/)
- **Vision agents (no dates):** Strategic Learning Agent, Journey Learning Agent, and Knowledge Management Agent ("identifying and retiring outdated materials") — [SAP HR Connect deck](https://assets.dm.ux.sap.com/noam-sap-connect-days-na-chicago/pdfs/5_HCM%20-%20Boosting%20Learning%20and%20Talent%20with%20AI%20Agents%20with%20a%20focus%20on%20Skills-HRC%20Chicago.pdf)

#### Joule and agent licensing in Learning
- "Agentic AI use cases utilizing Joule are classified as Premium AI features and require AI units as defined for those specific functions" — [Nagesh Polu, citing KBA 3735668](https://www.nageshpolu.com/2026/09/managing-sap-successfactors-learning-1h.html)
- "Ensure the availability of an AI Units license to access AI features in SAP SuccessFactors Learning" — [SAP Learning, Learning administration (via search snippet)](https://learning.sap.com/courses/sap-successfactors-learning-administration/enabling-ai-services-for-sap-successfactors-learning)

#### Third-party content and partner AI
- **OCN:** learners access and track content from OCN providers inside SF Learning — [sap.com Learning features (via search snippet)](https://www.sap.com/products/hcm/corporate-lms/features.html)
- **WalkMe Learning Arc (partner, not native):** "authors build a course with AI and send it to SAP SuccessFactors Learning in one click". The first step was "available in Q4 2026" and GA was targeted for December 2026 — [WalkMe blog (via search snippet)](https://www.walkme.com/blog/learningarc-sap-successfactors/)
- **Partner apps on SAP Store:** for example DeepHow's AI training and natural-language Q&A — [sap.com partner page (via search snippet)](https://www.sap.com/mena/products/hcm/partners/deephow-corp-deephow.html)
- **Roadmap:** an "AI-assisted Manager Dashboard for Learning" is listed under "2H 2026 & Beyond" on an SAP roadmap slide dated "As of August 2025". The slide was surfaced only by a search snippet and could not be opened — [search-surfaced document (unverified)](https://www.ahkungarn.hu/hu/content/download/709160/12073169?version=3)

### Inferences
- Native Learning AI focuses on admin productivity (metadata, images, skills tagging, course drafts) and on matching (recommendations, compliance). No GA tutor, coach or Socratic assistant, and no summarizer of learning content, was found. Intelligent Q&A is the closest feature. A RAG tutor on BTP over SuccessFactors Learning and OCN content is a plausible gap to fill.
- Skills tagging is batch-based and admin-reviewed: 500 entries per request, irreversible once reviewed, and AI Units charged at inference. OCN tagging is not retroactive. Customers with large catalogues may want a BTP pipeline for bulk tagging or re-tagging and quality assurance.
- The status of the Learning Compliance Agent is inconsistent across SAP sources: a 1H 2026 highlight in one place, a Q4 2026 future release in another. Treat it as not yet GA until it is verified in a tenant.

### Gaps
- The release dates for Learning AI-assisted writing and image generation. They appear to predate 2H 2025, but no dated source was found.
- Whether Intelligent Q&A and the Learning Assistant need AI Units, and their language and data-center scope.
- Whether learning recommendations use generative or classic ML models, and whether admins can tune them.
- How OCN providers such as LinkedIn Learning, Coursera and Udemy feed skills metadata. Only "predefined skills provided by the OCN providers" is documented.

## 3. Succession & Development, Career and Talent Development, Opportunity Marketplace: AI career paths, AI development goals and plans, successor recommendations, gig and mentor matching, internal mobility

### Takeaway
Since 2H 2024, Succession & Development and Opportunity Marketplace (OMP) are sold together as **Career and Talent Development**. The AI shipped in this bundle:
- AI-assisted Career Insights and Development Goal creation (2H 2024);
- generative Successor Insights (1H 2025);
- skills-based Successor Recommendations (2H 2025);
- AI writing and skill recommendations for OMP assignments.

The Joule agent layer is newer:
- the Career Development Agent (1H 2026, EAC per SAP's product page);
- the Development Goal Creation Agent (1H 2026, not GA when the 1H 2026 course content was written);
- the Career and Talent Development Assistant with a Talent Scouting Agent (2H 2026);
- the Succession Planning Agent, still planned (health check listed for Q4 2026).

Mentoring, assignment and job matching in OMP are documented as **"non-intelligent"** recommendations. Only customers with "Intelligent Recommendations" get machine-learning matching.

### Cited Findings

#### Bundle and context
- Career and Talent Development brings "together the functionality of the SAP SuccessFactors Succession & Development and SAP SuccessFactors Opportunity Marketplace solutions" — [SAP Community topic page](https://pages.community.sap.com/topics/successfactors/products/career-talent-development). Since the 2H 2024 release, OMP has been part of this bundle — [SAP Learning, OMP (via search snippet)](https://learning.sap.com/courses/sap-successfactors-platform-administration/describing-the-opportunity-marketplace). Bersin reported the launch and "AI-assisted career insights based on skills and aspirations" in October 2024 — [Josh Bersin, Oct 2024](https://joshbersin.com/2024/10/successfactors-leapfrogs-hcm-capabilities-ai-skills-talent-intelligence-and-more/)
- **New Career Development Experience (delivered 2H 2024):** a guided experience starting in the Growth Portfolio, "supported by AI". It includes visual career exploration, "AI-assisted Career Insights and Development Goal creation", recommendations for experiential and development opportunities, and Team Development Insights. Enhanced Team Development Insights, with progression activities per skill, were delivered in 2H 2025 — [SAP HR Connect deck](https://assets.dm.ux.sap.com/noam-sap-connect-days-na-chicago/pdfs/5_HCM%20-%20Boosting%20Learning%20and%20Talent%20with%20AI%20Agents%20with%20a%20focus%20on%20Skills-HRC%20Chicago.pdf)

#### Assisted Career Insights (GA since 2H 2024; employees)
- **What it does:** "insights into current and target roles, including suggested areas for improvement".
- **Setup:** AI Services Administration → Talent → Assisted Career Insights. Prerequisites are Latest Goal Management, an SAP AI Units license and the AI Services Administration RBP permission.

  Source: [SAP Learning, CDP PTO](https://learning.sap.com/courses/sap-successfactors-career-development-planning-and-mentoring-project-team-orientation/configuring-ai-capabilities-for-development-goal-management_dd359034-b37c-441f-b4d4-4fa07e007ad5)
- **Packaging conflict:** the Netherlands page says it can only be bought within "Joule Premium for Customer Experience"; the Bulgaria page says "Joule Premium for Human Capital Management" — [sap.com NL (via search snippet)](https://www.sap.com/netherlands/products/hcm/successfactors-career-and-talent-development-career-insights.html); [sap.com BG (via search snippet)](https://www.sap.com/bulgaria/products/hcm/successfactors-career-and-talent-development-career-insights.html)

#### Assisted Development Goals (GA; employees) and Development Goal Creation Agent (1H 2026)
- **Assisted Development Goals:** AI Services Administration → Talent → Assisted Development Goals, "create detailed development goals with Generative AI". Requires AI Units.
- **Development Goal Creation Agent:** creates personal development goals from the employee's description. If the user edits the input and regenerates, they can "compare the original and AI-generated versions and choose which to use". It was "planned but not yet generally available" when the 1H 2026 course content was written.

  Sources: [SAP Learning, CDP PTO](https://learning.sap.com/courses/sap-successfactors-career-development-planning-and-mentoring-project-team-orientation/configuring-ai-capabilities-for-development-goal-management_dd359034-b37c-441f-b4d4-4fa07e007ad5); [sap.com Development Goal Creation Agent (via search snippet)](https://www.sap.com/sk/products/hcm/development-goal-creation-agent.html)
- **Earlier origin:** 1H 2024 generative goal creation already covered "personal performance and development goals" — [SAP Community 1H 2024 (via search snippet)](https://blogs.sap.com/t5/human-capital-management-blogs-by-members/1h-2024-release-highlights-of-successfactors-performance-and-goals/ba-p/13677544)

#### Career Development Agent (1H 2026 release highlight; EAC per product page; employees)
- **What it does:** "identifies skill gaps, highlights strengths, and recommends relevant role transitions". It assembles development plans for target roles and "highlights career paths".
- **Status:** "currently only available for eligible customers enrolled within a corresponding Early Adoption Care (EAC) program".
- **Licensing:** Joule is included "up to an annual allocation of Joule messages", after which an AI Units license is required.

  Sources: [sap.com Career Development Agent (via search snippet)](https://www.sap.com/portugal/products/hcm/career-development-agent.html); [SAP asset, 1H 2026 Career Development Agent](https://www.sap.com/assetdetail/2026/04/ecd2572d-4b7f-0010-bca6-c68f7e60039b.html)
- **Training content:** the course says the agent was "planned but not yet generally available" at the 1H 2026 release — [SAP Learning, CDP PTO](https://learning.sap.com/courses/sap-successfactors-career-development-planning-and-mentoring-project-team-orientation/configuring-ai-capabilities-for-development-goal-management_dd359034-b37c-441f-b4d4-4fa07e007ad5)
- **Naming history:** a "Career and Talent Development Agent" that "automates succession planning and helps managers identify and develop future leaders" was announced on 7 Oct 2025 for 1H 2026 — [SAP News](https://news.sap.com/?p=237189). It was expected to reach GA in May 2026 — [SAPinsider, Jan 2026](https://sapinsider.org/articles/new-joule-agents-coming-to-bolster-ai-in-sap-successfactors/). The name has shifted across SAP sources.

#### Career and Talent Development Assistant and Talent Scouting Agent (2H 2026)
- **Assistant:** helps employees "close skill gaps, build personalized development plans, and set goals". For leaders it offers "conversational talent discovery through Joule", which surfaces internal candidates, successors and experts and "explains what shaped each result" — [SAP News 2H 2026, 12 Oct 2026](https://news.sap.com/2026/10/sap-successfactors-2h-2026-release/)
- **Orchestration:** the assistant runs the Career Development Agent, the Development Goal Creation Agent and **custom agents** — [sap.com CTD AI use case (via search snippet)](https://www.sap.com/use-cases/joule-assistant/career-talent-development-ai)
- **Talent Scouting Agent:** for HRBPs, succession planners and managers. It searches SuccessFactors by "role, department, location, verified skills, experience, performance, language skills, and career aspirations" — [SAP Community 2H 2026 CTD post (via search snippet)](https://community.sap.com/t5/human-capital-management-blog-posts-by-sap/2h2026-talent-that-moves-with-the-business-agentic-ai-for-career-amp-talent/ba-p/14515811). It matches "people to opportunities through search and conversational discovery" — [sap.com AU (via search snippet)](https://www.sap.com/australia/use-cases/joule-assistant/career-talent-development-ai)
- **Availability caveat:** several 2H 2026 assistants and agents "are offered through restricted availability or are planned for later in 2026" — [Veritas Prime (via search snippet)](https://veritasprime.com/sap-successfactors-2h-2026-release-whats-new/)

#### Successor insights and recommendations (succession planners; AI Units)
- **Assisted Successor Insights (delivered 1H 2025):** generative summaries and comparisons of all nominated successors for a position, covering experience and progression, performance, achievements, skills, strengths and growth areas — [SAP HR Connect deck](https://assets.dm.ux.sap.com/noam-sap-connect-days-na-chicago/pdfs/5_HCM%20-%20Boosting%20Learning%20and%20Talent%20with%20AI%20Agents%20with%20a%20focus%20on%20Skills-HRC%20Chicago.pdf). Setup: AI Services Administration → Talent → Assisted Successor Insights, with an SAP AI Units license — [SAP Learning, Succession PTO](https://learning.sap.com/courses/sap-successfactors-succession-management-project-team-orientation/exploring-ai-capabilities-for-succession-management)
- **Assisted Successor Recommendations:** AI-suggested successors based on Job Profile Builder, TIH and Employee Central data. Setup: AI Services Administration → Talent → Assisted Successor Recommendations, with AI Units — [SAP Learning, Succession PTO](https://learning.sap.com/courses/sap-successfactors-succession-management-project-team-orientation/exploring-ai-capabilities-for-succession-management)
  - SAP says the feature uses "skills, competencies, and experience" to "eliminate subjective biases" and to find nominees who would otherwise be overlooked.
  - It claims a 50% cut in HR time on successor analysis.
  - The page says it is sold only in "Joule Premium for Customer Experience", which may be a labelling error.

  Source: [sap.com successor recommendation (via search snippet)](https://www.sap.com/products/hcm/successfactors-succession-development-successor-recommendation.html)
- **2H 2025 enhancement:** skills-based successor recommendations analyze "skills, proficiency levels, and internal work experience" in Growth Portfolios — [SAP News 2H 2025](https://news.sap.com/?p=237852)

#### Succession Planning Agent (planned; Q4 2026 health check)
- **Planned features:**
  - "Assess succession plan health and prioritize at-risk positions";
  - one-click nominations;
  - summaries of action items for succession gaps;
  - "Identify positions with pending nomination approvals".

  It "was planned but not yet generally available" at 1H 2026 — [SAP Learning, Succession PTO](https://learning.sap.com/courses/sap-successfactors-succession-management-project-team-orientation/exploring-ai-capabilities-for-succession-management)
- **Discovery Center:** "AI-assisted succession planning health check" is a Q4 2026 FUTURE RELEASE — [Discovery Center (via search snippet)](https://discovery-center.cloud.sap/ai-feature/a2a77a5f-3ce0-4257-bbac-51de82b90f91/)
- **Vision:** a Succession Agent that "Predicts leadership gaps 6-12 months out, scores readiness, prescribes developmental rotations" — [SAP HR Connect deck](https://assets.dm.ux.sap.com/noam-sap-connect-days-na-chicago/pdfs/5_HCM%20-%20Boosting%20Learning%20and%20Talent%20with%20AI%20Agents%20with%20a%20focus%20on%20Skills-HRC%20Chicago.pdf)
- **Existing Joule use cases for Succession:** navigation to Position Tile, Talent Search, Succession Org Chart, Lineage Chart and matrix grid reports, and "review a pending talent pool nominee". Joule follows its own release cycle (KBA 3604540) — [SAP Learning, Succession PTO](https://learning.sap.com/courses/sap-successfactors-succession-management-project-team-orientation/exploring-ai-capabilities-for-succession-management)

#### Opportunity Marketplace: gigs, mentoring, learning
- **Recommendation engine (2023):** OMP "harnesses the power of SAP Business AI as its recommendation engine". As of 2H 2023 it had six recommendation types, including Mentor and Assignments — [SAP blog, 30 Sep 2023 (via search snippet)](https://blogs.sap.com/2023/09/30/sap-successfactors-opportunity-marketplace-sap-business-ai-powered-recommendation/)
- **Marketing scope:** AI-generated personalized recommendations for "formal, informal, and experiential learning", mentors, temporary assignments, job postings and dynamic teams — [sap.com OMP (via search snippet)](https://www.sap.com/hk/products/hcm/opportunity-marketplace.html)
- **Important nuance:** "only customers with Intelligent Recommendations (machine learning) get ML-based opportunities". Assignments, open jobs and mentoring are described as "non-intelligent" recommendations. Marking an attribute "I'm passionate about" influences matching — [SAP Learning, Growth Portfolio](https://learning.sap.com/courses/sap-successfactors-platform-advanced-and-talent-intelligence-hub-academy/describing-the-growth-portfolio_fddc687e-67a1-4fb5-ab6b-f9033e925687)
- **Licensing conflict for personalized opportunity recommendations:** some pages say "AI Units are not currently required"; others say "included with Joule Base at no additional cost. A subscription to Joule Base is required" — [sap.com (via search snippet)](https://www.sap.com/products/hcm/successfactors-career-and-talent-development-personalized-opportunities-recommendation.html); [sap.com ES (via search snippet)](https://www.sap.com/spain/products/hcm/successfactors-career-and-talent-development-personalized-opportunities-recommendations.html)
- **Assisted OMP Assignments (AI Units):** AI writing for assignment descriptions when owners create or edit them, and for applicants' comments when they apply — [SAP Learning, CDP PTO](https://learning.sap.com/courses/sap-successfactors-career-development-planning-and-mentoring-project-team-orientation/configuring-ai-capabilities-for-development-goal-management_dd359034-b37c-441f-b4d4-4fa07e007ad5)
- **Assisted Skill Recommendation for OMP Assignments (AI Units):** suggests skills to owners and co-owners. "Only skills are recommended"; other attribute types are added manually. Requires TIH and the Growth Portfolio — [SAP Learning, TIH Academy](https://learning.sap.com/courses/sap-successfactors-platform-advanced-and-talent-intelligence-hub-academy/sap-business-ai-capabilities-in-talent-intelligence-hub_e6363966-c428-4f0d-9d06-6e86b73d2cc4)
- **Mentoring:** supports supervised matching, unsupervised matching and open enrollment. Matching uses characteristics such as aspirations, motivations and work styles — [TechTarget (via search snippet)](https://www.techtarget.com/enterprise-software/feature/Overview-of-SuccessFactors-Opportunity-Marketplace?amp=1). The 2H 2024 Feature Scope Description describes "mentoring recommendations" that match employees with programs and mentors — [SAP FSD, CTD 2H 2024 (via search snippet)](https://assets.cdn.sap.com/agreements/product-policy/css/service-specifications/sap-successfactors-career-and-talent-development-2h-2024-english-v11-2024.pdf). Joule covers mentor approvals and accept/decline of mentoring requests — [SAP Learning, CDP PTO](https://learning.sap.com/courses/sap-successfactors-career-development-planning-and-mentoring-project-team-orientation/configuring-ai-capabilities-for-development-goal-management_dd359034-b37c-441f-b4d4-4fa07e007ad5)
- **Joule use cases for development and OMP:**
  - view development goals;
  - edit development goals — only status and completion percentage ("the only two supported fields");
  - add comments;
  - OMP approvals of offers, applications and publishing.

  "More use cases are added monthly" — [SAP Learning, CDP PTO](https://learning.sap.com/courses/sap-successfactors-career-development-planning-and-mentoring-project-team-orientation/configuring-ai-capabilities-for-development-goal-management_dd359034-b37c-441f-b4d4-4fa07e007ad5)

#### Internal mobility and career paths
- **Role recommendations:** these follow the "Suggested Roles" tool algorithm or Career Explorer — [SAP Learning, Growth Portfolio](https://learning.sap.com/courses/sap-successfactors-platform-advanced-and-talent-intelligence-hub-academy/describing-the-growth-portfolio_fddc687e-67a1-4fb5-ab6b-f9033e925687)
- **1H 2026:** "AI uses the Talent Intelligence Hub to match employee skills with internal opportunities" and proposes development goals aligned with role requirements — [SAPinsider, Apr 2026](https://sapinsider.org/articles/successfactors-1h-release-deepens-ai-across-hr-suite/)
- **Roadmap:** "AI-assisted Career Paths" is listed under "2H 2026 & Beyond" on an August 2025 SAP roadmap slide. This is unverified, surfaced by a search snippet only — [search-surfaced document](https://www.ahkungarn.hu/hu/content/download/709160/12073169?version=3)
- **Vision:** a Talent Scout Agent described as an "Always-on internal talent marketplace — matches people to roles, projects, and gigs based on skills, not politics". A Career Development Agent "Creates personalized career paths, adjacent roles, mentors & gigs" — [SAP HR Connect deck](https://assets.dm.ux.sap.com/noam-sap-connect-days-na-chicago/pdfs/5_HCM%20-%20Boosting%20Learning%20and%20Talent%20with%20AI%20Agents%20with%20a%20focus%20on%20Skills-HRC%20Chicago.pdf)

### Inferences
- Mentor and gig matching is the weakest AI area. SAP's own training calls mentoring, assignment and job recommendations "non-intelligent", and ML matching depends on a separate "Intelligent Recommendations" capability. A BTP matching service using embeddings over Growth Portfolio data, aspirations and availability could fill this gap. The Talent Scouting Agent (2H 2026, possibly restricted) is SAP's answer for search, not for proactive two-sided matching.
- Agentic career and succession capabilities were still EAC, planned or restricted for most of 2026. Customers who need them now would build them on BTP or Joule Studio. SAP's CTD Assistant explicitly runs "custom agents", which is a sanctioned extension point.
- Joule's write actions on development goals are narrow (status and percentage only). Richer conversational editing is a gap.

### Gaps
- Whether the Career Development Agent and Talent Scouting Agent reached GA in 2H 2026, and in which data centers.
- How successor recommendations rank and weight candidates. Neither the training nor the marketing pages describe the algorithm or explainability beyond "explains what shaped each result" (2H 2026).
- Whether "Intelligent Recommendations" is still a separate entitlement in 2026.

## 4. Compensation & Variable Pay: is there any AI?

### Takeaway
Native compensation AI is thin. Three items exist:
- the **Compensation Guidance Agent**, an EAC-only agent for merit, promotion and off-cycle recommendations with policy validation and audit-ready rationale;
- Employee Central's generative **Person Insights for Compensation Discussions**;
- in 2H 2026, an HR Operations Assistant capability that supports managers' compensation decisions.

No AI was found in Variable Pay. Guidelines and statements remain rule-based. Pay-equity work sits in People Intelligence analytics in SAP Business Data Cloud (BDC).

### Cited Findings
- **Compensation Guidance Agent (EAC; managers):**
  - "Currently only available for eligible customers enrolled within a corresponding Early Adoption Care (EAC) program" — [sap.com PT (via search snippet)](https://www.sap.com/portugal/products/hcm/compensation-guidance-agent.html)
  - It automates data collection across Employee Central, Performance Management and the Growth Portfolio, and adds "policy validation and audit-ready rationale". Managers ask in natural language about merit increases, promotion adjustments and off-cycle changes — [sap.com (via search snippet)](https://www.sap.com/products/hcm/compensation-guidance-agent.html)
  - It weighs salary, job details, performance, skills, competencies and tenure, and suggests recommendations with explanations — [sap.com GR (via search snippet)](https://www.sap.com/greece/products/hcm/compensation-guidance-agent.html)
  - Pricing is consumption-based in AI Units and requires a base product — [sap.com (via search snippet)](https://www.sap.com/greece/products/hcm/compensation-guidance-agent.html)
  - No GA date was found.
- **Person Insights for Compensation Discussions (Employee Central; generative AI; managers):**
  - It gives "a complete, real-time view of employee compensation". Vendor claims are an 89% cut in managers' preparation time and a 10% cut in compensation-related attrition — [sap.com (via search snippet)](https://www.sap.com/products/hcm/successfactors-employee-central-person-insights-for-compensation-discussions.html)
  - The Slovenia page says it "can only be bought as part of the package Joule Premium for Human Capital Management" — [sap.com SI (via search snippet)](https://www.sap.com/slovenia/products/hcm/successfactors-employee-central-person-insights-for-compensation-discussions.html)
  - The Canada page says "this solution isn't available in your country or region" — [sap.com CA (via search snippet)](https://www.sap.com/canada/products/hcm/successfactors-employee-central-person-insights-for-compensation-discussions.html)
- **"Compensation insights" as Embedded AI:** SAP Learning lists "compensation insights" among Embedded AI examples, the Base AI tier that needs no AI Units. This sits in tension with the Premium packaging above — [SAP Learning, Business AI scope](https://learning.sap.com/courses/exploring-joule-and-ai-agents-in-sap-successfactors/discovering-sap-business-ai-scope-in-sap-successfactors_f5c8def6-09ae-496f-8ed2-8d6c91231df3)
- **2H 2026:** the HR Operations Assistant "supports managers in making compensation decisions that are more consistent and defensible". It is not presented as a Compensation module feature — [Expertum](https://expertum.net/sap-successfactors-2h-2026-release/)
- **Pay transparency (not labelled AI):** 1H 2026 adds pay transparency insights in the People Intelligence package in SAP BDC. It analyzes compensation patterns and possible pay gaps, including against EU pay transparency rules — [SAP News 1H 2026](https://news.sap.com/2026/04/sap-successfactors-1h-2026-release/). The People Intelligence Agent, a natural-language analytics agent in BDC with compensation, retention and skills use cases, was expected to reach GA in May 2026 — [SAPinsider, Jan 2026](https://sapinsider.org/articles/new-joule-agents-coming-to-bolster-ai-in-sap-successfactors/)
- **Variable Pay:** the 1H 2026 changes are incremental and rule-based: If-then conditions in Basis Calculation Equation templates, and up to five business goal plans per plan. No AI was found — [SAP Learning, Variable Pay 1H 2026 (via search snippet)](https://learning.sap.com/courses/sap-successfactors-variable-pay/reviewing-the-new-enhancements-and-features-in-the-2h-2023-release_e209bebc-ae5c-46b5-a471-184e6faeab18-1-1-1)
- **Guidelines:** guidelines remain driven by rating, compa-ratio, position in range, job level or pay grade. This is configuration, not AI — [SAP FSD, Compensation 2025 (via search snippet)](https://assets.cdn.sap.com/agreements/product-policy/css/service-specifications/feature-scope-description-for-sap-successfactors-compensation-english-v10-2025.pdf)
- **Historical:** Bersin's 2H 2024 coverage listed "pay-inequity evaluation" among new AI use cases without naming the product — [Josh Bersin, Oct 2024](https://joshbersin.com/2024/10/successfactors-leapfrogs-hcm-capabilities-ai-skills-talent-intelligence-and-more/)

### Inferences
- These are open gaps suited to BTP:
  - AI-written compensation statements and explanation letters;
  - variable pay and bonus simulation narratives;
  - suggestions for guideline matrices;
  - in-worksheet anomaly detection, such as outlier increases or equity risk per manager.

  The only native recommendation engine, the Compensation Guidance Agent, is EAC-only.
- Pay-equity analytics lives in BDC People Intelligence, a separate licence, not in the compensation worksheet. Customers without BDC have no native pay-equity AI.

### Gaps
- The GA timeline for the Compensation Guidance Agent and whether it supports Variable Pay. Not found.
- Whether any AI is embedded in the compensation worksheet UI itself. No evidence found.

## 5. Talent Intelligence Hub, skills inference, skills ontology, Job Profile Builder and the skills-based organization: how inference works, which ontology, how skills are validated and flow, and what was announced in 2025–2026

### Takeaway
TIH is SAP's skills foundation: the Attributes Library, Growth Portfolio, Skills Governance and the Talent Intelligence Foundation (formerly "Skills Ontology"). Its AI is almost entirely **Premium AI (AI Units)**:
- skills standardization;
- skills architecture creation, which extracts skills from Job Profile Builder (JPB) profiles and requisitions;
- inference from CPM, learning content, OMP assignments, resumes and recruiting;
- proficiency inference (1H 2026).

Every inferred skill enters as INFERRED and an admin confirms it, or the employee accepts it. SAP's taxonomy is described only as the "SAP SuccessFactors universal skills taxonomy" or "SAP Taxonomy". A third-party claim says it was built from Lightcast, O*NET, ESCO and LinkUp; this is unverified. SAP opened TIH to partner vendors such as Lightcast, Korn Ferry, TechWolf and Degreed in 2024. The 2025–2026 skills-based organization push brought:
- the 2H 2025 "Skills Intelligence" bundle;
- Skills Governance switched on by default in 1H 2026;
- a Skills Governance Agent in 2H 2026;
- Skills Evidence and Skill & Job Architecture agents planned for "2H 2026+".

### Cited Findings

#### AI capabilities in TIH (all require "An SAP AI Units license", per [SAP Learning, TIH Academy](https://learning.sap.com/courses/sap-successfactors-platform-advanced-and-talent-intelligence-hub-academy/sap-business-ai-capabilities-in-talent-intelligence-hub_e6363966-c428-4f0d-9d06-6e86b73d2cc4))
- **AI-Assisted Skills Standardization (admins):**
  - Proposes standardized names "based on the Skills Taxonomy". It outputs a SkillStandardizationExport.csv with a PROPOSED_NAME column, which the admin applies through Integration Center or Skills Governance.
  - Setting: "Assisted Skills Standardization". Job: "TIH Skills Standardization".
  - "Skills Governance processes a maximum of 20 skills at a time."

  Source: [SAP Learning, TIH Academy](https://learning.sap.com/courses/sap-successfactors-platform-advanced-and-talent-intelligence-hub-academy/sap-business-ai-capabilities-in-talent-intelligence-hub_e6363966-c428-4f0d-9d06-6e86b73d2cc4). It became GA after an early-adoption phase around 2H 2025 — [SAP Community TIH 2H 2025 (via search snippet)](https://community.sap.com/t5/human-capital-management-blog-posts-by-members/stay-current-with-sap-successfactors-talent-intelligence-hub-2h-2025/ba-p/14240987); [Discovery Center, skills standardization](https://discovery-center.cloud.sap/ai-feature/a2a77a5f-3ce0-4257-bbac-51de82b90f91/)
- **AI-Assisted Skills Architecture Creation (JPB; admins):**
  - Extracts skills from the descriptions in JPB job profiles and job requisitions into the Attributes Library as INFERRED. Admins review them in Manage TIH, then run "Update Inferred Skills to Confirmed".
  - Settings: "Assisted Skills Architecture Creation" and "Allow Skills Extraction from Job Profiles and Requisitions", plus an Optional Upgrade in Upgrade Center.
  - The extraction job name differs within SAP's own page ("TIH-SkillExtractionJob" vs "TIH-SkillsExtractorJob"). If the job fails, inferred skills from Recruiting and JPB are ignored.

  Source: [SAP Learning, TIH Academy](https://learning.sap.com/courses/sap-successfactors-platform-advanced-and-talent-intelligence-hub-academy/sap-business-ai-capabilities-in-talent-intelligence-hub_e6363966-c428-4f0d-9d06-6e86b73d2cc4)
  - SAP's marketing claims a 90% cut in HR time to build a skills architecture. One page says the feature is sold only in "Joule Premium for Customer Experience", which looks like a labelling inconsistency — [sap.com UK (via search snippet)](https://www.sap.com/uk/products/hcm/successfactors-solutions-skills-architecture-creation.html); [Discovery Center](https://discovery-center.cloud.sap/ai-feature/4fb112d7-8daf-4a5f-9a7c-d132c129b193/)
- **AI-Assisted Skill Recommendations from CPM:** covered in §1 (exact match only; INFERRED → CONFIRMED). Assignment skill recommendations are covered in §3 (skills only).
- **AI-Assisted Skill Identification from Resume (employees; delivered 2H 2025):**
  - Compares résumé content against "the SAP SuccessFactors universal skills taxonomy data". Only skills already in the Attributes Library are shown, and the employee chooses which to add.
  - Accepts .doc, .docx, .pdf and .txt up to 3 MB. The file is deleted afterwards.
  - Requires the RBP permission "Growth Portfolio > Upload Resume".

  Source: [SAP Learning, TIH Academy](https://learning.sap.com/courses/sap-successfactors-platform-advanced-and-talent-intelligence-hub-academy/sap-business-ai-capabilities-in-talent-intelligence-hub_e6363966-c428-4f0d-9d06-6e86b73d2cc4). Prerequisites: AI Units, the Assisted Skills Identification setting and standardized skills — [SAP Community TIH 2H 2025 (via search snippet)](https://community.sap.com/t5/human-capital-management-blog-posts-by-members/stay-current-with-sap-successfactors-talent-intelligence-hub-2h-2025/ba-p/14240987)
- **AI-Assisted Writing, Text Analyzer and AI-Assisted Translation for attribute and proficiency-scale descriptions (admins):** translation languages are listed in KBA 3396784 — [SAP Learning, TIH Academy](https://learning.sap.com/courses/sap-successfactors-platform-advanced-and-talent-intelligence-hub-academy/sap-business-ai-capabilities-in-talent-intelligence-hub_e6363966-c428-4f0d-9d06-6e86b73d2cc4)
- **Learning skills inference and proficiency ratings, and OCN skills:** covered in §2.

#### Retired, rolled back or renamed (flag)
- "SAP decided not to continue maintenance for two 'Early Adopter' Base AI features in Talent Intelligence Hub and replaced them with premium skills inference features starting in 2H 2024". The skills ontology was renamed "Talent Intelligence Foundation" in 2024 — [SAP Community, TIH 2024 updates (via search snippet)](https://community.sap.com/t5/human-capital-management-blog-posts-by-sap/talent-intelligence-hub-2024-updates-and-behind-the-scenes/ba-p/13587670)
- The current CPM inference "replaces the previously rolled-back skill inferencing feature" — [Discovery Center (via search snippet)](https://discovery-center.cloud.sap/ai-feature/0b01a305-b10b-4891-82ad-7be208aadf7b/)

#### Ontology and taxonomy source, and partnerships
- **SAP documentation:** names only the "SAP SuccessFactors universal skills taxonomy data" and the "Skills Taxonomy". It does not name Lightcast, ESCO or O*NET — [SAP Learning, TIH Academy](https://learning.sap.com/courses/sap-successfactors-platform-advanced-and-talent-intelligence-hub-academy/sap-business-ai-capabilities-in-talent-intelligence-hub_e6363966-c428-4f0d-9d06-6e86b73d2cc4)
- **2H 2026:** Skills Governance "scans skills in the Attributes Library and skills awaiting review, then maps them to SAP Taxonomy names". It shows pending reviews, inferred skills and confidence scores — [Zalaris 2H 2026](https://zalaris.com/resources/resource-library/sap-successfactors-2h-2026-release-highlights-from-hcm-modules)
- **Third-party claim (2023-era, unverified):** the ontology has "over 30k skills from 4 global skills collections: Lightcast, ONet, ESCO, LinkUp". The page that was fetched did not show this text, so treat it as unconfirmed — [tts Insights (via search snippet)](https://insights.tt-s.com/en/sap-talent-intelligence-hub-for-skill-management)
- **Partner vendors (2024):** SAP is opening TIH "to accommodate every skills and skillstech vendor". Partners named are Lightcast, Korn Ferry, TechWolf and Degreed. SAP will "build tools to normalize and harmonize skills". Bersin's view: SAP is at parity with, or beyond, Workday Skills Cloud — [Josh Bersin, Oct 2024](https://joshbersin.com/2024/10/successfactors-leapfrogs-hcm-capabilities-ai-skills-talent-intelligence-and-more/)
- **Partner listings on SAP Store:** Lightcast Talent Transform, which aligns job roles with labor-market insight inside SuccessFactors — [sap.com partner (via search snippet)](https://www.sap.com/greece/products/hcm/partners/economic-modeling-llc-dba-lightcast-lightcast-talent-transform.html); TechWolf skill data infrastructure — [sap.com partner](https://www.sap.com/products/hcm/partners/techwolf-bv-techwolf-skill-data-infrastructure.html); SkyHive, which harmonizes skills between Fieldglass and SuccessFactors — [sap.com partner (via search snippet)](https://www.sap.com/africa/products/artificial-intelligence/partners/skyhive-technologies-inc-skyhive-workforce.html)
- **1H 2026:** skills governance keeps skills "aligned across SAP SuccessFactors solutions and partner applications" — [SAP News 1H 2026](https://news.sap.com/2026/04/sap-successfactors-1h-2026-release/)

#### Validation and flow across modules
- **Skill sources feeding the Growth Portfolio:**
  - job profiles;
  - completed learning;
  - CV or résumé;
  - P&G forms (delivered 2H 2025);
  - development goals (delivered 2H 2025);
  - candidate skills from Recruiting (delivered 2H 2025);
  - completed OMP projects and gigs;
  - CPM activities, feedback and achievements;
  - 360 reviews (Roadmap).

  Marked "Premium AI required" — [SAP HR Connect deck](https://assets.dm.ux.sap.com/noam-sap-connect-days-na-chicago/pdfs/5_HCM%20-%20Boosting%20Learning%20and%20Talent%20with%20AI%20Agents%20with%20a%20focus%20on%20Skills-HRC%20Chicago.pdf)
- **How skills are validated in the Growth Portfolio:**
  - Ratings from a PM form update proficiency "once the form is completed".
  - Skills created as INFERRED must be CONFIRMED before end users see them.
  - Employees add or skip AI-recommended skills.
  - Employees can edit proficiency for up to 20 attributes at once. Admins can remove this right through RBP, or require manager approval through a business rule.
  - A Timeline audits each change with "source, date and by whom".

  Source: [SAP Learning, Growth Portfolio](https://learning.sap.com/courses/sap-successfactors-platform-advanced-and-talent-intelligence-hub-academy/describing-the-growth-portfolio_fddc687e-67a1-4fb5-ab6b-f9033e925687)
- **Where skills are consumed:**
  - Learning ("Advance My Proficiency"), CDP target roles and OMP "Opportunities to Grow" — [SAP Learning, Growth Portfolio](https://learning.sap.com/courses/sap-successfactors-platform-advanced-and-talent-intelligence-hub-academy/describing-the-growth-portfolio_fddc687e-67a1-4fb5-ab6b-f9033e925687)
  - successor recommendations — [SAP News 2H 2025](https://news.sap.com/?p=237852)
  - the Compensation Guidance Agent — [sap.com](https://www.sap.com/products/hcm/compensation-guidance-agent.html)
  - BDC People Intelligence "Skill Insights" (delivered 2H 2025); "Skill Planning" for organization-level proficiency targets is planned for 2H 2026 — [SAP HR Connect deck](https://assets.dm.ux.sap.com/noam-sap-connect-days-na-chicago/pdfs/5_HCM%20-%20Boosting%20Learning%20and%20Talent%20with%20AI%20Agents%20with%20a%20focus%20on%20Skills-HRC%20Chicago.pdf)
- **Governance (1H 2026):** "Skills Governance is enabled by default in all instances and sits within Manage Talent Intelligence Hub". Newly inferred skills flow into an Inferred tab — [SAP Community member post, 1H 2026 (via search snippet)](https://community.sap.com/t5/human-capital-management-blog-posts-by-members/sap-successfactors-1h-2026-the-skills-based-organisation-finally-grows-up/ba-p/14380910). SAP's deck planned for 1H 2026 an "Enriched Admin UI and AI-assisted skills governance" with "governance settings per source for incoming skills data" and "Enhanced experience to review and act upon Inferred skills" — [SAP HR Connect deck](https://assets.dm.ux.sap.com/noam-sap-connect-days-na-chicago/pdfs/5_HCM%20-%20Boosting%20Learning%20and%20Talent%20with%20AI%20Agents%20with%20a%20focus%20on%20Skills-HRC%20Chicago.pdf)

#### Skills-based organization announcements, 2025–2026
- **2H 2025:** "Skills Intelligence for data-driven skill updates", delivered as one bundle: Skills Architecture Creation, Learning skills inference, OMP assignment creation and CPM skills inference. Recruiting skill inference for requisitions and hired candidates was also delivered in 2H 2025. All marked "Premium AI required" — [SAP HR Connect deck](https://assets.dm.ux.sap.com/noam-sap-connect-days-na-chicago/pdfs/5_HCM%20-%20Boosting%20Learning%20and%20Talent%20with%20AI%20Agents%20with%20a%20focus%20on%20Skills-HRC%20Chicago.pdf)
- **Skills Governance Agent (planned 2H 2026 in the April 2026 deck; part of the 2H 2026 release):**
  - Promised: "Keep skills data current and consistent with pro-active guidance on potential updates", using AI for "skill update analysis and recommendations" — [SAP HR Connect deck](https://assets.dm.ux.sap.com/noam-sap-connect-days-na-chicago/pdfs/5_HCM%20-%20Boosting%20Learning%20and%20Talent%20with%20AI%20Agents%20with%20a%20focus%20on%20Skills-HRC%20Chicago.pdf)
  - In 2H 2026 it analyzes the skills library continuously for HR admins. It "flags outdated roles by comparing job profiles against actual skills and open requisitions" (JPB role definitions) — [SAP Community 2H 2026 TIH post (via search snippet)](https://community.sap.com/t5/human-capital-management-blog-posts-by-sap/2h2026-release-understand-the-capability-of-your-workforce-with-agentic-ai/ba-p/14509448)
  - SAP lists it under a "Skills Assistant" together with a Skills Evidence Agent — [sap.com Skills Governance Agent (via search snippet)](https://www.sap.com/turkey/products/hcm/skills-governance-agent.html); [sap.com skills AI use case](https://www.sap.com/use-cases/joule-assistant/skills-ai)
  - Expertum describes "agentic skills and job architecture support" that "analyses the skills library and recommends actions" — [Expertum](https://expertum.net/sap-successfactors-2h-2026-release/)
- **Planned for 2H 2026+:**
  - Skills Evidence Agent: "a living skills inventory from real work artifacts, not outdated resumes", with nudges to review and validate.
  - Skill & Job Architecture Agent: "Automated generation and ongoing maintenance of your job and skill architecture" from internal and job-market data, discovering "emerging skills, synonyms, and mappings".

  Source: [SAP HR Connect deck](https://assets.dm.ux.sap.com/noam-sap-connect-days-na-chicago/pdfs/5_HCM%20-%20Boosting%20Learning%20and%20Talent%20with%20AI%20Agents%20with%20a%20focus%20on%20Skills-HRC%20Chicago.pdf)
- **Non-AI TIH and JPB roadmap:**
  - certificate management in TIH, with employee and manager views (planned 1H 2026+);
  - TIH certificates as the source of truth for Workforce Scheduling and SAP Digital Manufacturing (planned 2H 2026+);
  - "Enhanced job architecture levels in JPB", a configurable hierarchy with inheritance of skills and attributes (planned 1H 2026+);
  - Growth Portfolio on mobile (planned 1H 2026+), with certificates on mobile in 2H 2026.

  Source: [SAP HR Connect deck](https://assets.dm.ux.sap.com/noam-sap-connect-days-na-chicago/pdfs/5_HCM%20-%20Boosting%20Learning%20and%20Talent%20with%20AI%20Agents%20with%20a%20focus%20on%20Skills-HRC%20Chicago.pdf)
- **Older context (Oct 2023):** SAP News, "Power a Skills-Based Organization with the Talent Intelligence Hub" (title only) — [SAP News](https://news.sap.com/2023/10/skills-based-organization-talent-intelligence-hub/). The ontology is "powered by AI" and "continuously identifies individual skills and suggests appropriate job profiles" (partner description, Apr 2024) — [tts Insights](https://insights.tt-s.com/en/sap-talent-intelligence-hub-for-skill-management)

### Inferences
- In SuccessFactors, "skills inference" means LLM extraction from text: job profiles, requisitions, CPM entries, learning titles and descriptions, and résumés. The extracted names are normalized against SAP's taxonomy, and **only exact library matches** reach employees. No source describes graph-based or embedding-based inference of adjacent skills (for example, "people with X usually have Y"). That is a BTP opportunity, for example with SAP HANA Cloud vector search over the Attributes Library.
- Human confirmation is built in everywhere (INFERRED → CONFIRMED). It is the main safeguard, but admins say it adds work, and SAP is answering with the Skills Governance Agent.
- The ontology's provenance is opaque in SAP's documentation. Customers who need Lightcast, ESCO or O*NET alignment, for regulatory or labor-market benchmarking, may need a partner (Lightcast or TechWolf) or a BTP mapping layer.
- Every TIH AI capability needs AI Units. Customers without AI Units have only manual skills management, plus the partly ML-based Growth Portfolio recommendations whose licensing is unclear.

### Gaps
- The authoritative current source data and size of the SAP taxonomy and Talent Intelligence Foundation. The only claim is third-party and 2023-era.
- The names of the two retired "Early Adopter" Base AI features from 2H 2024.
- The GA and availability status of the Skills Governance Agent in 2H 2026. A 403 on SAP Community blocked direct confirmation.
- Whether JPB has generative AI to draft job descriptions or profile content. KBA 3391334 keywords mention "profile builder" and "job description", but no talent-side feature was confirmed. Recruiting's "Job Description Enhancement" is out of scope.

## 6. What AI arrived in 1H 2026 and 2H 2026, and what is planned for 2027?

### Takeaway
1H 2026 (production mid-May 2026) brought the first wave of talent Joule agents:
- the Goal Creation Agent (GA-phased);
- the Career Development Agent (EAC);
- the Development Goal Creation Agent and Succession Planning Agent (both still planned);
- performance insights in all form steps;
- Intelligent Q&A in Learning;
- AI proficiency ratings and OCN skills tagging;
- Skills Governance on by default.

2H 2026 (production 13–15 Nov 2026) packaged these into Joule **assistants**:
- the Performance & Goals Assistant, with Goal Creation and Goal Progress agents;
- the Career & Talent Development Assistant, with a Talent Scouting Agent;
- the Learning Assistant;
- a Skills Governance Agent;
- Assisted Course Generation.

Some of these are restricted availability. Road Map Explorer could not be read. Other SAP sources give these 2027 signals:
- "Most generative AI capabilities that require AI Units will move into Base AI in 2027";
- the universal push off legacy PM forms in 1H 2027;
- several agents labelled "2H 2026+".

### Cited Findings

#### 1H 2026 (preview mid-April; production mid-May 2026, per [SAPinsider](https://sapinsider.org/articles/successfactors-1h-release-deepens-ai-across-hr-suite/))
- **Goal Creation Agent:** release highlight, GA-phased — [SAP asset](https://www.sap.com/assetdetail/2026/04/581dea61-4b7f-0010-bca6-c68f7e60039b.html); [sap.com IT (via search snippet)](https://www.sap.com/italy/products/hcm/goal-creation-agent.html)
- **Career Development Agent:** release highlight, EAC — [SAP asset](https://www.sap.com/assetdetail/2026/04/ecd2572d-4b7f-0010-bca6-c68f7e60039b.html); [sap.com PT (via search snippet)](https://www.sap.com/portugal/products/hcm/career-development-agent.html)
- **Development Goal Creation Agent and Succession Planning Agent:** "planned but not yet generally available" in the 1H 2026 training content — [SAP Learning, CDP PTO](https://learning.sap.com/courses/sap-successfactors-career-development-planning-and-mentoring-project-team-orientation/configuring-ai-capabilities-for-development-goal-management_dd359034-b37c-441f-b4d4-4fa07e007ad5); [SAP Learning, Succession PTO](https://learning.sap.com/courses/sap-successfactors-succession-management-project-team-orientation/exploring-ai-capabilities-for-succession-management)
- **Agents expected in May 2026:** the Career and Talent Development, HR Service, People Intelligence and Payroll agents were all expected to reach GA in May 2026 — [SAPinsider, Jan 2026](https://sapinsider.org/articles/new-joule-agents-coming-to-bolster-ai-in-sap-successfactors/)
- **Performance insights:** "now available in all performance form steps" — [SAPinsider, Apr 2026](https://sapinsider.org/articles/successfactors-1h-release-deepens-ai-across-hr-suite/)
- **Learning:** Intelligent Q&A and the Learning Compliance Agent — [SAP News](https://news.sap.com/2026/04/sap-successfactors-1h-2026-release/); [SAP asset (via search snippet)](https://www.sap.com/assetdetail/2026/05/9e15a7ca-507f-0010-bca6-c68f7e60039b.html)
- **Skills features:** AI-assisted proficiency ratings for inferred skills, and AI skills association for OCN items — [Nagesh Polu](https://www.nageshpolu.com/2026/09/managing-sap-successfactors-learning-1h.html)
- **Skills Governance:** a new UI, on by default — [SAP News](https://news.sap.com/2026/04/sap-successfactors-1h-2026-release/); [SAP Community member post (via search snippet)](https://community.sap.com/t5/human-capital-management-blog-posts-by-members/sap-successfactors-1h-2026-the-skills-based-organisation-finally-grows-up/ba-p/14380910)
- **Sapphire (14 May 2026):** the Workforce Upskilling Assistant was announced, with no status given — [SAP News](https://news.sap.com/2026/05/sap-successfactors-innovations-new-era-autonomous-hcm/)

#### 2H 2026 (preview 12 Oct; production 13–15 Nov 2026)
- **Performance & Goals Assistant:** with the Goal Creation Agent (cascading goals, skill-gap check on save) and the Goal Progress Agent — [SAP Community 2H 2026 What's New (via search snippet)](https://community.sap.com/t5/human-capital-management-blog-posts-by-sap/second-half-2026-release-what-s-new-in-sap-successfactors-hcm/ba-p/14509247)
- **Career and Talent Development Assistant and Learning Assistant** — [SAP News, 12 Oct 2026](https://news.sap.com/2026/10/sap-successfactors-2h-2026-release/)
- **Talent Scouting Agent** — [SAP Community 2H 2026 CTD (via search snippet)](https://community.sap.com/t5/human-capital-management-blog-posts-by-sap/2h2026-talent-that-moves-with-the-business-agentic-ai-for-career-amp-talent/ba-p/14515811)
- **Skills Governance Agent** — [SAP Community 2H 2026 TIH (via search snippet)](https://community.sap.com/t5/human-capital-management-blog-posts-by-sap/2h2026-release-understand-the-capability-of-your-workforce-with-agentic-ai/ba-p/14509448)
- **Assisted Course Generation; skills mapping to SAP Taxonomy names; legacy PM forms reach End of Maintenance** — [Zalaris 2H 2026](https://zalaris.com/resources/resource-library/sap-successfactors-2h-2026-release-highlights-from-hcm-modules)
- **HR Operations Assistant support for compensation decisions** — [Expertum](https://expertum.net/sap-successfactors-2h-2026-release/)
- **Caveat:** several 2H 2026 assistants and agents are restricted availability or "planned for later in 2026" — [Veritas Prime (via search snippet)](https://veritasprime.com/sap-successfactors-2h-2026-release-whats-new/)
- **Discovery Center items marked Q4 2026 "FUTURE RELEASE":** Learning Compliance Agent, dynamic learning journey, Performance Intelligence Agent, Goal Progress Agent and AI-assisted succession planning health check — [Discovery Center (via search snippet)](https://discovery-center.cloud.sap/ai-feature/a2a77a5f-3ce0-4257-bbac-51de82b90f91/)

#### 2027 and beyond (planned only; never shipped)
- **Licensing:** "Most generative AI capabilities that require AI Units will move into Base AI in 2027" — [SAP Learning, Business AI scope](https://learning.sap.com/courses/exploring-joule-and-ai-agents-in-sap-successfactors/discovering-sap-business-ai-scope-in-sap-successfactors_f5c8def6-09ae-496f-8ed2-8d6c91231df3)
- **Legacy PM forms:** Universal Push planned for 1H 2027 and deletion on 19 May 2028 — [Zalaris](https://zalaris.com/resources/resource-library/sap-successfactors-2h-2026-release-highlights-from-hcm-modules)
- **"2H 2026+" items (meaning 2H 2026 or later):** Skills Evidence Agent, Skill & Job Architecture Agent, and TIH certificates for Workforce Scheduling. "Roadmap" with no date: 360 reviews as a skills source — [SAP HR Connect deck](https://assets.dm.ux.sap.com/noam-sap-connect-days-na-chicago/pdfs/5_HCM%20-%20Boosting%20Learning%20and%20Talent%20with%20AI%20Agents%20with%20a%20focus%20on%20Skills-HRC%20Chicago.pdf)
- **"2H 2026 & Beyond":** AI-assisted Career Paths and an AI-assisted Manager Dashboard for Learning. Source is an August 2025 slide surfaced by a search snippet only (unverified) — [search-surfaced document](https://www.ahkungarn.hu/hu/content/download/709160/12073169?version=3)

### Inferences
- The 2H 2026 shift from individual agents to assistants mostly repackages and orchestrates agents announced in 2025–1H 2026. Several of those agents (Career Development, Calibration Equity, Compensation Guidance) are still EAC or phased, so in November 2026 "shipped" does not mean "available to every tenant".
- If SAP moves most AI-Units generative features to Base AI in 2027, the business case for rebuilding simple generative helpers on BTP (writing, summaries, goal drafting) weakens after 2027. BTP effort is better spent on the gaps: calibration analytics, compensation narratives, mentor and gig matching, skills adjacency, and a learning tutor.

### Gaps
- SAP Road Map Explorer (roadmaps.sap.com) items for 2027 could not be read; the site is JavaScript-only and failed to fetch. There is no first-hand list of 2027 talent AI items.
- A "Gemini Notebook in SuccessFactors" with a 2027 marker was mentioned in a search summary of a partner blog citing a conference slide. The originating page was not identified or verified, and no GA was claimed.
- The official 2H 2026 What's New Viewer entries (feature-level GA, opt-in or universal status) were not accessible.

## 7. What do customers, consultants and analysts say these features do poorly or lack?

### Takeaway
There is little independent, hands-on criticism. Most published coverage is from SAP or partners and is promotional. The consistent themes:
- the AI is only as good as the skills, job-architecture and performance data underneath it;
- the gap between "announced" and "available" is large;
- AI Units are charged at inference, not at acceptance;
- governance and audit overhead grows with each release;
- customers worry about accuracy (63% in a 2026 SAPinsider survey);
- SAP's documentation shows many hard limits: exact-match-only recommendations, skills-only extraction, batch limits, narrow Joule write actions, and free base features rolled back in favour of premium ones.

### Cited Findings
- **Data dependency:** agent effectiveness "depends on the quality of underlying SuccessFactors and time-tracking data". The author recommends tightening data quality and job and position structures before GA — [SAPinsider, Craig Powers, 15 Jan 2026](https://sapinsider.org/articles/new-joule-agents-coming-to-bolster-ai-in-sap-successfactors/)
- **SAP's own caveat:** "outcomes still depend on clean job architectures, accurate skills data and clear governance". Weak data could erode trust in AI decisions — [SAPinsider, Chris Vavra, 14 Apr 2026](https://sapinsider.org/articles/successfactors-1h-release-deepens-ai-across-hr-suite/)
- **Integration and governance:** "Integration reality remains the hardest part for people leaders", especially alongside niche learning tools. "Every new release of agentic capabilities also adds governance overhead". Organizations need guardrails, audit trails and a way for employees to contest automated decisions. Talent recommendations "should improve employee experiences if recommendations respect local context and manager judgment" — [CHRO Strategy, 28 Apr 2026](https://www.chro-strategy.com/sap-successfactors-1h-2026-release-agentic-ai-hits-recruiting-and-payroll-first)
- **Announced versus available:** "more than 200 agents" were announced at Sapphire 2026 against "over 30 specialised agents available" in Q1 2026. "Standard agents can be activated and configured, but their core logic cannot be changed". A June 2026 SAPinsider survey found 74% of customers were still identifying, experimenting or had no plans, and 63% named "accuracy and reliability of AI outputs" as their top concern — [Analytics Legends, as of 12 Nov 2026](https://analyticslegends.ai/guides/sap-ai-agents/)
- **Licensing in practice:** AI Units are consumed when skills are inferred, even without review, so "verify their licensing model before deployment" — [Nagesh Polu, Sep 2026](https://www.nageshpolu.com/2026/09/managing-sap-successfactors-learning-1h.html). Advanced skills intelligence in TIH is a premium feature that typically requires AI Units, so check costs against the contract — [SAP Community member blueprint (via search snippet)](https://community.sap.com/t5/human-capital-management-blog-posts-by-members/ai-in-sap-successfactors-2026-the-practical-implementation-blueprint/ba-p/14302775)
- **Audit the taxonomy first:** a practitioner post warns that agents depend on the underlying skills data and that teams should audit their taxonomy first — [Savictech (via search snippet)](https://www.savictech.com/insights/sap-successfactors-ai-agents-skills-hr-2026/)
- **Rolled-back free features:** two Early Adopter Base AI skills features were discontinued and replaced by premium inference from 2H 2024 — [SAP Community TIH 2024 (via search snippet)](https://community.sap.com/t5/human-capital-management-blog-posts-by-sap/talent-intelligence-hub-2024-updates-and-behind-the-scenes/ba-p/13587670); [Discovery Center (via search snippet)](https://discovery-center.cloud.sap/ai-feature/0b01a305-b10b-4891-82ad-7be208aadf7b/)
- **Hard limits in SAP's own documentation:**
  - CPM recommendations show only exact matches; assignment recommendations cover skills only; résumé extraction covers skills only, at 3 MB or less; Skills Governance handles at most 20 skills at a time — [SAP Learning, TIH Academy](https://learning.sap.com/courses/sap-successfactors-platform-advanced-and-talent-intelligence-hub-academy/sap-business-ai-capabilities-in-talent-intelligence-hub_e6363966-c428-4f0d-9d06-6e86b73d2cc4)
  - Learning inference: 500 entries per request, irreversible once reviewed, requests cannot be deleted, and quality depends on titles and descriptions — [SAP Learning, Learning academy](https://learning.sap.com/courses/sap-successfactors-learning-academy/using-ai-features-in-sap-successfactors-learning_d5daea71-b395-4d19-86ed-8d6aba7d4e0d)
  - Joule can edit only two fields of a development goal (status and completion percentage) — [SAP Learning, CDP PTO](https://learning.sap.com/courses/sap-successfactors-career-development-planning-and-mentoring-project-team-orientation/configuring-ai-capabilities-for-development-goal-management_dd359034-b37c-441f-b4d4-4fa07e007ad5)
  - Mentoring, assignment and job recommendations are "non-intelligent" — [SAP Learning, Growth Portfolio](https://learning.sap.com/courses/sap-successfactors-platform-advanced-and-talent-intelligence-hub-academy/describing-the-growth-portfolio_fddc687e-67a1-4fb5-ab6b-f9033e925687)
  - OCN tagging is not retroactive — [Nagesh Polu](https://www.nageshpolu.com/2026/09/managing-sap-successfactors-learning-1h.html)
- **Known defects (KBAs):** AI writing actions missing in custom textarea fields — [KBA 3711302 (via search snippet)](https://userapps.support.sap.com/sap/support/knowledge/en/3711302); the 360 "Overall Insight" button missing without a Summary section — [KBA 3546659 (via search snippet)](https://userapps.support.sap.com/sap/support/knowledge/en/3546659)
- **Analysts are mostly positive:** Bersin says SAP's AI is "particularly robust" across the lifecycle and that TIH reaches parity with or beyond Workday Skills Cloud. He also notes the use cases are "really automation workflows" — [Josh Bersin, Oct 2024](https://joshbersin.com/2024/10/successfactors-leapfrogs-hcm-capabilities-ai-skills-talent-intelligence-and-more/). In December 2023 Bersin wrote that SAP picks "the appropriate LLM for each use case", and he offered no critique — [Josh Bersin, Dec 2023](https://joshbersin.com/2023/12/a-peek-under-the-covers-of-sap-successfactors-ai-strategy/)
- **Partner content is promotional:** one partner's 2H 2026 article contains no criticism; the author's view is that most changes "do not require a new module" and that preparation is about data and governance — [Expertum](https://expertum.net/sap-successfactors-2h-2026-release/)

### Inferences
- The real gaps for a BTP decision come from SAP's own documented constraints more than from customer complaints:
  - exact-match-only skill recommendations;
  - no analytics on calibration distributions in GA;
  - rule-based mentor and gig matching;
  - no AI in compensation statements or Variable Pay;
  - no tutor in Learning;
  - narrow Joule write actions;
  - agent logic that cannot be customized.
- Because inference charges AI Units per run, a BTP pre-filter could cut consumption: deduplicate text and send only changed items before calling SuccessFactors inference.

### Gaps
- No diginomica, HR Executive, UNLEASH, ASUG or DSAG articles on talent-module AI from 2025–2026 turned up in the searches. Independent customer reviews, such as G2/Gartner Peer Insights quotes on talent AI accuracy, were not found.
- LinkedIn and SAP Community member critiques could not be retrieved (403 or login).

## 8. Constraints: licensing, data centers, languages, underlying technology and admin configurability

### Takeaway
- **Licensing:** most talent and skills generative features need **SAP AI Units**. SAP's commercial framework now splits Base AI (Joule Base and Embedded AI, no AI Units) from Premium AI (AI Units). Regional feature pages contradict each other on which package a feature falls in. SAP says most AI-Units generative features move to Base AI in 2027.
- **Data residency:** a 2024-era KBA says SuccessFactors generative AI runs on Azure US-East and EU Central, is unsupported in China and Saudi Arabia (KSA), and offers EU Access only in DC33, DC55, DC57 and DC74.
- **Configuration:** admins toggle features in AI Services Administration. There is no evidence that prompts or models can be changed, and standard agents' core logic is fixed.
- **Human review:** human-in-the-loop is built into skills (INFERRED → CONFIRMED) and into every generator's accept step.

### Cited Findings
- **Licensing framework:**
  - "Base AI capabilities are already included with the SAP cloud applications". Base AI covers Joule Base and Embedded AI, which is "activated through configuration or click-through enablement and does not require AI Units". Premium AI covers consumption-based agents and other services, and all paid AI is measured in AI Units.
  - Embedded examples given: "AI-assisted performance goals, compensation insights, and enhanced comment texts".
  - "Most generative AI capabilities that require AI Units will move into Base AI in 2027".
  - The current feature-level classification is in the AI Features Catalog at discovery-center.cloud.sap/ai-catalog.

  Source: [SAP Learning, Business AI scope](https://learning.sap.com/courses/exploring-joule-and-ai-agents-in-sap-successfactors/discovering-sap-business-ai-scope-in-sap-successfactors_f5c8def6-09ae-496f-8ed2-8d6c91231df3)
- **Module-level statements:** TIH says "An SAP AI Units license is a requirement to use any of these capabilities" and points to the AI Estimator — [SAP Learning, TIH Academy](https://learning.sap.com/courses/sap-successfactors-platform-advanced-and-talent-intelligence-hub-academy/sap-business-ai-capabilities-in-talent-intelligence-hub_e6363966-c428-4f0d-9d06-6e86b73d2cc4). Joule agentic use cases in Learning are Premium AI — [Nagesh Polu](https://www.nageshpolu.com/2026/09/managing-sap-successfactors-learning-1h.html)
- **Packaging contradictions:** packages are called "Joule Premium for Human Capital Management", while some SuccessFactors feature pages say "Joule Premium for Customer Experience". Joule Premium "includes everything in Joule Base plus additional capabilities" — [sap.com Joule packages (via search snippet)](https://www.sap.com/products/hcm/successfactors-solutions-joule.html)
- **Joule entitlement (partner, undated):**
  - Joule is free until the annual message limit, then "7 Units per 10,000-message block".
  - Generative AI features are priced "primarily based on the amount of generated content".
  - SKUs: 8017178 (Joule embedded, no cost) and 8016532 (AI Units).
  - Prerequisites: a data center that supports Joule, plus IAS/IPS integration.
  - "Joule currently supports conversations in English (US) only". This is likely outdated by 2026; verify.

  Source: [Gavdi, Łukasz Szymankiewicz](https://gavdi.com/sap-joule-and-successfactors-gen-ai-the-ai-revolution-for-successfactors/)
- **Data centers:** generative AI features "are not supported in China nor KSA" and are supported on Azure US-East and Azure EU Central. "EU Access is currently supported for SuccessFactors Generative AI features on DC33, DC55, DC57 & DC74". Joule is separate from SuccessFactors generative AI. The KBA's symptom text refers to the H1 2024 release, so it may be outdated — [KBA 3391334 (via search snippet; fetch showed preview only)](https://userapps.support.sap.com/sap/support/knowledge/en/3391334). KBA 3498931 gives an overview of AI availability, including languages, but is login-only — [KBA 3498931](https://userapps.support.sap.com/sap/support/knowledge/en/3498931). Several sap.com feature pages show "not available in your country or region" notices (for example Person Insights in Canada, and OCN skills inference) — [sap.com CA (via search snippet)](https://www.sap.com/canada/products/hcm/successfactors-employee-central-person-insights-for-compensation-discussions.html); [sap.com OCN (via search snippet)](https://www.sap.com/products/hcm/successfactors-learning-skills-inference-for-open-content-network.html)
- **Languages:** Learning's assisted writing translates into 46 languages, with "full translation capability" for EN-US, DE, FR, ES, PT, ZH-Hans and JA — [SAP Learning, Learning academy](https://learning.sap.com/courses/sap-successfactors-learning-academy/using-ai-features-in-sap-successfactors-learning_d5daea71-b395-4d19-86ed-8d6aba7d4e0d). TIH translation languages are in KBA 3396784 — [SAP Learning, TIH Academy](https://learning.sap.com/courses/sap-successfactors-platform-advanced-and-talent-intelligence-hub-academy/sap-business-ai-capabilities-in-talent-intelligence-hub_e6363966-c428-4f0d-9d06-6e86b73d2cc4)
- **Underlying technology:**
  - SuccessFactors generative AI was built on the generative AI hub in SAP AI Core, with more embedded capabilities due across 2024 "all using the generative AI hub" — [SAP Community, generative AI at SuccessFactors update (via search snippet)](https://groups.community.sap.com/t5/human-capital-management-blogs-by-sap/the-future-of-work-is-now-an-update-on-generative-ai-at-sap-successfactors/ba-p/13554058); [SAP blog, generative AI hub (via search snippet)](https://blogs.sap.com/2023/12/21/generative-ai-hub-out-now/)
  - The first SuccessFactors use cases came from an SAP–Microsoft (Azure OpenAI Service) collaboration — [SAP News (via search snippet)](https://news.sap.com/?p=204629)
  - SAP picks "the appropriate LLM for each use case", uses an LLM "optimized" for translation, and Joule was developed "with some support from IBM" — [Josh Bersin, Dec 2023](https://joshbersin.com/2023/12/a-peek-under-the-covers-of-sap-successfactors-ai-strategy/)
  - No source names the specific LLM behind any individual talent feature.
- **Admin configurability:**
  - Features are toggled in AI Services Administration, which requires the RBP permission Administrator Permissions → Manage AI Capabilities → AI Services Administration.
  - Global Features: Assisted Writing, Translation, Text Analyzer.
  - Talent: Assisted Successor Insights, Assisted Successor Recommendations, Assisted Development Goals, Assisted OMP Assignments, Assisted Career Insights.
  - TIH: Assisted Skill Recommendation for OMP Assignments, Assisted Skills Architecture Creation, Allow Skills Extraction from Job Profiles and Requisitions, Assisted Skills Identification from Resume, Assisted Skills Standardization.
  - Some features also need an Upgrade Center optional upgrade.

  Sources: [SAP Learning, Succession PTO](https://learning.sap.com/courses/sap-successfactors-succession-management-project-team-orientation/exploring-ai-capabilities-for-succession-management); [SAP Learning, CDP PTO](https://learning.sap.com/courses/sap-successfactors-career-development-planning-and-mentoring-project-team-orientation/configuring-ai-capabilities-for-development-goal-management_dd359034-b37c-441f-b4d4-4fa07e007ad5); [SAP Learning, TIH Academy](https://learning.sap.com/courses/sap-successfactors-platform-advanced-and-talent-intelligence-hub-academy/sap-business-ai-capabilities-in-talent-intelligence-hub_e6363966-c428-4f0d-9d06-6e86b73d2cc4)
  - Agents: "enabling an assistant in SAP for Me makes its agents available", governed by role permissions. Standard agents' "core logic cannot be changed" — [Analytics Legends](https://analyticslegends.ai/guides/sap-ai-agents/)
- **Human-in-the-loop by design:**
  - Inferred skills need admin confirmation, and employees add or skip recommendations — [SAP Learning, TIH Academy](https://learning.sap.com/courses/sap-successfactors-platform-advanced-and-talent-intelligence-hub-academy/sap-business-ai-capabilities-in-talent-intelligence-hub_e6363966-c428-4f0d-9d06-6e86b73d2cc4)
  - Learning inference review is mandatory — [SAP Learning, Learning academy](https://learning.sap.com/courses/sap-successfactors-learning-academy/using-ai-features-in-sap-successfactors-learning_d5daea71-b395-4d19-86ed-8d6aba7d4e0d)
  - AI goal fields carry the "AI-enhanced content" tag — [SAP Community 1H 2024 (via search snippet)](https://blogs.sap.com/t5/human-capital-management-blogs-by-members/1h-2024-release-highlights-of-successfactors-performance-and-goals/ba-p/13677544)
  - The Development Goal Creation Agent lets users compare the original and AI versions — [SAP Learning, CDP PTO](https://learning.sap.com/courses/sap-successfactors-career-development-planning-and-mentoring-project-team-orientation/configuring-ai-capabilities-for-development-goal-management_dd359034-b37c-441f-b4d4-4fa07e007ad5)
  - The Calibration Equity Agent notifies managers rather than changing ratings — [sap.com (via search snippet)](https://www.sap.com/products/technology-platform/calibration-equity-agent.html)
  - Course generation leaves admins "responsible for reviewing the final material" — [Zalaris](https://zalaris.com/resources/resource-library/sap-successfactors-2h-2026-release-highlights-from-hcm-modules)

### Inferences
- Configuration is binary on/off per feature. No source shows tenant-level prompt editing, model choice or tuning of output style. Customers who need custom prompts, a company tone of voice, or regulated wording must build on BTP (for example with the generative AI hub in SAP AI Core and Joule Studio custom agents).
- Tenants in China or KSA, and EU Access tenants outside the four listed DCs (based on 2024 data), may have no native generative talent AI. That makes BTP or partner solutions the only option, subject to the same data-residency limits.
- The licensing contradictions across regional pages are large enough that a customer should get feature-level confirmation (from the Discovery Center AI catalog and their contract) before scoping any rebuild.

### Gaps
- No current (2H 2026) data-center availability matrix for generative and agent features was retrievable; KBA 3498931 needs login. No per-feature language list was retrievable for P&G, CDP, Succession or TIH generation; only Learning's 46-language translation figure was found.
- No disclosure of which LLMs or SAP foundation models power specific talent features in 2026.
- Whether admins can customize prompts or grounding for P&G and CDP generators. No evidence either way beyond the on/off toggles.
