# Principles

## Simplicity

- [Rewritable software -- lukego](https://github.com/lukego/blog/issues/12)

## Command-query separation

- https://martinfowler.com/bliki/CommandQuerySeparation.html


# Modularization concept

## User interface

The source code in this modules specifies the policies at the hospital. All source code located here should be readable by domain experts.

- Administration
- Registration
- [Doctor's office](doctors-office)
- Pharmacy

## Clinical services
- Patient management
  - Master Patient Index (MPI)
  - Admission
  - Discharge
  - (Transfer)
  - Patient profile
- [Pharmacy](https://github.com/ksch-workflows/ksch-workflows/wiki/pharmacy-module)
- Medical records
  - medical history
  - examinations
  - treatments
- [Ward management](https://github.com/ksch-workflows/ksch-workflows/wiki/ward-management-module)
- Order entry
  - Computerized physician order entry (CPOE)
  - Request things required for patient care, e.g. procedures, imaging, tests
- [Laboratory](https://github.com/ksch-workflows/ksch-workflows/wiki/laboratory-module)

## Administrative services
- [Billing](https://github.com/ksch-workflows/ksch-workflows/wiki/billing-module)
- [Staff](https://github.com/ksch-workflows/ksch-workflows/wiki/staff-module)
- [Reports](https://github.com/ksch-workflows/ksch-workflows/wiki/reports-module)



# Research

- https://en.wikipedia.org/wiki/Unix_philosophy#Eric_Raymond%E2%80%99s_17_Unix_Rules
- http://olivergierke.de/2013/01/whoops-where-did-my-architecture-go/

## Modular monoliths

- [Majestic Modular Monoliths -- Axel Fontaine](https://speakerdeck.com/axelfontaine/majestic-modular-monoliths)
- [Implementing modulithic applications with Spring -- Oliver Gierke](https://www.youtube.com/watch?v=0Sw4EthrT9E)
- [GOTO 2018 • Modular Monoliths • Simon Brown](https://www.youtube.com/watch?v=5OjqD-ow8GE)

## Interesting other projects
- OpenMRS
- https://www.pulsetile.com/



