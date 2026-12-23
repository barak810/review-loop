---
name: review-loop
description: Review and fix a branch with independent reviewers, open investigation, QA and a final review of the fixes.
argument-hint: "[work item or scope] [base=<ref>] [style=solid|smallest]"
disable-model-invocation: true
---

# Review and fix the branch

Use the current task and branch, with these overrides if supplied.

$ARGUMENTS

The main session coordinates reviews, evaluates evidence, fixes technical issues and maintains the record. **Investigate broadly. Keep edits within the agreed task.** Follow new leads without asking for another assignment. Leave unclear requirements and business changes pending for the owner.

Never stage, commit, push, switch branches or discard existing work. Preserve unrelated edits and the index. For inspections, expand `git` in the commands below to `git --no-optional-locks -c diff.autoRefreshIndex=false`. This avoids optional status and diff writes without changing repository settings.

## Establish scope and evidence

1. Identify goals, priorities, requirements, acceptance criteria, constraints and target branch. Default to **solid** (solve the cause simply). **Smallest** means the least change that fully solves it.
2. Read [project.md](project.md), relevant review JSONs and available summaries. Match repository, branch and task. Give a new run a unique section name or ID and fresh round count. On resume, validate scope and revisions, retain the pinned base, original snapshot and round history, and check interrupted work. If the snapshot is lost, record the gap and reconstruct earlier edits from saved deltas and records where possible. Capture and date a private replacement before further edits. It covers only subsequent changes. Missing evidence cannot establish an empty fix delta.
3. For a new run, pin `git merge-base <target> HEAD`. Record worktree root, branch, base SHA, HEAD and `git status --short --untracked-files=all`. Review `git diff <base-sha> --` even on a clean tree. Separately inspect committed (`git diff <base-sha> HEAD --`), staged (`git diff --cached --`), unstaged (`git diff --`) and relevant untracked files.
4. Save a private snapshot before round 1 with relevant files, including untracked inputs, exact bytes, paths, modes and absences. Capture new paths before editing. For scoped files outside Git, use paths and snapshots and state which Git comparisons do not apply.
5. Recheck earlier decisions and verify that previously resolved issues remain resolved on this revision. A fix or mitigation on another branch may be absent here. Repeat stale checks, reopen regressions and record uncertainty. Distinguish requirements, branch decisions, preferences and temporary compromises. Check scope, expiry and superseding decisions. Resolve conflicts from evidence or flag them for the owner.

Before assigning work, accepting results or writing, check the following against the recorded run and the last verified state. Save the starting state for each assignment and compare it again on return.

- Check worktree root and branch even at the same HEAD. If either changed, pause writes and re-establish scope.
- Compare HEAD, status, relevant index entries (mode, object ID, stage, path and visibility flags via `git ls-files --stage -v -z`) and working files (paths, modes and contents, including dirty and untracked inputs).

Preserve outside edits and refresh affected reviews and evidence before counting a round, even when status and the combined diff match. Save each fix's before/after delta privately by finding ID. Flag uncertain overlaps.

## Plan coverage across the loop

Read and follow [qa.md](qa.md) safety rules before any testing. Read [perspectives.md](perspectives.md) and apply its Investigator brief yourself in round 1. Consider **every area** against the task, including the DBA areas for database work. Group related risks. Distinguish what was considered, investigated and tested. Record evidence and gaps. Explain material exclusions. Revisit coverage after fixes.

Account for improvement opportunities, dependencies, clean install versus upgrade, existing customer data, script idempotency, failure visibility, supported environments, performance and scalability. Investigate applicable risks even if the loop ends before round 6. These areas are starting points. Add new ones as evidence warrants.

## Run one round at a time

**Spawn a new isolated sub-agent** for round 2, each round from 4 through 11 that runs, every QA assignment and the final FIX-DELTA. Use the Agent tool with a fresh context. Do not fork the conversation or reuse reviewers across assignments. Wait for and evaluate each result before proceeding.

Use the latest available Sonnet and Opus. Log actual model and effort, substituting the closest available if needed. If isolation is unavailable, review in session and record the fallback. Never count it as blind or independent.

A failed, interrupted or incomplete review never counts as completed or advances a stop streak. Preserve useful evidence. Retry within the same numbered round or complete the work in session and disclose the fallback. If neither succeeds, record the gap and finish as incomplete with the final review where possible. A completed review may report an unavailable or interrupted test as a gap. An interrupted assignment still needs a retry or fallback. If earlier conclusions reached an independent reviewer prematurely, repeat in fresh context or mark the loss of independence.

