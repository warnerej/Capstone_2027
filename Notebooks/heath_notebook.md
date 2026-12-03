Nate Heath --- Senior Design Design Notebook

Primary Responsibilities: LED Display, Software Development Kit (SDK),
Quality Assurance, Documentation

Project Period (Fall Semester): August 31 -- December 13, 2026

Recordkeeping note: The entries below are reconstructed from project
discussions, planning documents, and design work. They were not
regularly maintained as weekly logs. Each entry is labeled accordingly.
Hours are intentionally left blank until actual time can be confirmed.

Weekly Breakdown

Week 1: August 31 -- September 6 (Reconstructed)

**Work completed:**

Began exploring potential senior design project ideas.

Reached out to multiple professors for project advisors.

**Decisions made:**

Come back in a week with at least 5 high-level project ideas to discuss
next meeting.

Hours worked: 3

**Blockers:**

Waited to hear back from professors via email.

Week 2: September 7 -- September 13 (Reconstructed)

**Work completed:**

Continued brainstorming project ideas, including discussions around the
open-source application product we ended up moving forward with.

**Decisions made:**

Prof Jillian Aurisano would be our project advisor.

Hours worked: 2

Blockers: None

Week 3: September 14 -- September 20 (Reconstructed)

**Work completed:**

Completed project brainstorming process.

Researched feasibility of open-source LED application product as our
project, as well as what resources would be necessary.

**Decisions made:**

Move forward with open-source LED application product.

Hours worked: 3

**Blockers:**

How the product would work and come together was still up in the air.
More specifically, the team still needed to establish the specific
hardware and software technologies.

Week 4: September 21 -- September 27 (Reconstructed)

**Work completed:**

Helped refine the project concept around an Orange Pi and a programmable
LED matrix.

Reached out to Professor Zhan for reimbursement for hardware materials.

Considered an application platform that would allow multiple
applications to run on the same device.

**Decisions made:**

Use an Orange Pi Zero 3 as the primary computing device.

Use a 32×64 LED matrix as the display.

Hours worked: 3.5

**Blockers:**

How the physical components would work together, as well as what other
components were needed, was still undetermined.

Week 5: September 28 -- October 4 (Reconstructed)

**Work completed:**

Further developed the open-source application platform concept for the
Orange Pi and LED matrix.

Considered the display module's responsibilities and how it would
interact with the rest of the system.

Explored the idea of an SDK in providing simplified display
functionality.

**Decisions made:**

Keep application execution local to the Orange Pi.

Have the SDK provide common display operations so developers can focus
on application behavior.

Treat the display as a separate component with a defined interface.

Hours worked: 4.5

**Blockers:**

The exact LED matrix model, driver library, and communication interface
needed further investigation.

The SDK API and application structure were not yet finalized.

Week 6: October 5 -- October 11 (Reconstructed)

**Work completed:**

Continued considering the software architecture for the display and SDK.

Identified potential SDK drawing operations: clearing the display,
setting pixels, drawing shapes, displaying text, and updating the
rendered frame.

Considered display updates and testing needs, including avoiding flicker
or inconsistent output.

**Decisions made:**

Use a framebuffer-style approach to organize display content before
sending it to the physical matrix.

Separate drawing operations from physical display refreshing.

Design the SDK around reusable operations rather than low-level display
communication.

Hours worked: 5

**Blockers:**

Display refresh behavior and performance requirements needed further
investigation.

The implementation approach depended on confirming the selected display
hardware and driver.

Week 7: October 12 -- October 18 (Reconstructed)

**Work completed:**

Contributed to system design discussions and documentation.

Considered how the display component would receive and process SDK
drawing commands.

Reviewed display initialization, framebuffer management, rendering, and
error handling.

Considered how the display module could be tested independently of
physical hardware.

**Decisions made:**

Keep the display implementation behind a consistent software interface.

Validate drawing commands to prevent invalid coordinates or malformed
data from causing problems.

Consider a simulated display or framebuffer for testing before full
hardware integration.

Hours worked: 2.5

**Blockers:**

Some implementation details remained dependent on the selected display
driver.

Integration requirements between the SDK and display module needed more
precise documentation.

Week 8: October 19 -- October 25 (Reconstructed)

**Work completed:**

Continued developing the technical design for the display and SDK.

Considered display initialization, frame updates, and shutdown.

Identified error conditions such as invalid coordinates, initialization
failures, and unsuccessful frame updates.

Considered QA approaches for testing the display independently.

**Decisions made:**

Include input validation and error handling in the display interface.

Treat display rendering and physical refreshing as separate
responsibilities.

Test normal drawing operations and invalid input conditions.

Hours worked: 3

**Blockers:**

The exact hardware interface and driver behavior still needed
confirmation.

Display performance expectations had not been measured on the target
hardware.

Week 9: October 26 -- November 1 (Reconstructed)

**Work completed:**

Worked through project planning and design documentation.

