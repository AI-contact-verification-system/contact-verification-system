\# AI-Assisted Contact Verification and Relationship Maintenance System



Capstone project — Kennesaw State University.




\## Team

\- Sara Dobani (Team Leader): As Team Leader, I coordinated team activities and helped maintain communication between the project team, sponsor, and course instructor. I supported project planning by monitoring milestone deadlines, organizing team discussions, and maintaining weekly project logs to document team progress, completed tasks, challenges, and upcoming priorities. I also created the initial application design and user interface mockup using Figma, outlining the system's primary screens and user workflow, including contact importing, campaign selection, consent tracking, review and approval, and data export. In addition, I designed the project's logo and contributed to its visual identity. During implementation, I participated in reviewing project requirements, evaluating application functionality, and testing screen navigation and workflows to identify issues and areas for improvement. My contributions supported the project's overall execution through team leadership, project coordination, initial application design, documentation, and quality assurance.

Future Job Outlook: Interested in entry-level opportunities in business analytics, data analytics, information technology, and AI-driven business solutions, particularly roles that combine technology, business processes, and data-driven decision-making.

LinkedIn: www.linkedin.com/in/saradobani


\-Rachael Oduwole (Project Owner): As Project Owner, I led the effort to translate the sponsor's broad business objective (keeping a 30-year professional network accurate without manual effort) into a clearly scoped, deliverable product. I defined the product vision around two non-negotiable principles: explicit consent before any outreach and human approval before any data change, and used them to guide every scope and design decision. To ensure feasibility, I built a delivery roadmap in the form of a task-level Gantt chart, identified the voice AI integration as the highest-risk component, and sequenced it early to protect the timeline. I evaluated competing technology options against cost, complexity, and the sponsor's existing ecosystem, secured stakeholder approval on the architecture, and traced every business requirement to a planned release. Keeping the end user central, I designed an executive dashboard that gives leadership an at-a-glance view of campaign performance and a complete audit trail. I also introduced in-app guided help so non-technical staff could adopt the tool without formal training. I closed the engagement by resolving integration issues and delivering documentation that positions the sponsor to operate and extend the product independently.

Future Job Outlook: Building on my experience across fintech, travel, transportation, e-commerce, and AI, I aspire to grow as a Technical Product Manager and am open to opportunities across a range of industries.

LinkedIn: www.linkedin.com/in/rachaeloduwole

\- Benjamin Rodriguez (Project Manager): As Project Manager, Benjamin coordinated key project planning and coordination activities throughout the capstone project. He maintained the Jira dashboard, initiated scrum and agile methodologies, and tracked the project schedule. Was responsible for organizing tasks during each sprint, monitor milestone deadlines, and track overall project progress. He also established the team's SharePoint workspace to provide a centralized location for organizing and sharing project documents and resources. On the technical side, Benjamin contributed to developing the application's dashboard and worked on Power Automate workflows, including the export flow responsible for supporting the generation and organization of updated contact data and export files. He also tracked project risks and issues, documented important team decisions, and supported integration testing to identify issues between application components and workflows. Additionally, Benjamin helped lead discussions with the project sponsor to communicate progress, clarify expectations, and gather feedback. His contributions supported project management, application development, workflow automation, and stakeholder communication

Future Job Outlook: Looking forward to being an AI project Manager where I can work on bridging the gap in the workplace between business requirements and technology while utilizing and implementing responsible AI usage and share my knowledge of AI concepts.

LinkedIn: www.linkedin.com/in/benjamin-rodriguez26

\- Kombete Fumey (Project Administrator): As the team member leading backend workflow development, I was responsible for consent-status management, API and service integration, and secure data processing. I designed and documented the AI-assisted consent and verification system, including the consent request templates, a status-driven workflow, a six-stage AI conversation framework, exception-handling processes, and test scenarios based on real issues found in the sponsor's sample data, and I recorded the team's meeting minutes. During implementation, I built the backend in Power Automate and SharePoint, including the contact, campaign, campaign-contact, and audit-log lists, and developed the Request Consent flow with a consent gate that blocks opted-out contacts and records Granted, Declined, Opted Out, or No Response from an email response. I connected the Consent Tracking screen to live SharePoint data, tested the live AI voice verification workflow and resolved the issue that blocked test calls, applied the sponsor's scope decisions (email-only consent, Job Title, US-only phone numbers, and revised consent wording), contributed to the admin audit logging design, and prepared the final presentation and the solution package for hand-off. My contributions supported the project's workflow automation, consent enforcement, integration, testing, and documentation.

Future Job Outlook: Open to entry-level opportunities where my manufacturing experience, data, technology, project management, and AI come together to solve business problems and support data-driven decision-making.

LinkedIn: www.linkedin.com/in/kombete-fumey-bb1b078a

\- Dessalegn Shifraw (Product Owner): I contributed to the technical design and development of the application's core functionality. Directed backend workflow development and worked on integrating external services, including Twilio and the OpenAI API, to support communication and AI-assisted contact verification. I also contributed to designing and developing the Power Apps user interface, helping connect the application's screens and functionality with the underlying workflows. Additionally, managed GitHub repository workflows to support source code organization and version control. I collaborated on the Power Automate export functionality, helping develop and refine the workflows responsible for generating and organizing the final contact data exports. My contributions supported the system's technical architecture, application development, API integration, and workflow automation. 

Future Job Outlook: I am looking to find my next career deeper into the world of IT, whether that be System Administration, Help Desk, or Cloud Engineer. I love IT, and troubleshooting is a passion for me. 

LinkedIn: https://www.linkedin.com/in/dessalegnshifraw/

\- Advisor: Ying Xie ┃ Sponsor: Kishore Bitra





\## Overview

Management Solutions Group maintains a long-standing professional contact database at Microsoft Excel. Because contact information, job roles, communication preferences, and professional relationships change over time, manually validating and maintaining this information is inefficient and difficult to sustain. 



This capstone will deliver a proof-of-concept application that improves the contact-maintenance process through workflow automation and commercially available AI communication services. The system will import sponsor-approved contact data from Excel, allow administrators to select records for a campaign, request consent through email and/or SMS, track each consent decision, and begin an AI-assisted verification conversation only after explicit consent has been granted. 



The solution will retain a human-in-the-loop model. The AI component may collect and summarize updated information, but no data will overwrite the original contact database automatically. Instead, an administrator will review, approve, reject, or retain each proposed change before the system creates an updated Excel export. This design directly supports transparency, ethical AI use, auditability, and respect for communication preferences. 



\## Tech Stack

\- Frontend: PowerApps

\- Backend: Node.js / Express

\- Database: Sharepoint

\- AI/Communications: Twilio, OpenAI API, Azure App Serivce



\## Project Links

\- Project Plan: \[link]

\- Gantt Chart: \[link]

\- Live site: https://github.com/dshifraw2026/contact-verification-system.git

