# Testing

!!! info "What You Need to Know"
    - Test an individual component during development, then test how it works with other components.
    - Observe a representative user completing a task with a prototype and use the evidence to improve the design.
    - Test the completed system against its functional requirements and gather feedback from its intended users.

!!! warning "One scenario throughout Testing"
    Every page in this section uses the same homework-submission system from Analysis. The testing approaches differ in what they check and what evidence they collect. Refer to the functional requirements below when working through the examples.

## The homework-submission system

In the [Analysis example](../01-Analysis/1.3-requirement-specifications.md), pupils upload homework, teachers access submissions, and the system emails pupils a confirmation. For this worked example, assume the school accepts PDF homework files up to 10 MB. Use test accounts, sample files and a test submission store so you can inspect the results safely.

A **functional requirement** states what the system must do. Use the full requirement to decide what to test and what result to expect. For example, checking that a PDF can be selected only covers the file chooser. The upload requirement also calls for correct storage and both forms of confirmation.

| Feature | Functional requirement used in this example |
| --- | --- |
| Upload valid homework | A pupil can upload a valid homework file. The system stores it against the correct pupil and assignment, displays a confirmation and sends a confirmation email. |
| Reject invalid homework | The system rejects files that break the upload rules, displays a reason and creates no stored file or submission record. |
| Open a stored submission | A teacher can open a stored submission for their class. |

## Decide what you are testing

The same upload task can serve different purposes. Start by deciding what you need to learn, then choose the test setup and evidence.

| Approach | What you work with | Question it answers |
| --- | --- | --- |
| Component testing | The file-validation routine called directly during development | Does this routine make the correct decision for known inputs? |
| Integrative testing | The connected upload form, validation and storage | Does data pass correctly between the parts on acceptance and rejection? |
| Usability testing based on a prototype | A mock-up operated by a representative pupil | Can the pupil complete the task and recognise confirmation? |
| Final testing | The completed system and the functional requirements | Does the finished build produce the required visible and stored results? |
| End-user testing | Intended pupils and teachers using the working system | Does it support the way they submit and retrieve homework in practice? |

Testing generates evidence about a specific build or prototype and a set of conditions. Keep a record of what you tested, what happened, and what to change. Repeat relevant tests after a change to check whether it solved the original problem and whether behaviour that previously worked still works.
