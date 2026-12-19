# Monopoly AI Game · Code and product review

**Recommendation — Archive this iteration. Keep the idea on a very short leash.**

Reviewed 19 December 2026 on `feature/art-polish` at `bc804f1`, 200 commits beyond local `main` at `2ca3015`. The findings below apply to this checkout. No branch was merged, retired or modified.

## The decision

I would stop spending time on this roadmap. A stronger coding model could fix the defects. A stronger opponent model would still be sitting behind a browser that excludes the human from automatic trading, a prompt that dictates much of its strategy, and a contract engine that can pay one side of a failed swap. Finishing the backlog would leave those product incentives intact.

The promising part is the moment an opponent realizes you are short on cash and offers a deal that solves your immediate problem while making you fear what happens in three turns. That needs a fast, opinionated rival, a comprehensible offer, an enforceable consequence and a reason to remember the exchange. This project has much more machinery for explaining a move after the fact than for making that moment happen.

The original [plan](../PLANS.md#L15) made three tiers, a fresh model process per decision, a particular model, private notes, retrieval, tooling and complex finance mandatory. The [final acceptance checklist](../PLANS.md#L1529) has no budget for time between interesting decisions, no requirement for a rival to approach a human on its own and no test of whether anyone wants a rematch. That explains how so much working code accumulated around an unproven game.

## Release blockers

### 1. The rival will not approach a human with a trade on auto-play

The browser looks for set-completing and defensive purchases. Both searches skip human owners. The automatic reply and execution paths require all participants to be AI. A standard AI step requests a board action. It cannot stand in for the missing negotiation step. The human can separately request an AI message, offer, counteroffer or decision. That makes the human responsible for directing the opponent.

In an isolated test of the actual browser helpers, a Park Place holder with $1,500 targeted an AI Boardwalk owner. Changing only the seller to human removed the opportunity, automatic response and execution. In a two-seat human versus AI game this removes the most interesting social interaction by construction.

Even when the model attaches a pitch to a proposal, counter or decision, the server applies the terms or decision and leaves that message out of the conversation. A separate message request is needed. The game keeps more of the character in the audit record than at the table.

[Target selection](../apps/web/app/game-play-surface.tsx#L983) · [Defensive trades](../apps/web/app/game-play-surface.tsx#L1040) · [Replies and execution](../apps/web/app/game-play-surface.tsx#L1295) · [Manual AI controls](../apps/web/app/negotiation-panel.tsx#L1029) · [Speech fields](../services/api/app/ai/decision_schema.py#L170) · [Applied output](../services/api/app/api/games.py#L2965)

### 2. A human can agree to a deal and never receive anything

**Reproduced in Chrome against FastAPI and Postgres.** With two humans I rolled, paid $200 tax, ended the turn and proposed an immediate $50 transfer from Ada to Grace. Both seats accepted. The thread said Accepted. The response controls disappeared. After reloading, the balances were still $1,300 and $1,500. The database-backed API showed zero contracts and zero obligations.

Acceptance records consent. A different endpoint executes the negotiation. Its only game UI caller is the automatic all-AI path. In a separate fresh game, calling that endpoint directly moved the $50 as expected. If acceptance and execution are meant to be separate, the UI still needs a way to finish.

**Repair test** — Have two seats agree in the normal interface, reload, and verify the two balances, deed, event history and contractual obligations. Repeat with one human and one program-controlled seat. No helper request may complete the trade.

[Accept button](../apps/web/app/negotiation-panel.tsx#L1188) · [All-AI requirement](../apps/web/app/game-play-surface.tsx#L1339) · [Execution caller](../apps/web/app/game-play-surface.tsx#L3065) · [Acceptance writes](../services/api/app/api/games.py#L4711) · [Execution endpoint](../services/api/app/api/games.py#L1921)

### 3. Executing an immediate swap can give one party the asset for free

**Reproduced through the real API.** Give the buyer $0 and give the seller Reading Railroad. Propose a $200 cash-for-deed swap, accept for both and execute. The negotiation returned `executed`, the deed changed hands, the buyer still had $0 and the seller still had $1,500. One obligation settled and the other defaulted. In the reverse failure case the seller promised a deed owned by the bank and received $250 anyway.

The settlement loop treats each leg as independent. The endpoint ignores the returned defaults. The transaction commits this outcome successfully. Deliberate credit risk belongs in a clearly identified future promise. A simultaneous exchange needs all-or-nothing semantics. Validate the whole exchange against locked current state, commit all its immediate legs together, and report failure without moving either asset.

A separate failure compounds this. A fully accepted legacy `cash_offer` returned HTTP 422 on execution, yet its thread was then marked `executed` with zero contracts. The endpoint changes status before contract creation and catches the error inside the transaction. A normal return commits the false status.

[Settlement loop](../services/api/app/contracts/settlement_engine.py#L93) · [Individual checks](../services/api/app/contracts/classic_rules.py#L672) · [Status write and caught errors](../services/api/app/api/games.py#L1999) · [Failing lifecycle test](../services/api/tests/test_negotiation_state_machine.py#L285)

### 4. Promises can be ignored, collected early or misrepresented

- **Late.** I executed a $60 deferred payment due on turn 2 and advanced a two-player game to turn 9 through legal moves. The payment was still pending. Normal actions never invoke the scheduled settlement path. The test for automatic enforcement manually calls an enforcement endpoint.
- **Early.** A $60 payment due on turn 10 settled on turn 1 when I supplied its obligation ID directly. The due check is conditional on the absence of that ID.
- **Unfunded.** A standalone $200 interest-bearing loan at 10% created exactly one $220 repayment and advanced $0. The UI describes financing. If an existing debt is intended, the wording and necessary companion terms must be explicit.
- **Misquoted.** The browser writes `share_percent` but reads `percentage` in its summary. A 25% share displays as 0%. The loan summary reads generic fields instead of the actual principal, lender and borrower. Free text can override the economics entirely. These examples were reproduced using the TypeScript draft and summary functions.

Restrict the playable set to one supported future promise until the engine can originate it, trigger it from actual events, settle once and explain it using the same values the player accepted.

[Action commit](../services/api/app/api/games.py#L1005) · [Due check](../services/api/app/contracts/settlement_engine.py#L94) · [Manual test trigger](../services/api/tests/test_contract_execution.py#L489) · [Repayment generation](../services/api/app/contracts/execution.py#L238) · [Preview](../apps/web/app/negotiation-panel.tsx#L152) · [Term creation](../apps/web/app/negotiation-panel.tsx#L279)

### 5. A normal card can leave everybody waiting

**Reproduced in Chrome and the API.** Two humans, seed `review-935`, seat two starts with $5. Seat one rolls doubles and draws Collect From Each Player. The board reports “Grace owes Ada $10”. The server lists payment and bankruptcy for Grace. Ada has no legal action. The browser requests the turn owner's actions, and only auctions get a special check for other players. Switching to Grace's tray does not redirect the controls. End Turn stays disabled.

There is a separate engine bug. With seed `1115`, three seats and Grace starting with $5 and Mediterranean Avenue, I mortgaged the property and paid the $10 through the API. The engine forgot to collect from Linus. Final balances were $1,510 / $25 / $1,500. Correct balances were $1,520 / $25 / $1,490.

The server needs to return the player who must respond, distinct from the turn owner, and retain the remaining card effects while an interruption is resolved.

[Debtor-only actions](../services/api/app/rules/actions.py#L244) · [Card loop](../services/api/app/rules/mechanics.py#L413) · [Debt completion](../services/api/app/rules/actions.py#L883) · [Browser actor](../apps/web/app/game-play-surface.tsx#L2498) · [AI actor](../apps/web/app/game-play-surface.tsx#L2920)

## Why it feels slow and impersonal

### Most of the work buys very little decision-making

I drove four scripted human seats through the real HTTP API using seed `review-4`. They bought when they could, paid debts and jail fines, rolled and ended turns. They never negotiated or pursued a building strategy. This measures the workload of that script. Real players will choose differently.

| After this many actions | Turn during action | Events | Median POST over last 25 | Median legal-actions GET over last 25 | Cumulative history fetched |
|---:|---:|---:|---:|---:|---:|
| 25 | 9 | 118 | 27.1 ms | 14.5 ms | 0.72 MB |
| 100 | 36 | 464 | 32.2 ms | 19.6 ms | 10.52 MB |
| 200 | 68 | 944 | 37.8 ms | 27.6 ms | 42.92 MB |
| 300 | 102 | 1,437 | 38.7 ms | 32.9 ms | 97.61 MB |

Of the 300 actions, 116 were rolls, 101 ended a turn and 51 settled a debt. That's 268 actions in three routine categories. Some of those moments can involve genuine choices. **The software pays for a fresh model process even when the choice count is one.** In a separate two-seat AI-first game, seed `review`, I reconstructed the first serialized prompt from the actual audit row. It was 20,721 UTF-8 bytes for the sole legal move `ROLL_DICE`. The opening roll leads to a sole `END_TURN` in an isolated engine probe.

The opponent runtime is pinned to `gpt-5.4-mini` with low reasoning. Changing the model used to develop the game does not change the model that plays. Changing the latter still leaves the serial calls and the hard-coded strategy.

[Browser AI request](../apps/web/app/game-play-surface.tsx#L2772) · [Model constants](../services/api/app/ai/orchestrator.py#L38) · [Command](../services/api/app/ai/orchestrator.py#L214) · [One process per decision](../services/api/app/ai/orchestrator.py#L305)

### The program tells different characters to make the same move

The guidance functions receive the state, actor, actions and deals. Personality is appended separately. On identical purchase and management positions, 20 generated profile variations changed the profile while the recommended payloads stayed identical. The prompt tells the model to follow exact action payloads, offer templates and response templates. A live model can deviate, but the design actively discourages it.

An especially revealing example comes from passing the suggested offers back through the seller's evaluation. With $1,500 on each side and the buyer one deed from completion, the default offers were rejected across all ten groups tested. For Boardwalk the buyer offers $500, midway between $400 and $600. The seller requires $600. The browser's automatic counteroffer rule looks for a deed the responder would receive, so the seller in this case cannot use it. After rejection the browser selects the same opportunity again. The cycle repeats in the recommendation logic. A live model might break it.

[Context assembly](../services/api/app/ai/context_pack.py#L87) · [Instructions](../services/api/app/ai/context_pack.py#L3369) · [Offer](../services/api/app/ai/context_pack.py#L2072) · [Floor](../services/api/app/ai/context_pack.py#L2578) · [Thread filter](../apps/web/app/game-play-surface.tsx#L1154) · [Counteroffer](../apps/web/app/game-play-surface.tsx#L1261)

### A brief AI outage can end the session

With the executable deliberately unavailable, the first mandatory AI step was blocked. Retrying returned HTTP 409 `game_ai_blocked`. Ordinary actions are also refused. There is no normal way to retry the same unchanged position. Rejecting invalid output is sound. A retry that preserves the board and failed attempt would satisfy the same no-substitute principle.

There is also a cross-game race. Every request rewrites one schema file while the AI lock is per game. Two synchronized fake runners asking for different decision types both read the second type. Use immutable per-type or per-attempt schema paths.

[Persistent blockage](../services/api/app/ai/enforcement.py#L801) · [Action guard](../services/api/app/api/games.py#L946) · [Retry guard](../services/api/app/api/games.py#L2340) · [Game lock](../services/api/app/api/games.py#L2535) · [Shared schema](../services/api/app/ai/orchestrator.py#L188)

### Memory and retrieval have weak links to actual play

Ordinary action requests send only a mode and skip retrieval unless a query is explicitly supplied. Separately ranked memory still reaches the player. Negotiations trigger an index refresh that rewrites game documents and upserts 118 static records before searching for rules and memory. The default search text omits the actual deal. The local MCP server exists as a separate operator tool. The game launcher does not configure this project's server for the rival.

A synthetic memory test exposed another problem. A compacted summary scores at least 1,400, above even a new maximum-importance raw belief. Twelve low-value summaries crowded a fresh 10/10 belief out of the default twelve slots. Detailed scoring metadata also goes back into prompts. A small list of unpaid promises, witnessed betrayals and recent refusals would be easier to evaluate directly.

[Retrieval](../services/api/app/ai/context_pack.py#L318) · [Query construction](../services/api/app/ai/context_pack.py#L404) · [Index writes](../services/api/app/rag/retrieval.py#L111) · [Summary scoring](../services/api/app/ai/memory.py#L184) · [Importance floor](../services/api/app/ai/memory.py#L540) · [Metadata](../services/api/app/ai/context_pack.py#L3281) · [MCP entry point](../services/api/app/mcp/server.py#L19)

### History is a secondary performance problem

The benchmark fetched the full event list exactly once after each action. The final response was 659,541 bytes. Those cumulative numbers describe the probe. Browser traffic will vary. The browser invalidates history and seven other query families once on action success and again for each streamed event. The stream sends one batch and disconnects. A new merged array also causes full log formatting during motion, before trimming to 120 rows. Fetch changes by sequence, refresh once per committed action, and keep the full audit view off the play path.

[Full history](../services/api/app/api/games.py#L1076) · [Event stream](../services/api/app/api/games.py#L3476) · [Browser refresh](../apps/web/app/game-play-surface.tsx#L2657) · [Log mapping](../apps/web/app/game-play-surface.tsx#L1607)

## What it feels like on screen

**The visual failure is mostly about where attention goes.** The board is recognizable, color groups and deed cards are useful, and the roll log is readable. At 1440 × 900, a new game used about 630 pixels of width for an empty log. The Roll dice button began at y = 1,109 on a 4,350-pixel document. It also started below the fold on a 2507 × 1202 viewport. The desktop layout test specifically protects a log wider than 500 pixels and never checks the opening action is on screen. That directly misses the [art acceptance criterion](../ART_PLAN.md#L645).

I scrolled to play, which put the board out of view. On an immediate cash offer, I was shown a property ID field populated with `property_reading_railroad`, a due round, a percentage and a button for adding sample complex instruments. The opponent gets a small token and a tab. This is a developer interface with a board in it. Better illustration alone would leave the experience largely intact.

**Even the animation contradicts the action.** On `review-11` the first roll is 1 + 6. Chance sends the player back three spaces to Income Tax. The path walks forward from 7 to 4 via 8 through 39 and GO. I saw the token pass Atlantic Avenue and reach Park Place while the panel already demanded $200 at Income Tax. I paid during the animation. Humans can interrupt it. Auto-step waits. At 700 ms for dice, 440 ms per step and 480 ms to settle, the path schedules 20.54 seconds for 44 steps. An ordinary seven already schedules 4.26 seconds.

[Layout](../apps/web/app/game-play-surface.tsx#L3289) · [Desktop test](../apps/web/e2e/game-table-layout.spec.ts#L20) · [Draft defaults](../apps/web/app/negotiation-panel.tsx#L229) · [Timers](../apps/web/app/game-play-surface.tsx#L197) · [Path direction](../apps/web/app/game-play-surface.tsx#L729) · [Auto-step wait](../apps/web/app/game-play-surface.tsx#L3049)

## Other defects worth preserving as regression cases

| Priority | Reproduction and impact | Where to start |
|---|---|---|
| High | A $0 immediate transfer sent in the browser's array format correctly returns 422. Every subsequent GET of that game's deals returned 500. The audit stores a list, while the response requires an object. Keep invalid submissions out of the playable list and test reading after rejection. | [Stored terms](../services/api/app/api/games.py#L3809) · [Response](../services/api/app/api/games.py#L5659) · [Type](../services/api/app/api/games.py#L488) |
| High | Two fresh humans, seed `review-4`. A roll recorded on `main` fails replay on this branch at event 7, a Chance draw. The new reducer puts most drawn cards back at the bottom of the deck. The prior version put them in a discard pile. Both versions use the same ruleset identifier. A later snapshot can mask the problem. Retain the old reducer for old saves or migrate them explicitly. This was an in-memory compatibility test using both revisions. | [Deck change](../services/api/app/rules/reducer.py#L255) · [Replay integrity check](../services/api/app/db/persistence.py#L481) |
| High | In a fresh three-human game, seat two had no listed moves. A direct out-of-turn bankruptcy request naming seat three as creditor was accepted without debt. Cash became $1,500 / $0 / $3,000 and seat three took the turn. Distinguish resigning from paying an actual creditor. | [Timing](../services/api/app/rules/timing.py#L59) · [Creditor](../services/api/app/rules/actions.py#L1637) · [Client-created resignation](../apps/web/app/game-play-surface.tsx#L2873) |
| High | A player with $10 failed the third jail roll, had $50 subtracted directly, and finished at −$40 without a pending debt. The invariant check passed in an engine probe. Route this through the payment system. | [Jail fine](../services/api/app/rules/mechanics.py#L130) |
| High | After `POST /end`, legal actions still offered a roll. Submitting it succeeded and appended nine events. The metadata and replayable state disagree. End the game under the same lock and reject later mutations. | [End and legal actions](../services/api/app/api/games.py#L834) · [Mutation guard](../services/api/app/api/games.py#L946) |
| Medium | A counter and an acceptance take the same two row locks in reverse order. A separate test against disposable PostgreSQL 18 with requests synchronized after the first locks reproduced a deadlock. Make every writer lock the negotiation first. | [Proposal](../services/api/app/api/games.py#L1529) · [Acceptance](../services/api/app/api/games.py#L4555) |
| Medium | The setup UI offers a starting player, turn phase, positions, mortgages and buildings. Each nondefault setting is refused with HTTP 422. Cash and ownership work. The parallel mock supports all five extra settings. | [UI payload](../apps/web/app/game-setup.tsx#L509) · [Production input](../services/api/app/api/games.py#L172) · [Mock](../apps/web/scripts/mock-api.mjs#L398) |
| Medium | The generated API schema matches FastAPI, but POST actions has `requestBody?: never` because the endpoint parses a raw request. Type generation cannot catch disagreement about the most important write. Document that body and round-trip real payloads in tests. | [Generated type](../packages/schemas/src/generated/openapi.ts#L1779) · [Endpoint](../services/api/app/api/games.py#L882) |

### Before running it again

**Isolate test data.** The retrieval test defaults to the application's database name, deletes every retrieval index entry and commits after rebuilding just fixture data. The index is rebuildable. This is separate from saved-game deletion. The two fixtures using `drop_all` default to their own dedicated test databases. A separate audit suite hard-codes port 5432. Require a disposable database for every suite and refuse to write to a game database during tests.

[Retrieval test URL](../services/api/tests/test_stage_9_2_retrieval_implementation.py#L52) · [Unfiltered deletion](../services/api/tests/test_stage_9_2_retrieval_implementation.py#L828) · [Hard-coded URL](../services/api/tests/test_stage_11_2_ai_audit_review.py#L47)

**Narrow the local runtime.** Compose publishes three ports without a loopback address, uses predictable default database credentials and bind-mounts the entire host Codex home writable. The example environment calls it read-only. The API has CORS configuration and no caller authentication on the AI step route. Reachability depends on host networking and firewall settings. I found no evidence of misuse. Use loopback bindings, a private database and a dedicated minimal runtime home. The normal startup check also requires Codex authentication even for human-only play.

[Compose](../docker-compose.yml#L5) · [Mount](../docker-compose.yml#L34) · [Example](../.env.example#L14) · [Preflight](../services/api/app/main.py#L46) · [AI step](../services/api/app/api/games.py#L2329)

## Why the earlier review process missed this

There are two games in the repository. FastAPI runs one. A 4,977-line JavaScript mock runs the other. The newest twelve commits all change just `apps/web/scripts/mock-api.mjs` and its strategy tests. That includes “make ai auction bidding competitive” and “preserve monopolies when mortgaging debt.” Across the branch, 28 commits touch only mock API files. The titles can give a misleading impression of what improved for players.

- The [default browser configuration](../apps/web/playwright.config.ts#L27) starts the mock. The [contract test](../apps/web/e2e/stage-10-5-full-playability.spec.ts#L351) uses a seed for which the mock [accepts for everybody and creates a contract](../apps/web/scripts/mock-api.mjs#L1401). This run failed later on log text. Even a green run would say nothing about the missing production step. The gated [real acceptance test](../apps/web/e2e/final-local-acceptance.spec.ts#L96) supplies the contract through a helper HTTP request.
- The [scripted game to completion](../services/api/app/rules/simulation.py#L146) has a two-action limit. Player one rolls and player two immediately declares bankruptcy. This tests a terminal state. It gives no evidence about how a competitive match ends.
- The [live strategy smoke](../services/api/scripts/live_codex_ai_strategy_smoke.py#L2353) includes hints such as telling the agent to buy Boardwalk in the case that scores buying Boardwalk. That can test instruction following. It cannot establish strategic quality.
- [The earlier playability review](../docs/frontend-playability-review.md#L9) combines scripted browser checks with a separate live signal. That misses the continuous human experience of waiting, negotiating and observing consequences. The old [smoke report](../SMOKE_REPORT.md#L80) is historical evidence only.

The code organization compounds this. `games.py` is 5,778 lines, `context_pack.py` 3,512 and `game-play-surface.tsx` 3,351. The more important problem is ownership. Both client and server choose trade targets, the browser schedules the opponent, settlement runs separately from the ordinary action path, and tests have their own economy. One system should own the next decision and its consequences. The browser should show the decision and the test double should replace only the external model.

## Verification record

| Check | Result |
|---|---|
| `pnpm run review` | Failed at [scaffold_check.py line 157](../scripts/scaffold_check.py#L157), which still demands a removed `readBackendHealth` call. Ran the substantive suites separately. |
| API pytest | 567 passed, 5 failed. Two obsolete CLI argument expectations, two negotiation execution failures and one expected bankruptcy action missing from the legal list. |
| Web Vitest and schema tests | 165 web and 12 schema tests passed. The checked-in OpenAPI JSON matched the running code's schema. |
| Chrome Playwright | 17 passed, 16 failed, 1 skipped. The skipped spec was real-stack acceptance. Several failures were stale copy or panel expectations such as `DICE_ROLLED` versus a human-readable log. The failure count overstates the number of independent game defects. |
| Production web build, API Ruff and basedpyright | Passed. |
| `scripts/product_smoke.py` | Passed with disposable Postgres, migrations, API and fake AI. |
| Independent integration checks | Production Next.js build in Chrome against FastAPI on the host with all four migrations on isolated Postgres 17 and pgvector. Confirmed hotseat play, the failed transfer, payment lock and motion. Additional API probes covered settlement, illegal state transitions, debug setup and process failure. |
| Replay | Current code reproduced the same state hash from 1,437 events and from the latest of 57 snapshots. The cross-version test above failed. |

I used the original API code and redirected test connections to isolated databases, including an in-memory override for the one fixed database URL. The browser playthrough used the smoke environment with live model calls disabled. I did not use personal Codex credentials, run a paid live match or boot the full default Compose configuration. The model findings describe observed inputs, instructions, helper behavior and failure paths. There is no measured live-model latency or win-rate claim here. The additional concurrency test used a separate disposable PostgreSQL 18 instance with migrations 1–3, without retrieval. Existing game saves were untouched.

## What I would spend another weekend on

**Only if the idea still interests you**, put one human and one rival into a ten-minute midgame. Both need the same asset. Give the player a looming bill and the rival enough leverage to make an uncomfortable offer. For example, the rival offers to cover the bill in exchange for a share of the next two rents. The player can counter, refuse or sell an asset instead. The rival reacts to that choice later. The board shows who benefited and exactly why.

1. **Reuse selectively.** Keep the seeded dice and decks, event reducer, state hashes, static data, validated ordinary moves, selected deed UI and the regression cases above. Test each reused behavior against an independent scenario. A matching replay can reproduce a bad rule perfectly.
2. **Change the product constraints explicitly if you restart.** Let the rules engine advance forced steps. Give the model the choices involving valuation, risk, deceit or persuasion. Preserve validation and auditable retries. Put the rival's proposal, material terms and consequences beside the board. Leave general-purpose finance, retrieval, MCP and the audit notebook outside this experiment.
3. **Give it a stopping rule.** My suggested targets are a meaningful unsolicited offer in the first two minutes, a visible consequence within ten, no scrolling to take the next action, and a rematch someone asks for without prompting. Use the real game and a live opponent for that decision. If the encounter is dull when it starts at the best part, archive the idea too.

These are proposed criteria for a different direction. The present plans require an external process for every AI decision. I would retire that constraint before funding more implementation.
