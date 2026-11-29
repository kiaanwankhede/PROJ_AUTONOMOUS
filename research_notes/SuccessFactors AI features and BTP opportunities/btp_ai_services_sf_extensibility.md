# SAP BTP AI services and SAP SuccessFactors extensibility for custom AI features (state as of 29 Nov 2026)

Source note for the report writer: most primary facts below come from the public GitHub sources of SAP's official documentation, which I cloned and read directly on 29 Nov 2026. They are: `SAP-docs/sap-artificial-intelligence` (the source of the SAP AI Core and SAP AI Launchpad guides on help.sap.com, last commit 5 Nov 2026), `SAP/architecture-center` (the source of architecture.learning.sap.com, last commit 27 Nov 2026), `SAP-docs/btp-cloud-platform` (SAP BTP docs, last commit 16 Nov 2026), `cap-js/docs` (CAP "capire" docs, last commit 18 Nov 2026), and the SAP Cloud SDK for AI repos (last commits 27 to 29 Nov 2026). I also used the official *SAP BTP Service Description Guide v8-2026* PDF. SuccessFactors API facts come mostly from SAP KBAs. Some of those I could fetch only as previews, and some only through search-result summaries; each one is flagged. Status labels: **[GA]** = generally available per SAP docs (with date if known), **[Deprecated]**, **[Not yet GA]**, **[EAC]** = Early Adopter Care, **[Beta]**, **[Alpha]** and **[Experimental]** as SAP labels them, **[Third-party]** = non-SAP source, **[Older]** = dated or superseded information.

## 1. Which LLMs and SAP foundation models are available in Generative AI Hub as of Nov 2026, in which regions, and which are SAP-hosted?

### Takeaway
As of the 5 Nov 2026 doc snapshot, the generative AI hub lists about 80 model and version entries under 9 executables:
- Remote, hyperscaler-hosted: Azure OpenAI GPT-4o through GPT-6.1, Anthropic Claude 4.5 to 4.8 via AWS Bedrock, Google Gemini 2.5 to 3.8 via Vertex AI, Amazon Nova and Titan, and Perplexity Sonar.
- SAP-hosted or SAP-managed: Mistral, Cohere, NVIDIA embeddings, the SAP-RPT tabular family, SAP-ABAP-1, SAP-RPT-TS, and Prior Labs TabPFN.

No Meta Llama or IBM Granite *chat* models remain; only the guardrail models Llama Guard 3 and Granite Guardian 4.1 are listed. Availability covers 23 BTP regions. Several models, including the OpenAI embedding models and Llama Guard, are marked "Yes\*" in EU regions, which means requests can be served from another region. That matters for HR data residency.

### Cited Findings

#### Hosting/access types and how to read availability
- SAP defines three access types: **SAP-hosted** ("hosted on SAP's own infrastructure and managed by SAP AI Core"), **SAP-managed** ("hosted on SAP's tenant-isolated Hyperscaler infrastructure and managed by SAP AI Core") and **Remote** ("hosted and managed by providers, and are accessed via SAP AI Core", e.g. AWS Bedrock). — [SAP AI Core docs: Model Availability by Region (GitHub source of help.sap.com, commit 2026-11-05)](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/generativeAI/model-availability-by-region-3794e87.md)
- The value "Yes" means "available and accessed from within that region". "Yes\*" means "available but may be accessed from a cross-regional location… for load balancing and failovers… Data centers are selected based on model availability and data center proximity". SAP's example: mistralai--mistral-small is "Yes\*" in US10, so data centers outside US10 may be used. — [Model Availability by Region](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/generativeAI/model-availability-by-region-3794e87.md)
- SAP says the tables are "maintained on a best-effort basis". The authoritative list for a landscape is the model discovery endpoint `GET $AI_API_URL/v2/lm/scenarios/foundation-models/models`. It returns accessType, provider, contextLength, cost (inputCost/outputCost), deprecated, retirementDate, inputTypes, streamingSupported and benchmark metadata. Pricing, retirement dates and rate limits are in SAP Note 3437766 (login required). — [Model Availability by Region](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/generativeAI/model-availability-by-region-3794e87.md); [Supported Models](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/generativeAI/supported-models-509e588.md)

#### Model catalogue by provider (from the Nov 2026 availability tables)
- **OpenAI via `azure-openai` (Remote/Azure):**
  - Chat and reasoning models: gpt-4o (versions 2024-05-13, 2024-08-06 "latest", 2024-11-20), gpt-4o-mini, gpt-4.1 / -mini / -nano (2025-04-14), o1, o3, o3-mini, o4-mini.
  - GPT-5 family: gpt-5 / -mini / -nano (2025-08-07), gpt-5.1 (2025-11-13), gpt-5.2 (2025-12-11), gpt-5.3-codex (2026-02-24), gpt-5.4 (2026-03-05), gpt-5.4-nano, gpt-5.5 (2026-04-24), gpt-5.6-luna / -sol / -terra (2026-07-09).
  - GPT-6 family: gpt-6-astra (2026-09-03), gpt-6-luna and gpt-6.1-sol (2026-09-22).
  - Other: gpt-realtime (2025-08-28), text-embedding-3-small/-large, text-embedding-ada-002.
  - Source: [Model Availability by Region](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/generativeAI/model-availability-by-region-3794e87.md)
- **Anthropic via `aws-bedrock` (Remote/AWS):** anthropic--claude-4.5-haiku, -4.5-sonnet, -4.5-opus, -4.6-sonnet, -4.6-opus, -4.7-opus, -4.8-opus. — [Model Availability by Region](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/generativeAI/model-availability-by-region-3794e87.md)
- **Amazon via `aws-bedrock`:** amazon--nova-micro, -nova-lite (v1 and v2), -nova-pro, -nova-premier, titan-embed-text (1.2, 2) and titan-embed-image. — [Model Availability by Region](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/generativeAI/model-availability-by-region-3794e87.md)
- **Google via `gcp-vertexai`:**
  - Text models: gemini-2.5-pro, -2.5-flash, -2.5-flash-lite, gemini-3.1-flash-lite, gemini-3.5-flash, -3.5-flash-lite, gemini-3.8-flash, -3.8-flash-lite.
  - Image models: gemini-2.5-flash-image, gemini-3-pro-image, gemini-3.1-flash-image.
  - Embeddings: gemini-embedding, gemini-embedding-2.
  - Source: [Model Availability by Region](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/generativeAI/model-availability-by-region-3794e87.md)
