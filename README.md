<div align="center">

# nayan vangala

**building at the intersection of ai agents, hardware, and accessibility**

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&pause=1000&color=888888&center=true&vCenter=true&width=460&lines=high+school+builder+%2F+fremont%2C+ca;building+adeia.xyz+%2B+smart+glasses+ai;best+solo+hack+%40+marinhacks+2026;hack+club+stardance+ambassador)](https://git.io/typing-svg)

</div>

---

### `$ about`

high school developer in fremont, ca who learns by building and breaking things. most of my work lives at the edge of ai agents, smart glasses / embedded hardware, and accessibility tools — with a bias toward real data and deterministic checks over black-box guesses. also building order-flow tools for gold futures (asia session) and shipping at hackathons.

### `$ currently building`

**[adeia](https://adeia.xyz)** · [source](https://github.com/NayanVangala/adeia)
permissions layer for ai agents. you set spend limits and hostname allowlists; small actions run, anything over your line pauses and emails a human to approve. append-only audit trail records every decision — including whether a person or a model made it. live on turso + vercel, 548 passing tests.

**[gex asia terminal](https://backtest-eosin-kappa.vercel.app)** · [source](https://github.com/NayanVangala/gex-asia-backtester)
order-flow and volume profile replay terminal for the gold asia value model (gc / 1oz / paxg). real kraken tick tape, comex ohlcv, databento l2 heatmap + dom, blind level-touch drills, and a trade journal. zero fake footprints.

**satcrypt** *(conrad challenge 2026–2027, team of 4)*
measures what post-quantum cryptography costs a cubesat radio link. classical, pq, and hybrid suites benchmarked over a seeded lossy link emulator with packet-level metrics (51 tests).

### `$ open source`

**[traceroot-ai](https://github.com/traceroot-ai)** · 28 prs since dec 2026, 1 merged

*merged*
- [traceroot-terraform-aws #36](https://github.com/traceroot-ai/traceroot-terraform-aws/pull/36) — default helm chart version 1.1.2 could never deploy (the module's own check requires ≥1.2.3); bumped the default to 1.2.3

*security sweep, dec 27: scanned all 22 org repos, ~39 verified findings, 9 prs*
- [traceroot #4469](https://github.com/traceroot-ai/traceroot/pull/4469) — dev compose exposed the minio s3 port on all interfaces with a published default root password; bound to loopback
- [traceroot #4470](https://github.com/traceroot-ai/traceroot/pull/4470) — prod preflight refused every default secret except the postgres password; closed that gap
- [traceroot-py #383](https://github.com/traceroot-ai/traceroot-py/pull/383) — eval client forwarded the authorization header to other hosts on redirects; stripped on cross-host hops
- [traceroot-py #384](https://github.com/traceroot-ai/traceroot-py/pull/384) + [traceroot-ts #306](https://github.com/traceroot-ai/traceroot-ts/pull/306) — eval save files written 0600 instead of world readable
- [traceroot-cli #390](https://github.com/traceroot-ai/traceroot-cli/pull/390) + [traceroot-pi-extension #29](https://github.com/traceroot-ai/traceroot-pi-extension/pull/29) — plain http to a non-local host refused before any token is sent
- [traceroot-terraform-aws #38](https://github.com/traceroot-ai/traceroot-terraform-aws/pull/38) — image_tag validation enforcing the module's own "git sha, never latest" rule

*open, in review*
- [traceroot #4410](https://github.com/traceroot-ai/traceroot/pull/4410) — stripe webhook kept the paid plan when a subscription went unpaid/canceled; drop to free (past_due keeps the plan for the dunning window), 19 tests
- [traceroot #3706](https://github.com/traceroot-ai/traceroot/pull/3706) — align `applyCapturePolicy` structured redaction (sql tables, `{key, value}` pairs, crypto/auth keys) with `redactValue` and preserve valid json
- [traceroot #3705](https://github.com/traceroot-ai/traceroot/pull/3705) — preserve non-tag angle brackets and metric comparisons in loop findings while keeping html + uri/email autolink stripping
- [traceroot #3704](https://github.com/traceroot-ai/traceroot/pull/3704) — sanitize persisted `runError` and outbound sse `message_end` error frames through `publicErrorMessage()`
- [traceroot-codex-plugin #50](https://github.com/traceroot-ai/traceroot-codex-plugin/pull/50) — accept `TRACEROOT_ENABLED` as an alias for the odd-one-out `TRACE_TO_TRACEROOT`, full suite green
- [traceroot-ts #305](https://github.com/traceroot-ai/traceroot-ts/pull/305) + [traceroot-py #379](https://github.com/traceroot-ai/traceroot-py/pull/379) — cleared the last retired `claude-3-opus` references out of both sdks
- plus docs and config fixes across traceroot-k8s, traceroot-harbor, traceroot-pi-extension, traceroot-dify-plugin, and personal-agent-bench, all ci green

### `$ projects`

**wearables & hardware**

**[scene](https://github.com/NayanVangala/vexohacks)**
memory and hands-free agent for meta ray-ban display + neural band (plus an open http api for any camera). sees and hears your day, tracks promises with verbatim quotes, and drafts emails, slack messages, calendar events, and stripe payments that wait for a pinch to approve. built at vexohacks 2026.

**[rein.](https://nayanvangala.github.io/rein/)** · [source](https://github.com/NayanVangala/rein)
hands-free brake pedal for ai agents (claude code plugin + muse 2 eeg headband + webcam). three body signals: silence = proceed, eyes closed = stop, 1s bite = approve risky steps. honest limits on 109-person physionet eeg data: 86% eye-catch rate, ~5.6s median delay.

**[findr](https://github.com/NayanVangala/findr)**
ai memory assistant on meta ray-ban glasses. passive scene capture, semantic search, voice queries, and caregiver alerts. built solo in 12 hours; won best solo hack @ marinhacks 2026.

**[lexia](https://github.com/NayanVangala/lexia)**
offline real-time dyslexia reading assistant on smart glasses + raspberry pi. palm-gesture trigger, on-device tesseract ocr, opendyslexic + bionic formatting, synced tts. zero cloud dependency.

**[mediscan](https://github.com/NayanVangala/mediscan)**
real-time prescription bottle reader written in pure c (posix sockets, libavdevice, tesseract c api, openfda, hand-rolled rfc 6455 websocket). reads dosage, warnings, and expiry flags aloud. first project under hack club stardance.

**simulators, data & tools**

**[medio](https://github.com/NayanVangala/acalanes)**
san francisco 911 fire and ems response simulator built from 300,081 real incidents and 333,000 trips. validated on an unseen month (neighborhood r = 0.94, 16s typical error). test plain-english what-ifs and propose new stations; ai writes the plan, the simulator computes every number. built at acalanes data fest 2026.

**[passable](https://nayanvangala.github.io/nextstephacks/)** · [source](https://github.com/NayanVangala/nextstephacks)
heat-safe, step-free pedestrian routing across 38 us downtowns (477,618 sidewalk segments, 100% in-browser, 432 tests). design rule: unknown never renders as known — inferred shade is hatched, untagged sidewalks stay untagged. built at nextstep hacks 2026.

**[bench.](https://github.com/NayanVangala/bench)**
design a circuit, fiber link, or free-space optics bench. parallel ai analysts and designers propose candidates; deterministic physics (ngspice, power budget, 2d ray trace) decides pass / warn / stop, autofixes overloads, and generates a build pack pdf.

**[ai-wrapped](https://ai-wrapped-cyan.vercel.app)** · [source](https://github.com/NayanVangala/ai-wrapped)
spotify wrapped for your ai usage. client-side parsing of chatgpt/claude exports + openai usage api for tokens, est. spend, favorite models, peak hours, and streaks.

**[roommap](https://github.com/NayanVangala/roommap)**
3d web map of networking events reconstructed from pasted notes, with a deterministic checker that rejects hallucinated people or details.

**[act regular](https://www.roblox.com/games/91905304366701)**
roblox stealth game in luau + rojo: blend into an npc crowd and steal without getting caught. two lobby-voted modes (shift and security), live on roblox.

### `$ stack`

**languages**
![Python](https://img.shields.io/badge/-Python-3776AB?style=flat) ![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat) ![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat) ![Swift](https://img.shields.io/badge/-Swift-FA7343?style=flat) ![C](https://img.shields.io/badge/-C-A8B9CC?style=flat) ![Luau](https://img.shields.io/badge/-Luau-00A2FF?style=flat)

**frontend**
![Next.js](https://img.shields.io/badge/-Next.js-000000?style=flat) ![React](https://img.shields.io/badge/-React-61DAFB?style=flat) ![Tailwind](https://img.shields.io/badge/-Tailwind-06B6D4?style=flat) ![Three.js](https://img.shields.io/badge/-Three.js-000000?style=flat)

**backend / infra**
![Hono](https://img.shields.io/badge/-Hono-E36002?style=flat) ![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat) ![Flask](https://img.shields.io/badge/-Flask-888888?style=flat) ![Node.js](https://img.shields.io/badge/-Node.js-339933?style=flat) ![Vercel](https://img.shields.io/badge/-Vercel-000000?style=flat) ![Raspberry Pi](https://img.shields.io/badge/-Raspberry%20Pi-A22846?style=flat)

**data**
![Turso](https://img.shields.io/badge/-Turso-4FF8D2?style=flat) ![SQLite](https://img.shields.io/badge/-SQLite-003B57?style=flat) ![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?style=flat) ![Supabase](https://img.shields.io/badge/-Supabase-3FCF8E?style=flat) ![ChromaDB](https://img.shields.io/badge/-ChromaDB-FF6F61?style=flat)

**ai / cv**
![PyTorch](https://img.shields.io/badge/-PyTorch-EE4C2C?style=flat) ![OpenCV](https://img.shields.io/badge/-OpenCV-5C3EE8?style=flat) ![Claude](https://img.shields.io/badge/-Claude-D97757?style=flat) ![Gemini](https://img.shields.io/badge/-Gemini-4285F4?style=flat)

<div align="center">

`still figuring it out as i go`

</div>
