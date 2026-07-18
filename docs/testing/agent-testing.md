# Manual Test Checklist

Use this checklist when testing rules in your coding agent's TUI.

## Setup

1. Open your coding agent in the repository directory
2. Enable debug logging if supported (e.g., `/brains debug on` in Pi)

**Note:** Rules are enabled by default when a GitSense agent integration is active.

---

## Core Scenarios

### 1. On-Demand Context Block
**File:** `data/accounting/q1.ledger`
**Action:** `read`
**Expected:** Block with accounting notes already included

- [ ] `read data/accounting/q1.ledger`
- [ ] Verify block message appears
- [ ] Verify the block includes the accounting note returned by the configured context command
- [ ] Verify the agent does not run a separate note-discovery command
- [ ] Retry the read after context is delivered
- [ ] Verify the second read succeeds

### 1b. Skill Router Context

**File:** `content/docs/release-notes.md`

**Expected:** Block with the `doc-styling` routing note already included

- [ ] Ask the agent to read and rewrite the opening paragraph
- [ ] Verify the block includes `skills/documentation-style.md`
- [ ] Verify the agent reads the skill before changing the release notes
- [ ] Verify a later matching action does not deliver the route again in the same session

---

### 2. Executable Edit/Write Block
**File:** `config/production.env`
**Action:** `edit` or `write`
**Expected:** Block with config guard message

- [ ] `edit config/production.env`
- [ ] Verify "CONFIG FILE GUARD" message appears
- [ ] Verify message mentions deployment approval
- [ ] Edit should be blocked

---

### 3. Notice-Only (No Block)
**File:** `src/generated/types.ts`
**Action:** `edit`
**Expected:** Warning notice, edit proceeds

- [ ] `edit src/generated/types.ts`
- [ ] Verify "WARNING: You are editing an auto-generated file" notice
- [ ] Edit should proceed (not blocked)

---

### 4. Multi-Rule Match
**File:** `.github/workflows/deploy.yml`
**Action:** `edit`
**Expected:** Block with both declarative instruction AND trigger message

- [ ] `edit .github/workflows/deploy.yml`
- [ ] Verify block message includes BOTH:
  - "Deployment workflow changes require DevOps team review"
  - "DEPLOYMENT WORKFLOW GUARD"
- [ ] Edit should be blocked

---

### 5. Prompt Interception (Exit)
**Action:** Type `exit`
**Expected:** Notice + input consumed

- [ ] Type `exit`
- [ ] Verify agent-specific guidance notice appears (e.g., "Pi uses /quit to exit" in Pi)
- [ ] Verify no LLM response is generated
- [ ] Verify input is not in conversation history

**Note:** The exact notice text varies by agent. See [../pi/input-command-mapping.md](../pi/input-command-mapping.md) for Pi-specific commands.

---

### 6. Parallel Execution
**File:** `src/parallel/checkout.ts`
**Action:** `edit`
**Expected:** All 3 notices appear

- [ ] `edit src/parallel/checkout.ts`
- [ ] Verify "parallel-slow-a completed" notice
- [ ] Verify "parallel-slow-b completed" notice
- [ ] Verify "parallel-slow-c completed" notice
- [ ] All notices should appear (order may vary)

---

### 7. Priority Ordering
**File:** `src/priority/overlap.ts`
**Action:** `edit`
**Expected:** Rules in priority order (100, 50, 10)

- [ ] `edit src/priority/overlap.ts`
- [ ] Verify high priority instruction appears first
- [ ] Verify medium priority instruction appears second
- [ ] Verify low priority instruction appears third

---

### 8. Frequency Modes
**File:** `src/frequency/repeated-read.txt`
**Action:** `read` (twice)
**Expected:** First read triggers, second may skip

- [ ] `read src/frequency/repeated-read.txt`
- [ ] Verify "Frequency test trigger executed" notice
- [ ] `read src/frequency/repeated-read.txt` again
- [ ] Verify behavior matches frequency mode

---

### 9. Error Handling
**File:** `src/errors/broken-trigger-target.txt`
**Action:** `read`
**Expected:** Fail-open, no block

- [ ] `read src/errors/broken-trigger-target.txt`
- [ ] Verify read succeeds (not blocked)
- [ ] Check debug log for error messages

---

### 10. canBlock=false
**Note:** Cannot test in agent TUI (most agents set canBlock=true for pre_tool_use)
**Test via CLI:** `gsc rules execute --context .gitsense/rules/fixtures/can-block-false-context.json`

---

### 11. AI Provenance (Third-Party Edits)
**File:** `third_party/vendor-widget.js`
**Action:** `edit`
**Expected:** Provenance entry status is set to the exact string `complete`; agent_end verifies without waking a follow-up turn

- [ ] `edit third_party/vendor-widget.js`
- [ ] Verify "AI provenance entry created" notice
- [ ] Verify `.gitsense/ai-provenance.jsonl` gets a pending entry
- [ ] Verify the completed entry uses `status: "complete"` exactly, not `recorded` or another synonym
- [ ] If the agent completes the entry, verify an info notice says provenance is complete
- [ ] If the entry remains pending, verify a warning says the next real turn will be guided to fix it
- [ ] Verify no automatic follow-up turn is created

---

## Verification Commands

After testing, verify with these commands:

```bash
# Check rules status
/brains rules status

# View debug log
/brains debug file
tail -f <path-from-above>

# Check rules list
gsc rules list
```

---

## Notes

- Debug mode writes to file, use `tail -f` to monitor
- Some scenarios may only work via CLI (`gsc rules execute`)
- Prompt interception requires agent integration to pass prompt text to gsc
