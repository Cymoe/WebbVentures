# Legal and Compliance Constraints: Brokering/Licensing Data for AI Training and Cold B2B Outreach (as of 5 December 2026)

Informational research notes, not legal advice. Points marked **[COUNSEL]** are where a US-based broker should get a lawyer's sign-off before acting.

Method note for the report writer: most findings below come from web-search result summaries (law-firm alerts, Bloomberg Law, regulator pages) gathered in one session; only two pages were fetched in full (Norton Rose Fulbright litigation update, c. March 2026; Stobbs AI/IP bulletin, November 2026). Where sources conflicted, or where a fact rests on a single secondary/vendor source, that is flagged inline. Items I know only from background knowledge and did not source this session are in the Gaps sections, labelled as unverified.

---

## 1. Copyright: status of major AI-training rulings and settlements; licensed vs scraped/pirated data; Copyright Office 2025 report

### Takeaway
As of December 2026 there is still no appellate ruling on whether generative-AI training is fair use: two N.D. Cal. district rulings (Bartz, Kadrey, June 2025) favour training as fair use, while the only appellate decision (Third Circuit, Thomson Reuters v. Ross, 29 Sept 2026) rejected fair use for a non-generative, directly competing tool and expressly counted the lost opportunity to license for AI training as market harm. The consistent commercial signal is that provenance matters: pirated acquisition cost Anthropic $1.5B even though training itself was held fair, and music/film defendants have been settling into licensing deals, so clean, documented, licensed data carries a liability-avoidance premium.

### Cited Findings