| Round | Reviewer and effort | Depth | Focus |
|---|---|---|---|
| 1 | Main session | Medium | Whole branch and open investigation |
| 2 | Isolated Sonnet, medium | Medium | BLIND PR review |
| 3 | Main session | High | General review and requirements trace in both directions |
| 4 | Isolated Opus, high | High | SQL Server DBA for database impact, otherwise the relevant specialist |
| 5 | Isolated Sonnet, medium | High | FIX-DELTA against the pre-fix snapshot. If empty, investigate branch regressions. |
| 6 | Isolated Opus, high | High | Investigator challenging design, assumptions and unexplored risks |
| 7–11 | Isolated Sonnet, medium on odd rounds and Opus, high on even rounds | High | Choose different perspectives by risk, discoveries and missing evidence |

Use the project's `/code-review [level]` at the listed depth only where it preserves the assigned context and safety rules. Otherwise perform the review directly in the assigned context.

## Brief each sub-agent

Before each assignment, assemble a fresh brief in memory from the work item, current branch JSON and verified facts. Recheck decisions and conflicts. Refresh HEAD, `git status`, `git log -3` and relevant files where applicable. Keep the pinned baseline. Save a private copy only when useful for audit.

Save the pinned baseline and snapshot location in the review record before the first edit or assignment. Before each assignment, record the active round and attempt, including a distinct scratch path and prefix for tests. On completion, check cleanup and record outstanding resources before closing the attempt.

Send the role, depth, common brief below, [QA safety rules](qa.md), scratch details, paths, pinned baseline, current state, applicable diff commands from setup, relevant untracked inputs and any required snapshot comparison. Include the work item and current requirements. Pass the actual instructions if references are inaccessible.

Every reviewer gets binding requirements, including mandatory technical choices and safety limits. Name the affected versions, environments and expiry where relevant. Clarify ambiguous terms before inferring behavior. State what must hold without the rationale. Omit proposed and selected solutions unless mandated. Exclude prior findings, verdicts and commit messages, including in patch labels. Use neutral excerpts when sources mix requirements with conclusions.

- **BLIND** gets only those inputs. Withhold nonbinding decisions, preferences, review history and exclusions from the fix scope.
- **Other reviewers** also get the focus, applicable owner decisions, standing constraints, active exclusions, target runner and relevant reference sections. Distinguish edit limits from limits on access or execution. Turn unresolved questions and verification gaps into neutral questions.
- **Investigator** gets the brief in [perspectives.md](perspectives.md) and chooses what to pursue. Any reviewer may investigate beyond the assigned focus in any round.
- **DBA** gets the full DBA role in [perspectives.md](perspectives.md) and applicable preferences from [project.md](project.md) and confirmed owner decisions.
- **QA** gets [qa.md](qa.md) in full, supported environments, testable claims and the source of each expected behavior or exception. Label proposed tests and assumptions separately.
- **FIX-DELTA** gets the full raw comparison against the pre-fix snapshot and attributed fix deltas, with outside edits, missing evidence and uncertain overlaps identified. Supply available patches if the original snapshot is lost. Trace interactions and dependencies beyond the diff.

> Review the current implementation, design, assumptions, dependencies and behavior. Actively seek real issues, risks and meaningful improvement opportunities. Follow evidence beyond your focus and the diff. An edit exclusion still permits investigation. Respect access, safety and execution limits. Challenge decisions and constraints with evidence. Consider alternatives that remove the need for the current implementation. Zero findings is valid.
>
> Keep the worktree, index and review record untouched. For inspections, expand `git` to `git --no-optional-locks -c diff.autoRefreshIndex=false`. Never stage, commit, push, switch branches or discard work. Use disposable copies for tests.
>
> Return your independent assessment before seeking earlier explanations or conclusions. Inspect history through patches without messages or notes (e.g. `git log --format= --no-notes -p -- <path>`). Ask the main session for neutral excerpts from mixed discussions. Do not consult prior reviews, session summaries or branch JSON independently. Only the final reviewer may read the record when given it for the second pass. Report accidental exposure to prior reasoning or verdicts promptly. The main session decides whether to reassign or record lost independence.
>
> Return useful evidence in the clearest form. For a defect explain its location, trigger, impact, severity, assumptions, remedy and verification. For an opportunity explain its value and trade-offs. Report uncertain leads as hypotheses. Distinguish what you ran, read or inferred. Identify pre-existing, introduced or amplified behavior. Inspect the source before rating High. For severity based on platform behavior, cite vendor documentation or mark the claim unverified. Separate opportunities, open questions and coverage gaps.

## Evaluate, fix and verify after each round

