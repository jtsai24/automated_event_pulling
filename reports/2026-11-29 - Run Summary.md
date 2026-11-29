# 2026-11-29 - Weekly Run Summary

**Completed with source gaps.**

- Event window: November30–December27,2026, Seattle time. Conference window: November30,2026–January29,2027.
- Checked 15 prioritized event sources and 7 conference sources; GeekWire appears in both lists.
- Added **28 records**: 25 in-window events and 3 future conferences.
- Modified **7 records**: registration closures, waitlist, AAIF title/registration, Plug and Play venue/panel, Flyte Homelab agenda, and Microsoft schedule/venue conflict.
- **42 unchanged existing records matched without creating duplicates.** Cross-source repeat sightings are consolidated, not separately counted.
- Report contains **70 events and 4 conferences**.
- Ingestion, report and HTML build: approximately 10.1 minutes. Publication/deployment verification follows.
- No registrations, calendar additions or attendance decisions.

## Event source audit

Checked November29,2026, in priority order. Individual pages were opened, followed by organizer/date searches for every priority90+ source and additional alternate/title searches for sources with gaps. Dates omitted by Luma text extraction were recovered from the rendered calendar or individual page.

|Priority|Source|Routes and outcome|
|---|---|---|
|100|Luma Seattle AI discovery|25 visible cards opened and reconciled; rendered discovery calendar checked through its last dated Dec10 card. New Deepfaked, Build with AI, Secure AI Alliance, Playlab and Agentic Harness added. Student recruiting workshop excluded; Nucleate mentor card treated as a separate role in the same event; superseded AGI sponsored listing consolidated. Business-leadership briefing held.|
|100|Cloud Native Seattle|Official calendar, Dec10 individual page, organizer search and alternate Meetup/index. One dated event unchanged.|
|95|Puget Sound Programming Python — gap|Group page, event list, individual Meetup pages and organizer/date search. Two dated cards verified: Dec3 hack night and Dec16 GitHub talk. Group count says3 but exposes2; alternate event list says0. Remaining unnamed inventory unresolved. GitHub talk agenda still has a 7:30/7:40PM ending discrepancy.|
|95|Bond AI Seattle|All visible cards opened through the host pages; organizer/date search. At least13 dated Seattle-area public listings reconciled. MongoDB, Courtney Clark workshop, Clay and Elastic added. CS Leaders Dinner held for its leadership audience; Portland/Vancouver workshop outside region.|
|95|AI Builders and Learners|All6 cards opened. Rendered dates verified for5 in-window sessions: RLHF Dec8, Model Factory Dec9, Homelab Dec16, Coworking Dec18, Illustrated Guide Dec22. Jan26 Evals outside window. Venue TBA never interpreted as missing date.|
|95|SDE Skills — gap|Group calendar and individual pages for Dec4/11/18/25 plus organizer/date and exact-title searches. Three dated active cards verified, Dec11/18/25. Dec4 remains inaccessible; existing date retained with explicit current-status caveat. Christmas date is explicitly listed, not recurrence inference; endTBD.|
|92|Seattle AI Week|Official WTIA, Seattle AI Week/Luma and host programs checked. October2026 edition is past; no new edition confirmed. December host events screened separately.|
|90|AI Tinkerers Seattle|Official upcoming directory, all3 event pages and organizer/date search. Dec2, Dec8 unchanged; Dec17 Main Track added. Dates, Foundations venue, demos and approval requirement verified on the individual page.|
|85|Union.ai — gap|Original resources URL redirects to blog. Official Union Luma, AI Builders, Building AI Systems Meetup and organizer/title searches. Three Union-owned sessions Dec9/16/18 verified; complete official inventory not enumerable. Homelab detailed technical agenda updated.|
|85|AI House — gap|Luma upcoming cards blank; official community page, GeekWire tag/month lists and individual hosts. Two dated public events verified: Cyberdeck and Governance. Founder-only mental-health groups held. Full upcoming inventory unresolved.|
|85|AI Events Now|Visible Seattle index, individual detail pages and official host pages reconciled. At least30 dated in-window event identities verified across these routes. New Tavily build day, Global AI, Greenwood workshop, Eastside Dec16, software-factory talk, Midlife sessions and Builder Night added. Microsoft conflict flagged rather than silently choosing a directory.|
|80|GeekWire — gap|Main view, classic pages1–3, conference/category/month listings, individual pages and exact-title/domain searches. At least25 relevant dated entries reconciled with hosts. Classic pagination changes across requests; full inventory unresolved. HP Amplify access and Microsoft venue/hours require review.|
|80|Open Source AI Collective|Meetup and organizer/date searches: zero dated upcoming event verified; no named unresolved card. A search result for Feb4 lacked a reliable upcoming year and was not inferred to be future.|
|80|New Tech Northwest|Official Luma, Dec8 individual page and organizer routes: one dated in-window meetup unchanged. Month-named2027 cards outside weekly window were not expanded into assumed dates.|
|80|MLOps / Agentic AI Foundation — gap|Original endpoint inaccessible. Alternate official public directory, AAIF site, Sessionize, Luma and organizer/exact-title searches. Two dated online events verified: Dec8 production-agent showcase (updated existing title/URL) and Dec9 03:00GMT APAC Coding Agents (added as Dec8 7PM Seattle). AAIF Seattle December Talks still has only a provisional Dec1–15 range and venueTBD.|

