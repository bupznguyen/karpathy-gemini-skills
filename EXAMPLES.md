# Examples: Applying Karpathy Guidelines in Gemini CLI & Antigravity

Concrete before-and-after examples showing how the five principles eliminate common failure modes when coding with Gemini models.

---

## 1. Grounded Reasoning Before Coding

**User request:** "Add rate limiting to the upload endpoint."

### Without the guideline
- Assumes Express + in-memory token bucket without reading the project.
- Adds `express-rate-limit` to `package.json` even though the service uses Fastify and already has Redis configured.
- Ships code that fails at runtime or duplicates existing middleware.

### With the guideline
1. Reads the router and middleware files first (`read_file` / search).
2. Reports verified observations and surfaces the ambiguity before editing:
   > I checked `src/routes/upload.ts` and `src/plugins/redis.ts` (Fastify + Redis already wired). Before implementing, please confirm:
   > 1. Scope: per-user (`req.user.id`) or per-IP?
   > 2. Limit & window: e.g., 20 uploads per 10 minutes, or another quota?
   > 3. Store: reuse the existing Redis client (recommended for multi-instance) or keep it in-memory?

---

## 2. Simplicity First

**User request:** "Parse this CSV export and return the top 5 products by revenue."

### Without the guideline
Creates `CsvParserFactory`, `AbstractRowTransformer`, `RevenueAggregatorStrategy`, `TopKHeapCollector`, custom error hierarchy, and a config schema (`240 lines`, `4 files`) for a one-off script.

### With the guideline
Writes a single `35-line` function using the project's existing CSV helper (or clean standard-library parsing), computes `revenue = qty * unitPrice`, sorts descending, and slices `0..5`. Zero unused abstractions, immediately readable by any engineer.

---

## 3. Surgical Changes

**User request:** "Fix the off-by-one bug in `paginate()` where page 1 skips the first item."

### Without the guideline
- Fixes `offset = (page - 1) * pageSize`.
- Also reformats 90 lines of unrelated code, renames `pageSize` to `limit`, rewrites JSDoc comments, and deletes an older `legacyFilter()` helper nobody asked about.
- Resulting PR has 140 changed lines and breaks another caller importing `legacyFilter`.

### With the guideline
- Changes only the exact line computing `offset` in `paginate()`.
- Adds one unit test proving `page = 1` includes index `0` and `page = 2` starts at `pageSize`.
- Notes in the final summary: *"Observed an apparently unused `legacyFilter()` on line 88; left untouched because it is outside the requested scope."*

---

## 4. Evidence-First Goal-Driven Execution

**User request:** "Fix the memory leak in the WebSocket worker and make sure it's resolved."

### Without the guideline
Removes one listener, visually inspects the file, and replies: *"Fixed the memory leak by removing the stale event listener."* Never runs a test or heap check.

### With the guideline
1. **Reproduce first:** Writes a short test opening and closing 500 mock sockets and asserts listener count + heap delta -> observes failure (`500` retained listeners).
2. **Apply minimal fix:** Removes the leak in the disconnect handler.
3. **Verify:** Re-runs the exact repro test -> observes `0` retained listeners and full existing test suite passing (`42/42`).
4. **Report honestly:** Shares exact command, before/after counts, and labels it as local test output (not production telemetry).

---

## 5. Context & Multi-Tool Hygiene (Gemini / Antigravity)

**User request:** "Find why `calculateInvoiceTotal` drops discounts on multi-currency orders."

### Without the guideline
- Reads 6 entire 1,200-line files sequentially into context.
- Dumps a 15,000-line debug log directly into the main conversation.
- Context swells, latency spikes, and the model forgets an earlier constraint.

### With the guideline
- Runs one parallel search for `calculateInvoiceTotal` and discount callers.
- Uses targeted line-range reads (`<= 150` lines) around the exact function and its currency conversion helper.
- Runs a single scoped test (`npm test -- invoice.discount`) to reproduce and verify the fix.
- Keeps the session lean, fast, and focused across multi-hour engineering work.
