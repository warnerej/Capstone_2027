# Data-Day
Hello! We are Nate, Elliot, and Will. Welcome to our 2027 senior design project repository.

### Project Overview
Our project aims to create a system that allows users to build applications for a 64x32 pixel LED display. We will build our own product using a display board and Orange Pi Zero 3. As for the system, we plan to create an open-source library/SDK that will make for simpler development so users can easily create their own applications for the displays. This involves building out custom API methods to abstract boilerplate code from end users, and documenting steps users can follow to build their own applications. Additionally, we aim to build out some demo applications for the product to showcase.

### Ethics and Responsible Use
Our ethics and responsible-use statement (privacy, security, licensing, attribution, and AI use) is in [Ethics_Statement.md](Ethics_Statement.md). Third-party notices are in [NOTICE.md](NOTICE.md).

# Table of Contents
## 1 - Team Name and Project Abstract

Our team name is Data-Day, made up of Nate Heath, Elliot Warner, William Thomas, and Professor Jillian Aurisano (project advisor).

Abstact: We are developing an open-source LED application platform powered by an Orange Pi Zero 3 and a 32x64 LED matrix. The platform allows users to navigate and run applications using a dial button control. Developers can create custom applications through a simplified SDK without needing to manage hardware-specific details.

## 2 - Project Description
Our project is an open-source LED application platform designed to make creating and running applications on a programmable LED display more accessible. The platform is built around an Orange Pi Zero 3 connected to a 32×64 LED matrix display, with a physical rotary dial and button that allow users to navigate and interact with installed applications.

The goal of the project is to simplify the development of applications for LED displays by providing a reusable software platform and software development kit (SDK). Developing directly for LED hardware can require developers to understand device-specific details, such as display drivers, pixel positioning, and input handling. Our platform aims to abstract these complexities behind a consistent interface, allowing developers to focus on building application functionality rather than managing the underlying hardware.

Applications will run locally on the Orange Pi and use the SDK to interact with the display and other supported device features. The platform will manage application installation, selection, and execution. Users will be able to browse available applications using the dial and launch their selection with the button. Interaction within the program is possible via another dial button. Network-based functionality will support transferring and managing applications on the device, while application execution and display rendering will take place locally.

The project is intended to support both end users and developers. End users will have a simple, physical way to access and interact with different applications displayed on the LED matrix. Developers will have an open-source foundation that provides the tools and interfaces needed to create their own applications without having to build the hardware integration from scratch.

## 3 - User Stories and Design Diagrams
- [User Stories](User_Stories.md)
- [D0 - High Level Design](Design_Diagrams/D0_High_Level_Design.pdf)
- [D1 - Detailed Design](Design_Diagrams/D1_Detailed_Design.pdf)
- [D2 - Detailed Design](Design_Diagrams/D2_Detailed_Design.pdf)
- [Requirements](Requirements_Document.md)
- [Technical Specification](Technical_Specification.md)
- [Test Plan](Test_Plan.md)
- Traceability Matrix

| Requirement ID | Requirement | Design Component(s) | Status | Test Cases |
|---|---|---|---|---|
| REQ-01 | Display application-generated content on the LED matrix, with every pixel addressable by its horizontal and vertical coordinates. | D0: Display Module; D1: SDK Framebuffer and Display Driver; D2: Pixel addressing and frame validation | Specified; tests not run | TC-01–TC-04 |
| REQ-02 | Allow users to navigate the installed application list using clockwise and counterclockwise dial rotation. | D0: Dial Button; D1: GPIO Input and Selection View; D2: Rotation handling, selection-index boundaries, and debouncing | Specified; tests not run | TC-05–TC-08 |
| REQ-03 | Allow users to select and launch the highlighted application by pressing the dial button. | D0: Dial Button and Orange Pi; D1: Input Handling and Application Runtime; D2: Application launch, switching, and invalid entry-point handling | Specified; tests not run | TC-09–TC-12 |
| REQ-04 | Provide SDK functions for clearing the display, setting pixels, drawing supported text and shapes, and presenting a frame. | D0: SDK and Display Module; D1: SDK-to-Display Driver Interface; D2: Drawing operations, color validation, clipping, and frame presentation | Specified; tests not run | TC-13–TC-16 |
| REQ-05 | Allow developers to upload application files to the device over a local network. | D0: Local Machine, Upload Server, and Orange Pi; D1: I5/I6 Upload Interfaces and REST API; D2: File validation, storage, and upload failure handling | Specified; tests not run | TC-17–TC-20 |
| NFR-02 | Reject application files with invalid structures or files flagged by the malicious-code checker. | D0: Upload Server; D1: Upload Validation Interface; D2: File sanitization, scanner rules, and invalid-file handling | Specified; tests not run | TC-21–TC-24 |
| REQ-06 | Maintain a list of installed applications and provide it to the application-selection view. | D0: Orange Pi Application Runtime; D1: Application Registry and Selection View; D2: Application-list persistence and empty-device handling | Specified; tests not run | TC-25–TC-27 |
| REQ-07 | Allow developers to remove an installed application without removing the core software or other applications. | D0: Orange Pi and Upload Server; D1: Application Management API; D2: Application removal and file-system isolation | Specified; tests not run | TC-28–TC-30 |
| REQ-08 | Return to the application-selection view after an application is stopped or terminates unexpectedly. | D0: Orange Pi Application Runtime; D1: Application Lifecycle Management; D2: Clean exit, crash handling, and recovery behavior | Specified; tests not run | TC-31–TC-33 |
| NFR-01 | Update the displayed frame within 0.5 seconds after receiving a completed frame. | D0: Display Module; D1: SDK and Display Driver Interface; D2: Frame presentation, refresh timing, and concurrent drawing | Specified; tests not run | TC-34–TC-36 |
| NFR-03 | Allow a user to select and launch an installed application within 20 seconds. | D0: Dial Button and Orange Pi; D1: Selection View and Application Runtime; D2: Application navigation and launch workflow | Specified; tests not run | TC-37–TC-39 |
| NFR-04 | Recover to the application-selection view within 10 seconds after an application terminates unexpectedly. | D0: Orange Pi Application Runtime; D1: Application Lifecycle Management; D2: Crash detection and recovery timing | Specified; tests not run | TC-40–TC-42 |

