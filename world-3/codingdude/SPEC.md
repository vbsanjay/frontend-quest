# codingdude.com — Project Spec

> **Status:** not started · **Roadmap slot:** World 3 BOSS (Weeks 13–14) · **XP:** 150
> **This is a spec, not a design doc.** It says *what* must be true. Every *how* — folder
> structure, component boundaries, state shape, naming — is yours to decide and defend at review.

---

## 1. What this is

A small tool that answers one question for one kind of person:

> **"I'm learning frontend. Out of the thousand things I could use, which ones are actually worth my time?"**

A short, ranked, hand-tested list of resources and tools — each one carrying enough judgment that a
visitor can decide in ten seconds whether it's for them. Plus a blog that proves the judgment is real.

**It is a tool, not a portfolio.** Nobody visits to read about Sanjay. They visit because they're
stuck, and they leave having decided what to do next. Your name is the byline, not the headline.

### The thing you cannot lose

In 2026, anyone can ask an LLM for a list of React resources and get one in four seconds. **A list
is a commodity.** Four things are not, and they are the entire product:

1. **What to skip.** An LLM will diplomatically list ten courses. It won't say "the most-recommended
   one is 40 hours and 25 of them are padding." Nobody publishes what they abandoned. You will.
2. **The order.** A beginner's problem is not a shortage of resources — it's four hundred of them
   and no idea which comes first. You're 14 weeks ahead of your reader: close enough to remember
   the pain, far enough to be useful.
3. **Ranking.** freeCodeCamp cannot say "this course beats that one" — too many stakeholders. One
   person can. Ranking is the structural advantage of a solo site, and it's the most shareable
   thing you'll produce.
4. **A reason to be believed.** The blog is the credential for the list. On a random tool site you
   don't know who wrote it or whether they tried anything. Here you do.

**If you can't personally vouch for an item, it doesn't go in the hand-picked list.** That constraint
makes the list finishable *and* better. Small and defensible beats big and half-known.

---

## 2. Two surfaces, honestly labelled

| | **Tested by me** | **Auto-fed** |
|---|---|---|
| Maintained by | You, by hand | A scheduled job |
| Size | 12–16 items total | 20+ |
| Content | Full annotation | Name, number, link |
| Density | Spacious cards | Compact rows |
| Signal | "I used this" | ⟳ auto-updated 2h ago |
| Lives on | Homepage | Its own page |

A visitor must be able to tell in one glance which things you vouched for and which the machine
pulled in. The 400 SEO-farm tool lists all pretend to be curated and aren't — **being straight
about which is which is the differentiator.** If both surfaces look identical, the honesty you're
claiming isn't communicated and the trust doesn't happen.

---

## 3. Tech stack — mirror Rheo deliberately

The point is that this is legible to your team.

| Concern | Choice |
|---|---|
| Framework | React 18 |
| Language | TypeScript — **zero `any`**, no `@ts-ignore` |
| Routing | React Router **v5** (`Switch`, `useHistory`, `useParams`) |
| State | Redux Toolkit slices + **redux-saga** for async, selectors for reads |
| Data layer | Your own `fetchWrapper` + typed service modules — no `fetch` in components |
| Forms | Formik + Yup |
| Styling | SCSS modules |
| Tests | Jest + React Testing Library |
| Build | Vite |

**Backend:** Supabase (hosted Postgres + auth), consumed over its REST API **through your own
fetchWrapper** — not the Supabase JS client. This keeps the Rheo service-layer pattern intact and
keeps the project a *frontend* project. Auth is the one exception where the Supabase client is fine.

**Hosting:** Vercel or Netlify, `codingdude.com` pointed at it, HTTPS on.

### Two trade-offs to go in with your eyes open

**SEO.** Router v5 + Vite means a client-rendered SPA, so search engines see very little. For a
resource site that's a real weakness — SEO is how people find "best react course." Accept it for
v1: you're choosing the learning goal over the reach goal. Migrating to Next.js is a natural World 4
follow-up, and *"I know why this needs SSR and what I'd change"* is a strong thing to say in the demo.

**Distribution.** A resource site does not get traffic because it exists. Traffic comes from posting
it to r/webdev, X, LinkedIn, dev.to, Hacker News. **The site is the destination, not the acquisition
channel.** Know this now so week 15 with 40 visits doesn't read as failure.

---

## 4. Pages

1. **Home** — the tool. The ranked hand-picked list. This is the product.
2. **Blog** — list of posts
3. **Blog post** — own shareable URL. A third route despite "2 pages"; don't fight it.
4. **Feed** — the auto-fed trending page
5. **Admin** — unlisted, login-gated

---

## 5. Home page

### The rule that governs the whole layout

> **A content card must fit: name + one-line why + cost + outbound link.**

