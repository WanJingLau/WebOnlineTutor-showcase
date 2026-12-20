# OnlineTutor (E-Tutor)

A Django and MySQL tutoring portal where students study Computer Architecture and Network, ask lecturers and classmates questions, and practise with short quizzes.

## A study session

A student revising **Number Systems** can open the course list, choose a chapter, and view or download its notes. If a concept is unclear, they can search the discussion board for an earlier question or start a thread. They can then try a true-or-false question for immediate feedback and put unfinished revision on their personal to-do list. The home page reminds them about outstanding tasks.

## What each role sees

| Role | Actions available in the interface |
| --- | --- |
| Student | Browse chapter materials, search or contribute to discussions, answer quizzes, and manage personal tasks and due dates. |
| Lecturer | Participate as a learner, upload chapter materials, and write quiz questions with their answers. |
| Administrator | Manage course materials and quizzes, remove discussion questions or individual comments, and edit home page media links. |

Visitors can register with a CAPTCHA, sign in with their college ID, or contact the helpdesk. New registrations receive the student role.

## Screenshots

| Course materials | Lecturer upload form |
| --- | --- |
| ![Chapter resources with View and Download actions](assets/screenshots/course-materials.png) | ![Form for a chapter, title, description, and attached file](assets/screenshots/upload-material.png) |

| Discussion board | Personal to-do list |
| --- | --- |
| ![Question threads with search, posting, and moderation controls](assets/screenshots/discussion-board.png) | ![Revision tasks with due times, completion checkboxes, and delete buttons](assets/screenshots/study-tasks.png) |

| Student quiz list | Feedback after submitting an answer |
| --- | --- |
| ![Available quiz questions with an Answer button beside each one](assets/screenshots/quizzes.png) | ![A true-or-false question with the feedback message above the navigation](assets/screenshots/quiz-feedback.png) |

## How it works

Django renders HTML templates for each page. The views load records from MySQL and pass the reader's role to templates to select the controls shown. Course material records store the chapter, description, and file reference. Django's file storage handles the attachment so students can open it in the browser or download it.

### Frontend flow

```mermaid
flowchart TD
    visitor["Public home"] --> login["Sign in or register"]
    visitor --> help["Helpdesk"]
    login -->|Signed in| home["User home and task reminders"]
    home --> courses["Course list"]
    courses --> chapter["View or download chapter materials"]
    chapter -->|Lecturer or administrator| upload["Add material"]
    home --> board["Discussion board"]
    board --> thread["Search, ask a question, or reply"]
    home --> quizzes["Quizzes"]
    quizzes --> answer["Submit true or false and see feedback"]
    home --> tasks["Add, complete, or remove a task"]
```

### Backend flow

```mermaid
flowchart TD
    browser["Browser"] -->|Page request or form submission| router["Django URL routes"]
    router --> view["View function"]
    view -->|Query or update| db[("MySQL")]
    db -->|User role and learning records| view
    view -->|Course attachment upload| files["Course file storage"]
    view -->|Helpdesk notification| mail["Email service"]
    view -->|Page data and form feedback| template["Django template"]
    template -->|Rendered HTML| browser
    browser -->|View or download attachment| files
```

## Project and report

In **2022**, Lau Wan Jing developed OnlineTutor as a BSc (Hons) Computer Science project to give students a place to study together between classes. The report covers requirements, interface and database design, implementation, and functional testing. Its proposed enhancements include more courses, richer quiz formats, and file attachments in discussion threads.

Public report link: [Read the final report (PDF)](https://drive.google.com/file/d/1yYnITzUYNF61sHkst4pDgORpLRoML2dj/view?usp=sharing)

---

Showcase text and flowcharts © 2026 Lau Wan Jing. All rights reserved.
