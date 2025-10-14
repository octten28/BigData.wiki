### Azure DevOps
Azure DevOps is a Microsoft cloud service that provides an integrated DevOps toolchain for planning, developing, delivering, and maintaining software at scale, exposing services for source control, work tracking, CI/CD pipelines, artifact feeds, and test management.

---

### Core services and capabilities
- **Azure Repos** for Git and TFVC source control.  
- **Azure Boards** for work items, backlogs, and Agile planning.  
- **Azure Pipelines** for CI/CD across containers, VMs, and cloud targets.  
- **Azure Artifacts** for package feeds and dependency management.  
- **Azure Test Plans** for manual and exploratory testing.  
These platform capabilities enable teams to automate build, test, and deployment workflows and to track work across roles.

---

### Common roles and responsibilities
- **Developer**: Writes and maintains application code, creates unit tests, and pushes changes to source control.  
- **DevOps Engineer / Azure DevOps Engineer**: Designs and implements CI/CD pipelines, infrastructure-as-code, environment provisioning, monitoring, and automation to enable continuous delivery and operational resilience.  
- **Release Manager / Build Engineer**: Orchestrates pipeline releases, versioning, artifact promotion, and rollback strategies.  
- **QA / Test Engineer**: Designs and executes test plans, automates test suites in pipelines, and verifies releases before production.  
- **Product Owner / Product Manager**: Defines backlog items, priorities, acceptance criteria, and aligns deliverables to business outcomes.  
- **Scrum Master / Agile Coach**: Facilitates Agile ceremonies, removes impediments, and helps the team follow agreed processes.  
- **Project / Program Manager**: Oversees delivery timelines, cross-team coordination, risk management, and stakeholder communication.  
- **Azure DevOps Administrator**: Manages organization and project settings, access control, policies, and integrations.  
- **Architect / Platform Engineer**: Defines system and deployment architecture, security boundaries, and reusable platform components.  
- **Contributor / Team Member**: Performs day-to-day tasks across code, work items, builds, and tests while using Azure DevOps features to collaborate.

---

### How roles map to Azure DevOps features
- **Developers** primarily use Azure Repos and Pipelines for commits and automated builds.  
- **Testers** use Azure Test Plans and Pipelines to run and report tests.  
- **DevOps Engineers** build Pipelines, manage Artifacts, configure environment deployments, and integrate infrastructure-as-code.  
- **Administrators** configure organization-level policies, security groups, and service connections.  
These mappings align role responsibilities to the platform services that enable them.

---

### Quick recommendation
Assign responsibilities so that infrastructure-as-code, pipeline ownership, and environment promotion are owned by the DevOps Engineer or Platform team, while developers own build validation and unit test coverage, and QA owns release verification and test automation to ensure clear accountability across the delivery pipeline.