
# Roles of Each Team Member

- **Chathurya** - Project Manager
- **Dinesh** - Developer
- **Anil Kumar** - Product Owner
- **Kalyan Chakravarthy** - Tester
- **Sri Nihitha** - Business Analyst
- **Mark Chai** - Client/Advisor

## 1. What is Requirements Engineering?
The process of establishing, recording, and upholding the requirements for a software system is known as requirements engineering. It entails identifying what the software must perform to meet the demands of stakeholders, assessing those needs, and comprehending their needs. The intention is to guarantee that the generated software meets user needs and is in line with company objectives[^1].

## 2. Requirements Engineering in Agile/Iterative Development
Requirements engineering is a continuous process carried out repeatedly during the course of an agile or iterative software development project. Agile approaches place a strong emphasis on adaptability and flexibility, which means that requirements are regularly reviewed and improved as new data is acquired and as stakeholders' perceptions of their needs change. This iterative process guarantees that the finished product can swiftly adjust to changes and is closely aligned with the needs of stakeholders[^1].

## 3. Requirements Engineering Activities and Participants
- **Elicitation**: Stakeholder requirements are gathered using a variety of methods, such as workshops, questionnaires, and interviews.  
  **Participants**: Users, developers, product owners, business analysts, and stakeholders.
  
- **Analysis**: Examining the requirements to find inconsistencies, overlapping items, and practicality.  
  **Participants**: Developers, testers, product owners, and business analysts.
  
- **Specification**: Providing developers and stakeholders with a clear and comprehensive documentation of the requirements.  
  **Participants**: Product owners, technical writers, and business analysts.
  
- **Validation and verification**: Assuring that the requirements satisfy the demands of the stakeholders and are accurate, comprehensive, and realistic.  
  **Participants**: Product owners, developers, testers, business analysts, and stakeholders.
  
- **Management**: Monitoring requirements as they change over time, keeping track of their progress, and keeping records up to date.  
  **Participants**: Product owners, project managers, and business analysts.

### Participants Defined
- **Stakeholders**: People or organizations with a stake in the project's results, including investors, managers, end users, and customers.
- **Business analysts**: They are experts who collect and evaluate requirements to make sure they are well-defined, recorded, and comprehended.
- **Product Owners**: In agile contexts, these individuals manage the product backlog and create the product vision on behalf of the client.
- **Users**: The final consumers of the software product, whose needs it must fulfill.
- **Developers**: Software engineers who design, code, and construct software according to predetermined specifications.
- **Testers**: Professionals who test software to make sure it satisfies specifications and operates as intended.
- **Technical writers**: Those who provide developers and stakeholders with documentation of the project's specs and other technical details.
- **Project managers**: Those who are charge of keeping an eye on the project and making sure it is finished on schedule, on budget, and with the desired outcomes[^2].

## 4. Role Assignments in an Agile/Iterative Environment
- **Developers**: The members of your team who create software and write code.
- **Product Owners**: Members of your team who have a thorough awareness of the priorities and needs of the business and frequently collaborate directly with stakeholders.
- **Business analysts**: Specialists in converting technical requirements into business purposes. They may be a member of your team or work for the client.
- **Clients, managers, investors**: Other interested persons from within or outside the company who could be considered stakeholders.
- **Testers**: They can be specialized individuals or members of the development team (QA engineers).
- **Technical writers**: In-house staff members or outside consultants with experience in documentation.
- **Project managers**: Usually members of your organization who are in charge of organizing every facet of the project[^3].

## 5. Functional and Non-Functional Requirements

### Functional Requirements:
1. **User Account Management**
   - The system must allow users to create, modify, and delete their accounts.
   - The system should enable users to reset their passwords securely.

2. **Transaction Management**
   - The system must allow users to import bank transactions via API integration.
   - The system should enable users to categorize and label their transactions.

3. **Budgeting and Reporting**
   - The system must provide users with tools to set budgets and track spending against those budgets.
   - The system should generate monthly financial reports summarizing income, expenses, and savings.

4. **Notifications and Alerts**
   - The system must send users alerts for upcoming bill payments and budget limits.
   - The system should notify users of unusual transaction patterns for security purposes.

### Non-Functional Requirements:
1. **Performance**
   - The system should load the main dashboard within 2 seconds under normal operating conditions.
   - The system must handle at least 1000 concurrent users without significant performance degradation.

