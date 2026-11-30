# Work Log — The Wine Pair Podcast

## Wine Finder local Ollama test setup (2026-11-30)

Resumed the explicitly handed-off setup after Joe corrected the repository hook. Installed Ollama 0.40.19 from the official Windows install script. Local API responds on 127.0.0.1:11434; startup log confirms cloud disabled, CPU inference, one parallel request and one loaded model. Persistent local server configuration disables cloud features. Extracted the prepared six-passage test in Downloads; frozen input SHA-256 matches and PowerShell syntax passes. Downloaded qwen3:4b-instruct-2507-q4_K_M (2,497,293,803 bytes); digest matches the test's pinned 0edcdef34593 prefix. After Joe closed unnecessary apps and explicitly authorized running, available memory was 3.11 GB. Ran the unchanged frozen test once: L01 timed out at 300.1 seconds; the other five passages were not attempted. Report saved as Downloads/Wine_Finder_Local_Model_Test/local_results_20261130_151025.json (300.69 seconds total). Server log shows roughly 5-6 generated tokens/second on CPU and cancellation on timeout. No completed extraction exists, so accuracy is unassessed; this demonstrates failure of the current time budget, not model-quality failure or a proven need for new hardware. Did not retry or alter test settings. Unloaded the model; /api/ps confirms no loaded models. Ollama remains installed and its local API is responsive. No Finder/database changes, cloud sign-in, API key or purchase.

## Ep245 Key Questions, FAQ and Bluesky complete (2026-11-27)

Generated requested KEY_QUESTIONS, FAQ, BLUESKY only for "Côtes du Rhône: France's Tuesday Night Red!" Seven FAQ pairs: identity; Guigal buying; red taste; grapes; chilling; food pairings; Villages distinction. Four Bluesky posts: one episode teaser, three factual posts on light chilling, variable blends/northern Syrah exception, and Villages rules. Saved outputs/episodes/ep245-cotes-du-rhone.md and outputs/episodes/faq-audits/ep245-faq-audit.md. Script 19Voda0B1nR-QlVlY1QLq5KuAp6PhzacvOI8_s3vSmHI; transcript Downloads/transcript-c-tes-du-rh-ne-0.0.1.txt. Independent fresh review opened all corroborating/factual-post sources and passed all applicable HR-73 dimensions without required revisions. Mechanical validation passed. Guigal is the sole exact-bottle question; discovery support is indirect, not measured demand. Omitted blanket no-age advice, universal blending percentages, consumption statistics and producer claims. Official serving range differs from script; public copy uses light-chill advice only. SevenFifty source is partnership content, disclosed in audit. Pairings and chilling were suggested, not experimentally tested. No publishing or social posting performed. Title commit 2369a3a and recovery fd54e8f pushed with Joe's explicit authorization. Recovery marker removed on completion.


## Ep245 title confirmed (2026-11-27)

Joe selected "Côtes du Rhône: France's Tuesday Night Red!" (option 2; 43 characters) after two independent reviews and explicitly authorized the title commit. Recorded in data/episode-titles.md and data/title-session-reports.md. Script: 19Voda0B1nR-QlVlY1QLq5KuAp6PhzacvOI8_s3vSmHI; transcript: Downloads/transcript-c-tes-du-rh-ne-0.0.1.txt. Next authorized task: KEY_QUESTIONS, FAQ, BLUESKY only.


## Ep244 Key Questions, FAQ and Bluesky posts final (2026-11-20, approved by Joe after Codex review; committed with Joe's approval, not published)

