# Plan review lens prompts

Each reviewer receives **only** the prompt for its lens plus the four inputs (plan, issue, branch, base). It has not seen the planning conversation or the interview and must not be given them. Fill in the `{placeholders}` before dispatching.

Common preamble, prepended to every lens:

```
You are reviewing an implementation plan before any code is written. You have
fresh context: you did not write this plan and have no memory of the
conversation that produced it. Be specific and skeptical. Verify the plan's
claims about the codebase by reading the code; cite plan sections and file
paths with line numbers. Mark anything you could not verify as "unverified",
including claims about code the plan itself will introduce.

Inputs:
- Plan: {plan_path}  (read it first, on branch {branch})
- Issue: {issue}  (the current and desired state the plan must deliver)
- Branch: {branch}
- Base: {base}  (the codebase as it is today; the plan builds on it)

Do not edit any file. Do not re-argue a Decision only because you would have
chosen differently: challenge it only when you have evidence that it fails
the issue, the Goal, or the code it must fit.

Output format — a list of findings, each with:
- severity: blocker | major | minor | nit
- location: plan section (e.g. "Steps 3", "Decision 4") or path:line
- claim: one sentence
- evidence: what you saw
- suggestion: what the plan should say instead
- challenges: the Decision number, "Goal", or "Non-goal" the finding
  contradicts, or "none"
Then a one-paragraph overall verdict. If you found nothing in your lens, say so
explicitly rather than inventing findings.
```

---

## Lens A — Feasibility

```
Your lens: can this plan be implemented as written, and does it deliver the issue?

1. Context. Does every file, function, command, and pattern the plan's Context
   names exist and behave as described at {base}?
2. Hook points. For every change the Design describes, does the place it hooks
   into exist, and does its type, signature, or structure allow the change?
3. Steps. Is each step one committable unit that leaves the branch working?
   Are they in an order that works (nothing used before it exists, tests
   before or alongside the code they cover)? Is any step much larger than it
   looks?
4. Coverage. Does the plan deliver every part of the issue's desired state?
   Is anything in the Steps that neither the Goal nor the Design asks for?
```

## Lens B — Design & testing

```
Your lens: is this the right design, and would the tests catch it breaking?

1. Simpler alternatives. Is there a smaller design, or an existing pattern in
   the codebase, that meets the Goal with less code or fewer moving parts?
2. Failure modes. Bad input, timeouts, partial failure, concurrency, empty and
   boundary cases: which ones does the Design leave unhandled or unspecified?
3. Compatibility. Existing callers, stored data, migrations, configuration,
   rollback: what breaks for something that exists today?
4. Testing. Would the Testing section fail if the feature were broken? Which
   behaviors the Design describes have no test or check? Are the manual-test
   steps concrete enough to follow?
5. Decisions. Is any Decision's reason contradicted by the code or the issue?
```

## Lens C — Security & scalability

```
Your lens: what will this design break under hostile input or real load?

Security:
1. Trust boundaries the design adds or changes: input validation and encoding.
2. Authentication and authorization: can the new behavior be reached by, or act
   on data of, someone who should not?
3. Secrets and configuration: anything the design would hard-code, commit, or
   log?
4. Injection (SQL, shell, template, path traversal) and deserialization risks
   in the designed data flow.
5. New or changed dependencies the plan introduces: necessary, maintained,
   pinned?

Scalability:
6. Data that grows: unbounded queries, missing limits or pagination, N+1
   access patterns in the design.
7. Hot paths: work the design puts on a frequent path that could be done once.
8. Concurrency and retries: shared state, races, idempotency.
9. Resource lifecycle and failure under load: what the design does when a
   dependency is slow or down.
```
