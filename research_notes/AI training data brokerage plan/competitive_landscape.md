# Competitive Landscape: AI Training-Data Brokers, Marketplaces and Licensing Intermediaries (as of December 2026)

Research note on method and reliability: findings come from web searches and page fetches run on 2026-12-05. Most figures are company-reported or aggregator estimates, not audited. Several facts were obtained from search-result summaries rather than a full read of the underlying page; those are marked "(search summary)". Items older than about 12 months are marked STALE. The Forbes article (April 2026) could not be fetched directly (HTTP 403), so claims attributed to it are second-hand.

## Who are the main players and what does each do?

### Takeaway
The field has split into five distinct layers: (1) curated B2B data brokers that license private corpora to labs (Protege, Defined.ai, Wirestock, Troveo), (2) publisher/web-content toll and attribution layers (TollBit, Cloudflare + Human Native, ProRata, Dappier, Valyu), (3) rights-collective and catalog licensors (CCC, Created by Humans, Shutterstock/Getty, Vermillio, Avail), (4) data-labor firms that now also buy data as principal (Scale, Mercor, Surge, Turing, micro1), and (5) a 2026 wave of "workplace exhaust" brokers buying Slack/email/CRM archives from dead and live companies (SimpleClosure, Sunset, Polyshares, Mode, Grepped, Kled). Consolidation is underway: Cloudflare bought Human Native (Jan 2026) and Protege acquired Calliope Networks.

### Cited Findings