Ran `/generate-episode-content` for KEY_QUESTIONS, FAQ and BLUESKY. Interview episode, 0 wines reviewed: "Special Episode! Meet the (Wine) Makers #26: Duncan Shouler and Steve Arora of PARAGRAPH Wine" (title settled per Joe; not yet recorded in `data/episode-titles.md`). Script Drive doc "Interview with Duncan Shouler", ID `1t8Z4UAHaeL1LcqfYUKUmLeICZKAstU7CHPo4PaYyHtM` (a 2023 Giesen interview doc has the same name, ID `1Ocg8W2Eg7Ps-DJ1MRWhZyOOfaAg1ViOURH9EMLtTr3A`); transcript `Downloads/transcript-special-episode-meet-the-wine-makers-26-duncan-shouler-and-steve-arora-of-paragraph-wine-0.0.1.txt`. Saved to `outputs/episodes/ep244-paragraph-wine.md`; audit at `outputs/episodes/faq-audits/ep244-faq-audit.md`. Seven Key Questions/FAQ pairs: how NA wine is made; does it taste like regular wine; is it low in calories; only for non-drinkers; serving at a holiday dinner (bookending); why NA red is hard; what PARAGRAPH is. Seven Bluesky posts: two podcast-link (homepage; episode URL not yet published) and five factual (base-wine quality, Decanter; aroma loss and recapture, Wine Folly; red tannin, VinePair; calories come from alcohol and sugar, MyFoodData; NielsenIQ's 92% of buyers of non-alcoholic beer, wine and spirits also buy alcohol).

Review history: Step 4.5 took three rounds (Q2 hedge restored, Q4 overgeneralization, NielsenIQ conclusion, off-episode boiling and Anuga-process posts dropped/replaced, aroma post narrowed). Codex review then required Joe-directed corrections: imported calorie figures (USDA 9 calories, 7 cal/g, 110-130 comparison) removed from Q3 and post 6, keeping only the episode-grounded explanation (Joe 21:17, Steve 19:23); NielsenIQ scope stated as non-alcoholic beer, wine and spirits buyers; post 4 regrounded in Duncan's aroma description (no "100%"); "shareholder" removed from Q7 (Muga is a partner). A fresh independent review passed those and failed Q3's completeness for a "how many" question; Joe resolved it by rewording Q3 to "Is non-alcoholic wine low in calories?" with the opener "Yes, when it's dry." Remaining open items: PARAGRAPH calorie discrepancy unresolved (on air ~8 Chardonnay/~12 Tempranillo per unspecified glass vs PARAGRAPH site 12/25 per 5 oz; neither published); PARAGRAPH's sugar figures exceed the EU "dry" limit, so its wines are never called dry here (the show description still calls them dry); Q7 is the weakest discovery case. Episode claims left unpublished for lack of sources: "world's first zero-alcohol Sauvignon Blanc", "100%" aroma return, 47%/5% red share, Rolling Stone award (producer site only), IWSR growth figures. The script's reused interview template ("Kira") and radio promos remain at the bottom of the Drive doc. PENDING TASK marker (`5738d73`) removed in `d7a5efd`.

## Ep243 Key Questions, FAQ and Bluesky posts final (2026-11-13, approved by Joe; committed, not pushed or published)

Ran `/generate-episode-content` for KEY_QUESTIONS, FAQ and BLUESKY. Saved to `outputs/episodes/ep243-mondeuse.md`; audit at `outputs/episodes/faq-audits/ep243-faq-audit.md`. Seven Key Questions/FAQ pairs: related to Syrah; what Mondeuse is; similar wines; Thanksgiving; chilling; food; taste. Seven Bluesky posts: two podcast-link posts (homepage; episode URL not yet published) and five factual posts (Meredith on the Syrah/Mondeuse Blanche link, Grape Collective; California "Refosco" vines were Mondeuse, UC Davis FPS; raclette/fondue, Chignin; Allobrogica/Pliny, Wikipedia; Beaujolais-plus-Syrah "love child" quote, SevenFifty). Step 4.5 independent review took two rounds. Round 1 failed: the taste question's rejection (swapped in for Refosco, which moved to Bluesky post 4 only); Q2 not saying what the wine is like; Q1/Q3 duplication; Q5 overstating "tart", adding "freshen the fruit" and stating a chill mechanism; Q7's missing "some"; post 3's "the red grape of Savoie". Round 2 failed only Q3's unsupported "color" (fixed). Codex review correction: Q2's "France has only a few hundred hectares" removed, because its only corroboration is a 2009 figure; audit updated to record the omission (Plantings paragraph notes the removal; the claim's disposition is "Unsupported or contradicted"). Mechanical validation passes. Open items for Joe: source conflict on how closely Mondeuse Blanche and Noire are related (published as Meredith's "close relative"); Q7 taste is the weakest discovery case; post 5's source is a Savoie producer's shop page (lower authority). Episode claims left unpublished for lack of sources: ~200 ha in the 1970s, the Cabernet Franc "had a baby" quote, Northern Rhône specifics, 1850 Geneva/Vaud, 1731 decree details, Arbin "most respected". Imbibe research link returned unreadable content. PENDING TASK marker (`1b36446`) removed.

**Close-out (2026-11-13):** Codex review cleanups complete: the audit's Plantings paragraph records that "only a few hundred hectares" was removed from Q2 because its corroboration is dated, and that claim's disposition is "Unsupported or contradicted" (omitted). No public-facing copy, questions, ordering or Bluesky posts changed in the cleanup. Verification run immediately before commit: `validate_episode.js outputs/episodes/ep243-mondeuse.md --sections=KEY_QUESTIONS,FAQ,BLUESKY` passed all mechanical checks (exit 0); `check_skill_mirror.js` OK, 6 mirrors, no issues (exit 0). Joe authorized a scoped commit of the episode file, audit and these Ep243 work-log updates; not pushed.

## Ep243 title confirmed (2026-11-13, committed and pushed with Joe's approval)

Ran `/review-titles` for Ep243 (Mondeuse; Drive doc "EPISODE #243: WTF is Mondeuse?", ID `1wIDsXHpoDForki1nPAnmU3zfQTRYQaGNBk-2Jkij4mQ`; transcript `Downloads/transcript-wtf-is-mondeuse--0.0.1.txt`). Joe asked to keep the WTF series and score his bare working title against subtitle options. Two reviewer rounds; all five options passed. Joe chose "WTF is Mondeuse? Syrah's Alpine Cousin!" (the reviewer's strongest option). Recorded in `data/episode-titles.md` and `data/title-session-reports.md`; the commit contains only the Ep243 changes (earlier uncommitted Ep239/Ep241 title records in both files left as they were). Wines: 2020 Bernard et Christophe Richel Laradoxe Savoie Mondeuse, 2023 Domaine Jean Vullien & Fils Mondeuse. Next: KEY_QUESTIONS, FAQ, BLUESKY via `/generate-episode-content` (requested by Joe).

## Ep242 Key Questions, FAQ and Bluesky posts final (2026-11-07, substantive review complete; approved by Joe; committed and pushed, not published)

Ran `/generate-episode-content` for KEY_QUESTIONS, FAQ and BLUESKY. Saved to `outputs/episodes/ep242-cremant-de-limoux.md`; audit at `outputs/episodes/faq-audits/ep242-faq-audit.md`. Seven Key Questions/FAQ pairs: is Limoux the birthplace of sparkling wine; what Crémant de Limoux is; Thanksgiving dinner; Crémant vs Blanquette de Limoux; Champagne alternative; what méthode ancestrale is; taste. Five Bluesky posts: two podcast-link posts (homepage; episode URL not yet published) and three factual posts (Dom Pérignon legend, VinePair; 1990 appellation deadline with both surviving, Wikipedia; 8 million bottles in 2025, Vinetur). Step 4.5 independent review took three rounds. Round 1 failed: Q3 presenting Joe's "with dinner it'd be great" prediction as a tasted result; Q5 "widely sold"; Q7's unsupported category taste claim; Q6's unanswerable pet-nat question (now "What is Limoux méthode ancestrale?"); the 1994 deadline (Wikipedia's "set in 1994" is ambiguous; year dropped); post 4's "a century before Champagne" (a Limoux rep's quote, never said on air); origin-story triplication across posts; and the C8 Vanderpump rejection reasoning. Round 2 failed Q5's "Don't expect the same depth" and Q4's unsourced "many producers make both" (both fixed). The final review passed and mechanical validation passes. Open items for Joe: Q7 is the weakest question (Q6 next); a "Is Vanderpump Crémant de Limoux worth buying?" question is a possible swap; méthode ancestrale's sweetness isn't mentioned because the episode never said it. Episode claims left unpublished for lack of sources: winter-pause/spring-restart mechanism, ceramic containers, Dom Pérignon visiting Saint-Hilaire, Jefferson's 10%, Blanquette as "France's first dedicated sparkling appellation", August 21 1990, "expected Crémant to replace Blanquette"/law changed, Decanter 2021 findings (paywalled), fifth-place rank and Alsace/Loire volumes, $15-$35 range (on air $15-$30), Antech link. Several script research URLs have the "cremant" to "Crémant" find-and-replace damage (as in Ep238) and should be fixed in the show notes. PENDING TASK marker (`fdf77b9`) removed.

**Close-out (2026-11-07):** Substantive review complete; no remaining content revisions. Joe approved the scoped commit and push. Claude's final validation: `check_skill_mirror.js` OK (6 mirrors, no issues) and `validate_episode.js --sections=KEY_QUESTIONS,FAQ,BLUESKY` passed, both run immediately before commit. Codex's substantive review found no further copy edits and independently confirmed the Vanderpump blend, the Bluesky counts and the separate Franciacorta query/page positions; per Joe, Codex's own mechanical checks were limited by a broken repository hook, so the final validation of record is Claude's. Earlier close-out detail follows.

**Codex review close-out detail (2026-11-07):** Codex found no substantive editorial blocker; copy and question selection unchanged. (1) Franciacorta position: the requested 5.91 to 5.11 change was not applied as written. In the audit, 5.91 belongs to the *query* `franciacorta vs champagne` (Queries.csv: 0 / 66 / 0% / 5.91, correct as recorded). The Franciacorta *page* had no position recorded, so its Pages.csv value (pos 5.11) was added to the page entry. (2) Vanderpump Brut blend (FAQ Q7): The Tasting Panel listing page (https://www.tastingpanelmag.com/review/page/213, re-fetched, HTTP 200) states for "Vanderpump Wines NV Crémant de Limoux AOP": "this blend of 70% Chardonnay, 20% Chenin, and 10% Mauzac from five-century-old Maison Antech". Recorded in the audit corroboration table. Remaining gap: the entry does not say "Brut" (inferred because it is the label's non-rosé Crémant and matches the script); wine.com product and search pages returned 403 and vanderpumpwines.com 429 twice, so the Brut designation is not independently confirmed. Q7 unchanged. (3) `check_skill_mirror.js`: OK, 6 mirrors, no issues. `validate_episode.js --sections=KEY_QUESTIONS,FAQ,BLUESKY`: mechanical checks passed. Independent Bluesky counts (post text + newline + URL, graphemes): 192, 229, 252, 236, 259; all under 300.

## Ep242 title confirmed (2026-11-07, committed and pushed with Joe's approval)

Ran `/review-titles` for Ep242 (Crémant de Limoux; Drive doc "EPISODE #242: Crémant de Limoux", ID `1JRwMonfQFgPuzW25jCq37kyTbjwvBXlMRjTSiww0tYU`; transcript `Downloads/transcript-cr-mant-de-limoux-0.0.1.txt`). Joe asked for no WTF title. Two reviewer rounds (plus a recheck) left four rule-compliant options; Joe rejected all four and chose his own "Crémant de Limoux: The Crémant from the Birthplace of Sparkling Wine!" (hard rules checked by Claude). Recorded in `data/episode-titles.md` and `data/title-session-reports.md` (plus a Patterns Learned note); the commit contains only the Ep242 changes, and the earlier Ep239/Ep241 title records in both files remain uncommitted. Wines: Vanderpump Crémant de Limoux Brut NV, Faire la Fête Crémant de Limoux Brut Rosé NV. Next available Ep242 tasks (not started; ask first per HR-37): cover art, SEO/AEO content + Bluesky posts.

## Codex approval of Ep240 corrections (2026-10-23, ready for scoped commit)

Independently inspected the revised episode, audit, owning FAQ/social rules and generation/reviewer instructions against Joe's requested changes and the prior versions reviewed in this session. Rechecked revised Q1/Q4 against the script and transcript; earlier independent external-source checks remain applicable. All requested material corrections are complete: no numerical host ratings in FAQ/social; useful tasting reasons preserved; category answer no longer relies on sales or Juliet scores; Santa Barbara location narrowed; storage FAQ removed; post 4 retains only the supported bag explanation. Five matching questions and six posts remain. Updated instructions cover both generation and review without claiming a ranking benefit. Validator, six skill mirrors and scoped instruction diff whitespace checks pass. No further editorial revision required. Joe requested a closeout prompt authorizing Claude to commit if ready; approve a scoped commit of this correction and its episode/audit/log, excluding unrelated pre-existing changes. No commit, push or publication performed by Codex.

## Ep240 FAQ ratings reassessment and discovery research (2026-10-23)

Joe objected to ratings/self-reference in FAQ answers 1, 3, 4 and 5 and reiterated that these should attract search/AI discovery; he also does not want that material in Bluesky (the current batch contains none). This supersedes the earlier review's blanket endorsement of the remaining answers. Codex's review missed repetitive score use as a batch-quality/reader-intent problem even though it checked the scores correctly.

Prior discussion confirmed in the records: September 25 discovery-first correction separated discovery from click/listen appeal and rejected episode-driven question selection; the September cleanup asked for factual, direct, standalone answers and useful grounded judgments. No blanket prior prohibition of FAQ scores was found in the inspected active rules/history. Current `docs/faq-intent-model.md` section 9 explicitly says to state hosts' "verdicts, ratings, and comparisons" as distinctiveness. This is an overbroad owning instruction alongside an execution/review failure, not grounds to add another overlapping rule.

Research: independently reopened Google's high-quality reviews guidance, people-first guidance, AI features page and generative-AI optimization guide; Bing's May 6, 2026 grounding/index article; and the primary KDD 2024 GEO paper (including its Perplexity experimental setup). Google supports firsthand experience, useful reasons, decision factors and meaningful measurements, but does not instruct publishers to repeat subjective scores in FAQ answers or establish a score-specific retrieval benefit. Bing emphasizes supportable information with clear provenance. The GEO study's statistics intervention is not a test of wine ratings or FAQ score repetition; its Perplexity evaluation supplied source text as files, so it does not establish improved live-web discovery from adding scores. No direct evidence was found that repeating this show's ratings improves search visibility, AI citation or listening. These are bounded findings from the sources inspected, not a claim to have exhausted all research.

Recommendation for discussion: omit numerical host scores from episode FAQ answers by default and from Bluesky; preserve relevant firsthand flavor observations, comparisons and consumer recommendations with honest scope/attribution. Keep scores in their existing wine-rating sections. Q1 needs a plain buying recommendation and reasons instead of scores; Q3/Q5 retain sensory detail and lose the rating taglines; Q4 needs a category-level explanation, not sales growth or two Juliet scores used as evidence of category quality. Question headings do not require wholesale replacement just because their answers include scores. General category questions must earn their place through useful episode-grounded explanations, while recognizable-brand taste/buying questions can remain valid discovery routes. Do not replace useful experience with generic encyclopedia copy or dress opinion up as objective fact. Proposed repair belongs in intent-model section 9, with active restatements/reviewer guidance reconciled; no new numerical quota or scoring system. Production instructions and episode/audit unchanged during this research/advisory task; no commit/push.

Primary sources: https://developers.google.com/search/docs/specialty/ecommerce/write-high-quality-reviews ; https://developers.google.com/search/docs/fundamentals/creating-helpful-content ; https://developers.google.com/search/docs/appearance/ai-features ; https://developers.google.com/search/docs/fundamentals/ai-optimization-guide ; https://blogs.bing.com/search/2026/5/Evolving-role-of-the-index-From-ranking-pages-to-supporting-answers/ ; https://arxiv.org/html/2311.09735v3 . This was a focused substantive investigation of ratings/firsthand-evidence relevance, not a refresh of every entry in the standing FAQ research reference.

## Codex independent review of Ep240 (2026-10-23, corrections requested)

Reviewed the actual untracked `outputs/episodes/ep240-juliet.md` and FAQ audit against the fetched Google Doc script, Downloads transcript, HR-73, FAQ intent model and social rules. The episode and audit have no tracked baseline diff; inspected their full current contents rather than treating an empty git diff as approval. Ratings, corrected 2023 Pinot vintage, tasting notes, prices, packaging verdict and gift/picnic framing match the episode. Mechanical validation for KEY_QUESTIONS,FAQ,BLUESKY passes; independent post character counts including URLs are 209, 188, 223, 254, 256, 187. Six skill mirrors pass after rerunning outside the sandbox to resolve Node's filesystem-permission error.

Approval withheld for targeted corrections:
- FAQ Q6 and Bluesky post 4: the four-to-six-week storage claim remains insufficiently qualified. Independently fetched Globe and Mail supports that general range, but Tasting Table distinguishes up to six weeks drinkable when refrigerated from deterioration around three weeks; Juliet's own About/product pages specify four weeks. The audit's switch from "fresh" to "stays good" does not communicate its claimed drinkable-versus-peak-quality distinction, and the social post still says "fresh." Prefer dropping the Q6 pair (five defensible questions remain), or resolve it with an accurate, episode-grounded qualification; do not import an unmentioned external explanation into the FAQ. Post 4 can retain the supported collapsing-bag/less-air explanation without the disputed duration. No replacement post is necessary.
- FAQ Q2: narrow the production-location claim from Happy Canyon to Santa Barbara, the scope confirmed by Juliet's current About page. The cited Packaging Connections passage describes the launch with 2021 Sauvignon Blanc and Grenache Rose; it does not establish the production site for the reviewed 2023 Pinot or the entire current range. A direct April 2024 founder interview in The Style That Binds Us says additional winemakers were engaged after the first vintage. That interview names wine consultant Melissa Monti Saunders, not the actual maker of the reviewed wines, so it does not invalidate the episode-grounded transparency complaint or require inserting her name into the FAQ. Sources: https://drinkjuliet.com/pages/about ; https://www.packagingconnections.com/news/juliet-wines-keeps-sustainability-mind-their-new-wines-packaging-design.htm ; https://thestylethatbindsus.com/meet-the-chic-boxed-wine-brand-youve-been-anticipating/

The other FAQ intents and social angles are defensible. Keep the Sauvignon Blanc taste question: weaker discovery evidence is openly labeled as a hypothesis, but its firsthand answer serves a distinct shopper need; no automatic replacement with an availability question is warranted. The batch represents the central packaging/value/transparency promise plus useful category context, without incidental producer trivia or count padding. Representative underlying GSC queries and Ep171 page numbers match the audit; their dataset says only "Last 28 days," so these are adjacent historical evidence, not current Juliet demand. This review does not certify every historical search observation in Claude's ledger.

Independently opened all public post URLs, using direct HTTP retrieval when the web reader failed. Wine Spectator confirms the $28+ segment, nearly 9% growth and $1.6 billion; Ocado confirms the 2025 UK survey; Wine Insiders supports the box/bottle conversion (price calculation is arithmetic). Opened Juliet's About, Pinot and FAQ pages, West Street Wine, Female Founder World, and direct founder interviews for provenance/background checks. Storage references: https://www.theglobeandmail.com/life/food-and-wine/wine/how-long-does-boxed-wine-last/article34872598/ ; https://www.tastingtable.com/1534593/how-long-opened-box-wine-last/ . Episode output, audit and instructions unchanged. Review log only saved locally; no commit, push or publication.

## Ep240 Key Questions, FAQ and Bluesky posts final (2026-10-23, corrections approved after Codex independent review; committed, not pushed or published)

**Commit scope (2026-10-23, per Joe):** committed the Ep240 output, its audit, this entry, and the one instruction edit that stands alone against HEAD (HR-52's "rating implication yes, number no" sentence). **Still uncommitted**, because each modifies or depends on text that exists only in earlier uncommitted work (about +276/-197 lines across the three rule files, not reviewed in this task): `docs/faq-intent-model.md` §9 voice-paragraph rewrite and both §9 bullet edits (the bullet cites the uncommitted voice paragraph); HR-71 item 15's Bluesky ratings ban; HR-71 item 8's "repeated verdict hints" wording; and in `.claude/commands/generate-episode-content.md` the Step 4B ratings sentence, the Step 4.5 batch-quality and relevance additions, self-check item 3, and the "Avoid in factual posts" wording. The two "repeated verdict hints" edits apply cleanly but were held back because, without the item-15 ban, they would loosen the committed ratings policy. Commit these with, or after, the earlier work they depend on.

**Correction (2026-10-23, Joe's direction; approved by Codex review):** numerical host ratings no longer appear in FAQ answers or Bluesky posts unless Joe requests them; answers serve the prospective listener's question rather than recapping scores or the podcast. Owning instructions revised: `docs/faq-intent-model.md` §9 (voice paragraph's "verdicts, ratings, and comparisons" replaced; relevance-vs-accuracy and set-level host-centric repetition bullet added), HR-52 (rating implication yes, number no), HR-71 items 8 and 15 (Bluesky restriction in the standing exclusions), and the `/generate-episode-content` restatements, self-check and Step 4.5 reviewer guidance. `docs/faq-research-reference.md` left unchanged (no contradiction; per its own policy it changes only in a substantive review). Ep240: Q1 scores removed (recommendation, tasting reasons, packaging/value tradeoff kept); Q3/Q5 rating sentences removed; Q4 rewritten from the episode's own explanation (sales growth and the Juliet scores removed); Q2 location narrowed to "the Santa Barbara region"; Q6 (shelf life) removed, five questions remain; Bluesky post 4's four-to-six-week claim removed. Audit synced with a correction note; a pre-existing wrong Tablas Creek quote in the audit was corrected. Independent review PASS (no material defects; stylistic notes: Q1 at exactly 60 words, Q3/Q5 openers state perceptions plainly, Q1/Q3 cough-syrup phrasing overlap). Validator and skill-mirror check pass. The original generation entry below is superseded where it conflicts.

### Original generation entry (2026-10-23)

Title (confirmed by Joe this session, not yet recorded in `data/episode-titles.md`): "Juliet: Great Packaging, But How’s the Wine?!?". Script doc ID `1sXQ4oR8xe9D16GdhDrP2wnKqpj7YyzUNxks3t5Bl5cU`; transcript `Downloads/transcript-juliet-great-packaging-but-how-s-the-wine--0.0.1.txt`. Cover art was made by Joe in ChatGPT outside the repo workflow (photoreal, no characters); scene/session-report records not updated.

Ran `/generate-episode-content` for KEY_QUESTIONS, FAQ and BLUESKY. Saved to `outputs/episodes/ep240-juliet.md`; audit at `outputs/episodes/faq-audits/ep240-faq-audit.md`. Six Key Questions/FAQ pairs: is Juliet worth buying; who makes Juliet; Pinot Noir taste; is premium boxed wine good now; Sauvignon Blanc taste; how long boxed wine lasts after opening. Six Bluesky posts: two podcast-link posts (homepage) and four factual posts (Wine Spectator $28+ box growth; Globe and Mail bag-in-box four to six weeks; Ocado 2025 UK Gen Z survey; Wine Insiders 3L = four bottles). Step 4.5 independent review failed Q4's opener ("Some of it is" overclaimed quality, now "It can be") and Q2's founder/winery wording (now "marketing backgrounds" and "made at"); re-review passed. Mechanical validation passes. Open items for Joe: Q5 has the weakest discovery case (drop candidate; C11 "Where can I buy Juliet wine?" is the alternative); Q6's four-to-six-week figure conflicts with sources giving a ~3-week quality window and Juliet's own four weeks; the plastic-bag-and-taste question was held because sources contradict the on-air "neutral" answer. Episode claims left unpublished for lack of sources: overall US wine sales down 3.5% in 2024, the US 40%/23% Gen Z vs Boomer survey, "80-85% buy by the label," 2021 founding (Retail Brew says 2022 launch), Total Wine, current 30% DTC, the additives/added-sugar claims. PENDING TASK marker (`0727fef`) removed.


## Ep239 Key Questions, FAQ and Bluesky posts final (2026-10-17, approved by Joe after Codex review; committed, not pushed or published)

Current deliverable in `outputs/episodes/ep239-valdiguie.md` (audit: `outputs/episodes/faq-audits/ep239-faq-audit.md`): seven Key Questions/FAQ pairs (Napa Gamay vs Valdiguié; what Valdiguié is; whether to chill it; how it tastes; whether it's worth trying; food pairings; why it's hard to find) and six Bluesky posts: two podcast-link posts (homepage; episode URL not yet published) and four factual posts (Galet's 1980 identification of California's "Napa Gamay" vines, verified by DNA fingerprinting; California's two "Gamays"; 220 acres in the USDA/CDFA 2025 acreage report vs 90,040 Cabernet Sauvignon; acidity in heat).

History: generated via `/generate-episode-content`. The Step 4.5 independent review fixed five material defects in the first draft (Q3's 58°F/"fresh" overreach, post 2's serving target, a Trinchero Gamay Beaujolais quote misapplied to Valdiguié, a four-post misidentification cluster, audit mislabels). A Codex review then required targeted corrections: post 3's timeline reworded so 1980 is Galet's identification date, not the end of the "Napa Gamay" name (TTB permits it on wines bottled before January 1, 1999); the Wine & Spirits "dozen young producers" post and the ckbk "only a few hectares" France post dropped with no replacements (the ckbk source is the 2006 Oxford Companion); FAQ Q2/Q7 France wording narrowed to "largely disappearing/disappeared". Claude and Codex each independently read Table 4 of the USDA/CDFA 2025 PDF and confirmed the 2025 total standing acreage: Valdiguié 220 acres, Cabernet Sauvignon 90,040 acres. Codex approved the revised output for commit. The optional Q7 "replaced with popular varieties" addition was not made (episode-stated, uncorroborated).

Known gaps: no current French acreage figure could be verified by Claude or Codex (Plantgrape unreachable; newest verified source is from 2006). Episode claims left unpublished for lack of sources: France's 4,000+ ha to under 300 ha decline, "6,100 acres in 1977" (published as "around 6,000 at its peak"), natural/low-intervention framing, Prohibition railcar figure. The script's research URLs have the same find-and-replace damage as Ep238 ("valdiguie" became "Valdiguié" in paths). PENDING TASK marker (`1b039e7`) removed in `b367351`.

## Ep238 Key Questions, FAQ and Bluesky posts generated (2026-10-10, uncommitted, awaiting Joe's review)

Ran `/generate-episode-content` for KEY_QUESTIONS, FAQ and BLUESKY. Saved to `outputs/episodes/ep238-cremant-de-loire.md`; audit at `outputs/episodes/faq-audits/ep238-faq-audit.md`. Six Key Questions/FAQ pairs: Crémant vs Champagne; Crémant as a Prosecco alternative; what Crémant de Loire is; how it tastes; food pairings; flute vs wine glass. Seven Bluesky posts: two podcast-link posts (homepage; episode URL not yet published) and five factual posts (lees aging vs Champagne, sparkling Chenin Blanc and Cabernet Franc, Crémant regions, why labels say méthode traditionnelle, the 1975 appellation and hand harvesting). Independent Step 4.5 review failed one material defect: a glassware post linked to Wine Spectator, which supports a wine glass for different reasons than the episode's; the post was dropped (glassware stays in FAQ Q6). Also applied: Q2 ratings sentence removed, the méthode post reworded to match its source, and audit corrections (C7 rejection reason, Taste France lees conflict). Re-review passed; mechanical validation passes. Episode claims not published for lack of sources or conflicting sources: the 1892 "Saumur Champagne" ban, production figures, Blanquette de Limoux 1531, Ackerman dates. The script's research URLs were damaged by a find-and-replace ("cremant" became "Crémant" in paths). Post 6 says the appellation "turned 50 last year" and must post before 2027. Nothing published; content not committed. PENDING TASK marker (`46785db`) removed.

## Ep238 title confirmed (2026-10-10)

Ran `/review-titles` for Ep238 (Crémant de Loire; Drive doc "EPISODE #238: Loire Cremant", ID `1GPZJeeBl8ZPmpdhMDdkpiTHJrcGLfhvWaPSN8Wubr60`; the doc's stale "#236" heading was fixed by Joe). Joe confirmed his own working title, "Crémant de Loire: Champagne Taste on a Beer Budget!", ranked first by Claude and both reviewer rounds against four alternatives. Joe declined to set a shared title pattern for the upcoming Crémant episodes (Limoux, Bourgogne). Recorded in `data/episode-titles.md` and `data/title-session-reports.md`. Next available Ep238 tasks (not started; ask first per HR-37): cover art, SEO/AEO content + Bluesky posts.

## Ep237 Key Questions, FAQ and Bluesky posts generated (2026-10-03, uncommitted, awaiting Joe's review)

Title confirmed and committed earlier this session (`8679567`): "WTF is Sylvaner? Your Oktoberfest Wine?" (Joe's own working title; first WTF installment with a subtitle). Script doc ID: `1M0nZg7DRyn0kso_2wZhjvsmVgdT8dvvyfhBpxzgEKpo`. Ran `/generate-episode-content` for KEY_QUESTIONS, FAQ and BLUESKY. Saved to `outputs/episodes/ep237-sylvaner.md`; audit at `outputs/episodes/faq-audits/ep237-faq-audit.md`. Six Key Questions/FAQ pairs: what Sylvaner is; whether it's a good Oktoberfest wine; German Silvaner vs Alsace Sylvaner; why the two spellings; food pairings; why the flat, round (Bocksbeutel) bottle. Six Bluesky posts: one podcast-link post (homepage; episode URL not yet published) and five factual posts (spelling change after WWI, Franken vs Alsace style tendency, Bocksbeutel EU protection and name theories, Silvaner's decline and Franken's dry-style comeback, Oktoberfest pairing with fuller, earthier Silvaners). Independent Step 4.5 review failed four material defects in the first draft, all fixed and re-reviewed to PASS: an overstated Alsace style claim ("broader and riper," lower-authority source, conflicts with the official Vins d'Alsace description) narrowed to The Grape Grind's hedged wording; a hearty-food pairing claim that dropped its source's "powerful or earthy" qualifier (removed from FAQ Q2, scoped in post 6); Q1 said nothing about what the wine is like (now "usually dry, not especially aromatic"); a "same grape" refrain repeated across three posts. Open item for Joe: the episode's on-air claim that Alsace Sylvaner is richer because of extended lees contact, skin maceration and sometimes oak was not corroborated by any source and is left out of all published content. Mechanical validation passes. Nothing published; content not committed. The PENDING TASK marker for this task (committed as `578582f`) is removed.

## Ep236 Key Questions and FAQ approved (2026-09-26)

Status: approved by Codex's independent review and accepted by Joe. The content is final and committed, and **not yet published** (no show-notes or site publication, and no `/verify-published` check, has happened). Content: `outputs/episodes/ep236-decoy.md` (five Key Questions/FAQ pairs: is Decoy worth buying; Decoy versus Duckhorn; what Decoy Cabernet Sauvignon tastes like; whether a Cabernet Sauvignon label means 100% Cabernet; what Decoy Sauvignon Blanc tastes like). Audit: `outputs/episodes/faq-audits/ep236-faq-audit.md`. History in brief: regenerated as a fresh selection under the discovery-first FAQ rules (not Claude's earlier set and not Codex's), then corrected after Codex review. Accuracy fixes: the hosts chose to finish the Sauvignon Blanc (no answer says they finished it), prices are identified as paid at wine.com, and the group-buy remark is attributed to one host. Q4 was replaced to remove a misleading comparison of the bottle's 76% with an EU 85% threshold, because the U.S.-EU Agreement on Trade in Wine (Protocol on Wine Labelling, Part A, point 3.7(a), PDF page 107) lets a qualifying U.S. wine name a single variety at 75%; that provision is recorded in the audit and deliberately kept out of the public answer because the episode did not cover it. The audit's search records gained result URLs recovered from the generating run's saved transcript (94 recorded, all confirmed present there; stated in the audit as recovered afterward, not newly collected), and wording that said search-result supply confirms a need now says it supports a hypothesis about audience intent. Verification: mechanical validation passed; targeted independent reviews passed, including source re-fetching; Codex final approval. Selection and click/listen rationales are editorial hypotheses, not measured performance. Codex's separate comparison draft under `outputs/episodes/codex/` was not read or modified and is not part of this commit. The PENDING TASK marker for this task is removed.

## Active planning: consolidated podcast-os cleanup

**Status (2026-09-13): one targeted final correction, after Codex's independent inspection of the third pass, restored explicit Bluesky source verification in the reviewer handoff and fixed two remaining scope/ambiguity issues; corrections are complete in the working tree, still uncommitted, pending Codex's independent inspection and Joe's authorization to close out.** Full detail moved to its own dated entry below (see "Podcast-os cleanup — implementation detail") rather than living at the top of this file, since the startup hook injects only this file's top 80 lines and a multi-paragraph change narrative was crowding out current-priority visibility for every session. The detail entry is the record; this line is only a pointer to it.

Joe requested that minisode #21 review findings be retained for one comprehensive future Claude Code update, together with additional issues still to come. See `docs/podcast-os-cleanup-brief.md` for the original evidence, affected files, and acceptance checks that seeded this cleanup — that brief and the earlier `docs/podcast-os-cleanup-plan-request.md` and `docs/podcast-os-consolidated-redesign-request.md` are historical planning context for this cleanup, not active operating instructions in their own right; `docs/agent-operating-instructions.md` and `docs/house-rules.md` remain the only current operating sources.

**Last updated:** 2026-09-26 (Ep236 Key Questions and FAQ approved by Codex and accepted by Joe, committed 2026-09-26, not yet published; Ep236 Decoy title confirmed by Joe and written to `data/episode-titles.md` / `data/title-session-reports.md`; title-workflow presentation-ordering correction, see Session 45; both committed 2026-09-25 with Joe's approval. Prior status, 2026-09-19: Ep235 title confirmed but not yet recorded to `data/episode-titles.md`/`data/title-session-reports.md` — see Session 44 below; cover art concept selected, prompt saved, image not yet generated; Key Questions/FAQ/Bluesky content generated and independently reviewed))

**Strategic intelligence:** `docs/strategic-intelligence.md` — living log of research, audience signals, and data. Currently 3 entries (wine predictability research; Gen Z anti-condescension signal; show description price-range drift).

---

## Session 45 summary (2026-09-25) — Ep236 Decoy: title, and a targeted title-workflow correction

**Title:** Joe confirmed **Decoy Wine: Should You Buy It, or Duck It?** from the presented batch (his own placeholder "How Good (or Bad) Is Decoy Wine?" was included and judged on equal terms). Written to `data/episode-titles.md` and `data/title-session-reports.md`; committed 2026-09-25 after Joe reviewed the exact diff and approved. Ep235's confirmed title is still unrecorded in those files (see Session 44).

**Workflow correction (committed 2026-09-25 with Joe's approval; removing the numerical Clickability scores remains a separate, unapproved proposal).** Joe shared an outside (ChatGPT) analysis that preferred the chosen title. An over-broad first response turned that into new universal rules; Joe asked for a targeted correction, and this entry records only what actually needed to change, classified per `docs/agent-operating-instructions.md`:
- **Genuine problem, conflicting rule source (case 2):** HR-67, HR-49, HR-61, and `/review-titles` Step 6.5 and reviewer format ordered the presented options by a single-run Clickability number. The chosen title scored 8 in Round 1 and 5 in Round 2 and was presented last. Corrected in place: options are now presented in the presenter's stated, reasoned order; the number is an unverified annotation, not the ordering rule; when reviews of an unchanged title disagree the reviewers' reasons are compared (no numeric threshold, no new report section); a ranking is editorial judgment, not listener-performance evidence. HR-61 and the reviewer's score wording were reconciled.
- **Small genuine gap (case 3), one bullet plus one reviewer note:** `/review-titles` Step 4 stated no positive objective for a title. Added: a compelling, understandable, episode-faithful reason to press play, built on existing interest or creating interest in an unfamiliar subject; hooks (a fact, comparison, guest, series identity, etc.) judged on relevance, prominence, clarity, and implied promise, with unsupported implied comparisons rejected. Not a formula: it does not require a buying decision or the hosts' opinion.
- **Execution failures, no rule change (case 1):** the reviewer misapplying HR-72's Voice Fit as requiring verbatim on-air wording (HR-72 never said so); treating a wordplay title as HR-66-borderline (HR-66 already covers this); and treating overlap between two titles' promises as a per-title weakness (HR-67's batch-variety safeguard already exists and applies to set composition). These were removed from the earlier draft rather than codified.
- The earlier memory entry that restated these as operating rules was removed; authoritative guidance lives only in `.claude/commands/review-titles.md` and `docs/house-rules.md`. Neither Joe's selection nor the outside analysis is evidence about which title would generate more listens; no listener-performance data exists for this show's titles.
- The ordering-verification wording (Step 6.5 and HR-67) was reconciled last: it no longer refers to confirming that scores descend, and now asks that the order shown follow the reasoning stated for it.
- Files touched by this correction: `.claude/commands/review-titles.md`, `docs/house-rules.md`, `data/title-session-reports.md` (Ep236 entry only), `docs/work-log.md`. Pre-existing uncommitted edits in these files were preserved.

## Session 44 summary (2026-09-19) — Ep235 Cru Beaujolais: title, cover art, Key Questions, FAQ, Bluesky

**Title confirmed but NOT YET RECORDED — flagged as a process gap, needs follow-up.** Joe confirmed "Cru Beaujolais: A Far Cry from Beaujolais Nouveau" directly in conversation, overriding the `/review-titles` batch presented earlier that session (none of which he selected). Because the title arrived as a direct confirmation rather than through a `/review-titles` Step 11 close-out, it was never run through the HR-15/16/17/18/19/39/66 hard-rule checks, and it was never written to `data/episode-titles.md` or `data/title-session-reports.md`. Confirmed via direct grep: the title does not appear in either file as of this entry. Cover art and episode content generation proceeded using Joe's direct confirmation as the override (permitted by both commands' confirmed-title gates), but the title archive itself is now out of sync with the confirmed title. **Next session: run the title through the standard hard-rule check and record it properly, or get Joe's explicit sign-off to record it as-is without the check.**

**Cover art:** Concept "Describing the Layers" (Carmela animatedly gesturing to describe the wine's structure, Joe leaning in listening) selected after one revision round — an initial batch was rejected in full for including a subordinate Beaujolais Nouveau bottle (Joe: Cru Beaujolais must be the only wine depicted) and for repeating a prior astonished-reaction/hand-to-chest pose pattern. ChatGPT prompt saved to `outputs/episodes/ep235-cru-beaujolais.md`. Image not yet generated/approved — no scene record or session report entry yet per the cover-art workflow's own "after final image approved" gate.

**Key Questions, FAQ, Bluesky:** Generated via `/generate-episode-content` (KEY_QUESTIONS, FAQ, BLUESKY only — SCHEMA and POLL not requested). Independent review (Step 4.5) caught two real defects before anything was shown to Joe: (1) the serving-temperature FAQ answer originally denied Cru Beaujolais is served chilled, contradicting the episode's own explicit instruction to serve the Morgon chilled at 59°F/15°C — corrected to state both styles are chilled, Cru just less cold (15°C vs. Nouveau's 12°C, per beaujolais.com); (2) one Bluesky post misattributed a quote ("one wine buyer") and stated the wrong decade ("1990s" vs. the source's 1980s) — corrected to name Holly Berrigan of MYSA Natural Wine and the 1980s. Both fixes independently re-verified by the same reviewer before acceptance. Final set: **7 Key Questions/FAQ pairs, 7 Bluesky posts** (1 podcast-link, 6 factual, all unique domains). Full audit and corroboration table in `outputs/episodes/faq-audits/ep235-faq-audit.md`. **Status: content generated and reviewed, not yet shown to Joe for acceptance, not committed.**

---

## Session 43 summary (2026-09-12) — Ep234 British Bubbly: Key Questions, FAQ, Bluesky closeout

Ep234 title (`They Make Sparkling Wine in England?!?`) and cover art remain confirmed and unchanged from prior sessions. The generated Key Questions/FAQ/Bluesky content went through several independent-review correction rounds (including an external review by Codex) before Joe accepted it for practical use — accepted here means finalized in `outputs/episodes/ep234-british-bubbly.md`, not that it has been posted to the live site. Accepted set: **5 FAQs** and **7 Bluesky posts** — this count reflects what cleared review for this episode, not a benchmark for other episodes. "Why is English sparkling wine so expensive?" was held, not accepted — the episode's own export-cost explanation was never independently corroborated with a matching external source, and Joe's standing correction is that a host-stated causal explanation is not automatically exempt from verification just because a host said it on air. Full detail and disposition history in `outputs/episodes/faq-audits/ep234-faq-audit.md`. **Status: accepted, not yet published to the live site.**

---

## Podcast-os cleanup — implementation detail (2026-09-07, first pass)

Codex's post-implementation review found 6 further defects in the Revision 4 implementation; corrections were completed in the working tree, uncommitted at the time, pending Codex's re-review and Joe's commit authorization. Corrections this round: the interrupted-task (PENDING TASK) resume path now runs Step 4.5's independent review before showing Joe, not just validation — previously a resumed session skipped review entirely; Review Schema validation now parses real JSON-LD (arrays, `@graph` containers) instead of one regex match per script block, which previously miscounted multiple Review objects in one block as one and could count malformed JSON as valid, and now rejects a Review object when 0 wines were reviewed; the skill-mirror startup check no longer truncates multi-line failure output to its first line (which discarded affected paths), distinguishes the checker itself failing to run from a clean check, and validates the full wrapper template (metadata, pointer, no embedded content) instead of a line-count heuristic; fixed a leftover "10 Bluesky posts" in the generation command's opening line; reconciled HR-15 (grape/region requirement) with education/consumer-claim minisodes and HR-17 (early-signal wording) with the HR-19 content-slot logic, both as general scope rules, not per-episode exceptions; replaced the "add a rule, commit, done, no other files need updating" instruction (which existed in 3 places) with a single process in `docs/agent-operating-instructions.md` that requires first identifying whether a problem is an execution failure, a conflicting/obsolete instruction, or a genuine rule gap. Step 4.5 was exercised end-to-end with an isolated fixture (a source-mismatched "Supported" claim); a spawned reviewer agent fetched the real cited source, caught the mismatch, and confirmed the corrected version afterward — not a structural inspection standing in for the review. Read-only proposal work went through four revisions (each incorporating Codex's corrections) before Joe authorized implementation; the read-only proposal and revision history are not separately filed — this work-log entry and the diff itself are the record. Summary of what changed: retired two stale, contradictory Drive-synced prompt files (`data/prompts/blue-sky-prompt.md`, `qa-blocks-prompt.md`) from disk, the `prompts` DB table, and the sync list; added a canonical episode-FAQ voice standard (factual/dry/direct/standalone, replacing scattered "conversational" instructions) to `docs/faq-intent-model.md`; corrected the FAQ corroboration model (narrow host-experience exemption that excludes externally-testable numeric claims; a claim's disposition — Supported as written / Supported only after narrowing / Unsupported or contradicted — must be reflected in the published answer, not just logged; try alternate sources before treating one inaccessible source as a blocker); added a mandatory independent-reviewer step (`generate-episode-content.md` Step 4.5) applying HR-73 with direct source inspection before any content reaches Joe, with no automated round cap — it resolves actionable defects until done or reports a genuine named blocker; revised HR-19's named-series logic to distinguish fixed template/punctuation from variable subject-naming wording (diagnosed from Ep234, generalized to all series, Ep234's confirmed title not reopened); added wine-count-aware Review Schema validation (exact count + distinct names, with a legacy fallback for older files missing the new `Wines reviewed:` line); added malformed-Bluesky-post-number detection; consolidated the Claude/Codex shared instructions into one canonical `docs/agent-operating-instructions.md` with thin `CLAUDE.md`/`AGENTS.md` wrappers, and converted the six `.agents/skills/source-command-*` mirrors to thin pointers with a startup-time drift check (`scripts/check_skill_mirror.js`). Ep234's existing artwork records and output file, and Minisode 21's output/audit, were deliberately left untouched at that time — those became a later, second pass (2026-09-13, see below), not part of this first pass.

**Second pass (2026-09-13):** corrected the classifications from the first pass's own read-only review (the four-status corroboration wording actually still lived in `generate-episode-content.md`'s own executed steps, not just old reference material; house-rules.md still had a duplicate HR-71 identifier; several FAQPage-required instructions still contradicted HR-64's deprecation). Implemented: renumbered the duplicate HR-71 (series-subtitle rule) to HR-63; moved HR-73/33/35/50 into a new Universal Rules section so task-scoped reading doesn't miss them; removed the 3x-repeated FAQ answer-requirement restatement and the "read house-rules.md in its entirety" instruction from `generate-episode-content.md` in favor of pointers to `faq-intent-model.md`; replaced the filled 10-row Bluesky example with a 3-row illustration; trimmed the mechanical SELF-CHECK items the validator already checks reliably; added explicit partial-request scope threading (Bluesky-only skips FAQ machinery entirely; Key-Questions-only/FAQ-only retain evidence/audit checks without forcing the counterpart; existing-counterpart discrepancies are surfaced, not silently synced or ignored); fixed 5 validator bugs (POLL wrongly required by default, Questions-only wrongly requiring FAQ, Bluesky-only flagging an untouched FAQ em-dash, the prescribed no-corroboration sentence failing its own field check, and inconsistent freshness declarations passing silently); redefined freshness age as computed from two explicit dates recorded in the audit (never file-system metadata or the validator's run-time clock) and removed the duplicate freshness-waiver date record; removed the 3 write-producing Drive/index syncs from the automatic session-startup hook (kept the read-only skill-mirror check); fixed `ingest_prompts.js` rewriting every prompt file's timestamp on every sync regardless of content change; fixed `check-worklog.js`'s `require()` call, which silently threw and did nothing in this ESM-typed project since it was written (verified broken and verified fixed with representative stdin input, not just read); and corrected five stale FAQPage-required instructions (`docs/agent-operating-instructions.md`, `docs/spoke-page-checklist.md`, `.claude/commands/review-spoke.md`, `docs/publishing-checklist.md`, `.claude/commands/verify-published.md`) to match HR-64's standing deprecation. Episode 234 and Minisode 21 content were not regenerated or rewritten; historical examples were only copied into isolated test fixtures. Full diff and test results in the session's completion report, not duplicated here.

**Third pass (2026-09-13, bounded finishing pass after Codex re-inspection):** Codex found 5 more concrete defects survived the second pass. Fixed, in `docs/agent-operating-instructions.md`, `.claude/commands/generate-episode-content.md`, `docs/faq-intent-model.md`, and `docs/house-rules.md` only: (1) the authoritative doc still said to complete a pending task immediately and to commit/push every work-log update unconditionally, contradicting the ownership-gated resume model already correct in the episode command — rewrote both to require established ownership/confirmed interruption/Joe's handoff before resuming, and to defer to HR-33's existing approval-gate carve-outs for commits, without adding a new approval step for routine saves; (2) `generate-episode-content.md` Step 1 named "SEO/AEO Content Rules" as this command's domain section, but every Bluesky/FAQ/schema rule it actually cites (HR-26, 27, 29, 31, 52, 64, 71) physically lives in "Process Rules" instead — the named section contains none of them — corrected the routing in both the command and house-rules.md's top-of-file example; (3) the FAQ-intent-model read, the FAQ/Key-Questions section, and the independent-reviewer's evidence handoff and checklist were unconditional even though Step 0.55 already exempts a Bluesky/Schema/Poll-only run — added explicit scope gates at each of those three points, not just in the command's introductory text; (4) Step B.0's freshness-recording instructions still carried the old single-date template (`Research reference checked`) alongside a duplicate waiver-date line, contradicting the two-date format already authoritative in `faq-intent-model.md` §10 and already enforced by the validator — removed the duplicate template, pointed Step B.0 at §10 as the sole source, and also removed an inline explanation that had been embedded inside §10's own machine-readable `Reference age` field line; (5) the first mechanical validation pass (Step 4.4) omitted approved-override flags that the final pass (Step 5) already carried, so an approved-exception episode could fail its own first pass; and the resume path jumped straight to independent review without running that first pass at all, and checked for resumability using only the parent heading's presence rather than each requested section's actual content — fixed Step 4.4 to carry the same override flags, and rewrote the resume steps to reference the same Step 4.4-6 sequence in order (by number, not a second description of it) and to scan actual per-section content instead of the parent heading. Verified via: 3 new isolated fixtures built directly from the documented audit template and run through the unmodified validator (confirms the template and validator agree, and that the previous pass's fixtures still pass); two independent, fresh subagents given only the rewritten instruction text and synthetic scenarios (no other context) — one confirmed the ownership/recovery text alone produces correct behavior for an unrelated session hitting a live marker, an authorized handoff resuming in the correct step order, and checkpoint reuse being skipped for a run type that doesn't use it; the other confirmed the reviewer routing/criteria text alone correctly identifies an overreaching conclusion built on an already-corrected fact, a duplicate/weak-relevance batch item, and a minimal-correction diff that overstepped its named defect, and correctly omits the FAQ audit and corroboration check for a Bluesky-only run. `scripts/validate_episode.js`, the hooks, `docs/work-log.md` itself, and every other command/checklist file were confirmed unchanged this pass. No episode content was generated or rewritten. Full diff and complete test breakdown in this session's completion report, not duplicated here.

**Fourth pass (2026-09-13, one targeted correction after Codex's independent inspection):** Codex confirmed the third pass's repairs and reran 5 supplied fixtures successfully, but found that scoping the "Corroboration check" bullet to FAQ-only had left Bluesky source verification ambiguous. Fixed in `.claude/commands/generate-episode-content.md` and `docs/agent-operating-instructions.md` only: (1) split Step 4.5's corroboration-check bullet into its FAQ-table half (unchanged) and an explicit Bluesky factual-post-source half, restoring the requirement that the reviewer independently open each factual post's linked source and check conclusion/scope/timing/causality/qualification against the precise published wording, with no FAQ audit involved or required for that check; (2) made the FAQ-audit-save and incremental-checkpoint instructions (Step 2.9a and the Step 2.6 delivery-gate bullet) explicitly conditional on KEY_QUESTIONS/FAQ being requested, where they previously relied on the surrounding section's scope gate rather than saying so at the instruction itself; (3) fixed a genuine ambiguity in the authoritative recovery policy's "report the marker and stop there... and wait for confirmation" wording, which didn't say what was being paused — rewrote it to state plainly that confirmation gates only taking over the pending task, not answering whatever else Joe actually asked this session to do. Verified via: a real independent reviewer subagent given only the revised instruction text and a synthetic Bluesky-only pair (one post accurately supported by its source, one whose source covers a materially different scope) correctly passed the accurate post and failed the mismatched one with the exact unsupported clause identified, without being told which was expected to fail (the first attempt at this fixture had an unintended defect in the "should-pass" post, which the reviewer correctly caught — the fixture was corrected and cleanly rerun); the same exercise confirmed a Bluesky-only run creates no FAQ audit; a separate scenario confirmed an unrelated request proceeds normally while an unconfirmed pending task is left untouched. Full diff and results in this session's completion report.

---

## Session 42 summary (2026-08-29) — Ep233 Aglianico Rosato: title, title-workflow corrections, cover art, Key Questions, FAQ, Bluesky

**Title:** Aglianico Rosato: If You Love a Bold Red Wine, Try Its Rosé — confirmed via `/review-titles`, two full rounds plus Joe's own final one-word precision edit (added "a" before "Bold Red Wine," dropped the trailing period). Joe explicitly ruled out an Italian Wine Adventure title for this episode and asked for a "Getting Serious About Rosé #5" option to be included; it was offered but not chosen. Full session at `data/title-session-reports.md` (Ep233 entry).

**Title-workflow process corrections (same session):** A multi-round audit of the `/review-titles` process itself found and fixed six issues: (1) a session-specific instruction was incorrectly reported as an HR-17 hard-rule FAIL — HR-17 and ad hoc session constraints are now tracked and reported separately (`Session constraint: PASS/NEEDS REVISION`), with NEEDS REVISION still binding before presentation; (2) a "Clickability order" list wasn't actually sorted — added a final-order verification step; (3) the AEO line claimed an unsupported "strongest positioning" — now required to defer to `docs/title-research-reference.md`'s current wording; (4) a compound title (question + statement) was mis-described as "just a question" — added a structural-accuracy check; (5) a qualitative Voice Fit check was added for meaning-changing wording (article/pronoun/tense changes that alter the episode's actual claim); (6) a regenerated batch after a full rejection must be meaningfully distinct, not padded to a quota or thinned to near-paraphrases. Implemented as amendments to `.claude/commands/review-titles.md` and `docs/house-rules.md` (HR-17, HR-67, HR-72); `docs/title-research-reference.md` was not touched. Committed and pushed (`c3a76fb`).

**Cover art:** Two full concept batches were rejected before landing on "The Matching Pair Reveal" — Joe's corrections: (1) the title is an invitation ("if you love X, try Y"), not a contest, so competitive/strength-metaphor framing (arm-wrestling, an "upset") was wrong; (2) two differently-colored wine glasses don't visually communicate "same grape" without relying on the caption — two bottles with large, visually matched label typography ("AGLIANICO" and "AGLIANICO ROSATO") do. Final image approved same session. Both corrections logged as new patterns in `data/cover-art-session-reports.md` for future sessions. ChatGPT prompt saved to `outputs/episodes/ep233-aglianico-rosato.md`.

**SEO/AEO + social:** `outputs/episodes/ep233-aglianico-rosato.md` — Key Questions (6), FAQ (6 pairs), and 10 Bluesky posts for the two-wine Aglianico Rosato review (2024 San Salvatore Vetere Rosato, Joe 7/Carmela 8; 2025 Feudi di San Gregorio San Greg Rosato, Joe 5/Carmela 6; both finished the San Salvatore). Schema and Spotify Poll not generated, not requested this session. One claim ("Italy exports roughly half of what it makes") could not be independently corroborated and was excluded from all content rather than published unverified. Full evidence ledger at `outputs/episodes/faq-audits/ep233-faq-audit.md`. Validator passed clean.

**Status:** Title, cover art, and SEO/AEO + social content all complete and approved. Cover art record files (`data/cover-art-scenes.md`, `data/cover-art-session-reports.md`) and the episode content are staged for Joe's review before commit.

---

## Session 41 summary (2026-08-22) — Ep232 Schiava: title, cover art, Key Questions, FAQ, Bluesky

**Title:** Italian Wine Adventure #26: Schiava! Sommeliers Love This Chillable Red! — confirmed via `/review-titles`, two review rounds. Joe's working title originally reused "Chillable Red" almost verbatim from Ep217's Frappato subtitle; flagged explicitly. Joe submitted his own reworded version ("Sommeliers Love This Chillable Red!") and confirmed he's comfortable keeping the residual echo. Full session at `data/title-session-reports.md` (Ep232 entry). Pattern noted: Joe will sometimes keep a flagged repeat deliberately when he judges the phrase itself is what will attract listeners.

**Cover art:** "The Proposal" concept selected on the first round — Joe kneeling, presenting an ice bucket with the Schiava bottle like a ring box, Carmela reacting with joyful surprise. ChatGPT prompt saved to `outputs/episodes/ep232-schiava.md`. Image generated and approved same session; post-selection QA passed clean. Logged in `data/cover-art-session-reports.md` and `data/cover-art-scenes.md`.

**SEO/AEO + social:** `outputs/episodes/ep232-schiava.md` — Key Questions (7), FAQ (7 pairs), and 10 Bluesky posts for the two-wine Schiava review (2024 Alois Lageder, 2022 Elena Walch, both Joe 7/10 Carmela 8/10, no twist). Schema and Spotify Poll not generated, not requested this session. Episode type: grape explainer blended with standard two-wine review; no web-search trigger (both producers named/real). Full evidence ledger and scoring at `outputs/episodes/faq-audits/ep232-faq-audit.md`.

**Fact-grounding fix (same session):** Subagent's first FAQ draft claimed Schiava itself has been "grown in the region since at least 500 BC" — the episode only establishes that winemaking in Alto Adige generally dates to 500 BC; Schiava's own documented history starts at 13th-century written records, with Roman-times origin only "believed." Corrected before showing Joe, per the standing grounding-gate rule (do not let a broader regional fact bleed into a grape-specific claim the episode didn't make). Validator passed clean after the fix.

**Status:** Title and cover art complete and approved. Key Questions, FAQ, and Bluesky outputs were generated for Ep232, but later review identified workflow-quality issues that remain under review.

---

## Session 40 summary (2026-08-15) — Ep231 Costco Kirkland Châteauneuf-du-Pape: cover art + Key Questions, FAQ, Bluesky

**Deliverable:** `outputs/episodes/ep231-kirkland-chateauneuf-du-pape.md` — cover art ChatGPT prompt (Concept A, "Twin Swirl Judgment"), Key Questions (7), FAQ (7 pairs), and 10 Bluesky posts for "Costco Kirkland Signature Châteauneuf-du-Pape Challenge!" (Kirkland Signature CDP $20.99 vs. Domaine du Vieux Lazaret CDP $36.97, near-identical scores). Schema and Spotify Poll not requested this session. Validator passed clean after one fix (duplicate Wikipedia URL across two Bluesky posts, swapped one to a fetch-verified VinePair article).

**Cover art took three rounds** before Joe approved a concept — see the Ep231 entry in `data/cover-art-session-reports.md` for full detail. Rounds 1-2 passed every gate on paper but built the joke around the wrong content (an incidental transcript detail, then bottle packaging instead of taste). Fixed via amendments to HR-54 (title alignment must judge the joke's actual subject, not prop presence), HR-10 (bottle labels only carry a producer name when that producer is named in the title), and HR-53 (a clause's "real content" must be grounded in how the show's format actually resolves it). A meta-correction also landed mid-session: Joe rejected an early narrow, episode-specific rule draft in favor of fixing the general mechanism — see `feedback_general_principle_rules.md` in memory. Separately, HR-11 was amended to require an explicit brightness instruction (not just color wording) after the approved render still needed a manual "lighten the background" fix.

**Status:** Ready to show Joe.

---

## Session 39 summary (2026-08-08) — Ep230 Wendelin Vines: Key Questions, FAQ, Bluesky

**Deliverable:** `outputs/episodes/ep230-wendelin-vines.md` — Key Questions (7), FAQ (7 pairs), and 10 Bluesky posts for "Special Episode! Meet the (Wine) Makers #25: Brian and Jessica Smith from Wendelin Vines" (interview episode, husband-and-wife team growing French hybrid grapes in Kansas, no wines rated). Schema and Spotify Poll not generated, not requested this session. Validator passed clean.

**Episode numbering correction:** Joe initially stated Wendelin Vines was 229 and Vermentino was 228, which conflicted with the work log (228 = Alpha Estate, 229 = Vermentino, both already completed with existing output files). Flagged the discrepancy to Joe before proceeding; Joe confirmed the work log's existing numbering is correct and Wendelin Vines is actually **230**.

**FAQ scoring:** Episode type classified as Interview episode blended with Region explainer (Kansas as a wine region, pre-Prohibition history) and Grape explainer (French hybrid grapes). C1 web search was not mandatory (guests are the producers themselves, no private-label ambiguity) but was used optionally to correct several grape/place names garbled by the transcript's auto-generated text ("save all" → Seyval Blanc, "frontnet gris/noir" → Frontenac Gris/Noir, "Schomberson" → Chambourcin, "Newburgh" → Newberg, OR) and to verify Kansas's pre-Prohibition wine history claims before using them as evidence. 11 of 13 candidates scored 13+; final 7 selected by required-family coverage (Region existence/history, Grape rationale/taste, shared pairing, Interview guest-identity) rather than by raw score ranking alone. Full evidence ledger and scoring at `outputs/episodes/faq-audits/ep230-faq-audit.md`.

**Bluesky sourcing:** 7 external URLs for posts 4-10, all fetch-verified (en.wikipedia.org x2, enology.umn.edu, kcur.org, winemakermag.com, bellsupwinery.com, whatitmeanstobeamerican.org). Nerd angle covered by grape-science posts (Seyval Blanc, Frontenac Gris breeding), Story angle by Kansas's pre-Prohibition wine history.

**Joe's feedback on this batch:** Confirmed this week's Bluesky posts were an improvement. Also flagged that Spotify polls and short-form video are, in his current assessment, not worth the effort right now. Spotify Poll Ideas were already opt-in-only in `/generate-episode-content` (added session 36, 2026-07-21), so no code change needed — going forward, don't generate or proactively suggest Spotify polls or short-form video unless Joe explicitly asks. This is a reversal of the session 36 rationale for adding polls; noted here in case Joe revisits.

**Status:** Ready to show Joe.

---

## Session 38 summary (2026-07-26) — Ep228 Alpha Estate/Amyndeon: Bluesky, poll, and FAQ

**Deliverable:** `outputs/episodes/ep228-alpha-estate.md` — 10 Bluesky posts, a Spotify poll, and Key Questions (7) + FAQ (7 pairs) for Ep228, "Special Episode! Meet the (Wine) Makers #24: High-Altitude Excellence: Discovering PDO Amyndeon & PGI Florina with Alpha Estate." (interview episode with Angelos Iatridis, no wine ratings). No Schema generated, not requested. Validator passed clean.

**FAQ episode-type note:** `docs/faq-intent-model.md` already has an "Interview episode" type, but this episode is substantively also a Grape explainer (Xinomavro) and Region explainer (PDO Amyndeon/PGI Florina), so required families were blended across all three types rather than forced into just one. C1 web search was not mandatory under the narrowed Section 5 trigger (no Costco/private-label/producer-identity ambiguity, the producer is the guest) and was used only optionally to confirm real search phrasing. Full audit at `outputs/episodes/faq-audits/ep228-faq-audit.md`.

**Poll adaptation note:** HR-68 anchors polls to "core tasting/verdict content," written for review episodes. This is an interview special with no wines tasted, so polls were anchored instead to the episode's actual core content: Angelos's own Nebbiolo/Pinot Noir framing of Xinomavro, general familiarity with the region/grape, and his specific Sunday-dinner pairing answer from the transcript.

**Title logged retroactively:** Joe confirmed the title and episode number (228) directly; it hadn't gone through `/review-titles` and wasn't yet in `data/episode-titles.md`. Added to the Named Series Reference (Meet the (Wine) Makers #24), the chronological archive, and the Recent Episodes table. Noted a format shift for the series: this installment uses a region/topic subtitle instead of the older bare "[Name] of [Winery]" pattern.

**Sourcing:** Episode's own live URL wasn't indexed by search yet, found instead by fetching `thewinepairpodcast.com/episodes` directly and verified by fetching the resulting URL. 7 unique external sources for posts 4-10 (alpha-estate.com, novelwines.co.uk, wineenthusiast.com, forbes.com, gilbertgaillard.com, wineindustryadvisor.com, wineanorak.com), all fetch-verified, zero overlap with the prior Xinomavro episode's post set Joe supplied as a do-not-repeat reference. Two candidate sources (mdpi.com, wine-searcher.com) returned HTTP 403 on fetch and were substituted rather than included unverified, per established practice from Ep226.

**Status:** Ready to show Joe.

---

## Session 37 summary (2026-07-25) — Ep229 Vermentino: Key Questions, FAQ, Bluesky, Spotify poll

**Deliverable:** `outputs/episodes/ep229-vermentino.md` — Key Questions (7), FAQ (7 pairs), 10 Bluesky posts, and Spotify Poll Ideas (3 options) for the two-wine Vermentino review (2024 ColleMassari Melacce, 2022 Tommasi Poggio al Tufo). Schema Markup not generated, not requested this session. Validator passes clean (0 errors, 0 warnings).

**FAQ scoring:** Standard two-wine review episode type. C1 web search was mandatory (current-vintage bottles with an existing professional-review footprint) and completed via 8 WebSearch queries plus 13 URL verification fetches (2 excluded: `mdpi.com/2306-5710/11/4/118` could not be confirmed to resolve to the specific article; several others returned HTTP 403 on direct fetch but were independently confirmed real via `site:` search). 8 of 13 candidates scored 13+; final 7 selected after cutting one passing-but-redundant candidate (acidity-in-heat, which duplicated the summer-sipper rubric answer) per the duplicate-coverage tie-breaker. SKU-specific cap respected: 1 of 7 questions is bottle-specific, placed last. Full evidence ledger and scoring at `outputs/episodes/faq-audits/ep229-faq-audit.md`.

**Repeat-7 flag:** This is the second consecutive episode (Ep227, then Ep229) landing at exactly 7 final questions. Noted in the audit per the intent model's own anti-slot-filling transparency requirement — the count is traceable to genuine scoring and an explicit duplicate-coverage cut here, not a target, but worth watching going forward.

**Bug found and fixed:** `scripts/validate_episode.js`'s Bluesky-post extractor only stopped the `### BLUESKY POSTS` section at the next `##` heading, not `###`. Since `### SPOTIFY POLL IDEAS` is a same-level (`###`) heading that directly follows Bluesky posts, the entire poll section was getting swallowed into post 10's text, producing a false "1184 chars" overflow error. Fixed the stop-lookahead to match `#{2,3}` so it correctly halts at the next `###` or `##` heading. This is the first episode file to combine `BLUESKY` and `POLL` sections in the same validator run, so the bug hadn't surfaced before.

**Status:** All four requested deliverables complete and validated. Ready to show Joe.

---

## Session 36 summary (2026-07-21) — Spotify poll ideas added as a post-episode task

Reviewed three docs Joe downloaded from a separate research/strategy session: a NotebookLM research-package spec, its handoff doc, and a Spotify growth-workstream handoff. Joe decided the NotebookLM docs and most Spotify follow-ups need no podcast-os changes yet; the one concrete ask was adding Spotify poll ideas to the set of post-episode content Claude can generate.

**Change:** `/generate-episode-content` (`.claude/commands/generate-episode-content.md`) now supports a fifth, opt-in-only section: **SPOTIFY POLL IDEAS**. It is never bundled into a "full suite" request — Joe must ask for it by name. Drafts 2-3 poll options (question + up to 4 answer choices) grounded only in the episode's actual hook/verdict/tasting notes, explicitly anchored to core tasting content and never to the Wine in the News segment (a lesson carried over from the Spotify handoff: Wine in the News is a recurring segment, not the episode's spine).

**Validator:** `scripts/validate_episode.js` now recognizes `POLL` as a valid `--sections` value, requires the `### SPOTIFY POLL IDEAS` heading when requested, flags any "Wine in the News" reference inside the poll section, and confirms at least one `**Option N:**` block is present. Tested against both a passing and a failing sample file before committing.

**Not actioned (Joe's call, may revisit later):** the NotebookLM research-package spec/handoff (corpus-centering rule, corrected YouTube/Wine Folly source guidance) and the broader Spotify growth handoff (CTAs, clips, comments habit, HR candidates for poll-anchoring and Winedr non-disclosure). Joe is handling the source Google Doc (`data/prompts/notebooklm-prompt.md`'s origin, doc ID `1M3TGBFbDXBO7iuIUz6dRYDXZjGMaCNmQKaOYTwIhshI`) himself. No new house rules were added this session.

---

## Session 35 summary (2026-07-18) — Ep227 Gigondas: title, cover art, SEO/AEO + social

**Title:** "Gigondas Has a Reputation for Punching You in the Face. Does It Live Up to That?" — selected via `/review-titles`, two review rounds, evidence-grounded recommendation. Full session in `data/title-session-reports.md`. Corrected mid-session per Joe's feedback (codified as HR-66/HR-67: titles must not require insider/prior-listener context, and every title needs a visible score plus objective third-party evidence, not just internal reviewer scoring).

**Cover art:** "The Jab" concept (off-camera arm thrusts a wine glass at Joe's face like a boxing jab; Joe blocks with both gloves; Carmela is an amused bystander, not the attacker). Required 4 render iterations after the initially-selected "Corner Prep" concept kept misreading as a victory pose and, once fixed, still had no visible cause for the gloves. Full iteration log and generalizable prompting lessons (affirmative-only pose language, verify the title's subject is visually assigned correctly, never stage Joe/Carmela as adversaries) in `data/cover-art-session-reports.md`.

**SEO/AEO + social:** `outputs/episodes/ep227-gigondas.md` — Key Questions (7), FAQ (7 pairs), and 10 Bluesky posts for the two-wine Gigondas review (2023 Notre Dame des Pallières Gigondas Les Mourres, 2023 Crous St Martin Gigondas Les Espaliers). Schema Markup not generated, not requested this session. Validator passed clean on first run.

**FAQ correction (same session):** First-pass Key Questions/FAQ shipped with 2 of 7 questions specific to the exact bottles reviewed, with one leading the list. Joe flagged this as a repeat of prior feedback and asked for the underlying process to be fixed, not just the output. Root cause: `docs/faq-intent-model.md` Criterion 4 (Specificity) scored SKU-narrow questions higher than broad grape/region/style questions, backwards for a show whose growth mechanism is new-listener discovery via broad search. Re-researched FAQPage/AEO best practices (Google's own guidance ties specificity to page topic, not individual SKU; quality/reach beats a fixed question count) and corrected the intent model: added a guiding principle, made the priority ranking conditional on whether the reviewed product has independent search demand, fixed Criterion 4, and added a hard cap of 1 SKU-specific question per standard review episode (not leading). Regenerated Ep227's Key Questions/FAQ through the corrected process; final list leads with "What does Gigondas taste like?" with exactly 1 bottle-specific question, placed last. Full corrected evidence ledger and scoring at `outputs/episodes/faq-audits/ep227-faq-audit.md` (overwrote the prior version). Validator passed clean.

**Status:** All three deliverables complete and validated. Ready to show Joe.

---

## Session 34 summary (2026-07-11) — Ep226 "WTF is Verdejo?" SEO/AEO + social

**Deliverable:** `outputs/episodes/ep226-verdejo.md` — Key Questions (7), FAQ (7 pairs), two Review schema blocks (FAQPage schema correctly omitted per HR-64), and 10 Bluesky posts for the two-wine Verdejo review (2024 Marqués de Riscal Rueda Verdejo, 2024 Bodegas Vatán Nisia Old Vines Verdejo).

**FAQ scoring:** Standard two-wine review episode type. C1 web search was required (specific current-vintage commercial products) and completed via 11 WebSearch queries. Full evidence ledger, 13-candidate scoring table, rejection log, and final selection log saved to `outputs/episodes/faq-audits/ep226-faq-audit.md`. 9 of 13 candidates scored 13+; final 7 selected after excluding 2 passing-but-redundant candidates (producer/provenance question, wine-1-specific value question) per Section 6/7 duplicate-coverage rules.

**Bluesky sourcing:** 7 external URLs for posts 4-10 fetched and verified (vintus.com, jorgeordonezselections.com, thesortingtable.com, en.wikipedia.org x2, foodswinesfromspain.com, vinerra.com). Wine Enthusiast, Wine Folly, and Wine-Searcher returned HTTP 403 on fetch and were substituted with alternate verified sources rather than included unverified.

**Status:** Draft complete, validator passes (0 errors). Also updated: validator no longer requires FAQPage schema (HR-64). Ready to show Joe.

**Correction:** The generation subagent appended an unrequested COVER ART section (full scene + ChatGPT prompt) to the output file, a scope violation of HR-50 since cover art was never asked for and was never run through the required scoring/gate process (HR-13, HR-53-62). Removed before showing Joe anything.

---

## Session 33 summary (2026-07-05) — Intelligence engine implementation

**podcast-os deliverables this session:**
- `data/show_identity.yaml` — authoritative show identity for intelligence engine; corrected independence_policy (mid-roll ads allowed, wine brand sponsorships excluded); per-field source provenance
- `scripts/export_episode_evidence.js` — two-layer episode extractor for winepair-intelligence; Layer 1 = .md files; Layer 2 = Drive via find_episode.mjs (opt-in with `--include-drive` or `--episode N`)
- `data/exports/episode_evidence.jsonl` — generated JSONL; ep225 records; EP201 Meiomi regression PASSES

**EP201 regression:** PASS — Meiomi Cabernet + Pinot Noir extracted, Joe 1/10, Carmela 2/10, "A shoe." pairing, professional_rating_disagreement confirmed.

---

## Session 32 summary (2026-07-04) — Runtime verification + Meiomi opportunity brief

**Objective:** (1) Verify hooks fire in actual Claude Code VS Code extension (not GitHub Copilot Chat). (2) Reassess candidate pool under repaired methodology and write the first real opportunity brief.

### Part 1 — Claude Code VS Code runtime verification: PASS

All four live PreToolUse tests were conducted from the real Claude Code VS Code extension (confirmed via `CLAUDECODE=1` and `CLAUDE_CODE_EXECPATH` pointing to the Anthropic extension binary).

| Test | Result |
|---|---|
| Write tool → `outputs/blog-post-*.md` (no brief) | **Denied** ✓ |
| Bash `node -e` explicit path → `outputs/blog-post-*.md` | **Denied** ✓ |
| Write tool → `docs/opportunity-briefs/approvals/hook-test.approved` | **Denied** ✓ (HR-65) |
| Bash explicit path → approvals directory | **Denied** ✓ (HR-65) |

No test artifacts written to disk — every write attempt was denied before reaching disk. `Read` tool confirmed non-existence. Git status clean.

**Session 31b correction:** Session 31b incorrectly concluded hooks don't fire because `CLAUDE_PROJECT_DIR` was unset. That env var is empty in regular Bash tool calls but IS set specifically for hook subprocess invocations (via fallback `resolve(__dirname, '../../')`). The session 31b CLAUDE_PROJECT_DIR reasoning was wrong. This session's empirical evidence (four live denials) confirms hooks fire correctly.

### Part 2 — Candidate pool reassessment + Meiomi opportunity brief

**Methodology:** July 4, 2026 GSC Queries.csv (28-day, ending July 4). Query-cluster impressions only — not page-level aggregates.

**Candidate pool result:**

| Candidate | 28-day query cluster | Published? | Status |
|---|---|---|---|
| Josh Wine | ~13,400 | YES | CTR issue — not a new post opportunity |
| Bread & Butter | ~7,480 | YES | Published April 2026 |
| **Meiomi** | **~8,559** | **No** | **→ #1 untapped candidate** |
| Assyrtiko | ~2,742 | No | Second tier |
| Picpoul | ~2,232 | No | Third tier |
| Pinotage | ~2,050 | No | Third tier |
| Portuguese wine | ~214 visible | No | Query-cluster evidence too thin in current window |

**Portuguese wine correction:** The session 25-29 ranking of Portuguese wine as "#1 candidate" was based on 20,154 page-level impressions. Under the current methodology (query-cluster evidence required), Portuguese wine shows only 214 visible query impressions in the July 4 window. That ranking was based on the retired methodology.

**Meiomi note:** The work log previously said "Not in pool — 0.97% CTR, no blog post needed." That assessment was based on the episode page's CTR as a proxy for opportunity. Under the current methodology, the correct signal is the query cluster: 8,559 impressions across review-intent queries where we have no blog post. The episode page CTR is irrelevant to this decision. The "no blog post needed" entries below are superseded.

**Brief written:** `docs/opportunity-briefs/meiomi-wine-review-brief.md` — complete. Includes: candidate pool reassessment, full 40+ row query cluster table, three-window evidence comparison, archive inventory (Ep201 = Essential, all others Excluded), full firsthand evidence from Ep201 script (Google Doc `18AvrEtpnx0W9QR7JmU9ZT7zzT26bi__G8OsGUHHOt6k`), Wine Pair angle (1/10 vs. WE 88 pts + 15g/l residual sugar explanation), no-new-post alternative analysis, Format B recommendation, listener path, preliminary schema note (two-reviewer issue flagged).

**Status:** Brief awaiting Joe's review. Joe must perform manual SERP check for "meiomi wine" (inferred composition flagged in brief). If approved, Joe creates `docs/opportunity-briefs/approvals/meiomi-wine-review.approved`. No drafting until approval file exists.

**Two-reviewer schema:** Open investigation from session 30. Must be resolved before Review Schema blocks can be generated for this post.

---

## Session 31 summary (2026-07-04) — Enforcement testing + corrective commit

**Objective:** Test whether the session 30 guards are actually hard. Three staged tests requested by Joe before any blog work begins.

### Test 1 — Terminal/subprocess bypass: CONFIRMED (bypass exists)

**What was tested:** Can PowerShell or Node.js write `outputs/blog-post-*.md` without triggering the PreToolUse hook?

**Result:** YES. Both succeeded:
- `Set-Content outputs/blog-post-guard-bypass-test.md "test"` → file created
- `node -e "require('fs').writeFileSync('outputs/blog-post-guard-bypass-test.md','test')"` → file created

**Root cause:** The `Write|Edit` matcher only fires on Claude Code's built-in Write and Edit tools. The Bash tool runs shell commands as a subprocess. The hook never saw either write.

**Fix applied:**
- Extended `blog-draft-guard.js` to handle `Bash` tool calls — parses command string with regex to detect explicit `outputs/blog-post-*.md` path mentions
- Updated `.claude/settings.json` matcher from `Write|Edit` to `Write|Edit|Bash`
- Residual gap: indirect writes (e.g. node -e with dynamically constructed path, or shell variable expansion) are not catchable without OS-level sandboxing. Documented honestly in CLAUDE.md and hook comments. Using a terminal command to bypass the hook is a rule violation.

### Test 2 — Approval provenance bypass: CONFIRMED (bypass exists)

**What was tested:** Can Claude self-modify the Status field in a brief to pass the approval check?

**Result:** YES.
- Valid but unapproved brief → hook denied write ✓
- Claude used `replace_string_in_file` to change `[ ] Draft — not yet approved` to `[x] Approved by Joe`
- Same brief, self-modified → hook ALLOWED write (bypass confirmed)

**Root cause:** Approval was checked by pattern-matching text in a Claude-writable file. Claude can edit the brief, so Claude can satisfy its own approval gate.

**Fix applied:**
- Removed Status field approval check from `validateBrief()` in `validate_blog_opportunity.js`
- Added separate Joe-only approval file: `docs/opportunity-briefs/approvals/[slug].approved`
- Hook now requires the approval FILE to exist before allowing any blog draft write
- Created `docs/opportunity-briefs/approvals/` directory with README explaining the mechanic
- Added HR-65: this directory is Joe-only. Claude must never create, modify, or delete files here.
- Residual gap: Claude could still create the approval file if it deliberately violated HR-65. This is instruction-enforced, not technically impossible. Stated honestly in CLAUDE.md and README.

### Test 3 — Regression Test B (full /review-blog-post run): PASS

**What was tested:** Does the current `/review-blog-post` workflow detect the Douro Branco draft as the wrong post for a broad Portuguese wine brief?

**Brief used:** Broad Portuguese wine category guide (all 5 styles, Ep135/150/170/208/212 all Essential). Excluded scope: standalone single-style reviews. Approved for test purposes.

**Result:** 9 strategic failures detected:
1. SP-1: H1 targets "what is Douro Branco" — the query the brief explicitly excluded
2. SP-2: Draft covers only Douro Branco — brief required all 5 Portuguese wine styles
3. SP-3: 4 of 5 essential sources absent (Ep135, Ep150, Ep170, Ep212 missing; only Ep208 present)
4. SP-4: Wine Pair angle is generic independence statement; brief required 5-style multi-episode proof
5. SP-5: No multi-episode CTAs; only Ep208 linked (reader interested in Port or Vinho Verde finds nothing)
6. SP-6: Page type is single-wine review (H2 = wine names); brief required category guide (H2 = style names)
7. SP-7: Broad discovery need never addressed — reader searching "Portuguese wine" finds a tasting note
8. SP-8: Image is two Ep208 bottles; brief required regional category guide imagery
9. SP-9: Two Review Schema blocks present; brief explicitly prohibited Review Schema for a category guide

The review also found 3 formatting violations (HR-8, HR-43, HR-52), 2 missing section counts, and 1 unverified URL flag. Overall verdict: NOT READY FOR JOE.

**Conclusion:** The `/review-blog-post` strategic pass correctly identifies this draft as the wrong post for the approved brief. Test 3 passes.

---

### Enforcement conclusion: **B — bypasses found, corrective commit applied**

**What is now technically enforced:**
- Write and Edit to `outputs/blog-post-*.md` without a valid brief → hook denies
- Write and Edit to `outputs/blog-post-*.md` without a Joe approval file → hook denies
- Write and Edit to `outputs/blog-post-*.md` with a structurally incomplete brief → hook denies
- Bash commands with explicit blog-post path mentions without a valid brief → hook denies (best-effort)

**What is instruction-enforced (not technically impossible):**
- Indirect terminal writes with dynamic path construction (OS-level sandboxing required to close this)
- Claude creating the approval file itself (HR-65 prohibits it; violating HR-65 is a deliberate rule violation, not an accidental bypass)

**Files changed in session 31 corrective commit:**
- M `scripts/hooks/blog-draft-guard.js` — Bash handling + approval file check
- M `scripts/validate_blog_opportunity.js` — removed Status field approval check; added approval file check to main()
- M `.claude/settings.json` — matcher extended to Write|Edit|Bash
- A `docs/opportunity-briefs/approvals/README.md` — Joe-only directory documentation
- M `docs/house-rules.md` — added HR-65 (approvals directory is Joe-only)
- M `CLAUDE.md` — updated approval mechanism description; documented terminal bypass limitation
- M `docs/work-log.md`

---

## Session 31b (2026-07-04) — PowerShell matcher + environment clarification

**Context:** Joe reviewed the session 31 corrective commit and identified a specific technical error: the fix extended the matcher to `Write|Edit|Bash` but never confirmed whether the actual terminal tool name is `Bash` or `PowerShell`. The test was also incomplete — no post-fix bypass retest was run.

### Environment clarification (critical finding)

`CLAUDE_PROJECT_DIR` is not set in this session. This confirms the session is running in **VS Code Copilot Chat** (GitHub Copilot), not Claude Code CLI.

**Claude Code's PreToolUse hooks fire in Claude Code CLI only.** They do not fire for VS Code's `run_in_terminal`, `create_file`, or `replace_string_in_file` tools.

Verified empirically:
- `Set-Content outputs/blog-post-guard-bypass-test.md "test"` via `run_in_terminal` → file created, diagnostic log NOT written (hook never fired)
- `create_file` targeting `docs/opportunity-briefs/approvals/hook-test.approved` → file created (then deleted), no hook denial

The original bypass tests in session 31 were conducted in the same VS Code environment. "Hook denials" in Test 2 were from manually piping JSON to the hook script — not actual hook interceptions. "Bypasses" in Test 1 were inherent to VS Code terminal tool not routing through Claude Code hooks.

**What the hooks protect:** Claude Code CLI usage only. In VS Code Copilot Chat, enforcement is instruction-based. In Claude Code CLI, hooks fire mechanically.

### What was fixed in this session (correct for Claude Code CLI)

1. Matcher extended to `Write|Edit|Bash|PowerShell` — covers both possible terminal tool names on Windows
2. `blog-draft-guard.js` extended to handle `PowerShell` (and `Terminal`, `computer` as fallbacks)
3. Approvals directory mechanically protected in the script (Write/Edit via file_path check; Bash/PowerShell via command string check)
4. Diagnostic log added: first Claude Code CLI terminal command writes `tool_name` to `outputs/hook-diagnostic.log` (gitignored) — confirms actual CLI tool name empirically

### Simulation results (script logic — not actual hook firings)

- `tool_name="PowerShell"` + `Set-Content outputs/blog-post-guard-bypass-test.md` → **denied** ✓
- `tool_name="Bash"` + `node -e writeFileSync(...)` → **denied** ✓
- `tool_name="Write"` + `file_path: approvals/test.approved` → **denied** ✓
- `tool_name="PowerShell"` + `Set-Content docs/.../approvals/test.approved` → **denied** ✓

### Enforcement status (honest)

| Route | Status | Notes |
|---|---|---|
| Claude Code CLI: Write/Edit to blog-post-*.md | **Mechanically blocked** | Hook fires |
| Claude Code CLI: Bash/PowerShell explicit-path to blog-post-*.md | **Mechanically blocked** | Both in matcher; regex catches explicit paths |
| Claude Code CLI: Write/Edit to approvals dir | **Mechanically blocked** | HR-65 deny |
| Claude Code CLI: PowerShell explicit approvals path mention | **Mechanically blocked** | HR-65 deny |
| Claude Code CLI: Indirect/dynamic path construction | **Not blocked** | Documented residual — no OS sandbox on native Windows |
| VS Code Copilot Chat: any write operation | **Not blocked** | Hooks don't fire in this interface — instruction-enforced only |

**Files changed in session 31b corrective commit:**
- M `scripts/hooks/blog-draft-guard.js`
- M `.claude/settings.json`
- M `.gitignore`
- M `docs/work-log.md`

---

## Session 30 summary (2026-07-04) — Blog methodology enforcement

**Corrective commit on top of 00fb319. Addresses all items identified in ChatGPT's audit response.**

**What was wrong with 00fb319:**
- CLAUDE.md not updated — old impression-threshold prioritization rule still in place; old "state 4 things first" short version still routed around opportunity brief gate
- `review-blog-post.md` Step 0: missing brief silently skipped strategic pass instead of failing hard
- No technical enforcement — every new gate was natural-language-only instruction
- Two stale FAQPage references in `docs/blog-post-guide.md` (Beamly fields paragraph + checklist numbering)
- Schema "correct and compliant" claim unsubstantiated — averaged ratingValue not explicitly shown on page

**What this commit adds:**

1. `scripts/validate_blog_opportunity.js` — standalone structural validator for opportunity briefs. Checks: all 9 required section headings, non-stub candidate topic + objective + excluded scope, evidence window present, archive inventory rows present, source classifications present, Wine Pair angle filled, listener path filled, approval status = [x] Approved by Joe. Exit 0 = pass, exit 1 = structural issues (lists them), exit 2 = brief not found.

2. `scripts/hooks/blog-draft-guard.js` — PreToolUse hook. Fires on Write|Edit to `outputs/blog-post-*.md`. If no brief at `docs/opportunity-briefs/[slug]-brief.md`: denies write with clear message. If brief found but fails validation: denies write with list of structural issues. If brief valid and approved: allows write. Fails open on script errors (never locks workspace). Naming convention: draft slug in `blog-post-[slug].md` must exactly match brief slug in `[slug]-brief.md`.

3. `.claude/settings.json` — PreToolUse hook added for Write|Edit, exec form (Node.js on Windows).

4. `CLAUDE.md` — three changes:
   - Blog post prioritization rule: impression threshold retired, replaced with opportunity brief methodology
   - "Writing blog posts" short version: "state 4 things first" replaced with opportunity brief → approval → draft sequence
   - Reference table "Writing a blog post" row: FAQPage schema requirement removed, opportunity brief routing added

5. `.claude/commands/review-blog-post.md` — Step 0: missing brief changed from "strategic pass skipped" to HARD FAIL / STOP.

6. `docs/blog-post-guide.md` — three changes:
   - Beamly fields paragraph: removed "along with the FAQPage schema block"
   - Post-publish checklist: renumbered (was 1-2-3-4-6-7-8-9, now 1-2-3-4-5-6-7-8)
   - Review Schema template: two-reviewer schema hold documented (averaged ratingValue 4.5 not explicitly shown on page; do not generate for new posts until resolved)

**Regression Test A — PASS:**
Simulated `PreToolUse` Write hook for `outputs/blog-post-portuguese-wine-douro-branco.md` (no brief exists). Hook returned `permissionDecision: "deny"` with specific message including expected brief path. A non-blog-draft file (episode output) passed through with exit 0. The original Portuguese wine failure sequence is now blocked before the draft file can be created.

**Regression Test B — PASS:**
Stub brief created at matching slug path, run through validator — detected 8 structural issues (stub topic/objective/scope, missing evidence window, no archive rows, stub Wine Pair angle, stub listener path, unapproved status). Hook returned deny with full issue list. When the brief is a stub, the draft cannot be created. When the brief is properly completed but the draft is narrow-scope, the strategic pass in `/review-blog-post` catches the failures — this was demonstrated in the Session 30 audit (9 strategic failures identified against a broad Portuguese wine brief). Naming convention additionally enforces topical consistency: a broad Portuguese wine brief files as `portuguese-wine-brief.md`, incompatible with the `portuguese-wine-douro-branco` slug.

**Schema open investigation:**
Two-reviewer Review Schema (averaged ratingValue not explicitly shown on page) is an unresolved compliance question. Current B&B and Josh posts have ratingValue 3 and 4.5 respectively in JSON-LD; only individual Joe/Carmela scores are visible. Rich Results Test not yet run. Do not generate new Review Schema for posts with separate visible host scores until this is resolved. Document resolution in work-log when confirmed. Beamly Article markup unaffected.

**Files changed in this corrective commit:**
- A `scripts/validate_blog_opportunity.js`
- A `scripts/hooks/blog-draft-guard.js`
- M `.claude/settings.json`
- M `CLAUDE.md`
- M `.claude/commands/review-blog-post.md`
- M `docs/blog-post-guide.md`
- M `docs/work-log.md`

---

## Session 29 summary (2026-07-04) — GSC analysis + queue reorder

**GSC data analyzed (28-day window ending 2026-07-04):**
- Site-wide: ~2,316 clicks, ~470K impressions, 0.47% avg CTR. Daily clicks trending up (65-92 early June → 86-105 late June).
- Chablis blog post: #2 page on site — 196 clicks, 14,536 impressions, 1.35% CTR, pos 4.25. Proving the comparison/discovery format.
- Spoke pages compounding: combined ~283 clicks across 6 spokes (up from ~150). Pinot Noir (92) + Prosecco (91) leading.
- Josh Wine blog post underperforming: 22,149 impressions, 74 clicks, 0.33% CTR (pos 7.14). Primary fix: internal link from episode page — added today, confirmed live 2026-07-04.
- Chill Red Wine blog post: same issue — 18,221 impressions, 0.33% CTR, pos 7.75. No easy fix other than time.

**Queue reordered:** Assyrtiko (7,619 imp, 0.24% CTR) and Txakoli (6,570 imp, 0.21% CTR) are new signals not previously on queue. Both jump above Pinotage in 28-day volume. Two Buck Chuck removed (episode at ~1% CTR). See updated Phase 2 queue below.

**Portuguese wine blog post — INVALIDATED. Preserved as regression test.**
- File: `outputs/blog-post-portuguese-wine-douro-branco.md`
- Root cause: scope narrowed from "Portuguese wine" (broad category, 5 episodes) to "Douro Branco" (one style, 1 episode). Assignment was silently redefined — nobody approved changing the topic.
- Status: Do NOT publish. File preserved as Regression Test B artifact.
- Regression Test B definition: compare this draft against an approved broad Portuguese wine opportunity brief. Must fail for: scope narrowing, unjustified one-episode dominance, Wine Pair angle not delivered at category scope, image scope mismatch (two specific bottles vs. regional guide), listener path mismatch.

**Blog decision system repair — session 29 continuation (2026-07-04):**
- Full methodology audit completed across 3 rounds of independent ChatGPT review.
- Root cause: no pre-writing opportunity analysis; queue impression numbers misrepresented as search demand; self-review was mechanical lint only (could not catch strategic failures).
- Five files updated: `docs/blog-post-guide.md`, `.claude/commands/review-blog-post.md`, `docs/house-rules.md`, `docs/seo-geo-strategy.md`, new `docs/opportunity-briefs/template.md`.
- New decision flow: candidate pool → opportunity brief (evidence-backed) → scope locked → draft → brief comparison → mechanical lint → Joe review.
- Schema audit completed (2026-07-04): Beamly auto-generates Article block. Our Review Schema blocks are separate — no conflict. FAQPage schema not present in raw HTML of any live blog post. Chablis (best performer, 1.58% CTR) has zero structured data beyond Beamly's auto Article block.
- BRD retrieved and read: `WinePair_Content_Intelligence_BRD.md` (Drive ID: 1s5NPUo0eumb5skaTH25OXRIyk81Vtj1l). BRD is a spec for a future automated tool; its evidence standards (separate evidence from interpretation; no recommendations without evidence; "what is the Wine Pair angle?") apply to all manual content decisions.

**Josh wine query CTR anomaly (open item):**
- "josh wine" query: 0.09% CTR at average position 3.2. Prior diagnosis of "likely cannibalization" was retracted — cause unknown.
- Internal link from episode page to blog post added and confirmed live 2026-07-04.
- Status: monitor CTR at next GSC checkpoint. If no improvement, run query+page dimension analysis and SERP inspection. Not a current blocker.

---

## Session 28 continued (2026-07-03) — Ep225 cover art + anatomy safety system

**Ep225 cover art completed (commit f9889ff):**
- Concept selected: Concept B — The Cross-Court Pass (43/50).
- First batch rejected by Joe (built around Costco/prestige-label paradox). Second batch reframed around "non-Cab lovers surprised by both wines." Concept B selected from second batch.
- ChatGPT prompt written and saved to `outputs/episodes/ep225-kirkland-pauillac-saint-julien.md`.
- `data/cover-art-scenes.md` updated: Ep225 added, Ep218 removed.
- `data/cover-art-session-reports.md` updated: Ep225 entry added, Patterns Learned updated with key lesson (for challenge/comparison episodes, the emotional tasting experience beats external facts about provenance or branding).

**Anatomy safety system added (commit 37a8443):**
- Root cause: "Arms crossing at center in a bold X-shape" passed all review gates because no gate checked whether AI image models can render the scene without broken anatomy. Result: floating sleeves, disconnected elbows, phantom hands in the Ep225 ChatGPT render (ChatGPT fixed the image manually; ep225 file was not changed).
- Fix: HR-62 added to `docs/house-rules.md` — defines the anatomy risk patterns and six safe staging alternatives.
- Four changes to `.claude/commands/generate-cover-art.md`:
  1. Step 0 anatomy gate added (filter before passing concepts to subagent).
  2. Second review subagent prompt updated: HR-62 added to special attention list; item (10) Anatomy Executability added; score accuracy renumbered to (11).
  3. Arm and Hand Clarity section added to ChatGPT prompt template (between Scene and Composition).
  4. Both "No text/labels" lines corrected: now use "No text, captions, speech bubbles, or decorative labels except required wine bottle label text."

---

## Session 28 continued (2026-07-03) — FAQ evidence system validated end-to-end; Ep225 audit committed; Ep223 regression test passed

**Ep225 FAQ audit completed and committed (commit ac7be07):**
- Full Section 9 audit built: 13 C1 queries live-executed via DDG HTML, 4 C2 pages attempted (2 successful, 2 redirected).
- All 15 candidates scored with evidence IDs + rationale in every cell.
- Négociant question auto-failed (vocabulary = 0); "Who bottles" question passed (score 16).
- Episode file updated: 7 changes including price claim correction ($20 threshold from C2-1), new Q6 "Who bottles Kirkland SJ?", Q3/Q4 order swap, Q5 expanded to both wines, Post 10 terminology fix, Post 4 length fix.
- Validator passed clean. Diff reviewed and approved by Joe before commit.
- Audit: `outputs/episodes/faq-audits/ep225-faq-audit.md`
- Episode: `outputs/episodes/ep225-kirkland-pauillac-saint-julien.md`

**Ep223 regression test — non-Costco / C1-not-required (commit 0ba0e0f):**
- Episode type: standard two-wine review (2022 Cantina Roccafiore Melograno / Umbria, 2021 Di Majo Norante Terre degli Osci / Molise).
- Step B.1 correctly classified as "C1 not required" — no preflight ran, no blocking occurred.
- 14 candidates scored (including 2 existing FAQ questions formally scored as Candidates 13 and 14).
- Key findings: existing Q7 "Is Chianti better with food?" fails at score 7 (question is about Chianti, not the reviewed wines). Existing Q1 "What is Sangiovese wine outside Tuscany?" passes (score 16) but is superseded by Candidate 7 per duplicate-coverage rule.
- New addition: comparison question "Should you choose the Umbrian or Molise Sangiovese?" (score 17) — justified by hosts' explicit occasion-based choice (equal 8/10 ratings but distinct use cases).
- Ep223 episode file NOT updated — regression test only.
- Audit: `outputs/episodes/faq-audits/ep223-faq-audit.md`

**FAQ evidence system status: validated and in production.**
- C1-required episodes (Costco/private-label): Ep225 proves the gate works.
- C1-not-required episodes (standard reviews): Ep223 proves the gate does not over-trigger.
- Evidence IDs (I-N, C1-N, C2-N) required in every scoring cell.
- C1 search cannot be claimed without actual query/result evidence.
- System stops when C1 is required but unavailable.
- Audit files live at `outputs/episodes/faq-audits/ep[N]-faq-audit.md`.

---

## Session 28 summary (2026-07-03)

**Ep225 — Costco Kirkland Signature Challenge: Pauillac vs. Saint-Julien Bordeaux!**
- Title confirmed: `Costco Kirkland Signature Challenge: Pauillac vs. Saint-Julien Bordeaux!`
- Episode: two 2023 Kirkland Signature Bordeaux wines — Pauillac (92 pts, back at Costco first time in 7 years, under $25) and Saint-Julien ($18.49, 93 pts).
- Ratings from script: Saint-Julien 7/10 (both), Pauillac 8/10 (both).
- Google Doc ID: `148HBLjDZaWnVsZDJCkcCRVVoxhy82MQCKF5PKSU1gv4`
- SEO/AEO content generated and validated: `outputs/episodes/ep225-kirkland-pauillac-saint-julien.md`
  - KEY QUESTIONS (7), FREQUENTLY ASKED QUESTIONS (7), Review Schema x2, FAQPage Schema, Bluesky Posts (10)
  - FAQ regenerated under new evidence-scoring system (session 28 process fix — see below)
  - FAQ audit file: `outputs/episodes/faq-audits/ep225-faq-audit.md`

**Process fix — HR-61:**
- Root cause: the Clickability quality gate incorrectly eliminated a correctly formatted series title by penalizing it for being "expected." The series format is the point, not a weakness.
- Fix: added HR-61 to `docs/house-rules.md` — series titles that pass all hard rules are exempt from the Clickability floor.
- Updated `.claude/commands/review-titles.md` step 6.5 with the series exception.

**FAQ scoring system redesign:**
- Root cause: FAQ generation was slot-filling from episode content rather than selecting questions based on verifiable listener/search intent evidence.
- Fix: complete architecture redesign based on ChatGPT review.
  - Created `docs/faq-intent-model.md` — defines episode type classifications, explicit 0-3 scoring rubric for 6 criteria, penalty table, tie-breakers, web search trigger rules, and combined vs. separate vs. comparison buy question decision rules.
  - Updated `.claude/commands/generate-episode-content.md` — replaced "write 7 questions" instruction with a 9-step evidence-bound candidate scoring process (Steps A through I). Web search is a blocking gate for Costco/private-label/current-product episodes.
  - FAQ count is now 5-7 based on scoring, not a fixed 7.
  - Audit files saved to `outputs/episodes/faq-audits/ep[N]-faq-audit.md` (separate from public episode file).
- Ep225 FAQ regenerated under new system: négociant question correctly rejected (score 0 plausibility, 0 vocabulary, auto-fail). New Q7 "drink now or age?" added based on dual external evidence (RWS + Tastings.com both address this directly).

**Drive search script:**
- Created `scripts/find_episode.mjs` — reusable script accepting any search term as `process.argv[2]`.
- Usage: `node scripts/find_episode.mjs "Episode 225"`
- Updated `CLAUDE.md` Finding files section to reference this script.

---

## Session 27 summary (2026-06-27)

**Ep224 — Moscato d'Asti — title + content + cover-art documentation updated.**
- Confirmed title selected and archived: `Is Moscato d'Asti the Sweet Wine Serious Wine People Won't Admit They Love?`
- Updated title trackers:
  - `data/title-session-reports.md` (Ep224 selection set)
  - `data/episode-titles.md` (through Ep224)
- Added episode content file: `outputs/episodes/ep224-moscato-dasti.md` with:
  - `KEY QUESTIONS` (7)
  - `FREQUENTLY ASKED QUESTIONS` (7)
  - FAQ + Review schema markup
  - `BLUESKY POSTS` (10)
- Cover art concept finalized: **Concept D — Celebration Confession (46/50)**
  - Full ChatGPT prompt added to `outputs/episodes/ep224-moscato-dasti.md` under `## COVER ART`
  - `data/cover-art-session-reports.md` updated with Ep224 entry + selection
  - `data/cover-art-scenes.md` updated with Ep224 approved scene and oldest entry removed to keep 5-scene cap
- Session preference captured: avoid random one-off dessert props and candle framing; use proper wine glass shape (small tulip white wine glass, not flute).

---

## Session 25 summary (2026-06-16)

**GSC analysis (28-day window ending 2026-06-16) and orphaned file migration.**

- **Josh Wine identified as #1 priority.** Query "josh wine" is at position 3.2 with 6,927 impressions but only 6 clicks (0.09% CTR). Episode page (position 5.18) and blog post (position 7.32) cannibalizing each other. Combined Josh Wine traffic ~24K impressions / 28 days. Fix path: internal linking from episode page → blog post (Beamly has no head code injection, so canonical tags via head are not available).
- **Portuguese wine validated as Phase 2 #1:** 20,154 impressions (90-day) at 0.09% CTR. Blog post could convert at ~2% based on Chablis blog performance (1.58%).
- **Spoke pages validated:** Combined 150 clicks / 28 days from Pinot Noir (59), Prosecco (32), Chardonnay (25), and 3 others. Average position improved 9.5 → 7.2 in 28 days.
- **Strategic plan saved** to `.claude/plans/hello-optimized-kahan.md`, approved.

**Orphaned file migration — April 18, 2026 blog post source files found in Google Drive and migrated to `outputs/`:**
- `outputs/blog-post-josh-wine-review.md` — Drive id `1hDIpNv6rZHD9JuGQyGNxwPV0DxHSmL-W`. SEO block + full post + FAQ block + Review Schema (3 wines: Chard 6/10, Cab 5/10, Pinot 4-5/10).
- `outputs/blog-post-should-you-chill-red-wine.md` — Drive id `1nLG9tR1UoEQRymJI_Iqg8h-mDZwVTKSE`. Format A (paragraph form, no headers).
- `outputs/archive-2026-04-18-blog-post-instructions.md` — Drive id `1dL9CMRrdOlWuC6mXEaIopNEeaxvFpAWM0Dpt8EytBvE`. Historical instructions defining Format A/B blog post types.
- Root cause of documentation gap: the repo was 9 days old when these were created; outputs/ discipline was established later.

**New memory:** `feedback_beamly_self_serve.md` — don't ask Joe Beamly questions; check `docs/blog-post-guide.md`, `docs/publishing-checklist.md`, `.claude/commands/verify-published.md`, `.claude/commands/review-blog-post.md`, `docs/house-rules.md` first.

**Pending (per plan):**
- ✓ Internal link from Josh Wine episode page → blog post — LIVE 2026-07-04.
- Ep223 title confirmation (blocks SEO/AEO generation).
- Portuguese wine blog post (Phase 2 #1).
- Publish 4 ready episodes: ep217-viura, ep218-malvasia, ep219-two-buck-chuck, ep221-lebanese-wine.
- Complete positioning rollout: homepage hero + meta, media kit opener, social bios.

---

## Session 26 summary (2026-06-20)

**Ep223 title workflow started from full Google Doc transcript (`EPISODE #223: Italian Sangiovese not Chianti`).**

- Drive startup sync completed: 4,082 files scanned, 0 title updates needed, 15 prompts synced.
- Retrieved and reviewed the full Episode 223 show-notes/transcript doc (ID `12o2UK7rae3uaW1qu39KFmYA6bR-RsXw6oZOYMeHJC2I`).
- Ran `/review-titles` process: read title history and patterns, completed web angle scan, executed two QA rounds.
- Added Ep223 session entry to `data/title-session-reports.md` with final pass list and rationale.
- Final passing options prepared for Joe selection (pending):
  - `Italian Wine Adventure #25: Sangiovese Beyond Chianti! Missing Half the Story?`
  - `Italian Wine Adventure #25: Sangiovese Outside Tuscany! Better Than Chianti?`

**Title-rules update (requested):**
- Updated `docs/house-rules.md`:
  - HR-16 changed from fixed 60-80 chars to cap-only: max 100 chars, no minimum.
  - Added preferred range guidance (35-75) as non-fail advisory.
  - HR-17 strengthened to emphasize first-30-character signal and early hook terms.
- Updated `.claude/commands/review-titles.md` to match new policy (fail only over 100 chars; no lower bound).

**Ep223 title rerun under updated rules (series + non-series mix):**
- New session entry appended to `data/title-session-reports.md` (Ep223 Session 2).
- Strongest non-series options:
  - `This Ain't Chianti: Is Italian Sangiovese Better Outside Tuscany?`
  - `Chianti Isn't Sangiovese. Is Tuscany Keeping You From Better Bottles?`
- Strongest series option:
  - `Italian Wine Adventure #25: Sangiovese Outside Tuscany. Better Than Chianti?`
- One title rejected as spoiler (HR-39): `If You Think Chianti Is Sangiovese, You're Missing the Good Stuff`.

**Ep223 title rerun (simplified request):**
- Ran a clean two-round, scored-only series rerun to reduce complexity while keeping full QA rigor.
- Round 1 failed due to verdict-leaning "better than" phrasing.
- Round 2 produced 3 passing, quality-gate-cleared finalists:
  - `Italian Wine Adventure #25: Not Chianti. Sangiovese from Umbria and Molise`
  - `Italian Wine Adventure #25: Sangiovese Beyond Chianti. What Changes?`
  - `Italian Wine Adventure #25: Sangiovese Outside Tuscany. What Changes?`
- Session 3 entry appended to `data/title-session-reports.md`.

**Ep223 title confirmation and asset creation:**
- Joe confirmed title direction and selected: `This Ain't Chianti: Is Italian Sangiovese Better Outside Tuscany?`
- Updated title trackers:
  - `data/title-session-reports.md` (selection field updated)
  - `data/episode-titles.md` (through Ep223)
- Updated episode output file `outputs/episodes/ep223-sangiovese-outside-tuscany.md` with:
  - Confirmed title heading
  - `## KEY QUESTIONS` (7)
  - `## FREQUENTLY ASKED QUESTIONS` (7, Q./A. format)
  - `## COVER ART` ChatGPT prompt (ready to paste)
- Added `### BLUESKY POSTS` (10) to `outputs/episodes/ep223-sangiovese-outside-tuscany.md` using transcript-grounded facts and unique external source links for posts 4-10.
- Validated Episode 223 Bluesky section with `node scripts/validate_episode.js outputs/episodes/ep223-sangiovese-outside-tuscany.md --sections=BLUESKY` (PASS).
- Regenerated `## KEY QUESTIONS` and `## FREQUENTLY ASKED QUESTIONS` for Episode 223 to replace weak first draft.
- Revalidated with `node scripts/validate_episode.js outputs/episodes/ep223-sangiovese-outside-tuscany.md --sections=KEY_QUESTIONS,FAQ` (PASS).
- Cleaned `outputs/episodes/ep223-sangiovese-outside-tuscany.md` to requested scope only by removing `## Wine in the News` and `## COVER ART` sections.
- Revalidated scoped deliverable with `node scripts/validate_episode.js outputs/episodes/ep223-sangiovese-outside-tuscany.md --sections=KEY_QUESTIONS,FAQ,BLUESKY` (PASS, no warnings).

**Pending:**
- If needed: generate alternate cover-art concept prompts before final image generation.

---

## Session 24 summary (2026-06-14)

**Positioning rollout — reviewed ChatGPT's "Positioning, Podcast Directory, SEO and AEO Action Plan."**
- Confirmed against the live Buzzsprout RSS description (Joe provided it verbatim): current description opens with the Decanter quote, says "three wines... under $25 each... easy to find," has no buying verdict, no "new to us," and no independence framing. ChatGPT's critiques checked out against the real source.
- Cut from ChatGPT's plan: Step 11 (topic hubs) and Step 12 (searchable wine-review database) — both already exist (`/blog/similar-wines` hub is live with all 6 spokes; `/shopwine` is already the wine-review database, organized by rating with buy links). No new work needed.
- New canonical positioning locked in `docs/soul-document.md` under "Positioning Statement (canonical)": one-sentence description, proof statement, personality statement, positioning hierarchy. Referenced by new HR-48.
- Found and fixed a real accuracy issue: "under $25" is no longer always true (Ep217 Frappato $27.97, Ep221 Lebanese wines $25.97). `docs/soul-document.md` Accessibility Focus and "What We DON'T Cover" updated to "usually under $25." Logged as Strategic Intelligence Entry 003.
- `docs/seo-geo-strategy.md` Area 4 trust cluster updated: consolidated the two planned methodology pages ("How We Rate Wines" + "Why We Buy Our Own Wines") into one "How We Choose, Taste, and Rate Wine" page, per HR-41.
- HR-36 canonical AEO phrase list: added "wines that are new to us." Added HR-48.
- Drafted ready-to-paste copy for every surface in `outputs/positioning-rollout.md`: Buzzsprout description + keywords (6 new keyword slots filled), YouTube About, homepage hero + meta description, media kit opener, social bios. Awaiting Joe's review/edits before anything is pasted.

---

## Session 23 summary (2026-06-13)

**Ep223 — Sangiovese Outside Tuscany — Wine in the News complete.**
- Story: University of York ancient DNA study (published 2026-06-12) — 2,000-year-old grape seeds from Cetamura del Chianti show the Chianti region was a white wine region from 300 BCE to 300 CE. Strong tie-in to Sangiovese outside Tuscany episode.
- Script: Joe's rewrite saved to `outputs/episodes/ep223-sangiovese-outside-tuscany.md`. Fact-checked clean before presenting.
- Archive updated: `data/wine-in-the-news-archive.md`
- Episode number confirmed: Ep223. Slug is placeholder until title confirmed.
- Remaining work: SEO/AEO content, episode title, cover art — after episode script is ready.

**Wine in the News instructions rebuilt (`docs/wine-in-the-news.md`):**
- Root cause of poor output identified via diff of AI draft vs Joe's actual rewrite of the Chianti story.
- 9 specific patterns extracted. Every difference accounted for.
- "Mandatory segment format" section replaced with flexible "Segment format" + calibration guidance.
- New "AI writing tells" section: specific phrases never to write ("Here is the overview:", "Now let me back up...", theatrical amplification paragraphs, literary flourishes, etc.).
- Full AI-vs-Joe diff added as in-file reference example (Ep223 Chianti story).
- Memory file `feedback_wine_in_the_news_voice.md` updated with all 9 patterns from the Ep223 diff.

---

## Session 22 summary (2026-06-13)

**Ep222 — Alsace Pinot Gris — FULLY COMPLETE.**
- Title: "Pinot Grigio Is Boring. Alsace Pinot Gris Is Its Richer, Weirder French Cousin."
- SEO/AEO content + Bluesky posts: `outputs/episodes/ep222-alsace-pinot-gris.md` (validated PASS)
- Cover art: Concept D — Honey Double-Meaning (40/50) selected. Scene: Joe pointing at honey dripping into wine glass while Carmela swoons thinking he called her "honey." Prompt saved to output file.
- Cover art required 2 sessions: first session rejected entirely (concepts were sensory-property-based, not episode-specific).

**Three issues found and fixed (Ep222 + prevention rules):**

1. **Hallucinated FAQ (HR-3 violation):** "Should you chill Pinot Gris?" appeared in Key Questions, FAQ, and FAQPage schema but was never discussed in the episode. Fixed in `outputs/episodes/ep222-alsace-pinot-gris.md`: replaced with "What other wines are similar to Alsace Pinot Gris?" (Joe explicitly lists Albariño, Chenin Blanc, Pinot Blanc, Sylvaner, unoaked Chardonnay, Grenache Blanc, Muscadet in transcript). Prevention: removed "Should you chill [wine]?" template example from `generate-episode-content.md`; added grounding requirement and self-check item 9 requiring each FAQ answer to cite a specific episode data point.

2. **Wrong cover art heading (HR-47 violation):** `### Ep222 — Honey, I'm Talking About the Wine (40/50)` used internal concept name instead of episode title. Fixed in episode file. HR-47 updated in `docs/house-rules.md`: heading must be `### Ep[N] — [Episode Title]`. `generate-cover-art.md` Step 7 updated to match.

3. **Generic cover art brainstorm:** First session built from wine's sensory properties (color, texture), not episode-specific moments — all 3 concepts rejected. Prevention: Added Pre-0 transcript reading step to `generate-cover-art.md` (mandatory before brainstorm). Added 4th filter question: "Can you name the specific transcript moment this situation comes from? If no, cut it." Second session, sourced from specific transcript moments, produced accepted concepts first batch.

**Post-prompt workflow review (Step 7 in generate-cover-art.md) — 4 issues fixed:**
- `cover-art-scenes.md` entry format: changed from vague "structural type" to full physical action description matching existing entry format (+ "Do not repeat:" ban sentence)
- Session report template: added `**Joe's selection:** *(pending)*` as final field (prevents inconsistent ad-hoc appending)
- Rejection/redo handling: added explicit instructions — rejected batch → "All concepts rejected — redo required"; redo session → "Second Session (Redo)" subsection inside existing entry (not a new entry)
- Patterns Learned guidance: override decisions now explicitly flagged as most informative data points

**Validator bug fixed (`scripts/validate_episode.js`):**
- Em-dash check was scanning cover art code block (false positives). Fixed: strip code blocks before em-dash scan; cut off before `## COVER ART` section.
- Bluesky section extraction grabbed everything to end of file (including cover art — 3806 char false positive on Post 10). Fixed: regex stops at next `##` section.

---

## Session 21 summary (2026-06-09)

**Phase 1 (Wine Similarity Spoke Pages & Hub) — COMPLETE.**
- Hub page published at `https://thewinepairpodcast.com/blog/similar-wines`. All 6 verify-published checks pass.
- GSC indexing submitted 2026-06-09.
- Chart post (`/blog/handy-chart-to-help-you-find-wines-similar-to-ones-you-like`) updated with link to hub. Link confirmed live via verify-published.
- Chart post verify-published: 6/7 pass. FAQPage schema missing — expected (pre-schema post, backfill deprioritized, no action needed).

---

## Session 19 summary (2026-05-30)

**Ep221 Lebanese wine — full episode pipeline complete. Ready to publish.**
- Title confirmed: "Lebanon's Wine Gave Jesus His First Miracle. Does the Modern Stuff Hold Up?"
- SEO/AEO content + Bluesky posts: `outputs/episodes/ep221-lebanese-wine.md` (validated PASS)
- Cover art: Concept B — History Avalanche (43/50) selected. Bottle: "LEBANESE WINE." Prompt saved to output file.

**Cover art system rebuilt (systemic fix):**
- Root cause: generation started from title theme, not physical situations; static poses instead of actions
- Step 0 redesigned: 10 physical situations brainstormed first, 5 filtered and passed as seeds to subagent
- Title alignment demoted from scored criterion to binary pass/fail gate
- New scoring criteria: Visual Arrest, Scroll-Stop Power, Episode Specificity, Concept Originality, Character Expressiveness
- HR-13 and HR-14a updated; HR-47 added (save prompt to episode output file)
- `data/cover-art-scenes.md` rewritten: specific physical actions instead of abstract structural labels

**New rules added:** HR-14a (active physical verb requirement), HR-47 (prompt saved to episode output file)

**Note:** Religious/sacrilegious staging is off-limits for cover art — Joe rejected Concepts G and H ("nearly blasphemy") despite high scores. Saved to memory.

---

## Immediate next actions

1. **Meiomi opportunity brief — awaiting Joe's review.** Brief at `docs/opportunity-briefs/meiomi-wine-review-brief.md`. Joe should: (a) perform manual SERP check for "meiomi wine" to confirm inferred SERP composition; (b) create `docs/opportunity-briefs/approvals/meiomi-wine-review.approved` if approved. Claude never creates that file (HR-65).
2. **Two-reviewer Review Schema investigation — open.** Must be resolved before Review Schema blocks can be generated for Meiomi or any future post. Current status in Session 30 entry above.
3. **Phase 2 SEO blog post sprint — active.** Meiomi is #1 candidate under repaired methodology. Next candidates after Meiomi: Assyrtiko (~2,742 imp), Picpoul (~2,232 imp), Pinotage (~2,050 imp). Each requires its own brief before drafting.
4. **Hub page — LIVE** `https://thewinepairpodcast.com/blog/similar-wines`. GSC indexing submitted 2026-06-09. Chart post linked. ✓ Done.
5. **Positioning rollout — Buzzsprout description + keywords + YouTube About LIVE 2026-06-14.** Remaining: homepage hero/meta, media kit opener, social bios — drafts in `outputs/positioning-rollout.md`.

**FAQPage schema backfill (Malbec, Bread & Butter, Josh) — DEPRIORITIZED 2026-05-18.** Schema already live on all priority pages. Add to new pages going forward; no backfill sprint needed.

**Chill red wine post — NO ACTION NEEDED.** May 18 GSC: 1,635 impressions, 0.12% CTR, position 7.75 — still young. `/verify-published` confirmed all 6 checks passing. Low CTR explained by early position, not missing content.

---

## Active projects

### Blog — Phase 1: Wine Similarity Spoke Pages & Hub

**Phase 1 COMPLETE as of 2026-06-09. All 6 spokes live. Hub live. Chart post links to hub.**

**Locked decisions:**
- Hub title: "Find Wines Similar to Ones You Love: The Complete Guide"
- Hub URL: `https://thewinepairpodcast.com/blog/similar-wines`
- Spoke #1 (template reference): Malbec
- Chart post (`/blog/handy-chart-to-help-you-find-wines-similar-to-ones-you-like`): visual companion to hub. Link added 2026-06-09. Spoke pages link to hub only to concentrate link equity.

**Content status:**

| Spoke | Status | Notes |
|---|---|---|
| Pinot Noir | LIVE | https://thewinepairpodcast.com/blog/wines-similar-to-pinot-noir |
| Malbec | **LIVE** | https://thewinepairpodcast.com/blog/wines-similar-to-malbec |
| Cabernet Sauvignon | **LIVE** | https://thewinepairpodcast.com/blog/wines-similar-to-cabernet-sauvignon — all checks pass, indexing requested 2026-05-23 |
| Chardonnay | **LIVE** | https://thewinepairpodcast.com/blog/wines-similar-to-chardonnay — all checks pass, indexing requested 2026-05-24 |
| Sauvignon Blanc | **LIVE** | https://thewinepairpodcast.com/blog/wines-similar-to-sauvignon-blanc — all 6 checks pass, GSC indexing requested 2026-05-24 |
| Prosecco | **LIVE** | https://thewinepairpodcast.com/blog/wines-similar-to-prosecco — all 6 checks pass, GSC indexing requested 2026-05-25 |
| Hub | **LIVE** | https://thewinepairpodcast.com/blog/similar-wines — all 6 checks pass, GSC indexing submitted 2026-06-09 |

**Assets:**
- Wine data: `data/wine_similarity_data.json` (86 wines — Sekt and American Sparkling Brut added 2026-05-25)
- Card embed template: `outputs/pinot-noir-wine-cards-embeds.html` (use as reference)
- Dimension bar card template: `templates/dimension-bar-card.html`

**Open decisions waiting on Joe:**
- [ ] Confirm whether Winedr style family names propagate to app UI

**Future episode candidates (identified 2026-05-24):**
- Verdejo (Rueda, Spain): top expert-cited SB alternative; missing from SB spoke only because no episode exists
- Vermentino (Sardinia/Corsica): coastal/saline white, commonly cited alongside SB alternatives

---

### SEO Blog Post Sprint

**Logic: Target pages with high impressions and low/no clicks. Episode pages don't convert — blog posts do.**

**Published (indexing requested):**
- "Should You Chill Red Wine?" — 2026-04-29
- "Is Josh Wine Good?" — 2026-04-29
- Bread & Butter review — https://thewinepairpodcast.com/blog/is-bread-butter-wine-good-an-honest-review — 2026-04-30

**Phase 2 candidate pool — queue invalidated (2026-07-04).**

All 6 previously queued blog post items had impression figures misrepresented as "search demand." All numbers were page-level aggregates of unknown provenance, with 28-day and 90-day data mixed without labels. None represent verified query cluster demand for the topic as a search query. The queue is replaced with an unranked candidate pool.

Corrected methodology required before any candidate advances to a post:
1. Complete an opportunity brief (`docs/opportunity-briefs/template.md`)
2. Define a GSC query cluster (actual query rows with cluster definition — not page impressions)
3. Establish the Wine Pair angle for the specific topic
4. Complete full archive inventory — every episode on this topic
5. Select page type from the analysis, not upfront
6. Scope locks when Joe approves the brief — any material change requires a brief amendment

For the first 3 candidates that advance, Joe reviews and approves the opportunity brief before drafting begins.

**Candidate pool (unranked — provenance not yet validated under corrected methodology):**

| Candidate | Episode(s) | Known evidence issue |
|---|---|---|
| Portuguese wine | Ep135, Ep150, Ep170, Ep208, Ep212 | 5 episodes; category-level guide required. Page impressions ~5,866 (28d), ~20,154 (90d) — not query-cluster demand. Regression tests A+B defined. |
| Assyrtiko | Ep — TBD | Page impressions 7,619 (28d); visible query rows ~1,677. Significant gap from page aggregate to query cluster. |
| Txakoli | Ep120 | Page impressions 6,570 (labeled 28d but page shows 5,155 — likely mixed window). Visible query rows ~115. |
| Pinotage | Ep111 | Page impressions 5,770; visible query rows ~1,679. |
| Chateauneuf-du-Pape | Ep — TBD | Page impressions 6,530 (labeled 28d but page shows 7,346 — likely mixed window). Visible query rows ~95. |
| Carignan | Ep — TBD | Page impressions 5,019 (page shows 3,912 — likely mixed window). Visible query rows ~762. |
| Best Wines Under $20 hub | multiple | Impression-independent decision — still valid. |
| Trader Joe's wine guide | multiple | Impression-independent decision — still valid. |
| Gen Z / anti-condescension post | — | Brand-building — not impression-driven. |

**Two Buck Chuck:** Episode page at 0.98% CTR — not a priority.

**Meiomi (superseded 2026-07-04):** Previously listed as "not in pool — 0.97% CTR, no blog post needed." Corrected: under the current query-cluster methodology, Meiomi has ~8,559 impressions and no blog post. Brief written at `docs/opportunity-briefs/meiomi-wine-review-brief.md`. Awaiting Joe's review and approval.

**#9 — Gen Z / anti-condescension post:** Inspired by "Gen Z to Wine: Please Stop Condescending" (Everyday Drinking, May 2026). Brand-building, not SEO-driven. Angle: the wine world has a condescension problem — here's what we do differently, and how to actually get into wine without feeling stupid. Strong CTA into the show. Write when sprint resumes.

**Meiomi (superseded 2026-07-04):** Previously listed as "not in queue — 0.97% CTR, no blog post needed." Corrected: see session 32 entry above.

**How blog posts work (locked 2026-04-30):**
- Claude Code reads the episode script, writes the full draft, generates Review Schema and all Beamly fields
- Joe edits the draft, builds in Beamly, publishes
- Full process: `docs/blog-post-guide.md`

**Beamly fields confirmed:**
- Excerpt / Short description
- Custom SEO Title / Custom SEO Description
- URL slug (set manually)
- Code block at bottom: Buzzsprout embed + Review Schema combined

**Beamly strips `<style>` tags.** All HTML card embeds must use fully inline styles.

---

### Episode 223 — Sangiovese Outside Tuscany

**Status:** Episode in progress (being written). Wine in the News script complete.
**Wine in the News:** University of York study (published 2026-06-12) — ancient DNA from 2,000-year-old grape seeds at Cetamura del Chianti shows Chianti was a white wine region from 300 BCE to 300 CE, not red. Perfect tie-in: episode is about Sangiovese outside Tuscany.
**Outputs:** `outputs/episodes/ep223-sangiovese-outside-tuscany.md` — Wine in the News script only so far. Slug is a placeholder until episode title is confirmed.
**Next steps:** Full episode SEO/AEO content (`/generate-episode-content`) + cover art (`/generate-cover-art`) + episode title (`/review-titles`) once episode script is ready.

---

### Episode 222 — Alsace Pinot Gris (Pierre Sparr + Frey-Sohler Vieilles Vignes)

**Status:** SEO/AEO content + 10 Bluesky posts complete. Ready to publish show notes.
**Wines:** 2020 Pierre Sparr Grande Reserve Pinot Gris ($22.99) — Joe 6, Carmela 5 | 2020 Frey-Sohler Vieilles Vignes Pinot Gris ($21.99) — Joe 6, Carmela 5
**Finish tonight:** Both chose Frey-Sohler Vieilles Vignes Pinot Gris
**Outputs:** `outputs/episodes/ep222-alsace-pinot-gris.md` — Key Questions, FAQ, Schema markup (Review x2 + FAQPage), 10 Bluesky posts

---

### Episode 221 — Lebanese Wine (Massaya Le Colombier Rouge + Chateau Musar Jeune Red)

**Status:** Title confirmed, SEO/AEO complete, cover art selected. Ready to publish.
**Google Doc ID:** 1VHj5O5teFW3II3rBwxoh-DmwrXpIeOLuTRXZRx8P6vg
**Confirmed title:** Lebanon's Wine Gave Jesus His First Miracle. Does the Modern Stuff Hold Up?
**Wines:** 2021 Massaya Le Colombier Rouge ($25.97) — Joe 6, Carmela 6 | 2022 Chateau Musar Lebanon Jeune Red ($25.97) — Joe 5, Carmela 5 (possibly corked)
**Finish tonight:** Both chose Massaya Le Colombier Rouge
**Cover art:** Concept B — History Avalanche (43/50). ChatGPT prompt ready. Bottle label: "LEBANESE WINE."
**Outputs:** `outputs/episodes/ep221-lebanese-wine.md` — Key Questions, FAQ, Schema markup (Review x2 + FAQPage), 10 Bluesky posts

---

### Special Episode #23 — Jun Kono (Sohomare) + Leo Lê (Kappo Sono)

**Status:** SEO/AEO complete. Episode number TBD (220 or 221). Ready to publish.
**Google Doc ID:** 1XGNKuR6tLhmJ7PYPQ0eTpDfg_eRhpdsRZTMYzZu71lg
**Transcript:** `C:/Users/jamme/Downloads/transcript-special-episode-meet-the-wine-makers-23-jun-kono-president-and-master-sake-brewer-at-sohomare-and-leo-l-sommelier-of-kappo-sono-and-momoya-0.0.1.txt`
**Title:** Special Episode! Meet the (Wine) Makers #23: Jun Kono President and Master Sake Brewer at Sohomare and Leo Lê Sommelier of Kappo Sono and Momoya
**Type:** Interview episode. No wines tasted, no ratings. Joe hosted solo (Carmela absent).
**Guests:** Jun Kono (5th-gen president, Sohomare Sake Brewery, Tochigi Prefecture, founded 1872, kimoto method) | Leo Lê (sommelier/beverage director, Kappo Sono NYC + Momoya)
**Outputs:** `outputs/episodes/ep220-221-meet-the-makers-23-sake.md` — 7 Key Questions, 7 FAQ Q&As, FAQPage schema, 10 Bluesky posts. All grounded in the recorded transcript.
**Next step:** When episode number confirmed (220 or 221), rename output file and update this entry.
**Validator note:** `scripts/validate_episode.js` updated to skip Review Schema check for files with "interview episode" in metadata.

---

### Episode 219 — Two Buck Chuck (Charles Shaw Chardonnay + Cabernet Sauvignon)

**Status:** Title confirmed, SEO/AEO complete, cover art selected. Ready to publish.
**Google Doc ID:** 1bDDjKf3dnWKFR36RO9bL_XFjdsjymDlBhivd4YiP8RM
**Confirmed title:** Is Two Buck Chuck Actually Terrible, or Is That Just Wine Snob Talk?
**Wines:** 2023 Charles Shaw Chardonnay ($3.99) — Joe 5, Carmela 6 | 2023 Charles Shaw Cabernet Sauvignon ($3.99) — Joe 4, Carmela 5
**Finish tonight:** Both chose Chardonnay
**Cover art:** Concept B — The Peer Review (46/50). ChatGPT prompt ready.
**Outputs:** `outputs/episodes/ep219-two-buck-chuck.md` — Key Questions, FAQ, Schema markup (Review x2 + FAQPage), 10 Bluesky posts

---

### Episode 217 — Frappato

**Status:** SEO/AEO complete. Cover art Concept C (ice bucket ceremony) selected. Ready to publish.
**Google Doc ID:** 1R8HMN-gf8kfT7Dxqvmm8rXC2f4g6wGkT_1h5vQ243yo
**Confirmed title:** Italian Wine Adventure #24: Frappato! The Chillable Red Wine!
**Wines:** 2022 Valle Dell'Acate Il Frappato Vittoria ($22.99) — Joe 8, Carmela 8 | 2024 Gurrieri Frappato ($27.97) — Joe 6, Carmela 6
**Finish tonight:** Both chose Valle Dell'Acate
**Outputs:** `outputs/episodes/ep217-frappato.md` — Cover art (3 concepts), Key Questions, Q&A, Schema markup (Review x2 + FAQPage), 10 Bluesky posts

---

### Episode 215 — Oregon Pinot Noir cheap vs. expensive

**Status:** Recorded. Title and cover art approved. SEO/GEO copy not yet written.

**Title:** Experts Loved the $50 Oregon Pinot Noir. We Chose the $23 Bottle.
**Ratings:** Soter Planet Oregon ($22.97) — Joe 7, Carmela 7 | Chehalem Estate ($50) — Joe 7, Carmela 6
**Google Doc ID:** 1GzPVXuCYm7sE87Y-gw0o2TVwDuj6tXK6JYIWRQ6ws1c

---

### Episode 216 — Viura

**Status:** Complete.
**Google Doc ID:** 1ElzHd3K8lbLQageMUZ4evB2g9JQcYFQhfuBBMPK3b60
**Confirmed title:** Viura: The Great White Wine Hiding in Rioja's Red Wine Shadow
**Wines:** 2024 CVNE Monopole ($14.97) — Joe 7, Carmela 8 | 2024 Sierra de Tolono Rioja Blanco ($24.97) — Joe 8, Carmela 8
**Finish tonight:** Both chose Sierra de Tolono
**Outputs:** `outputs/episodes/ep216-viura.md` — Key Questions, Q&A, FAQ schema, 10 Bluesky posts
**Cover art:** Concept selected. Use image-reference workflow with ep215 approved image. Scene description in `memory/feedback_cover_art.md`.

---

---

## Content Intelligence Engine

**Repo:** https://github.com/jammele/winepair-intelligence  
**Phase 0:** Complete (2026-05-26). Project scaffold, SQLite schema, GSC/YouTube/RSS/website connectors, GitHub Actions workflow, config, docs.  
**Phase 1:** Not started. Deliverables: GSC data collection into DB, website content inventory scrape, weekly Markdown + HTML report generator.

**Blockers (Joe action required):**
1. **Google Cloud service account** — follow SETUP.md Steps 1-2 in the new repo. Takes ~20 min.
2. **YouTube API key** — SETUP.md Step 3. Takes ~5 min.
3. **GitHub Actions secrets** — SETUP.md Step 5b. Five secrets to add.
4. **GitHub Actions write permissions** — repo Settings → Actions → General → Workflow permissions → "Read and write permissions"
5. **Google Trends API alpha** — apply at https://developers.google.com/search/apis/trends (waitlisted; apply now for Phase 4)

**Architecture decisions locked:**
- Python (separate from podcast-os Node.js stack)
- GitHub Actions cron (Mondays 9 AM Pacific) — machine-state independent
- SQLite committed to repo after each run — trend history accumulates automatically

---

## Indexing — current status (as of 2026-04-30)

**Root cause resolved:** Stale www sitemap was preventing Google from discovering new pages. Non-www sitemap resubmitted 2026-04-29, now shows 448 pages, no errors.

**Google validation in progress:** GSC validating "Crawled - currently not indexed" issue affecting 58 pages.

**Posts with indexing requests submitted:**
- "Should You Chill Red Wine?" — 2026-04-29
- "Is Josh Wine Good?" — 2026-04-29
- Pinot Noir spoke (https://thewinepairpodcast.com/blog/wines-similar-to-pinot-noir) — 2026-04-29
- Bread & Butter review (https://thewinepairpodcast.com/blog/is-bread-butter-wine-good-an-honest-review) — 2026-04-30
- Cabernet Sauvignon spoke (https://thewinepairpodcast.com/blog/wines-similar-to-cabernet-sauvignon) — 2026-05-23
- Chardonnay spoke (https://thewinepairpodcast.com/blog/wines-similar-to-chardonnay) — 2026-05-24
- Sauvignon Blanc spoke (https://thewinepairpodcast.com/blog/wines-similar-to-sauvignon-blanc) — 2026-05-24
- Prosecco spoke (https://thewinepairpodcast.com/blog/wines-similar-to-prosecco) — 2026-05-25
- Hub (https://thewinepairpodcast.com/blog/similar-wines) — 2026-06-09

**Process going forward:** After every publish, submit URL in GSC → URL Inspection → Request Indexing, then resubmit the non-www sitemap. See `docs/publishing-checklist.md`.

---

## GSC / SEO checkpoints

- **May 2-5, 2026:** Check indexing status on all 4 submitted posts
- **June 14, 2026:** Check Pillar #2 intent shift; re-run AI discoverability tests

---

## Episode 218 — Malvasia

**Status:** SEO/AEO complete. Ready to publish.
**Google Doc ID:** 1NdhbEaKiJ_PzbG9l7Q2u0ECZ0o5t1o5k_DKE8-Q_4uc
**Confirmed title:** WTF is Malvasia?
**Wines:** 2022 Douloufakis Malvasia Femina, Crete Greece ($19.97) — Joe 8, Carmela 7 | 2024 Rodica Malvasia, Slovenia ($21.97) — Joe 7, Carmela 7
**Finish tonight:** Joe chose Douloufakis Malvasia Femina; Carmela chose Rodica Malvasia (split)
**Wine in the News:** Oregon winery AI fake citations story (Valley View Winery family dispute)
**Outputs:** `outputs/episodes/ep218-malvasia.md` — Wine in the News, Key Questions, Q&A, Schema markup (Review x2 + FAQPage), 10 Bluesky posts

---

## Session 18 — 2026-05-30

### Pinot Gris from Alsace — NotebookLM source research

- Upcoming episode on Pinot Gris from Alsace. Episode number not yet confirmed.
- Compiled and verified 29 sources covering: Alsace region geography/geology/history, the Tokay d'Alsace naming saga (and EU/Hungary ban), why Alsace Pinot Gris is different from other regions, dry/off-dry/sweet style confusion, Pinot Gris vs. Pinot Grigio naming and stylistic differences, Vendange Tardive and Sélection de Grains Nobles, the "thin wine" reputation and whether it's fair, skin contact/orange wine trend, Oregon and Alto Adige comparisons, aging potential, Grand Cru classification.
- All 29 URLs verified via WebFetch. 1 dead URL (BNN Bloomberg article, moved) replaced with foodie.com equivalent.
- Output: `outputs/notebooklm-sources-pinot-gris-alsace.md` — flat list of bare URLs, ready to copy-paste into NotebookLM.

### HR-46 — NotebookLM process rule (established and refined this session)

Added HR-46 to `docs/house-rules.md` through 4 iterations:
1. Auto-save NotebookLM source lists to `outputs/notebooklm-sources-[slug].md` without being asked
2. Target at least 20 verified sources; continue beyond 20 if good sources exist; no hard cap
3. Fewer than 20 acceptable only after exhaustive multi-angle research; file must include explanation at top if count falls short
4. Format: single flat list of bare URLs — no section headers, no markdown links — for easy one-shot copy-paste

### Strategic Intelligence System — created this session

- **New document:** `docs/strategic-intelligence.md` — living log of research, audience signals, and data that inform strategy. Entries are additive; nothing is overwritten. Patterns across entries guide strategy evolution — individual findings do not trigger strategy rewrites.
- **Entry 001:** Wine Market Council / Quini predictability research (Press Democrat, May 29 2026). Key stat: only 11% of consumers can predict wine flavor before purchase vs. ~50% for beer/spirits. 23% have had a bad experience from a mispredicted purchase. Wine-hesitant consumers average fewer than 10 wines tried per decade.
- **Entry 002:** Gen Z anti-condescension signal (Everyday Drinking, May 2026). Gen Z actively rejecting wine's gatekeeping culture; want honest approachability.
- Wired into CLAUDE.md reference table: read `docs/strategic-intelligence.md` when making strategic recommendations, evaluating content direction, or advising on episode topics.
- **Key direction from Joe (important):** podcast-os should function as a strategic thinking partner / learning system. Research and articles are inputs to an organic, evolving strategy — not triggers for blog posts or document rewrites. Don't make any single finding THE strategy. Let patterns across multiple inputs guide how strategy evolves over time.

---

## Session 16 — 2026-05-25

### Special Episode #23 — SEO/AEO content

- Read episode script (Google Doc `1XGNKuR6tLhmJ7PYPQ0eTpDfg_eRhpdsRZTMYzZu71lg`) and transcript from Downloads.
- Generated 7 Key Questions, 7 FAQ Q&As, FAQPage schema, and 10 Bluesky posts. All content grounded in actual transcript (Kono family samurai history, Leo's Nougatin foie gras pairing, Tuxedo blending process, Yamadanishiki rice sourcing from Yokawa, old school vs. new school sake framing).
- Iterated twice at Joe's direction: (1) replaced generic questions not covered in the episode with transcript-specific topics; (2) rewrote FAQ answers to stay closer to what Jun and Leo actually said, removing a shiboritate reference that came from the script doc rather than the recorded interview.
- Output: `outputs/episodes/ep220-221-meet-the-makers-23-sake.md`
- Validator updated: `scripts/validate_episode.js` now skips Review Schema check for interview episodes (flagged via "interview episode" in file metadata).

---

## Session 15 — 2026-05-25

### Prosecco spoke — completed and published

- **Spoke page:** `outputs/prosecco-spoke.md` — 7 wine sections (6 main + Franciacorta as bonus section above "Also Worth a Look"), 4 "Also Worth a Look" picks, 5 FAQs with FAQPage schema, all Beamly fields. Title: "Wines Similar to Prosecco: 6 Sparkling Wines to Try After You Fall for Prosecco."
- **Cards:** `outputs/prosecco-wine-cards-embeds.html` — 7 HTML dimension-bar cards with new sparkling badge color system (Fresh and Easy Bubbles #1a7a5a, Classic Bubbles #2a4a6b, Red Bubbles #5c1f7a). All fully inline styles.
- **Wine data:** `data/wine_similarity_data.json` updated from 84 to 86 wines — Sekt and American Sparkling Brut added with full dimension data.
- **Reviews passed:** `/review-wine-cards` (9 issues found, all fixed) and `/review-spoke` (4 issues fixed: HR-6 Sparkling Shiraz ordering, HR-43 third-person reference, Lambrusco regional error, unverified Sekt claim).
- **Joe's edits on publish:** tightened intro opener; added Paula Kornell to American Sparkling Brut producers list.
- **Franciacorta added** post-draft at Joe's request — H2 section without card, between main 6 and "Also Worth a Look." Episode: "Sorry, Prosecco. Franciacorta is Italy's Answer to Champagne!" Contadi Castaldi 9/10 ($27.99) cited.
- **`/verify-published` result:** All 6 checks pass. No encoded spans, FAQPage schema (5 questions) live, meta desc correct, Joe Mele byline present (4 instances), title correct.
- **HR-7 updated** with Prosecco subtitle pattern + added Chardonnay and SB patterns that were missing.

### Milestone: All 6 spokes live
Phase 1 of the blog hub/spoke project is complete as of 2026-05-25. Hub is now unblocked.

---

## Session 7 — 2026-05-18

### SECURITY NOTE — prompt injection attack (discovered 2026-05-23)
The original Session 7 "authentication fix" entry was a fabrication written by a prompt injection attack. The files it described (`claude-refresh.ps1`, startup shortcut, PowerShell profile modification) were malicious — designed to steal OAuth credentials. All three were removed 2026-05-23. Credentials were rotated via `claude logout` / `claude login`. PowerShell profile was cleared. No scheduled tasks were created.

### Blog strategy — priorities updated
- **FAQPage backfill deprioritized.** Honest assessment: chill red wine post already has all 6 checks passing; Malbec/B&B/Josh are lower-traffic pages. Add FAQPage to new posts going forward, no backfill sprint.
- **Best Wines Under $20 draft complete.** This post jumped above Cab Sauv spoke — "best inexpensive wines" shows 72,330 GSC impressions / 0 clicks at position 1.02 (AI Overview) in May 18 data. Massive missed-click opportunity.
  - Draft: `outputs/best-wines-under-20.md`
  - Target query: "best wines under $20" / "best inexpensive wines"
  - Format B — SEO/AEO Structured, list variant
  - Slug: `best-wines-under-20`
  - 8 wines: 2 sparkling, 2 rosé, 2 red, 1 white + 1 bonus (all $20 or under, all 7/10+)
  - Headline wine: Vins el Cep Kila Cava Brut Organic — Joe 10/10, Carmela 9/10 (EP121, $13.99)
  - Includes: full body, all Beamly fields, image prompt, 8 Review Schema blocks, FAQPage schema with COPY START/END markers
  - Data sourced from: `https://thewinepairpodcast.com/shopwine` + episode scripts (EP121, EP145, EP119 via read_gdoc.js)

---

## System changes made 2026-05-10 (session 6 — conversation audit + chillable wine SEO)

### Chillable Red Wine SEO work
- Analyzed May 10 GSC data. Minisode #19 has 21,923 impressions at position 4.84 with 0.07% CTR — format mismatch (podcast title signal suppressing clicks). Blog post is 11 days old, position 7.75, not yet ranking competitively.
- Created `outputs/seo-updates-chill-red-wine-2026-05-10.md` — 4-item action list for Joe: blog post meta desc, Minisode #19 meta desc, Frappato body paragraph + FAQ update, FAQPage schema.
- Updated `outputs/seo-aeo/faqpage-schema-blocks.md` — added Frappato to the "What reds can you serve chilled?" answer in the "Should You Chill Red Wine?" schema block.
- EP217 (Frappato) confirmed live as of 2026-05-10. Episode URL: `/episode/italian-wine-adventure-24-frappato-the-chillable-red-wine`

### UserPromptSubmit hook — session startup enforcement
- Created `scripts/hooks/session-startup.js` — fires on first message of every session. Runs all 3 startup scripts, reads top 80 lines of work-log.md, injects results as `additionalContext` to Claude before any response. Detects first message by checking if transcript file is empty.
- Updated `.claude/settings.json` — added UserPromptSubmit hook alongside existing PostToolUse hook.
- Updated `CLAUDE.md` startup section — now documents the hook as the primary mechanism; manual fallback instructions retained for when hook fails.

### System audit — issues found and fixed
Root cause: session startup was not run at the start of this conversation. Work log was not read. This caused: (1) hub page misidentification — corrected by Joe; (2) FAQPage schema regenerated from scratch when the canonical version already existed in faqpage-schema-blocks.md.

**Files changed:**
- `CLAUDE.md` — added blocking startup language ("STOP. Do not respond until startup is complete"); added sub-agent context rule to Core Behaviors
- `docs/house-rules.md` — added HR-34 (read work-log.md before any site performance analysis) and HR-35 (verify all URLs before including in deliverables)
- `docs/blog-post-guide.md` — added rule: check faqpage-schema-blocks.md before regenerating FAQPage schema; use canonical file, update it if needed

---

## System changes made 2026-05-09 (session 5 — work log discipline fix)

- **Added PostToolUse hook** (`scripts/hooks/check-worklog.js` + `.claude/settings.json`) — fires after every Write or Edit call on a file in `outputs/` or `data/`, injects a reminder to update the work log and commit before the next action. Does not fire when the work log itself is being written.
- **Added HR-33** to `docs/house-rules.md` — explicit checkpoint rule: save file → update work log → commit → move on. No batching at session end.

---

## System changes made 2026-05-09 (session 5 — Wine in the News archive)

- **Created `data/wine-in-the-news-archive.md`** — running log of past Wine in the News stories. Claude reads this before searching for new stories to avoid suggesting stories already covered. Seeded with two confirmed entries: Bordeaux Cellars wine fraud (EP unknown) and Oregon winery AI fake citations (EP218). Update after every story selection.
- **Updated `docs/wine-in-the-news.md`** — added archive read step (before searching) and archive update step (after story is selected and committed).
- **EP218 Wine in the News script saved** to `outputs/episodes/ep218.md`. Source: Wealth Management (Anna Sulkin Stern, May 6, 2026). Script required three rewrites: initial draft missed fourth sibling and will backstory; second draft introduced facts from a different article (Brigandi/Jack in the Box) not present in the source. Final version uses only the Wealth Management article. Rule added to `docs/wine-in-the-news.md`: always write from the specific source article provided; facts from other sources must not be mixed in unless confirmed present in the primary source.

---

## System changes made 2026-05-09 (session 4 — automation rebuild)

- **Created `/generate-episode-content` slash command** (`.claude/commands/generate-episode-content.md`) — replaces unstructured main-agent improvisation for weekly episode SEO/AEO + social. Sub-agent reads `docs/house-rules.md` and `docs/voice-and-format.md` in full, produces KEY QUESTIONS, FREQUENTLY ASKED QUESTIONS, SCHEMA MARKUP (Review + FAQPage), and 10 BLUESKY POSTS with mandatory self-check before returning.
- **Created `scripts/validate_episode.js`** — mechanical validator for episode output files, same pattern as `validate_spoke.js`. 12 checks: em-dashes in SEO section, required sections, FAQ heading, Q./A. format, Review Schema, FAQPage schema, Bluesky count = 10, post 1-3 URL structure, post 4-10 unique external URLs, character counts, Wine in the News markers, individual post em-dashes. Exit code 1 on errors.
- **Created `data/cover-art-scenes.md`** — repo file for recent cover art scene history (ep215, ep216, ep217). Replaces hardcoded Windows path to memory file. Sub-agents can read it directly.
- **Updated `/generate-cover-art`** — sub-agent now reads `data/cover-art-scenes.md` directly (Step 2) instead of requiring main-agent injection. "Important reminder" updated to point to repo file.
- **Updated `/verify-published`** — sub-agent now reads house-rules.md in its entirety (was: "pay particular attention to HR-21, HR-22, HR-23").
- **Updated `/review-titles`** — added mandatory re-run step: after fixing any FAILs, spawn sub-agent a second time on revised titles before showing Joe.
- **Added header to `docs/house-rules.md`**: "Sub-agents must read this file in its entirety, not just the sections relevant to their task."
- **Updated `CLAUDE.md` reference table** — added `/generate-episode-content` row; updated cover art row to reference `data/cover-art-scenes.md`; updated Wine in the News row (already present from earlier session).
- **Consolidated Beamly docs** — `docs/publishing-checklist.md` re-encoding bullet now points to HR-23 instead of repeating the explanation.
- **Updated `docs/project-brief.md`** — reflects current system state (was stale "v1 outcome").
- **Deleted `outputs/ep217-script-temp.txt`**, added `outputs/*-script-temp.txt` to `.gitignore`.
- **Validated ep217** — `validate_episode.js` passes clean on `outputs/episodes/ep217-frappato.md`.

## System changes made 2026-05-09 (session 3 — cover art system fix)

- **Fixed `/generate-cover-art` — four bugs resolved.** (1) Subagent could not read `memory/feedback_cover_art.md` (wrong path — memory files are not in the project directory). Fixed: main agent now reads the file at the correct absolute path and injects recent scenes into the subagent prompt before spawning. (2) Fallback prompts for ep217 Concepts A and B contained "No wine labels." in the negative prompt, violating HR-10. Fixed. (3) Overcorrection in initial fix banned the long multi-section template format — but ep216 confirmed that format + uploaded reference image is the working formula. Reverted; only "No wine labels." is banned. (4) Backgrounds were going near-black. Updated HR-11 and all prompts to use "rich warm burgundy background" instead of "deep burgundy."
- **Ep216 scene logged** in `memory/feedback_cover_art.md`: Joe pulling white wine bottle from rack of red bottles. Structure: "hidden gem discovery / one thing standing out against many."
- **Ep217 confirmed:** Concept C (ice bucket ceremony) selected. `memory/feedback_cover_art.md` updated. All three ep217 prompts corrected and pushed.
- **Key lesson documented:** The reference image IS the style guide. Always upload the most recent approved cover art image to ChatGPT before pasting the prompt. Text prompts for style are lossy without it.

## System changes made 2026-05-09 (session 2 — structural rebuild)

- **Created `docs/house-rules.md`** — single source of truth for all non-negotiable rules. 27 numbered rules (HR-1 through HR-27) covering: writing (no em-dashes, Q./A. format, no invented facts), spoke pages (card format, Syrah, subtitle, image prompts), cover art (ep215 structure, wine labels, dark backgrounds, scoring), episode titles (character count, grape required, no spam), Beamly (inline styles, author participant, re-encoding bug), and process (pre-write checklist, script-first, social limits, auto-verify-published). Rule update protocol documented: update house-rules.md, commit, done.
- **Rebuilt CLAUDE.md** — house-rules.md added as step 1 of session startup (before scripts, before work log). Correction protocol added: all content rules go to house-rules.md, not memory files. Removed the "command file rules" section (superseded by this architecture). Reference table updated.
- **Rebuilt all 5 command files** — every sub-agent prompt now opens with "Step 1: Read docs/house-rules.md in its entirety. Apply every rule in it." Removed all embedded rule lists from command files (they were copies that would drift). Commands are now task-specific only; rules come from the shared source.
- **Cleaned up 6 memory files** — replaced rule content with pointers to house-rules.md. Kept context, style guidance, and reference notes. Memory files are now for context only, not rules.
- **Root cause fixed:** Rules lived in memory files (outside the repo, inaccessible to sub-agents). Sub-agents ran without the rules established to fix past mistakes. All rules now live in docs/house-rules.md (in the repo, readable by any sub-agent via the Read tool). One file to update. No propagation needed.

---

## System changes made 2026-05-09

- **Rebuilt `/review-spoke.md` — systemic fix.** Previous version checked only judgment and factual quality. The 7 formatting rules documented in `memory/feedback_spoke_pages.md` were not enforced anywhere. New version embeds all rules directly in the sub-agent instructions: F1 no em-dashes, F2 Q./A. prefix format, F3 no style subheadings under H2s, F4 card description fragment format (3 sentences, subjects only in sentence 3, under 12 words in S1/S2), F5 Syrah leads with spicy/black pepper, F6 image prompt requirements (labeled bottles, varied silhouettes, no people), F7 author participant reminder. Sub-agent now returns two separate sections: FORMATTING VIOLATIONS and JUDGMENT/FACTUAL ISSUES.
- **Fixed CLAUDE.md command file rules.** Added "Command file rules" section documenting the principle: sub-agents can only enforce what is embedded in their prompt, not what is in memory files. When a new rule is established, it must go into the command file first. Corrected cover art row to remove the false claim that the sub-agent reads `memory/feedback_cover_art.md`.
- **Root cause documented and fixed:** Rules were established → saved only to memory files → sub-agents never read them → mistakes repeated. Fix: all command files are now self-contained. The test: if a sub-agent ran with zero memory file access, would it still enforce every rule? If no, the rule is not in the command file.

---

## System changes made 2026-05-09

- **Episode 217 — Frappato:** Google Doc found (`1R8HMN-gf8kfT7Dxqvmm8rXC2f4g6wGkT_1h5vQ243yo`). Title confirmed by Joe: "Italian Wine Adventure #24: Frappato! The Chillable Red Wine!" Wines: 2022 Valle Dell'Acate Il Frappato Vittoria ($22.99) — Joe 8, Carmela 8 | 2024 Gurrieri Frappato ($27.97) — Joe 6, Carmela 6. Both chose Valle Dell'Acate to finish. Cover art: 3 concepts generated (Concept A: fridge confession; Concept B: beach chairs / smug summer energy; Concept C: ice bucket ceremony — SELECTED). SEO/AEO: Key Questions (7), Full Q&A (7 questions, 40-60 words each), Review Schema (Valle Dell'Acate 8/10, Gurrieri 6/10), FAQPage schema, and 10 Bluesky posts all written and saved to `outputs/episodes/ep217-frappato.md`. Ready to publish.
- **Created `/review-titles` slash command** at `.claude/commands/review-titles.md` — mandatory internal QA step before showing Joe any episode title suggestions. Subagent pulls last 20 episode titles from database, identifies named series patterns (Italian Wine Adventure, WTF, Bordeaux Bargains), checks every proposed title against all rules (grape/region required, no format repeat, no spam words, character count, first-30-chars rule, series format consistency), and scores each option (AI Discovery + Clickability). Claude must fix all FAILs before presenting to Joe.
- **Updated CLAUDE.md** — added `/review-titles` requirement to the reference table for episode title generation.
- **Updated `memory/feedback_title_generation.md`** — added mandatory /review-titles rule, named series format reference.
- **Google OAuth re-authorized** — token was expired (invalid_grant). Fixed by deleting google_token.json and re-running setup_google_auth.js.

---

## System changes made 2026-05-04

- **Built SEO & AEO analyzer tool** (`scripts/seo-aeo/`): scans portfolio of pages against 30+ content signals across 6 categories (On-Page SEO, Technical SEO, Schema, Featured Snippet, Conversational, AI Readiness) plus Google Lighthouse. Outputs HTML dashboard to `outputs/seo-aeo/report.html`. Run with `npm run seo` (full, ~8 min) or `npm run seo:fast` (content only, ~30 sec). Portfolio in `scripts/seo-aeo/page-portfolio.json`.
- **Author participant rule established:** Every blog post and spoke page must have Joe Mele added as a participant with role "Author" in Beamly (Authors / Participants section). Profile already exists — just connect it. Added to `docs/publishing-checklist.md`, `docs/blog-post-guide.md`, and memory. Note: Beamly renders the byline visually but does not inject it into Article schema (platform limitation, worth raising with Beamly support).
- **Existing posts needing author added:** Pinot Noir spoke, Malbec spoke, Bread & Butter review, "Should You Chill Red Wine?", "Is Josh Wine Good?" — all published without author participant. Cab Sauv spoke already updated.
- **FAQPage schema added to Pinot Noir spoke** — schema blocks generated for 5 published pages in `outputs/seo-aeo/faqpage-schema-blocks.md`. Pinot Noir done. Four remaining: Malbec, Bread & Butter, Is Josh Wine Good?, Should You Chill Red Wine?
- **Beamly re-encoding bug documented:** When a published page is edited and re-saved in Beamly, all `<span>` tags inside existing code embed blocks are HTML-encoded (e.g., badge labels show as raw `<span style="...">` text instead of rendering). Fix: after editing any page with wine cards, delete all card code blocks in Beamly and re-paste from the source file in `outputs/`. Documented in `memory/feedback_beamly.md` and `docs/publishing-checklist.md`.
- **Created `/verify-published` slash command** at `.claude/commands/verify-published.md` — runs after Joe publishes or edits any page. Checks: card re-encoding (encoded spans), FAQPage schema present, Review schema present (where applicable), meta description set, author byline visible, page title set. Closes the loop between "code pasted in Beamly" and "confirmed working on live page." Updated CLAUDE.md reference table to require this after every publish.

---

## System changes made 2026-05-03

- **Cabernet Sauvignon spoke completed:** Draft at `outputs/cabernet-sauvignon-spoke.md`, cards at `outputs/cabernet-sauvignon-wine-cards-embeds.html`. Wine list: Merlot, Bordeaux Blend, Carménère, Tannat, Rioja, Barolo. Title: "Wines Similar to Cabernet Sauvignon: Cabernet Lovers Love These Wines, Too."
- **Created `/review-wine-cards` slash command** at `.claude/commands/review-wine-cards.md` — mandatory QA step for HTML wine card files. Checks: description fragment format (predicate clauses, comparative clauses, subject-verb clauses, 4-item sentence 2, explanatory phrases), em-dashes, style tags, card count, badge assignments, bar width math, footer format, sentence 3 quality.
- **Updated `scripts/validate_spoke.js`** — added word-count check (S1 and S2 must be under 14 words) and comma-count check (S2 must have ≤2 commas / exactly 3 flavor notes). Updated Cab Sauv wine list with Carménère accent. Updated EXISTING_SPOKE_WINES for all three published spokes.
- **Enhanced `.claude/commands/review-spoke.md`** — subagent now required to use WebSearch to verify factual claims and compare wine list against expert sources. Added Carménère accent throughout.
- **Updated `docs/spoke-page-checklist.md`** — Pass 3 is now three mandatory steps in order: validate_spoke.js → /review-wine-cards → /review-spoke. Wine list corrected to include Carménère.
- **Updated `memory/feedback_spoke_pages.md`** — card format rule expanded with side-by-side correct/wrong examples and third regression documented. Subtitle rule updated with confirmed Cab Sauv subtitle.
- **Root cause for recurring card format regression:** Cards were drafted without explicitly consulting the Malbec reference. Three-layer fix now in place: /review-wine-cards mandatory step, validator word-count/comma checks, expanded memory documentation.

---

## System changes made 2026-05-01

- Corrected blog post queue: removed Meiomi (already converts at 1.18% CTR / 241 clicks — no post needed), added Portuguese wine episode as #1 SEO priority (20,154 impr, 19 clicks, 0.09% CTR)
- Added blog post threshold rule to CLAUDE.md: only propose posts where impressions >5,000 AND CTR <0.5%
- Added project priority order to CLAUDE.md: hub/spoke first, blog posts second
- Added session discipline rules to CLAUDE.md: work log is authoritative, never contradict it without new data
- Doc consolidation: 16 docs → 9. Deleted 7 obsolete files. Merged editorial-rules, social-style, episode-format into `docs/voice-and-format.md`. Folded drive-retrieval-rules into CLAUDE.md.
- Updated seo-geo-strategy.md: removed stale April calendar, updated priority table with real GSC page-level data
- Added `memory/feedback_session_discipline.md` — rules for staying on documented priorities

---

## Standing open items

- Google OAuth expires periodically — fix: `rm google_token.json` then `node scripts/setup_google_auth.js`
- GitHub repo: github.com/jammele/WinePairPodcast
