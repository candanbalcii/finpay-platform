# Architecture Decisions

##  Decision 001:Independent Maven Projects

- Choice: Each microservice has its own Maven project.
- Reason: Services should be independently developed,
  built and deployed.
- Alternative: A single multi-module Maven project.