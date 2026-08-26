# How Google Workspace Works

Operate Gmail, Calendar, Drive, Docs, and Sheets through verified Workspace workflows.

![Detailed systems blueprint for Google Workspace](../assets/system-blueprint.png)

## Stages

### 1. Resolve the exact Workspace surface and target

**Primary surface:** `User request`

Record the input, operation, observable output, and any decision that changes scope. Stop here if the output is missing, contradictory, or insufficient for the next stage.
### 2. Inspect existing item IDs and permissions

**Primary surface:** `Gmail and Calendar`

Record the input, operation, observable output, and any decision that changes scope. Stop here if the output is missing, contradictory, or insufficient for the next stage.
### 3. Prepare the smallest read or write operation

**Primary surface:** `Drive and Docs`

Record the input, operation, observable output, and any decision that changes scope. Stop here if the output is missing, contradictory, or insufficient for the next stage.
### 4. Preview recipients sharing or mutations

**Primary surface:** `Sheets data`

Record the input, operation, observable output, and any decision that changes scope. Stop here if the output is missing, contradictory, or insufficient for the next stage.
### 5. Execute through the authorized connector

**Primary surface:** `Verified Workspace result`

Record the input, operation, observable output, and any decision that changes scope. Stop here if the output is missing, contradictory, or insufficient for the next stage.
### 6. Re-read the item and report canonical links

**Primary surface:** `Verified Workspace result`

Record the input, operation, observable output, and any decision that changes scope. Stop here if the output is missing, contradictory, or insufficient for the next stage.

## Failure handling

- **Authorization failure:** do not probe credentials or broaden access; report the missing authority.
- **Target ambiguity:** stop before mutation and request the minimum identifying information.
- **Tool or service failure:** retain error evidence, retry only safe transient failures, and cap retries.
- **Verification failure:** classify the run as incomplete even when the preceding operation returned success.

## Completion evidence

The handoff should contain the original request, inspection state, preview or plan, exact execution result, direct verification, and a final receipt naming limitations and withheld actions.
