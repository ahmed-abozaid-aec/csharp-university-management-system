# University Management System

![C#](https://img.shields.io/badge/C%23-239120?style=flat-square)
![.NET 8](https://img.shields.io/badge/.NET-8-512BD4?style=flat-square)
![Console app](https://img.shields.io/badge/app-console-4D4D4D?style=flat-square)
![System.Text.Json](https://img.shields.io/badge/storage-JSON-F5A623?style=flat-square)

A .NET 8 console app that manages a university (colleges, departments, students and subjects), records grades, evaluates students against a 50 % pass mark and ranks the colleges from A to E, with input checks, guarded deletes and a local JSON file.

*Individual project. KAITECH BIM Application Development, assignment A07.*

![The university report at 70 % (class C), the college ranking A to E, then a student with no grades is assigned and the report drops to 68.63 % (class D)](evidence/screenshots/university-management-system-demo.gif)

*The same demo as a [28-second video](evidence/demo/university-management-system-demo.mp4). Case study: [portfolio page](https://ahmed-abozaid-aec.github.io/university-management-system/).*

**[▶ Watch the 3-minute walkthrough on YouTube](https://youtu.be/pfasdVWcBSA)** (2:56, 4K, silent, with on-screen notes): menus, input checks, reports and ranking, mark scaling and a safe delete.

## The problem

The assignment: model a university as real objects, a university with colleges, departments, students and subjects, and let a user build and change that structure, record grades and get evaluation reports. Items can also exist on their own before they are placed (a new college not yet part of the university, a student not yet in a department), and the reports must stay correct when things move.

## What it does

- **Manages the hierarchy.** Create, list, view, update and delete colleges, departments, students and subjects; view and update the university itself.
- **Keeps unassigned items.** A college, department, student or subject can live outside the hierarchy and be assigned or unassigned later (8 relationship actions).
- **Records grades.** One mark per student per subject, checked against the subject's maximum. Changing a subject updates its name, code and maximum in every linked grade.
- **Evaluates.** Student average, pass or fail, and the success percentage and class of the university and of each college, with a ranking table.
- **Checks input.** Required fields, number ranges and duplicate codes are refused with a clear message, and the prompt asks again.
- **Guards deletes.** Deleting a college with departments, a department with students or subjects, or a subject with grades needs an explicit Yes.
- **Saves to JSON.** After every change, on Save and on Exit; Load reloads the file, and Seed Demo Data builds a full sample university.

The main menu has 11 options and Exit; eight of them open a sub-menu, 37 actions in all.

![Colleges and departments, with the unassigned ones listed as such](evidence/screenshots/university-management-system-hierarchy.png)

## The rules

| What | Rule |
|---|---|
| Grade percentage | Mark ÷ subject maximum × 100, kept between 0 and 100 |
| Student average | Plain average of the student's grade percentages |
| Pass | Average of **50 % or more**. A student with no grades counts as failed |
| Success percentage | Passed students ÷ all students × 100 |
| University scope | Students of the colleges assigned to the university |
| Class | **A** 90 % or more · **B** 80 % · **C** 70 % · **D** 60 % · **E** below 60 % |
| College ranking | All colleges, highest success percentage first, then by name |

## Worked example: the demo university

Seed Demo Data builds "KAITECH University" (an invented sample): five colleges with two departments each, two subjects and five students per department, 50 students and 100 grades in all, plus one unassigned college, department, student and subject. The marks are set so that each class appears once.

| College | Students | Passed | Success | Class |
|---|---|---|---|---|
| Engineering | 10 | 10 | 100 % | A |
| Medicine | 10 | 8 | 80 % | B |
| Business | 10 | 7 | 70 % | C |
| Arts | 10 | 6 | 60 % | D |
| Science | 10 | 4 | 40 % | E |
| Law (unassigned) | 0 | 0 | 0 % | E |
| **University** | **50** | **35** | **70 %** | **C** |

![University Details with its report, and the college ranking](evidence/screenshots/university-management-system-reports.png)

Assign the unassigned demo student, who has no grades, to Engineering Department 1: the university now has 51 students, still 35 passed, and drops to **68.63 %, class D**. Engineering goes to 10 of 11, 90.91 %, still A.

![A student in detail: two grades, average 85 %, Passed](evidence/screenshots/university-management-system-student.png)

## Input checks and guards

| Case | What the user sees |
|---|---|
| Menu choice or number out of range | `Enter a number between 0 and 11.` and the prompt again |
| Required text left empty | `Name is required.` and the prompt again |
| Duplicate code (any case, assigned or not) | `Error: A college with this code already exists.` (same for department, student, subject) |
| Student age outside 1–120 | `Enter a number between 1 and 120.` |
| Mark above the subject maximum | `Enter a number between 0 and 100.` |
| Subject pass degree above its maximum | `Pass degree must be between zero and the max degree.` |
| Delete a college with departments, answer No | `Error: College has departments. Confirm cascade delete to remove it.` |
| Delete a department with students or subjects, answer No | `Error: Department has students or subjects. Confirm cascade delete to remove it.` |
| Delete a subject that has grades, answer No | `Error: Subject has student grades. Confirm grade removal to delete it.` |
| Assign an item that is already placed | `Only unassigned colleges can be assigned to the university.` (and the same for the others) |

When editing, Enter keeps the current value, shown in brackets.

![Validation: an empty name, a duplicate code, age 0 and a mark of 150](evidence/screenshots/university-management-system-validation.png)

![A guarded delete refused, and the report after assigning a student with no grades](evidence/screenshots/university-management-system-guard-and-assign.png)

## How it is built

![Architecture: ConsoleMenu, the services, DataStorageService and ums-data.json, with the data hierarchy and the pass and class rules](evidence/screenshots/university-management-system-diagram.png)

```mermaid
flowchart LR
    P["Program.cs"] --> M["ConsoleMenu<br/>menus, prompts, reports"]
    M --> S["UniversityManagementService<br/>validation, CRUD, assign,<br/>grades, save after each change"]
    S --> E["EvaluationService and<br/>ClassificationService<br/>pass, success %, A to E"]
    S --> D["DataStorageService<br/>load, repair, save"]
    D --> F[("Data/ums-data.json")]
```

- **Models.** `University`, `College`, `Department`, `Student`, `Subject` and `StudentGrade`, each with a GUID, plus `UniversitySystemData`, which holds the university and the four unassigned lists.
- **Service layer.** `UniversityManagementService` does every change and returns an `OperationResult` (success and message); the menu only prints it as `Success:` or `Error:`.
- **Evaluation.** `EvaluationService` builds the university and college results; `ClassificationService` holds the 50 % pass mark and the A–E bands.
- **Storage.** `DataStorageService` uses `System.Text.Json` with indented output. On load it repairs what is missing (lists, IDs, empty names and codes, marks out of range) and starts with a default university if the file is missing or cannot be read.
- **Console.** Every screen starts with the same header; lists are numbered with `0. Cancel`; Yes/No questions show their default.
- .NET 8, nullable reference types on, no NuGet packages. About 2,600 lines of C# in 17 files.

## How it is checked

- Builds with 0 warnings and 0 errors (.NET 8, Debug).
- Nine scripted runs of the real program, with the input piped in, on a copy of the data: the reports, the lists, every input check, the delete guards, assign and unassign, a subject change, Seed and Load, and a start with no data file. All ended normally, and every number in this page comes from them.
- Every image above was captured from the running program with the demo data.

## Limits

- Console only: one user, no login. The data is one JSON file, written again after every change and on Exit; an error while saving is not caught.
- Pass or fail uses the 50 % average only. A subject's own pass degree is stored and shown but not used.
- Email is free text, with no format check.
- The data file is found three folders above the program (the build layout); the real path is printed at start.
- No automated test project.

---

[Ahmed Abozaid](https://github.com/ahmed-abozaid-aec) · BIM Developer · [Portfolio](https://ahmed-abozaid-aec.github.io/) · Project documentation only. Source code is not included.