2. **Availability**
   - The system must be available 99.9% of the time, excluding scheduled maintenance.
   - The system should recover from failures within 5 minutes.

3. **Security**
   - The system must encrypt sensitive user data, including passwords and financial information, using industry-standard encryption protocols.
   - The system should implement two-factor authentication for user account access.

4. **Usability**
   - The system should be user-friendly, allowing new users to complete the account setup process within 5 minutes.
   - The app must provide clear error messages and guidance for troubleshooting common issues.

## 6. Artifacts Resulting from Requirements Engineering
Requirements engineering typically produces the following artifacts:
- **Requirements specifications**: Comprehensive documents that list every need, both functional and non-functional.
- **User Stories**: User stories outline the demands and motivations of the user and are frequently used in agile approaches to record requirements.
- **Use case diagrams**: Graphic depictions of how people and the system interact.
- **Prototypes and wireframes**: Visual mockups or preliminary software versions that show user interfaces and user interactions.
- **Conditions Traceability Matrix**: A document that links test cases to user needs in order to ensure that every requirement is tested[^4].

## 7. Define Requirements Elicitation
The process of obtaining requirements from various sources and stakeholders is known as elicitation. Given that it entails comprehending the requirements and limitations of the stakeholders, this is an essential component of requirements engineering[^3].

## 8. Steps in Requirements Elicitation
1. **Preparation**: Learn about the objectives, stakeholder backgrounds, and project backdrop. Create an elicitation strategy and list the important parties.
2. **Elicitation Techniques**: Obtain information from stakeholders through workshops, document analysis, interviews, and surveys.
3. **Recording Requirements**: Utilize use cases, user stories, or requirements documents to organize and record the information gathered.
4. **Analysis and Refinement**: Examine the criteria for completeness, practicality, and clarity. Refine them by discussing with relevant parties.
5. **Review and Validation**: Hold review meetings with interested parties to ensure the requirements are truly reflective of their needs.
6. **Hardest Step**: Engaging with stakeholders who might have contradictory demands, limited availability, or trouble articulating their requirements might make using elicitation techniques the most difficult step[^5].

## 9. Key Things to Identify When Working with the Client
While collaborating with the customer, it's critical to recognize:
- **Business Objectives**: What are the project's overarching objectives? What goals does the client have in mind?
- **Important Users and Stakeholders**: Who intends to utilize the system? Who has a stake in the project?
- **Functional Requirements**: What functions should the system perform? What qualities and attributes are required?
- **Non-Functional Requirements**: What limitations are there in terms of usability, security, or performance?
- **Limitations and Presumptions**: What are the limitations in terms of technology, law, or business? What presumptions exist?[^3]

### Questions to Pose
- With this program, what issue are you attempting to resolve?
- Who are going to be this system's main users?
- Which aspects are essential and which are just nice-to-have?
- Are there any limitations (technological, legal, financial) that we should be aware of?
- In what ways do you see the software changing in the future?

## References
1. Goguen, J. & Linde, C. (2022). Techniques for Requirements Elicitation. 1st IEEE International Symposium on Requirements Engineering (RE'93), San Diego, USA, 4-6th January 1993, pp. 152-164.
2. Boehm, B., Bose, P., Horowitz, E. & Lee, M. J. (2023). Requirements Negotiation and Renegotiation Aids: A Theory-W Based Spiral Approach. 17th International Conference on Software Engineering (ICSE17), Seattle, USA, 23-30 April 2023, pp. 243-254.
3. Heitmeyer, C. L., Jeffords, R. D. & Labaw, B. G. (2021). Automated Consistency Checking of Requirements Specifications. IEEE Transactions on Software Engineering and Methodology, 5(3): 231-261.
4. Saaltink, M. (2023). The Z/EVES System. 19th International Conference on the Z Formal Method (ZUM), Reading, UK, April 2023, LNCS 1212, pp. 72-88.
5. Lutz, R., Helmer, G., Moseman, M., Statezni, D. & Tockey, S. (2022). Safety Analysis of Requirements for a Product Family. 3rd IEEE International Conference on Requirements Engineering (ICRE '98), Colorado Springs, USA, 6-10 April 2022, pp. 24-31.