That single rule kills the 4-across logo grid (can't hold the why) and it kills the uniform wall of
text (no visual structure). What survives is in between. **Two box sizes doing two different jobs** —
that variation in density is what makes a page look designed rather than like a blog.

```
┌────────────────────────────────────────────────┐
│ codingdude                        feed   blog  │
├────────────────────────────────────────────────┤
│  14 things worth your time when you're         │  ← the mission, one sentence.
│  learning frontend. Tested. Ranked.            │    no hero, no scroll
│  Updated 3 days ago                            │    before value
├────────────────────────────────────────────────┤
│  ┌───────┐ ┌───────┐ ┌───────┐ ┌───────┐      │  ← SMALL boxes.
│  │  📚   │ │  🤖   │ │  ✨   │ │  🎓   │      │    iconic, countable,
│  │ Learn │ │  AI   │ │ Inspo │ │ Free  │      │    scannable in 1s.
│  │   5   │ │   4   │ │   3   │ │   6   │      │    click = FILTER,
│  └───────┘ └───────┘ └───────┘ └───────┘      │    not a dead end
├────────────────────────────────────────────────┤
│  LEARN                                    5 →  │
│  ┌──────────────────┐ ┌──────────────────┐    │  ← BIG boxes.
│  │ 01               │ │ 02               │    │    room for judgment
│  │ Josh Comeau CSS  │ │ Epic React       │    │
│  │ ───────────────  │ │ ───────────────  │    │
│  │ Fixed six months │ │ Expensive. Only  │    │
│  │ of layout        │ │ one that stuck   │    │
│  │ confusion.       │ │ past week two.   │    │
│  │ 14h · ₹₹ · [ ↗ ] │ │ 30h · ₹₹₹ · [ ↗ ]│    │
│  └──────────────────┘ └──────────────────┘    │
├────────────────────────────────────────────────┤
│  AI TOOLS                                 4 →  │
│  ┌──────────────────┐ ┌──────────────────┐    │
├────────────────────────────────────────────────┤
│  POPULAR THINGS I DON'T RECOMMEND              │
│  ✕ <thing> — <one blunt line why>              │
│  ✕ <thing> — <one blunt line why>              │
├────────────────────────────────────────────────┤
│  I'm 14 weeks into learning this properly.     │  ← credential, small,
│  Read the log →                                │    at the BOTTOM
│  footer                                        │
└────────────────────────────────────────────────┘
```

### Non-obvious requirements in that sketch

- **The mission sentence is literal text on the page.** Not "My Top Picks" — that's about you.
  Outcome framing: *"14 things worth your time when you're learning frontend."* Same content,
  completely different site.
- **`Updated 3 days ago` is not decoration.** For a curated list, staleness is what kills trust.
  A visible freshness date does more work than any design element on the page.
- **Picks are ranked and numbered.** An unordered list of 14 is a list. A ranked list of 14 is a
  claim, and claims get argued with, and arguments are traffic.
- **The "why" is always visible.** Never hidden behind a click — that contradicts value-on-arrival.
  One line always shown, full take on expand.
- **Two separate click targets per card:** expand, and outbound. **Never make the whole card the
  outbound link** — that steals the click away from your own content.
- **Category boxes filter in place.** They don't navigate away. Keeps everyone on one page, no
  navigation tax, and it's better React practice than another route.
- **Outbound links carry `rel="noopener noreferrer"`.**
- **"Things I don't recommend"** is the scarcest content in this category and costs you nothing.
  Nobody shares "here are 14 good resources." People share "he says the most-recommended course
  is padded."

### Columns

| | Mobile | Desktop |
|---|---|---|
| Small category boxes | 2-up | 4-up |
| Big content cards | 1-up | **2-up, never 3** |

Three columns collapses your line length and the annotation stops being readable — which is the
entire thing you're selling. **If you ever have to choose between "fits more per screen" and
"keeps the why," keep the why.**

### The failure mode to watch for

Cards look nice → you want more per row → you shorten the "why" to a phrase → you now have a logo
grid with extra steps and you deleted your differentiator without noticing. **The layout is the
strategy made visible.** Guard the four-field minimum.

---

## 6. Blog

**List:** cover image, title, excerpt, date, newest first. No pagination until you actually have
enough posts to need it.

**Detail:** own URL from the post slug.

Decide your body format — plain text, Markdown, or rich HTML — and know the trade-off: **if you
render admin-authored HTML you must sanitise it.** You're the only author today, but "the only
author is trusted" is exactly the assumption that becomes a vulnerability later. Markdown plus a
renderer is the safer default.

Ship 2–3 real posts before launch. An empty blog reads worse than no blog. You have 22 weeks of
material already written in [PROGRESS.md](../../PROGRESS.md).

---

## 7. Feed (auto-fed)

One source for v1. **One.** Three feeds is how weeks 13–14 becomes weeks 13–19.

Free and public options: the **GitHub** search API sorted by stars over a recent date window (best
choice), **Hacker News** via Algolia's API (no auth at all), **dev.to**'s public articles API.
Product Hunt needs OAuth and is rate-limited — skip it.

**The architectural constraint you must design around:** you cannot fetch these from the browser on
page load. No token can safely ship to a browser, and unauthenticated rate limits are per-visitor-IP
— it breaks the moment two people visit at once. The fetch happens **on a schedule, server-side,
writing into your own database.** Your frontend then reads your own table like any other content,
which keeps it a frontend project.

Two ways, both free: a **scheduled GitHub Action** that runs a script and commits a JSON file (no
backend at all), or a **Supabase scheduled function** that upserts into a table (more moving parts,
closer to production reality). Pick one in S1.

Display: compact rows, visible `⟳ updated Xh ago`, no annotation. It's machine output and should
look like machine output.

---

## 8. Admin

Unlisted route behind a `ProtectedRoute`. Single account: you. Supabase auth, session survives
refresh, logout works, and a signed-out visitor hitting an admin URL directly gets bounced to login.

**Must be able to:**
- CRUD + reorder + publish/unpublish **categories**
- CRUD + reorder + publish/unpublish **picks**, including setting rank and moving between categories
- CRUD + publish/unpublish **blog posts**
- CRUD the **"don't recommend"** entries

**Every form is Formik + Yup.** Validation that must exist: required fields, URL fields that are
genuinely valid URLs, slugs unique and URL-safe, and max length on anything rendering into a
fixed-size card — because a 200-character "why" will destroy your grid.

**Every destructive action needs a confirm step.** You will misclick eventually.

---

## 9. Content model

Requirements, not a schema. Designing the tables and the TypeScript types is your job.

- **Category** — display name, slug, icon, short description, sort order, published flag
- **Pick** — name, outbound URL, parent category, **rank**, one-line why (short, capped), full take
  (longer), time cost in hours, price band (free / ₹ / ₹₹ / ₹₹₹), "did I finish it" flag, tags,
  sort order, published flag
- **Anti-pick** — name, one-line reason, sort order, published flag
- **Blog post** — title, slug, cover image, excerpt, body, published date, published flag, tags
- **Feed item** — source, title, URL, metric (stars/points), fetched-at timestamp

Think hard about these before creating a table:

- Can a pick belong to more than one category? A tool that's both *AI* and *free* is common —
  is "free" a category or a **tag/filter**? Your answer reshapes everything downstream.
- What does rank mean — global across the site, or per category? Both are defensible. Pick one and
  be able to say why.
- What does `published: false` mean for a category that still has published picks inside it?
- Where do slugs come from — typed by hand or derived from the title? What happens when a title
  changes after the post is live and shared?
- **Add a `status: pending | approved` field to picks now**, even though public submissions are
  v1.1. Retrofitting a moderation state onto a table that assumed everything was approved is a
  migration you don't want to do on a live site.

---

## 10. Non-negotiables

**Every async surface has four states** — loading, error, empty, loaded. Every one. A filter that
matches nothing, a feed that failed, a blog with no posts. This is a Rheo habit and the single most
common thing juniors skip.

**Accessibility floor:**
- Keyboard-only: reach and activate everything, focus visible
- Real semantics — a clickable box is a `<button>` or `<a>`, never a `<div>` with `onClick`
- Meaningful `alt` on every image
- Text contrast passes AA
- Filter state changes are announced, not just visually implied

**Performance:** images sized and lazy-loaded, no layout shift, Lighthouse mobile ≥ 85. Test
throttled, not on laptop wifi.

**Tests — deliberate, not 100%:** one service-layer test, one slice-or-saga test, one form test
(invalid submit shows errors, valid submit calls through), one component test for a loading→loaded
transition. Be able to explain why those four.

**Types:** no `any`, no `@ts-ignore`. API responses typed at the service boundary.

**Errors:** an error boundary that doesn't white-screen, and no raw stack traces or Supabase error
text shown to a visitor.

**Secrets:** the Supabase anon key ships to the browser — expected. What matters is **row-level
security on**, so the anon key reads published content and nothing else. Writes require a session.
Verify by attempting a write while logged out.

---

## 11. Manager demo

He's judging **judgment**, not feature count. Small, polished and well-argued beats sprawling and
half-finished.

**Have ready:** the live site on your phone, the admin flow, the repo, tests green in one command,
the Lighthouse report.

**Order that works:**
1. Live site on your phone — 30 seconds, no narration. Let it be fast and look finished.
2. One journey end to end: land → filter → read a card → click out.
3. Add something in admin, show it live on the public site.
4. **Now the code: trace one feature.** Component → selector → saga → service → fetchWrapper.
   This is the whole point. Same shape as Rheo — it proves you understand the stack rather than
   having assembled it.
5. Tests running, green.
6. Close with the SSR/SEO trade-off from §3. Knowing what you'd change is the strongest thing you
   can say.

**Have an honest answer for "what broke, and how did you find it?"** Nobody believes a project that
had no problems.

---

## 12. Out of scope for v1

Cut on sight. This list exists so the project stays challenging instead of overwhelming.

- Visitor accounts, likes, comments
- Public submissions *(v1.1 — but add the `status` field now)*
- Search — at ~15 picks it solves a problem you don't have
- More than one auto-feed source
- Dark mode — *the one cut most likely to be noticed by this audience; accept it anyway*
- Multi-author blogging, drafts with workflow, scheduled publishing
- Image uploads in admin — **v1 pastes image URLs.** Supabase Storage is v1.1.
- Analytics dashboards in admin — just wire up a hosted analytics script
- Newsletter capture

**Never build:** carousel, infinite scroll, popup on load, scroll-triggered animation, hamburger
menu for three links. Each is a thing juniors add to look finished, and each says you don't trust
the content to hold attention.

---

## 13. Visual tone

You're building for developers, and this audience has specific taste: **fast, dense,
typography-driven, no marketing gloss.** Reference points: Hacker News, Josh Comeau's site,
Julia Evans, overreacted.io. Not a SaaS landing page with a gradient hero and floating 3D
illustrations.

No hero image, no stock illustration. Your text *is* the design, so the type has to be good — real
line-height, comfortable measure, clear size hierarchy. Deliberate spacing is what makes a sparse
page read as intentional rather than empty.

---

## 14. Open decisions — settle these in S1

None of these are mine to make. Write down your answer and the reason; I'll ask about the reason
at review.

1. **Is `codingdude.com` available, and at what price?** Two-word common-phrase .coms usually
   aren't. Check this *first* — before you name anything.
2. **How many picks total?** ~14 global, or ~14 per category? Global means one hard-won ranked
   list, obviously curated. Per-category means ~50 and you drift back toward a directory you can't
   fully vouch for. *What's the largest number you could genuinely defend in an argument today?*
3. **Which four categories**, and one sentence each on who it's for. If you can't finish that
   sentence, the category is decoration.
4. **Which auto-feed source**, and scheduled GitHub Action vs Supabase function.
5. **Exact fields on a big card, in reading order** — and for each, what a visitor *does* with it.
   Any field that doesn't change a decision is filling space, and that's how a card becomes a tile.
6. **Is "free" a category or a tag?**
7. **Rank: global or per-category?**

---

## 15. Definition of done

- [ ] `codingdude.com` resolves over HTTPS, loads under 3s throttled
- [ ] Real content everywhere — no lorem, no placeholder, no empty category
- [ ] Every pick has a real annotation you'd defend; nothing listed you haven't used
- [ ] 2–3 real blog posts published
- [ ] "Things I don't recommend" has at least 3 entries
- [ ] Every route works at 360px with no horizontal scroll
- [ ] Loading / error / empty / loaded all exist and have been seen with your own eyes
- [ ] Filters work, and filtering to zero results shows a designed empty state
- [ ] Admin CRUD works for all entity types, gated by real auth
- [ ] Logged-out write attempts rejected by row-level security
- [ ] Auto-feed refreshes on schedule without you touching it
- [ ] `tsc` clean, no `any`, no `@ts-ignore`
- [ ] Tests green, each one justifiable
- [ ] Lighthouse mobile: performance ≥ 85, accessibility ≥ 95
- [ ] Keyboard-only pass through the whole site, focus visible throughout
- [ ] A real person who isn't you has used it and given feedback
- [ ] README: what it is, how to run it, one architectural decision you'd defend

---

## 16. Build order

Maps to the six sub-quests in [PROGRESS.md](../../PROGRESS.md). Don't jump ahead — S3 before S2 is
how you rewrite your layout twice.

| # | Quest | XP | Delivers |
|---|---|---|---|
| S1 | Decisions & Data Model | 15 | §14 answered, domain secured, wireframes, tables designed + seeded, RLS on |
| S2 | Shell & Routing | 25 | Vite/TS/SCSS-modules skeleton, Router v5, layout, responsive two-density grid |
| S3 | The Picks Engine | 30 | RTK + saga + services, ranked cards, filter state, expand, all four states |
| S4 | Blog & Feed | 25 | Blog list + detail, scheduled auto-feed writing to your DB, feed page |
| S5 | Admin Console | 35 | ProtectedRoute + auth, Formik/Yup CRUD for every entity |
| S6 | Harden & Ship | 20 | Tests, a11y, perf, meta, domain live, real feedback from a real person |
