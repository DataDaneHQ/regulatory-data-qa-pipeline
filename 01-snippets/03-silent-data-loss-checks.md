# Catching silent data loss before ingest

## Overview

Retailers fill in Excel templates by hand, and some common habits quietly lose data when the file is read. A month column gets duplicated. A number gets typed as text. Cells get merged to make the sheet look tidy. None of these causes an error: the values just go missing. These checks find all three before import, so the file can be fixed instead of the data being lost.

## The snippet

```r
# One column per month. If a sheet has two headers for one month, both get a
# numeric suffix (e.g. jul_9, jul_15) and the highest suffix wins.
# Must match the ingest script's rule, or validation and ingestion read different columns.
find_month_columns <- function(col_names, relevant_months) {
  colnames_lc        <- tolower(col_names)
  non_month_keywords <- c("comment", "response", "note", "remark", "description", "total")
  month_cols         <- character(0)

  for (mon in relevant_months) {
    matches <- grep(paste0("^", mon, "(_\\d+)?$"), colnames_lc, value = TRUE)
    matches <- matches[!grepl(paste(non_month_keywords, collapse = "|"), matches, ignore.case = TRUE)]

    if (length(matches) > 0) {
      nums              <- as.integer(str_replace(matches, paste0("^", mon, "_?"), ""))
      nums[is.na(nums)] <- 0
      month_cols[mon]   <- matches[which.max(nums)]
    }
  }
  month_cols
}

# read_excel() keeps only the top-left value of a merged range and reads the rest as blank.
# openxlsx has no exported function for merged cells, so this reads an internal field.
find_merged_ranges <- function(fp, sheet_names = c("ELEC", "GAS")) {
  wb <- tryCatch(loadWorkbook(fp), error = function(e) NULL)

  if (is.null(wb)) {
    message("⚠️ Check 2.27 skipped for ", basename(fp),
            ": openxlsx could not load the workbook. Check its ELEC and GAS sheets for merged cells by hand.")
    return(NULL)
  }

  sheet_names <- intersect(sheet_names, names(wb))
  ranges <- map(sheet_names, function(sh) {
    merge_xml <- wb$worksheets[[match(sh, names(wb))]]$mergeCells
    if (is.null(merge_xml) || length(merge_xml) == 0) return(character(0))
    refs <- str_match(merge_xml, 'ref="([^"]+)"')[, 2]
    refs[!is.na(refs)]
  })
  set_names(ranges, sheet_names)
}

# ---- 2.25: values that would silently become NA on ingest ----
for (mon in names(month_cols_present)) {
  values <- dat[[month_cols_present[[mon]]]]

  # str_trim() also strips non-breaking spaces, matching how ingestion trims values
  trimmed_values <- str_trim(as.character(values))

  non_numeric <- trimmed_values[
    !is.na(values) &
      nchar(trimmed_values) > 0 &
      is.na(suppressWarnings(as.numeric(trimmed_values)))
  ]

  if (length(non_numeric) > 0) {
    # ... log check 2.25 (Medium): stops the run at the file-structure checkpoint
  }
}
```

*Abridged from the file-validation script. Comments are rewritten for outside readers.*

## Why it matters

**Technical.** Each of these checks closes a gap where the data looked fine but wasn't. `find_month_columns()` deliberately copies the ingest script's "highest suffix wins" rule. The trim function matches ingestion too: `str_trim()` also removes non-breaking spaces. Using the same rules means validation flags exactly the values ingestion would lose, no more and no fewer. For merged cells, reading `openxlsx`'s internal `mergeCells` field was chosen over unzipping and parsing the sheet XML. It's much simpler code, at the cost of depending on package internals. That risk is documented with a test to repeat after any `openxlsx` update, and the check warns rather than failing silently if a workbook won't load.

**Business impact.** Values that used to disappear on import are now caught before the run continues, so analysts fix the file in SharePoint instead of publishing incomplete figures. Every one of these values would otherwise have been lost without anyone knowing.

[← Back to README](../README.md)
