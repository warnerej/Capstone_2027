# Design Notebook: Elliot Warner

**Project:** Data-Day (CS 5001) | **Team:** Nate Heath, Elliot Warner, William Thomas | **Advisor:** Prof. Jillian Aurisano
**Primary Responsibilities:** Owner of the Dial Button module (T1–T5) and its connection to the Upload Server; SDK app pipeline (how dial input reaches apps, how apps are packaged, stored, and deployed to the device, and the hosting behind it); Documentation Owner
**Project Period (Fall Semester):** August 31 – December 13, 2026

> **Recordkeeping note:** The entries below are reconstructed from project discussions, planning documents, the git history, and design work. They were not regularly maintained as weekly logs. Each entry is labeled accordingly. Weeks 1–4 cover early project work done jointly by the team.

---

## Week 1: August 31 – September 6 (Reconstructed)

**Work completed:**
- Began exploring potential senior design project ideas.
- Reached out to multiple professors for project advisors.

**Decisions made:**
- Formed the team (Nate Heath, William Thomas, and myself).
- Come back in a week with at least 5 high-level project ideas to discuss next meeting.

**Hours worked:** 3

**Blockers:**
- Waited to hear back from professors via email.

## Week 2: September 7 – September 13 (Reconstructed)

**Work completed:**
- Continued brainstorming project ideas, including discussions around the open-source application product we ended up moving forward with.
- Created the team repository and wrote my professional biography.

**Decisions made:**
- Prof. Jillian Aurisano would be our project advisor.

**Hours worked:** 2

**Blockers:** None

## Week 3: September 14 – September 20 (Reconstructed)

**Work completed:**
- Completed project brainstorming process.
- Researched feasibility of open-source LED application product as our project, as well as what resources would be necessary.
- Signed the team contract and took on the Documentation Owner role.

**Decisions made:**
- Move forward with open-source LED application product.

**Hours worked:** 3

**Blockers:**
- How the product would work and come together was still up in the air. More specifically, the team still needed to establish the specific hardware and software technologies.

## Week 4: September 21 – September 27 (Reconstructed)

**Work completed:**
- Helped refine the project concept around an Orange Pi and a programmable LED matrix.
- Researched the core hardware and pushed for the computing device and display the team adopted.
- Considered an application platform that would allow multiple applications to run on the same device.
- Worked on the stakeholder map and user stories.

**Decisions made:**
- Use an Orange Pi Zero 3 as the primary computing device.
- Use a 32×64 HUB75 LED matrix as the display.

**Hours worked:** 3

**Blockers:**
- How the physical components would work together, as well as what other components were needed, was still undetermined.

## Week 5: September 28 – October 4 (Reconstructed)

**Work completed:**
- Committed the D0 high-level design and the Assignment 5 submission.
- Defined much of the overall system structure and data flow: the component split (Dial Button, Orange Pi, Device Application, Upload Server, Display) and the interfaces I1–I6 between them.
- Wrote the D0 interface specification table and the example payload.
- Compared input options for navigating apps: d-pads, scroll wheels, and regular buttons.

**Decisions made:**
- Use dials as the primary input. A dial combines a button press with scroll-wheel rotation, looks good on the device, and is cost-effective for the functionality it provides.
- Treat the Dial Button as its own component with a defined interface to the Orange Pi.
- Treat the Upload Server as a separate component from the device.

**Hours worked:** 4 (estimate)

**Blockers:**
- The specific dial hardware and how it would wire to the Orange Pi were not yet chosen.
- The format of dial input events sent to apps was not yet defined.

## Week 6: October 5 – October 11 (Reconstructed)

**Work completed:**
- Uploaded the D1 detailed design for the Device Application and Upload Server.
- Wrote the Technology Choices section of D1.

**Decisions made:**
- Build the Upload Server on FastAPI with a React front end. I pushed for these because they are free, easy to work with, and the whole team already has experience with them.
- Write our own code scanner to check uploaded apps before they reach the device.
- Use a simpler local store instead of a full database.

**Hours worked:** 4 (estimate)

**Blockers:**
- The rules the code scanner should enforce were not yet defined.
- The app package format depended on the SDK interface, which was still undefined.

## Week 7: October 12 – October 18 (Reconstructed)

**Work completed:**
- Wrote the Dial Button section of the D2 detailed design, including the `ApplicationSelectionController` pseudocode and edge cases EC01–EC04.

**Decisions made:**
- Use two dials: one for system navigation and one for apps.
- Wrap-around selection at the ends of the app list, because it is intuitive and matches a dial that turns in a circle.
- Debounce rapid dial input.

**Hours worked:** 5 (estimate)

**Blockers:**
- Debounce timing could not be tuned without physical dials.

## Week 8: October 19 – October 25 (Reconstructed)

**Work completed:**
- Continued technical design discussions with the team on display initialization, frame updates, and error handling.
- Began working out how apps should be stored and what file format they should use. These were early ideas; nothing was finalized.

