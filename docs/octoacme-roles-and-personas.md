# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Release Managers / Delivery Leads

### Role Summary
Release Managers coordinate the readiness and rollout of project changes, ensuring that deployment, verification, and communications are planned across the teams involved.

### Responsibilities
- Coordinate release schedules, dependencies, and readiness criteria
- Confirm acceptance criteria, CI, security scans, smoke tests, and rollback plans are addressed
- Coordinate deployment and post-deployment verification with the delivery team
- Communicate release status, risks, and mitigation plans to stakeholders

### Goals
- Deliver predictable releases with minimal disruption
- Make release readiness and ownership visible
- Ensure teams can respond quickly if a rollout fails

### Typical Communication
- Release plans and readiness checklists
- Deployment coordination with Developers and QA / Test Leads
- Status updates to Project Managers and stakeholder groups

### Interactions with Existing Roles
- Aligns with Project Managers on milestones, dependencies, and delivery status
- Coordinates with Developers and QA / Test Leads on readiness, deployment, and verification
- Partners with Security Leads on security gates and with Customer Success / Support Leads on customer-facing release communications

---

## UX / Design Leads

### Role Summary
UX / Design Leads shape product experiences by translating customer needs and product goals into usable flows, prototypes, and design guidance.

### Responsibilities
- Research user needs and define experience goals
- Create and maintain user flows, prototypes, and design specifications
- Validate designs with users and incorporate feedback
- Identify accessibility and usability considerations

### Goals
- Deliver intuitive, accessible experiences that meet customer needs
- Reduce uncertainty about user workflows before implementation
- Keep product decisions grounded in user evidence

### Typical Communication
- Design reviews and prototype walkthroughs
- User research findings and experience specifications
- Collaboration with product and engineering during refinement

### Interactions with Existing Roles
- Works with Product Managers to connect user needs, outcomes, and priorities
- Partners with Developers to assess feasibility and clarify implementation details
- Coordinates with QA / Test Leads to make usability and accessibility expectations testable
- Shares user research with Project Managers to inform planning and identify risks

---

## QA / Test Leads

### Role Summary
QA / Test Leads guide the team's quality strategy and provide evidence that delivered work meets acceptance criteria and is ready for release.

### Responsibilities
- Define test approaches and coverage for project risks and critical flows
- Coordinate manual, automated, integration, and smoke testing as appropriate
- Track defects and work with the team to verify fixes
- Report test results, quality risks, and release readiness

### Goals
- Find important defects early and reduce avoidable regressions
- Provide clear evidence of acceptance criteria coverage
- Help teams make informed quality and release decisions

### Typical Communication
- Test plans, test results, and defect reports
- Refinement discussions about testability and acceptance criteria
- Readiness updates with Developers, Project Managers, and Release Managers

### Interactions with Existing Roles
- Works with Developers to improve testability, resolve defects, and maintain automated tests
- Partners with Product Managers to clarify acceptance criteria and expected behavior
- Keeps Project Managers informed of quality risks and dependencies
- Provides Release Managers with test evidence and readiness recommendations

---

## Security Leads

### Role Summary
Security Leads help teams identify and manage security risks throughout planning, implementation, and release.

### Responsibilities
- Identify security requirements, threats, and relevant compliance needs
- Advise on secure design and implementation practices
- Review security scan findings and coordinate remediation
- Support incident readiness and escalation to the security response process

### Goals
- Reduce security risks before changes reach production
- Make security responsibilities and required checks clear
- Enable secure delivery without delaying risk identification

### Typical Communication
- Threat assessments and security requirements
- Security review findings and remediation tracking
- Coordination with Developers and Release Managers on security gates

### Interactions with Existing Roles
- Works with Product Managers to include security needs in scope and acceptance criteria
- Advises Developers on secure implementation and remediation
- Coordinates with Project Managers to surface security risks and dependencies
- Partners with Release Managers to confirm required security checks are complete

---

## Data / Analytics Leads

### Role Summary
Data / Analytics Leads define how project outcomes will be measured and provide reliable analysis to help teams understand impact.

### Responsibilities
- Define measurement plans, metric definitions, and data requirements
- Establish or coordinate dashboards and instrumentation
- Analyze results and communicate limitations or notable trends
- Help teams use evidence to evaluate outcomes and guide iteration

### Goals
- Make success criteria measurable and understood
- Provide timely, trustworthy evidence of product impact
- Support data-informed prioritization and continuous improvement

### Typical Communication
- Metric definitions and measurement plans
- Dashboards, analysis, and outcome reviews
- Recommendations shared during planning and retrospectives

### Interactions with Existing Roles
- Works with Product Managers to define success metrics and evaluate product outcomes
- Coordinates with Developers on instrumentation and data quality
- Helps Project Managers use delivery and outcome signals in status reporting
- Shares findings with stakeholders to inform decisions and follow-up work

---

## Customer Success / Support Leads

### Role Summary
Customer Success / Support Leads represent customer-facing operational needs and prepare support teams to help customers use delivered changes.

### Responsibilities
- Share customer feedback, recurring issues, and adoption risks with the project team
- Identify support, documentation, and service-readiness requirements
- Prepare support teams for releases, including known issues and escalation guidance
- Monitor post-release feedback and route issues to the appropriate owners

### Goals
- Help customers adopt changes successfully
- Reduce avoidable support friction during and after releases
- Ensure customer feedback informs future improvements

### Typical Communication
- Customer feedback summaries and support readiness materials
- Release briefings and known-issue updates
- Post-release issue and adoption feedback

### Interactions with Existing Roles
- Shares customer needs and feedback with Product Managers to inform priorities
- Coordinates with Project Managers on stakeholder communication and readiness dependencies
- Works with Release Managers on timing, support plans, and customer-facing release information
- Routes product issues to Developers and QA / Test Leads with relevant customer context

---

## Change / Enablement Leads

### Role Summary
Change / Enablement Leads plan the communication, training, and operational support needed for people and teams to adopt project changes.

### Responsibilities
- Assess who is affected by a change and what support they will need
- Develop training, enablement materials, and adoption plans
- Coordinate stakeholder communications and rollout support
- Gather adoption feedback and identify follow-up needs

### Goals
- Help affected stakeholders understand and adopt changes
- Reduce disruption caused by process or product changes
- Make adoption needs visible during planning, not only at release

### Typical Communication
- Stakeholder impact and enablement plans
- Training materials and rollout communications
- Adoption feedback and readiness updates

### Interactions with Existing Roles
- Works with Project Managers to align enablement activities with milestones and stakeholder plans
- Partners with Product Managers to communicate product value, behavior changes, and adoption goals
- Coordinates with Release Managers and Customer Success / Support Leads on timing and post-release support
- Shares adoption risks and feedback with the project team for follow-up

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

