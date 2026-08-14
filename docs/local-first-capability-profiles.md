# Local-First Capability Profiles: architecture, and an attack on the two load-bearing claims

Research memo. Two parts: (1) how to build the watcher so that raw session data never leaves the
machine, and (2) an adversarial read of the two assumptions the business rests on.

---

## 0. Bottom line

**On architecture.** The local-first design is not just achievable, it's the only version that
survives contact with an agency's legal team. The extraction has to run entirely on the
practitioner's machine and emit *derived, thresholded, non-reversible* claims. But local-first
creates a problem the pitch doesn't yet acknowledge: **if the client computes the claim, the client
can forge the claim.** A badge that says "42 verified engagements" is only worth something if
"verified" survives an adversarial agency, and local computation is by construction unverifiable.
The fix is to anchor every published claim to an artifact that a third party can independently
confirm (a merged PR, a signed commit, a counter-signature from the client). Local-first for the
*sensitive* data, externally-anchored for the *claims*. Section 2 covers this.

**On the two attacks.** They are not equally dangerous.

- *Does session data predict good delivery?* The honest answer is **no, not as currently framed** —
  and the evidence against is strong enough that I'd change the product claim rather than try to
  defend it. Session data can support **attested exposure** ("this person has repeatedly done work
  in this stack, recently, at depth") which is a real and currently-unavailable signal. It cannot
  support **quality prediction**, and every attempt to measure individual developer quality from
  activity telemetry has failed publicly. Reframe now, before a customer tests it. Section 3.
- *Will agencies hand over data on client work?* **Probably yes at the agency level, probably no at
  the practitioner level, and the blocker is not who you think.** Agency owners already do far more
  invasive things for lead flow (Clutch puts named clients on the phone with a researcher). The
  actual blocker is the practitioners themselves plus, in the EU, works-council law that gives
  employee representatives a *prior veto* independent of GDPR. Section 4.

**Biggest single finding from the code:** the extension today ships the opposite of what the pitch
promises. `src/claudeWatcher.ts:154` puts up to 4096 characters of the **verbatim user prompt** on
the wire, `:85` sends verbatim `Bash` command strings, `:77-83` sends absolute file paths, and
`heartbeat.ts:254-262` forwards all of it plus git branch names to `buildershq.net` every 30
seconds. There is no redaction, sanitisation, or content opt-out anywhere in `src/` — the only
controls are per-source on/off flags. Any agency CTO who runs a proxy log for ten minutes during a
trial will see client names, credentials pasted into prompts, and internal hostnames leaving the
building. **This must be fixed before the first agency install, not after.**

---

## 1. What is actually available locally

Worth being precise, because the ontology ("HubSpot–Snowflake pipelines") has to be derivable from
these and nothing else.

| Source | Path | Signal it uniquely provides |
|---|---|---|
| Claude Code transcripts | `~/.claude/projects/<slug>/*.jsonl` | tool sequence, model, tokens, `gitBranch`, `isSidechain`, prompt text |
| MCP server config | `~/.claude.json` (local + user scope), `.mcp.json` (project scope) | **which SaaS systems are actually wired up** — the highest-value, lowest-sensitivity signal you have |
| Codex / opencode / Gemini / Aider | as per `CLAUDE.md` | same shape, different vendors |
| Git | `.git/`, `git log` | commit cadence, branch topology, authorship |
| Repo manifests | `package.json`, `requirements.txt`, `go.mod`, `*.tf`, `docker-compose.yml` | declared stack, far more reliable than inferring from prompts |
| CI config | `.github/workflows/` | deploy targets, test discipline |

Two notes. First, **MCP server names are the single best signal in the entire system** for the
capability claim you want to make. A connected `mcp.hubspot.com` plus a Snowflake stdio server plus
Terraform files in the repo *is* the "HubSpot–Snowflake pipeline" claim, derivable without reading
one line of client code or one prompt. Second, `~/.claude.json` local-scope entries frequently
contain API keys in the server `env` block — so the reader must whitelist server **names** and
never touch `env`, `args`, or `command`.

---

## 2. The recommended architecture

### 2.1 Three tiers, enforced by where the code runs

**Tier 0 — never leaves the machine, ever.** Prompt text, assistant text, thinking blocks, file
contents, `Bash` command strings, absolute paths, env values, MCP `env`/`args`, client names,
commit messages, branch names. Not "encrypted in transit" — *never serialised into a request body*.
The test is: can a server-side compromise of BuildersHQ expose a client's confidential information?
It must be structurally impossible, not policy-prevented.

**Tier 1 — derived claims, uploaded by default.** Counts, durations, categorical labels drawn from a
closed vocabulary you ship and version. Nothing free-text.

**Tier 2 — raw excerpts, uploaded only on an explicit per-item action.** Only if you ever need
"show me the evidence" for a disputed claim, and only with a human clicking approve on the exact
text. Default off; I'd defer building this entirely.

The enforcement mechanism matters more than the policy: **the uploader should accept only a typed
`CapabilityDelta` struct with no string fields outside enums.** Make it impossible to smuggle
free-text through, rather than relying on every future watcher author to remember to redact.

### 2.2 The local pipeline

```
tail transcript
  → strip to structure        (tool name, timestamp, token counts — discard all text)
  → secret & PII scan         (entropy + gitleaks-style patterns) — on anything retained
  → resolve to taxonomy       (local dictionary, versioned, shipped with the extension)
  → accumulate in local store (SQLite in globalStorage; the ONLY place raw-ish data lives)
  → threshold + k-anonymise   (suppress claims below N sessions / M days / K distinct repos)
  → sign delta with device key
  → upload CapabilityDelta
```

Everything up to the last line is offline. The local store is the durable artifact; the server holds
only what survived thresholding. Ship a **local audit log** — a command that shows the exact JSON of
the last 100 uploads. This is the single cheapest trust-builder available and it converts the
security review from "trust us" to "run it and look."

### 2.3 What a claim on the wire looks like

```jsonc
{
  "practitionerId": "did:key:z6Mk...",     // practitioner-held key, not a hostname
  "workspaceId": "sha256(path)",            // already how workspace.ts works — keep
  "period": "2026-08-01/2026-08-14",
  "taxonomyVersion": "2026.08.1",
  "claims": [
    { "capability": "integration.hubspot",        "sessions": 14, "activeHours": 21.5, "depth": "primary" },
    { "capability": "datawarehouse.snowflake",    "sessions": 11, "activeHours": 18.0, "depth": "primary" },
    { "capability": "pattern.etl_pipeline",       "sessions": 9,  "activeHours": 12.5, "depth": "primary" },
    { "capability": "iac.terraform",              "sessions": 6,  "activeHours": 4.0,  "depth": "incidental" }
  ],
  "anchors": [
    { "kind": "merged_pr", "repo": "sha256(remote)", "sha": "a1b2c3", "mergedAt": "..." }
  ]
}
```

No paths. No prompts. No branch names (branch names leak client names constantly —
`feat/acme-migration`). No commit subjects. `repo` is hashed so the server can count distinct
engagements without knowing which client. Note `depth` — the distinction between "the session was
mostly about this" and "this was touched once" is what stops the taxonomy from labelling everyone an
expert in everything.

### 2.4 The verification hole, and how to close it

This is the part I'd push hardest on. Local-first and "verified" are in direct tension: a locally
computed number is **self-attested**, and the whole value proposition is that it isn't. An agency
with a bench to sell has an obvious incentive to run synthetic Claude sessions against a fake
HubSpot MCP server for a weekend and mint 40 engagements.

Signing with a device key does not fix this — it proves the delta came from *an* install, not that
the work happened. Three mechanisms actually help, in increasing order of strength:

1. **External anchoring (do this).** Every published claim must cite anchors that a third party can
   confirm exists: merged PRs, signed commits, deploys. You don't need to read the content — the
   existence and timing of a merge in a repo with other human reviewers is expensive to fake.
   `githubPrWatcher.ts` already exists; it becomes the trust backbone rather than a nice-to-have.
2. **Statistical implausibility detection (do this cheaply).** Real sessions have irregular timing,
   backtracking, failed commands, and idle gaps. Synthetic ones don't. You already capture the
   timing structure needed.
3. **Client counter-signature (the real one, later).** A one-click "yes, this firm delivered this"
   from the end client, tied to an engagement hash. This is what makes a badge defensible against
   Clutch, since Clutch's own credibility rests on exactly this and nothing else.

Be honest in the badge copy about which tier backs each claim. "42 engagements, 31 client-confirmed"
is a stronger and more defensible artifact than an unqualified 42.

### 2.5 Practitioner identity, not machine identity

`CLAUDE.md` currently makes `computerName` (`os.hostname()`) the aggregation key. For presence that's
fine. For a portable capability profile it's wrong in two ways: hostnames leak (`acme-corp-mbp`,
employee names) and profiles must survive job changes. Move to a **practitioner-held keypair** that
the person controls; the agency gets an attestation link, not ownership. This also happens to be the
answer to the practitioner-resistance problem in §4 — and it maps directly onto Open Badges 3.0 /
W3C Verifiable Credentials, which already specify a signed, recipient-held, offline-verifiable
credential. Use the standard rather than inventing one; it costs nothing now and makes the badge
verifiable by parties who don't trust your API.

