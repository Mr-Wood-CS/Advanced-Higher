# Final testing

Test the completed system against [functional requirements](testing.md#the-homework-submission-system). Use a pupil account to submit a valid file and check the confirmation on screen, the test inbox and the stored file and record. Submit an invalid file in a separate run and check the error message and that storage is unchanged. Use a teacher account to open the valid submission and verify its contents. Record expected results before running the tests, then record what actually happened and compare the two. See [worked final tests](worked-test-table.md).

## Turn the requirements into checks

Final testing is carried out on a completed build using the normal user interface and the accounts and services it relies on. Read each functional requirement and turn every behaviour it specifies into an observable check. For example, the requirement for a successful upload includes storing the file against the correct pupil and assignment, showing a confirmation and sending an email. If any of those checks fails, the test for that requirement fails even if the file was uploaded. In this case, the evidence comes from the pupil's screen, a test inbox, the submission store, and the teacher's view.

| Requirement | What to verify | What would count as a failure |
| --- | --- | --- |
| Upload valid homework | The pupil sees confirmation, receives the email, and the stored file and record match the pupil and assignment. | The screen says the upload succeeded, but the email never arrives or the file is linked to the wrong assignment. |
| Reject invalid homework | The pupil sees the reason, and the files and records remain unchanged. | An error appears, but a file or record is written. |
| Open a submission | The class teacher can find and open the pupil's actual file. | A submission appears in the list, but opening it fails or gives the wrong file. |

## Run and record the tests

1. Record the build being tested and prepare a pupil account, a class teacher account, a test inbox and an assignment with a known starting state.
2. Submit a valid PDF through the pupil interface. Compare the stored PDF with the supplied sample and check the pupil and assignment identifiers. Match the confirmation email to that same submission.
3. Submit the PNG after noting which files and entries are already saved. Record the error text and compare the file and record identifiers before and after.
4. Sign in as the teacher. Open the PDF saved during the valid upload test and check its contents.
5. Mark each case against all of its expected checks. If the email is missing after submitting the valid PDF, record the checks that did pass and mark the overall case as failed. After a fix, repeat the failed test and any related checks.

Integrative testing follows data through specific connections while those parts are being brought together. Final testing uses the complete build to check whether the requirements are met. The same sample PDF can be used in both, but the evidence collected and the purpose of the test differ.
