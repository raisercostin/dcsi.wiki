- Project Manager - decides Methodology, Roles, Team, Procedures, Budgets, Milestones
- Domain Expert (Business Expert)
  - function: WHAT problem, define problems
  - tools:
    - requirements
- Product Owner (Business Analyst) - can listen, interview, understand both domain experts and developers
  - function: WHAT solution, define what constitute a solution
  - tools:
    - requirements - what, a possible contradictory list of requests/requirements, defines what characteristics a solution should have
    - specification - how, high level

     | Domain Functionality   |

--------------------------------------

     | Software Functionality |

- a Business Analyst(is a termen from old methodologies) analyse requirements and propose a non technical solution (for the intended business/domain functions) as specification (UI, UX, functionality) - functional concerns
- Architect - additionally addresses the NON-Functional concerns:
  - concerns
    - scalability
    - security
    - flexibility
    - release lifecycle
    - module separation/microservices
    - integration constraints
    - infrastructure constraints
  - tools - open tools, procedures, template documents, no vendor lock-in, C4 model: context, container, components, class
    - describe context(personas,external systems/containers), containers(communication channels: ports, api, protocols), components(responsibilities)
    - principles: encapsulation, low coupling
- Developer - 
  - function: HOW, constructs solution
