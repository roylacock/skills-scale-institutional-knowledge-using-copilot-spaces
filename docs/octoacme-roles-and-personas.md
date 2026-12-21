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

## Release Managers

### Role Summary
Release Managers coordinate release readiness and ensure that deployments are planned, communicated, and reversible.

### Responsibilities
- Plan deployment windows and coordinate release activities
- Confirm that acceptance criteria, CI, security checks, and smoke tests are complete
- Maintain rollback and mitigation plans
- Coordinate operational handoff and stakeholder announcements
- Escalate release readiness gaps and unresolved production risks

### Goals
- Deploy changes safely and predictably
- Minimize production disruption and recovery time
- Maintain clear, auditable release decisions

### Typical Communication
- Release planning and go/no-go meetings
- Deployment checklists and release notes
- Status updates during deployments and incidents

### Interactions with Existing Roles
- Works with **Project Managers** to maintain the release timeline, track dependencies, and escalate blockers.
- Works with **Product Managers** to confirm scope, communications, and customer impact.
- Works with **Developers** and **Technical Leads** to validate technical readiness and rollback procedures.
- Works with **QA Leads** to confirm test completion and accept unresolved quality risks.
- Coordinates operational readiness with **Stakeholders**, including support and executive sponsors.

---

## QA Leads

### Role Summary
QA Leads define and coordinate the quality strategy used to verify that work meets acceptance criteria and customer expectations.

### Responsibilities
- Define test scope, quality gates, and acceptance criteria
- Coordinate unit, integration, end-to-end, and manual test activities
- Identify and communicate quality risks and defect trends
- Confirm readiness for release and escalate unresolved defects
- Improve test practices and coverage across the team

### Goals
- Increase confidence that delivered features meet requirements
- Identify defects and quality risks early
- Maintain consistent and repeatable quality checks

### Typical Communication
- Test planning and acceptance criteria reviews
- Quality risk reports and defect triage
- Release readiness and sign-off reviews

### Interactions with Existing Roles
- Works with **Product Managers** to clarify customer outcomes, acceptance criteria, and priority.
- Works with **Project Managers** to surface quality dependencies and risks in delivery plans.
- Works with **Developers** to define testability, review defects, and plan fixes.
- Works with **Technical Leads** to align test coverage with architecture and integration risks.
- Works with **Release Managers** to confirm quality gates and report unresolved release risks.

---

## Technical Leads

### Role Summary
Technical Leads provide technical direction and help the delivery team make implementation, architecture, and risk decisions.

### Responsibilities
- Establish technical approaches and implementation standards
- Resolve design trade-offs and technical dependencies
- Identify architecture, scalability, and maintainability risks
- Coordinate technical planning and code review priorities
- Support developers in removing technical blockers

### Goals
- Deliver reliable, maintainable solutions
- Make technical decisions visible and consistent
- Reduce delivery risk from dependencies and integration issues

### Typical Communication
- Technical design reviews and architecture discussions
- Implementation planning and dependency reviews
- Code review and engineering risk updates

### Interactions with Existing Roles
- Works with **Developers** to guide implementation and technical practices.
- Works with **Product Managers** to explain technical trade-offs and validate feasible solutions.
- Works with **Project Managers** to expose technical dependencies, estimates, and delivery risks.
- Works with **QA Leads** to align test coverage with technical and integration risks.
- Works with **Security Leads** to ensure architecture and implementation address security requirements.

---

## Security Leads

### Role Summary
Security Leads ensure that project plans and delivered solutions address security requirements, risks, and incident readiness.

### Responsibilities
- Define applicable security requirements and risk criteria
- Review security findings, exceptions, and remediation plans
- Coordinate threat modeling and security testing
- Support incident readiness and escalation
- Track unresolved security risks through delivery and release

### Goals
- Reduce security exposure across project delivery
- Ensure security risks have clear owners and remediation plans
- Maintain consistent compliance and incident practices

### Typical Communication
- Security design reviews and risk assessments
- Vulnerability triage and remediation updates
- Incident and exception escalations

### Interactions with Existing Roles
- Works with **Technical Leads** and **Developers** to embed security requirements and review remediations.
- Works with **QA Leads** to coordinate security testing and confirm evidence of validation.
- Works with **Project Managers** to track security risks, dependencies, and escalation needs.
- Works with **Release Managers** to confirm security gates and approve exceptions before release.
- Provides risk guidance to **Product Managers** and **Stakeholders** when security work affects scope or priorities.

---

## Executive Sponsors

### Role Summary
Executive Sponsors provide organizational authority, strategic alignment, and support for decisions that affect scope, funding, or delivery risk.

### Responsibilities
- Approve major scope, funding, and milestone decisions
- Resolve sponsor-level organizational blockers
- Reinforce strategic priorities and success measures
- Support risk acceptance or escalation where business authority is required
- Receive concise updates on outcomes, risks, and decisions

### Goals
- Keep delivery aligned with business strategy
- Accelerate resolution of high-impact organizational blockers
- Enable accountable decisions at the appropriate level

### Typical Communication
- Executive milestone and stakeholder reviews
- Sponsor-level risk and decision briefings
- Quarterly or monthly outcome updates

### Interactions with Existing Roles
- Works with **Project Managers** to review status, decisions, dependencies, and escalations.
- Works with **Product Managers** to align scope and success measures with business priorities.
- Uses input from **Technical Leads**, **QA Leads**, **Security Leads**, and **Release Managers** when decisions require delivery, quality, security, or release context.

---

## Customer and Support Representatives

### Role Summary
Customer and Support Representatives represent user needs and operational experience throughout planning, delivery, release, and feedback cycles.

### Responsibilities
- Communicate customer pain points and common support patterns
- Validate usability, documentation, and operational readiness
- Review release communications and support enablement
- Channel feedback from users and support teams back to the project
- Help identify adoption, training, and post-release risks

### Goals
- Improve customer value and usability
- Reduce avoidable support demand and operational friction
- Strengthen feedback loops after release

### Typical Communication
- Customer and support feedback reviews
- Release readiness and communications planning
- Post-release reviews and issue triage

### Interactions with Existing Roles
- Works with **Product Managers** to prioritize customer outcomes and communicate validated feedback.
- Works with **Project Managers** to highlight adoption, support, and operational dependencies.
- Works with **Developers** and **Technical Leads** to clarify real-world usage and troubleshooting needs.
- Works with **QA Leads** to validate acceptance scenarios and operational edge cases.
- Works with **Release Managers** to prepare support, documentation, rollout, and escalation plans.
- Reports customer-impact patterns to **Executive Sponsors** when escalation or prioritization is needed.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

