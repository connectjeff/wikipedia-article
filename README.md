# Wikipedia AfC Proposal Project

> **Current review, December 7, 2026:** Start with [Research review and plan](afc/research_review_2026-12-07.md) and [Submission guide](afc/submission_guide.md). Older readiness assessments below are historical and overstate readiness. Do not submit the existing wikitext: its authorship is uncertain, and current Wikipedia rules prohibit LLM-generated or rewritten article prose. The independent-coverage case remains weak.

This project contains materials for a proposed Wikipedia Articles for Creation submission for `Jeffrey Alderson`.

## Key Files

- `dossier/source_dossier.xlsx` - Excel source dossier table.
- `dossier/source_dossier.csv` - CSV version of the same dossier.
- `sources/source_dossier.md` - human-readable source review and source-quality notes.
- `sources/data_society_inbloom_sources.md` - dedicated review of Data & Society / inBloom sources.
- `sources/connectedu_company_sources.md` - dedicated review of ConnectEDU company-background sources.
- `sources/connectedu_startupintros_review.md` - source-by-source review of Startup Intros links and the 2012 PESC announcement.
- `sources/campus_technology_sources.md` - dedicated review of Campus Technology sources.
- `sources/ceds_sources.md` - dedicated review of CEDS / national education data standards context sources.
- `sources/mit_open_learning_sources.md` - dedicated review of MIT Open Learning source for MATLAB Grader / MathWorks context.
- `sources/mathworks_matlab_grader_sources.md` - dedicated review of MathWorks, MATLAB Grader, IEEE, IN4OBE, YouTube, and ResearchGate publication-list sources.
- `sources/education_sources.md` - dedicated review of education credential and graduate coursework sources.
- `sources/mma_moderator_toolkit_sources.md` - assessment of the 2026 MMA agenda and the moderator toolkit and civic-education repositories.
- `sources/natick_report_sources.md` - historical review of 25 Natick Report search-result articles.
- `sources/natick_town_meeting_2025_2026.md` - expanded Town Meeting and sidewalk snow committee review, March 2025 through December 2026.
- `data/natick_report_2025-2026_search_inventory.csv` - full publisher-index search inventory and scope notes.
- `sources/natick_patch_sources.md` - dedicated review of Natick Patch sources.
- `sources/metrowest_daily_news_sources.md` - dedicated review of MetroWest Daily News search and related election sources.
- `sources/wicked_local_sources.md` - dedicated review of Wicked Local sources.
- `sources/natick_local_town_pages_sources.md` - dedicated review of Natick Local Town Pages sources.
- `sources/town_of_natick_sources.md` - dedicated review of Town of Natick official website sources.
- `sources/natick_veterans_sources.md` - dedicated review of Natick Veterans Oral History Project sources.
- `sources/local_video_sources.md` - dedicated review of Natick Pegasus and Coffee with a Purpose local video sources.
- `sources/acappella_overboard_sources.md` - dedicated review of Overboard, Harmony Sweepstakes, and related a cappella source leads.
- `sources/pesc_sources.md` - dedicated review of PESC sources.
- `sources/pesc_nomination_2009_review.md` - verified nomination text, sourcing limitations, and first-use claim assessment.
- `sources/mydata_button_sources.md` - dedicated review of MyDataButton / White House initiative background sources.
- `sources/legal_bankruptcy_sources.md` - dedicated review of legal/bankruptcy filing sources.
- `sources/patent_sources.md` - dedicated review of patent and patent-index sources.
- `sources/eduventures_archive_search_2026-12-07.md` - Hobsons article identification, Wayback finds, and independent reporting about Eduventures-era work.
- `sources/encoura_eduventures_sources.md` - dedicated review of Encoura / Eduventures author-profile and Wake-Up Call article links.
- `sources/campaign_social_media_sources.md` - campaign and social-media sources that should not carry notability.
- `sources/unverified_publication_leads.md` - source leads that should not be cited until reviewed.
- `sources/affiliated_profile_sources.md` - affiliated/profile sources that should not carry notability.
- `drafts/outline_and_justification.md` - proposed outline, notability rationale, and risk assessment.
- `drafts/article_draft.wikitext` - historical working draft; do not submit without establishing authorship and complying with current Wikipedia rules.
- `afc/submission_note.md` - COI disclosure and submission text.
- `afc/submission_guide.md` - step-by-step guide for creating and submitting the Wikipedia draft.
- `afc/checklist.md` - pre-submission checklist.
- `data/` - fetched source pages and extracted PDF text.
- `archive/private_records/` - private transcript and DD214 PDFs retained for internal project archival only; do not cite, upload, or submit as AfC source evidence.