**Bartz v. Anthropic (N.D. Cal., No. 4:24-cv-05417)**
- 23 June 2025 ruling: training Claude on copyrighted books was fair use; storing pirated copies in a central library was not, and later deciding not to train on pirated copies did not excuse the storage — [Norton Rose Fulbright](https://www.nortonrosefulbright.com/en/knowledge/publications/ce8eaa5f/ai-in-litigation-series-an-update-on-ai-copyright-cases-in-2026)
- Settlement: $1.5B total, roughly $3,000 per work before fees; terms include destroying the pirated dataset and release only past training use, not outputs — [Norton Rose Fulbright](https://www.nortonrosefulbright.com/en/knowledge/publications/ce8eaa5f/ai-in-litigation-series-an-update-on-ai-copyright-cases-in-2026)
- Final approval granted 20 July 2026 by Judge Araceli Martínez-Olguín (Judge Alsup gave preliminary approval in Sept 2025 before retiring); described as the largest copyright class settlement in US history; about $3,100 per work for 480,000+ works; objections that the price was too low rejected — [Bloomberg Law](https://news.bloomberglaw.com/ip-law/anthropic-authors-1-5-billion-deal-receives-final-approval); [Jurist](https://www.jurist.org/news/2026/07/judge-approves-record-1-5-billion-settlement-involving-anthropic/); [The Next Web](https://thenextweb.com/news/anthropic-1-5-billion-copyright-settlement-approved)
- Anthropic said more than 91% of covered authors and publishers claimed their share — [The Next Web](https://thenextweb.com/news/anthropic-1-5-billion-copyright-settlement-approved)
- Attorney-fee figures conflict across reports (a $101M award with $2.6M expenses and $18.2M reserve in one; "nearly 6.8%" of the fund in another; a cut of roughly $86M from the request in a third; class counsel's request reported as $300M by Norton Rose and $187.5M elsewhere). Check the final approval order before quoting a fee number — [Bloomberg Law](https://news.bloomberglaw.com/ip-law/anthropic-authors-1-5-billion-deal-receives-final-approval); [The Next Web](https://thenextweb.com/news/anthropic-1-5-billion-copyright-settlement-approved); [Norton Rose Fulbright](https://www.nortonrosefulbright.com/en/knowledge/publications/ce8eaa5f/ai-in-litigation-series-an-update-on-ai-copyright-cases-in-2026)
- First settlement payments were reported for the week of 23 Nov 2026 (single secondary source) — [Lawfold](https://lawfold.com/developing-ai-lawsuit/)
- The settlement sets no binding precedent; the Alsup fair-use ruling on lawfully acquired books stands — [Jurist](https://www.jurist.org/news/2026/07/judge-approves-record-1-5-billion-settlement-involving-anthropic/)

**Kadrey v. Meta (N.D. Cal.)**
- 25 June 2025 partial ruling for Meta: training Llama was fair use on the record presented, regardless of whether the books were pirated; market-harm arguments rejected as underdeveloped, though the court noted AI-generated text could dilute the market for books; DMCA CMI claim failed — [Norton Rose Fulbright](https://www.nortonrosefulbright.com/en/knowledge/publications/ce8eaa5f/ai-in-litigation-series-an-update-on-ai-copyright-cases-in-2026)
- Claims about "seeding"/uploading during torrenting remain live; motion to amend filed 11 Dec 2025; a further amended complaint reported 6 Nov 2026 (secondary source) — [Norton Rose Fulbright](https://www.nortonrosefulbright.com/en/knowledge/publications/ce8eaa5f/ai-in-litigation-series-an-update-on-ai-copyright-cases-in-2026); [Lawfold](https://lawfold.com/developing-ai-lawsuit/)

**Thomson Reuters v. Ross Intelligence (3d Cir., No. 25-2153)**
- District court (D. Del., 11 Feb 2025) granted partial summary judgment to Thomson Reuters: Westlaw headnotes are protected and Ross's copying to train a competing, non-generative legal search tool was not fair use — [Norton Rose Fulbright](https://www.nortonrosefulbright.com/en/knowledge/publications/ce8eaa5f/ai-in-litigation-series-an-update-on-ai-copyright-cases-in-2026)
- Third Circuit affirmed on 29 Sept 2026, the first federal appellate fair-use ruling on AI training. Opinion initially issued under seal pending redactions — [IPWatchdog](https://ipwatchdog.com/2026/09/30/third-circuit-affirms-revised-fair-use-ruling-against-ross-ai-legal-research-platform-in-sealed-opinion/); [Womble Bond Dickinson](https://www.womblebonddickinson.com/us/insights/digital-solutions/102o4oe/first-federal-appellate-fair-use-ruling-on-ai-training-rejects-non-generative-ai)
- Reasoning: use was commercial and "minimally transformative, at best" because Ross used the headnotes the same way Westlaw does; factor four found harm both to the legal-research market and to the opportunity to license headnotes for AI training; 2,243 headnotes held original — [Haynes Boone](https://www.haynesboone.com/news/alerts/third-circuit-rejects-fair-use-for-rosss-copying-of-westlaw-headnotes); [Akin Gump](https://www.akingump.com/en/insights/ai-law-and-regulation-tracker/third-circuit-finds-ai-training-use-of-westlaw-headnotes-is-not-fair-use-thomson-reuters-enterprise-centre-gmbh-v-ross-intelligence-inc)
- The panel distinguished Ross's tool from systems that generate original expression, leaving generative-AI questions unresolved — [Ballard Spahr](https://www.ballardspahr.com/insights/alerts-and-articles/2026/10/third-circuit-addresses-fair-use-in-ai-training-but-leaves-generative-ai-questions-unresolved)
- Ross petitioned for en banc rehearing on 3 Nov 2026; amicus briefs reported 12 Nov 2026; pending per Stobbs — [Stobbs](https://www.iamstobbs.com/insights/ai-ip-law-updates-november-2026). One low-quality source says rehearing was denied; unconfirmed — [Wansom](https://www.wansom.ai/briefly/news/third-circuit-ai-copyright-fair-use-training-ruling_23a49bfb-52f9-40ac-98fc-96e2ccf5f1dd)

**NYT v. OpenAI / In re OpenAI Copyright Infringement Litigation (S.D.N.Y.)**
- Consolidated April 2025; motion to dismiss on output claims denied 27 Oct 2025; court ordered production of 20 million output logs (orders of 5 Jan and 9 Mar 2026) — [Norton Rose Fulbright](https://www.nortonrosefulbright.com/en/knowledge/publications/ce8eaa5f/ai-in-litigation-series-an-update-on-ai-copyright-cases-in-2026)
- No fair-use ruling yet: cross-motions for summary judgment on training fair use are pending before Judge Stein, who allowed 56 amicus briefs; plaintiffs had until 25 Nov 2026 to move on output/RAG claims — [Stobbs](https://www.iamstobbs.com/insights/ai-ip-law-updates-november-2026)
- NYT and Daily News also sued Brave Software over AI-powered search — [Stobbs](https://www.iamstobbs.com/insights/ai-ip-law-updates-november-2026)
- Ontario Court of Appeal dismissed OpenAI's jurisdiction appeal (reported mid-Nov 2026), so five Canadian news organisations can sue in Ontario — [Stobbs](https://www.iamstobbs.com/insights/ai-ip-law-updates-november-2026)

**Getty Images v. Stability AI (UK)**
- Getty's appeal was heard by the Court of Appeal (covered 18 Nov 2026) on whether a model trained abroad can be an "infringing copy" once imported into the UK; BPI intervened for Getty; judgment awaited — [Stobbs](https://www.iamstobbs.com/insights/ai-ip-law-updates-november-2026)

**Disney/Universal (and Warner Bros.) v. Midjourney (C.D. Cal.)**
- No merits ruling. Plaintiffs allege unlawful training and infringing character outputs, seeking up to $150,000 per work for wilful infringement — [Norton Rose Fulbright](https://www.nortonrosefulbright.com/en/knowledge/publications/ce8eaa5f/ai-in-litigation-series-an-update-on-ai-copyright-cases-in-2026)
- Discovery fights in 2026: Midjourney sought the studios' own internal AI use — [Variety](https://variety.com/2026/film/news/midjourney-studios-ai-copyright-discovery-1236800902/). A 29 Sept 2026 order reportedly set a protocol for Midjourney to copy all image/video training data for v4–v8 into storage controlled by studio counsel — [PayAuthors](https://payauthors.com/news/2026-09-29-midjourney-training-data-production-order) (low-authority source). Dispositive motions were reported due 23 Nov 2026 — [LawsuitSignal](https://lawsuitsignal.com/disney-midjourney-lawsuit/) (low-authority source; verify on docket)
- Disney signed a three-year licence with OpenAI (Sora may generate videos featuring 200+ Disney characters; Disney to invest $1B in OpenAI) — [Norton Rose Fulbright](https://www.nortonrosefulbright.com/en/knowledge/publications/ce8eaa5f/ai-in-litigation-series-an-update-on-ai-copyright-cases-in-2026). Disney and Adobe announced a partnership for private "artist-led" models trained on Disney's own content — [Stobbs](https://www.iamstobbs.com/insights/ai-ip-law-updates-november-2026)

**Music**
- UMG settled with Udio (Oct 2025) for a "compensatory legal settlement" plus recorded-music and publishing licences for a licensed platform launching in 2026 — [Complete Music Update](https://completemusicupdate.com/universal-has-settled-its-lawsuit-with-udio-and-signed-ai-deals-with-udio-and-stability/); [Digital Music News](https://www.digitalmusicnews.com/2025/10/29/umg-udio-deal-everything-we-know/)
- Warner settled with and licensed both Udio and Suno (Nov 2025); Suno pledged new licensed models in 2026 — [Music Week](https://www.musicweek.com/labels/read/warner-music-group-signs-ai-licensing-agreement-with-udio/093097); [Music Business Worldwide](https://www.musicbusinessworldwide.com/warner-music-group-settles-with-suno/)
- Udio also signed Merlin and Kobalt deals — [Music Business Worldwide](https://www.musicbusinessworldwide.com/after-universal-warner-and-merlin-deals-now-udio-inks-licensing-agreement-with-kobalt)
- Sony, Warner and Universal each licensed Klay, whose model was trained only on licensed catalogue (Nov 2025) — [Al Jazeera](https://www.aljazeera.com/economy/2025/11/20/sony-warner-and-universal-sign-ai-music-licensing-deals-with-startup-klay)
- As of April 2026, UMG and Sony were still litigating against Suno (talks reported at an impasse) and Sony had not settled with Udio — [Opus](https://www.opus.pro/blog/ai-music-news-april-2026) (secondary; no later confirmation found)
- New suits against Suno in 2026: Elvis Presley Enterprises (copyright plus Tennessee ELVIS Act) and Reservoir Media (copyright, anti-circumvention, CMI removal) — [Stobbs](https://www.iamstobbs.com/insights/ai-ip-law-updates-november-2026)

**Other**
- Thaler v. Perlmutter: human authorship required; cert denied 2 March 2026 — [Norton Rose Fulbright](https://www.nortonrosefulbright.com/en/knowledge/publications/ce8eaa5f/ai-in-litigation-series-an-update-on-ai-copyright-cases-in-2026)
- EU: in Like Company v Google (C-250/25) AG Szpunar treated the Gemini training questions as hypothetical/inadmissible but said RAG is an online use of a press publication; CJEU judgment pending — [Stobbs](https://www.iamstobbs.com/insights/ai-ip-law-updates-november-2026)
- One tracker lists 178 AI copyright cases — [AI Lawsuit Tracker](https://ailawsuittracker.com/ai-copyright-lawsuits/) (low-authority)

**US Copyright Office, Part 3 report (pre-publication, May 2025)**
- Building a training dataset implicates the reproduction right; several steps in training/deployment could be prima facie infringement — [Jones Day](https://www.jonesday.com/en/insights/2025/05/us-copyright-office-issues-guidance-on-generative-ai-training); primary: [Copyright Office PDF](https://www.copyright.gov/ai/Copyright-and-Artificial-Intelligence-Part-3-Generative-AI-Training-Report-Pre-Publication-Version.pdf)
- No new AI exception; fair use is case by case. Training a foundation model on large diverse data will often be transformative, but training to generate expressive content that competes with the originals, especially commercially, is less likely fair — [Jenner & Block](https://www.jenner.com/en/news-insights/client-alerts/us-copyright-office-releases-pre-publication-version-of-report-on-copyright-issues-in-generative-ai-training)
- Knowing use of pirated/unlawfully accessed works "should weigh against fair use without being determinative" — [Lowenstein Sandler](https://www.lowenstein.com/news-insights/publications/client-alerts/us-copyright-office-releases-long-awaited-report-on-generative-ai-training-and-copyright-law)
- Surveys voluntary licensing (music, news, images), notes practical difficulty of licensing at full scale, and favours letting the licensing market develop, with statutory intervention only on clear market failure — [Lowenstein Sandler](https://www.lowenstein.com/news-insights/publications/client-alerts/us-copyright-office-releases-long-awaited-report-on-generative-ai-training-and-copyright-law)
- The Register of Copyrights was removed the day after release, leaving the report's status less clear; the Office said no substantive changes were expected in a final version — [Jenner & Block](https://www.jenner.com/en/news-insights/client-alerts/us-copyright-office-releases-pre-publication-version-of-report-on-copyright-issues-in-generative-ai-training)

### Inferences
- The legal value of licensed data does not rest on training being infringement. Even where training is fair use (Bartz), how copies were acquired is a separate exposure, and the Bartz settlement priced that at about $3,000 per work. A broker's product is therefore partly "clean acquisition plus paper trail".
- Ross makes an existing or likely licensing market for training data relevant to factor four. Every additional licensing deal (Disney/OpenAI, label/Udio, Klay) is evidence of such a market, which strengthens rightsholders' fair-use arguments and, in turn, buyer incentive to license. Norton Rose makes the same point about deals as market evidence.
- Buyers training models that compete with the source material (legal research, stock imagery, music) face the most fair-use risk post-Ross and should be the most willing to pay.
- The S.D.N.Y. summary-judgment ruling in the OpenAI litigation is the next major catalyst; a broker's pitch should not depend on either outcome.
- Bartz releases covered past training only, not outputs; licences a broker drafts should address output-side risk separately.

### Gaps
- No verified post-April 2026 status for UMG/Sony v. Suno or Sony v. Udio.
- Whether the Third Circuit ruled on Ross's rehearing petition (conflicting, low-quality reporting).
- Getty v. Stability first-instance UK judgment (I recall a November 2025 High Court ruling largely for Stability on secondary infringement, with limited trademark findings; not sourced this session) and the US Getty case status.
- Whether the Copyright Office ever issued a final Part 3 report.
- No source found for any Ninth or Second Circuit generative-AI fair-use decision; Stobbs/Lawfold indicate none exists as of November 2026.
- Concord/UMG v. Anthropic (lyrics) status not researched beyond a passing mention.

---

## 2. Rights clearance: verifying the data owner can actually license

### Takeaway
Possession of a dataset is not the right to license it for AI training; the broker must trace chain of title per content type (contributor terms, work-for-hire, platform ToS, underlying music/film rights, likeness, biometrics) and should assume older terms and privacy notices that predate AI training do not cover it. **[COUNSEL]** for any dataset involving UGC, faces/voices, health, or music.

### Cited Findings
- UGC platforms have licensed content to AI developers relying on catch-all licence grants in user agreements; Bloomberg Law flagged that this leaves contributor consent and recourse questions open — [Bloomberg Law](https://news.bloomberglaw.com/ip-law/google-reddit-ai-deal-just-the-start-for-social-media-licensing)
- The FTC has warned that quietly/retroactively changing terms of service or privacy policies to permit AI training can be unfair or deceptive, and that AI companies must honour privacy and confidentiality commitments; past remedies include deletion of models and algorithms built on improperly obtained data — [Mintz](https://www.mintz.com/insights-center/viewpoints/54731/2024-01-19-ftc-warns-ai-companies-honor-privacy-and); [Crowell](https://www.crowell.com/en/insights/client-alerts/need-a-reminder-about-ai-privacy-compliance-consider-the-risk-of-ftc-enforcement-actions-against-ai-model-as-a-service-companies)
- FTC's OkCupid action treated undisclosed sharing of user photos to train a facial-recognition model as deception under Section 5 (reported remedy: 20-year order, no fine; not final when reported) — [ComplexDiscovery](https://complexdiscovery.com/ftcs-okcupid-action-reframes-ai-training-data-as-a-consumer-protection-issue/)
- Commentary: the privacy promise in force when data was collected may continue to govern that data, and acquiring or licensing data does not itself confer permission to train on personal data — [General Legal](https://general.legal/blog/your-old-privacy-policy-limits-the-data-your-ai-can-learn-from) (practitioner blog)
- Collective licensing exists for text: CCC's AI Systems Training License is a voluntary, non-exclusive collective licence for external AI training uses, with royalties distributed to rightsholders — [CCC product sheet](https://www.copyright.com/wp-content/uploads/2025/11/AI-Systems-Training-License-Product-Sheet.pdf)
- Vendor definition of "rights-cleared" data: explicitly licensed for training, fine-tuning and commercial deployment, with model releases and IP rights secured — [Depositphotos](https://blog.depositphotos.com/rights-cleared-ai-data-licensing.html) (marketing source)
- Illinois BIPA: 2024 amendment (SB 2979, effective 2 Aug 2024) limits each person to one recovery per collection method; Seventh Circuit held in Clay v. Union Pacific (April 2026) that the cap applies retroactively. Liability standards in Section 15 (notice, written consent, retention policy) are unchanged; damages remain $1,000 per negligent and $5,000 per reckless/intentional violation, so class exposure is still large — [Sidley](https://datamatters.sidley.com/2026/04/08/seventh-circuit-limits-potential-damages-under-bipa-holds-2024-amendment-applies-retroactively/); [Inside Privacy (Covington)](https://www.insideprivacy.com/data-privacy/seventh-circuit-holds-that-bipa-amendment-applies-retroactively/); [DWT](https://www.dwt.com/blogs/privacy--security-law-blog/2024/08/illinois-bipa-biometrics-law-amended-for-damages)
- Likeness/voice: Tennessee's ELVIS Act is being asserted against an AI music generator (Elvis Presley Enterprises v. Suno) — [Stobbs](https://www.iamstobbs.com/insights/ai-ip-law-updates-november-2026). The federal NO FAKES Act had not been enacted as of June 2026 — [Venable](https://www.venable.com/insights/publications/2026/06/a-new-framework-for-ai-permissions-in)
- Music requires both recorded-music and publishing rights: UMG's Udio deal expressly covered both — [Complete Music Update](https://completemusicupdate.com/universal-has-settled-its-lawsuit-with-udio-and-signed-ai-deals-with-udio-and-stability/)
- Anti-circumvention and CMI-removal claims are being pleaded alongside copyright (Reservoir v. Suno), so how data was extracted matters, not only who owns it — [Stobbs](https://www.iamstobbs.com/insights/ai-ip-law-updates-november-2026)
- Purely AI-generated material is not copyrightable (Thaler), which affects what a "licence" of synthetic data actually conveys — [Norton Rose Fulbright](https://www.nortonrosefulbright.com/en/knowledge/publications/ce8eaa5f/ai-in-litigation-series-an-update-on-ai-copyright-cases-in-2026)
- Buyers increasingly seek warranties on source, accuracy and ownership of training data and the right to use it for training — [Morgan Lewis](https://www.morganlewis.com/-/media/files/publication/outside-publication/article/2026/negotiating-ai-provisions-in-commercial-and-technology-contracts-where-the-market-is-heading-the-licensing-journal.pdf)

### Inferences
Practical clearance checklist a broker would need (my synthesis; each item is a diligence question, not a sourced legal rule):
- **Origin**: how was each record created or acquired (first-party creation, employee work, contractor, user upload, purchased, scraped)? Scraped or pirated origin is disqualifying after Bartz.
- **Employees vs contractors**: employee-created works are normally owned by the employer; contractor works need a written assignment or qualifying work-for-hire agreement. Ask for the template contractor agreement and samples.
- **UGC / contributors**: obtain the ToS and contributor agreement versions in force when content was uploaded; check the licence grant is sublicensable, covers "machine learning/AI training" or is broad enough, and whether later amendments were properly noticed (FTC retroactive-change warning).
- **Third-party platform data**: if the seller's data came from another platform or API, that platform's terms usually forbid resale/training; get the upstream agreement.
- **Embedded third-party content**: stock images, quoted text, music beds, logos inside otherwise owned content.
- **Music**: master and composition rights, plus any artist-consent provisions; **film/TV**: underlying rights, guild/union restrictions on AI use and performer consent.
- **People**: model/voice releases covering AI training and synthetic replicas; state publicity statutes (e.g. Tennessee ELVIS Act); biometric consent under BIPA wherever faces, voiceprints or similar identifiers of Illinois residents may be present.
- **Encumbrances**: exclusivity already granted, liens, prior AI licences, pending disputes, opt-out signals (robots.txt/RSL/TDM reservations).
- **Paper**: seller rep-and-warranty, indemnity, and a provenance datasheet that the buyer can reuse for EU AI Act / AB 2013 disclosures.

### Gaps
- No session source on specific guild terms (SAG-AFTRA/WGA AI provisions), work-for-hire doctrine detail, or state publicity statutes beyond Tennessee (e.g. California AB 2602/AB 1836, New York digital replica law) — these are from background knowledge and need verification. **[COUNSEL]**
- No source located on BIPA suits specifically targeting training-dataset sellers; the one generative-AI scraping privacy class action surfaced (vs. Microsoft/OpenAI under California law) was reportedly dismissed, unverified.
- Texas CUBI and Washington biometric law not researched.

---

## 3. Privacy: GDPR, CCPA/CPRA and state laws, HIPAA de-identification, FTC; data broker registration

### Takeaway
If a dataset contains personal information about people the broker has no direct relationship with and the broker sells or licenses it, the broker is very likely a "data broker" that must register in California (and potentially Vermont, Texas, Oregon) and, since 1 August 2026, process California DROP deletion requests every 45 days with $200-per-request-per-day penalties. The cleanest position is to deal only in non-personal or properly de-identified data, or to act as an intermediary that never takes possession; either design choice needs **[COUNSEL]**.

### Cited Findings

**California Delete Act / DROP**
- Data brokers must register annually with CalPrivacy (CPPA) by 31 January via a DROP business account; 2026 fee $6,000 plus processing fee — [CalPrivacy: account creation, fees, registration](https://privacy.ca.gov/drop-for-data-brokers/account-creation-fees-and-annual-registration/)
- Fee rises to $9,500 from January 2027 — [Manatt](https://www.manatt.com/insights/newsletters/client-alert/california-s-first-of-its-kind-data-deletion-platform-goes-live-what-businesses-should-know)
- From 1 August 2026 brokers must access DROP and process consumer deletion requests at least every 45 days — [CalPrivacy: processing DROP requests](https://privacy.ca.gov/drop-for-data-brokers/process-drop-requests/); [CPPA](https://cppa.ca.gov/data_brokers)
- Penalty: $200 per deletion request per day of non-compliance; independent third-party audit required from 1 Jan 2028 and every three years after — [Fenwick](https://www.fenwick.com/insights/publications/dont-drop-ball-upcoming-changes-california-delete-act-five-key-steps-companies); [Kelley Drye](https://www.kelleydrye.com/viewpoints/blogs/ad-law-access/getting-ready-to-use-the-drop)
- The 2026 registry requires brokers to disclose whether they have sold or shared data with generative-AI developers (SB 361 additions) — [Paul Weiss](https://www.paulweiss.com/media/iwqcyhpo/california_privacy_updates_q1_2026.pdf); [Troutman](https://www.troutman.com/insights/understanding-the-california-delete-act-key-insights-and-implications/)
- CalPrivacy is actively enforcing the Delete Act against unregistered brokers — [Clark Hill](https://www.clarkhill.com/news-events/news/is-your-business-a-data-broker-californias-drop-goes-live-and-calprivacy-continues-to-enforce-delete-act/)

**Other registration states**
- CalPrivacy states four states require data broker registration: California, Oregon, Texas, Vermont — [CalPrivacy](https://privacy.ca.gov/data-brokers)
- Texas: register with Secretary of State, $300 fee; penalty up to $100/day plus fees, capped at $10,000 per 12 months — [WilmerHale](https://www.wilmerhale.com/en/insights/blogs/wilmerhale-privacy-and-cybersecurity-law/20231214-texas-and-oregon-adopt-new-rules-for-data-broker-laws); [Cozen O'Connor](https://cozen.com/news-resources/publications/2024/new-data-broker-laws-in-texas-and-oregon)
- Oregon (HB 2052): a data broker is a business that "collects and sells or licenses brokered personal data"; no minimum threshold — [WilmerHale](https://www.wilmerhale.com/en/insights/blogs/wilmerhale-privacy-and-cybersecurity-law/20231214-texas-and-oregon-adopt-new-rules-for-data-broker-laws)
- Vermont amended its data broker law in the 2025–26 session (H.211, "data brokers and personal information") — [Vermont JFO](https://ljfo.vermont.gov/assets/Publications/2025-2026-House-Bills/H.211-An-act-relating-to-data-brokers-As-enacted.pdf); statute at [9 V.S.A. § 2446](https://legislature.vermont.gov/statutes/section/09/062/02446)
- One vendor guide claims Connecticut and New Jersey added broker obligations in 2026; conflicts with CalPrivacy's "four states" statement — [DataGrail](https://www.datagrail.io/blog/data-privacy/data-broker-compliance/) (unverified)
- More states are moving to track broker sales — [Bloomberg Law](https://news.bloomberglaw.com/us-law-week/more-states-aim-to-rein-in-track-broker-sales-of-personal-data)

**CCPA/CPRA and other state privacy laws**
- From 1 Jan 2026 a business must complete a risk assessment before selling or sharing personal information or processing sensitive personal information — [CPPA 2026 updates](https://cppa.ca.gov/pdf/things_to_know_before_2026_updates.pdf)
- Consumers can opt out of sale/sharing, including by Global Privacy Control; neural data is sensitive PI from 2026 — [California AG](https://oag.ca.gov/ccpa); [CPPA 2026 updates](https://cppa.ca.gov/pdf/things_to_know_before_2026_updates.pdf)
- AB 1542 (2026) would ban selling/sharing sensitive PI outright; reached the governor (deadline 30 Sept 2026); signature status not confirmed — [Kelley Drye](https://www.kelleydrye.com/viewpoints/blogs/ad-law-access/californias-2026-legislative-session-wraps-a-wave-of-privacy-and-ai-bills-reaches-the-governor-with-key-child-safety-and-ai-measures-signed-into-law)
- Roughly 20 states have comprehensive privacy laws with sale opt-outs; Maryland prohibits sale of sensitive data entirely — [Chambers 2026 guide](https://chambers.com/practice-guides/guides/data-protection-privacy-2026/usa-california/trends-and-developments) (as summarised in search results; verify)
- Stanford HAI research found companies buying and selling data are widely non-compliant with California law — [Stanford HAI](https://hai.stanford.edu/news/companies-that-buy-and-sell-your-data-are-not-following-californias-strict-privacy-laws)

**HIPAA**
- Two de-identification methods under 45 CFR 164.514(a)–(b): Safe Harbor (remove 18 listed identifiers and have no actual knowledge the remainder is identifying) and Expert Determination (qualified statistical expert documents that re-identification risk is very small) — [HHS OCR](https://www.hhs.gov/hipaa/for-professionals/special-topics/de-identification/index.html)
- Properly de-identified data is not PHI, so the Privacy Rule's authorisation requirement and prohibition on sale of PHI do not apply and a covered entity may be paid for it; Safe Harbor often strips so much detail that Expert Determination is preferred for AI training — [Morgan Lewis](https://www.morganlewis.com/zh-tw/pubs/2026/06/feeding-the-machine-improving-population-health-analyses-through-ai-tools); [Paubox](https://www.paubox.com/blog/can-de-identified-data-be-used-to-train-ai-under-hipaa)

**FTC**
- Section 5 theories applied to AI training data: broken privacy promises, undisclosed sharing for model training, retroactive policy changes; remedies include algorithmic disgorgement (Everalbum) — [Mintz](https://www.mintz.com/insights-center/viewpoints/54731/2024-01-19-ftc-warns-ai-companies-honor-privacy-and); [Crowell](https://www.crowell.com/en/insights/client-alerts/need-a-reminder-about-ai-privacy-compliance-consider-the-risk-of-ftc-enforcement-actions-against-ai-model-as-a-service-companies); [ComplexDiscovery](https://complexdiscovery.com/ftcs-okcupid-action-reframes-ai-training-data-as-a-consumer-protection-issue/)

**UK/EU**
- UK GDPR applies to B2B and dataset processing whenever personal data is involved; ICO issued guidance that AI-assisted subject access requests are valid — [ICO B2B marketing](https://ico.org.uk/for-organisations/direct-marketing-and-privacy-and-electronic-communications/business-to-business-marketing/); [Stobbs](https://www.iamstobbs.com/insights/ai-ip-law-updates-november-2026)

### Inferences
- A US broker whose catalogue is limited to non-personal content (code, documents, sensor data, licensed media without identifiable people) avoids most of this section; the moment datasets include names, emails, faces, voices, device IDs or health records, registration, DROP processing, opt-out and risk-assessment duties are triggered.
- Deal structure matters: a broker that only introduces parties and never "collects and sells" the data may fall outside broker definitions, whereas one that takes custody and relicenses probably falls inside. This is a definitional question for **[COUNSEL]**; the California definition turns on selling PI of consumers with whom the business has no direct relationship (stated from background knowledge, see Gaps).
- HIPAA de-identification does not satisfy state law automatically, and de-identified health data from non-HIPAA sources (apps, wearables) is governed by FTC and state consumer-health-data laws instead.
- Deletion rights (DROP, CCPA, GDPR erasure) flow downstream: licences need a mechanism to pass deletion requests to buyers, and buyers will ask how that affects trained models.

### Gaps
- GDPR specifics were not sourced this session. From background knowledge (unverified here): selling EU residents' personal data requires an Article 6 lawful basis, Article 14 notice to data subjects for indirectly obtained data, transfer mechanism for US import (SCCs or Data Privacy Framework), and extra conditions for special-category data; EDPB Opinion 28/2024 (Dec 2024) addresses legitimate interest for AI model training and says unlawfully processed training data can taint a model's deployment. **[COUNSEL]**
- Exact statutory definitions and exemptions for "data broker" in CA/VT/TX/OR (e.g. FCRA/GLBA/HIPAA carve-outs, Texas revenue/volume thresholds) and Oregon/Vermont fee amounts were not retrieved.
- Whether AB 1542 was signed.
- State consumer-health-data laws (Washington My Health My Data Act, Nevada) and children's data (COPPA) not researched.
- CCPA "deidentified" standard and contractual requirements for recipients not sourced.

---

## 4. Regulation: EU AI Act GPAI obligations, California AB 2013, 2026 developments, and provenance demand

### Takeaway
Model developers now have to publish what they trained on in both the EU (mandatory training-content summary template; Commission enforcement powers from 2 August 2026) and California (AB 2013 summaries since 1 January 2026), including whether data is copyrighted, licensed or purchased and whether it contains personal information. That converts dataset provenance documentation from a nice-to-have into an input buyers need for their own filings.

### Cited Findings

**EU AI Act (GPAI)**
- GPAI obligations began applying 2 August 2025; the AI Office published a mandatory template for the public summary of training content on 24 July 2025; the Code of Practice (Transparency, Copyright, Safety & Security chapters) is voluntary — [European Commission](https://digital-strategy.ec.europa.eu/en/news/commission-presents-template-general-purpose-ai-model-providers-summarise-data-used-train-their); [Mayer Brown](https://www.mayerbrown.com/en/insights/publications/2025/08/eu-ai-act-news-rules-on-general-purpose-ai-start-applying-guidelines-and-template-for-summary-of-training-data-finalized); [WilmerHale](https://wilmerhale.com/en/insights/blogs/wilmerhale-privacy-and-cybersecurity-law/european-commission-releases-mandatory-template-for-public-disclosure-of-ai-training-data)
- Models placed on the market before 2 Aug 2025 have until 2 Aug 2027 to publish the summary; AI Office enforcement of GPAI rules starts 2 Aug 2026 — [Skadden](https://www.skadden.com/insights/publications/2025/08/eus-general-purpose-ai-obligations); [Bird & Bird](https://cm.twobirds.com/en/insights/2025/taking-the-eu-ai-act-to-practice-decoding-the-gpai-code-of-practice-and-the-training-data-summary-te)
- GPAI providers must have a copyright policy that identifies and honours machine-readable rights reservations (TDM opt-outs) — [Clifford Chance](https://www.cliffordchance.com/insights/resources/blogs/ip-insights/2025/10/copyright-compliance-under-the-eu-ai-act-for-gpai-model-providers.html)
- The Commission launched a consultation on protocols for reserving rights from text and data mining under the AI Act and the Code — [European Commission, Code of Practice page](https://digital-strategy.ec.europa.eu/en/policies/ai-code-practice)
- Digital Omnibus: proposed 19 Nov 2025; a 7 May 2026 political agreement reportedly kept the August 2026 GPAI enforcement date while extending other (mainly high-risk) obligations to 2 Dec 2027 if formally adopted — [Cloud Security Alliance research note](https://labs.cloudsecurityalliance.org/wp-content/uploads/2026/05/CSA_research_note_eu_ai_act_gpai_enforcement_20260509-csa-styled.pdf) (single secondary source; verify against Official Journal)
- EU AI Act applies in Northern Ireland in limited product-integrated cases from 10 Nov 2026 via the Windsor Framework — [Stobbs](https://www.iamstobbs.com/insights/ai-ip-law-updates-november-2026)

**California AB 2013 (Generative AI Training Data Transparency Act)**
- Effective 1 Jan 2026: developers of generative AI systems made available to Californians must post a high-level summary of training datasets — [Goodwin](https://www.goodwinlaw.com/en/insights/publications/2026/01/alerts-otherindustries-californias-ab-2013-takes-effect); [Crowell](https://www.crowell.com/en/insights/client-alerts/californias-ab-2013-requires-generative-ai-data-disclosure-by-january-1-2026)
- Required content includes dataset sources/owners, whether datasets contain copyrighted, trademarked or patented material, whether they were purchased or licensed, and whether they include personal information or aggregate consumer information as defined in the CCPA — [Stanford CIS](https://cyberlaw.stanford.edu/publications/californias-ab-2013-generative-ai-developers-must-show-their-data); [Mintz](https://www.mintz.com/insights-center/viewpoints/54731/2026-01-15-californias-genai-data-training-compliance-law-ab-2013)
- No express penalty or enforcement agency in the statute; legislative analysis suggests enforcement through the Unfair Competition Law — [Goodwin (2025)](https://www.goodwinlaw.com/en/insights/publications/2025/06/alerts-ai-californias-ab-2013-generative-ai-developers-show-their-data)
- xAI sued on 29 Dec 2025 claiming the law compels disclosure of proprietary datasets; the law reportedly survived the first stage of that constitutional challenge — [Corporate Compliance Insights](https://www.corporatecomplianceinsights.com/exploring-californias-generative-ai-training-data-transparency-act/)
- OpenAI and Anthropic posted training-data transparency documentation in response — [Mintz](https://www.mintz.com/insights-center/viewpoints/54731/2026-01-15-californias-genai-data-training-compliance-law-ab-2013)

**Other 2026 developments**
- California's 2026 session sent a further wave of privacy and AI bills to the governor — [Kelley Drye](https://www.kelleydrye.com/viewpoints/blogs/ad-law-access/californias-2026-legislative-session-wraps-a-wave-of-privacy-and-ai-bills-reaches-the-governor-with-key-child-safety-and-ai-measures-signed-into-law)
- UK: government declined (20 Nov 2026) to commit to a dedicated AI Bill; a Commons committee report called for statutory AI safety regulation — [Stobbs](https://www.iamstobbs.com/insights/ai-ip-law-updates-november-2026)
- Australia announced mandatory AI safety legislation (10 Nov 2026) and is considering Copyright Act amendments; Indonesia proposed new creator/press economic rights; WIPO SCCR met 30 Nov–4 Dec 2026 with a scoping study on AI training and copyright — [Stobbs](https://www.iamstobbs.com/insights/ai-ip-law-updates-november-2026)
- California's data broker registry now asks whether data was sold to generative-AI developers — [Paul Weiss](https://www.paulweiss.com/media/iwqcyhpo/california_privacy_updates_q1_2026.pdf)

### Inferences
- Both the EU template and AB 2013 ask whether data was licensed/purchased and from what kind of source. A broker that ships each dataset with a standard provenance sheet (source owner, collection method and dates, rights basis, copyright status, personal-data status, opt-out handling) is delivering something the buyer must otherwise assemble itself.
- EU copyright-policy obligations make honouring TDM reservations a buyer requirement, so sellers whose data was gathered in breach of opt-outs is less saleable to any developer with EU exposure.
- I found no source quantifying increased buyer demand for provenance documentation; the demand link is an inference from the disclosure obligations and from law-firm reports of buyers seeking provenance warranties (Section 5).

### Gaps
- Formal adoption status and final text of the Digital Omnibus.
- Any AI Office enforcement action or fine against a GPAI provider since August 2026: none found.
- Any AB 2013 enforcement action: none found; current status of xAI v. Bonta beyond "survived first hurdle".
- UK copyright/AI legislation outcome (the text-and-data-mining consultation and reports required under the Data (Use and Access) Act 2025) not researched.
- US federal: status of any federal preemption of state AI laws or the TRAIN Act / Generative AI Copyright Disclosure Act not researched.

---

## 5. Contracts: standard terms and templates in AI data licence agreements

### Takeaway
There is no single market-standard AI training data licence; deals are bespoke, built around a tightly defined scope of permitted AI uses, provenance reps and warranties, and heavily negotiated indemnities. Emerging standards (RSL 1.0, CC Signals, CCC's collective licence, DPA positions) are useful reference points and signalling layers but are not substitutes for a negotiated agreement. **[COUNSEL]** to draft the broker's seller-side and buyer-side templates.

### Cited Findings
- Scope should state explicitly whether the licence covers training, fine-tuning, retrieval augmentation (RAG), evaluation, synthetic-data generation and commercial deployment — [Emergent glossary](https://emergent.sh/glossary/training-data-licensing) (vendor source; consistent with law-firm guidance below)
- Reed Smith's overview of AI licensing features covers scope/field of use, exclusivity, payment structures, term and what happens to trained models on termination — [Reed Smith](https://www.reedsmith.com/articles/entertainment-media-guide-to-ai-three-years-on/the-key-features-of-ai-licensing/) (page not fetched in full; cited from search summary)
- Buyers increasingly demand warranties on the source, accuracy and ownership of training data and the right to use it for AI training; providers often disclaim non-infringement and fitness — [Morgan Lewis](https://www.morganlewis.com/-/media/files/publication/outside-publication/article/2026/negotiating-ai-provisions-in-commercial-and-technology-contracts-where-the-market-is-heading-the-licensing-journal.pdf); [Taft](https://www.taftlaw.com/news-events/law-bulletins/the-expanding-prevalence-of-ai-clauses-in-contracts/)
- Indemnities should extend to claims arising from training-data sources and subcontractors; risk allocation should cover infringement, inaccurate rights representations, privacy violations and third-party restrictions — [National Law Review](https://natlawreview.com/article/navigating-ai-ownership-commercial-and-license-agreements-key-considerations); [IAPP](https://iapp.org/news/a/contracting-around-ai-reading-the-fine-print)
- Other recurring points: deletion of data (and treatment of model weights) on termination; personal-data roles under privacy law; whether marketplace datasets expressly include AI training — [Sprintlaw UK](https://sprintlaw.co.uk/articles/ai-data-licence-agreement/); [IAB/Lowenstein playbook, Dec 2025](https://www.lowenstein.com/media/rvhljupg/iab_ai_intellectual_property_and_transactions_digital_advertising_playbook_december_2025.pdf)
- IPO published a Customer Contracting Toolkit for B2B AI Services (July 2026) — [IPO](https://ipo.org/wp-content/uploads/2026/07/Customer-Contracting-Toolkit-for-B2B-AI-Services-FINAL.pdf)
- A Microsoft-hosted data use agreement template has the data provider give no warranties about the user's rights to use or distribute the resulting model — [Microsoft](https://query.prod.cms.rt.microsoft.com/cms/api/am/binary/RE4Rjfq)
- Deal reference points: Bartz release covered past training only, not outputs; Disney/OpenAI is a three-year term with character-level scope and an equity component; label deals pair a settlement of past use with a forward licence and product restrictions — [Norton Rose Fulbright](https://www.nortonrosefulbright.com/en/knowledge/publications/ce8eaa5f/ai-in-litigation-series-an-update-on-ai-copyright-cases-in-2026); [Music Business Worldwide](https://www.musicbusinessworldwide.com/warner-music-group-settles-with-suno/)

**Standards and templates**
- RSL (Really Simple Licensing): open standard for machine-readable licensing terms (attribution, pay-per-crawl, pay-per-inference); launched Sept 2025; RSL 1.0 published as an official specification; an RSL Collective acts as a collective licensing body — [TechCrunch](https://techcrunch.com/2025/09/10/rss-co-creator-launches-new-protocol-for-ai-data-licensing/); [RSL Standard](https://rslstandard.org/press/rsl-1-specification-2025); [Editor & Publisher](https://www.editorandpublisher.com/stories/rsl-ai-licensing-10-now-an-official-industry-standard,259144)
- RSL Media released a "Human Consent Standard" for AI permissions in entertainment (likeness/voice); enforceability partly depends on legislation such as NO FAKES, not enacted as of June 2026 — [Venable](https://www.venable.com/insights/publications/2026/06/a-new-framework-for-ai-permissions-in)
- CC Signals: Creative Commons framework of legal tools and norms for reciprocity in AI use; RSL 1.0's contribution-based licensing is its first application; CC is still testing ways to add legal enforceability and plans a public alpha of the CC Signals legal tool in 2027 — [Creative Commons](https://creativecommons.org/2025/12/10/integrating-choices-in-open-standards/); [CC Signals one-pager](https://creativecommons.org/wp-content/uploads/2026/11/CC-Signals-One-Pager.pdf)
- Dataset Providers Alliance: formed June 2024 by AI data licensing companies to advocate for creator rights and clearer collection practices — [NISO](https://niso.org/niso-io/2024/06/new-organization-dataset-providers-formed); [TechCrunch](https://techcrunch.com/2025/09/10/rss-co-creator-launches-new-protocol-for-ai-data-licensing/)
- CCC AI Systems Training License: voluntary, non-exclusive collective licence — [CCC](https://www.copyright.com/wp-content/uploads/2026/03/AISTL-Overview-Sheet.pdf)

### Inferences
Term sheet a broker should expect to negotiate (synthesis of the above plus general licensing practice; not a sourced standard):
- **Grant/scope**: non-exclusive by default; enumerated uses (pre-training, fine-tuning, evaluation, RAG, synthetic data); named models or model families; internal vs commercial deployment; no resale or redistribution of raw data; affiliates and cloud processors.
- **Exclusivity**: priced separately, usually time-limited or field-limited.
- **Output restrictions**: no verbatim regurgitation; no likeness/voice cloning without separate consent; attribution rules for RAG.
- **Reps and warranties (seller to broker, broker to buyer, back-to-back)**: ownership/authority; lawful collection; no breach of third-party terms; privacy-law compliance and consent basis; no special-category/biometric/children's data unless disclosed; accuracy of the provenance datasheet.
- **Indemnity**: IP and privacy claims arising from the data; caps (often a multiple of fees), with uncapped or super-capped carve-outs heavily contested; buyer indemnity for misuse beyond scope.
- **Audit and reporting**: usage certification, audit rights, records to support EU AI Act / AB 2013 disclosures.
- **Deletion/takedown**: removal of specific records on rights or privacy claims (DROP/GDPR pass-through); deletion of raw data at term end; trained weights normally survive, which should be stated expressly.
- **Term/payment**: fixed term (the Disney/OpenAI deal is three years), one-time vs recurring fees, refresh deliveries, MFN and benchmarking clauses.
- **Broker-specific**: whether the broker is a licensor of record (carries warranty risk) or an agent (commission only); non-circumvention; E&O/IP insurance.
- A broker acting as licensor of record sits in the middle of back-to-back indemnities and needs seller creditworthiness or insurance behind them.

### Gaps
- Could not confirm that the Dataset Providers Alliance publishes a model licence; found only its formation and advocacy role (I recall a 2024 position paper favouring opt-in; unverified).
- No public data on typical indemnity caps, price per record/token, or prevalence of exclusivity in 2026 deals.
- Reed Smith, Morgan Lewis and IAB documents were not read in full; the specifics above rely on search summaries.

---

## 6. Cold outreach: CAN-SPAM, TCPA, GDPR/PECR, CASL, LinkedIn, bulk sender rules

### Takeaway
Cold B2B email is lawful in the US without prior consent if CAN-SPAM formalities are met, and is workable in the UK for corporate subscribers, but Canada's CASL requires express or narrowly defined implied consent and EU/UK GDPR requires a documented lawful basis and opt-out; calls and texts are far riskier than email under the TCPA. Deliverability rules (SPF/DKIM/DMARC, one-click unsubscribe, complaint rates under 0.1–0.3%) and LinkedIn's ban on automation are practical constraints as binding as the statutes.

### Cited Findings

**CAN-SPAM (US)**
- No prior consent required for commercial email, including B2B, but every message needs accurate sender identification and a working opt-out; there is no B2B exemption; opt-outs must be honoured within 10 business days — [Prospeo](https://prospeo.io/s/can-spam-act-unsubscribe); [Sender](https://www.sender.net/blog/can-spam-compliance/); [Instantly](https://instantly.ai/blog/b2b-email-list-compliance-gdpr-canspam) (vendor sources; primary source is the FTC compliance guide, see Gaps)

**Mailbox-provider bulk sender rules**
- Google and Yahoo (from Feb 2024): senders of 5,000+ messages/day to personal Gmail/Yahoo accounts must authenticate with SPF, DKIM and DMARC, offer one-click unsubscribe, and process unsubscribes within 2 days — [MarTech](https://martech.org/new-rules-for-bulk-email-senders-from-google-yahoo-what-you-need-to-know/)
- Microsoft announced equivalent requirements for high-volume senders to its consumer mailboxes in April 2025 — [MarTech](https://martech.org/new-rules-for-bulk-email-senders-from-google-yahoo-what-you-need-to-know/)
- Spam-complaint threshold: keep below 0.1% and never reach 0.3% (sources vary between the two numbers; 0.1% is the safe planning figure) — [Valley](https://www.joinvalley.co/blog/compliant-cold-email-gdpr-google-yahoo-rules); [Mailshake](https://mailshake.com/?p=18047)
- Scope caveat: Google's sender guidelines state they do not apply to messages sent to Google Workspace accounts, and Microsoft's rule covers consumer services, so many business inboxes are outside the formal rules, though filtering still applies — [Valley](https://www.joinvalley.co/blog/compliant-cold-email-gdpr-google-yahoo-rules) (vendor summary of Google FAQ)

**TCPA (US calls/texts)**
- The FCC's one-to-one consent rule was vacated by the Eleventh Circuit in January 2025 and the FCC removed it; the prior standard remains: prior express written consent for marketing robocalls/robotexts (autodialed or prerecorded/artificial voice) — [ComplianceHub](https://compliancehub.wiki/tcpa-2026-consent-revocation-one-to-one-rule-vacated-compliance/); [Vida](https://vida.io/blog/tcpa-2026-what-changed) (secondary sources)
- Timing of the FCC "revoke-all" consent-revocation rule is reported inconsistently (delayed to 31 Jan 2027 in some sources; in effect April 2026 in others); verify with the FCC order — [Vida](https://vida.io/blog/tcpa-2026-what-changed); [Elevarus](https://elevarus.com/one-to-one-consent-lead-generation-compliance/)

**Canada (CASL)**
- B2B is not automatically exempt; a message is not exempt merely because it goes to a corporate address, between businesses, or via LinkedIn. Express or implied consent is required — [Substance Law](https://substancelaw.ca/casl-compliance/)
- Implied consent by "conspicuous publication" applies only if the recipient published the address (or caused it to be), with no statement refusing unsolicited messages, and the message is relevant to the recipient's business role; the sender bears the burden of proof — [CRTC guidance](https://crtc.gc.ca/eng/com500/guide.htm)
- CompuFinder (Federal Court of Appeal, 2020): CASL is constitutional; conspicuous publication does not permit harvesting addresses from third-party directories; the B2B exemption is narrow and requires a real relationship between the organisations — [Torys](https://www.torys.com/en/our-latest-thinking/publications/2020/06/fca-confirms-casl-is-constitutional-but-limits-business-communications-exemption); [BLG](https://www.blg.com/en/insights/2020/07/federal-court-of-appeal-rules-casl-constitutionally-valid-and-provides-interpretive-guidance); [Bennett Jones](https://www.bennettjones.com/insights/blogs/2016/11/crtc-assesses-conspicuous-publication-basis-of-implied-consent-in-casl-enforcement-decision)

**UK (PECR / UK GDPR)**
- PECR's consent rule for email/text marketing does not apply to corporate subscribers (companies, LLPs, Scottish partnerships, some government bodies); sole traders and some partnerships are treated as individuals, so consent or soft opt-in is required — [ICO B2B marketing](https://ico.org.uk/for-organisations/direct-marketing-and-privacy-and-electronic-communications/business-to-business-marketing/); [ICO electronic mail rules](https://ico.org.uk/for-organisations/guide-to-pecr/guidance-on-direct-marketing-using-electronic-mail/what-are-the-rules-on-direct-marketing-using-electronic-mail)
- UK GDPR still applies where a named person's business email is processed; the sender must identify itself, offer an opt-out, and keep a suppression list — [ICO B2B marketing](https://ico.org.uk/for-organisations/direct-marketing-and-privacy-and-electronic-communications/business-to-business-marketing/); [ICO small-organisation FAQ](https://ico.org.uk/for-organisations/advice-for-small-organisations/frequently-asked-questions/marketing/)

**EU (GDPR / ePrivacy)**
- GDPR requires consent or a documented legitimate interest for B2B cold email to named individuals — [Instantly](https://instantly.ai/blog/b2b-email-list-privacy-consent-legitimate-interest/); [DesignRush](https://www.designrush.com/agency/digital-marketing/trends/email-marketing-compliance) (vendor sources)

**LinkedIn**
- User Agreement (effective 3 Nov 2025) prohibits developing or using software, scripts, robots, crawlers, browser plugins or add-ons to scrape or copy data or to automate activity, and bypassing access controls — [LeadGenius](https://www.leadgenius.com/resources/linkedins-b2b-data-crackdown-what-changed-by-2026) (secondary; verify against LinkedIn's User Agreement and "Prohibited software and extensions" help page)
- Enforcement: LinkedIn sued Proxycurl (Jan 2025), obtained a permanent injunction requiring deletion of all LinkedIn data (July 2025), and sued ProAPIs over a fake-account scraping operation; LinkedIn says every scraping suit it has filed ended in a judgment prohibiting scraping — [LinkedIn](https://news.linkedin.com/2025/LinkedInWinsLegalBattleToProtectMemberData); [LinkedIn](https://news.linkedin.com/2025/linkedin-takes-legal-action-to-defend-member-privacy); [Bloomberg Law](https://news.bloomberglaw.com/artificial-intelligence/linkedins-war-against-bot-scrapers-ramps-up-as-ai-gets-smarter)
- Reported enforcement outcomes for users of unsupported automation include account restriction — [Unipile](https://www.unipile.com/is-linkedin-scraping-legal/) (vendor source)

### Inferences
- Lowest-risk outreach stack for a US broker: low-volume, individually relevant email from an authenticated secondary domain, with physical address, clear identity, and a one-click unsubscribe honoured within 2 days (meeting the stricter mailbox rule also meets CAN-SPAM's 10 business days); manual LinkedIn messages only; no auto-dialled calls or texts to mobiles without written consent.
- Segment prospect lists by jurisdiction before sending: US (CAN-SPAM), UK corporate (PECR-exempt but UK GDPR notice/opt-out), UK sole traders and EU (lawful basis and, in several member states, prior consent), Canada (need a CASL implied-consent record for each address showing where the recipient published it and why the message is relevant to their role).
- Prospect lists bought from scrapers of LinkedIn carry both contractual risk and, for a company selling "clean provenance", reputational inconsistency.
- A data broker's outreach to data owners is "commercial" under these laws even though the broker is offering to pay the recipient; I found no authority treating acquisition-side outreach differently. **[COUNSEL]**

### Gaps
- CAN-SPAM specifics (physical postal address, non-deceptive subject lines, penalty per email, currently about $53,088 per violation as I recall) were not confirmed against the FTC's CAN-SPAM compliance guide this session; the report writer should cite ftc.gov directly.
- TCPA detail not sourced: National Do Not Call Registry generally covers residential/personal numbers rather than business lines, but mobile numbers used for business are a grey area; state "mini-TCPA" laws (Florida, Oklahoma, Washington, etc.) and the status of the FCC revocation rule need primary-source verification. **[COUNSEL]** before any call/text campaign.
- EU member-state ePrivacy rules for B2B email vary (e.g. Germany requires prior consent even B2B, as I recall); not researched.
- LinkedIn's own policy pages and connection/invite limits were not fetched; only secondary summaries.
- Exact Google/Yahoo/Microsoft current thresholds should be confirmed on their sender-guideline pages.