### 2.6 Legal posture (design constraint, not paperwork)

- The agency is the **controller**, you are the **processor**. Ship a DPA. This is a sales artifact,
  not a compliance chore.
- Legal basis is **legitimate interest (Art. 6(1)(f))** with a written balancing test — not consent,
  which is not freely given in an employment relationship and will not hold.
- Systematic monitoring of employees triggers a **DPIA under Art. 35** before deployment. Write it
  once, hand it to every prospect; it shortens security review dramatically.
- **Germany and the Netherlands are hard gates.** German works councils have a consent right over
  monitoring systems under the Betriebsverfassungsgesetz, and Dutch works councils under WOR Art.
  27(1)(l) — both *prior to and independent of* any GDPR basis. Any EU agency above ~50 staff will
  need a works council agreement. Design the aggregate-only mode (§4.3) partly for this reason.
- Continuous keystroke-level capture for productivity measurement is effectively off the table under
  GDPR regardless of basis. You are not doing this — but the tiered design is what lets you *prove*
  you're not.

---

## 3. Attack #1 — Does session data predict good delivery?

### 3.1 The evidence is against you

This is the weaker of the two claims and I'd expect a technical diligence process to break it.

- **Individual activity metrics have repeatedly failed.** The SPACE framework's own authors attach
  an explicit warning to the Activity dimension: never use it in isolation, and never for individual
  assessment. DORA metrics are team- and system-level by construction; applying them to individuals
  is a documented anti-pattern.