**Layer 1: curated data brokers / marketplaces**
- Protege (New York, founded 2024): two-sided platform where AI builders buy licensed datasets and data holders are paid under structured agreements; also sells curation, de-identification, and benchmark/evaluation datasets. Core verticals are healthcare, media, and motion capture, with audio, video, gaming, manufacturing, life sciences, real estate, finance and education also cited. Claims 3B+ clinical notes, 100M+ medical images, 500K+ hours of video, 500K+ hours of audio in 50+ languages, "hundreds" of data-provider partners, and customers including a majority of the "Magnificent Seven". — [AlleyWatch, Jan 2026](https://alleywatch.com/2026/01/protege-ai-training-data-licensing-real-world-data-bobby-samuels/)
- Protege acquired Calliope Networks (film/TV catalog licensing for AI training). — [AlleyWatch, Jan 2026](https://alleywatch.com/2026/01/protege-ai-training-data-licensing-real-world-data-bobby-samuels/)
- Protege launched "DataLab", a research initiative on AI data standards, in March 2026 (search summary). — [SiliconANGLE](https://siliconangle.com/2026/01/08/protege-raises-30m-grow-governed-marketplace-ai-training-data/)
- Calliope Networks described itself as monetizing film and television rights through licensing for AI training, with a claimed catalog of 17,000 hours; no funding rounds recorded on Dealroom (search summary). — [Dealroom](https://app.dealroom.co/companies/calliope_networks)
- Wirestock: started as a tool helping photographers distribute to stock sites such as Shutterstock; pivoted to AI data supply in 2023 after deals kept arriving as custom requests rather than off-the-shelf library sales. Supplies images, video, design assets, gaming and 3D content to "six of the largest foundation model makers" (unnamed); exploring audio and music; 60 employees. — [TechCrunch, May 14 2026](https://techcrunch.com/2026/05/14/wirestock-raises-23m-to-supply-multi-modal-data-to-ai-labs/)
- Troveo: licensing marketplace paying creators for existing (often unpublished) video footage for AI training; has expanded from video into audio, text and other data types across five categories (search summary). — [IT Brief Australia](https://itbrief.com.au/story/troveo-expands-ai-data-platform-into-five-categories); [Semafor, Oct 30 2025](https://www.semafor.com/article/10/30/2025/the-ai-boom-is-turning-old-content-into-cash-cows-for-creators)
- Defined.ai (formerly DefinedCrowd; Seattle/Lisbon): long-standing AI data marketplace, historically speech/NLP, selling both its own and third-party datasets. Reported a 1,200% increase in third-party partner datasets on its marketplace in 2025 (search summary). — [Defined.ai press release, Jan 2026](https://defined.ai/press-room/defined-ai-reports-sixty-five-percent-revenue-growth)
- Datarade (Berlin): general-purpose data marketplace/directory spanning financial, B2B, geospatial, consumer, healthcare and AI training data; buyers browse free, providers pay; deals typically close off-platform through provider-driven negotiation (search summary). — [Datarade providers page](https://providers.datarade.ai/apply); [rfp.wiki review](https://www.rfp.wiki/vendors/datarade)
- ScalePost: one aggregator lists it as founded 2023 with operating status "Inactive"; another describes it as having repositioned to help publishers and brands measure presence in AI search rather than run a data marketplace (search summary; sources conflict on HQ and status). — [StartupHub.ai](https://www.startuphub.ai/startups/scalepost.md); [Caplight](https://www.caplight.com/company/scalepost)

**Layer 2: publisher / web-content tolls, RAG licensing and attribution**
- TollBit: bot paywall and marketplace letting publishers charge AI bots for access; network of nearly 7,000 publisher sites; integrated into the Washington Post's Arc XP CMS in March 2026 (search summary). — [Digiday](https://digiday.com/media/the-washington-posts-arc-xp-adds-tollbit-to-help-publishers-make-money-from-ai-bot-traffic/); [Arc XP, Mar 23 2026](https://arcxp.com/2026/03/23/arc-xp-partners-with-tollbit-to-help-publishers-monitor-control-and-monetize-ai-bot-traffic)
- Akamai partnered with TollBit and Skyfire to monetize bot traffic at the edge (search summary). — [Akamai press release](https://akamai.com/newsroom/press-release/no-free-crawls-akamai-tollbit-and-skyfire-turn-traffic-into-revenue)
- Human Native (UK, founded 2024, backed by LocalGlobe and Mercuri): marketplace where creators prepare, price and license text/audio/video as AI-ready datasets. Acquired by Cloudflare, announced January 15 2026; Cloudflare tied the deal to its Pay Per Crawl product and AI Index. Price not disclosed (search summary). — [Cloudflare press release](https://www.cloudflare.com/press/press-releases/2026/cloudflare-strengthens-content-offering-to-ai-companies-with-acquisition-of-human-native/); [Cloudflare blog](https://blog.cloudflare.com/human-native-joins-cloudflare/)
- ProRata / Gist: attribution-based AI answer engine and embeddable "Gist Answers" widget for publisher sites, built on content from 500+ licensed publications (search summary). — [Business Wire, Jun 2025](https://www.businesswire.com/news/home/20250606852177/en/ProRata-AI-Signs-Partnerships-With-More-Than-500-Publications-Giving-Gist.ai-One-of-the-Largest-Licensed-Content-Libraries-in-Generative-AI-Search); [Axios, Sep 5 2025](https://axios.com/2025/09/05/prorata-ai-search-tool-publishers)
- Dappier: self-serve marketplace where publishers expose content to AI endpoints via RAG APIs or MCP on usage-based terms, monetized per query through micropayments or ads; Benzinga adopted it for AI data licensing in June 2025 (search summary). — [TechCrunch, Jun 2024 (STALE)](https://techcrunch.com/2024/06/26/dappier-is-building-a-marketplace-for-publishers-to-sell-their-content-to-llm-builders); [AdExchanger](https://www.adexchanger.com/publishers/ai-search-adoption-is-boosting-benzingas-data-licensing-biz/)
- Valyu: enriches publisher content (including tables, figures, images) and distributes it to AI agents at retrieval time; runs a "Wiley x Valyu" startup program; publishers earn a revenue share per retrieval, paid monthly above a threshold (search summary; company page). — [Valyu](https://www.valyu.ai/ai-distribution)

**Layer 3: collectives, catalog licensors, rights/identity platforms**
- Copyright Clearance Center: as of March 3 2026 offers four AI licensing products, including the Annual Copyright License with internal-only AI reuse rights and the AI Systems Training License (voluntary, non-exclusive collective license for training systems used outside the licensee's organization), plus pay-per-use transactional rights starting with summarization. The higher-ed annual license adds internal AI reuse rights from July 1 2026 (search summary). — [CCC AISTL overview](https://www.copyright.com/wp-content/uploads/2026/03/AISTL-Overview-Sheet.pdf); [ppc.land](https://ppc.land/ccc-launches-four-ai-licensing-options-including-pay-per-use-for-universities/)
- Created by Humans: AI-rights licensing platform for book authors; launched January 2025 offering training rights and reference rights, with "transformation rights" planned; has a non-exclusive partnership with the Authors Guild, which receives no financial benefit (search summary). STALE: no 2026 coverage found. — [Authors Guild FAQ](https://authorsguild.org/advocacy/artificial-intelligence/created-by-humans-ai-licensing-faq/); [NPR, Jan 17 2025](https://www.npr.org/2025/01/17/nx-s1-5259845/new-ai-licensing-platform-for-book-authors)
- Shutterstock: reports a "Data, Distribution, and Services" line that includes AI data licensing; the pending Getty Images merger cleared US DOJ/HSR review without conditions, while the UK CMA provisionally found a possible substantial lessening of competition in UK editorial, with a final report due by June 14 2026 (search summary; outcome after that date not checked). — [Shutterstock Q1 2026 results](https://investor.shutterstock.com/node/14656)
- Vermillio: AI licensing and protection platform (TraceID) for IP and likeness, music-industry oriented, backed by Sony Music (search summary). STALE (March 2025). — [Axios, Mar 3 2025](https://www.axios.com/2025/03/03/vermillio-ai-rights-licensing-sony-music)
- Avail: media-focused AI company whose "Corpus" platform lets creators and rights holders license content for LLM training and real-time retrieval, and which brokers deals between IP holders and model developers (search summary). STALE (July 2024 launch). — [Business Wire, Jul 2024](https://www.businesswire.com/news/home/20240717019362/en); [Hollywood Reporter](https://www.hollywoodreporter.com/business/business-news/media-ai-startup-avail-corpus-monetization-product-1235945378/)

**Layer 4: data-labor firms overlapping into data acquisition**
- Mercor, Surge AI, Scale AI and Turing are primarily human-expert data-labor businesses, but are now buying data assets directly: Google outbid Mercor for Spirit Airlines' data in bankruptcy, and Surge AI buys data to build "reinforcement-learning gyms". — [MIT Technology Review, Oct 13 2026](https://www.technologyreview.com/2026/10/13/1145755/ai-labs-buying-data-from-dead-startups-to-train-models/amp/)
- micro1 pays midsize companies for their internal data and announced a $1B twelve-month spend commitment, financed in part by Citi and Hercules Capital. — [Dealroom news](https://dealroom.co/news/170312-ai-data-brokers-are-buying-slack-email-and-crm-from-live-us-companies/)

**Layer 5: 2026 entrants — workplace/operational-data brokers**
- SimpleClosure (startup wind-down service) added data sales in April 2026 via its "Asset Hub"; has handled 150+ deals; 47% of its deals now include code or data sales. — [MIT Technology Review, Oct 13 2026](https://www.technologyreview.com/2026/10/13/1145755/ai-labs-buying-data-from-dead-startups-to-train-models/amp/)
- Sunset (rival wind-down firm, CEO Brendan Mahony) has a "rapidly growing" data resale business. — [MIT Technology Review, Oct 13 2026](https://www.technologyreview.com/2026/10/13/1145755/ai-labs-buying-data-from-dead-startups-to-train-models/amp/)
- Polyshares buys operational records as principal (Slack, email, Drive, CRM, tickets, call recordings, ERP) and resells to AI labs; Mode.Inc runs a company-data program; brokers have moved from dead startups to live operating companies. — [Dealroom news](https://dealroom.co/news/170312-ai-data-brokers-are-buying-slack-email-and-crm-from-live-us-companies/)
- Grepped operates an AI data licensing marketplace connecting businesses with AI labs; it de-identifies and packages data and pays sellers within seven days of a sale (search summary). — [Dealroom news](https://dealroom.co/news/162802-grepped-dangles-9m-vp-role-as-ai-data-licensing-boom-heats-up/)
- Kled raised a $5.5M seed in March 2026 for a "human data marketplace" (search summary). — [The SaaS News](https://www.thesaasnews.com/news/kled-raises-5-5m-seed/)
- Forbes reportedly counted around 50 nascent startups in the workplace-data space (search summary; article not directly readable). — [Forbes, Apr 16 2026](https://www.forbes.com/sites/annatong/2026/04/16/ais-new-training-data-your-old-work-slacks-and-emails/)
- Gaming-data specialists Origin Lab, ZENOS, Worldmodeldata and Artifact license rights-cleared gameplay state and action trajectories for world models and robotics. — [Dealroom news](https://dealroom.co/news/170312-ai-data-brokers-are-buying-slack-email-and-crm-from-live-us-companies/)
- TechCrunch names micro1, Human Archive and Human Native AI as firms working with top model makers alongside Surge, Scale and Mercor. — [TechCrunch, May 14 2026](https://techcrunch.com/2026/05/14/wirestock-raises-23m-to-supply-multi-modal-data-to-ai-labs/)

### Inferences
- The winners so far are not open self-serve marketplaces. Protege, Wirestock and the workplace-data brokers all behave like managed brokers or principals that curate, clean and package to a buyer's spec. Wirestock's own history (custom requests beat library sales) is direct evidence.
- Pure-play standalone marketplaces are being absorbed into larger platforms with distribution (Human Native into Cloudflare, Calliope into Protege). A small entrant should expect acquisition or partnership, not marketplace dominance, as the realistic end state.
- The newest and fastest-moving category in 2026 is enterprise operational data (Slack, email, CRM, tickets), which did not exist as a named category in 2024-2025.

### Gaps
- Created by Humans, Vermillio, Avail, Dappier and Valyu: no 2026 coverage surfaced; current status and traction unknown.
- ScalePost's actual status (inactive vs. pivoted) is unconfirmed; aggregator sources conflict.
- Human Native acquisition price and how the marketplace operates inside Cloudflare were not found.
- Narrativ (as distinct from Vermillio) was not researched; no source found.
- Outcome of the Getty/Shutterstock merger after the June 2026 CMA deadline was not checked.
- Nyne and Human Archive were named in sources but not profiled.

## Funding, revenue/payouts, take rates, supplier terms and verticals

### Takeaway
Published take rates cluster around 20-50%: Datarade charges providers 15-30% commission (plus optional subscription), Created by Humans reportedly keeps about 20%, and ProRata keeps 50% of answer-ad revenue. The best-funded brokers (Protege, Wirestock, Troveo) do not disclose their split at all, and the workplace-data brokers increasingly buy as principal and keep the spread, so their margin is invisible to sellers.

### Cited Findings

**Summary table (company-reported or aggregator figures unless noted)**

| Company | Funding | Revenue / payouts | Take rate / pricing | Supplier terms | Verticals |
|---|---|---|---|---|---|
| Protege | ~$65M total: $30M Series A1 led by a16z (Jan 2026) extending $25M Series A (Aug 2025) | "Tens of millions" generated for data partners; own revenue undisclosed | Not disclosed; revenue-share payouts per use | Not disclosed | Healthcare, media/film/TV, motion capture, audio, others |
| Wirestock | $23M Series A (May 2026, Nava Ventures); ~$26M total | $40M annual run rate; $15M paid to contributors | Not disclosed | Opt-out available; unpaid quality-check task to join | Images, video, design, gaming, 3D; audio/music planned |
| Troveo | $4.5M seed (Nov 2024) | Paid creators $5M+ (early 2025), $20M+ (later), $50M+ claimed on site | Rev share on gross earnings; % undisclosed. Buyers pay about $1-4/min | Conflicting: exclusive AI-training rights vs. non-exclusive | Video, expanding to audio/text |
| Defined.ai | $75M-$100M total (aggregators disagree); no 2026 round found | 65% YoY revenue growth, 143% NRR; estimates of $15-25M revenue | Not found | Not found | Speech, NLP, multimodal; third-party datasets |
| Datarade | Not researched | Not found | 30% commission-only; $6K/yr + 20%; $12K/yr + 15%; custom | Non-exclusive listings | All data categories |
| TollBit | $31M total ($7M seed, $24M Series A Oct 2024) | ~20% of ~7,000 sites earn, from hundreds to tens of thousands of dollars per month | Not found | Publisher sets rates | News/web publishers |
| ProRata | $70M+ total; $40M Series B Sep 2025 | CEO says Gist Answers is profitable | Keeps 50%; 50% shared pro rata among cited publishers | Free widget | News/web publishers |
| Dappier | $2M seed (Jun 2024) | Not found | Per-query micropayments or ads | Self-serve | Publishers |
| Valyu | ~$500K pre-seed (unverified) | Not found | Rev share per retrieval | Monthly payout above threshold | Academic/STM, publishers |
| Created by Humans | ~$11M total | No deals as of Jan 2025 | Author keeps 80% (unconfirmed) | Author opt-in per right type | Books |
| Vermillio | $16M Series A (Mar 2025) + $7.5M seed | Not found | Not found | Not found | Music, likeness, IP |
| Human Native | Seed reported at £2.8M; acquired by Cloudflare Jan 2026 | Not found | Not found | Not found | Text, audio, video |
| Shutterstock | Public | Data, Distribution & Services: $203.3M in 2025; $21.0M in Q1 2026 (down 47% YoY) | Contributor fund model; split not researched | Contributor terms | Images, video, metadata |
| SimpleClosure | $21M raised | 150+ deals; expects to return $10M+ to startups by end 2026 | Not stated | One-off asset sale | Code, workspace data |
| Polyshares | Not found | Self-reported ~$1M revenue in first month; ~$300K average deal | Buys as principal (spread) | Licences $100K-$2M+ | Enterprise operational data |

**Sources for the table and additional detail**
- Protege funding: $30M Series A1 led by a16z extends a $25M Series A from August 2025; total about $65M since founding in 2024; existing investors Footwork, CRV, Bloomberg Beta, Flex Capital, Shaper Capital. — [AlleyWatch](https://alleywatch.com/2026/01/protege-ai-training-data-licensing-real-world-data-bobby-samuels/); [Business Wire, Jan 8 2026](https://businesswire.com/news/home/20260108257753/en/Protege-Raises-%2430-Million-Led-by-a16z-to-Unlock-Access-to-Data-for-AI-Development)
- Protege funding totals conflict across aggregators: PitchBook lists $40M, ZoomInfo/Simplify $65M, Dealroom $50-100M with a $100-500M valuation range (search summary; unverified). — [PitchBook](https://pitchbook.com/profiles/company/608668-48); contradicted by [ZoomInfo](https://www.zoominfo.com/financial/protege/5000048212)
- Protege has "generated tens of millions in revenue for its data partners" and pays revenue-share payouts to partners with each use (search summary). — [SiliconANGLE, Jan 8 2026](https://siliconangle.com/2026/01/08/protege-raises-30m-grow-governed-marketplace-ai-training-data/)
- Wirestock: $23M Series A led by Nava Ventures with SBVP, Formula VC and I2BF Ventures; about $26M total; $40M annual run-rate revenue; $15M paid out to contributors; 700,000+ sign-ups; creator revenue share not disclosed. — [TechCrunch, May 14 2026](https://techcrunch.com/2026/05/14/wirestock-raises-23m-to-supply-multi-modal-data-to-ai-labs/)
- Wirestock's own site lists "over $6M paid to creators", inconsistent with the $15M TechCrunch figure (search summary; likely an outdated page). — [Wirestock about page](https://wirestock.io/about-us)
- Wirestock says about 300,000 people have been paid through AI dataset licensing deals, with 20x YoY growth in creator payouts (search summary). — [Pulse 2.0](https://pulse2.com/wirestock-23-million-series-a/)
- Wirestock creator pay ranges from microtransactions for bulk data up to $15-20 per artwork for specific needs. STALE (2024). — [VentureBeat](https://venturebeat.com/ai/wirestock-lets-photographers-and-artists-get-paid-when-ai-companies-train-on-their-work)
- Troveo launched with $4.5M seed. STALE (Nov 2024). — [AI Insider](https://theaiinsider.tech/2024/11/03/troveo-raises-4-5m-to-scale-platform-helping-filmmakers-and-creators-monetize-in-the-era-of-ai/)
- Troveo payouts: CEO said over $5M paid to creators (Jan 2025); AI companies pay $1-4 per minute of footage. STALE. — [Bloomberg, Jan 10 2025](https://www.bloomberg.com/news/articles/2025-01-10/youtubers-are-selling-their-unused-video-footage-to-ai-companies)
- Troveo later reported $20M+ paid to content owners (search summary). — [IT Brief Australia](https://itbrief.com.au/story/troveo-expands-ai-data-platform-into-five-categories)
- Troveo's content-owner page claims $50M+ paid, 7K content owners and 7M+ hours licensed (search summary; self-reported, unaudited). — [Semafor, Oct 30 2025](https://www.semafor.com/article/10/30/2025/the-ai-boom-is-turning-old-content-into-cash-cows-for-creators)
- Troveo supplier terms conflict: one report says creators grant exclusive rights for AI training; trade coverage says owners keep full ownership and may license content an unlimited number of times; creators are paid on a rev-share basis on gross earnings with no upfront cost (search summary). — [MoneyPantry review](https://moneypantry.com/troveo-review/); contradicted by [AIM Media House](https://aimmediahouse.com/ai-startups/inside-troveos-4-5m-power-move-to-help-creators-cash-in-on-ais-data-hunger)
- Defined.ai reported 65% YoY revenue growth and 143% net revenue retention for 2025 with no dollar figure (search summary). — [Defined.ai press release](https://defined.ai/press-room/defined-ai-reports-sixty-five-percent-revenue-growth)
- Defined.ai funding: $81.9M over 10 rounds per CB Insights, $99.6M per Caplight, $75.2M per ZoomInfo; revenue estimated at $15M (Dealroom) or $15-25M (Similarweb) (search summary; estimates). — [CB Insights](https://www.cbinsights.com/company/definedcrowd); contradicted by [Caplight](https://www.caplight.com/company/definedai)
- Datarade provider pricing: commission-only tier at 30%; Bronze $6,000/yr with 20% commission; Silver $12,000/yr with 15% commission; custom Gold tier; free for buyers (search summary; verify on live page). — [Datarade providers page](https://providers.datarade.ai/apply)
- TollBit: $24M Series A (October 2024) after $7M seed, total $31M; no 2026 round found. STALE. — [Axios, Oct 22 2024](https://www.axios.com/2024/10/22/ai-startup-tollbit-media-publishers)
- TollBit: nearly 20% of its network of nearly 7,000 publisher sites has made money from the bot paywall, from hundreds of dollars to tens of thousands a month, per CEO Toshit Panigrahi (search summary). — [Digiday](https://digiday.com/media/the-washington-posts-arc-xp-adds-tollbit-to-help-publishers-make-money-from-ai-bot-traffic/)
- ProRata: $40M Series B led by Touring Capital (Sept 2025); more than $70M raised in total; CEO Bill Gross said Gist Answers is profitable (search summary). STALE-ish (15 months). — [Axios, Sep 5 2025](https://axios.com/2025/09/05/prorata-ai-search-tool-publishers)
- ProRata keeps 50% of advertising revenue alongside AI answers; the other 50% is shared proportionally among publishers whose content is used (search summary). — [Press Gazette](https://pressgazette.co.uk/publishers/digital-journalism/prorata-publishers-ai-start-up-news-widget-answers/)
- Dappier raised a $2M seed led by Silverton Partners. STALE (June 2024). — [SiliconANGLE](https://siliconangle.com/2024/06/26/dappier-raises-2m-seed-funding-ai-data-marketplace/)
- Valyu: $500K total funding, pre-seed March 2024, a16z crypto named as investor (search summary; single unverified aggregator). — [VCBacked](https://www.vcbacked.co/company/valyu)
- Created by Humans: total funding $11M including a $5.5M seed led by Giant Ventures; pricing model still being worked out as of January 2025 (search summary). STALE. — [Fortune, Jan 28 2025](https://fortune.com/2025/01/28/openai-chatgpt-a-i-microsoft-publishing-spotify-napster-authors/)
- Created by Humans pays 80% of proceeds to the author (search summary; unconfirmed, launch-era). STALE. — [Jane Friedman](https://janefriedman.com/created-by-humans-officially-launches/)
- Created by Humans had made no deals as of January 2025. STALE. — [NPR](https://www.npr.org/2025/01/17/nx-s1-5259845/new-ai-licensing-platform-for-book-authors)
- Vermillio: $16M Series A led by Sony Music and DNS Capital, after $7.5M seed. STALE. — [Music Business Worldwide](https://www.musicbusinessworldwide.com/sony-music-dns-capital-lead-16m-series-a-funding-round-for-ai-licensing-platform-vermillio/)
- Shutterstock Data, Distribution and Services revenue was $203.3M in 2025 (up 16%, 21% of total revenue), then fell 47% YoY to $21.0M in Q1 2026 (11% of revenue); management attributes swings to delivery timing of metadata licenses (search summary of filing). — [Shutterstock Q1 2026 results](https://investor.shutterstock.com/node/14656)
- Mercor: about $2B gross revenue run rate in June 2026 (gross figure includes contractor pay); $10B valuation at October 2025 Series C; reported talks at about $20B (search summary). — [Dealroom, Jul 6 2026](https://dealroom.co/news/137121-mercor-doubles-to-2b-gross-revenue-run-rate-as-ai-labs-buy-expert-data/); [TechCrunch, Oct 27 2025](https://techcrunch.com/2025/10/27/mercor-quintuples-valuation-to-10b-with-350m-series-c/)
- Sacra estimates Mercor at roughly $3B annualized gross revenue by end of October 2026, up from $760M at end of 2025 (search summary; estimate). — [Sacra](https://sacra.com/c/mercor/)
- Surge AI passed $1B in revenue without venture capital; Dealroom puts 2025 revenue at $1.4B (search summary; estimate). — [Dealroom](https://dealroom.co/charts/surge-ai-deep-dive.html?theme=light)
- Turing: about $350M 2025 revenue, $247M raised (search summary; aggregator). — [Dealroom news](https://dealroom.co/news/170312-ai-data-brokers-are-buying-slack-email-and-crm-from-live-us-companies/)
- Workplace-data deal sizes: Polyshares licences typically $100K to $2M+; Mode indicative payouts $100K to $5M; micro1 $100K to $2M per midsize company; Polyshares self-reports about $1M revenue in its first month and an average deal near $300K (unaudited). — [Dealroom news](https://dealroom.co/news/170312-ai-data-brokers-are-buying-slack-email-and-crm-from-live-us-companies/)
- Small dead-startup deals are far smaller: one crypto startup got roughly $25,000 for its code base and about $15,000 pending for workspace data. — [MIT Technology Review, Oct 13 2026](https://www.technologyreview.com/2026/10/13/1145755/ai-labs-buying-data-from-dead-startups-to-train-models/amp/)
- Spirit Airlines' bankruptcy data (about 100M emails, 500M Teams messages, 176,000 employee records) sold to Google for $10M. — [MIT Technology Review, Oct 13 2026](https://www.technologyreview.com/2026/10/13/1145755/ai-labs-buying-data-from-dead-startups-to-train-models/amp/)
- Dealroom reports the Spirit auction bids as Google about $10M, Mercor about $7.5M and micro1 about $12.5M, which is hard to reconcile with Google winning. — [Dealroom news](https://dealroom.co/news/170312-ai-data-brokers-are-buying-slack-email-and-crm-from-live-us-companies/)
- Gartner estimates AI data spend rising from under $1B in 2025 to about $6.5B by 2027. — [Dealroom news](https://dealroom.co/news/170312-ai-data-brokers-are-buying-slack-email-and-crm-from-live-us-companies/)

### Inferences
- A defensible benchmark for a new broker's commission is 15-30% of deal value (Datarade's published range, Created by Humans' implied 20%). Anything above roughly 30% needs to be justified by value-added work (de-identification, curation, legal clearance), which is how Protege describes earning its revenue.
- Opaque splits are the norm among the larger players. Transparent, published terms are a cheap point of differentiation for a small entrant recruiting suppliers.
- Wirestock's reported numbers ($40M run rate against $15M cumulative payouts) suggest the intermediary keeps a large share, but run-rate and cumulative figures cover different periods, so no take rate can be calculated from them.
- Shutterstock's 47% quarterly drop shows data-licensing revenue is lumpy and deal-driven even at scale; a small broker should plan for irregular cash flow.

### Gaps
- No take rate found for Protege, Wirestock, Troveo, Defined.ai, TollBit, Human Native, Dappier or any workplace-data broker.
- No supplier contract (exclusivity, minimum guarantees, term length) was read first-hand for any company. Troveo's exclusivity is disputed between sources; its actual creator agreement should be read directly.
- Datarade's own funding and revenue were not researched.
- Scale AI's current revenue and standing after Meta's 2025 stake purchase were returned only as aggregator estimates and are not cited here.
- CCC publishes no uptake figures (licensee counts, AI royalties paid).

## How do these firms source supply?

### Takeaway
Supply acquisition follows four patterns: converting an existing contributor base (Wirestock, Shutterstock), riding a channel partner that already touches the supplier (SimpleClosure via wind-downs, TollBit via Arc XP/Akamai, Created by Humans via the Authors Guild, Cloudflare via its CDN), direct outbound to companies holding archives (Polyshares, Mode, micro1), and creator self-upload (Troveo). Detailed outreach playbooks are almost never described publicly.

### Cited Findings
- Wirestock recruits through email marketing and referral programs; applicants complete an unpaid quality-check task; review uses AI plus human evaluation; creators then complete data-collection tasks "similar to freelancers on Fiverr". Its base came from an existing stock-distribution community (100,000+ photographers in 2022). — [TechCrunch, May 14 2026](https://techcrunch.com/2026/05/14/wirestock-raises-23m-to-supply-multi-modal-data-to-ai-labs/)
- Wirestock built separate sales and enterprise teams to pitch hyperscalers on the demand side. — [TechCrunch, May 14 2026](https://techcrunch.com/2026/05/14/wirestock-raises-23m-to-supply-multi-modal-data-to-ai-labs/)
- Protege works through partnerships with private data holders ("hundreds of data providers") and has also bought supply via acquisition (Calliope Networks). — [AlleyWatch](https://alleywatch.com/2026/01/protege-ai-training-data-licensing-real-world-data-bobby-samuels/)
- Protege's CEO says buyers have "shifted from 'more data' to 'the right data'", and the company prioritizes fit-for-purpose datasets over volume. — [AlleyWatch](https://alleywatch.com/2026/01/protege-ai-training-data-licensing-real-world-data-bobby-samuels/)
- SimpleClosure sources supply as a by-product of its core wind-down service: founders shutting down list code and workspace data through Asset Hub. — [MIT Technology Review, Oct 13 2026](https://www.technologyreview.com/2026/10/13/1145755/ai-labs-buying-data-from-dead-startups-to-train-models/amp/)
- Sunset values a company's data by headcount, years in operation, data volume and how the team used its tools. — [MIT Technology Review, Oct 13 2026](https://www.technologyreview.com/2026/10/13/1145755/ai-labs-buying-data-from-dead-startups-to-train-models/amp/)
- Workplace-data brokers reportedly pay live companies six-figure sums, often with 48-hour "exploding" offers; public programs target US English-language operators with multi-year history on the same software stack. — [Dealroom news](https://dealroom.co/news/170312-ai-data-brokers-are-buying-slack-email-and-crm-from-live-us-companies/)
- Buyers want full-context, multi-system workflow data (a client email, the internal Slack debate, the chosen fix, the reply) rather than isolated logs. — [Dealroom news](https://dealroom.co/news/170312-ai-data-brokers-are-buying-slack-email-and-crm-from-live-us-companies/)
- Created by Humans uses the Authors Guild as an enrollment channel under a non-exclusive partnership (search summary). STALE. — [Authors Guild FAQ](https://authorsguild.org/advocacy/artificial-intelligence/created-by-humans-ai-licensing-faq/)
- TollBit acquires publisher supply through platform integrations: Arc XP (Washington Post CMS) and Akamai's edge network (search summary). — [Arc XP](https://arcxp.com/2026/03/23/arc-xp-partners-with-tollbit-to-help-publishers-monitor-control-and-monetize-ai-bot-traffic); [Akamai](https://akamai.com/newsroom/press-release/no-free-crawls-akamai-tollbit-and-skyfire-turn-traffic-into-revenue)
- ProRata's widget is free for publishers to embed, which lowers the barrier to joining (search summary). — [Axios, Sep 5 2025](https://axios.com/2025/09/05/prorata-ai-search-tool-publishers)
- Troveo relies on creator uploads of existing, often unpublished footage, positioned as passive income from material already on creators' hard drives. STALE. — [Bloomberg, Jan 10 2025](https://www.bloomberg.com/news/articles/2025-01-10/youtubers-are-selling-their-unused-video-footage-to-ai-companies)
- Spirit Airlines' data reached buyers through a bankruptcy court process, showing distressed-asset sales as a supply channel. — [MIT Technology Review, Oct 13 2026](https://www.technologyreview.com/2026/10/13/1145755/ai-labs-buying-data-from-dead-startups-to-train-models/amp/)

### Inferences
- The cheapest supply acquisition comes from a wedge product or partner that already has the supplier's trust at the moment the data becomes sellable (a shutdown, a CMS install, a guild membership). A new entrant without such a wedge is left with cold outbound, which is what Polyshares-style brokers do with large cash offers.
- Demand is spec-driven. The practical sequence is to secure a buyer's specification first, then go find matching supply, rather than aggregating supply speculatively.
- Fast payment (Grepped's seven days) and exploding offers indicate that speed and cash certainty, not price transparency, are the current competitive levers on the supply side.

### Gaps
- No detailed outbound playbook (channels, scripts, conversion rates, cost per supplier) was found for any firm.
- How Protege, Defined.ai and Troveo actually identify and approach data holders is not described publicly in the sources read.
- No founder podcast or long-form interview was read; these may contain go-to-market detail.

## What has failed or struggled, and why?

### Takeaway
Self-serve marketplaces and per-crawl tolls have struggled for liquidity and enforcement: Cloudflare pivoted from pay-per-crawl toward pay-per-citation in mid-2026, only about a fifth of TollBit's publishers earn anything, and Created by Humans had closed no deals at launch. The models gaining traction are managed, custom, high-touch ones, and even those face lumpy revenue and growing legal exposure.

### Cited Findings
- Cloudflare announced around July 1 2026 a pivot from charging per crawl to a pay-per-citation/pay-per-use model, with Ceramic.ai and You.com as launch partners (search summary; commentary sources). — [ppc.land](https://ppc.land/cloudflare-stops-charging-ai-per-crawl-and-starts-paying-per-answer/)
- Pay Per Crawl remained a closed beta as of a September 2026 review and only bills crawlers that have onboarded and identified themselves; Cloudflare has published no pricing benchmarks, adoption figures or per-domain revenue (search summary; vendor blogs, lower reliability). — [presenc.ai](https://presenc.ai/research/cloudflare-pay-per-crawl-state-2026); [somethinginc.com](https://somethinginc.com/blog/cloudflare-pay-per-crawl-does-it-pay/)
- Cloudflare reports 1B+ daily HTTP 402 responses, but one analysis estimates actively monetizing publishers at only tens of thousands as of April 2026 (search summary; estimate). — [presenc.ai](https://presenc.ai/research/cloudflare-pay-per-crawl-state-2026)
- The main positive data point is a single self-reported pilot: Stack Overflow saw unauthorized bot traffic fall about 32% and data licensing revenue rise about 27% (search summary). — [somethinginc.com](https://somethinginc.com/blog/cloudflare-pay-per-crawl-does-it-pay/)
- About 80% of TollBit's ~7,000 publisher sites have earned nothing from the bot paywall (inverse of the CEO's "nearly 20%" figure) (search summary). — [Digiday](https://digiday.com/media/the-washington-posts-arc-xp-adds-tollbit-to-help-publishers-make-money-from-ai-bot-traffic/)
- Enforcement is weak: TollBit counted 1.9B+ scrapes in H1 2026 that bypassed or ignored robots.txt, and its April 2026 research found client-side paywalls were consistently bypassed (search summary; vendor data). — [TollBit press page](https://tollbit.com/press/); [TollBit blog, Apr 13 2026](https://tollbit.com/blog/scraper-index-and-audit/)
- Pay-per-value markets for publisher content are "not very far along at all" as of March 2026 (search summary). — [Nieman Lab](https://www.niemanlab.org/?p=250474)
- Created by Humans had made no licensing deals at its January 2025 launch and was still working out pricing. STALE; no later update found. — [NPR](https://www.npr.org/2025/01/17/nx-s1-5259845/new-ai-licensing-platform-for-book-authors); [Fortune](https://fortune.com/2025/01/28/openai-chatgpt-a-i-microsoft-publishing-spotify-napster-authors/)
- ScalePost is listed as "Inactive" by one aggregator and as repositioned toward AI-search visibility measurement by another, with about $1.08M raised (search summary; unverified). — [StartupHub.ai](https://www.startuphub.ai/startups/scalepost.md); [Caplight](https://www.caplight.com/company/scalepost)
- Human Native sold to Cloudflare less than two years after founding, price undisclosed. — [Cloudflare press release](https://www.cloudflare.com/press/press-releases/2026/cloudflare-strengthens-content-offering-to-ai-companies-with-acquisition-of-human-native/)
- Wirestock found deals "began as custom requests rather than off-the-shelf library sales", which prompted its pivot from stock distribution to managed data supply. — [TechCrunch, May 14 2026](https://techcrunch.com/2026/05/14/wirestock-raises-23m-to-supply-multi-modal-data-to-ai-labs/)
- Shutterstock's data licensing line fell 47% YoY in Q1 2026 to $21.0M (search summary of filing). — [Shutterstock Q1 2026 results](https://investor.shutterstock.com/node/14656)
- Commoditization risk: bulk undifferentiated egocentric footage traded at a few dollars per hour in 2025 and is described as "effectively free" after Build AI openly released about a million hours of factory egocentric video under a commercial-use license (search summary; vendor marketing page, low reliability). — [truelabel](https://truelabel.ai/physical-ai-data-marketplace)
- Workplace-data deals carry legal and reputational risk: an attorney called such data "legally radioactive"; Spirit's flight attendants' union objected on privacy grounds; a law professor argues employers should get express consent, while noting no federal law bans such sales. — [MIT Technology Review, Oct 13 2026](https://www.technologyreview.com/2026/10/13/1145755/ai-labs-buying-data-from-dead-startups-to-train-models/amp/)
- Fixed diligence and legal costs often make workplace-data deals unviable below roughly 30 to 50 employees. — [Dealroom news](https://dealroom.co/news/170312-ai-data-brokers-are-buying-slack-email-and-crm-from-live-us-companies/)
- Sellers have little visibility into who buys their data or how it is used, and little assurance of a fair offer; no public tests compare real-world workplace data against synthetic alternatives. — [MIT Technology Review, Oct 13 2026](https://www.technologyreview.com/2026/10/13/1145755/ai-labs-buying-data-from-dead-startups-to-train-models/amp/)
- Mercor suffered a data breach in March 2026 after which Meta paused its contract (search summary; single aggregator source, unverified). — [Enterprise DNA](https://enterprisedna.co/resources/ai-map/company/mercor)
- Buyer concentration: The Information reported Mercor's growth relies on the biggest AI companies (headline only; article paywalled). — [The Information](https://www.theinformation.com/articles/a-competitor-of-scale-ai-doubles-its-revenue-thanks-to-reasoning)

### Inferences
- Liquidity failure has a consistent cause: a handful of well-funded buyers want bespoke datasets and can negotiate directly, so a listing-style marketplace adds little. Value accrues to whoever does curation, clearance and delivery.
- Toll models fail on enforcement and on small-publisher economics. Without the ability to block (which only CDN-level players have), a toll is a request, not a price.
- Rights-holder collectives aimed at individual creators (authors) have the weakest evidence of actual transactions.
- Commodity data categories can collapse to zero when a well-funded actor open-sources a large corpus; a small broker should avoid bulk, undifferentiated data.
- The interpretation that Cloudflare's pivot is an admission of failure is commentary, not a Cloudflare statement.

### Gaps
- No confirmed 2026 shutdown of a named data-licensing marketplace was found; ScalePost is the closest and is unverified.
- No independent, multi-publisher revenue data exists for pay-per-crawl or pay-per-citation.
- Why Human Native sold (traction vs. strategic fit) is not documented in the sources found.
- The Mercor breach claim needs a primary source.

## Where are the underserved niches?

### Takeaway
The clearest evidence-backed gaps are small sellers priced out by fixed deal costs (companies under roughly 30-50 employees and startup-sized archives worth $15-25K), non-US and non-English data owners, and specialized vertical data that buyers now prefer over bulk. These are inferred from where incumbents concentrate, since no independent demand study for niches was found.

### Cited Findings
- Workplace-data deals are often unviable below about 30 to 50 employees because of fixed diligence and legal costs. — [Dealroom news](https://dealroom.co/news/170312-ai-data-brokers-are-buying-slack-email-and-crm-from-live-us-companies/)
- Public workplace-data programs focus on US English-language operators with multi-year history on one software stack. — [Dealroom news](https://dealroom.co/news/170312-ai-data-brokers-are-buying-slack-email-and-crm-from-live-us-companies/)
- Hot categories shift quickly: video game companies recently overtook heavy construction as the most sought-after source, per Polyshares' co-founder. — [Dealroom news](https://dealroom.co/news/170312-ai-data-brokers-are-buying-slack-email-and-crm-from-live-us-companies/)
- Buyers have moved from volume to relevance ("the right data"), and Protege plans to expand beyond healthcare, audiovisual and motion capture. — [AlleyWatch](https://alleywatch.com/2026/01/protege-ai-training-data-licensing-real-world-data-bobby-samuels/)
- Specialized physical-AI data holds price while bulk collapses: one marketplace lists household, workshop and light-manufacturing egocentric clips at about $90 to $270 per hour (search summary; vendor listing, low reliability). — [Robotics Center marketplace](https://www.roboticscenter.ai/marketplace)
- A vendor positions itself on egocentric video from Taiwan, India and Southeast Asia and speech in 10+ low-resource languages (search summary; sales page with no volume or pricing evidence). — [ThenAI](https://trythenai.com/)
- Gameplay state/action trajectory data for world models and robotics is an emerging specialist category with at least four named firms. — [Dealroom news](https://dealroom.co/news/170312-ai-data-brokers-are-buying-slack-email-and-crm-from-live-us-companies/)
- Wirestock is only now "exploring" audio and music, and its Series A is earmarked to expand there. — [TechCrunch, May 14 2026](https://techcrunch.com/2026/05/14/wirestock-raises-23m-to-supply-multi-modal-data-to-ai-labs/)
- Proceeds of workplace-data sales flow to creditors and investors rather than the employees who generated the data, and employees are often not informed. — [MIT Technology Review, Oct 13 2026](https://www.technologyreview.com/2026/10/13/1145755/ai-labs-buying-data-from-dead-startups-to-train-models/amp/)
- The European Parliament adopted a resolution on copyright and generative AI on March 10 2026 highlighting voluntary licensing (search summary). — [Kluwer Copyright Blog](https://legalblogs.wolterskluwer.com/copyright-blog/collective-licensing-for-gen-ai-training-feasible-or-flawed-part-1/)
- Roughly 80% of small and mid-size publishers on TollBit earn nothing from bot tolls (inverse of CEO figure) (search summary). — [Digiday](https://digiday.com/media/the-washington-posts-arc-xp-adds-tollbit-to-help-publishers-make-money-from-ai-bot-traffic/)

### Inferences
- Small and mid-size private data owners (SMBs under ~50 staff, professional practices, trade businesses, niche associations, regional archives) are structurally underserved: too small for Polyshares/micro1-style six-figure diligence, and holding private data that toll/crawl products do not address. A small entrant could serve them by pooling many small owners in one vertical into a single licensable dataset so fixed legal cost is spread.
- Vertical specialization in an unglamorous domain is the most plausible entry: incumbents list healthcare, media, motion capture, creative imagery and generic enterprise chat. Trades, construction, logistics, agriculture, legal/accounting work product, local government, and field-service records are not named as covered by any profiled firm (absence of evidence, not proof of a gap).
- Geography and language: non-US, non-English operational and domain data appears uncovered by the public programs, and EU policy is moving toward voluntary licensing, which may favor compliant local intermediaries.
- Consent-first positioning is open: no profiled workplace-data broker is described as paying or obtaining consent from the individuals in the data. An entrant with documented consent and transparent splits could appeal to risk-averse buyers and sellers, at the cost of slower supply.
- Buy-side specification matters more than supply aggregation. A small entrant's realistic role is a specialist sourcing agent for one or two buyers' specs, or a supplier to Protege/Wirestock/Mercor-type aggregators, rather than a marketplace.
- Avoid: bulk commodity footage, generic web-publisher tolls (CDN incumbents own enforcement), and book-author collectives (no evidence of deal flow).

### Gaps
- No independent survey of AI-lab demand by data type, language or geography was found; niche conclusions rest on vendor statements and incumbents' stated focus.
- No pricing evidence for non-English or domain-specific text corpora.
- Whether labs will buy pooled small-owner datasets, and at what minimum size, is untested in the sources.
- State privacy law, GDPR and employee-consent constraints on a small broker were not researched here.
