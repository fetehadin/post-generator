# Software Requirements Specification — Voxlace V1

| | |
|---|---|
| **Product** | Voxlace (working name) |
| **Version** | 1.8 — typed times |
| **Date** | 24 November 2026 |
| **Authors** | Fetehadin Negash, Nezira |
| **Status** | Locked. Changes go through a pull request that edits this file. |

---

## Contents

1. [Introduction](#1-introduction)
2. [Overall description](#2-overall-description)
3. [Functional requirements](#3-functional-requirements)
4. [Non-functional requirements](#4-non-functional-requirements)
5. [External interfaces](#5-external-interfaces)
6. [Data model](#6-data-model)
7. [Platform rules](#7-platform-rules)
8. [Out of scope for V1](#8-out-of-scope-for-v1)
9. [Success metrics](#9-success-metrics)
10. [Traceability to the build plan](#10-traceability-to-the-build-plan)
11. [Change log](#11-change-log)

---

## 1. Introduction

### 1.1 Purpose

This document defines what Voxlace V1 must do and how well it must do it. Every requirement has a yes/no test. The two developers use it to decide what to build, and to check when something is done.

### 1.2 Product scope

Voxlace is a web app that learns a person's writing voice from their own exported posts, daily check-ins and profile. It drafts separate posts for **X**, **LinkedIn** and **Telegram**, following each platform's rules. The user polishes every draft in a chat, approves it, picks a day (the app picks the best hour for their audience) and publishes it with one click.

V1 must prove one thing: **people actually publish the drafts it writes, with light edits.**

### 1.3 Definitions

| Term | Meaning |
|---|---|
| **Source post** | A post the user wrote in the past, imported from a platform export. |
| **Embedding** | A list of 768 numbers that represents the meaning of a text. Similar texts have close embeddings. |
| **RAG** | Retrieval-augmented generation. At draft time the app finds the user's most similar past posts and puts them in the prompt as examples. No model is trained. |
| **Voice card** | A short written summary of how the user writes on one platform, plus measured stats (length, emoji, hashtags). |
| **Summary card** | A ~150-word summary of the user's profile form and uploads, used in every prompt. |
| **Check-in** | A daily note the user writes on the chat board about what they did or think. |
| **Hand-off** | Moving an approved draft to its platform: pre-filled link (X), copy + open composer (LinkedIn), copy + open the user's channel (Telegram). Voxlace never posts by itself in V1. |
| **Thread** | One chat on the chat board: a check-in, the drafts made from it and every revision, in order (like a ChatGPT conversation). |
| **Best hours** | For one platform and day, the user's hours ranked by how active their audience is then: audience places and profession, study-based curves, and later the user's own results. |
| **Platform profile** | The rules for one platform: length limit, counting rule, tone and structure notes. Stored in the database. |
| **Fallback chain** | The ordered list of AI models the app tries when one is unavailable. |

### 1.4 References

- Pre-Build Plan (Claude Docs) — decisions, gotchas and sources behind this SRS.
- [`BUILD_PLAN.md`](BUILD_PLAN.md) — phases, task split and cycles.
- [`API.md`](API.md) — the first API contract.
- [pgvector README](https://github.com/pgvector/pgvector) · [Gemini API embeddings](https://ai.google.dev/gemini-api/docs/embeddings) · [Gemini API rate limits](https://ai.google.dev/gemini-api/docs/rate-limits) · [Telegram Bot API](https://core.telegram.org/bots/api)

---

## 2. Overall description

### 2.1 Product perspective

A new, standalone, multi-user web app (SaaS from day one, without billing). It depends on:

- **Google Gemini API** for embeddings and generation, with one extra free provider as a generation fallback.
- **A managed login provider** (Supabase Auth, used for login only; data stays in our own Postgres).
- **One Contabo VPS** the team already owns, running everything in Docker.
- **PostgreSQL + pgvector** for all data, including embeddings.
- **Static export files** the user uploads. No live reads from X or LinkedIn.

```mermaid
flowchart LR
    U[User in browser] -->|HTTPS + login token| FE[React app]
    FE -->|REST JSON| API[FastAPI backend]
    API --> DB[(Postgres + pgvector)]
    API -->|embed / generate| AI[Gemini + Groq fallback]
    FE -->|pre-filled link| X[X composer]
    FE -->|copy + open| LI[LinkedIn composer]
    FE -->|copy + open| TG[Telegram channel]
```

### 2.2 User classes

| User | Description | V1 support |
|---|---|---|
| **Builder** (primary) | A developer who ships work and wants to post about it regularly on X, LinkedIn and Telegram in their own voice. | Full |
| **Invited tester** | A builder invited by the team to try the app with their own data. | Full, invite-only |
| **Admin** | The two developers. Manage invites and platform profiles. | Via the `app.dev` commands and migrations; no admin UI |
| Other roles (designers, photographers…) | Need different profile fields. | Later |

### 2.3 Operating environment

- Modern desktop browsers (Chrome, Firefox, Safari, Edge — latest two versions). Mobile layout should work but is not tuned.
- Backend: Python 3.12+, FastAPI. Frontend: React + Vite + TypeScript on Node LTS.
- Database: PostgreSQL with pgvector (`pgvector/pgvector:pg18` image, locally and on the server).
- Hosting: one Contabo VPS running Docker Compose: Caddy (static frontend, behind the server's shared HTTPS Caddy), API, Postgres. Always on.

### 2.4 Constraints

| # | Constraint |
|---|---|
| C-1 | **No new cost.** The Contabo server the team already pays for, free-tier AI, no paid platform APIs. |
| C-2 | **No model training.** Quality comes from retrieval and prompts only. |
| C-3 | **No platform passwords, no scraping.** Only the user's own exports and official bot tokens. |
| C-4 | **X API costs money** ($0.015 per post, $0.20 with a URL), so X is hand-off only. |
| C-5 | **LinkedIn cannot be pre-filled**, so it is copy + open composer. |
| C-6 | **Telegram bot in V1, posting what the user approved** (changed 24 Nov 2026, ADR 0001; was "click only" on 23 Nov, "no bot in V1" on 22 Oct). A user may connect their channel to the app's bot (FR-36). At an approved Telegram draft's planned time the bot posts it; "Post to Telegram now" sends it at once. Nothing is posted that the user didn't approve. Replies to the bot as check-ins (FR-43) wait until after V1. Without the bot, Telegram stays a hand-off (copy the text and open the channel). |
| C-7 | **Embedding models are fixed per vector space.** Vectors from different models cannot be compared, so there is no embedding fallback. Users' posts use Gemini (768 dims); the shared inspiration pool and the originality check use a local model (384 dims). The two spaces are never mixed. |
| C-8 | **Free AI quota is shared** by every user of the project and resets at midnight Pacific time. |
| C-9 | **Free-tier Gemini data may be used to improve Google's products.** Users must be told before uploading. |

### 2.5 Assumptions and dependencies

- Users can request and download their own exports (LinkedIn takes 1–2 days to deliver).
- Users have at least ~20 past posts per platform for good style matching; below that the app warns and uses a shared example pool.
- Users click to publish on every platform, so a suggested time must fall inside the hours they can post.
- The Contabo server stays up; Docker restarts crashed containers (`restart: unless-stopped`).

---

## 3. Functional requirements

**Priority:** **Must** = V1 core, required before inviting testers. **Should** = V1 stretch, added once the core works.

### 3.1 Import and embeddings

| ID | Requirement | Priority | Test |
|---|---|---|---|
| FR-1 | The user can upload an X archive, a LinkedIn archive and a Telegram export. The app reports how many posts it parsed from each. | Must | Import a sample of each; counts match the file. |
| FR-2 | Import skips replies, reposts and empty posts. Re-importing the same file creates no duplicates. | Must | Import twice; row count is unchanged. |
| FR-3 | A malformed file is rejected with a readable error, and nothing is half-saved. | Must | Upload a broken file; no rows are added. |
| FR-4 | Every imported post is embedded and stored with its user, platform and original date. | Must | After import, no post lacks an embedding. |
| FR-39 | The importer reads only the posts file from each export and discards everything else. | Must | Upload a full X archive; only posts are stored. |
| FR-44 | Import skips posts carrying any hashtag on the user's editable excluded list (default: religious, personal-life and shared-content tags), and embeds the best ~1,000 posts first, ranked by reactions and recency; the rest stay queued. | Must | Import a channel with #Family posts; none are stored. Import 2,000 posts; drafting works after the first 1,000 are embedded. |
| FR-32 | If the embedding service is unavailable, imports are queued and retried. The app never switches embedding models by itself. | Must | Block the embedding call; the import resumes later with no mixed vectors. |

### 3.2 Voice, profile and settings

| ID | Requirement | Priority | Test |
|---|---|---|---|
| FR-5 | The app builds a voice card and style stats per user and platform, and warns when a platform has fewer than 20 posts. | Must | Import 10 posts; the warning appears. |
| FR-17 | A new user fills in an "About you" form: role, experience level, discipline, stack, current projects (each with a name, one line and a link), focus areas, posting goal, topics, facts the AI may use, avoid list, voice words, emoji and hashtag habits, links and portfolio. Every field stays editable on the Profile page. | Must | Fill, reload, edit one field; values persist. |
| FR-18 | The app summarises the form and any uploads into a ~150-word summary card, shows it, and lets the user edit it before it is used. | Must | Edit the card; the next prompt log contains the edited version. |
| FR-22 | Profile has a section per platform showing the platform rules, the user's voice card with its stats, and pinned example posts. | Must | Open each tab; all three parts show. |
| FR-23 | Platform rules (limit, counting rule, tone and structure notes) live in the database, not in code. In V1 the team changes them with a migration; there is no edit screen (decided 22 Oct 2026). | Must | Change the X tone note in a migration; the next prompt log shows it. |
| FR-24 | Each user sets a language (or "same as my posts"), and prompts, voice cards and drafts use it. | Must | Set another language; the draft comes back in it. |
| FR-25 | The user can pin posts as examples and exclude posts from being used as examples. | Must | Exclude a post; it never appears in retrieval. Pin one; it always does. |
| FR-26 | The user can edit a voice card by hand, and regenerating it keeps those hand edits. | Must | Edit a line, regenerate; the line survives. |
| FR-33 | The user tells Voxlace who reads them (chips such as Developers, Founders or Students, or their own words), their discipline and the hours they can post. Asked once in About you (3 Dec 2026; it used to be per platform, with up to three places and shares), editable on the Profile page. Drafts know it too: the prompt's "Who is writing" names up to five of them, in plain words, and asks for a post they follow without addressing them as a group; with none picked the prompt is unchanged. | Must | Pick Students in About you; the best hours lean to the evening, and the next draft's prompt says the readers are mostly students. |
| FR-20 | The user can upload a resume (PDF or DOCX) and enter a portfolio or website address, and the app extracts the text. | Must | Upload a sample resume; the extracted text appears. |
| FR-21 | Before any extracted text goes to the AI, phone numbers, email addresses and street addresses are removed, and the user reviews the cleaned text. | Must | Upload a resume with a phone and email; neither appears in the prompt log. |

### 3.3 Drafting

| ID | Requirement | Priority | Test |
|---|---|---|---|
| FR-6 | The user can save a daily check-in with a date, then view, edit and delete it. | Must | Create, edit and delete one. |
| FR-7 | Generating a draft needs a platform and a topic or a check-in. It retrieves only that user's posts for that platform. | Must | Generate for user A; no post from user B appears in the prompt log. |
| FR-8 | X, LinkedIn and Telegram each have their own generate action. | Must | Generate for one platform; the other two are untouched. |
| FR-9 | Each draft shows a live length count using that platform's rule, and blocks copy or publish when over the limit. | Must | Paste a 300-character draft for X; it is flagged. |
| FR-10 | An edit instruction revises the current draft, and earlier versions stay available. The user can also edit the text by hand. | Must | Ask "shorter"; a new version exists and the old one is viewable. |
| FR-40 | Drafts are polished in a chat, ChatGPT-style. The assistant knows the user's voice card, profile, platform rules and the day's check-in. Every reply that changes the text appears as a **new full draft** in the thread (and is a new version). It can revise only a selected sentence, write the same post for another platform (a new draft, the original untouched), and asks a question instead of inventing a missing fact. | Must | Ask "mention my other project" with two projects in the profile; it asks which one. Select one sentence and ask "fix this"; only that sentence changes. |
| FR-41 | **Structure from inspiration** (rewritten 19 Nov 2026). A shared pool per platform holds the team's templates and posts by creators, imported for their **structure only** (hook, arc, rhythm, length, ending): never shown to users, never a source of facts, topics or wording. Each post is tagged by the free LLM (hook type, a topic-free structure line, tone, goal, author's field) and embedded with the local model. A draft gets the 3 best examples on its platform: for developers by closeness of topic, for every other field by closeness of structure, so a doctor's draft borrows a shape, not a developer's jargon. Platforms are never mixed. | Should | Draft as a nurse on LinkedIn: the prompt has 3 LinkedIn examples labelled "structure only" and the draft has no developer terms. Run the backfill twice: the second run tags and embeds nothing. |
| FR-49 | **Originality check** (19 Nov 2026). After a draft is written, it is embedded with the local model and compared with its shape examples. Above the similarity threshold (`ORIGINALITY_THRESHOLD`, default 0.9 cosine), it is rewritten once with the example named; the less similar version is kept, and if it is still above the threshold the draft is shown with a notice. The lexical check (6+ copied words, invented numbers) still runs first. | Should | Return an example's meaning in other words: one rewrite follows and the log keeps its prompt; return it again: the card has the notice. |
| FR-46 | The chat board keeps one thread per conversation: the check-in, the drafts made from it and every revision. Past threads are listed in the sidebar, newest first, and reopen where they stopped. | Must | Generate for two platforms, revise one, reload; the thread shows all three cards in order. |
| FR-55 | **Chat actions** (27 Nov 2026): each chat in the sidebar has a menu: Rename, Regenerate title (the AI names it from the check-in; counts toward the daily limit), Pin (pinned chats stay on top), Archive (folded under "Archived", restorable) and Delete. Deleting asks first, removes the chat and its unapproved drafts, and keeps approved, scheduled and posted drafts in Drafts and the Calendar. | Should | Pin one chat; it lists first. Delete a chat with one scheduled draft; the draft is still on the calendar. |
| FR-56 | **Amharic quality** (27 Nov 2026): Amharic drafts read as written by an Amharic speaker, not translated: correct grammar, natural wording, the platform's tone. A draft is Amharic when the user pressed **Write it in Amharic**, else when their language setting (FR-24) is Amharic, else when the check-in or post given is mostly Ethiopic script; otherwise it is English with the normal prompt. Mixed writers keep English words where their own posts do. **Write it in Amharic / Write it in English** on a draft rewrites it in the user's voice with the same facts (FR-19), not a literal translation. The model is chosen by a blind test first: Gemini Flash (today's prompt, the baseline), Gemini Flash with an Amharic prompt, Groq's gpt-oss-120b with the Amharic prompt (Gemini Pro was dropped on 28 Nov 2026: its free-tier quota is 0), and Addis AI if its free plan allows; free models only. 25 cases (10 pure Amharic, 10 mixed, 5 rewrites) across X, LinkedIn and Telegram, scored 1–5 by both developers on grammar, natural, tone and sounds like me; the winner beats the baseline by at least 0.5 with zero invented facts. The test may use the developer's own posts, kept in `samples/private/` and never committed. If a non-Gemini winner fails, the draft falls back to Gemini Flash with the Amharic prompt; every prompt is logged (FR-31, rule 9). | Should | Run the eval: the scoring sheet names a winner by the rule above. Then press Write it in Amharic on an English draft: it comes back in natural Amharic with the same facts and fits the X weighted count. |
| FR-11 | Every draft is labelled AI-generated and has a status the user sets: draft, approved, published, discarded. | Must | Change the status; it persists after reload. |
| FR-19 | A draft may state facts only from the summary card, the day's check-in, or GitHub items the user approved. | Must | Request a draft with an empty check-in; it invents no metrics or projects. |
| FR-31 | Draft generation tries an ordered list of models from configuration, moves to the next when one is unavailable, rate-limited or removed, and records which model wrote each draft. | Must | Disable the first model; the draft arrives and names the second. |
| FR-14 | **GitHub → daily dev drafts** (rewritten 20 Nov 2026; optional). Connect with GitHub OAuth (no scopes, public activity; never a typed username), and optionally the Voxlace GitHub App for private repos (read-only: contents, pull requests, metadata). Each repo has "OK to mention publicly", on for public and off for private repos; a repo that isn't OK is never named, sent to the AI or used. Public activity is synced each evening (commits API + PR search); private activity arrives by signed webhooks. Only the user's own commits, PRs and releases are kept, never code diffs, with secrets scrubbed. Stage 1 scores the day with rules (noise dropped; merged PRs, described PRs, releases, new repos, feature verbs, themes, first activity and streaks add points; weights and thresholds in settings) and below the threshold says "Nothing worth posting today" with no AI call. Stage 2 asks the AI for `{worth_posting, reason, angle}`; worth it → drafts in a thread "Suggested from your GitHub" at the user's evening hour in their time zone, listing what they're based on. Frequency: daily (with a Friday recap of small wins), weekly, or highlights only. "Want to post anyway?" on quiet days. Discarded suggestions are counted. Disconnect removes the token, the installation link and all GitHub data. Never posts by itself. | Should | Connect, push a typo fix: "Nothing worth posting today", no AI call. Merge a described PR: an evening thread with drafts and its PR listed. A private repo stays out until allowed. Disconnect: no GitHub rows remain. |

### 3.4 Calendar, scheduling and publishing

| ID | Requirement | Priority | Test |
|---|---|---|---|
| FR-12 | An approved draft is handed off when the user posts it. **X:** opens the composer pre-filled. **LinkedIn:** copies the text and opens the composer. **Telegram:** copies the text and opens the user's channel (`t.me/<channel>`; the channel name is set in Profile). Then "Posted" marks it published. | Must | Hand off one draft per platform; each behaves as described and the text arrives intact. |
| FR-13 | The user can place a draft on a calendar date and time and move it, and the app marks it due when the time arrives. | Must | Drag a draft to another day; it saves. |
| FR-35 | A due post shows a reminder in the app's notification panel. A post still not "Posted" 30 minutes after its time moves to a **Missed** list with "Post now" and "Reschedule". | Must | Schedule an approved draft for the next minute; within 2 minutes it shows as due, and 30 minutes after its time it shows under Missed. |
| FR-42 | The user sets daily check-in reminders (days and a local time). From that time the app shows the reminder in its notification panel, and stops for the day once there is a check-in. | Must | Set a reminder for the next minute; it shows within 2 minutes, and disappears after a check-in. |
| FR-43 | Replying to a reminder in the Telegram bot saves the reply as that day's check-in and offers a draft back in the same chat. | Later (after V1) | Reply to the bot; the check-in appears on the chat board. |
| FR-36 | A user connects a Telegram channel to the app's bot in Telegram: "Connect Telegram" pairs the accounts through a one-time link, then one tap opens Telegram's channel picker with the admin rights filled in; the channel connects by itself, with no typing. At an approved Telegram draft's planned time the bot posts it (at most 30 minutes late, else it is missed), and "Post to Telegram now" sends it at once; either way it is marked Posted, exactly once. The app says when the bot can't post (no "Post messages" right, or removed), and that draft shows as missed with the reason. | Should (V1, since 23 Nov 2026) | Connect a channel; approve a draft for in two minutes; it appears once, on time. Remove the bot's post right; the next one is missed and says what to turn on. |
| FR-58 | **Attachments on a draft** (28 Nov 2026; rewritten 3 Dec 2026, ADR 0003): a draft can carry up to 4 pictures (JPEG, PNG or WebP, at most 10 MB each), or 1 video (MP4 or MOV, at most 50 MB), or 1 PDF (at most 50 MB; LinkedIn and Telegram only, X can't post documents). They are added with the paperclip in the message box, by dragging or by pasting, show as small cards with ✕, and can be removed or reordered while the draft is not yet Posted. The draft card previews them as the platform shows them. **The file stays in the browser that added it, never on our server**; the server keeps only its kind, type, size, name and fingerprint. On another device the draft says "Added on another device". The browser re-draws each picture, which drops hidden data such as GPS location; for video and PDFs it warns "Videos and PDFs can hold your location. Check before posting." A file is deleted from the browser when its draft is Posted, discarded or deleted, or 30 days after it was added. Guests can attach too. **The AI may read an attachment:** each one has an "AI reads this" chip, on by default. The free AI reads at most one picture of up to 2 MB per draft; bigger pictures, PDFs and video are read only with the user's own key (FR-48), when its provider can read that kind (otherwise the chip says "Your AI can't read videos" and the draft is written from the text). A draft says only what is plainly visible or written in an attachment, never a name, place or number the user didn't give (rule 10), and its prompt log records each one read without the file (rule 9). **Telegram:** "Post to Telegram now" sends the files with the text as the caption in one message (album for 2–4 pictures), passing through the server without being saved, so a Telegram draft with an attachment is limited to 1,024 characters. A *scheduled* Telegram draft with an attachment isn't sent by the bot: at its time it becomes Due, like an X draft. **X and LinkedIn:** each picture has Copy and Download; "Open in X" also copies the first picture and says "Press Ctrl+V to add your picture". A video or PDF has Download and "Drag it into X / LinkedIn". | Should | Attach 2 pictures to a Telegram draft and press Post to Telegram now: one album with the caption arrives, and no file was written on the server. Schedule it instead: at its time it is Due. Attach a 3 MB picture without an own key: the chip says the free AI reads pictures up to 2 MB. Open the draft on another browser: "Added on another device". Type 1,100 characters on a Telegram draft with a picture: over the limit. |
| FR-16 | **Timing** (rewritten 3 Dec 2026): the app ranks each day's hours per platform by audience activity, from study-based curves per platform and weekday, reshaped by who reads the user (asked once in About you; several answers are averaged), and only hours the user can post. Each platform is timed **International** (the platform's readers worldwide, by region, stored in `platform_regions`) or **Local** (the user's own time zone). The app picks Local when at least half of the user's posts on that platform are in a local script such as Amharic (their imports, else their last 20 drafts, with at least 5); otherwise International. The user can switch it, and their choice sticks. With International on, the user may pick up to five region chips (Americas, Europe & West Africa, East Africa & Middle East, South Asia, East Asia & Oceania) to narrow it; the regions keep the platform's real shares. Times are shown in the user's own zone, with no reason line. | Must | Import mostly-Amharic Telegram posts: Telegram shows Local. Switch X to International and pick only Americas: the best hours move to the user's evening. |
| FR-45 | Approving a draft asks only for the **day**. The app picks the hour: the first post on that platform that day gets the best hour, the second the next best that keeps a minimum gap (2 hours on X, 3 on Telegram, 4 on LinkedIn), and so on. The user can change the time. | Must | Approve two X drafts for the same day; they get the best and second-best hours, at least 2 hours apart. |
| FR-34 | Posting-time suggestions start from study-based defaults and blend in the user's own archive data once they have at least 50 posts with engagement numbers on that platform. | Must | Import 60 posts with likes; the suggestion cites the user's own data. |

### 3.5 Accounts, limits and privacy

| ID | Requirement | Priority | Test |
|---|---|---|---|
| FR-27 | Users sign up and log in through a managed login provider, and every API call is tied to the logged-in user. Besides email and password, "Continue with Google" (added 27 Nov 2026) uses Google's own button on our domain and Supabase's ID-token sign-in with a nonce; a Google login for an email that already has an account signs in to that account. | Must | Call the API logged out; it returns 401. |
| FR-28 | Anyone can sign up (decided 5 Nov 2026). An `INVITE_ONLY` setting brings back the invite gate: an invite code or an allow-listed email. | Must | Sign up with no code: admitted. With `INVITE_ONLY=true`: refused. |
| FR-29 | A user can never read another user's posts, drafts, profile or uploads, through the app or the API. | Must | As user B, request user A's draft; 403 or 404. |
| FR-30 | Each user has daily limits on drafts and embeddings, shown in the app. | Must | Pass the limit; a clear message, other users unaffected. |
| FR-37 | Before any upload, a new user sees a short privacy notice and must accept it. The full privacy policy (`/privacy`) and terms of use (`/terms`) are public pages, linked from the notice, log in, sign-up and the guest home page (added 26 Nov 2026, needed for Google sign-in's consent screen). | Must | Skip the notice; uploads are blocked. |
| FR-38 | A user can export and delete all their data. | Must | Delete; every post, draft, profile and upload row is gone. |
| FR-47 | **Guest mode** (decided 5 Nov 2026; at `/try` since 29 Nov 2026, logged in it opens the app): without logging in, anyone can write what they did, get a draft per platform, revise it and copy it. Nothing of theirs is stored on the server: the drafts stay in their browser with a signed receipt (the draft, its exact prompt and model). Approving, scheduling, importing and history ask them to log in, and at login their guest drafts become one chat in the account, with the prompt logs rule 9 needs. Guests are limited per visitor (hashed IP) and in total per day. | Must | Draft as a guest: no draft, check-in or prompt row exists. Log in: the drafts appear as one chat with their prompts. A changed receipt is refused. |
| FR-48 | **Your own AI keys** (decided 19 Nov 2026, widened 20 Nov 2026): optional; a user may add an API key from Groq, Google Gemini, OpenAI, Anthropic, OpenRouter or Mistral in Profile, and pick a model (empty = a default per provider, from settings). The form says a ChatGPT Plus / Claude Pro / Gemini subscription is not an API key and links to each provider's key page. **Add an API key** (20 Nov 2026; called "API key" in the app since 24 Nov 2026, not "free key"): one paste field detects the provider from the key's prefix and checks it at once; below it, cards for the free providers (Gemini, Groq, OpenRouter) with a "Get free key" link, three steps and one honest note. When a draft hits the daily limit or the free models are busy, a dismissible nudge ("Maybe later" hides it for 7 days; never in the first session) offers the same field inline and retries the failed drafts once the key works. The key is checked before saving with a free models-list call (a tiny call when a model is chosen), refusals say invalid_key, quota_exceeded or region_or_age_blocked in plain words, it's stored encrypted, shown only masked ("sk-…a9F2"), never exported, and deleted for good on removal. Drafts, revisions and cards try the user's keys first (newest first), then the free chain; when the user's key fails, the draft says "Your key failed, used the free model instead." Drafts on the user's key don't count towards the daily limit (FR-30); past the limit, a user with a key drafts on their key only. Embeddings always use Voxlace's key and model (C-7). | Should | Save a wrong key: refused with the reason, nothing stored. Save a working key: the next draft's log says `own`. Revoke it: the next draft says the key failed and comes from the free model. User B never sees or uses A's key. |
| FR-50 | **Homepage** (24 Nov 2026; redesigned 29 Nov 2026 as a product tour led by the motto): a logged-out visitor at `/` learns what Voxlace does, who it is for and what to do next. The headline is the motto, "Drafts in your voice. You approve every post.", over a window of the app replaying one check-in into a draft per platform and one approval. Then how it works in three steps, where each platform's post goes, what Voxlace never does, twelve questions and answers, and a closing call. Every call to action is one of two: **Try it free** (the guest box at `/try`, FR-47) or **Create an account**. The homepage has no writing box of its own. It is prerendered, so its text and Privacy and Terms links read without JavaScript. No testimonials until there is real beta feedback, and Amharic is promised only once it is checked end to end. | Should | Open `/` logged out at 360px and 1440px: the motto and both buttons show without scrolling. Try it free opens `/try`; Create an account opens sign-up. Every FAQ answer matches what the app does. With reduced motion the window shows the finished scene. |
| FR-51 | **Command bar** (24 Nov 2026): Ctrl/⌘+K, or the search button in the sidebar or phone header, opens one search box over every place and a few actions: new chat, each platform's drafts, the calendar, past check-ins, import, each Profile tab, switch the theme and the eight most recent chats. Typed words narrow it (all words, any order), arrows move, Enter goes, Esc closes. Ctrl/⌘+J jumps to the page's message box. It only moves the user around: nothing is approved or posted from it (rule 4). | Should | Press Ctrl+K, type "tele dra", press Enter: Telegram drafts open. Press Ctrl+J in a chat: the "Ask for a change" box has focus. |
| FR-52 | **Typed times** (24 Nov 2026): the approve and change-time field also takes a typed time on the user's own clock: a day word (today, tonight, tomorrow), a weekday ("wed", "next fri"), a date ("26 nov", "2026-12-01"), a clock time ("2pm", "14:30", "at 9") or a part of the day ("evening"), or "in 2 hours". It fills the date-and-time field and repeats the result in words ("Thu 26 Nov, 18:00 your time") before anything is approved; a time that has passed can't be approved; anything it doesn't understand says so and changes nothing. English only for now. Sent to the API as UTC (rule 6). | Should | In Addis Ababa, type "tomorrow 18:00": the field shows it, Approve sends tomorrow 15:00Z. Type "whenever": "Not sure what that means". |
| FR-53 | **Profile strength** (24 Nov 2026): Profile shows how complete the profile is as a percentage, weighted by how much each item improves drafts (posts imported 25, summary card 20, profession 10, projects 10, audience places 10, resume or portfolio 10, working on 5, getting better at 5, any connection 5), with the next missing item as a link. A small ring by the Profile link shows it too; both hide at 100%. The profession field takes several professions as chips. | Should | Fill the profession; the percentage rises by 10 and the next step changes. |
| FR-54 | **Weekly plan** (3 Dec 2026): the user can set how many posts a week they mean to make on each platform (0–21; 0 = no plan). The number stays from week to week until changed. The Calendar shows "Your plan this week" for this week only, with "2 of 3 posted" per planned platform, where posted means drafts marked Posted from Monday to Sunday on the user's clock. Until a number is set, only a quiet "Plan your week" link shows. No reminders about the plan yet. | Should | Set Telegram to 3 and mark one Telegram draft Posted: the Calendar shows "1 of 3 posted"; next Monday it shows "0 of 3 posted". |
| FR-15 | The app records, for each draft, whether it was published and how much it was edited, and shows a weekly publish rate. | Should (recording is Must) | Publish two of four drafts; the page shows 50%. |

---

## 4. Non-functional requirements

| ID | Category | Requirement | Test |
|---|---|---|---|
| NFR-1 | Cost | V1 adds no cost beyond the existing Contabo server: free-tier AI, no paid APIs. | Billing pages show $0 after a week of use. |
| NFR-2 | Setup | One command starts the database on a fresh machine; the README documents the rest. | A new clone runs with `docker compose up` plus the README steps. |
| NFR-3 | Performance | A draft returns within 20 seconds in normal conditions. | Time ten drafts. |
| NFR-4 | Resilience | When the AI service rate-limits (HTTP 429), the user sees a clear message and loses no input. | Simulate a 429; the text box keeps its content. |
| NFR-5 | Security | Secrets live in `.env`, are never committed, and `.env.example` documents them. | A repository search finds no keys. |
| NFR-6 | Safety | The app never asks for a social platform password and never publishes without the user's explicit approval. | Code review: no password field; every send traces to an approval. |
| NFR-7 | Privacy | Each user's posts and edits are used only for that user's drafts. | The FR-7 test passes for both users. |
| NFR-8 | Quality | Parsers have automated tests using anonymised sample exports, run in CI. | The suite runs in CI and passes. |
| NFR-9 | Maintainability | AI providers, model names and the embedding model are set in configuration, not scattered in code. | Change a model name in one place; the app uses it. |
| NFR-10 | Privacy | A user can delete all their imported data, including embeddings. | Run the delete; posts and embeddings are gone. |
| NFR-11 | Privacy | Raw uploaded files are never sent to the AI service. Only cleaned text the user reviewed may be sent. Raw files are deleted after parsing. | Inspect outgoing AI requests during an upload; no file content beyond cleaned text. |
| NFR-12 | Security | Portfolio and website fetching accepts only public addresses and stops after a short timeout. | Enter a localhost address; it is rejected. |
| NFR-13 | Security | User data is isolated in the database (row-level security), not only in app code. | Query as user B; user A's rows are not returned. |
| NFR-14 | Reliability | Imports whose embedding failed are retried in the background every few minutes without anyone opening the app, and two API processes never embed the same user at once. | Block the embedding call, unblock it, close the browser; the import finishes. |
| NFR-15 | Observability | Every draft stores its exact prompt, model and provider. | Open any draft's prompt log. |
| NFR-16 | Time | All times are stored in UTC and shown in the user's time zone. | Change the user's time zone; calendar times shift, stored values do not. |
| NFR-17 | Recoverability | The database is backed up nightly to storage off the server, and a restore has been tested. | Restore last night's backup into a fresh container; row counts match. |
| NFR-18 | Security | The server accepts SSH by key only, exposes only ports 80/443/SSH, and Postgres is not reachable from the internet. | Port scan from outside shows only 22, 80, 443. |
| NFR-19 | Security | Secrets users give the app (their AI keys) are encrypted at rest with keys held only in the server environment, never logged, and never returned by the API. Rotation keeps old rows readable. | A database dump contains no readable key; the API and logs never show one. |
| NFR-20 | Observability | Every AI call (generate or embed, users' and guests') is logged with its purpose, model, key source, attempts, time and token counts, never its text. A model that keeps failing is skipped for a while instead of slowing every request (circuit breaker). | `python -m app.dev ai-report` lists the last week's calls; with the first model down, a draft no longer waits on it. |

---

## 5. External interfaces

### 5.1 User interface

| Screen | Purpose |
|---|---|
| Sign in / invite | Managed login + invite code. |
| Onboarding | Privacy notice → pick platforms → export upload (or skip) → role, focus, audience profession and places → first draft. |
| Chat board (home) | "What did you do today?" with Save and Generate; Generate asks for platforms; drafts and every revision appear as cards in one thread (FR-40, FR-46). Approve asks for the day; the app picks the hour (FR-45). |
| Left sidebar | Chat (new chat and past threads), Drafts (X · LinkedIn · Telegram), Calendar; Profile at the bottom; light/dark toggle. |
| Right sidebar | Notifications (due posts, check-in reminder) and Missed posts (FR-35, FR-42). On mobile, a bell. |
| Drafts | One list per platform; each draft has Reschedule, Copy now (hand-off) and Delete; Edit opens its thread. |
| Calendar | Month (rows are weeks), week (columns are days, rows hours) and day (rows are hours) views; drag to reschedule; Edit opens the thread. |
| Profile | About you, work and facts, resume and portfolio, audience per platform (profession and places, editable), when you can post, voice and posts per platform, reminders, Telegram channel name, usage, export/delete. |

### 5.2 Software interfaces

| Interface | Direction | Use |
|---|---|---|
| Gemini API (`google-genai` SDK) | Out | `gemini-embedding-2` at 768 dims for embeddings; Gemini Flash for drafts, summaries and voice cards. |
| Groq API (OpenAI-compatible, over `httpx`) | Out | Generation only, when every Gemini model fails (FR-31). |
| Supabase Auth (or Auth0) | In/Out | Login; backend verifies the JWT on every request. |
| X web intent | Browser | `https://x.com/intent/tweet?text=…` pre-filled composer. |
| LinkedIn | Browser | Open the share composer; text goes via clipboard. |
| Telegram | Browser | Open `https://t.me/<channel>`; text goes via clipboard. |
| Background loop | Internal | Runs inside the API process every 5 minutes: retries waiting embeddings (NFR-14). Reminders and missed posts are worked out when the app asks, so nothing is sent. |
| Portfolio fetch | Out | One GET of a public page the user entered (NFR-12). |
| GitHub REST API | Out | (Should) Public commits and PR titles for the day. |

### 5.3 Embedding format rules

- Request `output_dimensionality=768`.
- Stored posts: `title: none | text: <post>`. Queries: `task: search result | query: <topic>`.
- One content object per post. A plain list returns **one merged** embedding.
- The inspiration pool and the originality check use the local model instead (C-7): 384 dims, `passage: <text>` for stored text and `query: <text>` for searches (e5 models).

---

## 6. Data model

All tables except `exemplar_posts`, `platform_profiles`, `posting_curves` and `invites` carry `user_id`, protected by row-level security.

```mermaid
erDiagram
    users ||--o{ source_posts : owns
    users ||--o{ voice_cards : has
    users ||--o{ checkins : writes
    users ||--o{ drafts : owns
    drafts ||--o{ draft_versions : has
    drafts ||--o{ prompt_logs : logs
    users ||--|| profiles : has
    users ||--o{ uploads : has
    users ||--o{ platform_settings : sets
    users ||--o{ provider_usage : uses
    users ||--o{ threads : chats
    threads ||--o{ drafts : holds
    users ||--o{ imports : runs
    drafts ||--o{ draft_messages : chats
    users ||--o{ inspiration_posts : collects
    users ||--o{ reminder_settings : sets
    invites |o--o| users : "used by"
```

| Table | Main columns | Purpose |
|---|---|---|
| `users` | id (from login provider), email, name, timezone, language, privacy_accepted_at, created_at | Accounts. |
| `source_posts` | id, user_id, import_id, platform, origin (import, voxlace), text, posted_at, external_id, likes, reposts, pinned, excluded, embedding `vector(768)`, embedding_model | Imported history, plus drafts the user published through Voxlace. Unique on (user_id, platform, external_id). |
| `imports` | id, user_id, platform, status, parsed, skipped (JSON), embedded, error, created_at, finished_at | One row per upload; progress for `GET /imports/{id}`. |
| `voice_cards` | user_id, platform, card_text, hand_edits, stats (JSON), updated_at | Style summary and measured habits. |
| `checkins` | id, user_id, day, text, created_at | Daily notes. |
| `threads` | id, user_id, title, checkin_id, created_at, updated_at | One chat on the chat board (FR-46). |
| `drafts` | id, user_id, thread_id, source_draft_id, checkin_id, platform, topic, status, scheduled_for, published_at, attachments, created_at | One row per post in progress. `source_draft_id` links a version written for another platform. `attachments` (FR-58, ADR 0003) lists each attachment's kind, type, size, name and SHA-256, never the file. |
| `draft_versions` | id, draft_id, text, instruction, model, created_at | Every revision. |
| `prompt_logs` | id, draft_id, draft_version_id, prompt, model, provider, key_source (own, default), created_at | Exact prompt behind each draft and each revision, and whose key wrote it. |
| `user_ai_keys` | user_id, provider (google, groq), sealed_key, last4, status (active, rejected), last_error, last_used_at, created_at, updated_at | The user's own AI keys, encrypted (FR-48, NFR-19). |
| `ai_calls` | id, user_id (null for guests), purpose, kind (generate, embed), ok, provider, model, model_version, key_source, error, attempts, routes_tried, latency_ms, prompt_tokens, output_tokens, thinking_tokens, items, created_at | One row per AI call, no text (NFR-20). Users read only their own; the team reads all as the table owner. |
| `draft_messages` | id, thread_id, draft_id, role (user, assistant), text, draft_version_id, created_at | The thread's conversation (FR-40, FR-46). |
| `inspiration_posts` | id, user_id, creator, platform, text, post_type, likes, posted_at, embedding | Posts from creators the user admires, **per platform** (a Telegram channel only inspires Telegram drafts); structure examples only (FR-41). Never shown to other users. |
| `reminder_settings` | user_id, days, local_time, enabled | Check-in reminders, shown in the app (FR-42). |
| `profiles` | user_id, role, seniority, stack, current_projects, projects (JSON), focus, goal, topics, facts, audience, avoid_list, voice_words, emoji_habit, hashtag_habit, links, portfolio_url, discipline, usual_hours, post_window_start, post_window_end, days_off, language, excluded_hashtags, summary_card | About-you form, summary card and import exclusions; editable any time from the Profile page. |
| `platform_settings` | user_id, platform, x_premium, audience_places (JSON: time zone + share), audience_profession, goal, posts_per_week, channel | Who each audience is and where it lives; the Telegram channel name for hand-off. |
| `posting_curves` | platform, audience, weekday, hours (24 scores), source | Study-based activity by local weekday and hour, per platform and audience profession (FR-16, FR-34). Shared seed data. |
| `uploads` | id, user_id, kind (resume, portfolio), source, cleaned_text, removed (JSON counts), reviewed_at, created_at, updated_at | Cleaned text only; the raw text is never stored. Only reviewed text reaches the AI (FR-21). |
| `platform_profiles` | platform, char_limit, media_char_limit (with an attachment; Telegram 1,024), counting_rule, tone_notes, structure_notes, updated_at | Shared, editable platform rules. |
| `exemplar_posts` | id, platform, post_type, position, text, source (template, creator), author, text_hash, hook_type, structure, tone, goal, source_profession, tagged_at, embedding `vector(384)`, structure_embedding `vector(384)`, embedding_model, created_at | The shared inspiration pool per platform (FR-41): the team's templates and creators' posts, for structure only. Never shown to users. HNSW cosine indexes on both vectors. |
| `invites` | code, email, used_by, created_at | Who may sign up. |
| `provider_usage` | id, user_id, provider, model, purpose, status, created_at | Limits and fallback debugging. |
| `telegram_link_tokens` | token_hash (SHA-256), user_id, expires_at, used_at, created_at | One-time links that pair a Voxlace account with a Telegram account (FR-36). |
| `telegram_accounts` | user_id, tg_user_id (unique), tg_username, created_at | Which Telegram user this account is (FR-36). |
| `telegram_channels` | user_id, chat_id (unique), title, username, can_post, created_at | The channel the bot may post to, one per account (FR-36). |

**Indexing:** start with no vector index. pgvector's exact search is fast enough for a few thousand rows per user. Use B-tree indexes on `(user_id, platform)`. Query shape: `ORDER BY embedding <=> :q LIMIT :n`.

---

## 7. Platform rules

Seed values for `platform_profiles`, as of October 2026.

| Platform | Limit | Counting rule | V1 hand-off |
|---|---|---|---|
| X | 280 (25,000 with Premium) | Weighted (twitter-text v3): each URL = 23; Ethiopic (Amharic), CJK and emoji characters = 2 | Pre-filled compose link |
| LinkedIn | 3,000 | Plain count; ~210 characters show before "see more" | Copy + open composer |
| Telegram | 4,096 (1,024 with an attachment: Telegram's caption limit, FR-58) | Plain count | Copy + open the user's channel |

---

## 8. Out of scope for V1

- Billing, paid plans, teams, admin dashboard.
- Automatic posting to X and LinkedIn through their APIs.
- The Telegram bot's automatic sends at the scheduled time and replies as check-ins (FR-43). Planned after V1; channel connect and "Post now" (FR-36) are in V1.
- Reminders outside the app (Telegram DM, email, browser push).
- Trend feeds, niche outlier tracking, reply queues.
- AI-generated images.
- Model fine-tuning.
- Profile fields for non-developer roles.
- Natural-language bulk commands ("create four posts for this week").
- LinkedIn analytics import.

---

## 9. Success metrics

| Metric | Definition | Target to beat during beta |
|---|---|---|
| **Publish rate** (primary) | Published drafts ÷ generated drafts, per user per week | Set before beta starts (suggested ≥ 40%) |
| Edit intensity | Character difference between first version and published text | Trending down per user over time |
| Activation | Users who import an export and generate a first draft in their first session | Most invited testers |
| Weekly habit | Users who generate again within 7 days, unprompted | Set before beta starts |

---

## 10. Traceability to the build plan

| Phase in [`BUILD_PLAN.md`](BUILD_PLAN.md) | Requirements delivered |
|---|---|
| 0 — Foundations | NFR-2, NFR-5, NFR-8 (CI), NFR-9 |
| 1 — Core voice loop (Telegram) | FR-1 (Telegram), FR-2, FR-3, FR-4, FR-7, FR-39, FR-44, NFR-15 |
| 2 — Accounts and isolation | FR-27, FR-28, FR-29, FR-37, NFR-7, NFR-13, NFR-18 |
| 3 — All platforms and voice | FR-1 (X, LinkedIn), FR-5, FR-9, FR-17, FR-18, FR-20, FR-21, FR-22–FR-26, FR-33, FR-41, NFR-12 |
| 4 — Drafting workflow | FR-6, FR-8, FR-10, FR-11, FR-19, FR-40, FR-46, FR-12 |
| 5 — Calendar, posting times and reminders | FR-13, FR-16, FR-34, FR-35, FR-42, FR-45, NFR-14, NFR-16 |
| 6 — SaaS hardening and deploy | FR-30, FR-31, FR-32, FR-38, NFR-1, NFR-3, NFR-4, NFR-10, NFR-11, NFR-17 |
| 7 — Private beta | FR-14, FR-15, FR-41, FR-48, FR-49, FR-50, FR-51, FR-52, NFR-19, NFR-20, success metrics |
| Stretch | FR-14 |
| After V1 | FR-43 (Telegram bot replies; automatic sends) |

---

## 11. Change log

| Version | Date | Change |
|---|---|---|
| 1.4 | 19 Nov 2026 | New FR-48 (your own AI keys), NFR-19 (secrets encrypted at rest), NFR-20 (AI call log and circuit breaker). New tables `user_ai_keys`, `ai_calls`; `prompt_logs` gains `key_source`. FR-30's limit counts only drafts on the app's keys. |
| 1.3 | 22 Oct 2026 | No Telegram bot in V1: Telegram is copy + open channel (C-6, FR-12, FR-35; FR-36 and FR-43 move after V1), and reminders live in the app (FR-42). Chat board threads with a new draft card per revision (FR-40, new FR-46). Posting times move into V1: best hours from audience places and profession (FR-16, FR-34) and the app picks the hour on approve (new FR-45). Resume and portfolio import move into V1 (FR-20, FR-21, NFR-12). FR-23 rules change through migrations. Groq is the fallback provider. NFR-14 is now the background embedding retry. New tables `threads`, `posting_curves`; `profiles`, `platform_settings`, `drafts`, `draft_messages`, `reminder_settings`, `uploads` change. |
| 1.4 | 23 Nov 2026 | The Telegram bot comes into V1 for connecting a channel and "Post to Telegram now" (C-6, FR-36); it never posts by itself (automatic sends and FR-43 stay after V1). New tables `telegram_link_tokens`, `telegram_accounts`, `telegram_channels` replace the planned `telegram_connections`. |
| 1.5 | 24 Nov 2026 | The bot posts approved Telegram drafts at their planned time (C-6, FR-36, ADR 0001); CLAUDE.md rule 4 becomes "nothing is posted unless the user approved it, with a time or with Post now". `drafts` gains `bot_failed_at` and `bot_error`. |
| 1.6 | 24 Nov 2026 | New FR-50: a homepage for logged-out visitors around the guest box (FR-47). |
| 1.7 | 24 Nov 2026 | New FR-51: the command bar (Ctrl/⌘+K) and Ctrl/⌘+J to the message box. |
| 1.8 | 24 Nov 2026 | New FR-52: typed times in the approve field. |
| 1.9 | 24 Nov 2026 | New FR-53: profile strength percentage; several professions. |
| 1.10 | 27 Nov 2026 | New FR-55: chat actions (rename, regenerate title, pin, archive, delete). FR-54 is held for the weekly plan. |
| 1.11 | 27 Nov 2026 | New FR-56: Amharic quality, Write it in Amharic / English on a draft, and the blind model test that picks the Amharic model. |
| 1.12 | 28 Nov 2026 | New FR-58: pictures on a draft, posted by the bot on Telegram and copied for the X and LinkedIn hand-off, deleted once posted (ADR 0002). New table `draft_pictures`. FR-57 is held for the admin view. |
| 1.13 | 29 Nov 2026 | FR-50 redesigned: a product tour led by the motto, no writing box on the homepage; the guest box (FR-47) moves to `/try`. |
| 1.14 | 3 Dec 2026 | FR-16 rewritten: International or Local timing per platform, chosen by the app from the user's script and switchable; five region chips; no reason lines. FR-33: who reads you is asked once. New table `platform_regions`; new curves from docs/research/best-time-to-post.md. |
| 1.15 | 3 Dec 2026 | FR-58 rewritten: attachments (pictures, a video or a PDF) stay in the user's browser, never on the server; the AI may read them (small pictures free, the rest with an own key); a scheduled Telegram draft with an attachment becomes Due (ADR 0003 supersedes 0002). Table `draft_pictures` removed; `drafts` gains `attachments`. |
| 1.16 | 3 Dec 2026 | FR-33: who reads you also goes into the draft prompt ("Who is writing"), checked on the ten test topics. |
| 1.17 | 3 Dec 2026 | New FR-54: the weekly plan (posts a week per platform, "2 of 3 posted" on the Calendar). Stored in `platform_settings.posts_per_week`. |
| 1.2 | 17 Oct 2026 | Added FR-40 (chat panel on each draft), FR-41 (inspiration picked by post type), FR-42 (daily check-in reminders), FR-43 (reply to the bot = check-in), FR-44 (excluded hashtags, best-1,000 import cap). New tables `imports`, `draft_messages`, `inspiration_posts`, `reminder_settings`; `source_posts` gains `origin`, `import_id`, `embedding_model`. Decisions behind them: OPEN_QUESTIONS Q2, Q3, Q5, Q24–Q27. |
| 1.1 | 14 Oct 2026 | Hosting moved to the team's Contabo VPS: always-on worker replaces the external cron; Supabase used for login only; added NFR-17 (backups) and NFR-18 (server hardening). |
| 1.0 | 13 Oct 2026 | First locked V1. Built from the Pre-Build Plan. Clarified: Telegram is sent by the app at the due time because bots cannot schedule natively (FR-12, FR-35); NFR-6 reworded to "never without explicit approval"; NFR-11 reworded for a hosted app; added NFR-15, NFR-16 and a priority column. |
