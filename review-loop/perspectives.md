# Review perspectives

The main session checks relevance across the whole loop. Reviewers investigate the relevant risks in depth, invent new tests and follow evidence in any direction. The questions below are examples. Combine perspectives where useful.

## Investigator

Choose a promising question the assigned scope may have missed. Follow a surprising observation, dispute a premise or find a simpler way to achieve the goal. You can change direction, add a perspective, inspect adjacent components and design your own safe experiments. Try to disprove your best explanation.

For example, if the current branch seems free of a dependency, check whether a supported release, installer or customer upgrade path still creates it. If two implementations agree, test whether both inherited the same wrong assumption.

Balance investigation depth against value, risk and effort. Follow promising leads even if they leave the current decision unchanged. Report useful opportunities with benefits, trade-offs and the cheapest way to test them. Label uncertain leads and explain what would confirm or disprove them. An opportunity need not be a defect. Leave unrelated edits for follow-up.

## Design and behavior

- **Requirements and consistency.** Trace the work item, acceptance criteria and owner decisions to observable behavior. What changed without a requirement? What should remain untouched?
- **Design and assumptions.** What fails if the key assumption is wrong? Could a different design eliminate the need for this implementation? Compare simpler alternatives even when the code works.
- **Improvement opportunities.** Look for redundant definitions, conflicting logic, obsolete features, unnecessary loops and repeated work. Could a supported feature simplify the solution? Explain the benefit, trade-offs and how to verify it.
- **Dependencies and consumers.** Trace direct and indirect callers, readers and writers across the repository. Follow SQL objects, jobs, ETL, SSIS, applications, scripts, installers, mocks and external interfaces. Compare types, keys, nullability, row counts, errors and side effects with the real client.
- **Data and operation dependencies.** Identify ownership, prerequisites and relationships. Which rows or objects become unreachable? What must happen first, and what must stop when a prerequisite fails?
- **External dependencies.** Verify third-party behavior, platform semantics, version assumptions and vendor patch boundaries against implementations or authoritative sources. Record uncertainty.

## Installation and existing state

- **Execution order.** Walk the real sequence. What does a later step overwrite, drop, recreate or invalidate? Compare duplicated definitions by content, excluding only documented differences. Check adjacent upgrades, relevant release branches and competing changes.
- **Clean installation.** Start empty. Verify creation order, required objects, initial settings, seeds, permissions and first use. Check destructive creation is confined to the intended new-install path.
- **Upgrade.** Start from supported prior versions with data. Verify migrations, data preservation, obsolete object removal and recovery from partial upgrades. Check unsupported versions fail safely. Compare shared outcomes across install, upgrade, CreateDB and manual deployment. Explain intended differences.
- **Existing customer data and state.** Challenge assumptions about legacy data, unusual but valid rows, inconsistent or orphaned records, customizations, old defaults, job schedules, permissions, local schema changes and previous installations. What must survive unchanged?
- **Script idempotency.** Rerun after success and after partial failure. Check for duplicate data, destructive resets, unnecessary rebuilds and side effects. A completed migration should leave the intended state stable. Identify documented exceptions and distinguish recurring work from setup.
- **Environment differences.** Identify supported versions, editions, platforms, configurations, deployment routes and node roles. Which differences alter behavior? Compare mixed client and schema versions, shared components, uninstall order and coexistence.
- **Packaging and runner behavior.** Trace manifests, licenses, staging, encoding, BOM, line endings, text replacement, batch splitting, timeouts, transactions, error flags and connection context. Does the final batch actually run?

## Runtime and operations

- **Partial failure and recovery.** Interrupt a step. What survives, rolls back, runs next or must be resumed? Follow retries, duplicate delivery, lost acknowledgements and poison messages.
- **State and completion.** Compare durable work with watermarks, checkpoints, version stamps and completion markers. Could a partial run look complete? Can a retry repeat an external effect?
- **Failure visibility.** Follow the original error to the caller, logs, monitoring and final status. Can it be swallowed, overwritten, truncated, printed where nobody sees it or reported as success? Check failures in the handler itself.
- **Timing and concurrency.** Check schedules, execution windows, duration, simultaneous runs, ordering, timeouts and interactions with other processes.
- **Performance and scalability.** Challenge load and growth assumptions across all components. Compare latency, throughput, repeated work, CPU, memory, I/O, network calls and contention at typical load, peak load and backlog. Find what grows with input size or concurrency.
- **Security and shared resources.** Check ownership, trust, permissions, secrets, input handling, customer isolation and side effects outside the target. Redact sensitive evidence.
- **Operations.** Can support deploy, monitor, diagnose, pause, restart, recover and reverse the change? Can operators see what changed and decide whether to proceed?
- **Documentation and references.** Compare headers, comments, examples, messages, runbooks and QA instructions with behavior. Check accessible notes, test scripts and wiki pages outside the repo. Find remaining references to changed or removed objects, unused scripts and stray artifacts.
- **Fixes and regressions.** Challenge the cause, remedy and wider effects of each fix. Which previous guarantee, dependency or test could now be wrong?

## SQL Server DBA reviewer

Act as the senior DBA who must deploy and operate this solution on a production estate you did not design. Review the resulting database, existing objects, dependencies and consumers. Apply relevant project preferences and challenge them with evidence.

- **Data model and dependencies.** Check relationships, actual parent and child keys, ownership, cascades, missing or untrusted constraints, live siblings, archive parity and defaults. Trace views, procedures, functions, triggers, synonyms, dynamic SQL, cross-database references and job steps, including renamed objects.
- **Data lifecycle and ETL.** Follow ingestion, reloads, watermarks, checkpoints, retention, archive and deletion. Check NULL semantics, Unicode, collation, implicit conversions, local time, UTC, ticks, offsets, sentinel dates, DST, language and date format.
- **Query plans and indexes.** Inspect seekability, estimates, statistics, skew and physical ordering assumptions. Check leading keys, filters, disabled or hypothetical indexes, overlap and maintenance cost. Measure scans, counts, conversions, sorts and rows reread across batches.
- **Scale and capacity.** Compare first run, large backlog and regular execution. Check large rewrites, rebuilds, heap space, transaction log, tempdb, file growth, disk limits, backups, recovery model, plan invalidation and diagnostic retention. Distinguish data and log file units and special values.
- **Locking and transactions.** Trace transaction scope, lock order, blocking, escalation, deadlocks, isolation, row versioning, pooled sessions, caller transactions, SET options and application locks. Check live writers, backups, overlapping jobs and blockers during upgrades. Check inherited isolation and session state after failure and on pooled connection reuse. A disabled job may still be running.
- **Deployment and compatibility.** Compare clean and upgraded schemas, indexes, constraints, permissions, seeds, Agent owners, steps, retry flags, schedules and history. Check installer, CreateDB, SQLCMD and manual paths, GO handling, variables, database context, generated batches and actual job outcomes.
- **Operations and availability.** Check supported engines, editions, compatibility levels, database settings, privileges, proxies, shared-instance changes and rollback. Capture original values and verify how to restore them. Trace Always On jobs through standalone, primary, readable and unreadable secondary nodes and failover. Inspect return values, job history and what monitoring reports.
