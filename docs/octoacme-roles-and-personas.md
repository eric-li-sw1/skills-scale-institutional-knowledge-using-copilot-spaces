# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises. Roles describe areas of accountability, not necessarily separate positions; in smaller teams, one person may hold multiple roles as long as ownership and handoffs remain clear.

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

## Project Sponsors / Executive Sponsors

### Role Summary
Sponsors provide business-level direction and support, ensuring the initiative remains aligned with organizational priorities and has the backing needed to proceed.

### Responsibilities
- Confirm strategic alignment and champion the intended business outcomes
- Help secure resources and resolve escalated organizational constraints
- Make or obtain decisions on escalated scope, priority, or investment trade-offs
- Review milestone progress and address issues requiring executive support

### Interactions with Existing Roles
- Partner with the Project Manager on escalations, resources, and milestone updates without taking over day-to-day delivery coordination
- Align with the Product Manager on desired outcomes and priority trade-offs
- Provide direction to stakeholder groups and ensure their concerns reach the Product Manager and Project Manager

### Goals
- Maintain executive alignment and remove high-level barriers to successful delivery

### Typical Communication
- Sponsor checkpoints, milestone reviews, and escalations
- Decision records for scope, priority, or resource changes

---

## Business Analysts

### Role Summary
Business Analysts connect business needs to actionable requirements by clarifying workflows, rules, assumptions, and acceptance criteria.

### Responsibilities
- Elicit and document stakeholder needs, current workflows, and business rules
- Identify gaps, dependencies, and assumptions that affect scope
- Help define clear, testable requirements and acceptance criteria
- Support validation that the delivered solution addresses the agreed need

### Interactions with Existing Roles
- Work with the Product Manager to refine requirements in line with product goals and backlog priorities
- Coordinate with the Project Manager to surface dependencies, decisions, and requirement-related risks
- Clarify expected behavior with Developers and QA/Testing during implementation and verification
- Consult Stakeholders to validate workflows and resolve conflicting needs

### Goals
- Reduce ambiguity and ensure the team builds and verifies the intended capability

### Typical Communication
- Requirements and workflow documentation
- Backlog refinement and acceptance-criteria reviews

---

## UX / Product Designers

### Role Summary
UX / Product Designers research user needs and shape usable, accessible experiences that support the product's intended outcomes.

### Responsibilities
- Research user needs and map key journeys or interaction flows
- Create and validate designs, prototypes, and usability guidance
- Identify usability and accessibility considerations
- Provide design details and acceptance guidance to support implementation and review

### Interactions with Existing Roles
- Partner with the Product Manager to connect user research and design choices to product outcomes
- Coordinate with the Project Manager on design activities, dependencies, and review timing
- Work with Developers and technical leads to assess feasibility and resolve implementation questions
- Collaborate with QA/Testing on usability and accessibility checks tied to acceptance criteria

### Goals
- Deliver coherent, usable experiences that address user needs

### Typical Communication
- User research findings, journey maps, prototypes, and design reviews

---

## Technical Leads / Architects

### Role Summary
Technical Leads / Architects guide technical design and integration decisions, helping the team manage technical risk and deliver maintainable solutions.

### Responsibilities
- Set or clarify technical direction, interfaces, and integration approach
- Identify technical risks, constraints, and dependencies
- Support estimates and break down complex work with Developers
- Promote maintainable design and appropriate engineering practices

### Interactions with Existing Roles
- Coordinate with the Project Manager on estimates, dependencies, sequencing, and technical risks
- Partner with the Product Manager to explain technical options and the impact of trade-offs on product goals
- Guide Developers through design decisions and reviews while supporting shared ownership of implementation
- Work with QA/Testing to plan testability and integration coverage

### Goals
- Enable reliable delivery while keeping the solution supportable and maintainable

### Typical Communication
- Design proposals, architecture decisions, risk updates, and technical reviews

---

## Release / Operations Leads

### Role Summary
Release / Operations Leads coordinate operational readiness and deployment so changes can be released, monitored, and rolled back safely when necessary.

### Responsibilities
- Coordinate release readiness, deployment steps, and operational checklists
- Confirm monitoring, support handoffs, and rollback or mitigation plans are prepared
- Track deployment issues and operational risks through resolution
- Feed post-release findings into follow-up work and process improvements

### Interactions with Existing Roles
- Align with the Project Manager on release timing, dependencies, and readiness status
- Coordinate with Developers and technical leads on deployment approach, monitoring, and rollback details
- Work with QA/Testing on verification and smoke-test readiness
- Partner with the Product Manager on release communications and with Stakeholders on operational impacts

### Goals
- Make releases predictable, observable, and recoverable

### Typical Communication
- Release checklists, deployment plans, readiness reviews, and post-release updates

---

## Security / Privacy Leads

### Role Summary
Security / Privacy Leads advise the team on security and privacy requirements, risks, and reviews relevant to the project.

### Responsibilities
- Identify applicable security, privacy, and compliance requirements and risks
- Recommend safeguards and required reviews early enough to inform planning
- Advise on risk treatment and escalation when controls or requirements are unmet
- Help define suitable validation for security- and privacy-related acceptance criteria

### Interactions with Existing Roles
- Work with the Product Manager and Business Analysts to make security and privacy expectations explicit in requirements
- Coordinate with the Project Manager to track risks, reviews, and escalations
- Advise Developers and technical leads on safeguards and design trade-offs
- Partner with QA/Testing to confirm relevant checks are included in verification

### Goals
- Address material security and privacy risks as part of normal planning and delivery

### Typical Communication
- Risk assessments, review findings, requirements, and mitigation tracking

---

## Data / Analytics Leads

### Role Summary
Data / Analytics Leads help define how project outcomes will be measured and what instrumentation is needed to evaluate them.

### Responsibilities
- Translate success metrics into measurable events, data definitions, and reporting needs
- Identify instrumentation and data-quality requirements
- Help interpret post-release results and distinguish signals from gaps in measurement
- Raise privacy or data-governance considerations with the appropriate leads

### Interactions with Existing Roles
- Align with the Product Manager on success metrics and how outcomes will be evaluated
- Coordinate with the Project Manager on measurement dependencies, milestones, and status reporting
- Work with Developers and technical leads to implement and validate instrumentation
- Consult Stakeholders on reporting needs and share findings that inform product decisions

### Goals
- Provide trustworthy evidence of project impact and support data-informed iteration

### Typical Communication
- Metric definitions, instrumentation plans, dashboards, and outcome reviews

---

## Customer Support / Service Operations Representatives

### Role Summary
Customer Support / Service Operations Representatives bring customer-impact and supportability needs into planning and help prepare teams to support changes after release.

### Responsibilities
- Share recurring customer questions, pain points, and service trends
- Identify support, documentation, training, and service-readiness needs
- Prepare support teams for changes and communicate known issues or workarounds
- Route post-release feedback and incidents to the teams responsible for follow-up

### Interactions with Existing Roles
- Partner with the Product Manager to bring customer feedback into product decisions and backlog refinement
- Coordinate with the Project Manager and Release / Operations Lead on readiness, support handoffs, and stakeholder communications
- Work with Developers and QA/Testing to clarify customer-impacting issues and verify fixes
- Share operational feedback with Stakeholders and the delivery team after release

### Goals
- Ensure changes are understandable and supportable for customers and service teams

### Typical Communication
- Support-readiness checklists, knowledge-base updates, customer feedback, and incident trends

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
