# MoSKito Change Log / Release notes.

_Please note that there is a [previous version of the ChangeLog here](https://confluence.opensource.anotheria.net/display/MSK/Change+Log)_

## 4.0.9 - 2026-06-27
* Async support added to all non-deprecated servlet filters, so downstream async endpoints (e.g. SSE) can call request.startAsync() without an IllegalStateException. See https://github.com/anotheria/moskito/pull/294
* Migrated the test suite from JUnit 4 to JUnit 5; parent upgraded to 4.4. See https://github.com/anotheria/moskito/pull/295
* **Important:** This is the release required for MCP support on MoSKito covered paths. 

## 4.0.8 - 2026-05-30
* Update dependency to ano-tags to 4.0.1 in order to update transitive dependency to bean-utils to 1.11.0


## 4.0.7 - 2026-05-30
* Multiple dependency upgrades to fix various github dependency alerts.

## 4.0.6 - 2025-12-26
* support for AutoConfiguration in SpringBoot3 (via springboot2 package, added org.springframework.boot.autoconfigure.AutoConfiguration.imports).
* Small improvements/changes in logging.
* SECURITY_AND_CODE_QUALITY_ANALYSIS - Resource Leak - Process Not Destroyed

## 4.0.5 - FAILED
* Release failed due to errors in pom, ignore.

## 4.0.4 - 2025-04-22
* https://github.com/anotheria/moskito/issues/292

## 4.0.3 - 2024-07-19
* Reactivated spring-boot support and updated to latest springboot version (3.3.2)
* See https://github.com/anotheria/moskito-demo/tree/master/recipes/spring-boot for example on integration

## 4.0.2 - 2024-04-29
* https://github.com/anotheria/moskito/issues/284
* https://github.com/anotheria/moskito/issues/283
* https://github.com/anotheria/moskito/issues/285
* https://github.com/anotheria/moskito/issues/286
* https://github.com/anotheria/moskito/issues/287


## 4.0.1 - 2024-03-04
* Update DistributeMe dependency to remove any dependencies to Java8 libraries.

## 4.0.0 - 2023-12-24 Migration to Java 21

## 3.2.8 - 2023-12-20

* [#272](https://github.com/anotheria/moskito/issues/272) JourneyStarterFilter always overrides
* [#273](https://github.com/anotheria/moskito/issues/273) Single tracing binoculars appear even if the producer is not traceable
* [#275](https://github.com/anotheria/moskito/issues/275) Entity Collection Size Monitoring.



## 3.2.7 - 2023-10-22
* [#271](https://github.com/anotheria/moskito/issues/271) Impossible to update Thresholds/Accumulators in a remote instance with http libraries due to compile time dependency to HttpServletRequest