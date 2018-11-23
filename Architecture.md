
# Overview

See https://dev.to/janux_de/building-a-greenfield-hospital-information-system-with-java-spring-boot-apache-wicket-and-gradle-4np1

# Architectural goals
## Simplicity
- Accept cognitive limitations by humans in general.
- Simple = not interleaved

## Correctness
- As the system deals with the health care of people, the "good enough" standard means that either something works as intended or doesn't work at all.
- Especially those components which deal with the medical records and prescriptions.

## Evolveablity
It has to be possible to change the behavior of the system according to changing business rules and requirements.

# References

- https://speakerdeck.com/axelfontaine/majestic-modular-monoliths
- https://en.wikipedia.org/wiki/Unix_philosophy#Eric_Raymond%E2%80%99s_17_Unix_Rules
- http://olivergierke.de/2013/01/whoops-where-did-my-architecture-go/
- [Building better monoliths – Implementing modulithic applications with Spring by Oliver Gierke](https://www.youtube.com/watch?v=0Sw4EthrT9E)
