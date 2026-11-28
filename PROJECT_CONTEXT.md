# Japanese Reader — project context and operating runbook

**Last updated:** 2026-10-23 (Australia/Melbourne). **Current chosen workflow:** ChatGPT daily check-in followed by interactive, user-approved publishing. This document is the canonical entry point for new conversations in the Japanese Reader ChatGPT Project.

## What this project is

A lightweight Japanese reading, review and flashcard website for a rusty former JLPT 2級 learner. The site has interactive hidden furigana on hover, contextual English definitions on click/tap, a dated archive, review exercises with browser-local draft answers and **Copy answers** for ChatGPT, and vocabulary/kanji flashcards.

- **Live site:** https://mattatgit.github.io/japanese-reader/
- **Public website and reading content repo:** https://github.com/mattatgit/japanese-reader
- **Private learning progress repo:** https://github.com/mattatgit/japanese
- **Website content:** `docs/data/readings.json`, `docs/data/lexicon.json`, `docs/data/reviews.json`.
- **Website source:** `docs/index.html`, `docs/styles.css`, `docs/app.js`.
- **Detailed interactive publishing steps:** [PUBLISHING.md](PUBLISHING.md).
- **Private learning history:** `sessions/`, `weak-points.md`, `vocabulary.md` in `mattatgit/japanese`.

## CURRENT workflow — no separate API billing

1. A single existing scheduled ChatGPT task, **Japanese Reading Check-In**, runs at **08:00 Australia/Melbourne**, asking if the learner has time today. It produces **only a reminder**, not reading or review content. The older separate review task is disabled.
2. The reminder alternates between **reading only** and **reading + review** days; alternate-day reviews are calendar-anchored to **2026-10-23, 25, 27, …**. The learner may decline, defer, or request a reading only.
3. **Only after the learner replies affirmatively in an interactive ChatGPT conversation**, the assistant reads the latest GitHub files through the connected GitHub app and creates content. This interaction is important: a diagnostic scheduled GitHub write was blocked by OpenAI safety checks on 2026-10-23, whereas manual-chat commits worked.
4. Publish new reading text and generous word-level kana/English vocabulary to the **public** repo via authenticated GitHub content updates. Preserve existing entries and avoid duplicate dates.
5. On an agreed review day, make a review from the **last published reading not already reviewed**, not necessarily yesterday's passage; incorporate selected older vocabulary from the **private** learning repo, without revealing the user's personal errors or scores in public.
6. Verify GitHub commit, JSON validation and GitHub Pages deployment. A commit does not guarantee successful publication. After verification, return the **direct website links**.
7. When answers are copied from the website and pasted into ChatGPT, review every answer semantically as **Correct / Partly correct / Incorrect**, including what was known, what's missing, readings, collocations and examples. Commit session records and updated weak points to the **private** `japanese` repo.

## Reading and review specification

- Natural contemporary Japanese around N2 / old JLPT 2級, occasionally with specialist vocabulary.
- **Four substantial paragraphs preferred**, 3–4 permitted; approximately **300–550 Japanese characters** per passage.
- Topics: Hokkaido, Asahikawa woodworking/furniture, architecture, design, gardens and native plants, mountains, homeownership and maintenance, city hall, trades, banking, medicine, tax, utilities and positive local developments.
- Current-news readings must be independently verified via the web; otherwise use realistic illustrative scenarios, not fabricated news.
- Add hidden-on-hover furigana and contextual click/tap English glosses for **most kanji words**, including common N3/N4 words. `lexicon.json` supplies the reading widget; missing dictionary entries do not magically acquire annotations.
- No quiz embedded in the reading itself.
- Reviews: usually 6–10 questions, mixing kanji-to-kana, kana-to-kanji production, vocabulary, natural phrasing, and comprehension. Free-text evaluation belongs in ChatGPT, not exact-string browser grading.
- In review feedback, scores are secondary to nuanced diagnosis. Revisit weak points with spaced repetition.

## GitHub, Pages and privacy

- The live site currently uses **GitHub Pages branch publishing from main/docs**; normal interactive GitHub commits trigger the existing Pages deployment workflow.
- `.github/workflows/validate.yml` checks new commits.
- An **optional, inactive** API-backed GitHub Actions publisher remains in the repo (`.github/workflows/publish.yml`, `scripts/publish.py` and [AUTOMATION.md](AUTOMATION.md)). **Do not enable it, request an API key, change Pages to Actions mode, or incur separate billing** without an explicit new request.
- All personal review answers, grades, weak-point diagnostics and learning history stay in **private** `mattatgit/japanese`; no personal data or answer key should be added to the public `japanese-reader` repository.
- If the GitHub connector is unavailable or a write fails, state the blocker; never claim publication without evidence.

## Instructions for new ChatGPT conversations

Start inside the **Japanese Reader** ChatGPT Project. Project-level instructions should direct the assistant to read this document and `PUBLISHING.md` **from GitHub at the start of any publishing or development task**, rather than assuming past chat context is complete.

