William Thomas --- Senior Design Design Notebook

Primary Responsibilities: Orange Pi / Central Processing
SDK, Quality Assurance, and Documentation: Shared by the team

Project Period (Fall Semester): August 31 -- December 13, 2026

Recordkeeping note:
- Reconstructed entries from project discussions, planning documents,
  and design work; weekly logs were not kept regularly.
- Entries are labeled as reconstructed; all weekly hours below are
  estimates.

Weekly Breakdown

Week 1: August 31 -- September 6 (Reconstructed)

**Work completed:**
- Brainstormed senior design project ideas with the team.

**Decisions made:**
- Formed the team.
- Return to the next meeting with at least five high-level project
  ideas.

Hours worked: 2 

**Blockers:**

- Waiting to hear back from professors about advising.

Week 2: September 7 -- September 13 (Reconstructed)

**Work completed:**
- Continued brainstorming with the team.
- Developed five more ideas, including possibly joining one of
  Professor Aurisano's research projects.

**Decisions made:**
- Professor Jillian Aurisano would be the project advisor.

Hours worked: 2 

**Blockers:**

N/A

Week 3: September 14 -- September 20 (Reconstructed)

**Work completed:**
- Finished brainstorming.
- Created mockups for open-source display ideas.

**Decisions made:**
- Move forward with the open-source LED application platform.

Hours worked: 3 

**Blockers:**
- Display and hardware selection remained unresolved.

Week 4: September 21 -- September 27 (Reconstructed)

**Work completed:**
- Refined the idea around an Orange Pi Zero 3 and a 32x64 LED matrix.
- Considered how the device could run and manage multiple applications.

**Decisions made:**
- Use an Orange Pi Zero 3 as the main computing device.
- Use a 32x64 HUB75 LED matrix as the display.

Hours worked: 3 

**Blockers:**

- The team had not settled how the physical components would work
  together or whether more components were needed.

Week 5: September 28 -- October 4 (Reconstructed)

**Work completed:**
- Continued developing the open-source application platform idea.
- Discussed creating an SDK for people building applications for the
  product.

**Decisions made:**
- Run applications locally on the Orange Pi.
- Have the SDK provide common display operations so developers can
  focus on their applications.
- Treat the display as a separate component with its own interface.
- Use dials as the main input for rotation and button presses.

Hours worked: 5 

**Blockers:**

- The exact LED matrix model, driver, and communication interface were
  still undecided.
- The SDK API and application structure were not finalized.

Week 6: October 5 -- October 11 (Reconstructed)

**Work completed:**
- Worked with the team on the D1 detailed design.
- Focused on the Device Application's Orange Pi responsibilities:
  managing local programs and finding them by slot.
- Described the local program data and slot lookup.

**Decisions made:**
- Host the application runtime and store application files and metadata
  locally on the Orange Pi.
- Use program IDs and slot numbers to find installed applications and
  show them in the selection view.
- Use a framebuffer for the shared SDK and separate drawing operations
  from display refresh.

Hours worked: 4 

**Blockers:**

- The application package format and SDK interface were still being
  defined.
- The scanner rules were not finalized.

Week 7: October 12 -- October 18 (Reconstructed)

**Work completed:**
- Worked on the D2 detailed design, focusing on the Orange Pi
  controller flow and application management.
- Reviewed feedback about Orange Pi and SDK capabilities.

**Decisions made:**
- Use two dials: one for system navigation and one for application
  input.
- Use wrap-around navigation and debounce input to avoid duplicates.
- Keep the display behind a consistent interface and validate drawing
  commands.
- Test with a simulated display before relying on physical hardware.

Hours worked: 4.5 

**Blockers:**

- Physical dials were not available, so debounce timing could not be
  tuned.
- The display-driver and SDK interfaces still needed more detail.

Week 8: October 19 -- October 25 (Reconstructed)

**Work completed:**
- Worked on the Orange Pi application lifecycle and state transitions.
- Considered what should happen when an active application stops or
  fails.
- Covered application management, invalid input, and external failures
  in the D2 design.
- Considered how the shared SDK could hide low-level hardware from
  application developers.

**Decisions made:**
- Define the application package format before building the device-side
  loader and upload flow.
- Reject files flagged by the scanner instead of changing their source
  code.
- Validate inputs, handle errors, and test normal and invalid
  operations in the shared SDK and QA work.

Hours worked: 3.5 

**Blockers:**

- The application package format depended on the SDK interface, which
  was not yet defined.

Week 9: October 26 -- November 1 (Reconstructed)

**Work completed:**
- Worked with the team on the task breakdown and milestone plan.
- Orange Pi tasks T6-T10 covered operating-system and service
  research, application lifecycle, runtime management, package
  validation, and local application management.
