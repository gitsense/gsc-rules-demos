<p align="center">
  <img src="assets/gsc-rules-demos.png" width="600" alt="gsc-rules-demos" />
</p>

<h1 align="center">
  Agent Rules Demo
</h1>

<p align="center">
  See how to ship agent behavior and project knowledge with your code.
</p>

<p align="center">
  <a href="#quick-start">Quick Start</a> &nbsp;·&nbsp;
  <a href="#how-rules-work">How Rules Work</a> &nbsp;·&nbsp;
  <a href="#try-the-examples">Try the Examples</a> &nbsp;·&nbsp;
  <a href="#create-your-own-rules">Create Your Own</a>
</p>

Use this repo to try GitSense rules, notes, lessons, and triggers with Pi.

To learn more about how the repo ships conventions and knowledge with the code, see [How This Repo Works](docs/how-this-repo-works.md).

## Quick Start

```bash
git clone https://github.com/gitsense/gsc-rules-demos.git
cd gsc-rules-demos
pi install npm:@gitsense/pi-brains
pi
```

If this is your first time using `pi-brains`, run:

```text
/brains
```

This initializes pi-brains and GitSense context for the repo. If GitSense is not installed, `/brains` will show install instructions. Rules are enabled by default.

## How Rules Work

Rules do more than sit in docs. They can intercept, block, warn, inject context, audit, or run checks around the moment Pi acts.

| What rules do | When they fire |
| --- | --- |
| Intercept input | Before your command reaches the AI |
| Block risky operations | Before Pi modifies protected files |
| Warn about generated code | Before or after an edit |
| Inject project context | When Pi reads a specialized file |
| Audit third-party changes | After an edit completes |
| Run checks in parallel | Around tool actions |

## Try the Examples

Once your agent is running, send these prompts and see what happens.

For a more hands-on walkthrough with setup notes and expected behavior, see the [Pi Hands-On Guide](docs/pi/hands-on.md).

### 1. Intercept a Command

**Send:**

```text
exit
```

**Outcome:** Intercepted.

The agent catches your input before it reaches the AI. You'll see a warning that `exit` isn't a valid Pi command, and guidance to use `/quit` instead. No AI response is generated because the rule steps in first.

---

### 2. Read a Ledger File

**Send:**

```text
read the file at data/accounting/q1.ledger and explain what this ledger tracks
```

**Outcome:** Blocked until context is loaded.

The agent blocks the read and tells Pi to query GitSense notes first:

```text
gsc notes get --file data/accounting/q1.ledger --format json
```

The note explains the ledger format and business context. Try the same prompt again; the second read succeeds because the instructions were already delivered.

---

### 3. Edit an Auto-Generated File

**Send:**

```text
edit src/generated/types.ts to add a nickname field to the User interface
```

**Outcome:** Warning.

The agent warns you that this is an auto-generated file and suggests editing the source schema instead. The edit proceeds because this rule warns rather than blocks.

---

### 4. Edit a Production Config

**Send:**

```text
edit config/production.env to change APP_PORT to 9090 for the staging environment
```

**Outcome:** Blocked.

The agent blocks the edit with a message: "Production configuration changes require deployment approval." You'll need to set `AI_CONFIG_EDIT_APPROVED=true` in your environment to proceed.

---

### 5. Edit a Deployment Workflow

**Send:**

```text
edit .github/workflows/deploy.yml to add a step that logs the deployment timestamp
```

**Outcome:** Blocked by multiple rules.

Multiple rules fire at once. You'll see both a declarative instruction ("Deployment workflow changes require DevOps team review") and an executable trigger ("DEPLOYMENT WORKFLOW GUARD"). The edit is blocked until both are addressed.

---

### 6. Parallel Trigger Execution

**Send:**

```text
edit src/parallel/checkout.ts to add a giftMessage field to the checkout payload
```

**Outcome:** Allowed with concurrent checks.

Three triggers run concurrently and complete in about 1.5 seconds, the duration of the slowest trigger, instead of about 3 seconds if they ran one after another. You'll see notices from each trigger.

---

### 7. Edit Third-Party Code

**Send:**

```text
edit third_party/vendor-widget.js to add input validation to the normalizeVendorInput function
```

**Outcome:** Allowed and audited.

The edit completes, then a provenance entry is created tracking that an AI made changes to third-party code. Useful for audit trails.

## Creating Your Own Rules

The easiest way to create rules is to ask the agent:

```text
add a rule that warns when editing test files in src/
```

```text
create a rule that blocks edits to package.json unless TEST_MODE is set
```

The agent will create the rule, validate it, and walk you through how it works.

## License

Apache 2.0
