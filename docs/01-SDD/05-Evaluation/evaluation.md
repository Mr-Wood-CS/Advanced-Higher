# Evaluation

!!! info "What You Need to Know"
    - Judge how well a solution meets its requirements using evidence from testing.
    - Explain how a design supports perfective, corrective and adaptive maintenance.
    - Use evidence to evaluate robustness, efficiency and usability.

An evaluation connects evidence to a judgement. State what happened, explain what it means for users or developers, and identify the limits of the evidence. This lesson continues the [homework-submission example](../04-Testing/testing.md). Its test results and observations are **illustrative**.

## Fitness for purpose

**Fitness for purpose** is how well the completed solution meets its functional requirements and supports the work it was built for. Evaluate the solution against each functional requirement in the specification. Start by stating what the system was required to do. Use the test results to judge whether it met the requirement fully, partly or was unable to meet it in the cases tested. Explain what any shortfall means for the user. For a requirement with several behaviours, account for each one in your judgement.

| Requirement | Test evidence | Evaluative judgement |
| --- | --- | --- |
| A pupil can upload a valid file, have it stored against the correct assignment, and receive on-screen and email confirmation. | [The valid upload test](../04-Testing/worked-test-table.md) stored the correct PDF and submission record and produced both confirmations. | The tested upload met the storage and confirmation parts of the requirement. The pupil had immediate confirmation and an email they could refer to later. |
| Reject invalid files with a reason and leave storage unchanged. | The invalid upload test displayed a PDF-only error for a PNG. The files and submission records were unchanged. | The system met the rejection requirement for the tested invalid file type. The pupil knew what to change and the teacher's submission list stayed accurate. |
| A class teacher can open a stored submission. | The teacher opened the pupil's PDF and checked its contents. | The teacher could retrieve the work for marking in the tested case. |

**Overall judgement.** The results support the core workflow for the cases tested. The pupil could submit work and the teacher could retrieve it. The invalid-file test shows that a rejected upload did not create a submission.

Suppose a different build saved the PDF and showed the on-screen confirmation but failed to send the email. That build would only partly meet the requirement to store and confirm a valid upload. Teachers could still retrieve the work, but pupils would lose the promised email record. The overall judgement would be that the core workflow works while the confirmation requirement remains incomplete. Retest the email path after correcting it.

## Maintainability

**Maintainability** is how easily developers can understand, correct and adapt a solution. In this design, the upload handler calls a single file-validation routine that returns an acceptance decision or a reason for rejection. A developer can change the PDF size rule in one place and rerun the [component and integration tests](../04-Testing/worked-test-table.md). Keeping storage and feedback delivery outside the validator also limits the code affected by other changes.

| Maintenance type | Worked change | Why the design helps |
| --- | --- | --- |
| **Perfective** improves an existing feature. | Make the upload confirmation clearer by showing the assignment and filename above the form. | The feedback view can change while the shared file rules and storage behaviour stay intact. Repeat the confirmation task with pupils to judge the improvement. |
| **Corrective** fixes a fault. | A valid PDF exactly at the limit is rejected because the validator rejects sizes greater than or equal to the limit. Change it to reject sizes greater than the limit. | The comparison lives in one routine. Repeat the tests at and just above the file size limit to check that the exact limit is accepted and one byte over is still rejected. |
| **Adaptive** responds to a change in the operating environment. | Replace local file storage with a new storage service. Update the upload code's storage adapter to use the replacement service. | A storage interface confines most of the replacement work to the adapter. The upload handler can keep calling the same save operation. Retest a successful upload and a storage failure. |

**Judgement.** The separated routines make the illustrated changes easier to localise and test. That benefit depends on the upload handler using the shared validator and storage interface consistently.

## Robustness

**Robustness** is how well a program handles invalid input and unexpected conditions while preserving a usable, consistent state. Check both the response shown to the user and what happens to stored data.

| Condition | Illustrative result | Evaluative judgement |
| --- | --- | --- |
| A pupil submits a 12 MB PDF against the 10 MB limit. | An additional end-to-end test shows “PDFs must be 10 MB or smaller.” The existing submission remains available and no new file or record is created. | The application handles the invalid input safely and tells the pupil how to correct it. The component test with a file one byte over the limit checks the validator's decision separately. |
| The storage service is unavailable before the save begins. | A simulated outage produces “Your file was not saved. Try again later.” The system sends no success email, creates no submission record and retains any previous submission. | The pupil gets an accurate outcome and existing work is protected. This test covers an unavailable service before the save. A separate test would be needed for an interruption partway through a write. |

## Efficiency

**Efficiency** is how much processing time, memory or other resources an operation uses to produce the required result. Choose a measure that can be compared fairly. Here, both searches use the same 120 submissions from four classes, with 30 submissions per class. The teacher wants all matching submissions for one assignment in class 2B.

| Search approach | Work on the same sample | Result |
| --- | --- | --- |
| Scan the full submission list. | Inspect 120 records and check their class and assignment. | Return all matches for the assignment in 2B. |
| Use an existing class index to select 2B first. | Look up the class group, then inspect the 30 records in it for the assignment. | Return the same matches. |

**Judgement.** The second approach inspects 90 fewer submission records, a 75% reduction for this sample, plus the work of looking up the class group. The index uses memory and must be kept up to date when submissions change. If the program had to scan all 120 records to build the group for every search, that initial scan would still count. The figures measure records inspected, so a claim about elapsed time would need timing evidence.

## Usability

**Usability** is how easily intended users can complete a task and understand what happened. In the [prototype session](../04-Testing/prototype-usability-testing.md), the pupil selected the supplied PDF and clicked **Submit** unaided. They then paused and returned their attention to the file chooser before spotting the small status message.

**Judgement.** The upload controls were easy for this pupil to use, but the confirmation was easy to miss. A prominent message above the form that names the assignment and file would make the outcome easier to recognise. Repeat the task with a revised prototype and record whether pupils find the confirmation unaided or try to submit again.

!!! info "Project evaluation"
    The October 2026 coursework assessment awards **5 marks** for evaluation.

    - **Fitness for purpose (2 marks).** Explain how your solution matches each of the **10 prescribed functional requirements**. Refer to specific behaviour and evidence, and explain the consequences of any shortfall.
    - **Future maintainability (2 marks).** Describe examples of perfective maintenance and explain how the organisation of your code supports future changes.
    - **Robustness (1 mark).** Describe how your solution handles unexpected conditions and what happens to the user's data.

    ==Efficiency and usability are also evaluation criteria in the broader SDD course specification==.