- Elliot was assigned the Server, separate from the Orange Pi runtime
  responsibilities.

**Decisions made:**
- Divide the work by module: Elliot takes the dial and server tasks,
  William takes Orange Pi tasks T6-T10, and Nate takes display and
  integration tasks.
- Keep the server separate from the Orange Pi application runtime.
- Include QA throughout development and connect requirements to test
  cases.

Hours worked: 3.5 

**Blockers:**
- Dial-dependent integration tests could not be scheduled until the
  physical dials were ordered.

Week 10: November 2 -- November 8 (Reconstructed)

**Work completed:**
- Worked with Elliot on the technical specification.
- Focused on the Orange Pi platform, the Device Application, and how
  it works with the rest of the system.
- Planned application-management tests for listing, removal, and
  recovery.

**Decisions made:**
- Set measurable goals: select and launch an app within 20 seconds and
  return to the selection view within 10 seconds after a crash.
- Run only one application at a time and stop it before launching
  another.
- Test SDK behavior, including boundary and invalid inputs, before full
  hardware integration.

Hours worked: 4 

**Blockers:**

- The SDK interface and application package rules still needed
  clarification.
- Requirement IDs, test IDs, and component names still needed to be
  aligned.

Week 11: November 9 -- November 15 (Reconstructed)

**Work completed:**
- Wrote unit-test cases for SDK pixel operations.
- Reviewed the tests line by line and ran them.
- Checked that the Orange Pi application-management design matched the
  requirements and test plan.

**Decisions made:**
- License the project under MIT and use only permissively licensed
  drivers, such as MIT, BSD, or Apache-2.0.
- Remove Supabase because the device works locally and does not need a
  cloud database.
- Compare SDK output with expected framebuffer contents and test
  performance and reliability.

Hours worked: 3.5 

**Blockers:**

- Automatic restart behavior after an application crash remained an
  open question.

Week 12: November 16 -- November 22 (Reconstructed)

**Work completed:**
- Attended the November 17 advisor review and rehearsal.
- Wrote up the advisor's feedback and recording plan the next day.
- Updated the end-of-term goals and timeline with the team.
- Scheduled to start T6 research into Orange Pi operating-system and
  service requirements on November 20.

**Decisions made:**
- Have the core Orange Pi framework and SDK working right after winter
  break, leaving spring for demo applications.
- Keep the dial diagram simple and explain the two dials verbally.
- Keep the SDK API separate from the display driver and test how
  applications use it to render output.

Hours worked: 3.5 

**Blockers:**

- The final server and device dependency lists were not ready, so the
  license audit remained open.

Week 13: November 23 -- November 29 (Reconstructed)

**Work completed:**
- Scheduled to research operating-system and service requirements for
  Orange Pi application management as part of T6.
- Continued planning for the shared SDK and documentation work.
- Assigned the backup presentation video, due November 24.
- Completion details still need confirmation.

**Decisions made:**
- Finish the dependency license review after the server and device
  dependency lists are settled.
- Allow extra time for unexpected hardware and integration problems.
- Use unit and integration tests and check that applications can use
  the SDK without hardware-specific details.

Hours worked: 3 

**Blockers:**

- The server and device dependency lists were still unsettled, leaving
  the license audit incomplete.

Week 14: November 30 -- December 6 (Reconstructed)

**Work completed:**
- Prepared to move from Orange Pi research to T7, covering application
  lifecycle and state transitions, scheduled to start December 5.
- The SDK is shared work; the timeline schedules method definition for
  February 2, 2027, and completion for February 14.
- Coordination and T7 work for this week still need confirmation.

**Decisions made:**
- Use REQ-01 through REQ-08 and NFR-01 through NFR-04 as the shared
  requirement IDs for the report and test plan.
- Reject flagged or invalid application files with an explanation and
  leave them unchanged.
- Link install, listing, removal, and recovery behaviors to test cases.

Hours worked: 3.5 

**Blockers:**

N/A

Total Hours

Total hours worked across Weeks 1--14: 48 (estimate)

Summary

Most of my work focused on the Orange Pi application runtime, especially local application management, slot lookup, lifecycle behavior, package validation, and recovery. I also contributed to the shared SDK, QA, and documentation work, including the framebuffer approach, pixel-operation tests, and application-management test planning. We decided to run applications locally, reject invalid or flagged packages, and set measurable launch and recovery goals. We also aimed to have the core framework and SDK working right after winter break so spring could focus on demo applications. The main remaining uncertainties are the final package and SDK interfaces, whether apps should restart automatically after a crash, and completion of the license audit. I still need to confirm the details of T6/T7 and the backup presentation video.

AI Use

For the design notebook, I used AI to congregate and summarize the semester's division of work from a large pool of human-developed documents, meeting notes, assignments, and previous AI chat sessions from throughout the semester.
