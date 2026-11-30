# Pass/fail routing on the latest submission

## Overview

Under the manual process there was no clear line between a retailer that passed and one that failed. It came down to the reviewer. This code applies one written rule to every retailer: judge only their latest submission, fail them if it has any serious issue, and attach the reason for each failure to the retailer's data, ready for their return template ([snippet 04](04-retailer-ready-feedback.md)).

## The snippet

```r
# Each retailer's latest submission in this run
latest_files <- master_data_clean %>%
  group_by(retailer) %>%
  filter(created_time == max(created_time, na.rm = TRUE)) %>%
  ungroup() %>%
  distinct(retailer, file)

# Fail if the latest file has any blocking issue; everyone else passes.
# Low (file structure) and Flag (logic) issues are informational only.
fail_retailers <- current_issues %>%
  semi_join(latest_files, by = c("retailer", "file")) %>%
  filter(
    (issue_category == "File Structure Check" & severity %in% c("Critical", "High")) |
      (issue_category == "Data Logic"         & severity == "Fail")
  ) %>%
  pull(retailer) %>%
  unique()

pass_retailers <- master_data_clean %>%
  pull(retailer) %>%
  unique() %>%
  setdiff(fail_retailers)

# Attach the reason for each failure to the data row it relates to
master_data_fail <- master_data_clean %>%
  semi_join(latest_files, by = c("retailer", "file")) %>%
  filter(retailer %in% fail_retailers) %>%
  mutate(month = tolower(month)) %>%
  left_join(
    current_issues %>%
      filter(severity %in% c("Fail", "High", "Critical")) %>%
      mutate(month = tolower(month)) %>%
      # Cross-fuel issues (fuel = "Both") become one row per fuel so they can join
      mutate(fuel = if_else(fuel == "Both", list(c("Electricity", "Gas")), as.list(fuel))) %>%
      unnest(fuel) %>%
      # summarise() rather than distinct(): collapses any duplicate keys safely
      group_by(file, retailer, fuel, month, ref = key_ref) %>%
      summarise(
        details  = paste(unique(details), collapse = "\r\n"),
        severity = first(severity),
        .groups  = "drop"
      ),
    by = c("file", "retailer", "fuel", "month", "ref")
  )

master_data_pass <- master_data_clean %>%
  semi_join(latest_files, by = c("retailer", "file")) %>%
  filter(retailer %in% pass_retailers) %>%
  mutate(month = tolower(month))
```

*From the logic-check script. The code is unchanged; comments are rewritten for outside readers.*

## Why it matters

**Technical.** Routing is decided per *retailer*, not per file. Per-file routing could upload part of a retailer's data while another part was held back. Only the latest file counts, so issues that a retailer fixed in a resubmission no longer count against them. Two severity vocabularies (Critical/High/Medium/Low for file structure, Fail/Flag for logic) keep the audit log consistent with the file-validation script, and the routing rule says exactly which severities are blocking. Each check writes to one fixed indicator row per fuel (`key_ref`). That row decides where the comment lands in the return template. Because the row is fixed, issue text joins straight onto the data and the return-template step needs no further matching. Issues that span both fuels are expanded into one row per fuel so they join too.

**Business impact.** Every retailer is judged the same way, and the result can be explained: each failure carries the text of the check that failed it. The analyst only reviews the retailers that fail: in the trial run, that was 23 of 61. Passed retailers' data can be uploaded during the quarter without waiting for everyone else, which keeps the preliminary reporting table current.

[← Back to README](../README.md)
