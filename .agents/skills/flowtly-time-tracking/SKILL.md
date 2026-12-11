---
name: flowtly-time-tracking
description: "Log and inspect work time entries in Flowtly based on in-progress Jira tasks. Use when asked to log hours, record daily work, or check logged time in Flowtly."
---

# Flowtly Time Tracking

Use this skill to inspect and log daily work time in Flowtly based on active tasks from Jira and standard meeting allocations.

## Browser Automation & Tooling (Chrome DevTools MCP)

All interactions with Jira and Flowtly are performed through the browser via the `chrome-devtools` MCP server tools (`list_pages`, `select_page`, `new_page`, `navigate_page`, `evaluate_script`, `take_snapshot`, `click`, `fill`, `type_text`).

**Prerequisite — connect to the user's real browser, don't launch a new one.** The `chrome-devtools` MCP server must be configured with `--autoConnect` (e.g. `claude mcp add --scope user chrome-devtools -- npx -y chrome-devtools-mcp@latest --autoConnect`). Without this flag it launches an isolated, logged-out Chrome instance/profile instead of attaching to the user's actual window — useless for sites requiring login (Jira, Flowtly). `--autoConnect` requires the user's Chrome to have the remote debugging server enabled via `chrome://inspect/#remote-debugging`. If `list_pages` doesn't show the user's familiar tabs (Jira, Flowtly, etc. already open with their session), the server isn't attached correctly — stop and fix the connection before doing anything else, don't fall back to opening fresh unauthenticated tabs.

---

## Workflow Step-by-Step

### 1. Date Resolution & Logging Eligibility

Determine the target date for logging:

- **If the user query explicitly specifies a date** (e.g., `today`, `yesterday`, `last Friday`, `2026-11-04`):
  - Resolve that target date formatted as `YYYY-MM-DD`.
  - Check existing entries in Flowtly for that date. If already fully logged (>= 8 hours), inform the user and ask for confirmation before making any changes.

- **If the user query does NOT specify a date**:
  1. Calculate **yesterday's date** (`YYYY-MM-DD`) and inspect Flowtly for logged entries on yesterday.
     - If yesterday has **no work logged** (0 hours or incomplete): **target date = yesterday**.
  2. If yesterday **already has work logged**:
     - Calculate **today's date** (`YYYY-MM-DD`) and inspect Flowtly for logged entries on today.
     - If today has **no work logged**: **target date = today**.
  3. If **both yesterday and today already have work logged**:
     - **DO NOT log any work**.
     - Report to the user that work is already logged for both yesterday and today (showing the logged hours and descriptions for each day).

---

### 2. Fetch In-Progress Tasks from Jira

Before logging, retrieve active tasks assigned to the user from the Jira backlog:
- **Jira Backlog URL**: `https://ipsos-bht.atlassian.net/jira/software/c/projects/NEXGEN/boards/28/backlog?assignee=712020%3A742380f8-c5d8-45c1-a52b-0ac7dc3eeb89`

1. **Find or open Jira Backlog tab**:
   - Check open tabs via `list_pages`.
   - If a Jira backlog tab exists, select it using `select_page`.
   - If not open, open it with `new_page({ url: "https://ipsos-bht.atlassian.net/jira/software/c/projects/NEXGEN/boards/28/backlog?assignee=712020%3A742380f8-c5d8-45c1-a52b-0ac7dc3eeb89" })`.

