# Shared audit log: net-new issues only

## Overview

Several people can run the pipeline in the same quarter, and each run re-checks every submission. Every run therefore finds many issues the log already holds. This code keeps one shared issue history in the database: it compares each run's issues with that history and adds only the new ones.

## The snippet

```r
# Pull this quarter's issue history from the shared audit log.
# Stop if the table is missing rather than carrying on with an empty history.
# Table name is quoted as an identifier; quarter and year are bound as parameters.
audit_log_table <- dbQuoteIdentifier(con, Id(schema = audit_schema, table = audit_table))

qry2 <- paste0("
SELECT *
FROM ", audit_log_table, "
WHERE financial_quarter = ?
  AND financial_year = ?
ORDER BY issue_category, flagged_date
")

old_issues <- if (dbExistsTable(con, Id(schema = audit_schema, table = audit_table))) {
  dbGetQuery(con, qry2, params = list(quarter_target, fin_year))
} else {
  stop("❌ Azure audit table not found — create it before running the pipeline")
}

# ... validate_file() runs every file-structure check and builds new_issues ...

# Stamp the run's financial year: a file's own value can be blank or wrong,
# and those rows would miss the history filter above and be re-pushed every run
new_issues                <- new_issues %>% mutate(financial_year = fin_year)
duplicate_retailer_issues <- duplicate_retailer_issues %>% mutate(financial_year = fin_year)

# What makes an issue "the same issue" across runs
key_cols <- c(
  "file", "issue_category", "issue_type", "details", "fuel", "severity",
  "financial_year", "financial_quarter"
)

current_issues <- bind_rows(new_issues, duplicate_retailer_issues) %>%
  select(-sheet)

# Only issues the audit log doesn't already hold
issues_to_push <- if (nrow(old_issues) == 0) {
  current_issues
} else {
  current_issues %>%
    anti_join(old_issues, by = key_cols)
}

# ... issue log workbook built here ...

if (nrow(issues_to_push) > 0) {
  dbWriteTable(con, Id(schema = audit_schema, table = audit_table),
               issues_to_push, append = TRUE, row.names = FALSE)
}
```

*Abridged from the file-validation script. The logic-check script uses the same pattern, with `month` added to `key_cols` because logic issues are month-specific.*

## Why it matters

**Technical.** The obvious approach is to wrap the history query in `tryCatch()` and treat any error as "no history yet". That would turn a dropped database connection into an empty history, and the pipeline would push every issue again, duplicating the shared log. `dbExistsTable()` followed by `stop()` separates "table doesn't exist" from "can't reach the database" and fails loudly on both. Stamping `fin_year` before the comparison stops rows with a blank or wrong year in the file from slipping past the history filter and being re-added on every run.

**Business impact.** The quarter's issue history lives in a shared database, not on anyone's laptop. If the usual analyst is sick or on leave, anyone on the team with access can pick up the quarter part-way through, run the pipeline and see every issue raised so far, with nothing lost or duplicated.

[← Back to README](../README.md)
