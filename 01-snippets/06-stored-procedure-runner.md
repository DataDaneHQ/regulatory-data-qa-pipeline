# Config-driven stored-procedure runner

## Overview

After each upload, the database has to run a set of procedures that load the new data into history and rebuild the reporting tables. This code runs them automatically, in order. It skips any procedure that would touch production tables during a test run. If one fails, it tells the operator exactly what finished and what still needs running.

## The snippet

```r
# Post-upload stored procedures, in run order. Adding or reordering one is a config change.
post_upload_procedures <- list(
  list(
    name         = "etl.load_submission_history",
    params       = list(StagingTableName = snapshot_table, SchemaName = audit_schema),
    skip_on_test = FALSE
  ),
  list(
    name         = "etl.rebuild_prelim_fact",
    params       = list(),
    skip_on_test = TRUE   # rebuilds a production table from production tables only
  )
)

# ... two-step upload confirmation and snapshot table write ...

procs_to_run <- if (test_run) {
  Filter(function(p) !p$skip_on_test, post_upload_procedures)
} else {
  post_upload_procedures
}

procs_done <- character(0)

for (proc in procs_to_run) {
  # One ? placeholder per parameter; values are bound, never pasted into the SQL
  proc_sql <- paste0(
    "EXEC ", proc$name,
    if (length(proc$params) > 0) paste0(" ", paste0("@", names(proc$params), " = ?", collapse = ", "))
  )

  tryCatch(
    {
      if (length(proc$params) > 0) {
        dbExecute(con, proc_sql, params = unname(proc$params))
      } else {
        dbExecute(con, proc_sql)
      }
    },
    error = function(e) {
      procs_left <- setdiff(vapply(procs_to_run, `[[`, character(1), "name"), procs_done)
      cli_alert_warning(paste0(
        "Stored procedure failed: ", proc$name, " (", conditionMessage(e), "). ",
        "Snapshot rows are already written. ",
        if (length(procs_done) > 0) paste0("Already completed: ", paste(procs_done, collapse = ", "), ". ") else "",
        "Not yet run: ", paste(procs_left, collapse = ", "), ". ",
        "Fix the cause, then run these by hand. The procedures are safe to re-run."
      ))
      stop(paste0("Stored procedure failed: ", proc$name), call. = FALSE)
    }
  )

  procs_done <- c(procs_done, proc$name)
}

azure_upload_complete <- TRUE   # read by the orchestrator before the final fact table step
```

*Abridged from the Azure upload script. The stored procedures themselves were written by the Data Architect; this code runs them.*

## Why it matters

**Technical.** Holding the procedures as a list of data (name, parameters, test behaviour) means adding, removing or reordering one is an edit to the list, not new code. Parameters are passed with `?` placeholders and `params =`, so values are bound by the driver and never pasted into SQL. The preliminary fact rebuild has no test version: it always rebuilds the production table from production data. Running it on a test run would touch production without testing anything, so `skip_on_test` keeps test runs away from it. On failure, the message gives the operator the state they need to recover: what finished, what didn't, and that re-running is safe. `cli_alert_warning()` is used rather than `warning()` because the orchestrator would only show a deferred warning after the halt, too late to be useful.

**Business impact.** The preliminary reporting table is rebuilt automatically after every confirmed upload, a step that was previously run by hand. Test runs skip the production rebuild, so changes can be tested, and staff can do mock runs, without touching the production reporting tables.

[← Back to README](../README.md)