Reviewed the task breakdown and identified display-related
responsibilities assigned to my portion of the project.

Considered SDK functionality and the relationship between application
drawing commands and the display implementation.

Connected design decisions to requirements and testing considerations.

**Decisions made:**

Organize display development around defined drawing and rendering
operations.

Include QA throughout development rather than treating testing as a
final phase.

Ensure display-related requirements can be verified through individual
tests.

Hours worked: 3.5

**Blockers:**

The technical specification still needed more detailed interface
definitions.

Hardware-dependent testing could not be fully planned until the display
setup was confirmed.

Week 10: November 2 -- November 8 (Reconstructed)

**Work completed:**

Continued formalizing project requirements and technical design.

Considered how the SDK would let developers create applications without
directly managing hardware-specific details.

Identified QA scenarios involving boundary coordinates, invalid drawing
commands, and repeated frame updates.

Considered how to verify that SDK and display components work together.

**Decisions made:**

Use measurable requirements so display and SDK behavior can be tested
objectively.

Test drawing operations at the boundaries of the 32×64 display.

Include valid and invalid inputs in the QA plan.

Hours worked: 4

**Blockers:**

Some testing criteria depended on finalizing the SDK interface.

Requirements, design diagrams, and test cases needed to remain
consistent.

Week 11: November 9 -- November 15 (Reconstructed)

**Work completed:**

Reviewed technical requirements and their relationship to the system
architecture.

Considered how the display module would handle application-generated
drawing commands.

Reviewed nonfunctional requirements affecting display performance and
reliability.

**Decisions made:**

Include performance and reliability considerations in display testing.

Verify drawing operations produce expected framebuffer contents.

Keep QA modular so SDK functionality can be evaluated independently of
the physical display.

Hours worked: 2.5

**Blockers:**

The performance of the display hardware and driver had not yet been
established through testing.

More interface details were needed before comprehensive integration
tests could be written.

Week 12: November 16 -- November 22 (Reconstructed)

**Work completed:**

Continued working through the technical specification and design
requirements.

Reviewed how the display, SDK, and application runtime would interact.

Considered error handling and recovery behavior for display-related
failures.

Identified the importance of testing individual SDK functions and
complete application-to-display workflows.

**Decisions made:**

Separate the SDK API from the underlying display driver.

Test invalid input, display boundaries, and rendering consistency.

Plan integration testing to verify applications can use the SDK to
produce output on the physical matrix.

Hours worked: 4

**Blockers:**

The display implementation and hardware integration still needed
validation.

Final test cases depended on the completed SDK and display interfaces.

Week 13: November 23 -- November 29 (Reconstructed)

**Work completed:**

Reviewed the current project design and documentation for consistency.

Continued considering implementation and testing responsibilities for
the display and SDK.

Reviewed edge cases involving invalid coordinates, malformed drawing
commands, and display failures.

Considered how to demonstrate that the SDK abstracts the underlying
display hardware.

**Decisions made:**

Use unit-level and integration-level testing to evaluate the display and
SDK.

Verify applications can use the SDK without directly interacting with
hardware-specific functionality.

Include error handling and recovery in the QA strategy.

Hours worked: 3

**Blockers:**

Physical hardware testing and full integration were still outstanding.

Some implementation decisions depended on establishing the display
driver and SDK interfaces.

Week 14: November 30 -- December 6 (Reconstructed)

**Work completed:**

Reviewed project design progress and outstanding implementation work.

Revisited responsibilities for the display, SDK, and QA portions of the
project.

Considered next steps to move from design into implementation and
hardware testing.

Identified the importance of developing a working display prototype
before broader application integration.

**Decisions made:**

Prioritize initializing the LED matrix and displaying basic output.

Develop core SDK drawing operations before expanding functionality.

Use simulated and physical hardware testing as development progresses.

Reserve time for integration testing of the complete
application-to-display workflow.

Hours worked: 6

**Blockers:**

The display driver and physical hardware setup needed validation before
full implementation.

SDK and display integration depended on completing their respective
interfaces.

Additional QA work would be necessary as functional components became
available.

Total Hours

Total hours worked across Weeks 1--14: 49.5

Summary

During the first 14 weeks of the project, my primary responsibilities
centered on the LED display, the SDK, and quality assurance. Much of
this period involved fleshing out the hardware requirements, defining
the display abstraction and technical implementation, and planning how
developers would interact with the display through a simplified SDK. I
identified and considered core functionalities like the framebuffer
management, pixel drawing, text rendering, display refreshing, and error
handling. I also identified testing needs and edge cases. These design
decisions established a foundation for the implementation phase. The
next major goals are to get the physical display working, implement the
SDK's core functionality, and develop tests that verify both individual
components and the complete application-to-display workflow.

AI Use

For the design notebook, I used AI to congregate and summarize the
semester's division of work from a large pool of human-developed
documents, meeting notes, assignments, and previous AI chat sessions
from throughout the semester.
