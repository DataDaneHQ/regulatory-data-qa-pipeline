# Control panel safeguards

## Overview

The analyst starts each run from a small control panel, choosing the quarter and options such as uploading to the database or doing a test run. Some combinations are unsafe, for example rebuilding the production reporting tables during a test run. This code sets or clears dependent options as the user clicks, so unsafe choices are hard to make. It then checks every rule again when the user clicks Confirm & Run.

![Shiny control panel: quarter selection, run options and test switch](../00-resources/control_panel.png)

*The control panel. The four run options sit in the Azure section, and the summary shows every setting before the run starts.*

## The snippet

```r
server <- function(input, output, session) {

  # Ticking Final upload ticks Upload to Azure; unticking it clears Update CPRG Fact Table
  observeEvent(input$final_upload, {
    if (input$final_upload) {
      updateCheckboxInput(session, "azure_upload", value = TRUE)
    } else {
      updateCheckboxInput(session, "fact_table_update", value = FALSE)
    }
  }, ignoreInit = TRUE)

  # Unticking Upload to Azure clears everything that depends on it
  observeEvent(input$azure_upload, {
    if (!input$azure_upload) {
      updateCheckboxInput(session, "final_upload",      value = FALSE)
      updateCheckboxInput(session, "fact_table_update", value = FALSE)
    }
  }, ignoreInit = TRUE)

  # Update CPRG Fact Table can't be ticked on a test run: untick it straight away and say why
  observeEvent(input$fact_table_update, {
    if (input$fact_table_update && input$test_run) {
      updateCheckboxInput(session, "fact_table_update", value = FALSE)
      showNotification("Update CPRG Fact Table isn't available on test runs. It rebuilds production tables.",
                       type = "warning")
    }
  }, ignoreInit = TRUE)

  # Test run clears the fact table update and switches the folder paths to test defaults
  observeEvent(input$test_run, {
    if (input$test_run) {
      updateCheckboxInput(session, "fact_table_update", value = FALSE)
      updateTextInput(session, "sharepoint_folder_path", value = test_sharepoint_folder_path)
      # ... return and report folder paths switch the same way ...
    } else {
      updateTextInput(session, "sharepoint_folder_path", value = default_sharepoint_folder_path)
      # ... return and report folder paths switch back ...
    }
  }, ignoreInit = TRUE)

  # ... summary box shows every setting, with a TEST RUN banner when ticked ...

  # Backstop: check every rule again on Confirm & Run, including ones the tick boxes
  # don't enforce on screen (e.g. Update CPRG Fact Table without Final upload)
  observeEvent(input$confirm, {
    if (input$final_upload && !input$azure_upload) {
      showNotification("Final Upload requires Azure Upload to be ticked.", type = "error")
      return()
    }
    if (input$fact_table_update && !input$final_upload) {
      showNotification("Update CPRG Fact Table requires Final Upload to be ticked.", type = "error")
      return()
    }
    if (input$fact_table_update && input$test_run) {
      showNotification("Update CPRG Fact Table can't run on a test run. It rebuilds production tables.",
                       type = "error")
      return()
    }
    # ... user ID and quarter checks; settings returned to the orchestrator ...
  })
}
```

*Abridged from the Shiny control panel. The UI layout and styling are removed.*

## Why it matters

**Technical.** Each option depends on the one before it: the fact table update needs a final upload, which needs an upload. The panel keeps that chain consistent as the user clicks, instead of only rejecting a bad combination at the end. The links are deliberately one-way. Ticking the fact table update never ticks Final upload for the user, because a final upload uploads every retailer, including unresolved fails, and that must always be a deliberate choice. `ignoreInit = TRUE` stops the rules firing when the panel first loads. The Confirm & Run checks repeat every rule, because the automatic ticks happen on screen and can still be changed before the user confirms.

**Business impact.** Analysts choose run options from plain-language tick boxes, not by editing code. A test or training run can't rebuild the production reporting tables by mistake, and the TEST RUN banner makes it obvious which kind of run is about to start. That's what makes it safe to hand the pipeline to people other than its developer.

[← Back to README](../README.md)