## Source Improvement Plan

Use this active checklist for future improvements after the current as-is submission package. Completed source-clustering and draft-integration work has been removed from the list. All current source groups that can reasonably be clustered now have dedicated markdown files under `sources/`. The main remaining goal is still finding independent, secondary, non-affiliated sources with significant coverage of Alderson or his work. The expanded PESC, NCES, ConnectEDU, CEDS, MyData, local-video, and a cappella/Harmony Sweepstakes clusters improve verification of career continuity, municipal-service activity, and light biographical context, but most of those sources are organizational, event, context-only, hosted-video, or brief mention records. They should support narrow facts, not carry the notability argument by themselves.

- [x] Locate and verify the reported PESC nomination biography. The [March 2009 PESC nominee review](sources/pesc_nomination_2009_review.md) verifies the published text from indexed copies. This is a primary source; the exact 2006 priority claim is not independently confirmed, and retrieving a durable original PDF remains a follow-up.
- [x] Review Startup Intros' underlying ConnectEDU source list. The [source-by-source review](sources/connectedu_startupintros_review.md) distinguishes independent reporting, organizational records, inaccessible links, and links to a different company at connectedu.tech. The reviewed bankruptcy and acquisition sources do not name Alderson; a separate 2012 PESC announcement directly identifies and quotes him as a primary source.
- [x] Search for Eduventures-era publications and trade coverage naming Alderson. The [Eduventures archive search](sources/eduventures_archive_search_2026-12-07.md) found his Hobsons analysis, archived Eduventures materials, and independent reporting in Inside Higher Ed and Campus Technology. His authored work and employer announcements are primary sources; the independent stories quote or discuss his work but are not biographical profiles. This completes the Eduventures search pass; it does not establish that every publication or other career topic has been exhaustively searched, or resolve Wikipedia notability.
- [x] Search for independent local or regional profile coverage tied to Alderson's Natick town moderator role. The local coverage review, including Natick Report and MetroWest Daily News, is documented in [the Town Meeting source review](sources/natick_town_meeting_2025_2026.md) and [MetroWest source notes](sources/metrowest_daily_news_sources.md). It found useful reporting and interviews, but did not identify a sustained independent biographical profile; the broader notability question remains open.

Quality gate after every source addition: CSV parses cleanly, source IDs are unique, `dossier/source_dossier.xlsx` is regenerated, source-quality notes match the draft, and blocked/private/unverified sources remain out of article citations. Update the draft only for facts that improve notability, balance, or necessary verification; keep weaker organizational, platform, legal, campaign, local-video, and affiliated sources in the dossier unless a narrow article fact truly needs them.

## Draft Article Quality Summary

Report run: June 9, 2026. Reviewed inputs: `drafts/article_draft.wikitext`, `drafts/outline_and_justification.md`, `afc/submission_guide.md`, `sources/source_dossier.md`, dedicated source-cluster files, the reviewed local ASME PDF at `archive/source_materials/asme/me-2021-sept2.pdf`, and the current 83-row source dossier.

