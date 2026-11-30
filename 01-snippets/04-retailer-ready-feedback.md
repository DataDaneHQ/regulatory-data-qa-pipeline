# Turning issues into retailer-ready feedback

## Overview

Every retailer gets a return template showing their data, and any retailer that fails gets the reasons written in. This code turns the pipeline's raw issue records into short, readable comments: one line per check, with the months it failed in. It then publishes the templates to SharePoint only once every one of them has been built.

![Return template with check comments and failed months in the Comments from ESC column](../00-resources/return_template_comments.png)

*A failed return template. Check 4.09 failed in all three months, so one comment lists Jul, Aug and Sep after the check ID instead of repeating the same text for each month.*

## The snippet

```r
# File-level checks log one representative month, so a month list would mislead
file_level_checks <- c("4.51", "4.54", "4.55", "4.56", "4.57")

# One line per check, with its failed months after the check ID
# e.g. "4.17 | Jul, Sep | CC020 should be less than or equal to CC010."
details_lookup <- master_data_templates %>%
  filter(!is.na(details)) %>%
  select(retailer, fuel, ref, month, details) %>%
  separate_longer_delim(details, delim = "\r\n") %>%
  distinct() %>%
  mutate(
    check_id    = str_extract(details, "^\\d+\\.\\d+(?= \\| )"),
    month_order = match(month, all_months)   # Jul–Jun, not alphabetical
  ) %>%
  group_by(retailer, fuel, ref, check_id, details) %>%
  summarise(
    months      = paste(str_to_title(month[order(month_order)]), collapse = ", "),
    first_month = min(month_order),
    .groups     = "drop"
  ) %>%
  mutate(
    details = if_else(
      is.na(check_id) | check_id %in% file_level_checks,
      details,
      paste0(check_id, " | ", months, " | ", str_remove(details, "^\\d+\\.\\d+ \\| "))
    )
  ) %>%
  arrange(retailer, fuel, ref, first_month, check_id) %>%
  group_by(retailer, fuel, ref) %>%
  summarise(details = paste(details, collapse = "\n\n"), .groups = "drop")

# ... check lines placed above any existing ESC comments; every workbook built and saved locally ...

# Publish only after every workbook is built, so a failed build leaves SharePoint untouched
if (nrow(template_outputs) > 0) {
  # Clear files only, never subfolders, so templates analysts moved to WIP/ are safe
  for (route_name in names(sp_folders)) {
    old_items <- sp_folders[[route_name]]$list_items()
    old_files <- if (NROW(old_items) > 0) old_items$name[!old_items$isdir] else character()
    for (item_name in old_files) {
      sp_folders[[route_name]]$get_item(item_name)$delete(confirm = FALSE)
    }
  }

  # Upload each template to its Failed or Passed folder
  walk2(template_outputs$route, template_outputs$path, function(route, path) {
    sp_folders[[route]]$upload(path)
  })
}
```

*Abridged from the return-template script. Console messages are removed.*

## Why it matters

**Technical.** Every issue's text starts with its check ID (`4.17 | ...`), a convention set in the logic-check script. This code relies on it to group each check's months onto one line, instead of repeating the same text once for every month it failed. Months are sorted in financial-year order (Jul–Jun), not alphabetically. File-level checks get no month list, because they record a single representative month, and listing it would mislead the reader. Publishing is deliberately separate from building. Uploading each template inside the build loop would be simpler, but a failure halfway would leave SharePoint with a mix of old and new templates. Building everything first means a failed build changes nothing.

**Business impact.** The analyst reviews ready-written comments rather than raw check results, and retailers see exactly which check failed and in which months. Templates that analysts have moved to the WIP folder to work on are never overwritten by a rerun.

[← Back to README](../README.md)
