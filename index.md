# Digital Portfolio

**Student Number:** 213116162  
**Module:** PRP370S - Project Presentation 3  
**Qualification:** Diploma in ICT Communication Networks  
**Institution:** Cape Peninsula University of Technology (CPUT)  
**Year:** 2026

---

## Curriculum Vitae

### Professional Summary

Network engineer with work experience since 2015 in network support and optical networks. Holds MTCNA, HCIA and CCNA certificates. Currently an Optical Network Engineer at Huawei Technologies and completing the Diploma in ICT: Communication Networks at CPUT. Willing to relocate within South Africa.

### Contact

- Phone: 074 221 9140
- Email: 213116162@mycput.ac.za

### Education

**Diploma in ICT: Communication Networks (In Progress)**  
Cape Peninsula University of Technology (CPUT)  
Expected completion: 2026

**CCNA**  
Pearson VUE, 2023

**HCIA**  
Pearson VUE, 2021

**MTCNA**  
MIRO, 2020

**Advanced Communications Networks**  
Cape Peninsula University of Technology (CPUT), 2014

**Matric**  
Forest Heights High School, 2012  
Highest grade passed: Grade 12

### Work Experience

**Optical Network Engineer**  
Huawei Technologies  
January 2024 - Present

**Network Support Engineer**  
Century City Connect (Thinkspeed)  
November 2018 - December 2023

**Network Support Engineer**  
Frogfoot Networks  
September 2016 - November 2018

**Junior Network Engineer**  
Business Connexion  
March 2015 - September 2016

---

### References

**Donald Somba**  
Network Manager  
Century City Connect (Thinkspeed)  
Phone: 083 979 6344

---

**Bandile Ntshoko**  
Team Leader  
Frogfoot Networks  
Phone: 071 268 5939

---

**Evan Van Zyl**  
Senior Network Engineer  
Business Connexion  
Phone: 082 872 3262

---

## 🎥 Mock Interview Video

<iframe width="560" height="315" src="https://www.youtube.com/embed/R1U9AZ3G_08" title="Mock interview" frameborder="0" allowfullscreen></iframe>

*Watch my mock interview practice session*