**Decisions made:**
- Apps need a defined package format before the Upload Server and the device-side loader can be built.

**Hours worked:** 2 (estimate)

**Blockers:**
- The app format depended on the SDK interface, which was not yet defined.

## Week 9: October 26 – November 1 (Reconstructed)

**Work completed:**
- Wrote the task list for the three modules and committed the Assignment 8 plan (milestones, timeline, effort matrix, risk register).
- Broke the Dial Button module into tasks T1–T5.
- Wrote the risk register for the Assignment 8 plan.

**Decisions made:**
- Split 15 tasks by module: Dial Button (me, T1–T5), Orange Pi (William, T6–T10), Display and integration (Nate, T11–T15).
- I own risks R2 and R4 in the risk register.

**Hours worked:** 4 (estimate)

**Blockers:**
- Hardware-dependent tasks could not be scheduled precisely until the dials were ordered.

## Week 10: November 2 – November 8 (Reconstructed)

**Work completed:**
- Co-authored the Technical Specification with William; wrote the tech stack, constraints, and legal sections.
- Assigned owner of the test cases for REQ-02, REQ-03, and NFR-03 (TC-05 to TC-12, TC-37 to TC-39).

**Decisions made:**
- Dial timing targets: 0 duplicate selections and at most 2% missed inputs at 10 ticks per second.
- A first-time user should be able to select and launch an app within 20 seconds.

**Hours worked:** 4.5 (estimate)

**Blockers:**
- The timing targets could not be validated without the physical dials.
- Requirement IDs, test IDs, and component names were inconsistent across documents.

## Week 11: November 9 – November 15 (Reconstructed)

**Work completed:**
- Wrote the Ethics and Responsible-Use Statement and the third-party notices (`NOTICE.md`), and linked them from the README.
- Used Claude to look up default OS credentials and SPDX licenses, verified each claim against project documentation or license files, and disclosed this in the statement.

**Decisions made:**
- License Data-Day under MIT.
- Allow only MIT, BSD, or Apache-2.0 licensed drivers.
- Remove Supabase from the server design. I proposed this because it added too much overhead and was more than the project needed.

**Hours worked:** 4 (estimate)

**Blockers:**
- A full dependency license audit had not yet been done.

## Week 12: November 16 – November 22 (Reconstructed)

**Work completed:**
- Timekeeper for the presentation rehearsal; attended the advisor review on 11/17.
- Presented slides 3, 6, and 9 and expanded the speaker notes for slide 6 on the dial system.

**Decisions made:**
- Accepted the advisor's license-compliance feedback and took ownership of the dependency audit (due 11/25).
- Keep the slide 6 diagram clean and cover dial detail verbally.

**Hours worked:** 3.5 (estimate)

**Blockers:**
- The dependency audit needed the final list of server and device dependencies.

## Week 13: November 23 – November 29 (Reconstructed)

**Work completed:**
- Started the dependency license audit assigned at the advisor review. It was not completed by the 11/25 target and carried over.

**Decisions made:**
- Finish the audit once the final server and device dependency lists are settled, rather than auditing a list that is still changing.

**Hours worked:** 1 (estimate)

**Blockers:**
- The final list of server and device dependencies was not yet settled.
- Thanksgiving week limited available time.

## Week 14: November 30 – December 6 (Reconstructed)

**Work completed:**
- Assembled the final design report: reconciled requirement IDs, component names, and test IDs; rebuilt the traceability matrix.
- Wrote this design notebook.
- Started initial research on dial hardware for T1.

**Decisions made:**
- Use REQ-01 to REQ-08 and NFR-01 to NFR-04 from the Requirements Document as the single ID set.
- Reject, rather than modify, uploads that the code scanner flags.

**Hours worked:** 4.5 (estimate)

**Blockers:**
- Dial hardware must be selected and in hand before T2–T5 and the timing tests can proceed.

---

## Total Hours

Total hours worked across Weeks 1–14: **47** (Weeks 5–14 estimated)

## Summary

Early in the semester, I researched and pushed for the core hardware the team adopted, and I defined much of the overall system structure and data flow, the component split, the interfaces between components, and the interface specification. After that, my work split into two areas. The first was the Dial Button module and the Upload Server. I chose dials as the primary input, wrote the application-selection pseudocode with wrap-around navigation, set measurable timing targets for dial input, chose FastAPI and React for the server, and proposed removing Supabase to cut unnecessary overhead. The second was the SDK app pipeline and documentation. I began defining how dial input reaches apps and how apps are packaged, stored, and deployed to the device. As Documentation Owner, I wrote the ethics statement and third-party notices, set the project's licensing rules, and reconciled requirements and test IDs across the final report. The next major goals are to select and test the physical dials (T1–T5), verify the timing targets on hardware, finalize the app package format, and complete the carried-over dependency audit.

## AI Use

For the design notebook, I used AI to congregate and summarize the semester's division of work from a large pool of human-developed documents, meeting notes, assignments, and previous AI chat sessions from throughout the semester.