## Conference source audit

|Source|Outcome|
|---|---|
|WTIA / Seattle AI Week|Official events, community calendar and recap/program checked. No next Seattle AI Week date confirmed. Sports/founder/leadership programs screened for fit; December11 coffee already stored.|
|Seattle Convention Center — gap|Official upcoming page lacks enumerable event cards. Alternate venue/date, GeekWire and individual organizers reconcile3 conferences: INTERFACE, Microsoft, Acumatica. Full venue inventory unresolved. Microsoft partner Reply disagrees with the discovery index.|
|PASS Data Community Summit|Official2027 navigation checked. November2026 Seattle event is past; next North America program not assumed to be Seattle.|
|GeekWire|Conference/category and pagination checks recover INTERFACE, Clarify and Acumatica; HP Amplify held for inaccessible registration/partner eligibility. Carbon/Powering AI/Bits in Bio are talks or networking, not conferences despite index category.|
|SQLSaturday|Official upcoming/reserved/non-SQL listings checked. No next Seattle Day of Data verified. Official VSLive/AI Live Microsoft HQ page confirms Aug2–6,2027; added for long-range tracking.|
|IAPP|Official conference listings checked; no upcoming Seattle program verified. Vancouver is outside Seattle scope.|
|TechCon365|Official portal publishes Atlanta September2027; no Seattle date verified.|
|Long-range organizer checks|Acumatica Jan24–27: registration/pricing verified ($1,695 through Dec4, then$1,995), now inside conference window. AI Con June6–11, CVPR June20–24 and Northwest Quantum Day Apr14 remain outside. PyCascades March20–21, FHE.org Apr4 and VSLive/AI Live Aug2–6 added using official pages. Daily schedulesTBD.|

## Changes and review items

- AGI and Society registration closed; Nucleate participant registration closed; Claude Builders Bellevue full/waitlist open.
- AAIF showcase renamed **Building, Securing, and Scaling Real-World Agents**; new official registration URL and agenda saved without a duplicate.
- Plug and Play now lists Boeing Future of Flight in Mukilteo, with Boeing/Portal Space/Zap Energy panel.
- Homelab now specifies DGX Spark/Apple Silicon, serving, robotics, durable execution and GPU/experiment management.
- Microsoft date Dec9 confirmed. Reply's event partner page says **Hyatt Regency Seattle,7AM–5:30PM**, versus discovery index **Convention Center,9AM–5PM**. Final venue/hoursTBD; saved notes and report flag the disagreement.
- Secure AI Alliance header ends8PM while agenda networking lasts until9PM. Observability suite/floor and8/8:30PM end conflict; PuPPy header/agenda7:30/7:40PM conflict; Nucleate Sunday5:30PM versus8PM end; all retained explicitly.
- Global AI Nights venue/speakers and final timing provisional.
- Tavily Build Day standard ticket remains approval-based; sold-out volunteer ticket does not mean the full event is sold out.
- AAIF December Talks exact date/venue unresolved; SDE Dec4 current status unresolved; HP Amplify public eligibility unresolved.
- Student internship/new-grad recruiting workshop excluded. AI Uprising business-leadership briefing, CS Leaders Dinner, invite-only Future of Business and founder/investor-only gatherings held for audience review.
- Nucleate mentor application deadline Dec1; role-specific expertise required. Not a second hackathon record.
- FHE.org official standard price **99 EUR**, overriding index dollar-sign error; student-free tier is restricted. PyCascades tickets available, priceTBD; VSLive daily schedule/priceTBD.
- SOURCES.md is the registry; the retired Notion Event Sources database is not updated. This dated audit records source checks.