2. **Extract In-Progress Tasks via `evaluate_script`**:
   ```javascript
   () => {
     const inProgress = [];
     const cards = document.querySelectorAll('[draggable="true"]');
     cards.forEach(card => {
       const lines = card.innerText.split('\n').map(l => l.trim()).filter(Boolean);
       const statusIdx = lines.findIndex(l => l.toLowerCase() === 'status');
       const status = statusIdx !== -1 && lines[statusIdx + 1] ? lines[statusIdx + 1].toLowerCase() : '';
       const key = lines.find(l => /^NEXGEN-\d+$/.test(l));
       const keyIdx = lines.indexOf(key);
       const summary = lines[keyIdx + 1] || '';

       if (['w toku', 'in progress', 'in-progress'].includes(status)) {
         inProgress.push({
           key,
           summary,
           status,
           description: `#${key} ${summary}`
         });
       }
     });
     // Deduplicate by key
     const seen = new Set();
     return inProgress.filter(item => item.key && !seen.has(item.key) && seen.add(item.key));
   }
   ```

3. **Verify extracted tasks**:
   - **If the extraction returns an empty list, don't trust it immediately** — especially right after a `navigate_page` reload of the Jira tab. The board can take a moment to fetch and render its cards after reload, and `evaluate_script` can run before that finishes, scraping zero `[draggable="true"]` cards even though the board has in-progress tickets. Re-run the extraction script once (or inspect raw card text first, e.g. `Array.from(document.querySelectorAll('[draggable="true"]')).map(c => c.innerText)`) before concluding there are genuinely no in-progress tasks and asking the user.
   - If a second attempt also finds no in-progress tasks, alert the user and ask which tasks should be logged.
   - If in-progress tasks are found, each task description must strictly follow the format:
     `#<KEY> <SUMMARY>`
     *(e.g., `#NEXGEN-1843 GenAI: Replace gemini-2.5-pro with gemini-3.5-flash`)*.
   - **Each task is logged as its own separate time entry.** Never merge multiple tasks' keys/summaries into a single entry's description or combine their hours into one row — one Jira key = one Flowtly entry, even when the user adds extra tickets manually (see below).

4. **User-specified extra tickets**: if the user names a specific Jira ticket to include beyond the in-progress set (e.g. "also log NEXGEN-1820 even though it's not in progress"), fetch that ticket's summary the same way (search the backlog cards for that key, or open the issue directly) and add it to the task list as its own entry before dividing hours in step 3 below. Don't silently drop it for not being "In Progress".

---

### 3. Daily Hours & Task Allocation

- **Standard Daily Total**: 8.0 hours.
- **Meetings**: Always log exactly 1.0 hour. Use a description that starts with `#meetings` but is padded to meet the live 32-character minimum (see step 5.2.4), e.g. `#meetings - daily syncs and status calls`.
- **In-Progress Tasks**: Divide the remaining 7.0 hours across the identified in-progress tasks:
  - Each task duration must be in **0.25-hour (15-minute) increments**.
  - All task durations must sum to exactly 7.0 hours.
  - If equal division does not land on 0.25-hour increments, distribute the extra 0.25-hour increments to tasks in the order listed.
  - Examples:
    - 1 in-progress task: 7.0 hours.
    - 2 in-progress tasks: 3.5 hours each.
    - 3 in-progress tasks: Task 1 = 2.5h, Task 2 = 2.25h, Task 3 = 2.25h (total 7.0h).
- **Default Project ID**: `156` (IPSOS NextGen) unless specified otherwise.

---

### 4. Connect to Flowtly & Inspect Existing Entries

Drive the real Flowtly UI — do not call `api.flowtly.eu` directly via `fetch()`. The Firebase-issued token cached in `localStorage` (`loggedEmployeeSnapshot:*`) is **not** a valid API bearer token even when its JWT `exp` claim looks unexpired — manual calls using it reliably fail with `401 Invalid JWT Token`. Reading the real token out of an authenticated network request (`get_network_request`) is also blocked by the harness's permission classifier as credential exposure, so there is no supported way to grab a working token manually. Drive the UI instead; it reuses the browser's real session with no token handling needed.

1. **Find or open Flowtly tab**:
   - Check open tabs via `list_pages`.
   - If `workspace.flowtly.eu` is open, select it.
   - If not open, open it via `new_page({ url: "https://workspace.flowtly.eu/project-tracking" })`.
   - Confirm it's actually logged in (shows the real work-time calendar, not a login screen) — this should be true automatically if `chrome-devtools` is attached to the user's real browser per the prerequisite above.

2. **Inspect existing logs for a date**:
   - Navigate to `https://workspace.flowtly.eu/project-tracking?month=<YYYY-MM>` for the target month.
   - `take_snapshot` and read the day cell for the target date in the calendar grid — it reports total logged hours directly, e.g. `"17 Mark 17.11.2026 as remote work 0:00 Not filled"` (nothing logged) vs `"... 8:00 1h [IPSOS Mori] IPSOS NextGen 7h +2 more"` (already logged, with a hint of entries).
   - For full detail on existing entries (exact descriptions/hours), click the day cell to open the "Time entries" dialog and read its contents from the snapshot.
   - **Caveat — stale day-cell labels right after a `navigate_page`/reload**: immediately after loading or reloading the calendar, the accessibility-tree label on day cells can lazily show `"0:00 Not filled"` for days that actually have hours logged (confirmed by opening their "Time entries" dialog directly). A fresh `new_page` load is usually accurate; a `reload` of an already-open tab is the case most likely to be stale. If a day's label looks surprising (e.g. a day you just logged now shows 0:00), don't trust it — open that day's dialog to check the real state before concluding data was lost or re-logging it.