Overall AfC readiness: moderate and suitable for a good-faith as-is submission after human editorial review. The draft is short, neutral, and sourced, which is appropriate for a COI-disclosed AfC submission. The ASME article improves the MathWorks/engineering-education source mix because it is independent trade-publication coverage with direct quotes from Alderson. The main weakness remains notability, not verifiability: the best sources document Alderson's role in larger education-technology projects rather than providing sustained biographical profile coverage. The draft includes one compact paragraph using `SCH1`, verified `FAW1`, `PESCNEWS2013`, and NCES2013 to connect Alderson to ConnectEDU, PESC-adjacent student-record exchange, Functional Acknowledgment workgroup participation, and MyData/MyDataButton without expanding into a resume-like list of PESC roles.

Lead: fair. The lead accurately summarizes the strongest supported roles: education technology, Air Force service, Eduventures, MATLAB Grader, inBloom, and Natick town moderator. It should not be expanded unless a stronger independent profile source is found. Adding PESC/MyData detail to the lead would overweight supporting evidence.

Education and military service: acceptable but source-limited. The section is concise and uses a local oral-history/archive source for WPI and military-service facts and a MathWorks speaker bio for the University of Illinois Urbana-Champaign Master of Education item. Private WPI transcript, UIUC transcript, and DD214 PDFs are archived in `archive/private_records/` for internal corroboration only and should not be cited, uploaded, or submitted as AfC source evidence. The DD214 internally corroborates basic Air Force service dates, branch, and captain rank at separation; the public Natick Veterans page remains the article-facing citation. Because the published sources are primary-adjacent or affiliated, this section should remain brief and should not be used to carry notability.

Education technology career: strongest section. Data & Society is the core Alderson-specific source because it identifies his technical role in the New York implementation of inBloom and includes attributed commentary. SXSW EDU and Education Week provide context for why inBloom mattered, but they do not mention Alderson. Campus Technology provides independent trade coverage of his Eduventures analyst work. ASME `Mechanical Engineering` now provides independent trade-publication support for the later MathWorks role and quotes him on remote engineering education, online learning, industry-style tools, and student work artifacts. MIT Open Learning still supports the MATLAB Grader connection, but as event-bio context rather than profile coverage. `SCH1` adds independent brief support for Alderson's ConnectEDU role in PESC-adjacent standards-based student-record exchange discussions. `FAW1`, `PESCNEWS2013`, and NCES2013 strengthen narrow PESC/MyData verification, but FAW1 and PESCNEWS2013 are organizational or document-platform records. PESC2012, ERUG1, board listings, awards, and implementation-guide contributor records should remain dossier support unless a reviewer asks for more context.

Municipal service: verifiable but low notability weight. Natick Report supports the 2025 moderator transition and Hybrid Town Meeting Committee activity. Natick Pegasus and Coffee with a Purpose video sources now have a dedicated local-video cluster, but they remain local civic-program evidence rather than independent profile coverage. These sources are useful local public-role facts, but routine election, meeting, and local-video coverage is unlikely to carry a standalone biography by itself.

References and source mix: good source hygiene, moderate notability risk. The draft uses 16 unique named references and emphasizes the strongest independent or directly relevant published sources while avoiding most primary/affiliated source clutter. It correctly excludes private records, source-dossier files, campaign/social-media material, legal filing details, patent-index leads, and local-video sources. The reference list is appropriate for AfC review, but a reviewer may still ask for more independent significant coverage directly about Alderson.

AfC proposal materials: good process posture. The submission note clearly discloses that the subject is submitting through AfC because of a conflict of interest, and the dossier gives a transparent source-quality trail for internal review. The submission guide now directs use of source editing, draft-space submission, COI disclosure, AfC review, and a human editorial pass before saving the draft on Wikipedia. The proposal should be presented as a good-faith draft for independent review, not as a guaranteed notability case.

## Important Caveat

The current package supports a good-faith AfC submission, but acceptance is not assured. The main risk is not source verification; it is whether reviewers consider the available independent coverage sufficiently significant for a standalone biography.
