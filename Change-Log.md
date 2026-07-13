# MoSKito Change Log / Release notes.

_Please note that there is a [previous version of the ChangeLog here](https://confluence.opensource.anotheria.net/display/MSK/Change+Log)_

## 5.0.0 - 2026-07-13 (Java 17 baseline)

**Breaking changes:**
* Minimum Java version raised from 11 to 17. See https://github.com/anotheria/moskito/pull/307
* Removed the legacy `moskito-springboot` (Spring Boot 1) integration module; use `moskito-springboot2` instead (supports Spring Boot 2/3/4). See https://github.com/anotheria/moskito/pull/305
* Removed the `moskito-ehcache` integration module (it targeted end-of-life Ehcache 2.x). See https://github.com/anotheria/moskito/pull/314
* Moved `RollingOnDemandStatsProducer` from the `moskito-additional-producers` artifact (package `net.anotheria.moskito.extensions.producers`) into `moskito-core` (package `net.anotheria.moskito.core.dynamic`); the `moskito-additional-producers` module has been removed. See https://github.com/anotheria/moskito/pull/315
* `moskito-webui`: replaced `org.json` with gson. The public methods `MultilineChartAO.getAccumulatorsColorsDataJSON()`, `AccumulatorUtility.accumulatorsColorsToJSON()` and `AccumulatedSingleGraphAO.mapColorDataToJSON()` now return gson `JsonArray`/`JsonObject` instead of `org.json.JSONArray`/`JSONObject`. See https://github.com/anotheria/moskito/pull/306

**Security / dependency updates:**
* Spring Boot 3.3.11 → 3.5.16 and Spring Framework / spring-web 6.0.23 → 6.2.19, fixing multiple CVEs (including the June 2026 16-CVE Spring release). See https://github.com/anotheria/moskito/pull/296 and https://github.com/anotheria/moskito/pull/310
* Jersey 3.1.3 → 3.1.12, fixing CVE-2025-12383. See https://github.com/anotheria/moskito/pull/309
* MongoDB: migrated from the legacy `mongodb-driver` 3.x to `mongodb-driver-sync` 5.9.0. See https://github.com/anotheria/moskito/pull/312
* Numerous minor/patch dependency upgrades (logback, commons-lang3, mockito, log4j, gson, rabbitmq, jakarta APIs, …). See https://github.com/anotheria/moskito/pull/297 and https://github.com/anotheria/moskito/pull/313

**Build / tooling:**
* Enabled Dependabot weekly Maven version-update PRs, with ignore rules for the majors MoSKito deliberately holds (Spring 4 / Framework 7, and Jakarta EE 11 / Jersey 4 — security fixes are taken within the current major line). See https://github.com/anotheria/moskito/pull/296 and https://github.com/anotheria/moskito/pull/308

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