For a reading: “Please prepare and publish today's Japanese reading.”

For a review: “Please review these Japanese Reader answers and update my private learning history.” Then paste the copied responses.

For development: “Read the Japanese Reader runbook in GitHub and continue improving the web app.”

The scheduled task contains its own check-in instructions. Do not rely on its ability to access files uploaded to the ChatGPT Project.

## Keeping this runbook current

Whenever the website data format, publication mechanism, account permissions, deployment process or privacy model changes materially, update **this file** and the detailed `PUBLISHING.md` in the same work session. Do not record transient conversational opinions here; use it for agreed durable decisions and the actual operational state.

## Vocabulary and kanji flashcards — added 2026-11-02

- Website section: **Flashcards**, route `#/flashcards`. The static front-end (`docs/flashcards.js`) uses existing `docs/data/readings.json` and `docs/data/lexicon.json`; all subsequent reading vocabulary is available automatically without additional publishing steps.
- **Vocabulary:** Japanese word on the front; recall kana and meaning. **Kanji reading:** Japanese word on the front, restricted to words containing kanji; recall kana and meaning. Answers are revealed and the learner self-assesses.
- Scope: terms from the last seven published readings, all published readings, the full public lexicon, or a locally imported personal vocabulary list. Search filters word, kana and English.
- Ten-card sessions prioritise due and unseen cards. **Again** makes the term due for a subsequent session; **Remembered** schedules intervals of 1/3/7/14/30/60 days, separately for vocabulary and kanji modes.
- **Privacy:** the static public website neither reads the private `mattatgit/japanese` repository nor sends flashcard progress to a server. The user can locally import the private `vocabulary.md` (upload a local Markdown/text file or paste its tables); only word, kana and meaning are stored in browser localStorage, not personal grading notes. All review ratings stay local. Manual private backup transfer is available; no automatic synchronization or API key.
- GitHub Actions validation additionally runs `node scripts/test-flashcards.mjs` and syntax-checks `docs/flashcards.js` along with existing tests.
- Do not publish personal weak-point lists, scores, or learning history to the public GitHub repo in order to populate the flashcards. Importing locally is the opt-in route for private-only vocabulary.


## Saved words and private progress transfer — 2026-11-02

Reading popups include **Save to flashcards**. The **My saved words** deck works in vocabulary and kanji modes without resetting existing ratings. **Download private backup** exports saved/imported words and both modes’ ratings; **Import progress backup** validates, previews and explicitly merges it. Existing words are retained and newer per-card timestamps win; offline conflicts are not summed. Legacy local data is preserved. Backups are private plaintext, and do not include typed attempts or review drafts.

For cross-device transfer, export → attach in interactive ChatGPT → approve a concrete merge into PRIVATE `mattatgit/japanese` → download merged JSON → import on the other device. The site’s **Copy save request** guides this handoff. Nothing uploads automatically. No GitHub credentials, extra hosting or API billing are introduced. Automatic sync would require separately approved authenticated infrastructure or a trusted local helper.

The canonical schema, limits, conflict rules, private snapshot/approval procedure and verification checklist are in [PUBLISHING.md](PUBLISHING.md#saved-words-progress-backups-and-private-cross-device-transfer--2026-11-02). The offline `scripts/merge-flashcards.mjs` helper uses the same validator/merge rules; keep real result files outside this public checkout. Never publish personal results to `japanese-reader`.


## Recognition flashcards — updated 2026-11-08

Both **Vocabulary** and **Kanji reading** now show the Japanese word first, with its reading and English meaning hidden until **Show reading & meaning**. The learner recalls them mentally, reveals, then selects **Remembered** or **Again**. There is no typing field. Kanji reading restricts the deck to terms containing kanji. Existing `vocab:` and `kanji:` rating keys, saved mode preferences, lists and backup formats are preserved; prior kanji-writing ratings remain in the kanji schedule without resetting progress.

## Reading topic rotation — 2026-11-29

Rotate nine categories: Asahikawa daily life; Design & craft; Positive Hokkaido news; Sumo; Mountain life (backcountry snowboarding and hiking); Places to visit (onsen, national parks, cafés); Hokkaido history & culture; Gardens & plants (including Hokkaido Garden Trail); Life with dogs (especially central Hokkaido and cold-climate care for short-haired dogs). Aim for daily life about twice per ten readings, with flexible rotation of other topics. Avoid successive similar topics where possible. Vary styles between factual articles, cultural explanations, history, descriptive travel writing and practical illustrative scenarios. Verify factual content using reliable sources, preferably Japanese-language primary sources, and include source URLs in the intro where relevant. Use the existing topic field; do not change historical entries or the data schema. Keep reminder and review cadence unchanged.
For Life with dogs, cover winter walks, cold protection, paw care, indoor enrichment, veterinary vocabulary, registration and vaccinations, wildlife, dog-friendly travel and garden design. Verify health and legal claims against veterinary and municipal sources; avoid universal cold-exposure thresholds. Keep personal pet details out of public content.