## 4 - Project Tasks and Timeline
[Task List, Milestones, Timeline, and Effort Matrix](Planning/TaskList_Milestones_Timeline_EffortMatrix.pdf)

## 5 - ABET Concerns Essay
[Project Constraints Essay](Constraints_Essay.md)

[Ethics Statement](Ethics_Statement.md)

## 6 - Fall Presentation Slideshow
[PPT Slides](Presentation/DataDay_Presentation_Final.pptx)

## 7 - Self-Assessment Essays
- [Nate Heath](Self_Assessment_Essays/Nate_Self_Assessment.md)
- [Elliot Warner](Self_Assessment_Essays/Elliot_Self_Assessment.md)
- [William Thomas](Self_Assessment_Essays/William_Self_Assessment.md)

## 8 - Professional Biographies
- [Nate Heath](Nate.md)
- [Elliot Warner](Elliot.md)
- [William Thomas](William.md)

## 9 - Budget

|Item|Qty|Cost|Paid by or donated by|
|---|---|---|---|
|Orange Pi Zero 3|3|$39.99 ea, $119.97 total|Purchased by UC|				
|64x32 HUB75 LED panel|3|$34.55 ea, $103.65 total|Purchased by UC|
Rotary encoders (dial buttons)|6|$16.77 total|Eventually purchased by UC|
Power supply, microSD, wiring|3|$45.72 ea, $137.16 total|Eventually purchased by UC|		

Total to date: $223.62, $0 paid by team members

Design target: about $150 per reproducible device. The Expo plan shows three physical units.

## 10 - Appendix
### References

### Repository and Supporting Documents
- [GitHub Repository](https://github.com/warnerej/Capstone_2027)
- [Requirements Document](Requirements_Document.md)
- [Technical Specification](Technical_Specification.md)
- [Test Plan](Test_Plan.md)
- [User Stories](User_Stories.md)
- [Design Diagram D0](Design_Diagrams/D0_High_Level_Design.pdf)
- [Design Diagram D1](Design_Diagrams/D1_Detailed_Design.pdf)
- [Design Diagram D2](Design_Diagrams/D2_Detailed_Design.pdf)
- [Project Tasklist](Tasklist.md)
- [Project Milestones](Planning/TaskList_Milestones_Timeline_EffortMatrix.pdf)

### Meeting Notes

#### Advisor Review — November 17, 2026

**Attendees:** Nate Heath, Elliot Warner, William Thomas, and Prof. Jillian Aurisano

**Purpose:** Review the Data-Day presentation, project direction, and end-of-term plan.

We talked about changing the presentation so it tells the story of our project instead of following the original course layout. Jillian thought the project was well conceived and that we had divided the work well.

We also talked about what we need to finish and explain clearly. We want the core framework working after winter break so we can focus on building the demo applications in the spring. To make that possible, we updated the timeline to prioritize the hardware and SDK before the break.

Jillian suggested explaining the two dial buttons in more detail, either on the slide or while presenting. We kept the diagram simple and added to the speaker notes to explain how the dials handle system navigation and application input.

We need to check that the third-party licenses are valid and confirm them with Jillian. Elliot was assigned to do the audit by November 25. The feedback log still lists it as in progress, so we need to confirm whether it has been completed. We also added extra time to the schedule in case the scope changes or we run into hardware or integration problems.

The detailed feedback, owners, and action statuses are in [Advisor_Feedback.md](Presentation/Advisor_Feedback.md). The presentation timing and rehearsal details are in [Run_Sheet.md](Presentation/Run_Sheet.md).

### Proof of Effort
#### Nate Heath
- Design Notebook: [Nate's Notebook](Notebooks/heath_notebook.md)
- Primary responsibilities: LED Display, SDK, and Quality Assurance
- Supporting contributions:
  - Display interface and framebuffer design
  - SDK drawing-function design
  - Display and SDK test planning
  - Integration and debugging

#### Elliot Warner
- Design Notebook: [Elliot's Notebook](Notebooks/warner_notebook.md)
- Primary responsibilities: Dials, Upload Server, SDK, Documentation
- Supporting contributions:
  - Technology choices (FastAPI and React)
  - Technical Specification: tech stack, constraints, and legal sections
  - Dial test cases (TC-05 to TC-12, TC-37 to TC-39)
  - Ethics statement, third-party notices, and licensing rules

#### William Thomas
- Design Notebook: [William's Notebook](notebooks/thomas_notebook.md)
- Primary responsibilities: Orange Pi / Central Processing, SDK, Quality Assurance, Documentation 
- Supporting contributions:
  - Orange Pi application-management design: operating-system requirements, app lifecycle, launch and stop behavior, state handling, package validation, local install workflows, etc. 
  - Design work for the Device Application, including application management, slot lookup, and error handling
  - Technical Specification: Orange Pi platform and Device Application responsibilities
  - Test planning for uploads, validation, installed-app listing, removal, and recovery