- **Correlations are weak even at their best.** The strongest published relationships between
  measured developer activity and productivity outcomes sit around r ≈ 0.24 — the overwhelming
  majority of variance unexplained. That is not a placement-grade signal.
- **Self-report and telemetry disagree violently in the AI setting specifically.** METR's 2025 RCT
  found experienced open-source developers were **19% slower** with AI tools while estimating they'd
  been **20% faster** — a ~39-point perception gap, *after* the fact. If practitioners can't assess
  their own AI-assisted output, a tool-call histogram won't either.
- **Volume signals point the wrong way in the AI era.** GitClear's analysis (211M lines) shows churn
  rising from a 3.3% pre-AI baseline to ~7.1%, duplicated blocks up sharply, and refactoring
  collapsing from ~25% to under 10% of changed lines. More AI activity correlates with *more rework*,
  not better delivery. A naive "sessions and tokens" model would rank the worst practitioners highest.
- **Goodhart is guaranteed.** The moment this is a badge, it's a target. Unlike a code-quality metric
  used internally, yours has direct revenue consequence for the measured party, which is the exact
  condition under which metrics decay fastest.

### 3.2 What the data *can* honestly support

Session data is weak evidence of **quality** and strong evidence of **exposure**:

- **Has this person actually touched this system, or does it just appear on a CV?** Today the answer
  is unobtainable at any price. This is genuinely novel and doesn't require predicting quality.
- **Recency and depth.** "Shipped Snowflake work in the last 90 days across 3 repos" versus "once,
  in 2023."
- **Specificity of combination.** The pitch's own example is the tell — the value isn't "good
  engineer," it's *"HubSpot **and** Snowflake **and** pipeline patterns."* Rare intersections are
  where staffing search actually fails, and intersection-of-exposure is exactly what session data
  gives you cleanly.

So: **sell verified exposure, not predicted quality.** "Two people who have verifiably shipped this
exact combination" is defensible, useful, and unavailable elsewhere. "Two people who will deliver
well" is not defensible from this data and one bad placement will be attributed to the claim.

Note this also fixes your staffing-exchange economics: exposure narrows the shortlist from 200 to 6,
and the buyer still interviews. You're selling *search*, not *assessment* — and search is the part
agency subcontracting genuinely lacks today.

### 3.3 The falsification test I'd run

The 50 manual placements are the experiment; instrument them deliberately rather than treating them
as sales.

- Pre-register a single outcome label before placement #1: *extended or re-hired within 60 days.*
  Binary, cheap, and the buyer will tell you honestly.
