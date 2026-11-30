# Fall 2026 Plan

What the assistant team is expected to produce this term, and what state each assignment is in today. Open a pull request against the issue that tracks the assignment you are working on; see [CONTRIBUTING.md](CONTRIBUTING.md) for how to write one.

## Team

| Assistant | GitHub | Role | Joined |
| --- | --- | --- | --- |
| Amirhossein Motaghian | [@amirhossein2831](https://github.com/amirhossein2831) | Coordinator | Fall 2026 |
| Mohammad Hossein Shahbazi | [@mohammad8186](https://github.com/mohammad8186) | Assistant | Fall 2026 |
| Sina Karimi | [@lazyboy81](https://github.com/lazyboy81) | Assistant | Fall 2026 |

Amirhossein also assists on [is-assignment](https://github.com/1995parham-teaching/is-assignment), which makes him the link between the two courses.

**The coordinator is the team's point of contact**, not a second instructor. They watch the open issues, chase an assignment that has been sitting, and bring a decision to the instructor rather than waiting for it to be noticed. Review and merge stay with the instructor, and so does anything that changes what a student is asked to do. Roza Ganjipour holds the same role on [is-assignment](https://github.com/1995parham-teaching/is-assignment).

## What is in the repository

Homework is 30% of the course mark and the deadlines are not extended, so an assignment has to be finished and reviewed before the lecture it follows is taught.

| Assignment | Follows lecture | State | Proposed owner |
| --- | --- | --- | --- |
| [`git`](src/git) | Git fundamentals | Handed out 11 Oct 2026; deadline ۲۶ مهر ۱۴۰۵ | All teaching assistants |
| [`http`](src/http) | 2 — HTTP | Opens 19 Oct 2026; deadline ۴ آبان ۱۴۰۵; 20 marks; needs the fixes on #7 | Sina Karimi |
| [`http-hands-on`](src/http-hands-on) | 2 — HTTP | Opens 19 Oct 2026; deadline ۱۱ آبان ۱۴۰۵; 20 marks; needs the fixes on #8 | Sina Karimi |
| `frontend-http-monitor` (to write) | 3, 4, 5, 6 — HTML, CSS, JavaScript, JSON | Opens ۱۵ آذر ۱۴۰۵ (6 Dec 2026); deadline ۲۹ آذر ۱۴۰۵; see below | Sina Karimi |
| [`backend-http-monitor`](src/backend-http-monitor) | 7, 9 — Go Programming, Architectures | Opens ۲۹ آذر ۱۴۰۵ (20 Dec 2026); deadline ۲۰ دی ۱۴۰۵; needs the changes on #10 | Mohammad Hossein Shahbazi |
| [`backend-morpheus`](src/backend-morpheus) | 7 — Go Programming | Not used this term; kept for a later one | — |

Owners are a proposal from the instructor, not an assignment of blame — swap them between yourselves if the split suits you better, and say so on the issue.

## Homework 3 and 4: one project, frontend first

The last two homeworks build one application, the HTTP monitor that [`backend-http-monitor`](src/backend-http-monitor) already describes: users sign up and log in with a JWT, add URLs with an error threshold, and see each URL's daily statistics and its alerts. Homework 3 is its frontend and homework 4 its backend, so by the end every student runs their own dashboard on their own server.

- **The API contract comes first.** Before homework 3 opens, the assistants write one OpenAPI file from the endpoints of `backend-http-monitor` and put it in the repository. Both sheets point to it; it is the only definition of the API.
- **Homework 3, `frontend-http-monitor`.** A dashboard in plain HTML, CSS and JavaScript, with no libraries or frameworks, as in the midterm: sign-up and login, the list of the user's URLs, a form to add one with its threshold, its daily statistics and its alerts. Students run it against a mock server generated from the OpenAPI file, because the backend does not exist yet.
- **Homework 4, `backend-http-monitor`.** The existing assignment, changed so that its API matches the OpenAPI file and the student's homework 3 dashboard works against the student's own server, which needs CORS. Docker stays a bonus.

Both sheets must be ready, reviewed and merged by **Sat 13 Dec 2026**: the instructor is away from that day and cannot review later. Each deadline is 23:55 Tehran time, as on Moodle.

## Before anything is handed out

The four assignments inherited from earlier runs of the course still carry old terms on their cover pages. The new [`git`](src/git) assignment sets `پاییز ۱۴۰۵` and a deadline of `۲۶ مهر ۱۴۰۵`; all teaching assistants share ownership. It contains six written questions worth 20 points, covering Git concepts and scenarios, and sets `\نوشتاری` so its policies speak of answers rather than code.

- **All four carry a stale `\ترم`** — `پاییز ۱۴۰۱` or `بهار ۱۴۰۱`, which is Fall 2022 and Spring 2022. They must all read `پاییز ۱۴۰۵` before a student sees them.
- **None of them sets `\مهلت`**, so no cover page states a deadline. The instructor sets the dates; the owner puts them in the source.

Both are one-line changes in `src/<name>/main.tex`, and both belong in the same pull request as any other revision the assignment needs.

## Gaps

The course runs 3 or 4 projects, and the repository covers Git fundamentals, HTTP, and the HTTP monitor's frontend and Go backend. Nothing here follows these lectures:

| Lecture | Note |
| --- | --- |
| 10 — Virtualization | No assignment. Docker is covered in a TA session. |
| 11 — Web Security | No assignment. The topic overlaps [`web-hardening`](https://github.com/1995parham-teaching/is-assignment/tree/main/src/web-hardening) in the security course. |

Filling a gap is worth more than polishing what is already written, but confirm the scope with the instructor on an issue first — four projects is the ceiling, not a target.

## Related

- [ie-lecture](https://github.com/1995parham-teaching/ie-lecture) — the course itself, and the syllabus deck that fixes the grading and the policies
- [ie-exam](https://github.com/1995parham-teaching/ie-exam) — midterm and final
- [students-fall-2023](https://github.com/1995parham-teaching/students-fall-2023) — the example Go ReST server handed to students
