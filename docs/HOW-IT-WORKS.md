# How Google Workspace Works

The visuals on this page are static SVGs, so they render directly on GitHub on phones and desktop browsers. Each one is generated from a model specific to this skill.

## System architecture

![Detailed system map for Google Workspace](../assets/system-map.svg)

### Components

- **1. User request:** participates in resolve the exact workspace surface and target.
- **2. Gmail and Calendar:** participates in inspect existing item ids and permissions.
- **3. Drive and Docs:** participates in prepare the smallest read or write operation.
- **4. Sheets data:** participates in preview recipients sharing or mutations.
- **5. Verified Workspace result:** participates in execute through the authorized connector.

## Actor and data sequence

![Actor and data sequence for Google Workspace](../assets/operation-sequence.svg)

### 1. Resolve the exact Workspace surface and target

**Primary surface:** `User request`

Record the concrete input, the operation performed, and the evidence produced at this stage. Continue only when the output is sufficient for the next stage; otherwise preserve the blocker and stop.
### 2. Inspect existing item IDs and permissions

**Primary surface:** `Gmail and Calendar`

Record the concrete input, the operation performed, and the evidence produced at this stage. Continue only when the output is sufficient for the next stage; otherwise preserve the blocker and stop.
### 3. Prepare the smallest read or write operation

**Primary surface:** `Drive and Docs`

Record the concrete input, the operation performed, and the evidence produced at this stage. Continue only when the output is sufficient for the next stage; otherwise preserve the blocker and stop.
### 4. Preview recipients sharing or mutations

**Primary surface:** `Sheets data`

Record the concrete input, the operation performed, and the evidence produced at this stage. Continue only when the output is sufficient for the next stage; otherwise preserve the blocker and stop.
### 5. Execute through the authorized connector

**Primary surface:** `Verified Workspace result`

Record the concrete input, the operation performed, and the evidence produced at this stage. Continue only when the output is sufficient for the next stage; otherwise preserve the blocker and stop.
### 6. Re-read the item and report canonical links

**Primary surface:** `User request`

Record the concrete input, the operation performed, and the evidence produced at this stage. Continue only when the output is sufficient for the next stage; otherwise preserve the blocker and stop.

## Example output shape

![Illustrative output for Google Workspace](../assets/example-output.svg)

The example is a visual contract: a real run may look different, but it should expose comparable state, provenance, and verification information. It is not presented as evidence of a live external action.

## Decision and stop conditions

![Decision guide for Google Workspace](../assets/decision-guide.svg)

The workflow stops when the target is ambiguous, the relevant surface is unavailable or unauthorized, or the final artifact cannot be checked. A logged-in session or successful tool call is not by itself proof that the requested outcome is complete.

## Verification checklist

- Confirm every component shown in the system map exists in the target environment.
- Trace the actor sequence using actual tool output or artifact state.
- Compare the result with the example-output information contract.
- Re-read or reopen the final artifact instead of trusting an attempt message.
- Report omitted stages, unsupported capabilities, and remaining human decisions.
