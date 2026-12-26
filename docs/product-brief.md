# Networking Tracker: PRD

My PRD for Networking Tracker, from the [blueprint template](https://github.com/chaekim96/product-blueprint/blob/main/prd-template.md). It shipped before this file existed, so it was filled in afterward from the code, the git history, the README and the [case page](https://chaekim.vercel.app/projects/networking-tracker) on 2026-12-26.

The README shows it was built to a class assignment's requirements (it mentions "the assignment", "a grader" and "the design-system requirement"). So the problem below is the one the product claims to solve. The real driver was the assignment.

Anything marked **TBD** needs my input. Nothing here is guessed: if the repo doesn't show it, it says so.

| Field | Value |
| --- | --- |
| Product | Networking Tracker |
| One-line pitch | A private tracker for the people you want to stay connected with, where the database keeps each person's contacts their own. |
| Owner | Chae Kim |
| Builder | TBD (the repo doesn't say; the first commit is from Create Next App) |
| Theme | Stock shadcn/ui with Geist fonts. Not Signal or Paper (see [design system](https://github.com/chaekim96/product-blueprint/blob/main/design-system.md)) |
| Mark accent | `#00c7be` (see [accents in use](https://github.com/chaekim96/product-blueprint/blob/main/brand/marks.md#accents-in-use)) |
| Portfolio page | `/projects/networking-tracker` |
| Loop | 1 |
| Started | 2026-09-08 (first commit; the build shipped the same day) |

---

## 1. Discover

**Problem in one sentence:** At Berkeley you meet a lot of people quickly, and your notes on them end up scattered (case page).

**Who has it (be specific):** Berkeley students who network, with a contact list that's theirs alone (README). TBD: confirm, and narrow it if it's MBA students recruiting.

**Evidence it's real:**

1. TBD
2. TBD
3. TBD

**What they do today instead:** TBD. Presumably spreadsheets, notes apps or LinkedIn. Name them.

### Gate G1: Problem

| Check | Pass? |
| --- | --- |
| Problem fits in one sentence without "and" | No ("meet a lot of people quickly, and notes end up scattered"). The problem is the scattering; the meeting is the context. |
| A named type of user, not "everyone" | Yes (Berkeley students who network) |
| At least 3 pieces of evidence | No |
| You know the current workaround | TBD |

---

## 2. Define

**Hypothesis:** TBD. A draft to confirm: if Berkeley students keep their contacts in one private list, they'll follow up with more of the people they meet, measured by contacts revisited or edited after they were added.

**Primary metric (one only):** TBD. The README names the real gap itself: there's no "last contacted" date or follow-up reminder. Without one, the app can't tell whether anyone followed up. There's no analytics either.

**Target and timeframe:** TBD

**Core flow:**

1. Sign up or sign in.
2. Add a contact: name, company, role, where you met, notes, priority.
3. Find them later by sorting, filtering by priority or searching.
4. Edit or delete the contact.

**In scope (v1):** all shipped:

- Sign up, sign in and sign out (Neon Managed Better Auth)
- Contacts with name, company, role, where you met, notes, and priority (high, medium or low)
- Sort five ways, filter by priority, search across every text field
- Edit and delete your own contacts
- Every row private to its owner, enforced by row-level security in Postgres
- Input checked three times: in the form, on the server and by a database constraint
- Loading, two empty states (no contacts, no matches), error with retry, and success
- Works on a phone

**Not doing (v1):** from the README's limitations and next steps:

- "Last contacted" dates or follow-up reminders
- Pagination or server-side sort and filter (fine for a few hundred contacts)
- Rate limiting on writes
- Sharing contacts with anyone

**Risks and open questions:**

- **The security boundary is checked on demand, not on every push.** The 10-test RLS suite needs two real accounts and a live database, so CI can't run it yet.
- **A clean install fails.** `package-lock.json` is out of sync with `package.json`, so `npm ci` stops (ajv 8.21.0 and three others are missing from the lockfile). `npm install` works.
- **Lint fails.** `npm run lint` reports 3 errors (setState called inside an effect, in `contact-form-dialog.tsx`, `contacts-view.tsx` and `session-provider.tsx`) and 2 unused-variable warnings in a test.
- **Edits replace the whole row.** `PATCH` behaves like `PUT`. The form always sends every field, so it's correct today, but a partial update would blank the missing fields.
- **The auth SDK is a beta.** `getAccessToken()` calls the token endpoint directly because `@neondatabase/neon-js` 0.7.0-beta has no working accessor.

### Gate G2: Brief

| Check | Pass? |
| --- | --- |
| Hypothesis is written and dated | No (draft above, not confirmed) |
| One primary metric with a target | No |
| Core flow is 5 steps or fewer | Yes |
| "Not doing" list has at least 3 items | Yes |

---

## 3. Design

**Theme:** stock shadcn/ui components on a muted gray background, with Geist and Geist Mono. Priority shows as colored badges.

**Accent color (token):** shadcn's default `primary`. The mark uses `#00c7be`.

**Font:** Geist (body), Geist Mono

**Key screens:**

| Screen | Purpose | Primary action |
| --- | --- | --- |
| Sign in / Sign up | Get to your own list | Sign in |
| Contact list | See, sort, filter and search contacts | Add contact |
| Add / edit dialog | Record a person | Save |
| Delete dialog | Confirm a delete | Delete |

**Headline and subhead:** "Welcome back" / "Sign in to see your contacts." (sign-in page)

### Build mark

| Field | Value |
| --- | --- |
| Pictogram (what the build does, no letters) | Two people joined by a line, above a padlock |
| Spark (the one detail that turns white) | The padlock |
| Accent and nearest neighbor | `#00c7be`, nearest Timely at 32.0 |
| `npm run check:mark` result | PASS (2026-12-26) |
| Checked at 16px next to its neighbors | Yes (portfolio home grid) |
| Avoids other companies' logos and colors | Yes |

### Gate G3: Design

Not scored yet. Score with the [design rubric](https://github.com/chaekim96/product-blueprint/blob/main/design-system.md#design-rubric-gate-g3).

| D1 | D2 | D3 | D4 | D5 | D6 | D7 | D8 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| | | | | | | | |

| Brand check | Pass? |
| --- | --- |
| The product uses its own theme, not my Stamp look | Yes, but it's the stock shadcn theme rather than one designed for it |
| The brush name mark doesn't appear anywhere in the product | Yes |
| The mark passes `npm run check:mark` | Yes |

---

## 4. Build

**Repo:** [chaekim96/networking-tracker](https://github.com/chaekim96/networking-tracker)

**Preview URL:** https://networking-tracker-five-sage.vercel.app

**Stack notes:**

- Next.js 16 (App Router), React 19, Tailwind v4, shadcn/ui, on Vercel.
- Neon Postgres with row-level security. Reads go from the browser to the Neon Data API with the user's token. Writes go through Next.js route handlers, which validate and then call the Data API as the same user.
- The browser only holds the two public Neon URLs, never a database connection string.

**AI features:** none. Networking Tracker doesn't call a model.

| Feature | Prompt ID | Model | Called from |
| --- | --- | --- | --- |
| none | | | |

### Gate G4: Build

Checked 2026-12-26: tests, lint and a production build locally, plus a fetch of the live sign-in page. I couldn't sign in locally (no database credentials here), so the rows marked "README" rest on the evidence recorded there on 2026-09-08 from the deployed app.

| Check | Pass? |
| --- | --- |
| Core flow works end to end | README: yes, with 15 screenshots from the live app |
| Works at 375px and 1440px | README: yes at 390px. Not checked at 375px. |
| No console errors on the core flow | Not checked |
| No API keys or secrets in client code | Yes by design: only the two `NEXT_PUBLIC_` URLs reach the browser |
| Empty, loading and error states exist | Yes, all four, with screenshots in the README |
| Data survives a page reload | README: yes, rows come back from Postgres |

`npm test`: 19 validation tests pass; the 10 RLS tests skip without credentials. `npm run build` passes. `npm run lint` fails (3 errors). `npm ci` fails (lockfile out of sync).

---

## 5. Evaluate

**AI feature evals:** not applicable (no AI features).

**Security check (this build's equivalent):** the RLS integration suite signs in as two real users and calls the public Data API directly. It checks that one user can't read, change, delete or take over another's rows, that the database rejects bad input, and that anonymous reads fail. 10 tests. TBD: date of the last run and its result.

**Usability check:** not run.

| Person | Finished unaided? | Where they got stuck |
| --- | --- | --- |
| | | |

### Gate G5: Quality

| Check | Pass? |
| --- | --- |
| Every AI feature meets its pass target | Not applicable |
| Prompt-injection and empty-input cases pass | Empty and invalid input: yes, rejected in three places and covered by 19 unit tests |
| At least 3 of 5 users finish the core task unaided | Not run |
| Top usability issue is fixed or logged | Not run |

---

## 6. Ship

**Live URL:** https://networking-tracker-five-sage.vercel.app

**Name and domain check:** the title is "Networking Tracker" and the share image is set. There's no canonical link and no `og:url`.

**Baseline (day 1) for primary metric:** not recorded (no metric, no analytics).

### Gate G6: Launch

| Check | Pass? |
| --- | --- |
| Name, title, meta and canonical URL match | Partly: no canonical link or `og:url` |
| OG image and description set | Yes |
| Analytics tracks the primary metric | No |
| AI calls run on the server | Not applicable |
| Baseline recorded | No |
| Launch post written and scheduled | TBD |
| Launch post and README pass `eval-copy-review` | README: yes (em dashes removed 2026-12-18, except 4 inside quoted program output) |

---

## 7. Show it (portfolio)

| Item | Done? | Link or note |
| --- | --- | --- |
| Case page `scripts/projects/networking-tracker.py` | Yes | [/projects/networking-tracker](https://chaekim.vercel.app/projects/networking-tracker). It doesn't say this was a class assignment. TBD: should it? |
| Mark `assets/img/brand/networking-tracker.svg`, accent added to marks.md | Yes | `#00c7be` |
| Share card and touch icon rendered | Yes | |
| Profile README row | Yes | |
| Sample data labeled in every screenshot | Yes | README, 2026-12-18: contacts and the two `rls-test` accounts are invented |
| Status is honest | Yes | README "Known Limitations and Next Steps" |

---

## Decision log

From the README's stack table and commits. The README records why each choice was made, but not what else was weighed.

| Date | Decision | Options considered | Why this one |
| --- | --- | --- | --- |
| 2026-09-08 | Enforce privacy with row-level security in Postgres, not just in the app | Not recorded | So a direct call to the public Data API still can't reach another user's rows |
| 2026-09-08 | Reads straight from the browser to the Data API; writes through route handlers | Not recorded | Writes need trusted validation that can't be skipped; reads are already protected by RLS |
| 2026-09-08 | Validate in the form, on the server and with a CHECK constraint | Not recorded | `not null` still allows an empty string, so the constraint is what really enforces it |
| 2026-09-08 | Neon Managed Better Auth | Not recorded | It exposes `auth.user_id()` inside Postgres, which the RLS policies use |
| 2026-09-08 | Add an automated RLS integration test | Manual checks only (shipped first) | Unit tests can't catch a loosened policy |

## Results and next loop

**Hypothesis held?** Unclear. No hypothesis or metric was set.

**What we learned:** Check the security boundary on every push. Today the isolation test runs on demand because it needs real accounts and a live database (case page).

**Lesson for the blueprint:** TBD. Two candidates for [lessons.md](https://github.com/chaekim96/product-blueprint/blob/main/lessons.md), neither there yet: run the security boundary test in CI against a throwaway database branch, and keep the lockfile in sync so `npm ci` works on a fresh clone.

**Next problem to take into Discover:** following up. A "last contacted" date and a reminder (README).

## Changelog

| Date | Loop | Change |
| --- | --- | --- |
| 2026-12-26 | 1 | PRD written after the fact from the code, history, README and case page. Tests, lint and build run locally; the live sign-in page fetched. |
