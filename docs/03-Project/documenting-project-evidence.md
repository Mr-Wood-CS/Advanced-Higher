# Documenting your project evidence

Use the current official Qualifications Scotland template for your chosen project type. Gather evidence as you work through the five assessed stages: **analysis, design, implementation, testing and evaluation**. Follow the template's instructions for what to include at each stage. Where it asks for code, include clear, relevant extracts from your implementation.

## Follow a requirement through the project

State the functional requirement from the project brief and show how each stage addresses the behaviour it specifies. This example follows the valid homework upload requirement from the site's [homework-submission scenario](../01-SDD/04-Testing/testing.md#the-homework-submission-system).

| Stage | Illustrative evidence for a valid homework upload |
| --- | --- |
| Analysis | Identify the required behaviour. A pupil can upload a valid file. The system stores it against the correct pupil and assignment, confirms it on screen and sends a confirmation email. |
| Design | Show the upload controls and confirmation in a wireframe. In the process design, show validation, saving the accepted file and record, and sending confirmation once saving succeeds. |
| Implementation | Where the template requests code, use the relevant upload-handler extract. Point out the call that validates the file, the save using the pupil and assignment identifiers, and the confirmation sent after success. |
| Testing | Record the input, expected outcome and actual result for [the valid upload test](../01-SDD/04-Testing/worked-test-table.md). Use the visible confirmation, test inbox and stored submission to check every part of the upload requirement. |
| Evaluation | Explain which parts of the upload requirement the results show were met. If the record is correct and both confirmations arrive, the tested upload meets the requirement. If email fails, explain the consequence for pupils and the resulting partial match. |

Use the [Evaluation lesson](../01-SDD/05-Evaluation/evaluation.md) for more examples of turning evidence into a judgement.