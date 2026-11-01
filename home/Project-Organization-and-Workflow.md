## 1. Team Structure
The project is executed by Squad Falco in the System Administration course. To ensure agility, high-throughput delivery, and accountability, team members operate with primary domain focuses while maintaining cross-functional collaboration:
* Frontend Focus: Client packaging, Nginx integration, SPA routing, and browser validation.
* Backend Focus: Clean Architecture execution, database repositories, API controllers, and MQTT message routing.
* Infrastructure and Operations Focus: Terraform automation, Kubernetes administration, CI/CD pipelines, and observability instrumentation.

## 2. Visual Management with Kanban
Work execution is tracked through an interactive Kanban board hosted on GitLab Issue Boards and Microsoft Planner, ensuring transparent progress tracking and immediate identification of operational bottlenecks.

### Workflow Stages (Kanban Columns)
* Backlog: User stories, technical spikes, and infrastructure tasks awaiting prioritization according to the course roadmap.
* To Do: Actionable work items selected for the active iteration, equipped with clear acceptance criteria and ownership assignments.
* In Progress: Work items undergoing active implementation. A strict Work In Progress (WIP) limit is observed to prevent multitasking and context switching.
* Review & Verification: Completed tasks with open Merge Requests undergoing automated CI pipeline execution and mandatory peer review.
* Done: Changes merged into the main branch with passing CI checks, verified staging health, and updated documentation.

### Card Governance Policies
* Every card must contain a concise problem statement, measurable acceptance criteria, subsystem labels (backend, frontend, infra), and an assigned owner.
* No card may transition to Done without green CI validation pipelines and explicit peer review approval.

## 3. Development Model and Git Branching Strategy
* Multi-Repository Isolation: The project maintains three independent repositories on GitLab (backend, frontend, infrastructure) to ensure distinct release cadences, isolated test suites, and clean commit histories.
* Branching Workflow:
  - Main Branch: Represents stable, production-ready code. Direct commits to main are strictly prohibited.
  - Feature Branches (feature/task-name): Short-lived branches created to implement specific tasks, kept synchronized with main.
* Semantic Commits Convention: Team members follow the Conventional Commits standard (prefixes such as feat, fix, chore, ci, docs, and refactor) to produce self-documenting git histories.
* Automated Integration Gate: Before merging any branch, GitLab CI must execute and pass all verification, build, and test stages without exceptions.
