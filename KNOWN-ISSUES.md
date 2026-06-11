# Known Issues

Tracking recurring issues in the idea-forge workflow. Each issue includes observations, suspected causes, and workarounds until a fix is found.

---

## ISSUE-001: Sub-agents stuck during web research

**Status**: Open
**First observed**: 2026-03-10
**Occurrences**: 7

### Description

Background research sub-agents (launched via `Agent` tool with `run_in_background: true`) hang indefinitely during web research tasks. The agents stop producing output while mid-task — typically during `WebFetch` or `WebSearch` calls. They never complete or return an error; they simply stop progressing.

### Observations

**2026-03-10 — /brd-generator joween**

- 5 research agents launched in parallel (market size, competitors, regulations, target audience, tech validation)
- 3 completed successfully: market size (408s), competitors (318s), tech validation (706s)
- 2 got stuck: **regulations** agent and **target audience** agent
- Both agents were actively making progress (fetching URLs, processing search results) and then stopped
- **Regulations agent** last activity: `WebFetch` call to `iclg.com/practice-areas/data-protection-laws-and-regulations/saudi-arabia` at `2026-03-10T14:37:53Z` — no further output after that
- **Target audience agent** last activity: Processing multiple `WebSearch` results at `2026-03-10T14:35:03Z` — received results but never produced a follow-up action
- Output file line counts remained static (71 and 67 lines respectively) across multiple checks over several minutes
- **Workaround used**: Main agent performed the remaining research directly via `WebSearch` tool instead of waiting for stuck agents

**2026-03-11 — /supporting-systems joween (occurrence 2 + 3)**

- 9 research agents launched in parallel (all 9 supporting systems)
- 8 completed successfully within 3-5 minutes each
- 1 got stuck: **Billing & Payout Administration** agent (stuck TWICE — both original and relaunch)
- **First attempt**: Agent never produced an output file at all. No JSONL log, no target file. Complete silent failure.
- **Second attempt (relaunch)**: Agent started successfully, produced 96 JSONL lines of activity over ~4 minutes. Made multiple WebSearch and WebFetch calls researching Saudi billing tools (Qoyod, Daftra, HyperPay, Moyasar). Last activity: received WebSearch results for "corecave laravel-zatca Phase 2 package" at `2026-03-11T10:23:25Z`. Agent then froze — no further output for 90+ seconds despite search results being successfully returned.
- **Key diagnostic**: The freeze happens AFTER search results are received, not during the fetch. The agent gets results back but never generates a follow-up assistant message. This matches the 2026-03-10 target audience agent pattern exactly.
- **Tool sequence before freeze**: WebFetch → WebFetch → WebSearch → WebFetch → Bash → Read → Read → Read → WebSearch → WebSearch (froze after this last result)
- **Possible cause**: The agent may be hitting a context/token limit after accumulating many search results, causing the model to fail to generate a response (silent failure, no error returned to caller)
- **Workaround used**: Relaunched again with instruction to use fewer web searches and write the file in sections

**2026-03-11 — /tech-research joween (occurrence 4)**

- 15 research agents launched in parallel (all 15 technical capabilities)
- 14 completed successfully within 2-6 minutes each
- 1 got stuck: **ZATCA E-Invoicing Integration** agent (Hero tier — the most research-intensive capability)
- Agent produced 50 JSONL lines of activity. Made multiple WebSearch calls researching ZATCA packages (corecave/laravel-zatca, salla/zatca, Cleartax, InvoiceQ, etc.)
- Last activity: `WebSearch` call for ZATCA SaaS pricing at `~2026-03-11T11:24:13Z`. Output file line count remained at 50 across two checks 15 seconds apart.
- **Pattern match**: Same as previous occurrences — agent receives search results but never generates follow-up assistant message. Consistent with context/token accumulation theory.
- **Notable**: This was a Hero-tier task with exhaustive research instructions — likely generated more search queries than average, increasing context accumulation risk
- **Workaround used**: Main agent completing ZATCA research directly

**2026-03-11 — /pricing-strategy joween (occurrence 5)**