- **Mistral via `aicore-mistralai` (SAP-hosted):** mistral-large-instruct (2407), mistral-medium-instruct (2505), mistral-medium (3.5), mistral-small-instruct (2503), mistral-small (2603). — [Model Availability by Region](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/generativeAI/model-availability-by-region-3794e87.md)
- **Cohere:** cohere--command-a-reasoning (2508) is SAP-hosted. cohere-reranker (3.5) and cohere-rerank-pro (4) are SAP-managed. **NVIDIA:** nvidia--llama-3.2-nv-embedqa-1b is SAP-managed. **Perplexity:** sonar and sonar-pro are Remote, with version label "perplexity-us". **Prior Labs:** tabpfn-3.5-plus (2609) is SAP-hosted. — [Model Availability by Region](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/generativeAI/model-availability-by-region-3794e87.md)
- **Meta and IBM:** the only entries are meta--llama-guard-3-8b (202407) and ibm--granite-guardian-8b (4.1), under executable `aicore-opensource`. The content-filtering module uses them as guardrails (see Q2). No Llama or Granite chat/LLM entries appear in the Nov 2026 tables. — [Model Availability by Region](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/generativeAI/model-availability-by-region-3794e87.md); [Content Filtering](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/generativeAI/content-filtering-f804175.md)
- **Recent additions [GA], from "What's New":**
  - Perplexity Sonar/Sonar Pro (2025-10-20), Claude 4.5 Haiku (2025-12-08), Claude Opus 4.5 (2026-01-19), GPT-5.2 (2026-02-16), Claude Opus 4.6 (2026-03-01), Nova Lite 2.0 (2026-03-16).
  - GPT-5.4 / 5.4-nano / 5.3-Codex and the Google Drive grounding store (2026-04-27).
  - Claude Opus 4.7, GPT Realtime and Mistral Small (2026-05-08); GPT-5.5 (2026-06-03); GPT-5.1 and Gemini 3.5 Flash (2026-06-11).
  - Claude Opus 4.8 and Gemini 3.1 Flash Image / 3 Pro Image (2026-07-01); Mistral Medium 3.5 (2026-07-27); GPT-5.6 Sol/Terra/Luna and Gemini Embedding 2 (2026-08-13).
  - Gemini 3.5 Flash Lite (2026-09-07); Gemini 3.8 Flash (2026-09-29); gpt-6.1-sol, gpt-6-astra and gpt-6-luna (2026-10-22).
  - Source: [What's New for SAP AI Core](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/what-s-new-for-sap-ai-core-b7f76ad.md)
- **[Older]** history: Aleph Alpha models were added 2025-02-03. They do not appear in the Nov 2026 tables. Falcon-40B was deprecated 2024-09-01. Mixtral 8x7B, Gemini 1.5 Pro/Flash and GPT-4 (0613/turbo/32k) were deprecated 2025-06-02. — [What's New for SAP AI Core](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/what-s-new-for-sap-ai-core-b7f76ad.md)
- SAP's Architecture Center describes the model layer as "Access to 50+ leading commercial and open-source foundation models — including Anthropic, OpenAI, Mistral, and Cohere — from a single SAP-managed service". — [SAP Architecture Center: SAP Business AI Platform (RA0039)](https://architecture.learning.sap.com/docs/ref-arch/5hj89h)

#### SAP's own foundation models (all SAP-hosted, `aicore-sap`)
- **SAP-RPT-1** [GA 2025-12-08]: "a relational pretrained transformer for use on relational and structured data… pretrained, and doesn't need additional training or fine-tuning". It does classification and regression through tabular in-context learning, with "predictions directly in one API call from provided context examples". Variants are sap-rpt-1-small and sap-rpt-1-large. `top_k` and confidence intervals were added 2026-03-01. — [SAP-RPT-1 doc](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/generativeAI/sap-rpt-1-f128f5e.md); [What's New](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/what-s-new-for-sap-ai-core-b7f76ad.md)
- Successors and siblings, all [GA]:
  - SAP-RPT-1.5 / -large (2026-07-27) and SAP-RPT-1.6 / -large (2026-09-07).
  - **Tabular AI Orchestration**, "a unified prediction endpoint" (2026-09-07).
  - **SAP-RPT-TS** (2026-10-22): "a pretrained time series foundation model" for forecasts "without requiring training or fine-tuning".
  - **SAP-RPT-Decisions** (2026-10-22): few-shot "classification, scoring, and boolean (yes/no) judgments" with probabilities and confidence scores. It is flagged "Not for sovereign cloud offerings" and was not yet in the availability table snapshot.
  - Source: [What's New for SAP AI Core](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/what-s-new-for-sap-ai-core-b7f76ad.md)
- **SAP-ABAP-1** [GA 2025-12-22]: "fine-tuned on a large amount of ABAP code". Its system prompt has been predefined and locked since 2026-03-01. — [What's New](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/what-s-new-for-sap-ai-core-b7f76ad.md). The Architecture Center says it was "trained on 250M+ lines of ABAP code and 30M lines of CDS". — [RA0039](https://architecture.learning.sap.com/docs/ref-arch/5hj89h)
- The SAP-RPT family and TabPFN are positioned as "Tabular Foundation Models… Use in-context learning to deliver predictions from tabular data without task-specific model training". — [RA0039](https://architecture.learning.sap.com/docs/ref-arch/5hj89h)

#### Regions and data residency
- The tables cover 23 region codes:
  - APJ: AP10, AP11, AP12, AP20, AP21, AP30, IN30, JP10, JP31.
  - EMEA: AE01 Dubai, EU01 "Europe (Rot)", EU02, EU10, EU11 and EU30 Frankfurt, EU20 Netherlands, SA30 Dammam.
  - AMER: BR10, CA10, US10, US20, US21, US30.
  - Source: [Model Availability by Region](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/generativeAI/model-availability-by-region-3794e87.md); [Feature Availability by Region](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/generativeAI/feature-availability-by-region-d8e5363.md)
- **EU10/EU20 status of selected models** (from my parse of the tables):
  - "Yes" (served in-region): all Claude 4.5 to 4.8 models; gpt-4o, 4.1, 5, 5.4, 5.5, 5.6 and 6.x; Gemini 2.5, 3.1, 3.5 and 3.8 Flash; all Mistral, Cohere, SAP-RPT, SAP-ABAP-1 and TabPFN entries; ada-002.
  - "Yes\*" (cross-region possible): **text-embedding-3-small/-large, meta--llama-guard-3-8b, gpt-realtime, Perplexity sonar/sonar-pro**.
  - Not available in EU10/EU20/EU30/EU11: gpt-5.1, gpt-5.2, gpt-5.3-codex, gpt-5.4-nano, gemini-3-pro-image, amazon--nova-premier.
  - EU01 carries the SAP-hosted models (Mistral, SAP-RPT, ABAP-1, Cohere command, TabPFN, NVIDIA embed) plus gpt-4o 2024-11-20 and text-embedding-3-large, and almost no other hyperscaler models.
  - Source: [Model Availability by Region](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/generativeAI/model-availability-by-region-3794e87.md)
- Feature availability varies by region:
  - Document Grounding is **not** available in AE01, EU02, CA10 or US20.
  - Prompt Optimization is not available in AE01, EU01, EU02 or SA30.
  - The LLM Batch Service runs only in EU01, EU10, EU20, EU30 and US10/20/21/30.
  - Orchestration and Prompt Registry are available in all listed regions.
  - Source: [Feature Availability by Region](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/generativeAI/feature-availability-by-region-d8e5363.md)
- The SAP SuccessFactors Extensibility service on BTP is also available for global accounts marked "EU Access". The SF-extension content "is not relevant for China (Shanghai) and Government Cloud (US) regions". — [BTP docs: Extending SAP SuccessFactors (commit 2026-11-16)](https://github.com/SAP-docs/btp-cloud-platform/blob/main/docs/40-extensions/extending-sap-successfactors-in-the-cloud-foundry-and-kyma-environment-9e33934.md)

#### Data protection commitments: training, retention, encryption
- AI Core's security page commits that "Customer data is imported, output, and processed by the services for no purpose beyond that to which the customer has subscribed". Data is also "protected from accidental exposure to SAP administrators or support persons by security policies, access controls, and monitoring". It does not state retention terms for model providers. — [SAP AI Core: Security and Customer Data Protection](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/security-and-customer-data-protection-ab59395.md)
- SAP learning material says that when external AI models are used, customer data is not used by external providers to train their models. SAP's Responsible AI page says SAP does not share data with third-party LLM providers to train their models. Both statements come from search-result snippets, and the sap.com page returned HTTP 403 to my fetch. — [SAP Learning: Does AI Train on My Data?](https://learning.sap.com/courses/building-confidence-in-ai-with-sap/does-ai-train-on-my-data); [SAP Responsible AI](https://www.sap.com/products/artificial-intelligence/ai-ethics.html)
- On retention, SAP learning material (search snippet) says retention depends on the specific service and configuration, and that customers remain responsible for storage, governance and deletion. — [SAP Learning: Data Residency and Digital Sovereignty for AI](https://learning.sap.com/courses/building-confidence-in-ai-with-sap/data-residency-and-digital-sovereignty-for-ai)
- **[Third-party]** SAP Press claims that SAP's enterprise agreements with Microsoft, Google and Amazon contractually and technically forbid providers from storing data or using it for training ("zero data retention"). SAP Insider reports contractual controls against retention and training use. Neither is an SAP primary source. — [SAP Press blog](https://blog.sap-press.com/what-is-saps-generative-ai-hub); [SAPinsider](https://sapinsider.org/articles/ethics-security-and-compliance-drive-saps-responsible-ai-framework)
- **Encryption [GA 2026-09-07]:** AI Core "encrypts customer data using tenant-specific encryption keys". It "integrates with SAP Data Custodian Key Management Service (KMS) to support customer-managed root encryption keys", using an L1 to L4 key hierarchy. Disabling a root key makes data inaccessible. — [SAP AI Core: Encryption of Data](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/encryption-of-data-9572098.md); [What's New](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/what-s-new-for-sap-ai-core-b7f76ad.md)
- Compliance rule: "SAP AI Core, including generative AI hub must **not** be used to generate synthetic data for training or fine-tuning models. Any exceptions must be explicitly approved and documented." — [Model Availability by Region, "Compliance"](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/generativeAI/model-availability-by-region-3794e87.md)

#### Lifecycle and plans
- You can pin a model version or track "latest". On deprecation, "latest" users are moved automatically, and SAP warns that "model behavior can change from version to version". — [Model Availability by Region](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/generativeAI/model-availability-by-region-3794e87.md)
- The generative AI hub is "available only as part of the extended service plan". The Standard plan is "for production workloads without generative AI". You can upgrade from standard to extended but cannot downgrade. — [SAP AI Core: Service Plans](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/service-plans-c7244c6.md)
- The AI Core and AI Launchpad **free plans were discontinued on 2026-05-22** (SAP Note 3735945). A 30-day basic trial remains. — [What's New for SAP AI Core](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/what-s-new-for-sap-ai-core-b7f76ad.md); [Service Plans](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/service-plans-c7244c6.md)

### Inferences
- For EU HR workloads that need in-region processing, the documented "Yes" entries in EU10/EU20 cover Claude 4.5 to 4.8, GPT-4.1/5/5.4/5.5/5.6/6.x, Gemini 2.5 to 3.8 Flash and all SAP-hosted models. Builders should avoid text-embedding-3-\* for HR documents in EU10/EU20/EU30, because those regions are marked "Yes\*" (cross-region). ada-002, gemini-embedding(-2), titan-embed-text v2 and the SAP-managed NVIDIA embedding model are "Yes" there.
- If the content filter must stay in-region, Granite Guardian ("Yes" in EU10/EU20/EU30) is the safer guardrail. Llama Guard 3 is "Yes\*" everywhere.
- "SAP-hosted" models (Mistral, Cohere command-a, SAP-RPT, ABAP-1, TabPFN) are the only route if a policy forbids sending HR data to Azure, AWS or GCP model endpoints.
- SAP-RPT-1.x and SAP-RPT-Decisions are directly relevant to HR prediction tasks without training a custom model, for example attrition-risk classification, offer-acceptance scoring and leave forecasting with SAP-RPT-TS. This is an inference from the model descriptions; I found no SAP HR-specific sample for it.
- The SAP Architecture Center increasingly calls the platform "SAP Business AI Platform", for example "customer-managed subaccount on SAP Business AI Platform". The BTP product docs (Nov 2026) and the Service Description Guide v8-2026 still say "SAP BTP". The report should mention both names.

### Gaps
- SAP Note 3437766 holds the authoritative per-model token conversion rates, context limits, rate limits and retirement dates. It requires an SAP for Me login and was not read.
- I found no SAP primary source that states contractual zero data retention with Azure OpenAI, AWS Bedrock, Google Vertex AI or Perplexity. Perplexity's "perplexity-us" version label suggests US hosting, but I did not verify this.
- The model tables show "latest" flags, so context-window sizes and per-model modality support (vision, audio) were not compiled.
- TechEd 2025/2026 announcement content was not researched separately. The GA dates above come from SAP's "What's New" log.

## 2. What can the orchestration service do that matters for HR data (PII masking, content filtering, grounding)?

### Takeaway
Orchestration V2 (`POST /v2/completion`) runs one configurable pipeline:
- grounding;
- templating (mandatory, with prompt registry, response formatting and prompt caching);
- input filtering;
- data masking (anonymize or pseudonymize via SAP Data Privacy Integration);
- the model call (with fallbacks and tool calling);
- output filtering;
- input and output translation.

For HR use, the masking entity list covers sensitive categories (religion, ethnicity, sexual orientation, trade union, national IDs, SSNs), but person-name detection is English-only and address and location detection is US-only. Input translation runs *before* masking. Document Grounding has no SuccessFactors connector, so HR data must reach the retrieval layer through the Vector API or through HANA Cloud vectors.

### Cited Findings

#### Pipeline and modules
- Orchestration "provides unified access to multiple generative AI models through consistent code, configuration, and deployment" under the global scenario `orchestration`. Its "Harmonized API" takes the OpenAI API as the standard and maps other model APIs to it. Key modules are Templating, Content filtering, Data masking ("With pseudonymization, masked data in the model's response is automatically restored"), Grounding and Translation. — [SAP AI Core: Orchestration](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/generativeAI/orchestration-8d02235.md)
- V2 config keys are `prompt_templating` (mandatory), `grounding`, `filtering`, `masking` and `translation`. "The templating and model configuration modules are mandatory. All other modules are optional." SAP defines the execution order centrally. — [Orchestration Workflow V2](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/generativeAI/orchestration-workflow-v2-41a0247.md)
- **[Deprecated]** Orchestration V1 is deprecated, and its decommissioning date was extended from 31 Oct 2026 to **31 Dec 2026** (entry dated 2026-11-03). — [What's New](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/what-s-new-for-sap-ai-core-b7f76ad.md)

#### Data masking (PII), the HR-critical module
- There are two modes. **Anonymization** replaces PII with `MASKED_ENTITY` and "can't be unmasked". **Pseudonymization** substitutes `MASKED_ENTITY_ID` and "can be unmasked in the response". The provider is "SAP Data Privacy Integration – Anonymization". — [Data Masking](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/generativeAI/data-masking-8b87002.md)
- Entity scopes, quoted from the doc:
  - Person names: "profile-person… **English**".
  - Location: "profile-location… **United States**".
  - Address: "profile-address… U.S. Physical Addresses".
  - Organization: "profile-org… SAP customers + Fortune 1000 companies".
  - National IDs: "profile-nationalid… 20+ countries/regions".
  - SSN/SIN: "profile-ssn… United States and Canada".
  - IBAN: "profile-iban… 70+ countries".
  - Passport and driver's license: 30+ countries each.
  - Also profile-email, -phone (international format), -url, -username-password, -credit-card-number and -sapids-internal/public.
  - Sensitive HR categories: -nationality, -religious-group, -political-group, -pronouns-gender, -gender, -sexual-orientation, -trade-union and -ethnicity, plus the bundle "profile-sensitive-data".
  - Custom regex entities are supported.
  - Source: [Data Masking](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/generativeAI/data-masking-8b87002.md)
- SAP's caution: masking "relies on automated detection mechanisms, it can't guarantee that all such information is identified and masked". Anonymization can destroy context; SAP's example is two people both becoming `MASKED_PERSON`. — [Data Masking](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/generativeAI/data-masking-8b87002.md)
- **[GA]** changes, from "What's New":
  - PDF documents are supported in the Data Masking module (2026-03-01).
  - `masking_providers` is **deprecated** in favour of `providers` (2026-03-16).
  - Orchestration V2 has a unified embeddings endpoint "that can be used independently or combined with data anonymization capabilities" (2025-11-17).
  - Source: [What's New](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/what-s-new-for-sap-ai-core-b7f76ad.md)

#### Content filtering (input and output)
- The supported services are **Azure Content Safety**, **Llama Guard 3** and **Granite Guardian 4** (Granite Guardian 4.1 added [GA 2026-10-22]). Each filter type can be configured once per request. Different types can run together, and "costs are incurred for each filtering type applied". — [Content Filtering](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/generativeAI/content-filtering-f804175.md); [What's New](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/what-s-new-for-sap-ai-core-b7f76ad.md)
- Azure Content Safety offers:
  - Harm classification: Hate, Violence, Sexual and SelfHarm, at severities 0/2/4/6.
  - **Prompt Shield**, a Boolean prompt-attack detector. It excludes `system`/`developer` messages; this changed 2026-08-13.
  - Protected Material Detection for Code, which needs input of at least 111 characters.
  - For all Azure OpenAI models, "a global content filter… removes all input and output that is classified as medium (4) or high (6)".
  - Source: [Content Filtering](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/generativeAI/content-filtering-f804175.md)
- Llama Guard 3 categories include violent_crimes, non_violent_crimes, sex_crimes, child_exploitation, defamation, specialized_advice, **privacy**, intellectual_property, indiscriminate_weapons, hate, self_harm and sexual, among others. — [Content Filtering](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/generativeAI/content-filtering-f804175.md)

#### Grounding and the Document Grounding service
- Indexing splits documents into chunks, embeds them and stores the vectors. At query time the service retrieves similar chunks as context. The APIs are the **Pipelines API** (connect a repository), the **Vector API** (push your own chunks) and the **Retrieval API**. — [Grounding](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/generativeAI/grounding-035c455.md)
- **Supported data repositories (Nov 2026):** Microsoft SharePoint, AWS S3, SFTP, SAP Build Work Zone, SAP Document Management service, ServiceNow (HTML knowledge-base articles only) and Google Drive.
  - Formats: PDF, HTML, TXT, JPEG/JPG, DOCX, PNG, TIFF and PPT, plus JSON for SharePoint, S3 and Google Drive.
  - Content refresh is daily, with a "Maximum of 8000 Documents per Pipeline".
  - Source: [Grounding](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/generativeAI/grounding-035c455.md)
- **[GA]** changes, from "What's New":
  - ServiceNow added (2026-03-01) and Google Drive added (2026-04-27).
  - Vector search metadata filtering, Vector API metadata management, and merging and ranking results from multiple repositories in the Retrieval API (2026-02-16).
  - `metaConfigId` pipeline filter (2026-05-08).
  - SFTP `ssh-dss` keys must be replaced, with ED25519 recommended (2026-08-13).
  - Source: [What's New](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/what-s-new-for-sap-ai-core-b7f76ad.md)

#### Translation
- Translation uses "SAP's Document Translation service, which is part of the SAP Translation Hub", for input and/or output. **Caution (verbatim):** "Input translation is performed before any configured input masking… Output translation is performed after any configured output unmasking: unmasked output is sent to the translation service." — [Translation](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/generativeAI/translation-29b17df.md)

#### Structured output, tool calling and other runtime features (all [GA])
- Structured output takes two forms: function calling and response-format schemas. — [Structured Output](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/generativeAI/structured-output-550409d.md)
- Tool calling: "LLMs decide that a tool call is needed… You then execute your function code, return the results". — [Tool Calling](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/generativeAI/tool-calling-2e47871.md)
- Templating gained "response formatting" schemas (2026-05-08) and prompt caching "for use with OpenAI and Gemini models only" (2026-05-08). — [What's New](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/what-s-new-for-sap-ai-core-b7f76ad.md)
- Multiple model configurations give automatic **fallbacks** (2025-11-17). — [What's New](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/what-s-new-for-sap-ai-core-b7f76ad.md)
- Batch consumption for foundation models "reduce[s] costs" (2026-05-08). — [What's New](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/what-s-new-for-sap-ai-core-b7f76ad.md)
- `reasoning_effort` accepts "xhigh" (2026-11-03). — [What's New](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/what-s-new-for-sap-ai-core-b7f76ad.md)
- AI Launchpad orchestration UI supports tool calling and response formatting (2026-08-31). — [What's New for SAP AI Launchpad](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-launchpad/what-s-new-for-sap-ai-launchpad-8910a9b.md)

#### Prompt registry, evaluations, observability and rate limits (all [GA])
- Prompt Registry manages declarative orchestration configs (2026-02-16), plus orchestration-config lifecycle with CRUD and import/export (2025-10-20). — [What's New](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/what-s-new-for-sap-ai-core-b7f76ad.md)
- Prompt Optimization (2025-10-20) and Evaluations with LLM-as-a-judge custom metrics (2025-12-08 and 2026-02-16). — [What's New](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/what-s-new-for-sap-ai-core-b7f76ad.md)
- **Inference observability** "allows you to store and retrieve payloads from foundation model inferences", with labels and feedback (2026-04-27). — [What's New](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/what-s-new-for-sap-ai-core-b7f76ad.md)
- Rate limits are per tenant, in requests per minute (RPM), per model, with HTTP 429 when exceeded. They can be configured per resource group. A quota-management API has existed since 2025-10-06. A 429 can also mean "Hyperscaler capacity exceeded". — [Rate Limit Management](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/generativeAI/rate-limit-management-6cbc230.md)

#### SAP HANA Cloud Vector Engine and Knowledge Graph Engine
- In SAP's pro-code agent architecture, HANA Cloud provides a **Vector Engine** ("vector search for semantic retrieval and RAG") and a **Knowledge Graph Engine** ("Semantic business knowledge and relationships encoded in SAP Knowledge Graph"). — [SAP Architecture Center: Custom Pro-Code AI Agents (RA0029)](https://architecture.learning.sap.com/docs/ref-arch/7b6426)
- The Knowledge Graph Engine has "Native Triplestore and RDF Support… triplestore SPARQL execution engine" for exposing relational data as a knowledge graph. — [SAP Architecture Center: GenAI on SAP BTP with CAP and SAP AI Core (RA0005)](https://architecture.learning.sap.com/docs/ref-arch/39eb58)
- The SAP Knowledge Graph "Structures 7.3 million data fields and 452,000 tables into an explicit ontology". — [RA0039](https://architecture.learning.sap.com/docs/ref-arch/5hj89h)
- CAP models HANA vectors as a `Vector` type, with in-database embeddings via `vector_embedding(<text>, 'DOCUMENT'|'QUERY', 'SAP_GXY.20250407')` and `cosine_similarity` / `l2distance` queries. — [CAP docs: AI guide index](https://github.com/cap-js/docs/blob/main/guides/ai/index.md); [CAP docs: Vector Embeddings](https://github.com/cap-js/docs/blob/main/guides/ai/embeddings.md)

#### SAP AI Launchpad
- AI Launchpad has a Standard plan only, metered per "tenant": "A fixed price is charged each month for every subaccount". The plan includes "Access to the generative AI hub". The free plan was discontinued 2026-05-22. — [AI Launchpad: Service Plans](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-launchpad/service-plans-ec1717d.md); [AI Launchpad: Metering and Pricing](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-launchpad/metering-and-pricing-b363ad6.md); [What's New for SAP AI Launchpad](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-launchpad/what-s-new-for-sap-ai-launchpad-8910a9b.md)
- Recent Launchpad changes:
  - PDF upload in Chat (2026-03-16).
  - Rate-limit increase requests from the Administration app (2026-05-08).
  - The model library shows the "token cost factor" instead of capacity units (2026-09-07).
  - "Prompt storage has been retired" in favour of prompt templates (2026-09-29).
  - Source: [What's New for SAP AI Launchpad](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-launchpad/what-s-new-for-sap-ai-launchpad-8910a9b.md)

#### Custom model training and serving (predictive ML) on AI Core
- Custom AI "incur[s] compute, storage, and baseline costs", with baseline charged hourly up to 730 hours. When only foundation models and grounding are used, "the platform waives compute, storage, and baseline costs". — [Metering and Pricing for SAP AI Core](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/metering-and-pricing-for-sap-ai-core-1e6cbac.md)
- Instance types and CU per node-hour: Starter 0.1952, Basic 0.39, Basic 8x 3.0627, Infer-S 1.0268, Infer-M 1.552, Infer-L 2.4582, Train-L 5.5508. Storage is 0.0003 CU per GB-hour and Baseline 1.2241 CU per tenant-hour. The SLA is 99.7%. — [SAP BTP Service Description Guide v8-2026, §15–16](https://assets.cdn.sap.com/agreements/product-use-and-support-terms/service-description-guides/sap-business-technology-platform-service-description-guide-english-v8-2026.pdf)
- AI Core's audit log covers executions (training), deployments (serving), ArgoCD applications, Git repositories, object-store and docker-registry secrets, and resource groups. This reflects the GitOps-based training and serving model. — [SAP AI Core: Auditing and Logging](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/auditing-and-logging-information-e19844a.md)
- Related additions: mTLS certificate secrets (2026-04-27), Dataset API support for Alicloud OSS and OpenStack Ceph (2026-08-13), and real-time execution progress (2026-04-27). A tenant can have at most 50 resource groups and at most five tenant-wide generic secrets. — [What's New](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/what-s-new-for-sap-ai-core-b7f76ad.md); [Service Plans](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/service-plans-c7244c6.md)

#### SAP Cloud SDK for AI, CAP plugins and agent frameworks
- SAP calls the SAP Cloud SDK for AI "the official SDK for SAP AI Core, generative AI hub, and orchestration", in JavaScript, Java and Python. The Python SDK comes as three distributions: `sap-ai-sdk-base`, `sap-ai-sdk-core` and `sap-ai-sdk-gen`. `sap-ai-sdk-gen` includes "native SDK libraries and LangChain". LiteLLM is also listed. — [SAP AI Core: Libraries and SDKs](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/libraries-and-sdks-499309d.md)
- **JS SDK v2.18.0** packages: ai-api, context-registry, core, document-grounding, foundation-models, **langchain**, llm-batch, openai, orchestration, prompt-registry, **rpt** and **tabular-orchestration**. — [SAP/ai-sdk-js](https://github.com/SAP/ai-sdk-js); [orchestration package.json](https://github.com/SAP/ai-sdk-js/blob/main/packages/orchestration/package.json)
- The JS LangChain client depends on `@langchain/core` ^1.2 and `langchain` ^1.5. Its changelog notes support for `bindTools()` and for auto-streaming "(e.g., transparently by LangGraph)", plus a fix "to prevent AI Core 400 errors when MCP tools return empty results". — [ai-sdk-js langchain CHANGELOG](https://github.com/SAP/ai-sdk-js/blob/main/packages/langchain/CHANGELOG.md)
- Java SDK: the README lists Spring AI ≥ 1.0.0 integration, and the build uses Spring AI 2.1.0. — [SAP/ai-sdk-java README](https://github.com/SAP/ai-sdk-java/blob/main/README.md); [pom.xml](https://github.com/SAP/ai-sdk-java/blob/main/pom.xml)
- Python: `sap-ai-sdk-gen` 7.5.0 depends on langchain ~1.4, with google and amazon extras. — [ai-sdk-python gen pyproject](https://github.com/SAP/ai-sdk-python/blob/main/packages/gen/pyproject.toml)
- SAP's pro-code agent reference says the SDK "integrates with popular agent frameworks like LangGraph, AG2 (AutoGen), CrewAI, Smolagents". Agents deploy "to a customer-managed subaccount on SAP Business AI Platform (Cloud Foundry or Kyma runtime)" and expose A2A endpoints to Joule. — [RA0029 Custom Pro-Code AI Agents](https://architecture.learning.sap.com/docs/ref-arch/7b6426)
- **CAP AI plugins (capire, Nov 2026):**
  - `@cap-js/mcp` (Node) / `cds-adapter-mcp` (Java) is the "MCP Adapter". `@mcp`-annotated services get "an MCP server per CAP service" with generic `describe`, `query` and `call` tools. — [CAP docs: CAP-level MCP Services](https://github.com/cap-js/docs/blob/main/guides/ai/cap-mcp.md)
  - `@cap-js/agents` / `cds-adapter-agent` turns `@agent` services into A2A agents. It auto-generates MCP tools and "creates a ReAct loop". `@agent.hitl` marks human-in-the-loop actions and is "not yet supported by CAP Java". The chat preview is labelled **[Alpha]**. CAP Java does not yet support "persistent chat history, telemetry, quotas, content filtering, audit logging and data privacy features". — [CAP docs: CAP-level Agents](https://github.com/cap-js/docs/blob/main/guides/ai/cap-agents.md)
  - `@cap-js/ai` provides local SQLite embeddings ("experimental and intended for local development only", tagged **[Beta]**) and requires `@sap/cds` ^10.1. — [CAP docs: Vector Embeddings](https://github.com/cap-js/docs/blob/main/guides/ai/embeddings.md)
  - `@cap-js/mcp-server` serves "AI-assisted *development* of CAP projects". — [CAP docs: CAP-level MCP Services](https://github.com/cap-js/docs/blob/main/guides/ai/cap-mcp.md)
- `SAP/cap-llm-plugin` offers anonymization "leveraging SAP HANA Cloud Data Anonymization", embeddings and chat completion via AI Core, HANA vector similarity search, and a "single RAG retrieval method". — [SAP/cap-llm-plugin README](https://github.com/SAP/cap-llm-plugin)

#### Audit logging and HR-relevant governance
- AI Core audit logs record **security/admin events**, such as secrets, resource groups, deployments, executions, ArgoCD applications, repositories and tenant provisioning. The list does not include prompt or completion content. — [SAP AI Core: Auditing and Logging](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/auditing-and-logging-information-e19844a.md)
- SAP AI Agent Hub, part of SAP's agent governance architecture, offers "risk assessment, verification, and EU AI Act compliance classification" and a registry of "agents, MCP servers, and LLMs". The architecture pages warn that "Some components… are not yet generally available". — [SAP Architecture Center: SAP AI Agent Hub (RA0039)](https://architecture.learning.sap.com/docs/ref-arch/jfhsd9); [RA0039 overview](https://architecture.learning.sap.com/docs/ref-arch/5hj89h)

### Inferences
- **HR masking gap:** for German, French or other non-English employee names and non-US addresses, the built-in detectors are not documented to work. HR builders should add regex custom entities, pre-mask in the app (for example with cap-llm-plugin and HANA anonymization), or rely on pseudonymized IDs from SuccessFactors instead of names.
- **Leak path:** enabling input translation sends unmasked prompt text to SAP Translation Hub before masking runs. For HR data, either disable input translation or pre-mask.
- Pseudonymization is the right default for HR assistants that must return names to the authorized user. Anonymization suits analytics and summarization.
- Document Grounding cannot connect to SuccessFactors directly. HR policy documents in SharePoint, Work Zone or Document Management service can be grounded natively. Employee-specific SF data needs custom retrieval, via the Vector API, HANA Cloud vectors or tool calls to the OData APIs at runtime under the user's permissions. The last option fits SF RBP best (see Q3 and Q5).
- Because inference observability stores payloads, enabling it for HR prompts creates a new store of personal data that falls under retention and DPP obligations.

### Gaps
- I did not find an SAP HR-specific AI-ethics document, such as one covering employment decisions or works-council requirements. The AI Agent Hub's EU AI Act classification is the only EU AI Act-specific SAP mechanism found.
- Llama Guard 3's full category list and the Granite Guardian categories were truncated in my extraction.
- HANA Cloud SQL reference details (REAL_VECTOR/HALF_VECTOR types, HNSW index, dimension limits) were not read from the HANA docs. Only the CAP and Architecture Center summaries above were used.
- "Context Registry" appears as a new AI Core component for tabular AI, managing "data source connectivity, schema metadata, and scenario configuration". Its GA status was not checked beyond the feature-availability table.

## 3. What are the practical limits of SuccessFactors APIs for AI use cases: coverage gaps per module, throttling, data permissions?

### Takeaway
2026 brought three constraints for AI builders on SuccessFactors:
- **API rate limiting under the SAP API Policy.** Rate-limit headers have applied to all tenants since release 2608 (17 Aug 2026). Hard HTTP 429 enforcement is announced for a later phase, and third-party sources cite 13 Nov 2026 and 1 Jan 2027.
- **Retirement of HTTP Basic Authentication** for APIs on 20 Nov 2026 (SAP KBA), which leaves OAuth 2.0 SAML bearer and principal propagation.
- **Module caveats.** Learning OData is not meant for bulk extraction. Recruiting OData export cannot be target-restricted by RBP, and SAP is replacing SF Recruiting with SmartRecruiters. Performance-form APIs have known gaps.

Bulk "extract everything into a vector store" designs collide with all three.

### Cited Findings

#### API families and authentication
- SAP's rate-limit FAQ KBA tags OData v2, OData v4, SFAPI/SOAP API, SCIM and the Learning OData APIs (LOD-SF-LMS-ODA) as the API families concerned. — [SAP KBA 3792944 (preview)](https://userapps.support.sap.com/sap/support/knowledge/en/3792944)
- **Basic Auth:** "Access to APIs that rely on HTTP Basic Authentication will be discontinued on November 20, 2026" (KBA preview). — [SAP KBA 3724884](https://userapps.support.sap.com/sap/support/knowledge/en/3724884)
  - Conflicting date: an Okta help page says Basic Authentication is scheduled for deletion on 12 Nov 2027. — [Okta: Configure OAuth 2.0 with SAML for SAP SuccessFactors](https://help.okta.com/oie/en-us/content/Topics/provisioning/sfec/sfec-configure-oauth2.htm)
- **[Third-party]** Oracle's adapter docs list the retirement of SOAP-based Employee Central SFAPIs, except CompoundEmployee. — [Oracle Integration docs](https://docs.oracle.com/en/cloud/paas/application-integration/successfactors-adapter/retirement-sap-successfactors-basic-authentication-employee-central-sfapis-except-compoundemployee-legacy-people-profile-configuration-api.html)
- For BTP extensions, SAP supports "OData access with OAuth 2.0 SAML bearer assertion" and "OData access with OAuth 2.0 SAML bearer assertion with technical user". — [BTP docs: Create a Service Instance to Consume the SuccessFactors OData API](https://github.com/SAP-docs/btp-cloud-platform/blob/main/docs/40-extensions/create-a-service-instance-to-consume-the-sap-successfactors-hxm-suite-odata-api-46c5ea1.md)
- The technical-user option maps to the destination's `systemUser`, which "is deprecated and will be removed soon. We recommend that you work on behalf of specific (named) users instead of working with a technical user". — [BTP docs: API Access Configuration JSON File](https://github.com/SAP-docs/btp-cloud-platform/blob/main/docs/40-extensions/api-access-configuration-json-file-543fbd6.md)

#### Throttling and the SAP API Policy
- Per the KBA preview: "Starting with the 2608 release (August 17, 2026)… applies standardized rate-limit response headers to all API responses for existing tenants". Responses carry "RateLimit-Policy and RateLimit headers". "In a later phase, requests that exceed a hard limit will be rejected with HTTP 429 (Too Many Requests)". No numeric limits are shown in the preview. — [SAP KBA 3792944](https://userapps.support.sap.com/sap/support/knowledge/en/3792944)
- **[Third-party]** Redress Compliance (Sept 2026) cites "600 requests a minute per tenant", "soft limits live since August 17" and "hard 429s from November 13 and January 1, 2027". It says the SAP API Policy "restricts you to published APIs, introduces fair use throttling and routes agentic AI through SAP's own pathways". It does not cite an SAP document. — [Redress Compliance research note](https://redresscompliance.com/research-notes/sap-api-policy-successfactors-rate-limits)
  - A search-result summary of Redress's PDF also cites 75 requests/minute for the SOAP endpoint and 25 to 50 per minute for FormHeader/FormContent. This is unverified. — [Redress PDF](https://redresscompliance.com/assets/docs/research-notes/sap-api-policy-successfactors-rate-limits.pdf)
- Learning OData APIs "were already operating under API rate limits" before the 2026 announcement (KBA, via search summary). — [SAP KBA 3159263](https://userapps.support.sap.com/sap/support/knowledge/en/3159263)
- **[Older]** Search results surfaced an earlier, undated SAP statement that rate limiting for OData and SFAPI had been "postponed indefinitely". KBA 3792944 supersedes it. The attribution is uncertain; it was possibly this SAP Community blog. — [SAP Community: Rate limiting on SAP SuccessFactors APIs](https://groups.community.sap.com/t5/human-capital-management-blogs-by-sap/rate-limiting-on-sap-successfactors-apis/ba-p/13530826)
- SAP's own MCP guidance requires third-party MCP access to meet three conditions: "the SAP API Policy is adhered to in full… rate limits of the underlying SAP APIs are respected". MCP-level limits "must not exceed the quota or throttling limits of the underlying SAP APIs". — [SAP Architecture Center: Third-Party MCP Access to SAP Solutions](https://architecture.learning.sap.com/docs/ref-arch/137800)
- CAP's MCP adapter README warns: "The SAP API Policy remains applicable even when exposing data via MCP". — [cap-js/mcp README](https://github.com/cap-js/mcp)

#### Module-specific coverage gaps (KBAs, mostly seen via search-result summaries)
- **Learning:** the Learning OData APIs are "not, however, designed for extracting or importing high-volume data". SAP recommends Learning Data Services for bulk extraction. — [SAP KBA 2516640](https://userapps.support.sap.com/sap/support/knowledge/en/2516640); [SAP KBA 3495425](https://userapps.support.sap.com/sap/support/knowledge/en/3495425)
  - A qualification integration flow cannot transfer more than 1,000 records into HCM. — [SAP KBA 2925125](https://userapps.support.sap.com/sap/support/knowledge/en/2925125)
- **Recruiting:**
  - The OData API covers export, create and update, "but does not replace the SFAPI solution". — [SAP KBA 2341070](https://userapps.support.sap.com/sap/support/knowledge/en/2341070)
  - "Recruiting OData export permissions are not requiring target, so restricting data access using the Role-Based Permission (RBP) is not possible". — [SAP KBA 3469721](https://userapps.support.sap.com/sap/support/knowledge/en/3469721)
- **Recruiting's future:**
  - SAP completed the SmartRecruiters acquisition on 11 Sep 2025. SmartRecruiters continues as a standalone, interoperable recruiting solution. — [SAP News](https://news.sap.com/2025/09/sap-completes-smartrecruiters-acquisition/)
  - CIO (Oct 2025) reports that SmartRecruiters will entirely replace the SuccessFactors recruiting module, with 3 to 5 years for migration. — [CIO](https://www.cio.com/article/4068172/sap-sets-timeline-to-replace-successfactors-recruiting-module-with-smartrecruiters.html)
  - SAP Architecture Center content contributed by partner SD Worx labels "Recruiting Management (legacy, replaced by SmartRecruiters)". — [SAP Architecture Center: SAP SuccessFactors HXM Suite RA (RA0028)](https://architecture.learning.sap.com/docs/ref-arch/14d25a)
- **Performance forms:**
  - Form data is readable via OData. Since 1H 2025, updates to Goal and Competency sections are blocked before the form start date when "Enforce Start Date" is on. — [SAP KBA 3704169](https://userapps.support.sap.com/sap/support/knowledge/en/3704169)
  - One KBA reports the OData API returning a blank competency "Official rating". — [SAP KBA 3643854](https://userapps.support.sap.com/sap/support/knowledge/en/3643854)

#### Permissions, MDF, provisioning and UI integration
- Registering SF in BTP requires an SF user with "*Admin Access to MDF OData API*" (Metadata Framework) and "*Create Integration with SAP BTP*" (Manage Extensions on SAP BTP) permissions in **Extension Center**. — [BTP docs: Register an SAP SuccessFactors System](https://github.com/SAP-docs/btp-cloud-platform/blob/main/docs/40-extensions/register-an-sap-successfactors-system-in-a-global-account-in-sap-btp-e956ba2.md)
- The Meta Data Framework (MDF, "Generic Objects") "contains most of the configuration" of Employee Central. The legacy Corporate Data Model (Foundation Objects) is "mostly replaced" by MDF, but some objects are not yet migrated. Positions are "the heart of the structure". — [SAP Architecture Center: Employee Central Data Model (RA0028)](https://github.com/SAP/architecture-center/blob/dev/docs/ref-arch/RA0028/1-employee-central/readme.md)
- **UI integration (search-result summaries of SAP KBAs; specific KBAs not fetched):**
  - UI Integration Cards are recommended for showing data from a side-by-side BTP extension, such as a CAP or SAP Build app, rather than building cards directly on SF APIs. — [SAP KBA 3772288 (search result)](https://userapps.support.sap.com/sap/support/knowledge/en/3772288)
  - Cards can be placed on Full Profile, Spotlight and the Latest Home Page (web-only). — [SAP KBA 3772288 (search result)](https://userapps.support.sap.com/sap/support/knowledge/en/3772288)
  - Custom JavaScript needs an SAP feature toggle. — [SAP KBA 3772288 (search result)](https://userapps.support.sap.com/sap/support/knowledge/en/3772288)
  - Setup runs through Extension Center with an integration token. — [SAP KBA 3772288 (search result)](https://userapps.support.sap.com/sap/support/knowledge/en/3772288)
  - Known issues: a custom BTP app may be missing from IAS dependencies, and legacy HTML/iframe custom cards have limits. — [SAP KBA 3778622](https://userapps.support.sap.com/sap/support/knowledge/en/3778622); [SAP KBA 3033503](https://userapps.support.sap.com/sap/support/knowledge/en/3033503)
  - The Organizational Updates section holds 100 custom cards and shows at most 16. — [SAP KBA 2988059](https://userapps.support.sap.com/sap/support/knowledge/en/2988059)
- SAP Build Work Zone has an "SAP SuccessFactors Work Zone" edition alongside the standard and advanced editions, with onboarding and crossboarding guided experiences. — [SAP Architecture Center: Central entry point with SAP Build Work Zone (RA0010)](https://architecture.learning.sap.com/docs/ref-arch/1a8cb9)
- A Joule Work FAQ says Joule Work "can surface authorized data, insights, and actions from SuccessFactors… It should not be assumed that every SuccessFactors scenario is automatically available". — [SAP Architecture Center: AI-native North Star FAQ](https://github.com/SAP/architecture-center/blob/dev/docs/north-star-arch/ai-native-northstar-arch/15-frequently-asked-questions/readme.md)
- **Clean core:** SAP's BTP docs frame the approach as "extend SAP SuccessFactors systems without disrupting the performance and the core processes", that is, side-by-side extensions on BTP. — [BTP docs: Extending SAP SuccessFactors](https://github.com/SAP-docs/btp-cloud-platform/blob/main/docs/40-extensions/extending-sap-successfactors-in-the-cloud-foundry-and-kyma-environment-9e33934.md)

### Inferences
- Any SF integration still on Basic Auth is likely broken or about to break as of 29 Nov 2026. New AI integrations should use OAuth 2.0 SAML bearer with named-user propagation, since the technical-user `systemUser` is deprecated.
- Designs should favour **on-demand, user-scoped OData calls** (tool calling or MCP) over nightly bulk replication into vector stores. Bulk replication runs into rate limits and API-policy fair-use rules, and it loses RBP filtering at query time. Where bulk is needed, use SAP's sanctioned extract paths, such as Learning Data Services or BDC data products (see Q6).
- Recruiting AI built on SF Recruiting OData has a shelf-life risk because of SmartRecruiters. It also has an RBP gap, since export cannot be target-filtered, so the app itself must enforce data minimisation.

### Gaps
- I could not obtain SAP's official per-API numeric rate limits. The help.sap.com "Rate Limits" guide is referenced by KBA 3792944, but the full KBA needs a login.
- No primary SAP matrix of OData v2 vs v4 vs SFAPI coverage per module was retrieved. API Business Accelerator Hub listings were not checked.
- I did not retrieve an SAP document that defines what SAP API Policy v4/2026 allows for AI/LLM data use. Redress's reading ("routes agentic AI through SAP's own pathways") is third-party and needs verification against the policy text.
- A SuccessFactors-specific clean-core guidance document was not found.

## 4. How do Intelligent Services events let a BTP app react to HR events such as hire, termination or job change?

### Takeaway
SuccessFactors publishes Intelligent Services (ISC) events, for example Hire and New Hire Employment, over HTTP. You can attach an outbound integration to them: an Integration Center integration with an Intelligent Services trigger, or an event connector to Cloud Integration. SAP's reference pattern sends the event to SAP Integration Suite. There it is enriched with OData lookups and published to SAP Integration Suite, advanced event mesh (or SAP Event Mesh) queues. BTP apps, agents and third-party tools subscribe from there. The event payload is usually thin, so the consumer must call back to OData for details under proper authentication.

### Cited Findings
- SAP Architecture Center EDA "Use Case 2: Event-Based SAP SuccessFactors Integration" diagram:
  1. "Event triggered from SAP SuccessFactors" (labelled "New Hire Employment").
  2. SAP Integration Suite / Cloud Integration "Enrich Employee Data" via API.
  3. "Publish Event" to "SAP Integration Suite, advanced event mesh" message queues.
  4. Consumers: "SAP Systems", "Third-party HR", "Productivity Tools – Slack, MS Teams" and email ("Send HR Data across different third-party systems").
  - Source: [SAP Architecture Center: SAP EDA Patterns (RA0001)](https://architecture.learning.sap.com/docs/ref-arch/6de922); [diagram source](https://github.com/SAP/architecture-center/blob/dev/docs/ref-arch/RA0001/3-sap-eda-patterns/drawio/eda_pattern2_sf.drawio)
- A 2023 SAP blog (via search summary) configures a **Hire** event in the Intelligent Services Center, with an event connector delivering it to a Cloud Integration flow in real time. It notes the flow can be decoupled by sending events to Event Mesh topics or queues. — [SAP blog: Send SuccessFactors events in real time to CPI using ISC (2023)](https://blogs.sap.com/2023/05/15/how-to-send-successfactors-events-in-real-time-to-cpi-using-intelligent-services-center/)
- An SAP blog on advanced event mesh (via search summary) says SuccessFactors already ships Intelligent Services events using HTTP-based delivery. It walks through configuring an integration with trigger type "Intelligent Services". — [SAP blog: AEM using SAP SuccessFactors](https://blogs.sap.com/t5/technology-blogs-by-sap/sap-integration-suite-advanced-event-mesh-using-sap-successfactors/ba-p/13558143)
- **[Third-party]** SAP Press says every Intelligent Services event can be exposed through SAP Event Mesh, as notification or data events. — [SAP Press: What is SAP Event Mesh](https://blog.sap-press.com/what-is-sap-event-mesh)
- Some ISC events cannot trigger an Integration Center integration (KBA, via search summary), which implies the others can. — [SAP KBA 2818468](https://userapps.support.sap.com/sap/support/knowledge/en/2818468)
- **[Older]** A KBA says Integration Center did not yet support integration with Event Hub/Event Mesh directly. — [SAP KBA 3479598](https://userapps.support.sap.com/sap/support/knowledge/en/3479598)
- **[Archived]** SAP's sample "Create a Project Management Application consuming Business Events from SAP SuccessFactors and Event Mesh" is marked "ARCHIVED – NO MAINTENANCE". SAP points to the BTP Developer Guide samples instead. — [SAP-samples/cloud-sf-extension-cap-sample](https://github.com/SAP-samples/cloud-sf-extension-cap-sample)
- Metering: SAP Event Mesh is billed per Gigabyte ("total inbound and outbound data processed… in a month") with a 99.95% SLA. — [SAP BTP Service Description Guide v8-2026, §64](https://assets.cdn.sap.com/agreements/product-use-and-support-terms/service-description-guides/sap-business-technology-platform-service-description-guide-english-v8-2026.pdf)
- SAP Architecture Center positions SAP Integration Suite as "connecting agents to live business events, APIs, and workflows… Event-driven integration gives agents current operational context". — [RA0039](https://architecture.learning.sap.com/docs/ref-arch/5hj89h)

### Inferences
- A typical "react to hire" AI feature works like this:
  1. The ISC Hire event goes via Integration Center or an event connector to Integration Suite, where an iFlow enriches it with OData (Cloud Integration).
  2. The enriched event is published to an AEM queue.
  3. A CAP or agent app on BTP consumes it and calls Generative AI Hub to draft welcome or onboarding content, or to trigger a Joule or agent task.
  4. The app writes results back via OData or MDF, or surfaces them as a home-page card or Work Zone content.
- Termination and job-change events would follow the same path. Which events can drive Integration Center is limited by KBA 2818468.

### Gaps
- I did not get the authoritative list of ISC event types, such as termination, job change, manager change and leave of absence, or their payload schemas from help.sap.com. The newer SAP Community post "Why event-enabling SuccessFactors with SAP BTP advanced event mesh is a…" returned HTTP 403. — [SAP Community (403)](https://community.sap.com/t5/technology-blog-posts-by-sap/why-event-enabling-successfactors-with-sap-btp-advanced-event-mesh-is-a/ba-p/14020592)
- Whether Integration Center can now publish directly to Event Mesh or AEM without Integration Suite in between is unresolved, because KBA 3479598 may be outdated.
- The authentication options for event delivery (OAuth, basic or certificate on the receiving endpoint) after the Basic Auth retirement were not verified.

## 5. Are there official or community MCP servers for SuccessFactors or SAP OData services? How do agents on BTP call SuccessFactors securely?

### Takeaway
I found **no SAP-published, SuccessFactors-specific MCP server** for customer use. SAP offers three related things:
- MCP servers it provides inside Joule Studio for Joule agents.
- A customer-managed **MCP Gateway in SAP Integration Suite** that exposes SAP and non-SAP APIs, OData included, as governed MCP tools.
- CAP's `@cap-js/mcp` adapter, which turns any CAP service, including one wrapping SF OData, into an MCP server.

Third-party SF MCP servers exist (StackOne, Composio, Apideck, CData, Merge, and the open-source SF-MCP). SAP's guidance puts all their risk on the customer.

Secure calls rest on a chain: Extension Center registration, then the SuccessFactors Extensibility `api-access` destination using OAuth 2.0 SAML bearer with **named-user principal propagation**, so SF RBP applies. For agents, SAP adds token exchange that carries both agent and user identity via SAP Cloud Identity Services (IAS). The SAP-managed **Agent Gateway** is **not yet GA**.

### Cited Findings

#### SAP's MCP positioning
- "Connecting an MCP server directly to raw SAP transactional APIs without semantic enrichment leads to poor entity discovery accuracy, excessive token consumption and, for write operations, a significant risk of incorrect business transactions. SAP-provided MCP servers via Joule Studio for Joule agents address this… Customer-operated MCP servers carry these risks in full." — [SAP Architecture Center: Third-Party MCP Access to SAP Solutions](https://architecture.learning.sap.com/docs/ref-arch/137800)
- SAP defines two third-party patterns, each with full customer responsibility:
  - Pattern 1: an external MCP server on a third-party platform.
  - Pattern 2: a custom MCP server on a customer-managed subaccount (Cloud Foundry, Kyma or containers). This "reduces infrastructure risk but does not automatically provide governance tooling".
  - Source: [RA0029: Third-Party MCP Access](https://architecture.learning.sap.com/docs/ref-arch/137800)
- **MCP Gateway in SAP Integration Suite** is a "customer-managed platform" that exposes "SAP and non-SAP APIs as governed, MCP-compliant tools". It covers "SAP APIs (cloud and on-premise), third-party APIs, external MCP servers, and integration flows" with "security, rate limiting, observability and lifecycle management built in — without requiring custom MCP server development". SAP prioritizes A2A via the Agent Gateway for multi-agent collaboration. — [SAP Architecture Center: A2A and MCP for AI Agent Interoperability](https://architecture.learning.sap.com/docs/ref-arch/76ec36)
- **Status:** "Some components and capabilities of this reference architecture are not yet generally available (GA) — the current architecture reflects a transitional state". RA0029 sub-pages on Copilot Studio with MCP and on AWS, GCP and Azure integration state that "the Agent Gateway… is not yet GA". The GA status of the MCP Gateway itself is not stated explicitly in the text I read. — [RA0029 A2A and MCP](https://architecture.learning.sap.com/docs/ref-arch/76ec36); [RA0029 Copilot Studio with MCP](https://github.com/SAP/architecture-center/blob/dev/docs/ref-arch/RA0029/10-third-party-mcp-access/1-copilot-studio-with-mcp/readme.md); [RA0029 AWS integration](https://github.com/SAP/architecture-center/blob/dev/docs/ref-arch/RA0029/5-integrate-joule-agents-and-tools-into-your-ecosystem/1-aws-integration/readme.md)
- **Protocol volatility:** "A release candidate for a major revision of the MCP specification [2026-07-28] introduces breaking changes". — [RA0029: Third-Party MCP Access](https://architecture.learning.sap.com/docs/ref-arch/137800)
- **CAP:** `@cap-js/mcp` / `cds-adapter-mcp` serve `@mcp`-annotated CAP services via MCP, at the default path `/mcp/<service>`. `@cap-js/agents` serves `@agent` services via A2A at `/a2a/<service>`. CAP MCP services and agents can be used from SAP Joule Work and Joule Studio and deployed to the "SAP Joule Studio runtime", with governance via "SAP MCP Gateway". — [CAP docs: CAP-level MCP](https://github.com/cap-js/docs/blob/main/guides/ai/cap-mcp.md); [CAP docs: CAP-level Agents](https://github.com/cap-js/docs/blob/main/guides/ai/cap-agents.md); [CAP docs: Integration with Joule](https://github.com/cap-js/docs/blob/main/guides/ai/joule-integration.md)
- Other SAP MCP servers relevant to builders:
  - SAP HANA AI Toolkit Local MCP Server for HANA Cloud. — [SAP Architecture Center RA0033](https://architecture.learning.sap.com/docs/ref-arch/2ecb7e)
  - Developer-tool repos `cap-js/mcp-server`, `UI5/mcp-server` and `SAP/mdk-mcp-server`. I verified only that these exist; I did not read their READMEs. — [cap-js/mcp-server](https://github.com/cap-js/mcp-server); [UI5/mcp-server](https://github.com/UI5/mcp-server); [SAP/mdk-mcp-server](https://github.com/SAP/mdk-mcp-server)
- **[Third-party] community and commercial SF MCP servers** (from search summaries; security not verified):
  - StackOne: "111 pre-built actions", OData v2 entity reads, per-user OAuth. — [StackOne](https://stackone.com/connectors/sapsuccessfactors/mcp/)
  - Composio: hosted toolkit. — [Composio](https://composio.dev/toolkits/sap_successfactors)
  - SF-MCP: open source, self-hosted, 29 tools including OData querying, picklists and RBP lookups, with connection parameters passed on each call. — [SF-MCP on Glama](https://glama.ai/mcp/servers/@aiadiguru2025/sf-mcp/tree/5acb5cdf60ecce31afdcff7d775cca9db731b054)
  - Apideck: normalized HRIS/ATS schema. — [Apideck](https://www.apideck.com/mcp-server/sap-successfactors)
  - CData Connect AI: remote MCP endpoint. — [CData](https://www.cdata.com/kb/tech/sapsuccessfactors-cloud-ibm-watsonx-orchestrate.rst)
  - Merge. — [Merge](https://www.merge.dev/connectors/sapsf)

#### How BTP apps and agents call SuccessFactors securely
- Provisioning flow (BTP docs):
  1. Register the SF system in the BTP global account with a registration token that the SF admin uses in Extension Center. Systems "cannot [be] migrate[d]… between global accounts", and a global account can hold up to 1,000 unused tokens.
  2. Assign entitlements.
  3. Create a *SAP SuccessFactors Extensibility* instance with plan **api-access**. This auto-generates a subaccount HTTP destination.
  4. Configure SAML SSO between the subaccount and SF.
  - Source: [BTP docs: Extending SAP SuccessFactors](https://github.com/SAP-docs/btp-cloud-platform/blob/main/docs/40-extensions/extending-sap-successfactors-in-the-cloud-foundry-and-kyma-environment-9e33934.md); [Register an SAP SuccessFactors System](https://github.com/SAP-docs/btp-cloud-platform/blob/main/docs/40-extensions/register-an-sap-successfactors-system-in-a-global-account-in-sap-btp-e956ba2.md)
- With OAuth 2.0 SAML bearer (the user variant), "you must protect your application", meaning the logged-in user's identity is propagated. The technical-user variant (`systemUser`) is deprecated. — [Create a Service Instance…](https://github.com/SAP-docs/btp-cloud-platform/blob/main/docs/40-extensions/create-a-service-instance-to-consume-the-sap-successfactors-hxm-suite-odata-api-46c5ea1.md); [API Access Configuration JSON](https://github.com/SAP-docs/btp-cloud-platform/blob/main/docs/40-extensions/api-access-configuration-json-file-543fbd6.md)
- SuccessFactors uses SAP Cloud Identity Services, "IAS and IPS for login", with Identity Provisioning Service for "user lifecycle automation". — [RA0028 SuccessFactors HXM Suite](https://architecture.learning.sap.com/docs/ref-arch/14d25a)
- **Agent identity rule:** "An MCP server must never proxy the caller's auth token directly to a downstream API". It must instead "perform a token exchange" (RFC 8693) to get a scoped credential that "Carries the identity of the calling agent", "Retains the original user context for data access control and audit purposes" and "Is scoped to the minimum permissions required". The agent must be "a registered agent in SAP Cloud Identity Services". — [RA0029: Third-Party MCP Access](https://architecture.learning.sap.com/docs/ref-arch/137800); [RA0029: AI Agent Identity & Governance](https://architecture.learning.sap.com/docs/ref-arch/140bdb)
- Further controls: store "SAP API keys, OAuth client secrets and certificates in a dedicated secrets store (e.g., SAP Credential Store…)", enforce TLS 1.2+, validate tool inputs, and follow the OWASP MCP Top 10. — [RA0029: Third-Party MCP Access](https://architecture.learning.sap.com/docs/ref-arch/137800)
- In Joule Work, "SAP SuccessFactors solutions… are connected to Joule through SAP-managed integrations; the Agent Gateway handles all runtime connectivity with centralized authentication, principal propagation, and policy enforcement". — [SAP Architecture Center: Joule Work (RA0039)](https://architecture.learning.sap.com/docs/ref-arch/bc7811)
- **[EAC]** "The SAP-managed Autonomous Suite is currently in Early Adopter Care (EAC)… integrations start with SAP S/4HANA Cloud Public Edition, SAP SuccessFactors, and SAP Sales Cloud v2". — [SAP Architecture Center: SAP-managed IAM, SCI centrally leading](https://github.com/SAP/architecture-center/blob/dev/docs/ref-arch/RA0039/9-sap-managed-iam/3-sci-centrally-leading/readme.md)
- **[Not yet GA]** Next-generation agents are "built on Joule Studio 2.0 which is yet to be made generally available (GA)". — [SAP Architecture Center: AI Agent Behavior Mining (RA0029)](https://architecture.learning.sap.com/docs/ref-arch/3c8d50)

### Inferences
- The officially sanctioned way to give a custom BTP agent SuccessFactors tools today has three parts:
  1. A CAP service that consumes SF OData through the SuccessFactors Extensibility destination, with named-user SAML bearer propagation so SF enforces RBP.
  2. Exposure of that service via `@cap-js/mcp` or `@cap-js/agents`, or via the Integration Suite MCP Gateway.
  3. Consumption by LangGraph or Joule Studio agents.
- Raw third-party SF MCP servers that take credentials per call, or that use one technical user, conflict with SAP's "never proxy tokens" and least-privilege guidance. They also conflict with the deprecation of the technical-user mode.
- For RBP to hold in agent scenarios, the token reaching SF must carry the end user. Agent-level attribution requires the IAS token-exchange flows that SAP describes as "transitional" or not yet GA.

### Gaps
- I found no SAP statement or roadmap item for a dedicated SAP-managed SuccessFactors MCP server for customer or third-party agents, beyond the "SAP-provided MCP servers via Joule Studio".
- The GA date and pricing of the MCP Gateway in SAP Integration Suite could not be confirmed.
- I did not test whether SF's OAuth 2.0 SAML bearer flow can be fed by an IAS token-exchange (RFC 8693) result in practice.

## 6. Which reference architectures and samples exist specifically for SuccessFactors + GenAI on BTP?

### Takeaway
There is **no SAP reference architecture or SAP-samples repo dedicated to "SuccessFactors + GenAI"**. Builders combine four kinds of material:
- SAP's generic GenAI/RAG architectures (RA0005), agent architectures (RA0029, RA0039) and the EDA pattern for SuccessFactors events (RA0001).
- The SuccessFactors HXM reference architecture (RA0028), which covers the data model rather than AI.
- GenAI samples: btp-cap-genai-rag, cap-llm-plugin-samples, agent-interoperability, btp-joule-a2a-pro-code-agent and joule-a2a-agent-toolkit.
- SuccessFactors-extension tutorials and missions on developers.sap.com. The older SF Event Mesh sample is archived.

### Cited Findings

#### SAP Architecture Center (architecture.learning.sap.com; repo commit 2026-11-27)
- **RA0028 "SAP SuccessFactors HXM Suite Reference Architecture"**, partner content by SD Worx, with sub-pages on the EC Data Model and EC Payroll. It covers modules, IAS/IPS and Joule "as an integrated agent", but no GenAI extension patterns. — [RA0028](https://architecture.learning.sap.com/docs/ref-arch/14d25a)
- **RA0005 "Generative AI on SAP BTP with CAP and SAP AI Core"** has four sub-pages: Basic Prompting, "Embeddings & Semantic Search on SAP HANA Cloud", "Retrieval Augmented Generation (RAG) on SAP BTP" and "Vibe Coding with Cline and SAP AI Core". — [RA0005](https://architecture.learning.sap.com/docs/ref-arch/39eb58); [RAG](https://architecture.learning.sap.com/docs/ref-arch/8063d2)
- **RA0029 "Agentic AI & AI Agents on SAP Business AI Platform"** has these sub-pages: A2A and MCP; Building AI Agents with Joule Studio; Custom Pro-Code AI Agents; Integrating AI Agents with Joule (outbound A2A); Integrating Joule Agents into your ecosystem (inbound A2A); AI Agents for Structured Data on Datasphere; Agentic Engineering for SAP Extensions; AI Agent Identity & Governance; Agent Behavior Mining; Third-Party MCP Access; and Third-Party A2A & Token Exchange. — [RA0029](https://architecture.learning.sap.com/docs/ref-arch/98efa0)
- **RA0039 "SAP Business AI Platform"** has sub-pages including Joule Studio, Joule Work, SAP-managed IAM, SAP AI Agent Hub and SAP-managed Task Center. The AI Agent Hub maps agents to SuccessFactors org structures: "Org chart integration; agent-to-workforce mapping and skills planning". — [RA0039](https://architecture.learning.sap.com/docs/ref-arch/5hj89h); [AI Agent Hub](https://architecture.learning.sap.com/docs/ref-arch/jfhsd9)
- **RA0001 EDA**, Use Case 2: "Event-Based SAP SuccessFactors Integration" (see Q4). — [RA0001 patterns](https://architecture.learning.sap.com/docs/ref-arch/6de922)
- The AI Golden Path GenAI page says the framework is runtime-agnostic (Cloud Foundry or Kyma) and suits "integrating with SAP S/4HANA, SAP SuccessFactors, or SAP Ariba" via "OData or REST services… leveraging destinations". — [SAP Architecture Center: AI Golden Path – GenAI applications](https://github.com/SAP/architecture-center/blob/dev/docs/golden-path/ai-golden-path/2-build-and-deliver/3-genai-applications/readme.md)
- Other relevant entries:
  - RA0030 SAP Document AI. — [RA0030](https://architecture.learning.sap.com/docs/ref-arch/766aa3)
  - RA0033 HANA AI Toolkit MCP server. — [RA0033](https://architecture.learning.sap.com/docs/ref-arch/2ecb7e)
  - RA0013 Business Data Cloud. — [RA0013](https://architecture.learning.sap.com/docs/ref-arch/e1732d)
  - RA0024 Joule. — [RA0024](https://architecture.learning.sap.com/docs/ref-arch/464deb)
  - RA0010 Work Zone. — [RA0010](https://architecture.learning.sap.com/docs/ref-arch/1a8cb9)
  - RA0018 SAP Build Process Automation. — [RA0018](https://architecture.learning.sap.com/docs/ref-arch/b86487)
  - RA0040 Training-Free Predictive Analytics over a Semantic Lakehouse. — [RA0040](https://architecture.learning.sap.com/docs/ref-arch/a45y7d)

#### SAP-samples and SAP GitHub repos (existence verified 29 Nov 2026; descriptions from READMEs)
- **btp-cap-genai-rag** ("GenAI Mail Insights"): a CAP app using GenAI Hub, LangChain in CAP and RAG, following the reference architecture. — [SAP-samples/btp-cap-genai-rag](https://github.com/SAP-samples/btp-cap-genai-rag)
- **agent-interoperability**: "hands-on recipes for connecting AI agents from non-SAP platforms – initially Amazon Web Services, Google Cloud and Microsoft – to AI agents running on the SAP Business AI Platform through the SAP Agent Gateway". — [SAP-samples/agent-interoperability](https://github.com/SAP-samples/agent-interoperability)
- **btp-joule-a2a-pro-code-agent**: a "Reference Implementation for A2A-Compliant Pro-Code Agents on SAP BTP with Joule Integration and RPT-1". — [SAP-samples/btp-joule-a2a-pro-code-agent](https://github.com/SAP-samples/btp-joule-a2a-pro-code-agent)
- **joule-a2a-agent-toolkit**: a Claude Code plugin that "Scaffolds a complete LangGraph agent with A2A support (Express or CAP), CF manifest/MTA, and Joule capability YAML". — [SAP-samples/joule-a2a-agent-toolkit](https://github.com/SAP-samples/joule-a2a-agent-toolkit)
- Further GenAI samples (existence verified):
  - btp-genai-starter-kit ("a quick way to learn how to use generative AI with BTP services"). — [btp-genai-starter-kit](https://github.com/SAP-samples/btp-genai-starter-kit)
  - btp-cap-genai-semantic-search. — [btp-cap-genai-semantic-search](https://github.com/SAP-samples/btp-cap-genai-semantic-search)
  - sap-genai-hub-with-sap-hana-cloud-vector-engine. — [sap-genai-hub-with-sap-hana-cloud-vector-engine](https://github.com/SAP-samples/sap-genai-hub-with-sap-hana-cloud-vector-engine)
  - cap-llm-plugin-samples. — [cap-llm-plugin-samples](https://github.com/SAP-samples/cap-llm-plugin-samples)
  - ai-core-samples. — [ai-core-samples](https://github.com/SAP-samples/ai-core-samples)
  - generative-ai-codejam. — [generative-ai-codejam](https://github.com/SAP-samples/generative-ai-codejam)
- **[Archived]** repos:
  - cloud-sf-extension-cap-sample (SF business events + Event Mesh). — [cloud-sf-extension-cap-sample](https://github.com/SAP-samples/cloud-sf-extension-cap-sample)
  - cap-ai-vector-engine-sample, which redirects to `codejam-cap-llm`. — [cap-ai-vector-engine-sample](https://github.com/SAP-samples/cap-ai-vector-engine-sample)
- SuccessFactors-extension tutorials and missions on developers.sap.com (found in search; not opened):
  - "Extend SAP SuccessFactors on SAP BTP with CAP". — [developers.sap.com mission](https://developers.sap.com/mission.btp-extend-sfsf-cap.html)
  - "btp-cf-ext-successfactors". — [tutorial](https://developers.sap.com/tutorials/btp-cf-ext-successfactors.html)
  - "Automate and extend employee onboarding". — [mission](https://developers.sap.com/tutorials/mission-automate-and-extend-employee-onboarding)

#### Adjacent BTP services: status and metering
- **SAP Document AI** (successor branding of Document Information Extraction): "a multi-tenant service using OCR, pretrained and LLM extraction via SAP AI Core and Generative AI Hub". — [RA0030](https://architecture.learning.sap.com/docs/ref-arch/766aa3)
  - Base metric: Document and Compute Hour, where up to 3 PDF/TIFF pages count as 1 Document. — [SDG v8-2026, §60–61](https://assets.cdn.sap.com/agreements/product-use-and-support-terms/service-description-guides/sap-business-technology-platform-service-description-guide-english-v8-2026.pdf)
  - Premium edition: Document (1 page, up to 50 fields), Request (up to 50 channel or workflow executions per day) and User. — [SDG v8-2026, §60–61](https://assets.cdn.sap.com/agreements/product-use-and-support-terms/service-description-guides/sap-business-technology-platform-service-description-guide-english-v8-2026.pdf)
- **Translation:** orchestration uses SAP Translation Hub's Document Translation service (Q2). — [Translation](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/generativeAI/translation-29b17df.md)
- **SAP Build Process Automation:** metered by Active User, Connection, API Call and GB. Entitlements are 1,000 API calls per user per month (standard) and 5,000 (advanced), and each includes SAP Build Work Zone standard edition. UiPath add-ons are listed separately. — [SDG v8-2026, §32–37](https://assets.cdn.sap.com/agreements/product-use-and-support-terms/service-description-guides/sap-business-technology-platform-service-description-guide-english-v8-2026.pdf)
- **SAP Build Code:** CU-metered. Developer is 35 CU per active user, Build Code Runtime 85 CU per GB of memory, and Mobile 3.58 CU per resource. — [SDG v8-2026, §31](https://assets.cdn.sap.com/agreements/product-use-and-support-terms/service-description-guides/sap-business-technology-platform-service-description-guide-english-v8-2026.pdf)
- **SAP Build Work Zone, standard edition:** metered per Active User, limited to employees or contractors, with 20 Task Center records per user per month. — [SDG v8-2026, §40](https://assets.cdn.sap.com/agreements/product-use-and-support-terms/service-description-guides/sap-business-technology-platform-service-description-guide-english-v8-2026.pdf)
  - Work Zone content can be a Document Grounding source (Q2). — [Grounding](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/generativeAI/grounding-035c455.md)
- **SAP Business Data Cloud:**
  - "Primary Data Products… Expose data directly from source applications (e.g., S/4HANA, SuccessFactors)". — [RA0013 Data Products in BDC](https://architecture.learning.sap.com/docs/ref-arch/4ab8f2)
  - RA0013 lists "People Intelligence (released 2025)", and its diagrams include workforce data products such as a "Workforce Learning Data Product" (diagram label). — [RA0013 folder](https://github.com/SAP/architecture-center/tree/dev/docs/ref-arch/RA0013)
  - BDC "Provides data residency controls, region pinning, and principal propagation" for agents. — [RA0039](https://architecture.learning.sap.com/docs/ref-arch/5hj89h)
- **SAP Analytics Cloud:** governed by separate SAC terms, not the BTP SDG. — [SDG v8-2026, §19](https://assets.cdn.sap.com/agreements/product-use-and-support-terms/service-description-guides/sap-business-technology-platform-service-description-guide-english-v8-2026.pdf)
  - SuccessFactors "Story Reports (People Analytics)" are "built on SAP Analytics Cloud technology". — [RA0028](https://architecture.learning.sap.com/docs/ref-arch/14d25a)
- **SAP Integration Suite:** the MCP Gateway (Q5) and advanced event mesh (Q4). — [RA0029 A2A and MCP](https://architecture.learning.sap.com/docs/ref-arch/76ec36)

### Inferences
- A SuccessFactors + GenAI reference stack can be assembled from SAP-endorsed parts:
  - RA0005 RAG and CAP, the btp-cap-genai-rag sample, or cap-llm-plugin.
  - The SF Extensibility destination (Q5).
  - The RA0001 event pattern (Q4).
  - RA0029 pro-code agents with A2A to Joule, using the btp-joule-a2a-pro-code-agent sample.
  - For analytics or RAG on bulk HR data, BDC SuccessFactors data products (People Intelligence) are the sanctioned bulk path, rather than OData extraction.
- Because the SF + Event Mesh sample is archived, teams should start from the BTP Developer Guide CAP samples plus the SF extension mission.

### Gaps
- The contents of SAP Discovery Center missions were not retrieved, because the Discovery Center is a JavaScript single-page app whose API endpoints I could not reach. Relevant mission IDs and titles are therefore unverified.
- The AI features of SAP Build Process Automation (agents, document extraction, Joule), Joule for developers in SAP Build Code, and SAP Build Apps were not verified from primary docs. Only metering is cited.
- The exact list of BDC SuccessFactors data products (Workforce, Learning, Compensation and so on) and their GA status was not retrieved from the BDC docs.

## 7. What does a typical GenAI workload on BTP cost? Give rough per-token or per-month figures.

### Takeaway
Generative AI Hub usage is billed in BTP **capacity units (CU)** under AI Core *extended*, with a two-step conversion:
- Model tokens are converted to GenAI tokens using per-model rates from SAP Note 3437766.
- GenAI tokens are converted to CU at **1.9038 CU per GenAI token** (SDG v8-2026).
- Grounding storage is 0.2056 CU per GB indexed per day.

SAP's worked RAG example uses fictitious rates. It comes to about 420 CU per month for 25,000 requests, of which about 232 CU are LLM tokens and about 186 CU are the grounding, filtering and masking modules. With July 2026 Note rates, a third-party calculator puts the LLM part of the same workload at roughly 16 CU (Mistral Small) to 527 CU (Claude 4.6 Sonnet). The EUR value of a CU depends on your BTPEA/CPEA contract. I found no public SAP figure for it.

### Cited Findings
- "The use of generative AI in SAP AI Core is measured using tokens, which are converted into capacity units based on input and output volume". The billable resources are model provisioning (Tokens), "Grounding Service (Gigabyte day)" and "Inference Observability (DataVolume)". Output tokens "tend to be slightly more expensive than input tokens". — [Metering and Pricing for Generative AI](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/metering-and-pricing-for-generative-ai-41e8d85.md)
- Official metric values for SAP AI Core Extended, per the SDG:
  - Generative AI Hub: 1 GenAI Token = **1.9038 CU**.
  - Grounding: 1 GB indexed per day = **0.2056 CU**.
  - Inference Observability: 1 Data Volume per day = **1 CU**.
  - Compute: 1 CU per hour per compute.
  - The SDG cites SAP Notes 3437766 (LLM list), 3660109 (compute specs) and 3720903 (observability).
  - Source: [SAP BTP Service Description Guide v8-2026, §16](https://assets.cdn.sap.com/agreements/product-use-and-support-terms/service-description-guides/sap-business-technology-platform-service-description-guide-english-v8-2026.pdf)
- Formula: GenAI tokens = (input/1000 × input rate) + (output/1000 × output rate), then CU = GenAI tokens × 1.90385. That constant is in the AI Core guide; the SDG gives 1.9038. — [Metering and Pricing for Generative AI](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/metering-and-pricing-for-generative-ai-41e8d85.md)
- **SAP worked example (fictitious values):** a RAG system with 25,000 requests per month, each with 3,500 input and 300 output tokens, at 0.00112 / 0.00320 GenAI tokens per 1K input/output.
  - LLM: **232.25 CU**.
  - Modules: Grounding storage 1 GB × 30 days = 6.2 CU; Grounding retrieval 25,000 text blocks = 30 CU; Llama Guard content filter = 84 CU; SAP Data Privacy Integration masking, 25,000 API calls = 66.1 CU. Subtotal **186.3 CU**.
  - Total **418.55 CU**, plus inference observability of about 1.37 CU per month for 25,000 stored records.
  - Source: [Metering and Pricing for Generative AI](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/metering-and-pricing-for-generative-ai-41e8d85.md)
- SAP's "Typical Consumption Patterns" (input/output tokens per request; monthly requests at small/medium/large):

  | Use case | Input tokens | Output tokens | Small | Medium | Large |
  |---|---|---|---|---|---|
  | RAG Chat | 3,500 | 300 | 1k | 25k | 300k |
  | Basic Chat | 500 | 100 | 1k | 30k | 300k |
  | Summarization | 5,000 | 300 | 1k | 25k | 300k |
  | Classification | 3,800 | 10 | 1k | 5k | 50k |
  | Generation | 500 | 3,500 | 1k | 2k | 50k |

  SAP recommends its "SAP AI Core Cost Calculator" for estimates. — [Metering and Pricing for Generative AI](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/metering-and-pricing-for-generative-ai-41e8d85.md); [SAP AI Core Cost Calculator](https://ai-core-calculator.cfapps.eu10.hana.ondemand.com/uimodule/index.html)
- Images (Mistral Small Instruct): image tokens = (X/14) × (Y/14). A 720×512 image is about 1,880 GenAI image tokens per SAP's example. — [Metering and Pricing for Generative AI](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/metering-and-pricing-for-generative-ai-41e8d85.md)
- When only foundation models and grounding are used, compute, storage and baseline charges are waived. Custom AI pays node-hours plus a baseline of 1.2241 CU per tenant-hour (up to 730 hours per month). — [Metering and Pricing for SAP AI Core](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/metering-and-pricing-for-sap-ai-core-1e6cbac.md); [SDG v8-2026, §15–16](https://assets.cdn.sap.com/agreements/product-use-and-support-terms/service-description-guides/sap-business-technology-platform-service-description-guide-english-v8-2026.pdf)
- **[Third-party]** Boidra's calculator uses rates "from SAP Note 3437766, version 155, released 28 July 2026":
  - GPT-5 Mini: input 0.00024, output 0.00141 GenAI tokens per 1K.
  - The SAP RAG pattern (25k requests, 3,500/300 tokens) gives 31.575 GenAI tokens = **60.11 CU per month**.
  - Same workload on other models: Mistral Small 4 **15.66**, GPT-5.4 **396.24**, Gemini 3.5 Flash **421.61**, Claude 4.6 Sonnet **526.70**. These are CU-equivalents; Boidra shows them as € at a placeholder €1/CU, with the note "€1 is an example. Use your contract rate."
  - Source: [Boidra SAP AI Core Cost Calculator](https://boidra.com/ai/sap-ai-core-cost-calculator)
- **[Older/unofficial]** A March 2024 SAP Community answer said roughly EUR 1.04 bought 1,000 input + 1,000 output tokens. That was for 2024-era models, not a current price. — [SAP Community Q&A: Metering of SAP BTP GenAI offerings](https://community.sap.com/t5/technology-q-a/metering-of-sap-btp-genai-offerings/qaq-p/13627422)
- **AI Launchpad** has a fixed monthly fee per subaccount (tenant). SAP's fictitious example is "EUR 1,000 per month" per instance. — [AI Launchpad: Metering and Pricing](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-launchpad/metering-and-pricing-b363ad6.md)
- **Free options:** the AI Core and AI Launchpad free plans ended on 2026-05-22. A 30-day trial remains. — [What's New](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/what-s-new-for-sap-ai-core-b7f76ad.md); [Service Plans](https://github.com/SAP-docs/sap-artificial-intelligence/blob/main/docs/sap-ai-core/service-plans-c7244c6.md)
- **HANA Cloud:**
  - HANA Cloud falls under its own supplemental terms, not the BTP SDG. — [SDG v8-2026, §67](https://assets.cdn.sap.com/agreements/product-use-and-support-terms/service-description-guides/sap-business-technology-platform-service-description-guide-english-v8-2026.pdf)
  - Per search summaries, the **free tier** is one instance per global account with 1 vCPU, 16 GB memory and 80 GB storage. It stops nightly, is deleted after 30 days if not restarted, and has no backup. An older SAP tutorial states 30 GB memory, 2 vCPU and 120 GB storage, so the figures conflict. Features such as the knowledge graph reportedly need larger configurations. Paid usage is CU-metered. — [developers.sap.com: HANA Cloud free tier](https://developers.sap.com/tutorials/hana-cloud-mission-trial-1); [SAP KBA 3497243](https://userapps.support.sap.com/sap/support/knowledge/en/3497243); [SAP HANA Cloud pricing](https://www.sap.com/products/data-cloud/hana/pricing.html)

### Inferences
- Per-token CU rates derived from the figures above:
  - GPT-5 Mini: about **0.46 CU per 1M input tokens** and about **2.68 CU per 1M output tokens** (0.00024 × 1.90385 × 1000, and 0.00141 × 1.90385 × 1000).
  - SAP's fictitious example model: about 2.13 CU and 6.09 CU per 1M input/output tokens.
- **Indicative monthly bill for an HR policy RAG assistant** at SAP's "medium" pattern (25,000 requests):
  - LLM tokens: about 16 to 60 CU (Mistral Small or GPT-5 Mini) up to about 400 to 530 CU (GPT-5.4, Gemini 3.5 Flash, Claude 4.6 Sonnet).
  - Modules: about 186 CU, using SAP's example module figures (grounding retrieval, Llama Guard filtering, masking).
  - Total: roughly **200 to 715 CU per month**, plus the AI Launchpad tenant fee and any HANA Cloud instance.
  - At the "large" pattern (300k requests) the variable parts scale about 12×, to roughly 2,400 to 8,600 CU per month.
  - Converting CU to EUR requires the customer's BTPEA/CPEA rate. A €1/CU placeholder is only illustrative.
- Module charges, masking and content filtering in particular, can rival or exceed LLM token costs for small models. Each filter type is a separately charged call. HR designs that enable both Azure Content Safety and Llama Guard pay twice.

### Gaps
- I found no official public EUR or USD list price per CU for AI Core Extended. The Discovery Center estimator could not be queried; its endpoints returned 404.
- The per-model conversion rates in SAP Note 3437766 for Claude, Gemini and GPT-6 were not read directly; they need a login. Only the third-party calculator's July 2026 values are available.
- The CU rates for the masking (SAP Data Privacy Integration) and Llama Guard modules come only from SAP's worked example of fictitious values. No official per-call rate was found.
- HANA Cloud vector-engine pricing (memory blocks, CU per hour) and whether vector features run on the free tier were not confirmed from SAP pricing pages.
- A search-result summary claimed an older SAP guide used a GenAI-token-to-CU factor of 2.24038 rather than today's 1.9038. I could not identify the document, so treat historic CU-factor changes as unverified. The current SAP AI Core PDF is dated 2026-11-16. — [help.sap.com SAP AI Core guide PDF](https://help.sap.com/doc/c31b38b32a5d4e07a4488cb0f8bb55d9/CLOUD/en-US/f17fa8568d0448c685f2a0301061a6ee.pdf)