---

### 5. Safe Logging & Reconciliation

1. **Compare Existing Entries**:
   - Match existing entries (from the "Time entries" dialog) against planned entries (`#meetings` 1.0h and each `#NEXGEN-...` task).
   - If an entry already exists with identical description and hours, keep it — click "Edit"/"Delete" on the dialog row only for entries that need changing or removing.
2. **Create Missing Entries** — for each planned entry, repeat this whole sequence (each new entry reopens a fresh, empty form; nothing carries over from the previous entry):
   1. Click the target day cell (or "New time entry" inside the "Time entries" dialog after the first entry) to open "Add new time entry".
   2. Click the **Project** combobox, then click the matching option in the listbox that appears (e.g. "IPSOS NextGen"). This must be re-selected for every single entry.
   3. Set **Log time**: use `fill` with `"HH:MM"` (e.g. `"03:30"`), then `take_snapshot` to confirm the value actually landed — `fill`-ing this field opens a duration dropdown as a side effect, and the field can silently snap to the nearest rounder option instead of the exact value typed (observed repeatedly: `"03:30"` landing as `"03:00"`; also the reverse, `"01:00"` landing as `"01:30"`; once landing on a garbled, non-15-min value like `"03:03"` with no dropdown option even marked `selected`). **Never trust the fill result — always re-check via snapshot.** Whatever the field shows, click the correct option in the still-open duration dropdown (e.g. `"3 hours, 30 min"`) to fix it, then snapshot again to confirm before moving on.
   4. Click the **Description** textbox and `type_text` the full `#<KEY> <SUMMARY>` (or the padded `#meetings` text from step 3). **The counter's meaning has flipped over time** — it has shown as a cosmetic max (`"Characters: X / 32"`, longer text still submitted fine) in some sessions and a hard minimum (`"Characters: X (minimum 32)"`, "Add time entry" stays disabled below it) in others. Read the counter text on the actual run: if it says `/ 32`, don't bother truncating long descriptions — they submit fine. If it says `(minimum 32)`, anything short (plain `#meetings` is 9 chars) needs padding to clear 32 chars before the submit button enables; take_snapshot after typing to confirm the count and that "Add time entry" is enabled, not `disableable disabled`.
   5. Ignore the **"Pick task"** button — it does not integrate with Jira (its only menu option is "Create task", an unrelated Flowtly-native task object). Always use the free-text Description field directly.
   6. Click **"Add time entry"**. Then `take_snapshot` to confirm the dialog switched to the "Time entries" list with the new row showing the expected description and hours. **Submission can fail silently** — occasionally the click doesn't register the first time and the "Add new time entry" form is still showing (sometimes behind a full, unexpected page reload rather than the usual in-place dialog swap). If the snapshot still shows the form (not the "Time entries" list), re-click "Add time entry"; if the whole page reloaded, re-open the day's dialog and check whether the entry actually saved before deciding whether to redo it — never assume success or failure without checking, and never blindly resubmit without checking first (that would create a duplicate).
3. **Verify Final State**:
   - After all entries are added, read the final "Time entries" dialog (or the day cell's summary text) to confirm entries sum to 8.0 hours and match the expected breakdown.
   - Report a concise summary of logged entries to the user.

---

## Project ID Mappings
Default project is `156` (IPSOS NextGen). The following project aliases map to IDs:
- `156` or `"IPSOS NextGen"`: IPSOS NextGen
- `207` or `"IPSOS Mori"`: IPSOS Mori
- `157` or `"IPSOS Xtrack Platform"`: IPSOS Xtrack Platform
- `158` or `"IPSOS XtrackList+"`: IPSOS XtrackList+
- `159` or `"IPSOS Quality Assurance"`: IPSOS Quality Assurance