- 3 research agents launched in parallel (Phase 1: Competitive Pricing, Phase 2: Revenue Model, Phase 3: Value Metrics & WTP)
- 2 completed successfully: Phase 2 (216s), Phase 3 (290s)
- 1 got stuck: **Phase 1 — Competitive Pricing Landscape** agent
- Agent produced 20 JSONL lines of activity. Made parallel `WebFetch` calls to Fresha, Salonist, Booksy, Vagaro pricing pages and `WebSearch` calls for Fresha and Glamera pricing.
- Multiple redirects encountered (Salonist 301 → http, Booksy 301 → biz.booksy.com). Fresha pricing page returned JS framework dump (Next.js) with no rendered pricing data.
- Search results were successfully received for both Fresha and Glamera queries. Tool results were delivered back to the agent.
- Last activity: Two `tool_result` messages received at `2026-03-11T12:09:27Z` (Fresha search results and Glamera search results). Agent never generated a follow-up assistant message after receiving these results.
- Output file line count remained at 20 across checks ~8 minutes apart — confirmed stuck.
- **Pattern match**: Identical to all previous occurrences — agent receives search/fetch results but never generates the next assistant turn. Consistent with context accumulation or silent model failure theory.
- **Notable**: This agent had 6 parallel tool calls in-flight (4 WebFetch + 2 WebSearch), receiving results interleaved. The high parallelism may have contributed to the issue — more concurrent results = larger context burst.
- **Workaround used**: Relaunched fresh agent with pre-seeded Fresha pricing data (from the search results the stuck agent had already received) to reduce web fetch burden. Relaunch completed successfully in 220s.

**2026-03-13 — /brd-generator trade-bot (occurrence 6 + 7)**

- 4 research agents launched in parallel (market size, competitors, regulations/Shariah, tech stack)
- 2 completed successfully: **competitors** (257s), **tech stack** (645s)
- 2 got stuck: **market size** agent (107 JSONL lines) and **regulations/Shariah** agent (67 JSONL lines)
- **Market size agent** last activity: `WebFetch` call to Grand View Research AI trading platform market report at `2026-03-13T05:29:09Z`. Agent received search results for SEC algorithmic trading report, then initiated a WebFetch — froze after dispatching the fetch.
- **Regulations agent** last activity: `WebFetch` call to `advancedautotrades.com/is-automated-trading-legal/` at `2026-03-13T05:27:34Z`. Agent had already successfully fetched FINRA algo trading rules and wash sale rules from two other URLs, then froze on the third WebFetch.
- **Pattern match**: Identical to all previous occurrences — agents actively making progress with successful tool calls, then freeze after dispatching another WebFetch. Line counts remained at 107 and 67 respectively across two checks 15 seconds apart.
- **Notable**: Both agents froze on WebFetch (not WebSearch), consistent with the theory that certain URLs cause silent hangs. The regulations agent froze on a blog/guide site; the market size agent froze on Grand View Research (industry research firm with anti-scraping measures).
- **Workaround used**: Main agent completing remaining research directly via WebSearch

### Suspected causes

1. **WebFetch timeout or silent failure**: The `WebFetch` tool may hang on certain URLs (paywalled sites, slow government portals, sites with anti-bot protection) without returning an error, causing the agent to wait indefinitely
2. **Concurrent agent resource limits**: Running 5 agents simultaneously may hit some internal concurrency limit — the 3 that finished were the ones that completed their heavy WebFetch phases first
3. **Large context accumulation**: Both stuck agents had accumulated significant search results (67-71 JSONL lines of tool calls/results) — possible context-related slowdown
4. **Specific URL patterns**: The regulations agent was fetching from `iclg.com` (legal reference site) which may have anti-scraping measures

### Impact

- Delays BRD generation by 10-15 minutes while waiting + diagnosing
- Main agent must duplicate research work that was already delegated
- No data loss (completed agents' results are fully usable)

### Workaround

When sub-agents appear stuck (no output file growth for 2+ minutes):
1. Check output file line count — if unchanged across 2 checks, agent is likely stuck
2. Don't wait further — proceed with main agent performing the remaining research directly
3. Use `WebSearch` (not `WebFetch`) for the remaining queries as it appears more reliable

### Potential fixes to investigate

- [ ] Add explicit timeout to sub-agent research tasks (e.g., 5-minute max per WebFetch call)
- [ ] Reduce parallel agent count from 5 to 3 and see if the issue persists
- [ ] Avoid `WebFetch` on known-problematic domains (legal reference sites, government portals with anti-bot)
- [ ] Add a "heartbeat" check pattern — if agent hasn't produced output in 2 minutes, auto-terminate and return partial results