- For each placement, compute the session-derived exposure score **and record the naive baseline**
  (the practitioner's own claimed experience). Blind the placement decision to the score for at
  least the first 25.
- Success = the exposure score beats self-reported claims at ranking who got extended. Report AUC.
  Fifty placements gives a wide confidence interval, but it distinguishes "clearly better than a CV"
  from "no signal," which is the decision you need.
- Also track the failure mode that kills the business: **false positives on the top of the ranking.**
  One person the badge said was a specialist who visibly wasn't, in front of an agency's own client,
  costs more than ten missed matches.

---

## 4. Attack #2 — Will agencies hand over data on client work?

### 4.1 Separate two asks that get conflated

Agencies will resist far less than you'd expect, *if* you're precise about which thing you're asking
for. NDAs and MSAs overwhelmingly protect **client identity, deliverables, and confidential
information** — not the abstract fact that the firm has built Snowflake pipelines. Agencies already
publish the latter routinely, on their own websites, as a services page.

- "We worked with Acme Corp" → NDA-protected, often explicitly. **Never transmit this.** Your hashed
  `repo`/`workspaceId` design already avoids it — provided branch names, paths, and commit subjects
  are also removed, which today they are not.
- "This firm has done 42 Snowflake+HubSpot pipeline builds" → ordinary marketing capability
  disclosure. Legally uncontroversial in most engagements.

Your architecture should make the first *impossible*, and then say so in one sentence at the top of
the security page. That single distinction is most of the sale.

### 4.2 Precedent says the agency-level ask is fine

- **HubSpot tiers agencies on platform-observed data** — sold MRR, retention, software engagement —
  and ~7,500 agencies participate because directory rank drives leads. Salesforce's consultant
  listings show platform-verified project counts. Agencies already accept telemetry-derived ranking
  when it produces pipeline.
- **Clutch demands far more than you do** and agencies comply: named clients, contact details, and a
  recorded interview with a researcher. Your ask is strictly less invasive than the incumbent's.
- **Upwork's Work Diary** normalises screenshots every 10 minutes for an entire contractor
  population, because it's tied to payment protection. Invasiveness is tolerated when the exchange
  is legible.

The lesson across all three: **the data flows when it's coupled to demand, not to a badge.** Agencies
gave HubSpot data for directory rank; they give Clutch client phone numbers for leads. The badge is
customer acquisition in your framing, but from the agency's side the badge *is* the consideration —
and a badge from an unknown directory is worth roughly nothing at seed stage. Expect the first fifty
installs to be bought with **actual placements**, not with the badge. Which argues for running the
staffing exchange manually first and letting the watcher follow the revenue, rather than leading with
instrumentation.

### 4.3 The real blocker is the practitioners, and EU works councils

Agency principals sign; developers are the ones being measured.

- Engineering-productivity surveillance has a consistent history of internal backlash, and the
  population you're instrumenting is unusually capable of detecting and disabling it. An extension
  that silently uploads prompts (which yours currently does) will be found, posted, and become the
  story.
- In Germany and the Netherlands the works council can block deployment outright, before any GDPR
  analysis. That's a meaningful share of the European agency market.

Three design responses, all of which also improve the product:

1. **Firm-level aggregate mode as the default install.** Publish only firm-wide capability counts
   with k-anonymity (suppress any capability backed by fewer than ~3 practitioners). No individual
   is measured, no individual is rankable, and the works-council objection largely evaporates — the
   system isn't monitoring individual behaviour or performance. This gets the badge shipped.
2. **Practitioner profiles as separate, individually opted-in, practitioner-owned.** The person holds
   the key, sees their own profile, can suppress any capability, and takes it with them when they
   change jobs. Portability converts the pitch from "your boss is watching" to "you finally get
   credit for what you actually built" — and it's the thing that makes the staffing exchange work at
   all, since the person has to *want* to be placed.
3. **Make the local audit log a marketing asset.** "Run `BuildersHQ: Show what was uploaded` and read
   every byte" defuses the objection faster than any privacy policy.

### 4.4 The cheapest falsification, this month

Don't test this by asking agencies whether they'd install something. Test it with the artifact that
carries real cost:

- Write the DPA, the data-flow diagram, and the one-page field inventory *first*.
- Take them to 10 agencies and ask for a **signature on the data-sharing agreement**, conditional on
  the product existing. Signing requires the principal to actually think about their client MSAs.
- Track separately: how many escalate to a client for permission (if >2 of 10, your NDA read is
  wrong and the whole model needs rethinking), and how many raise works-council/employee objections.
- Ask each one the disqualifying question directly: *"if two of your people are on our exchange and a
  competitor hires them, is that acceptable?"* Bench-sharing between competitors has an obvious
  adverse-selection problem — the practitioners a firm is most willing to lend are the ones it least
  wants to keep. Nobody benches their best Snowflake engineer.

---

## 5. Recommended sequencing

1. **Immediately: stop shipping raw content.** Remove `prompt`/`promptPreview`, `command` strings,
   absolute `filePath`, `gitBranch`, and commit subjects from the wire. Replace with enum-typed
   classifications. This is a small diff and it's a precondition for every conversation below.
2. **Add the typed uploader boundary** so free-text can't return by accident, plus the local audit
   log command.
3. **Build the local taxonomy resolver** over MCP server names + repo manifests + CI config. Skip
   prompt-based inference entirely — it's the highest-risk, lowest-accuracy input you have.
4. **Ship firm-level aggregate badges only.** No individual profiles in v1.
5. **Run the 50 placements manually** with the pre-registered outcome label from §3.3.
6. **Then** decide whether individual profiles are worth the resistance, on evidence.

What I would *not* build yet: matching algorithms, Tier-2 raw excerpt upload, verifiable-credential
issuance infrastructure, or anything that depends on quality prediction.

---

## Sources

- [The SPACE of Developer Productivity (ACM)](https://cacm.acm.org/practice/the-space-of-developer-productivity/) · [Measuring developer activity: what the research says (DX)](https://getdx.com/blog/measuring-developer-activity/) · [No Single Metric Captures Productivity (Abi Noda)](https://newsletter.getdx.com/p/developer-productivity-metrics)
- [Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity (METR)](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/) · [arXiv:2507.09089](https://arxiv.org/abs/2507.09089)
- [AI Copilot Code Quality 2025 (GitClear)](https://www.gitclear.com/ai_assistant_code_quality_2025_research) · [The Maintainability Gap (GitClear)](https://www.gitclear.com/the_ai_code_quality_maintainability_gap)
- [The Fast and Spurious: Developer Productivity with GenAI (arXiv)](https://arxiv.org/pdf/2510.24265) · [Evolving with AI: A Longitudinal Analysis of Developer Logs (arXiv)](https://arxiv.org/html/2601.10258v1)
- [Introducing the Services Track and Partner Hub of the Claude Partner Network (Anthropic)](https://www.anthropic.com/news/services-track-partner-hub) · [Claude Partner Network Explained](https://www.onewave-ai.com/blog/claude-partner-network-explained)
- [GDPR-Compliant Employee Monitoring checklist](https://gstride.ai/blog/gdpr-compliant-employee-monitoring/) · [Germany Employee Monitoring Laws: BetrVG & GDPR](https://www.employee-monitoring.net/compliance/employee-monitoring-laws-germany) · [Article 88 GDPR and workplace privacy (Oxford, IDPL)](https://academic.oup.com/idpl/article/12/4/276/6668508)
- [Combining Privacy Preserving Telemetry with Differential Privacy (Divvi Up)](https://divviup.org/blog/combining-privacy-preserving-telemetry-with-differential-privacy/) · [Designing Privacy-Preserving Product Analytics](https://consensuslabs.ch/blog/designing-privacy-preserving-product-analytics)
- [Open Badges 3.0 / W3C Verifiable Credentials (1EdTech)](https://www.imsglobal.org/spec/ob/v3p0) · [Open Badges 3.0 explained](https://anonyome.com/resources/blog/open-badges-3-explained/)
- [How Clutch verifies reviews](https://help.clutch.co/en/knowledge/how-clutch-verifies-reviews) · [Clutch research methodology](https://clutch.co/methodology)
- [HubSpot Solutions Partner Program tiers & benefits](https://www.hubspot.com/solutions-partners-tiers-and-benefits-2026) · [How to Vet a Salesforce or HubSpot Consulting Partner](https://vantagepoint.io/blog/hs/vet-salesforce-hubspot-consulting-partner-2026)
- [Upwork Work Diary](https://support.upwork.com/hc/en-us/articles/35119210462995-Work-diary) · [Remote freelancers on tracking software (BuzzFeed News)](https://www.buzzfeednews.com/article/carolineodonovan/upwork-freelancers-work-diary-keystrokes-screenshot)
- [How AI Assistants Leak Secrets in Your IDE (Knostic)](https://www.knostic.ai/blog/ai-coding-assistants-leaking-secrets) · [12 AI prompts that leak enterprise data (CIO)](https://www.cio.com/article/4177917/12-ai-prompts-that-leak-enterprise-data-and-how-to-fix-them)
- [Claude Code MCP configuration scopes](https://code.claude.com/docs/en/mcp)
