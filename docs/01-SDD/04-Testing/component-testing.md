# Component testing during development

!!! info "What You Need to Know"
    - Define the inputs and outputs of a component before testing it.
    - Call the component directly and compare its result with the expected result.
    - Test both sides of an input rule, including the point where the decision changes.

## What is a component test?

A component is a distinct part of the program, such as a routine that makes a validation decision. During development, you can test that routine as soon as it is ready. A test harness is a small piece of code that supplies known inputs, calls the routine, and records or checks what it returns. Here it exercises the same validation routine the upload handler will use later.

The routine receives the details it needs to identify the file type and size. It returns an accept or reject decision and, for a rejection, a reason. The upload form, accounts, email and submission store are all outside the scope of this test. If the returned decision is wrong, the developer can investigate the validation logic directly.

## Carry out the test

1. State the rule before choosing inputs. PDFs are accepted up to and including 10 MB. Other file types are rejected.
2. Prepare a genuine 2 MB PDF and a genuine 2 MB PNG. Keeping both files the same size makes file type the factor that changes between these two tests.
3. Call the routine directly with each fixture from the test harness. Record its status and reason, even if they differ from the expected values.
4. Compare the returned values with the predictions. If a test fails, keep the input, correct the routine and rerun both cases.

| Case | Expected decision | Illustrative actual result |
| --- | --- | --- |
| 2 MB PDF | Accept | Accepted |
| 2 MB PNG | Reject with a PDF-only reason | Rejected with the PDF-only reason |
| PDF exactly at the limit | Accept | Accepted |
| PDF one byte over the limit | Reject with a size-limit reason | Rejected with the size-limit reason |

The last two inputs test the boundary. Use the system's configured byte limit to create them. If the exact-limit PDF is rejected but smaller PDFs pass, inspect the size comparison. A condition that rejects files at or above the limit would produce that pattern.

See [worked file checker tests](worked-test-table.md) for the worked evidence.
