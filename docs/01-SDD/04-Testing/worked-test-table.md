# Worked test table

!!! info "What You Need to Know"
    - **Expected result** means what you think should happen before you run the test.
    - **Actual result** means what you see when you run it.
    - A test passes when the actual result matches the expected result.

## 1. Test the file checker on its own

The file checker is the part of the program that decides whether a file is allowed. Give it a file directly and read its answer. You do this without opening the homework website.

| What you are checking | What to try | Expected result | Actual result | Pass or fail |
| --- | --- | --- | --- | --- |
| Allowed file type | Give the checker a 2 MB PDF. | It accepts the PDF. | It accepted the PDF. | Pass |
| Disallowed file type | Give the checker a 2 MB PNG. | It refuses the file and says only PDFs are allowed. | It refused the file and gave the PDF-only reason. | Pass |
| File exactly at the limit | Give the checker a PDF that is exactly 10 MB. | It accepts the PDF. | It accepted the PDF. | Pass |
| File just over the limit | Give the checker a PDF one byte over the limit. | It refuses the file and says it is too big. | It refused the file and gave the size reason. | Pass |

The exact-limit and just-over-limit checks are **boundary tests**. They check the two sides of the point where the answer changes. A byte is a small unit used to measure file size.

## 2. Test the parts working together

This time, choose a file on the upload page and click **Submit**. Follow it from the page to the checker. Then look in the test store, where the website keeps files and the entries that say who handed them in.

| What you are checking | What to try | Expected result | Actual result | Pass or fail |
| --- | --- | --- | --- | --- |
| An allowed file is saved. | Submit a 2 MB PDF. Check the checker’s decision and look in the test store. | The checker accepts it. The store gains one file and one matching entry. | The checker accepted it. Both the file and its entry appeared. | Pass |
| A refused file stays out of the store. | Note what is in the test store. Submit a 2 MB PNG, then check the store again. | The checker refuses it. The store stays the same. | The checker refused it. No file or entry was added or changed. | Pass |

If the checker refused the PNG but the website still saved it, the **PNG upload test would fail**. You would have caught a problem in how the parts work together.

## 3. Test what the finished website must do

A **functional requirement** says what the finished website must do. Use it to decide what a pupil or teacher should see and what the website should save. If a requirement asks for several things, check each one.

| Functional requirement | What to try | Expected result | Actual result | Pass or fail |
| --- | --- | --- | --- | --- |
| Pupils can hand in a valid file and get confirmation. | As a pupil, submit the PDF for fractions homework. Check the screen, inbox and test store. | A message appears on screen and an email arrives. The file is saved under the correct pupil and assignment. | The message and email both arrived. The correct file was saved under the correct pupil and assignment. | Pass |
| The website refuses invalid files, explains why and saves nothing. | As a pupil, submit the PNG. Check the screen and test store. | The screen says only PDFs are allowed. The store stays the same. | The PDF-only message appeared. The store stayed the same. | Pass |
| A class teacher can open a pupil's homework. | As the teacher, open the fractions submission saved in the valid upload test. | The correct PDF opens and matches the sample. | The correct PDF opened and matched the sample. | Pass |

**If something goes wrong**, write down exactly what happened. For example, if the screen said the homework was submitted but the email never arrived, write both facts and mark the **valid upload test as failed**. After fixing it, run the test again and record the new result separately.

For examples of what to record when watching people use the website, see [prototype usability testing](prototype-usability-testing.md) and [end-user testing](end-user-testing.md).
