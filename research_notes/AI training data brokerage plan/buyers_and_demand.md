# Buyers and Demand in the AI Training-Data Market (as of December 2026)

Reliability key used below:
- **[opened]** = I fetched and read the page.
- **[snippet]** = taken from a search-result summary only; the page was not opened (or returned 403/404). Verify before quoting in a final report.
- Vendor/marketing sources are flagged as such. Much of the supply-side reporting comes from marketplaces describing their own customers, and buyers are usually unnamed under NDA.

## 1. Which categories of companies buy/license training data, and who are the active buyers?

### Takeaway
Buying is concentrated in a small number of very large purchasers (frontier labs and hyperscalers) that intermediaries almost never name, plus a fast-growing second tier of robotics/physical-AI labs, music/voice generators forced into licensing by litigation, and vertical builders in healthcare. Named, confirmed buyers are OpenAI, Google, Anthropic, Meta, Microsoft, Figure AI, Dyna Robotics, Scale AI (as an aggregating buyer), Suno, Udio, Stability AI, ElevenLabs, and Klay.

### Cited Findings

**Frontier LLM labs and hyperscalers**
- OpenAI and Google (and "other AI giants") were buying creators' unpublished video at $1-4 per minute as of January 2025 (Bloomberg report relayed by The Decoder) [opened] — [The Decoder](https://the-decoder.com/openai-and-google-are-buying-youtubers-unpublished-videos-for-up-to-4-per-minute/)
- Mercor's named customers are OpenAI, Anthropic and Meta; most of its revenue comes from "a few AI labs" (Oct 2025) [opened] — [TechCrunch](https://techcrunch.com/2025/10/29/how-ai-labs-use-mercor-to-get-the-data-companies-wont-share/)
- Protege says its buyers are "foundational, multimodal model builders, including the majority of the 'Magnificent Seven'", plus dozens of other model builders (company claim, Jan 2026) [opened] — [AlleyWatch](https://alleywatch.com/2026/01/protege-ai-training-data-licensing-real-world-data-bobby-samuels/)
- Wirestock supplies multimodal data to "six of the largest foundation model makers" (unnamed) and built sales/enterprise teams specifically to pitch hyperscalers (May 2026) [opened] — [TechCrunch](https://techcrunch.com/2026/05/14/wirestock-raises-23m-to-supply-multi-modal-data-to-ai-labs/)
- In publisher/text licensing, one market outlook counts OpenAI in 24 announced agreements, almost double Microsoft or Meta, and concludes a few developers are the main buyers, limiting price competition [snippet] — [Meticulous Research](https://www.meticulousresearch.com/meticulous-next/publisher-content-licensing-for-ai-training-outlook-2026-2033)
- Reddit reportedly licenses data to Google for about $60M/year; Microsoft piloted a publisher content marketplace in February 2026 with eight publishers including People, AP and Hearst [snippet] — [LLM Pulse deal map](https://llmpulse.ai/blog/ai-content-licensing-deals/)
- Shutterstock licenses to several large buyers, with individual big-tech deals reported at $25-50M each [snippet, aggregator] — [Goodie](https://higoodie.com/blog/ai-training-data-licensing/)
- Surge is described as holding contracts with a majority of the most valuable frontier labs and as the preferred vendor for Anthropic and Google's Gemini team [snippet, secondary sources] — [Contrary Research](https://research.contrary.com/report/surge-ai); [HeroHunt](https://www.herohunt.ai/blog/mercor-vs-surge-vs-scale-ai-2026-buyer-guide/)
- Smaller/newer labs also staff data acquisition: Thinking Machines Lab (data partnerships lead owning procurement for frontier model training), Mistral ("Strategic Data & Licensing Partnerships"), Reflection AI ("Data Partnerships & Initiatives Manager") [snippet; two of the postings returned 404 when opened, i.e. closed] — [Thinking Machines posting](https://job-boards.greenhouse.io/thinkingmachines/jobs/5166366008); [Mistral posting](https://jobs.lever.co/mistral/b84413c1-00a1-4663-8697-aa6548cc87f8); [Reflection AI posting](https://careers.sierraventures.com/companies/reflection-ai/jobs/63868226-data-partnerships-initiatives-manager)

**Video/image generation**
- Wirestock's demand is centred on "creative uses such as image and video generation": images, videos, design assets, gaming and 3D content [opened] — [TechCrunch](https://techcrunch.com/2026/05/14/wirestock-raises-23m-to-supply-multi-modal-data-to-ai-labs/)
- Troveo licenses creator video to unnamed "Big Tech firms and well-funded AI startups" (Oct 2025) [opened] — [Semafor](https://www.semafor.com/article/10/30/2025/the-ai-boom-is-turning-old-content-into-cash-cows-for-creators)
- A "prominent UK video AI company" (unnamed) discarded its existing training data after better results from Human Native-sourced data and now trains only on fully licensed content (Cloudflare/Human Native's own account) [opened] — [Cloudflare blog](https://blog.cloudflare.com/human-native-joins-cloudflare/)

**Robotics / physical AI / world models**
- Dyna Robotics pretrained Dyna-2 on over 1 million hours of egocentric video, sourced from its own operation and from data partners [opened; vendor blog relaying Dyna's results] — [CloudPano](https://www.cloudpano.com/blog/why-robotics-labs-are-buying-egocentric-video)
- Figure AI first tried buying data, then built its own collection app (Index); it says it has paid creators $15M and committed over $1B to data and compute over the next 12 months [opened; vendor blog] — [CloudPano](https://www.cloudpano.com/blog/why-robotics-labs-are-buying-egocentric-video)
- Scale AI (part-owned by Meta) has logged 100,000 production hours through its Physical AI data engine and is described as the kind of buyer Indian egocentric pipelines ultimately feed; other buyers are unnamed "robotics labs in San Francisco" [opened] — [Inc42](https://inc42.com/features/india-trains-the-worlds-robots-but-at-what-cost/)
- Skild AI is cited as a robot foundation-model company learning skills from video plus under an hour of robot data (no purchase details) [opened; vendor blog] — [CloudPano](https://www.cloudpano.com/blog/why-robotics-labs-are-buying-egocentric-video)

**Music AI**
- All three majors (UMG, Sony, Warner) signed licensing agreements with Klay Vision to supply catalogs as training material (Nov 2025) [snippet] — [Al Jazeera](https://www.aljazeera.com/economy/2025/11/20/sony-warner-and-universal-sign-ai-music-licensing-deals-with-startup-klay)
- Warner settled with and licensed to Suno; Suno is to launch "new, more advanced and licensed models" in 2026 and deprecate current models; Suno also licensed with Believe; UMG and Sony remained in litigation with Suno [snippet] — [Music Business Worldwide](https://www.musicbusinessworldwide.com/warner-music-group-settles-with-suno-strikes-first-of-its-kind-deal-with-ai-song-generator/); [MBW on Believe](https://musicbusinessworldwide.com/suno-inks-global-licensing-deal-with-believe)
- UMG and Warner both settled with and licensed to Udio (Oct-Nov 2025), with the platform to run on models trained on licensed music; UMG and Warner also struck deals with Stability AI, whose Stable Audio is described as trained exclusively on licensed data [snippet] — [Complete Music Update](https://completemusicupdate.com/universal-has-settled-its-lawsuit-with-udio-and-signed-ai-deals-with-udio-and-stability/); [Digital Music News](https://www.digitalmusicnews.com/2025/11/19/warner-music-ai-deals-udio-stability/)
- UMG signed a multi-year global AI music licensing deal with ElevenLabs (2026) [snippet] — [Music Business Worldwide](https://www.musicbusinessworldwide.com/elevenlabss-11b-valuation-is-more-than-twice-the-size-of-sunos-its-just-struck-a-global-ai-music-deal-with-umg/)

**Voice / speech AI**
- David AI designs, records and licenses channel-separated conversational audio for speech-to-speech, multilingual and voice-interaction models; it pays contributors or purchases existing datasets (i.e. it is itself a buyer of third-party audio datasets); its Babel Audio platform listed 40K contributors as of May 2026 [snippet] — [Contrary Research](https://research.contrary.com/company/david-ai)

**Healthcare / vertical / enterprise**
- Protege's demand verticals: healthcare (clinical notes, records, medical images), video, audio, motion capture, gaming, manufacturing, life sciences, real estate, finance, education [opened] — [AlleyWatch](https://alleywatch.com/2026/01/protege-ai-training-data-licensing-real-world-data-bobby-samuels/)
- Anthropic ran a "Strategic Data Partnerships" team within Beneficial Deployments focused on global health, life sciences and education, with health/education/research data experience preferred (posted Aug 14, 2026; closed) [opened] — [Anthropic posting via General Catalyst board](https://jobs.generalcatalyst.com/companies/anthropic/jobs/89896309-strategic-partner-development-data-product-partnerships-beneficial-deployments)

### Inferences
- The realistic addressable buyer list for a new broker is roughly: ~6-10 frontier labs/hyperscalers (few, large, hard to reach, mostly served through established intermediaries), ~10-30 funded robotics/physical-AI labs (newer, hungrier, less procurement bureaucracy), a handful of music/voice/video generators, and the intermediaries themselves (Scale, David AI, Protege, Wirestock, Troveo), which also buy or sublicense third-party datasets.
- Selling to an aggregator is a legitimate first channel: several named "suppliers" are in fact buyers of upstream data.
- Buyer concentration cuts both ways: one contract can make a small supplier, but pricing power sits with the buyer.

### Gaps
- No reliable named-buyer list for vertical AI in legal and finance (e.g. Harvey, Hebbia, Bloomberg) or for enterprise model builders; I found no sourced evidence of their data purchasing in this pass.
- Named video-generation buyers beyond OpenAI/Google (e.g. Runway, Luma, Pika, Moonvalley, Midjourney, Black Forest Labs) were not confirmed by any source I opened.
- World-model companies (e.g. World Labs, Odyssey, Wayve, Physical Intelligence) were not confirmed as named buyers in sources I read.
- Wirestock's and Protege's customers are unnamed; "six largest foundation model makers" and "majority of the Magnificent Seven" are company claims.

## 2. Which data types are in highest demand and short supply in 2025-2026?

### Takeaway
The strongest, best-evidenced demand is for (a) expert human knowledge work and reasoning from law, banking, consulting, medicine and software, (b) egocentric/first-person video and motion data for robotics at million-hour scale, (c) unpublished, high-quality video for generative models, and (d) real-world healthcare records and imaging. Demand is shifting from bulk off-the-shelf libraries toward custom, curated, fit-for-purpose datasets, and egocentric collection is already commoditising.

### Cited Findings

**Expert knowledge / professional workflows / code**
- Labs want industry know-how from former senior staff of investment banks, consulting firms and law firms, because (per Mercor's CEO) "their customers don't want to give them data to automate large portions of their value chains"; finance and medicine are expected next [opened] — [TechCrunch](https://techcrunch.com/2025/10/29/how-ai-labs-use-mercor-to-get-the-data-companies-wont-share/)
- Mercor advertised for a startup CTO/co-founder willing to authorize access to a production codebase for AI evaluation or training; a few accepted [opened] — [TechCrunch](https://techcrunch.com/2025/10/29/how-ai-labs-use-mercor-to-get-the-data-companies-wont-share/)
- Scale of spend: Mercor paid experts up to $200/hour, over $1.5M/day to contractors, at roughly $500M annualized revenue (Oct 2025) [opened] — [TechCrunch](https://techcrunch.com/2025/10/29/how-ai-labs-use-mercor-to-get-the-data-companies-wont-share/)
- Mercor reportedly passed $2B gross annualized revenue in June 2026, double the start of the year [snippet]; Sacra lists a conflicting $3.00B figure for 2026 [snippet] — [Dealroom](https://dealroom.co/news/137121-mercor-doubles-to-2b-gross-revenue-run-rate-as-ai-labs-buy-expert-data/); contradicted by [Sacra](https://sacra.com/c/mercor/)
- As of August 2026, RL environments are marketed as Surge's biggest product [snippet] — [Contrary Research](https://research.contrary.com/report/surge-ai)

**Egocentric video / robotics**
- Dyna-2: average robot task score rose 20% -> 28% -> 45% -> 53% as egocentric pretraining grew from 1,000 to 1,000,000 hours; no checkpoint below 1M hours completed the hardest task [opened; vendor blog relaying Dyna] — [CloudPano](https://www.cloudpano.com/blog/why-robotics-labs-are-buying-egocentric-video)
- Egocentric data is described as "the largest bet being placed right now"; demand is quoted at 2-3 lakh (200,000-300,000) hours by Objectways; Awign can capture up to 1,000 hours of 4K footage per day [opened] — [Inc42](https://inc42.com/features/india-trains-the-worlds-robots-but-at-what-cost/)
- Pricing: collectors such as Human Archive price at about $1-10/hour by task complexity; data sells to robotics labs at $15-50/hour (raw at the low end, fully annotated multimodal at the top) [opened] — [Inc42](https://inc42.com/features/india-trains-the-worlds-robots-but-at-what-cost/)
- Commoditisation warning: an unnamed executive says collection rates fell 30% between January and June 2026 as suppliers entered; the article calls the business "a services contract with high volume, thin margins and no moat" [opened] — [Inc42](https://inc42.com/features/india-trains-the-worlds-robots-but-at-what-cost/)
- Open datasets exist but are tiny relative to demand: Ego4D holds 3,670 hours from 923 participants in 9 countries [opened; vendor blog] — [CloudPano](https://www.cloudpano.com/blog/why-robotics-labs-are-buying-egocentric-video)

**Video for generative models**
- $1-4/minute for unpublished creator video; premiums for 4K, drone and 3D animation; ordinary unused YouTube/TikTok footage $1-2/minute (Jan 2025) [opened] — [The Decoder](https://the-decoder.com/openai-and-google-are-buying-youtubers-unpublished-videos-for-up-to-4-per-minute/)
- Lower range reported for Troveo: about $0.75-3/minute [snippet] — [AOL](https://www.aol.com/influencers-making-big-money-selling-181507475.html)
- One creator earned $33,000 in a year licensing about 1,000 hours (non-exclusive, resellable to multiple buyers); Troveo has paid a handful of creators over $1M each; buyers want footage showing movement, sound, human expression and real-world behaviour, across published and unpublished archives [opened] — [Semafor](https://www.semafor.com/article/10/30/2025/the-ai-boom-is-turning-old-content-into-cash-cows-for-creators)
- Wirestock: $40M annual run-rate revenue, $15M paid to contributors, 700,000+ contributors; demand moved from off-the-shelf library sales to custom content requests; categories are images, video, design assets, gaming and 3D, with audio/music under exploration [opened] — [TechCrunch](https://techcrunch.com/2026/05/14/wirestock-raises-23m-to-supply-multi-modal-data-to-ai-labs/)

**Healthcare, audio, motion capture**
- Protege's inventory indicates where it sees demand: 3B+ clinical notes, 100M medical images, 500K+ hours of video, 500K+ hours of audio including conversations in 50+ languages, plus motion capture; buyers use it for pre-training, post-training, fine-tuning, evaluation and benchmarking; demand is shifting from volume to curated, fit-for-purpose datasets; Protege expanded into benchmark/eval datasets [opened] — [AlleyWatch](https://alleywatch.com/2026/01/protege-ai-training-data-licensing-real-world-data-bobby-samuels/)
- Protege's stated premise: open-internet data is largely exhausted and public sets like Common Crawl "capture only a small slice of the web" [opened] — [AlleyWatch](https://alleywatch.com/2026/01/protege-ai-training-data-licensing-real-world-data-bobby-samuels/)

**Speech**
- Supply offered at scale suggests the spec buyers want: 20,000 hours of 48kHz conversational audio across 30+ languages including underrepresented ones (Datoric); off-the-shelf conversational sets in 60 languages with published per-hour prices (SpeechData.ai); channel-separated conversational audio for speech-to-speech models (David AI) [snippet; vendor material] — [Datoric on Hugging Face](https://huggingface.co/datasets/Datoric/tts-conversational-voice-20000h); [Biometric Update](https://www.biometricupdate.com/companies/speechdata-ai); [Contrary Research](https://research.contrary.com/company/david-ai)

**Text/publisher content**
- Publisher deals are shifting from one-time training licences to live/RAG access: a newsletter tally counts attribution/live-access deals at 2 (2023), 11 (2024), 18 (2025), 34 projected (2026) [snippet] — [Media and the Machine](https://mediaandthemachine.substack.com/p/ai-content-licensing-deals-june-2026)

### Inferences
- Scarcity ranking by evidence strength: (1) proprietary professional/enterprise work product and expert reasoning (scarce because owners refuse to sell, per Mercor); (2) robotics data with rich annotation/sensors (raw head-cam footage is commoditising, annotated multimodal is not); (3) real-world clinical data with de-identification; (4) premium/unpublished video; (5) natural multi-speaker conversational speech in many languages.
- The price gap between raw ($1-10/hr) and annotated multimodal egocentric data ($15-50/hr) shows where a broker's margin lives: enrichment, QA and rights packaging rather than raw collection.
- Evaluation/benchmark datasets and RL environments are a growing purchase category distinct from bulk training data and need far less volume, which suits a small supplier.

### Gaps
- No sourced demand evidence in this pass for CAD/3D engineering data, financial market data, scientific datasets, or teleoperation data pricing specifically.
- No independent quantification of low-resource-language demand; speech evidence is vendor marketing.
- No reliable 2026 per-minute video pricing; the $1-4/minute range dates from January 2025 and may have moved.
- Mercor revenue figures conflict across secondary sources ($2B vs $3B) and were not verified against primary reporting.

## 3. What technical and legal requirements do buyers impose?

### Takeaway
Public evidence on exact buyer specifications is thin because deals are under NDA, but the consistent requirements are: demonstrable rights and consent from the original holder, a traceable provenance record, PII removal/de-identification, rich annotation and metadata, and contractual warranties plus IP indemnity. Non-exclusive licensing appears common in creator video.

### Cited Findings
- Buyers increasingly ask for warranties that the data does not infringe third-party rights and that the licensor holds the necessary rights; some counsel now require a "data provenance file" in any substantive training-data licence so lineage can be traced when a claim arrives (practitioner commentary) [snippet] — [Terms.law memo](https://terms.law/insights/ai-training-data-licensing-usable-agreement.html)
- IP indemnities are described as a baseline in AI negotiations, with scope varying and usually conditioned; customers are advised to seek robust indemnification against claims that training data infringes IP (law-firm commentary) [snippet] — [National Law Review](https://natlawreview.com/article/navigating-ai-ownership-commercial-and-license-agreements-key-considerations)
- Commonly negotiated terms: precise permitted purpose/scope of use, ownership of the trained model/outputs/derived data, and deletion of training data on termination [snippet] — [Sprintlaw](https://sprintlaw.co.uk/articles/ai-data-licence-agreement/)
- Licensors often cannot fully document lineage of their own inputs, which is a frequent diligence failure [snippet] — [IAPP](https://iapp.org/news/a/contracting-around-ai-reading-the-fine-print)
- Consent must be captured upstream: Human Archive says "there is a part of our contract where we ask the factories to give us rights to data with consent" [opened] — [Inc42](https://inc42.com/features/india-trains-the-worlds-robots-but-at-what-cost/)
- De-identification and curation are sold as value-added services by Protege, indicating buyers expect them done before delivery [opened] — [AlleyWatch](https://alleywatch.com/2026/01/protege-ai-training-data-licensing-real-world-data-bobby-samuels/)
- Egocentric technical expectations (vendor description): head- or chest-mounted first-person capture; higher tiers with synchronized head, wrist and depth cameras; derived 3D hand-pose tracks, wrist pose and grip signals; task/object labels and layered text captions; pipeline of filtering, fraud review, deduplication, rebalancing and annotation; faces, licence plates and screens blurred before delivery. Dyna keeps only episodes whose hand tracks meet its quality bar [opened; vendor blog] — [CloudPano](https://www.cloudpano.com/blog/why-robotics-labs-are-buying-egocentric-video)
- Diversity is measured, not just hours: Figure reports 373 unique tasks, 1,146 manipulated objects and 116 environments per 1,000 hours [opened; vendor blog] — [CloudPano](https://www.cloudpano.com/blog/why-robotics-labs-are-buying-egocentric-video)
- Complex tasks require depth cameras and motion sensors; simple tasks can be captured on a head-strapped smartphone; 4K capture is offered at scale [opened] — [Inc42](https://inc42.com/features/india-trains-the-worlds-robots-but-at-what-cost/)
- Video buyers pay premiums for 4K, drone and 3D animation and specifically value unpublished (non-scraped, non-duplicated) footage [opened] — [The Decoder](https://the-decoder.com/openai-and-google-are-buying-youtubers-unpublished-videos-for-up-to-4-per-minute/)
- Non-exclusivity in creator video: one creator's 1,400-hour archive is resellable to multiple buyers; Troveo licences are made under NDA [opened / snippet] — [Semafor](https://www.semafor.com/article/10/30/2025/the-ai-boom-is-turning-old-content-into-cash-cows-for-creators); [DDIY](https://ddiy.co/?p=511116)
- Quality problems buyers want to avoid in crawled data: "duplicates, spam, illegal material" and no quality-control guarantees [opened] — [Cloudflare blog](https://blog.cloudflare.com/human-native-joins-cloudflare/)
- Speech spec signals: 48kHz, channel-separated, natural conversational audio [snippet; vendor material] — [Datoric on Hugging Face](https://huggingface.co/datasets/Datoric/tts-conversational-voice-20000h); [Contrary Research](https://research.contrary.com/company/david-ai)
- Supplier-side risk buyers now screen for: Mercor's CEO conceded that despite instructions not to upload former employers' documents, "there are things that happen"; a March 2026 Mercor data breach reportedly led Meta to pause its contract [opened / snippet, the breach claim is from a secondary source and unverified] — [TechCrunch](https://techcrunch.com/2025/10/29/how-ai-labs-use-mercor-to-get-the-data-companies-wont-share/); [Enterprise DNA](https://enterprisedna.co/resources/ai-map/company/mercor)

### Inferences
- A small broker's minimum credible package is: chain-of-title documentation per asset, contributor consent/release forms, a provenance file, PII/face/plate redaction evidence, a metadata schema with dedup guarantees, a sample set, and willingness to give rights warranties with (capped) indemnity. Security posture (SOC 2-type controls) likely matters after the reported Mercor incident.
- Volume thresholds are implied rather than published: robotics pretraining value appears at 100K-1M hours, while the largest supplier catalogues are in the 500K-hour range for video/audio. Sub-10K-hour offerings will likely need to compete on uniqueness, annotation or eval use rather than bulk.

### Gaps
- No public buyer document states volume minimums, file formats, frame rates, metadata schemas or exclusivity premiums; I found none.
- No sourced data on typical indemnity caps, exclusivity pricing, or how often buyers demand exclusivity.
- Regulatory drivers (EU AI Act training-data transparency, state laws) were not researched in this pass.
- Most legal-terms findings come from law-firm commentary via search summaries, not from actual executed agreements.

## 4. How do buyers procure, who owns data acquisition, and how can a small supplier get attention?

### Takeaway
Large buyers procure through dedicated in-house data/strategic partnerships teams working with legal and research, and increasingly through a layer of intermediaries (Protege, Wirestock, Troveo, Scale, Surge, Mercor, David AI) rather than directly from small holders. Procurement has moved from buying existing libraries to commissioning custom datasets. I found no evidence of public RFPs.

### Cited Findings
- Roles that own data acquisition (titles seen in postings): "Data Partnerships Lead" owning procurement for frontier model training (Thinking Machines); "Strategic Data & Licensing Partnerships" sourcing and licensing high-value content (Mistral); "Data Partnerships & Initiatives Manager" (Reflection AI); "Strategic Partner Development, Data & Product Partnerships" (Anthropic); "Director, Data Partnerships" (Snorkel AI, on the vendor side) [snippet for all but Anthropic] — [Thinking Machines](https://job-boards.greenhouse.io/thinkingmachines/jobs/5166366008); [Mistral](https://jobs.lever.co/mistral/b84413c1-00a1-4663-8697-aa6548cc87f8); [Reflection AI](https://careers.sierraventures.com/companies/reflection-ai/jobs/63868226-data-partnerships-initiatives-manager); [Snorkel AI](https://wellfound.com/jobs/4927290-director-data-partnerships)
- Anthropic's Strategic Data Partnerships role (Aug 2026, $240-300K): scopes partnerships with partner managers and legal and decides which to "pursue, reshape, or decline"; advises on deal structure and risk with commercial counsel; turns recurring deal patterns into standard structures; keeps pipeline status flowing to legal, research and product; requires 8+ years closing agreements and the ability to negotiate rights, use restrictions, privacy and security terms [opened] — [Anthropic posting via General Catalyst board](https://jobs.generalcatalyst.com/companies/anthropic/jobs/89896309-strategic-partner-development-data-product-partnerships-beneficial-deployments)
- OpenAI's "Partner Director, Data Partners" posting concerns go-to-market with data-platform partners rather than training-data purchasing, so title matching alone can mislead [snippet] — [OpenAI careers](https://openai.com/careers/partner-director-data-partners-san-francisco/)
- Shift to custom procurement: Wirestock's CEO: "Initially, a lot of our deals were just selling what we had off the shelf, like our existing library", then demand moved to custom requests [opened] — [TechCrunch](https://techcrunch.com/2026/05/14/wirestock-raises-23m-to-supply-multi-modal-data-to-ai-labs/)
- Marketplace model: AI builders purchase licensed datasets; data holders are paid through structured agreements; the intermediary earns on access plus curation and de-identification. Protege works with hundreds of data providers [opened] — [AlleyWatch](https://alleywatch.com/2026/01/protege-ai-training-data-licensing-real-world-data-bobby-samuels/)
- Direct-platform channel: YouTube runs an opt-in where creators flag interest and AI companies negotiate directly; talent managers (Night Media) negotiate bundles, with about five Troveo deals worth "tens of thousands of dollars" each covering terabytes of video; creators grossing over $500K/year tend to ignore such programs [opened] — [Semafor](https://www.semafor.com/article/10/30/2025/the-ai-boom-is-turning-old-content-into-cash-cows-for-creators)
- Build-vs-buy: Figure tried buying robotics data first, then built its own collection app; analysts flag that labs could bring expert networks in-house [opened / snippet] — [CloudPano](https://www.cloudpano.com/blog/why-robotics-labs-are-buying-egocentric-video); [Dealroom](https://dealroom.co/news/137121-mercor-doubles-to-2b-gross-revenue-run-rate-as-ai-labs-buy-expert-data/)
- Marketplaces exist to spare buyers "the need to negotiate bespoke deals for every dataset" [snippet] — [SiliconANGLE](https://siliconangle.com/2026/01/15/cloudflare-buys-human-native-strengthen-licensed-data-access-ai-developers/)
- Consolidation: Cloudflare acquired Human Native (Jan 15, 2026); Protege acquired Calliope Networks; Wirestock is building enterprise software for AI labs to collaborate on datasets [opened] — [Cloudflare blog](https://blog.cloudflare.com/human-native-joins-cloudflare/); [AlleyWatch](https://alleywatch.com/2026/01/protege-ai-training-data-licensing-real-world-data-bobby-samuels/); [TechCrunch](https://techcrunch.com/2026/05/14/wirestock-raises-23m-to-supply-multi-modal-data-to-ai-labs/)

### Inferences
- Practical routes for a small supplier, in rough order of accessibility: (1) sell through or to an established intermediary that already holds master agreements with the labs; (2) target robotics/physical-AI and second-tier labs whose partnerships staff are reachable and who lack in-house collection; (3) approach named data-partnerships leads at frontier labs only with a differentiated, rights-clean, sampled dataset the lab cannot scrape or commission cheaply.
- Because buyers have moved to custom requests, a broker that can take a spec and commission data from a rights-cleared supply base is more valuable than one holding a static catalogue.
- Buyer-side staff are deal lawyers/BD people who "decline" or "reshape" deals; a pitch that arrives with standard-form terms, provenance file and a sample lowers their workload and is more likely to progress.
- Aggregating a rights-clean niche (e.g. a professional domain or a non-US language/region) is a defensible wedge; raw commodity collection is not, given the reported 30% price fall in egocentric collection.

### Gaps
- No evidence found of formal public RFPs or tender processes for training data; this may mean they do not exist or simply are not public.
- No sourced account of typical sales cycle length, pilot/sample-evaluation process, or payment terms.
- No first-hand buyer statements on how they prefer small suppliers to approach them; guidance above is inference.
- Several job postings were closed (404) and could not be read in full; team sizes and reporting lines are unknown.
- I did not locate or listen to founder podcasts (Protege, Troveo, Wirestock, Human Native); "The AI Optimist" Troveo episodes exist but only titles were seen, including an unverified claim of $20M Troveo revenue with $5M paid to creators — [Podcast listing](https://pocketcasts.com/podcast/the-ai-optimist/88217350-07b1-013c-f59a-0acc26574db2/the-5m-ai-video-licensing-wave-why-ai-companies-pay-1-4-per-minute-for-video/1ac8ebe8-ca67-4000-8d38-8e61f9ec1df4)

## 5. What have buyers said publicly about provenance and moving from scraped to licensed data?

### Takeaway
The move toward licensing is being driven mainly by litigation and settlements (Anthropic's $1.5B authors settlement; music-label suits converted into licences) and by data-quality arguments made by intermediaries. Direct on-record statements from buyers are scarce; most of the "licensed is better" narrative comes from sellers, and scraping continues in parallel.

### Cited Findings
- Anthropic agreed to pay $1.5 billion to about 500,000 authors over claims its models were trained on their books [opened] — [Semafor](https://www.semafor.com/article/10/30/2025/the-ai-boom-is-turning-old-content-into-cash-cows-for-creators)
- Music shows a clear litigate-then-license pattern: Udio (UMG, Warner), Suno (Warner), with Suno committing to launch licensed models in 2026 and deprecate current ones; Suno's CPO said its training data excludes UMG and Sony recordings [snippet] — [Music Business Worldwide](https://www.musicbusinessworldwide.com/warner-music-group-settles-with-suno-strikes-first-of-its-kind-deal-with-ai-song-generator/); [Digital Music News](https://www.digitalmusicnews.com/2026/02/04/suno-open-studio-comments/)
- Law-firm analysis frames Warner-Suno as evidence that AI developers are pivoting to licensing [snippet] — [CMS](https://cms.law/en/gbr/publication/ai-developers-pivot-to-licensing-why-warner-suno-matters)
- Stability AI's Stable Audio models are described as trained exclusively on licensed data [snippet] — [Digital Music News](https://www.digitalmusicnews.com/2025/11/19/warner-music-ai-deals-udio-stability/)
- A UK video AI company dropped its prior training data and now trains only on fully licensed, reputably sourced content after better results (seller's account, buyer unnamed) [opened] — [Cloudflare blog](https://blog.cloudflare.com/human-native-joins-cloudflare/)
- Scraping persists: Google uses YouTube videos to train Veo 3 without paying creators or offering an opt-out; Troveo's CEO says many companies are still "scraping publicly available content"; an Atlantic investigation found hundreds of thousands of news-organisation YouTube videos scraped [opened] — [Semafor](https://www.semafor.com/article/10/30/2025/the-ai-boom-is-turning-old-content-into-cash-cows-for-creators)
- Seller framing: Protege presents licensed real-world data as the alternative to an exhausted open internet and rejects synthetic data; Human Native treats data "not as something to be scraped, but as an asset class" [opened] — [AlleyWatch](https://alleywatch.com/2026/01/protege-ai-training-data-licensing-real-world-data-bobby-samuels/); [Cloudflare blog](https://blog.cloudflare.com/human-native-joins-cloudflare/)
- Commentary notes legal risk is pushing labs toward licensing, but this could weaken if courts read recent settlements narrowly [snippet, aggregator commentary] — [AI Weekly](https://aiweekly.co/alerts/wirestock-raises-23m-for-licensed-ai-training-data)
- Case law on AI training data remains unsettled, which keeps warranty and indemnity positions in flux [snippet] — [Terms.law memo](https://terms.law/insights/ai-training-data-licensing-usable-agreement.html)

### Inferences
- Buyers' revealed preference is mixed: they license where (a) litigation exposure is acute (books, music, news), (b) the data is not on the public web at all (unpublished video, clinical records, enterprise work product, egocentric capture), or (c) quality/structure beats crawl. A broker should lead with non-scrapable data rather than with ethics alone.
- Provenance documentation is a selling point that reduces buyer legal workload; it is strongest when paired with data that is genuinely unavailable elsewhere.

### Gaps
- No direct on-record quotes from OpenAI, Google, Meta, Microsoft or Anthropic executives about preferring licensed over scraped data were captured in this pass.
- Court rulings on fair use (2025-2026) and their effect on buying behaviour were not researched here.
- Adobe, Moonvalley, Bria and other "licensed-only" model builders were not verified in this pass.
- Whether licensing budgets are growing or shrinking after recent rulings is not established by any source I read.
