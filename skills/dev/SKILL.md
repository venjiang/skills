---
name: dev
description: >-
  Implement, fix, and review code within the confirmed scope. Use for changes to observable behavior,
  caller contracts, or shared state, and for reviews of those changes.
metadata:
  version: "0.3.0"
---

# Development and Review

The main session owns the plan, the changes, the verification, and the final verdict.
Use the project's established entry points and verification commands.
Follow the applicable project instructions and the user's language requests for task output.

Use the available delegation tools when a change needs an independent check. In Codex, prefer `scope_reviewer` if it is installed. If Codex cannot select a role by name, look for `~/.codex/agents/scope_reviewer.toml`. If that file exists, give its `developer_instructions` to a general-purpose subagent.

When the dedicated role is unavailable, give a general-purpose subagent a read-only task. Ask it to trace the specified paths and report supported findings with evidence. If delegation is unavailable, check the paths yourself. Report that no independent check took place.

## Before You Write Code

1. Read the latest task record and the applicable project rules. Identify the actual entry points, required changes, and behavior to preserve. Identify the trigger conditions, expected results, and exclusions. For a bug fix, confirm the original failure first. Use one acceptance scenario for results that must hold together in the same operation.
2. Save the confirmed scope, baseline, and verification method in a record that later reviews can read. For uncommitted changes, record the actual diff. For user exclusions, record where the user confirmed them. Keep the record short for a local change.
3. Check for critical handoffs in shared transactions, concurrent operations, contracts between modules, and changes with multiple entry points. If a handoff needs an independent check, ask the reviewer to check it before implementation. Provide the workspace, baseline, confirmed scope, exclusions, and one specific question. For example, check whether earlier results remain valid if a later step fails. Check the feedback before you finalize the plan and the acceptance checks.

## Implement and Verify

1. Make the smallest change that meets the authorized plan. Trace the affected paths and check state changes and external actions. If the original bug remains or the change introduces a regression in scope, find and fix the cause.
2. Prefer existing checks that detect the bug or prove the required result. Use the original trigger conditions to verify the fix. Check the affected behavior that must remain the same. Confirm which tests ran, which paths they reached, and which assertions they checked. Record the final version, the results, and where to find the evidence.
3. Compare the final diff with the task record. Match each required acceptance condition to evidence for the final version. If a required acceptance condition covers multiple affected, supported entry points, verify each path. Record each entry point, trigger state, and observable result. Reuse evidence across paths only if it proves equivalent behavior under the relevant conditions. Mark any path that lacks required evidence as unverified. If verification is blocked, record the missing evidence and what would allow verification to continue.

## Review and Close

1. For an independent review, give the reviewer the actual diff and the affected paths. Include the latest acceptance scope, exclusions and their sources, prior decisions, and current verification evidence. If you already have a review report, check its findings against the task record.
2. For each finding, check why it is in scope, how it occurs in a supported path, and what effect it has. Honor the user's explicit exclusions. Within the authorized scope, fix confirmed defects and verify the affected behavior against the final diff.
3. Before you mark a review as passed, apply the acceptance evidence checks in **Implement and Verify**. Apply them to review-only tasks as well.
   Apply the verdicts and stop conditions in the applicable review rules. If those rules define no verdicts, state whether the review passed, requires a fix, or is blocked on verification. If your checks change the verdict, correct it in the same round. If only the decision on a finding changes, reuse evidence that still applies. Follow the applicable rules for changes to scope and repeated rounds of fixes.
