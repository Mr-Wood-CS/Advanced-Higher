# Database Analysis

!!! info "What You Need to Know"
    - Identify the purpose of a proposed database solution and who will use it.
    - Describe what the solution must do in terms of inputs, processes and outputs.
    - Read a UML use case diagram to identify who uses each part of the system.
    - Identify the scope, boundaries and constraints that affect the solution.

Requirements specifications, feasibility studies, user surveys, project planning and UML use case diagrams are shared across the Advanced Higher course. Use the existing Analysis pages for [requirements specifications and methods for gathering requirements](../../01-SDD/01-Analysis/1.3-requirement-specifications.md), [feasibility studies](../../01-SDD/01-Analysis/1.1-feasability-studies.md), [project planning](../../01-SDD/01-Analysis/1.2-project-planning.md) and [UML use case diagrams](../../01-SDD/01-Analysis/1.4-uml.md). This page applies analysis to a database problem.

## Worked example: Homework submissions

A school wants teachers to see which pupils have submitted a particular assignment. Pupils need to upload their work and receive confirmation. Teachers need to view and filter submissions for assignments they teach.

The proposed system records which pupil submitted work for which assignment, when it was submitted and where the uploaded file is stored. The database needs to support the required reports as well as storing submissions.

### What each user needs

| User | What they need | Why |
| --- | --- | --- |
| Pupil | A way to hand in a file for the right assignment and see that it arrived. | They need to know whether there is anything left to do. |
| Teacher | A list for one assignment and a way to narrow it by date. | They need to find the work they are responsible for without searching through unrelated submissions. |

A short survey or interview could ask pupils what would reassure them that a file arrived, and ask teachers which details they need to see when reviewing submissions. Their answers help decide what should appear in the confirmation and the teacher's list.

## UML use case diagram

![The pupil submits homework. The teacher lists and filters submissions. Both roles sign in with help from the external school sign-in service.](homework-use-cases.svg)
{: style="text-align: center;" }

The rectangle is the boundary of the homework-submission system. Each oval names something the system does. The stick figures are **actors**, and a solid line shows which actor takes part in a use case. For example, follow the line from **Teacher** to **List and filter submissions for an assignment**. The school sign-in service sits outside the boundary because it provides the user's identity to the homework system.

The diagram shows who takes part in each task. The requirements below explain what the system does during the task, including what it displays when something goes wrong.

## Functional requirements

| Requirement | Inputs | Process | Outputs |
| --- | --- | --- | --- |
| Record a homework submission | Signed-in pupil, assignment and uploaded file | Check the assignment and file. If valid, save the file and record the submission time and file location. | Confirmation on success or an error message on rejection. |
| List submissions for an assignment | Signed-in teacher, selected assignment and optional date range | Check that the teacher can view the assignment. Retrieve matching submissions and sort the newest first. | Pupil name, submission time and a link to each file, or a message if there are no matches. |

A functional requirement should be specific enough to test. For example, the requirement to list submissions tells you what to expect when an assignment has no matching submissions.

### Follow a teacher's request

Suppose a teacher chooses **Fractions homework** and enters a date range of 2 to 8 November. The system checks that the teacher is allowed to view that assignment, then retrieves submissions for that assignment within the selected dates. If Amira submitted on 3 November and Lewis on 6 November, Lewis appears first. Each row shows the pupil's name, when they submitted and a link to the file.

| Situation | What the system should do |
| --- | --- |
| The teacher leaves the date fields blank. | Show all submissions for the selected assignment, newest first. |
| The teacher chooses a range with no submissions. | Show a message saying there are no submissions in that range. |
| The teacher requests an assignment they do not teach. | Refuse access and show no pupil details or file links. |

## Scope and constraints

| Consideration | How it applies to the example |
| --- | --- |
| Scope | The system covers uploading homework and viewing submissions. School-wide attendance and online marking are outside the scope of this example. |
| System boundary | The school sign-in service supplies the user's identity. The homework system uses that identity to control access to submissions. |
| Constraints | Only authorised teachers can view a class's submissions. Permitted file types and file size limits must be agreed with the school. |

## What this tells us about the database

Each submission needs to identify a pupil and an assignment and record a submission time and file location. The teacher's list also needs the pupil's name, the information that tells the system which teachers can view the assignment, and the date used to filter and sort the results. The uploaded file is saved separately in this example. The database keeps the location needed to retrieve it.

These are decisions about the information the system needs. In Database Design, you can use them to decide which tables to create and how to link them.