1. **Check the claim.** Reopen the relevant source before confirming High severity. Inspect mitigations and verify runner assumptions. Resolve disagreements by evidence. Compare merge base, pre-fix snapshot and current state. Distinguish branch changes from loop regressions. Preserve origin when setting priority. Severity measures impact.
2. **Merge by cause.** Merge only the same cause and remedy. Keep source references, symptoms, locations, evidence, dissent and distinct tests. Link issues needing separate fixes. Check for lost requirements, behavior or context after merges, removals, replacements and rejections.
3. **Decide.** Weigh alternatives, value, risk and effort. Explain why a stronger alternative was passed over. Age, prior rejection and a missing lab cannot disprove a finding. Reopen settled decisions only with new evidence or changed requirements. Batch business questions with impact, options and a recommendation. Continue independent work. Investigate promising leads now or assign a neutral question to a later reviewer. Record the value and next check for useful leads outside scope.
4. **Fix.** Establish evidence before editing. Reproduce where practical, address the cause and repeat the check. Preserve intentional behavior, earlier fixes, encoding and line endings. Update affected docs. Inspect the diff and process regressions in this round. If fixes keep failing, reassess and record unresolved risks.
5. **Verify.** Mark fixed and verified only when evidence shows the cause is resolved, acceptance criteria and business rules hold, and relevant regression checks pass. Otherwise state what remains unverified. Correct output alone cannot establish performance, locking or recovery. Update the trace and review record.

## QA reviewer

Spawn a fresh QA sub-agent after each coherent batch of related fixes, including final-round fixes. Run branch-wide QA before deciding to stop, even without edits. QA uses no extra numbered round. Rerun affected cases after changes. Link failures to findings, fix and retest. Never count unrun checks as passed.

## Stop and challenge the result

Allow at most 11 regular rounds. After round 5, once BLIND, specialist, FIX-DELTA and branch QA or their disclosed fallbacks are complete, stop early on either condition.

- Two consecutive high-depth reviews from different perspectives yield no meaningful progress.
- Three consecutive rounds change only documentation with no code impact or other meaningful progress.

Judge significance by consequences for correctness, business behavior, deployment, maintenance and future readers. A one-line comment can change a deployment decision. Treat such a correction as meaningful progress regardless of file type or size.

Finding or resolving a real issue, correcting an assumption, improving design or materially improving evidence counts. Repeats, cosmetics and unrelated follow-ups do not. New QA failures reset the streak. An unresolved in-scope test failure or missed critical mutation blocks early success. Resolve it or report a blocked outcome if no further work is possible. Run the final review either way.

Before early exit, check coverage against the plan, investigate major risks and new leads that could change the decision, address actionable findings and independently review significant fixes. Document missing independence, decisions and unavailable tests. Do not spend rounds waiting for the owner or a lab.

Route uncovered material database changes to the next independent reviewer with the full DBA brief. This includes the final reviewer at the round cap.

**Always spawn one final isolated FIX-DELTA sub-agent** using Opus, high effort and high depth. Maximum 12 numbered rounds including this one.

1. Obtain its independent assessment of root causes, regressions, lost behavior, unnecessary changes and requirement mismatches. If the fix delta is empty, confirm that and challenge branch regressions.
2. Then give that reviewer the JSON to challenge merges, priorities, dispositions and verification. Evaluate results, fix and rerun affected QA. Inspect all last edits. Have the final reviewer check significant ones, using the full DBA brief for material database edits. Flag missing independent review.
3. Before closing, check the combined final implementation against requirements and decisions. Trace interactions across fixes. Revalidate earlier evidence against the final code and environment. Rerun affected checks and reopen unsupported conclusions. For any further fixes, repeat the affected review and verification within this assignment. Do not restart the loop.

## Record and report

Follow the flexible record guidance in [project.md](project.md). Update after each round and at close. Use concise, simple English in records, reports, documentation and comments. Keep documentation accurate. Change it or add comments only when useful.

1. Owner decisions needed, impact, alternatives and recommendations.
2. Remaining issues, risks, open questions and unreviewed fixes.
3. Loop changes, reasons, finding IDs and verification.
4. Significant decisions and changes to prior decisions.
5. Rejected and deferred findings with reasons.
6. Out-of-scope findings and promising opportunities.
7. QA results, retained evidence locations, leftovers and outstanding checks with conditions and expected proof.
8. Coverage, rounds, isolation gaps, stop reason, outcome and record path.
9. Final `git status`, `git diff --stat`, whole-branch stat and a separate summary of loop-only changes including untracked files.

Before retrying interrupted work and at close, the main session checks scratch ownership, cleanup reports and evidence locations. Report any unverified cleanup. Record the actual outcome, including unresolved failures or missing coverage. Leave fixes unstaged.
