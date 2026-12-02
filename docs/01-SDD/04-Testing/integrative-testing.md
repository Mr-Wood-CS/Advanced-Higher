# Integrative testing

Connect the upload form, file validation and storage. Submit the same files through the connected form. Use a clean test assignment for each run and inspect the submission records and stored files before and after. Follow a valid upload through all three parts. For a rejected upload, check the validation result and confirm that storage stays unchanged. See [worked tests for the connected upload](worked-test-table.md).

!!! example "A fault only visible when the parts connect"
    The validator can correctly return a rejection and the storage routine can correctly save any file it receives. If the upload handler calls storage before checking the validation result, the pupil sees an error but the rejected file is saved. The storage check after the PNG upload would catch this.

## What each connection must do

The form sends the selected file and the assignment identifier to the upload handler. The handler passes the file to validation and reads the decision it gets back. On acceptance, it passes the file and submission details to storage. On rejection, it returns an error to the form before attempting to store anything.

| Outcome | Route through the connected components | Evidence to inspect |
| --- | --- | --- |
| Accepted | Upload form → validation accepts → storage saves the submission | The form sent the intended file. Validation accepted that file. The stored file and record match the pupil and assignment. |
| Rejected | Upload form → validation rejects → error returned to the form | Validation rejected the file. The file store and submission records did not change. |

## Trace a rejected upload

1. Record the starting state of the submission store. Capture existing file and record identifiers so a replacement would be visible even if the totals stayed the same.
2. Select the PNG in the connected upload form and submit it. Follow the request in the development log or debugger to confirm which file reached validation.
3. Record the rejection reason and check whether the handler attempted a save.
4. Compare the files and records with the starting state. A visible rejection message alone cannot establish that storage was left unchanged.

### Interpret a failed result

Suppose validation returns a PDF-only error, the form shows the correct message, and the file store gains an orphaned PNG. This is a failed integration test even if there is no submission row for the file. Check where the handler calls storage relative to where it checks the validation decision. After correcting that order, rerun the rejected case and the valid case to confirm that rejection prevents writes and acceptance still saves the submission.