**Direct Link:** [Watch on YouTube](https://youtu.be/R1U9AZ3G_08)

---


## 📝 Reflections

### Reflection 1: Coding in Markdown (STAR Method)

**Situation**  
The PRP370S module required a digital portfolio written in Markdown and hosted on GitHub. I have worked in network engineering since 2015, but my CV only existed as Word and PDF files. Each update created another copy, and I could not always tell which one was current.

**Task**  
I needed to turn my CV into a Markdown page with reflections. The page had to show my education, certificates, work history and references clearly. Markdown only controls structure, so the content had to be organised well enough to read without any design work.

**Action**  
I wrote the page with headings for each section, bold labels for qualifications and job titles, and lists for contact details. I listed my education and certificates from newest to oldest, so the CCNA comes before the HCIA and MTCNA. I gave each of my four roles a title, employer and dates. I added my references with their roles and contact numbers. I checked the rendered page after each change and corrected formatting that did not display as I intended. 

**Result**  
My CV is now a single page in a GitHub repository. I update it with one edit and one commit, and the history shows what changed and when. I learned the Markdown syntax I needed for headings, bold text, lists and links. I also learned that Markdown keeps content separate from layout, which is why the same file works in the repository and on the published page. I can use the same format for technical documentation such as configuration notes and runbooks.

---

### Reflection 2: Mock interview video (STAR Method)

**Situation**  
Work readiness training required me to record a mock interview. I have explained my experience in writing many times, but saying it out loud on camera was a different skill.

**Task**  
I needed to explain my background and answer interview questions in a clear, professional way. My background is nine years of network roles, from Business Connexion in 2015 to Huawei Technologies today, plus MTCNA, HCIA and CCNA certificates. The recording also had to be in a form examiners could watch without installing anything.

**Action**  
I prepared answers from my work history and certificates. For each role on my CV, I chose the work I wanted to talk about and practised describing it in a short, structured answer. I used the same STAR structure that these reflections use. I recorded the interview, watched it back, uploaded it to YouTube and embedded it in this portfolio.

**Result**  
The video is on my portfolio page, so examiners can watch it next to my CV. It gave me practice at describing my experience out loud. Watching the recording showed me which answers were clear and which needed more detail.

---

### Reflection 3: Using GitHub Pages (STAR Method)

**Situation**  
Examiners needed to open my portfolio online. A Markdown file in a repository was not enough, because it would only be readable by someone who found the repository and knew where to look. They needed a link.

**Task**  
I had to publish the portfolio as a public web page at a URL I could submit. I wanted this without paying for hosting or setting up a server.

**Action**  
I created a repository named 213116162.github.io, which GitHub Pages treats as a user site. I placed the portfolio in the root as `index.md`. GitHub Pages builds a repository with that name into a website using Jekyll. I committed the file, waited for the build to finish and opened the URL to check the result. I then added the YouTube embed link and confirmed the video loaded on the live page.

**Result**  
The portfolio is live at <https://213116162.github.io>. Every change I commit updates the site after a short build. I learned that the repository name decides the URL, and that GitHub hosts a site for free from a repository like this. I also learned that anything I commit to a public repository is public, so I now check what I put in a file before I push it.

---
---
---
# Industry placement: Agile portfolio

**Student:** Phumelela Nzewu (213116162)  
**Qualification:** Diploma in ICT: Communication Networks, CPUT  
**Subject:** Project Presentation 3 (PRP370S), Assessment 2  
**Host employer:** Huawei Technologies, Enterprise Business Unit (Networks)  
**Role:** Optical Network Engineer  
**Mentor:** Mohammed Bismilla  
**Project:** Optical transmission network (OTN) site delivery: design, preparation and customer handover  
**Period covered:** 29 June to 28 August 2026, as nine one-week sprints  

Customer name, addresses, IP plans and firmware versions are left out of this portfolio because they belong to the customer. The network screenshots show shortened site labels from the management system.

## Contents

1. [Agile team charter](#1-agile-team-charter)
2. [User stories and tasks](#2-user-stories-and-tasks)
3. [Product backlog](#3-product-backlog)
4. [Sprint backlog](#4-sprint-backlog)
5. [Agile logbook](#5-agile-logbook)

The five artefacts follow the order of the work. The charter sets the rules. The user stories turn the project into requests from users. The product backlog ranks those stories. The sprint backlog picks from the top of the backlog for one week. The logbook records what happened in each sprint.

---

## 1. Agile team charter

### Evidence

**Project:** OTN site delivery for a customer. Each site goes through the same path: site detail design, installation and configuration, preparation for acceptance, then handover.

**Purpose:** Deliver optical transmission network sites that are documented correctly, labelled correctly and working when the customer accepts them.

**Network scope:** The project builds the transmission network in three regions. The screenshots show the network management system's topology view for each region, with site names shortened by the system.

![Western Cape region network topology](network-western-cape.png)

*Figure 1: Western Cape region.*

![KwaZulu-Natal region network topology](network-kwazulu-natal.png)

*Figure 2: KwaZulu-Natal region.*

![Gauteng region network topology](network-gauteng.png)

*Figure 3: Gauteng region.*

**Team and roles**

| Name | Role | Responsibility |
|---|---|---|
| Phumelela Nzewu | Optical Network Engineer (WIL learner) | Site detail design, OTN planning, hardware installation and configuration, site preparation, handover support |
| Mohammed Bismilla | Mentor | Reviews work, signs the monthly report and attendance register |
| Lepepule Maanaso | Wireless (RAN) Engineer | Site detail design, Radio Access Network (RAN) planning, configuration, site preparation, handover support |

**Values**

- Accurate documentation. A design document is the instruction the installer works from.
- Working sites at handover. A site is ready when its services work, not when the equipment is powered.
- Early questions. If a design detail is unclear, ask before installation.
- Open updates. Progress and problems are said at the stand-up.

**Working agreements**

- Daily stand-up with the team.
- Working days are Monday to Friday, 08h00 to 17h00.
- Work runs in one-week sprints, from Monday to Friday.
- Every design document includes the equipment layout, the firmware to be installed, the fibre and power cabling diagram, and the board layout inside the chassis.
- Labelling and documentation are checked against the design before a site is offered for acceptance.
- Changes to the agreed equipment list or firmware version need approval before the design is updated.
- A monthly report and attendance register go to the mentor for signature.

**Definition of done for a site**

1. The site detail design is complete and reviewed.
2. The equipment is installed and configured as designed.
3. Labelling and documentation match the installed equipment.
4. Services are tested and working.
5. The customer has seen the installation quality and the equipment functionality at handover.

**Boundaries**

- In scope: OTN planning and design, site detail design, installation and configuration, site preparation, handover.
- Out of scope: Customer network design decisions outside the agreed scope.
- Escalation: Problems that block a sprint goal go to the mentor on the day they are found.


### Reflection

**Situation:** The team's agreements existed only as habit. The daily stand-up, the 08h00 to 17h00 day and the mentor's signature on my monthly report were never written down.

**Task:** I had to put them in one charter for the OTN site delivery project, together with the roles and a definition of done.

**Action:** I wrote the agreements on one page and tied the labelling and documentation check to the definition of done. In August I spent two full weeks preparing sites for acceptance, and the definition of done explains why that time was needed.

**Result:** I could see which agreements protect the handover date. A site is finished when the customer can verify it, not when the equipment works. The weak point is that I wrote the charter from my side. I am the only learner, and the team members are colleagues, not students. Next time I will read it out at a stand-up and change whatever does not match how the team works.

---

## 2. User stories and tasks

### Evidence


**US-01 Site detail design**
As an installation engineer, I want a complete site detail design, so that I can install the site without guessing the layout, firmware or cabling.

- Acceptance criteria: equipment layout, firmware, fibre and power cabling diagram and chassis board layout are all in the document.
- Tasks: collect site information; draw the equipment layout; record the firmware to install; draw the fibre and power cabling diagram; list the boards in each chassis; review the document.
- Volume delivered: 28 sites (week of 20 July), 37 sites (week of 27 July), 22 sites (week of 3 August). Total 87.

**US-02 Capacity expansion**
As the customer's network owner, I want more capacity on my existing optical network, so that it carries more throughput.

- Acceptance criteria: expansion plan and design agreed; hardware installed; configuration complete; capacity confirmed.
- Tasks: review the existing network; plan the expansion; produce the design; install the expansion hardware; configure the equipment; verify capacity.
- Delivered: planning and design in the week of 6 July, installation and configuration in the week of 13 July.

**US-03 Site preparation**
As the handover lead, I want each site's labelling, documentation and services checked before acceptance, so that the customer accepts the site at the first visit.

- Acceptance criteria: labels match the design; documentation is correct; services work as expected.
- Tasks: compare labels with the design; check documentation against installed equipment; test services; fix differences.
- Delivered: weeks of 10 and 17 August.

**US-04 Site acceptance**
As the customer's representative, I want a demonstration of installation quality and equipment functionality, so that I can accept the site.

- Acceptance criteria: quality walkthrough done; functionality confirmed on site; acceptance recorded.
- Tasks: agree the site list and date; prepare the demonstration; run the walkthrough and functionality checks; record the result.
- Delivered: 18 sites (week of 29 June), 14 sites (week of 24 August). Total 32.

**US-05 Placement reporting**
As the WIL mentor, I want a monthly report and attendance register, so that progress and attendance are on record.

- Acceptance criteria: work done for each week is described; the register is complete; both are signed.
- Tasks: write the weekly summaries; complete the register; send both for signature.

### Reflection

**Situation:** Tasks such as "site detail design for 28 sites" read like a document count, and I had no written definition of done for them.

**Task:** I had to turn the work into user stories with acceptance criteria and tasks.

**Action:** I wrote each story from the user's side. An installer needs the design so that nobody opens a chassis and has to guess which board goes where. I set the acceptance criteria before I started and split each story into tasks. My first draft of US-02 covered planning, installation and configuration in one story.

**Result:** Splitting the stories into tasks made the volume visible. Eighty-seven designs in three weeks is workable because the steps repeat for every site. US-02 was too large to fit one sprint week. I would split it into a planning story and an installation story.

---

## 3. Product backlog

### Evidence

The backlog is ordered by priority. Points are my relative estimates (1 is a small task, 13 is a full week of work).

| ID | Item | Story | Priority | Points | Status | Sprint |
|---|---|---|---|---|---|---|
| PB-01 | Site acceptance, first batch of 18 sites | US-04 | High | 8 | Done | S1 |
| PB-02 | OTN expansion: planning and design | US-02 | High | 8 | Done | S2 |
| PB-03 | OTN expansion: hardware installation and configuration | US-02 | High | 8 | Done | S3 |
| PB-04 | Site detail design, 28 sites | US-01 | High | 8 | Done | S4 |
| PB-05 | Site detail design, 37 sites | US-01 | High | 13 | Done | S5 |
| PB-06 | Site detail design, 22 sites | US-01 | High | 8 | Done | S6 |
| PB-07 | Site preparation: labelling, documentation, service checks | US-03 | High | 5 | Done | S7 |
| PB-08 | Site preparation, continued | US-03 | High | 5 | Done | S8 |
| PB-09 | Site acceptance, 14 sites | US-04 | High | 8 | Done | S9 |
| PB-10 | July report and attendance register | US-05 | Medium | 2 | Done | S1 to S5 |
| PB-11 | August report and attendance register | US-05 | Medium | 2 | Done | S6 to S9 |
| PB-12 | Install the sites designed in July and August | US-01 | High | 8 | Done | S9 |

### Reflection

**Situation:** The product backlog held 12 items from July and August. Design batches of 28, 37 and 22 sites were the same story with different loads.

**Task:** I had to order the items by priority and estimate each one in points.

**Action:** I ordered the backlog by dependency, not effort. Design comes first because installation, preparation and handover depend on it. Preparation sits before handover because a site that fails the customer's check costs another visit. I scored the 37-site batch higher than the other two because its load was larger.

**Result:** The order held across both months, but estimating design work was harder than estimating the other items. A better method is to size one site, multiply, and compare the total with what the team can finish in a week. The backlog also showed that the work follows one cycle: design, prepare, hand over. PB-12 starts that cycle again with the next batch of sites.

---

## 4. Sprint backlog

### Evidence

**Sprint overview**

| Sprint | Dates | Goal |
|---|---|---|
| S1 | 29 Jun to 3 Jul | Hand over 18 sites |
| S2 | 6 to 10 Jul | Plan and design the capacity expansion |
| S3 | 13 to 17 Jul | Install and configure the expansion hardware |
| S4 | 20 to 24 Jul | Site detail design for 28 sites |
| S5 | 27 to 31 Jul | Site detail design for 37 sites |
| S6 | 3 to 7 Aug | Site detail design for 22 sites |
| S7 | 10 to 14 Aug | Prepare sites for acceptance |
| S8 | 17 to 21 Aug | Prepare sites for acceptance |
| S9 | 24 to 28 Aug | Hand over 14 sites |

**Sprint 9 in detail (24 to 28 August)**

**Sprint goal:** Hand over 14 sites to the customer, with the customer shown the installation quality and the equipment functionality.

| ID | Task | Story | Day | Status |
|---|---|---|---|---|
| T-01 | Confirm the site list and acceptance date with the customer | US-04 | Mon | Done |
| T-02 | Final check of labels against the design, all 14 sites | US-03 | Mon | Done |
| T-03 | Check documentation matches the installed equipment | US-03 | Tue | Done |
| T-04 | Test services and record results | US-03 | Tue to Wed | Done |
| T-05 | Prepare the demonstration: quality walkthrough and functionality checks | US-04 | Wed | Done |
| T-06 | Hand over the sites and demonstrate to the customer | US-04 | Thu to Fri | Done |
| T-07 | Record the outcome and any open items | US-04 | Fri | Done |
| T-08 | Complete the August report and attendance register | US-05 | Fri | Done |

### Reflection

**Situation:** Sprint 9 (24 to 28 August) had one goal: hand over 14 sites, with the customer shown the installation quality and the equipment functionality.

**Task:** I had to plan the week so the handover could happen on Friday.

**Action:** I split the sprint into eight tasks. They covered confirming the site list, checking labels and documentation, testing services, preparing the demonstration, handing over, and recording the outcome. At each stand-up I checked which task was open and whether it threatened Friday. T-03 and T-04 carried the most risk, because a failed service test cannot be fixed on the day of the demonstration.

**Result:** The 14 sites were handed over. The goal was realistic for one week because the earlier sprints were finished and only checks and the demonstration were left. Sprint 9 had no buffer day, so any failed check would have pushed the handover into the next sprint. If I plan another handover sprint, I will add a buffer day before the customer visit.

---

## 5. Agile logbook

### Evidence

**Stand-up format**

- Yesterday: what I finished.
- Today: what I will work on.
- Blockers: anything stopping the sprint goal.

**Sample entry, Monday 24 August**

- Yesterday: finished preparing the remaining sites for acceptance.
- Today: final label check on all 14 sites; confirm the acceptance date with the customer.
- Blockers: none.

**Sprint log**

| Sprint | Dates | Goal and outcome | Retrospective |
|---|---|---|---|
| S1 | 29 Jun to 3 Jul | Handed over 18 sites. | Went well: the handover demonstration ran the same way at each site. Change: keep one written order for the functionality checks. |
| S2 | 6 to 10 Jul | Expansion planned and designed. | Went well: the plan was ready for installation the following week. Change: agree the capacity target before drafting the design. |
| S3 | 13 to 17 Jul | Expansion hardware installed and configured. | Went well: installation followed the design. Change: check the configuration against the plan at the end of each day. |
| S4 | 20 to 24 Jul | Site detail design for 28 sites. | Went well: a repeatable design routine. Change: review designs in batches to catch repeated mistakes. |
| S5 | 27 to 31 Jul | Site detail design for 37 sites. | Went well: the routine held at a higher volume. Change: split the batch across the week with a review point mid-sprint. |
| S6 | 3 to 7 Aug | Site detail design for 22 sites. | Went well: the smaller batch left time for review. Change: finish designs by Thursday so Friday is for checking. |
| S7 | 10 to 14 Aug | Prepared sites for acceptance: labels, documentation, services. | Went well: checks were done against the design document. Change: record each fix as it is made. |
| S8 | 17 to 21 Aug | Continued site preparation. | Went well: remaining differences were closed. Change: finish service tests earlier in the week. |
| S9 | 24 to 28 Aug | Handed over 14 sites. | Went well: preparation in S7 and S8 made the demonstration straightforward. Change: add a buffer day before the customer visit. |

**Supporting evidence**

- [July internship report and attendance register](report-and-register-july-2026.pdf)
- [August internship report and attendance register](report-and-register-august-2026.pdf)

### Reflection

**Situation:** Before this assessment I treated the weekly report as the record of my work. Over nine weeks, July and August followed one cycle: design the sites, prepare them, hand them over.

**Task:** I had to keep an Agile logbook with a stand-up format and a retrospective for each sprint.

**Action:** I used the format Yesterday, Today, Blockers. For each sprint I wrote what went well and what I would change.

**Result:** The retrospectives repeated one theme: work done earlier in the cycle decides how calm the handover week is. The "change" column gave me an action for each sprint. Batching design reviews and adding a buffer day apply to the next batch of sites. The gap is detail. My reports describe each week in a paragraph, and that hides the small blockers. From now on I will write the stand-up entry at the end of each day.

