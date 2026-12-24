# AI Coding – Bug Found and Fixed

## Project: AI Invoice Extractor

### Bug Title
Previous invoice details remain visible after changing the email input.

### Problem
After extracting invoice information from one email, selecting another email did not clear the previous extracted information.

### Root Cause
The application stored extracted information in Streamlit session state without tracking which email produced the information.

### Solution
Added an `invoice_source` variable to track the email associated with the extracted information.

When the email changes, the previous extracted data and saved status are cleared.

### Testing Results

| Test | Result |
|---|---|
| Extract Invoice 1 | Passed |
| Change to Invoice 2 | Passed |
| Old details disappear | Passed |
| Extract Invoice 2 | Passed |
| Save Invoice 2 | Passed |

### Conclusion
The bug was fixed using Streamlit session state. The application now clears outdated invoice information when the input email changes.