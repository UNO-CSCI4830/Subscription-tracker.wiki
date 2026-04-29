# Meeting Minutes: SubTracked Team (CSCI 4830)

This page serves as the formal record of our team coordination and weekly Scrum stand-ups. Since this is an asynchronous online course, the team utilized **Discord** as the primary medium for reporting status, assigning tasks, and resolving technical blockers.

---

## Month: February 2026 (Team Formation & Initiation)

### Week 1: Feb 8 – Feb 14 (Roles & Kickoff)
* **Format:** Asynchronous Coordination (Discord) & Live Presentation (Feb 12)
* **Discussion:**
    * **Gege (Lead):** Initiated role discussions and drafted the Kickoff PPT.
    * **Role Finalization:**
        * Nicholas: Architect | Dev A
        * Matt: Scribe | Dev B (UI/Layout)
        * Maggie: Tech Support | Dev A
        * Jared (FORSBERG): QA | Dev B (UI)
        * Violet: Quality Assurance (Testing Lead)
        * Gege: Team Lead
* **Technical Setup:**
    * **Jared:** Shared the first "Rough Draft" HTML prototype of the application.
    * **Maggie:** Created the official GitHub Repository: `UNO-CSCI4830/Subscription-tracker`.
    * **Matt:** Developed the Task List and Burn Down chart in the shared Google Drive.
* **Milestone:** Delivered **Presentation 1 (Kickoff)** on Feb 12th.

### Week 2: Feb 15 – Feb 21 (Branding & UI Development)
* **Format:** Asynchronous Coordination (Discord)
* **Status Reports:**
    * **Matt:** Proposed the project name **"SubTracked"** and developed the official logo.
    * **Matt:** Built and pushed the initial functional Login and Create User UI screens to the `updates` branch.
* **Decisions:**
    * The team officially adopted the brand name "SubTracked."

### Week 3: Feb 22 – Feb 28 (SRS & Requirements)
* **Format:** Asynchronous Coordination (Discord)
* **Discussion:**
    * Coordinated on **Project Assignment 2 (SRS)**.
    * **Gege:** Drafted 15 Functional and 5 Non-Functional requirements.
    * **Matt:** Transferred requirements into the GitHub Issues template and initialized the repository's requirements section.
* **Milestone:** **Gege** uploaded the finalized SRS file to Canvas on March 1st.

---

## Month: March 2026 (Sprint 1)

### Week 4: March 8 – March 14 (Sprint 1 Planning)
* **Format:** Asynchronous Coordination (Discord)
* **Discussion:**
    * **Maggie:** Flagged concerns regarding the transition to development for Sprint 1.
    * **Gege:** Set expectations for the Sprint 1 demo: focus on project structure and a simulated login flow using local storage.
* **Action Items:**
    * Maggie shared a `when2meet` to coordinate future sync-ups.

### Week 5: March 15 – March 21 (Sprint 1 Wrap-up)
* **Format:** Asynchronous Coordination (Discord)
* **Status Reports:**
    * **Gege:** Developed a "Local Demo" version of login (using browser storage) to ensure a functional demo for Presentation 2.
    * **Matt:** Updated UI formatting and logo placement; began research into Supabase integration for Sprint 2.
* **Decisions:**
    * Local storage confirmed sufficient for Sprint 1; full database migration moved to Sprint 2.

### Week 6: March 22 – March 28 (Presentation 2 Preparation)
* **Format:** Asynchronous Coordination (Discord)
* **Discussion:**
    * **Gege:** Proposed a detailed presentation plan for the Sprint 1 Review.
    * **Decisions:** Team unanimously voted to record individual segments for Presentation 2 to accommodate differing work and exam schedules.

---

## Month: April 2026 (Sprint 2 & Final Delivery)

### Week 7: March 29 – April 4 (Presentation 2 Delivery)
* **Format:** Asynchronous Coordination (Discord)
* **Status Reports:**
    * **Jared:** Uploaded a 4-minute walkthrough of the application workflow and logic.
    * **Matt/Maggie/Violet/Nicholas:** Completed and uploaded individual recording segments.
* **Reflections:**
    * Team discussed balancing project workload with other coursework; committed to maintaining steady Discord coordination.

### Week 8: April 5 – April 11 (Public Release)
* **Format:** Asynchronous Coordination (Discord)
* **Milestone:**
    * **Gege:** Compiled and uploaded the final Sprint 1 Review video to the Canvas Discussion Board (April 7).
    * **Maggie:** Changed repository visibility to **Public**.

### Week 9: April 12 – April 18 (Database Integration)
* **Format:** Asynchronous Coordination (Discord)
* **Status Reports:**
    * **Matt:** Onboarded the full team as administrators to the **Supabase** backend.
    * **Gege:** Pushed the `SubTracked_v1` branch. 
* **Technical Achievements:**
    * Live database persistence enabled via Supabase.
    * Integrated "Guest Mode" for local storage fallback.
    * Refined Login UI on the main application page.

### Week 10: April 19 – April 25 (Unit Testing & QA)
* **Format:** Asynchronous Coordination (Discord)
* **Discussion:**
    * Selected **Jest** as the standardized testing framework.
* **Testing Assignments:**
    * Matt (Auth), Jared (CRUD), Violet (Logic), Maggie (Guest/Fetch), Nicholas (Validation).
* **Status:** All team members confirmed passing tests and pushed code by April 25th.

### Week 11: April 26 – April 28 (Final Deployment)
* **Format:** Asynchronous Coordination (Discord)
* **Status Reports:**
    * **Maggie:** Successfully deployed the live application via GitHub Pages.
    * **Violet:** Completed peer reviews and performed a final "Issue Audit" to close all tickets.
    * **Matt:** Finalized the GitHub Wiki (Home, Backlog, Minutes, and Documentation).
* **Milestone:** Delivered **Presentation 3 (Final Demo)** on April 28th.