## Added records

These public organizer links identify the saved events; private Notion links are returned to the owner separately.

- [Workshop: How to Talk to Customers and Make Better Product Decisions](https://luma.com/3v57fq3o)
- [MUG Seattle DEC 2026 — MongoDB Overview](https://luma.com/1fwxbnnq)
- [Deepfaked: Restoring Trust in the Age of AI Impersonation](https://luma.com/nlxg6fr3)
- [Build with AI: From Idea to Working Prototype](https://luma.com/u1f75z6p)
- [Clay in Seattle: Back in Session](https://luma.com/ey5fzv2m)
- [Seattle Secure AI Alliance — Launch Event](https://luma.com/6l8t2frq)
- [AAIF APAC Lunch & Learn Session 3: Coding Agents](https://home.mlops.community/public/events/aaif-apac-lunch-and-learn-session-3-coding-agents-4spek2s2lu)
- [From Drone to Map: Building and Running Geospatial Search on Elasticsearch](https://luma.com/geospatial)
- [Intro to Playlab and AI Agency](https://luma.com/cjo1nls2)
- [One step away from Software Factory](https://www.meetup.com/big-data-bellevue-bdb/events/317595086/)
- [Agentic Harness Architecture: A Deep Dive with a Worked Example](https://luma.com/zd72ojmd)
- [Seattle — Claude Community x Tavily Build Day](https://luma.com/claude-74no)
- [Global AI Nights — Seattle](https://globalai.community/e/owfjo36w)
- [Where is AI in 2026 and Where is it Going? — Greenwood](https://www.meetup.com/ai-safety-awareness-group-seattle/events/317567031/)
- [East Side AI Safety Coworking — December 16](https://luma.com/icncg253)
- [AI Tinkerers Seattle — Main Track — December 17](https://seattle.aitinkerers.org/p/ai-tinkerers-seattle-main-track-dec-17-5-9pm)
- [Midlife AI Basics — High Point](https://midlifeai.co/rsvp)
- [Builder Night: AI Community & Vibe Coding Networking & Showcase](https://luma.com/t2ugjt2x)
- [System Design Discussion — December 25](https://www.meetup.com/skillets/events/316899739/)
- [Seattle EdTech Monthly Unconference](https://www.meetup.com/surf-incubator/events/bqlbbvyjcqbcb/)
- [Firefly Social: Bellevue Tech Professionals](https://luma.com/lzqzscoc)
- [Bioeconomy Holiday Happy Hour with Bits in Bio](https://luma.com/ckldq9pb)
- [Midlife AI Basics — Burien](https://midlifeai.co/rsvp)
- [PyCascades 2027](https://2027.pycascades.com/)
- [FHE.org 2027 Conference](https://luma.com/fhe-org-conference-2027-tickets)
- [VSLive! & Artificial Intelligence Live! Microsoft HQ 2027](https://vslive.com/events/microsofthq-2027/home.aspx)
- [SeattleJS Holiday Party](https://luma.com/SJS-2026-12)
- [Seattle UX Happy Hour — December 2026](https://luma.com/xy29vt9v)

## Modified records

- [AGI and Society: What Happens to Us Next?](https://luma.com/r8mf0u0f)
- [Women's Health Research Acceleration Challenge](https://luma.com/8kdgcjkt)
- [Claude Builders Bellevue Monthly Event — December](https://luma.com/79i5xpyx)
- [Building, Securing, and Scaling Real-World Agents](https://home.mlops.community/public/events/building-securing-and-scaling-real-world-agents-7b1yeqtuq1)
- [Plug and Play Seattle: Batch 4 Expo](https://luma.com/uivg4xdz)
- [Build a Better AI Homelab with Flyte](https://luma.com/wy08j2yx)
- [Microsoft Frontier Tour Seattle](https://frontiertour.microsoft.com/flow/microsoft/seattle27/citylanding/page/cityhome)

Generated November29,2026. Event details can change.
