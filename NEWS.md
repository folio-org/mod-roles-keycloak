## Version `v4.1.0` (IN PROGRESS)
* Improve cleanup of keycloak records upon role removal (MODROLESKC-384)
* Fix race condition that could leave default loadable-role permissions without assigned capabilities during tenant initialization (MODROLESKC-347)
* Delete the Log4j configuration so the logging settings are automatically inherited from `folio-spring-base`. (EUREKA-889)
* Upgrade dependencies for Kafka 4.2 compatibility in mod-roles-keycloak (MODROLESKC-411)
* Add `dedup` query parameter and `direct` flag for `GET /roles/{id}/capabilities`, add performance indexes (MODROLESKC-408)
* Migrate duplicate capability/capability-set `modperms_circulation_requests_queue_reorder_collection.execute` to `.create` after permission mapping change (MODROLESKC-416)
* Enforce Role Name Character Constraint on Internal Write Paths (MODROLESKC-418)
* Enforce '/' character constraint on role names via API validation (MODROLESKC-413)
* Fix lost nested capabilities during event reprocessing (MODROLESKC-424)
* Add batch API to query effective capability-set names for users (MODROLESKC-427)
  - `POST /users/capability-sets/query` accepts 1-500 `userIds` and optional exact-name `capabilitySetNames`; returns direct and role-inherited sets.
* Async entitlement processing feedback loop for capability events (MODROLESKC-361)
* Incorrect "totalRecords" value in "GET /roles/users?query=..." API response (MODROLESKC-409)
* Serialize loadable-role capability assignments to prevent concurrent entitlement from losing system-user permissions (MODROLESKC-414)
* Add marker-table-based Kafka tenant filtering for mixed-version deployments (MODROLESKC-438)
* Add DeployConfig.json to mod-roles-keycloak (ADR-0013 Configuration Management) (MODROLESKC-433)
* Enable gzip compression for JSON responses
* Load capability endpoints and capability-set capabilities in batches to speed up role capability lists (MODROLESKC-441)
* Handle brief connectivity interruptions during Postgres reboots (EUREKA-935)

## Version `v4.0.0` (16.04.2025)
* Added endpoint to create or update default roles via REST API (MODROLESKC-301)
* Introduce configuration for FSSP (APPPOCTOOL-59)
* Provide "Data Import" role with permission for central tenant record update through data import (MODROLESKC-304)
* Fix missing permission for loadable role, fix duplicated capabilities by permission name (MODROLESKC-313)
* Implement replacement for dummy capabilities (MODROLESKC-306)
* BE permission is not properly converted to capabilities after migration to Eureka (MODROLESKC-323)
* Ability to view Authorization roles and policies (MODROLESKC-314)
* Add integration test for replace cross-module dummy capabilities (MODROLESKC-305)
* Fix corrupted capabilities during Kafka event processing (MODROLESKC-316)
* Add fetchRoles config parameter for policies to fetch keycloak roles (MODROLESKC-325)
* Use SECURE_STORE_ENV, not ENV, for secure store key (MODROLESKC-326)
* Role with null description becomes invalid (MODROLESKC-308)
* Improve loadable role capability assignment logic (MODROLESKC-315)
* Add automatic capability duplicate removal during tenant initialization (MODROLESKC-343)
* Implement retry logic for calls to keycloak (MODROLESKC-340)
* Disallow transitioning role type to/from DEFAULT (MODROLESKC-338)
* Remove keycloak-admin-client version and add applications-poc-tools version management (KEYCLOAK-73)
* Implement migration error logging with detailed root cause tracking and rollback support (MODROLESKC-342)
* Register JacksonProvider in ResteasyClient Keycloak for TLS connections (KEYCLOAK-90)
* Enhance DB migration error detection in Kafka Event handling (MODROLESKC-354)
* Optimization SQL for `/permissions/users/{id}`, local cache added (MODROLESKC-333)
* UI permissions are not assigned to the system user of mod-data-export-spring (MODROLESKC-350)
* Implement Kafka listener suspension during tenant initialization (MODROLESKC-355)
* Use GitHub Workflows for Maven (MODROLESKC-366)
* Fix IndexOutOfBoundsException in capability deduplication (EUREKA-866)
* Upgrade module to SpringBoot4.0 and Spring7.0 (MODROLESKC-335)
* Fix NPE during dummyCapability processing (EUREKA-866)
* Replace global Kafka listener suspension with Liquibase migration lock detection in capability event processing (MODROLESKC-386)
* Add "Linked Data Administrator" reference-data role (MODROLESKC-389)
* Import job cancel permission renamed to stop (MODLD-1035)

## Version `v3.0.0` (14.03.2025)
* Error with roles migration (MODROLESKC-282)
* Create dummy capabilities / capability sets (MODROLESKC-270)
* PUT /roles/users API calls fail when called in quick succession (MODROLESKC-276)
* Upgrade Java to version 21 (MODROLESKC-277)
* Dummy Capability storage (MODROLESKC-267)
* Inconsistent naming of permissions (MODROLESKC-268)
* Add 'Cataloger - Linked Data Editor' role (MODROLESKC-271)
* Assign corresponding role mgmt capabilites to users as needed during migration to Eureka (MODROLESKC-263)
* Raise keycloak-admin-client to v26.0.4 (KEYCLOAK-25)

## Version `v2.0.0` (01.11.2024)
* Increase keycloak-admin-client to v25.0.6 (KEYCLOAK-24)
* Fix setting role type from payload (MODROLESKC-226)
* Get PermissionData from mapping overrides first during capability set creation (MODUSERSKC-52)
* Create capability set with its permission for UI modules (MODUSERSKC-52)
* Permission replacement support (MODROLESKC-214)

## Version `v1.4.6` (24.09.2024)
* Added dynamic permission mapping (MODROLESKC-210)
* Extend Okapi mapping overrides (MODOKAPFAC-4)
* Implemented api to update roleCapabilities and roleCapabilitySets by name (MODROLESKC-211)
* Fixed overlapping capabilities for mod-agreement (EUREKA-287)
* Cannot enable app-platform-minimal with reference data on a new tenant (EUREKA-338)
* Cannot save a role after unchecking all capability/set checkboxes (UIROLES - 114)
* Make all enum values in endpoints response with upper case as stored in DB (MODROLESKC-216)

## Version `v1.4.5` (30.08.2024)
* Implement async migration (MODROLESKC-207)

## Version `v1.4.4` (15.08.2024)
* Fix liquibase error connected with new source type

## Version `v1.4.3` (14.08.2024)
* Handle application version upgrade in capabilities (MODROLESKC-200)
* Enable docker build in Jenkinsfile
* EPC. Remove old approach and switch to Docker Hub
* Extend the Policy with an additional flag to determine a system-generated entity (MODROLESKC-205)
* Implement upgrade operation for default roles (MODROLESKC-168)
* Use permission utils for capability creation (EUREKA-240)
* Fix(deps): bump the prod-deps group across 1 directory with 12 updates
* Add Source field to Policy entity with migration script by @Saba-Zedginidze-EPAM in #118 (MODROLESKC-202)
* Follow-up changes to main implementation: ignore technical capabilities, safely delete roles (MODROLESKC-168)
* Remove error on update operation (MODROLESKC-206)
* Ensure Keycloak user existence on creation of user-role/user-capability/user-capabilityset relation (MODROLESKC-176)

## Version `v1.4.2` (07.10.2024)
* Upgrade keycloak client to v25.0.1 (KEYCLOAK-11)

---
## Version `v1.4.1` (20.06.2024)
* Clean default roles in Keycloak during the tenant disable with purge=true (MODROLESKC-196)
* Implement upgrade operation for capabilities (MODROLESKC-138)
* Pack application to Docker Image and upload it to ECR (RANCHER-1515)
* Add mapping for invoice.item.cancel (EUREKA-96)
* Fix metadata field names (MODROLESKC-189)
* Raise unit test code coverage (MODROLESKC-138)
* Add mapping for ui-finance.fund-budget.recalculateTotals (EUREKA-174)
* Add mapping for lists.item.export.post (EUREKA-143)
* Clean default roles in Keycloak during the tenant disable with purge=true (MODROLESKC-196)

## Version `v1.4.0` (25.05.2024)
### Changes:
* Update dependencies

## Version `v1.3.1` (07.05.2024)
### Changes:
* Added permission mapping for `invoices.bypass-acquisition-units` (EUREKA-96)
* Capability mapping overrides (MODROLESKC-186)

## Version `v1.3.0` (16.04.2024)
### Changes:
* Added onDelete cascade constraint to role_capability_set with role association (MODROLESKC-157)
* Set updatedBy to the same value as createdBy in migration script (MODROLESKC-8)
* Supported TLS for Keycloak clients (MODROLESKC-160)
* Adjusted `permissions/user/{userid}` endpoint with desiredPermission parameter (MODUSERSKC-29).

## Version `v1.2.0` (26.03.2024)
* Update capabilities instead of skipping (MODROLESKC-171)
* Add folio-permission name to capability-set (MODROLESKC-172)

---
## Version `v1.1.1` (08.03.2024)
### Changes:
* Added default/reference roles (MODROLESKC-7).

---
## Version `v1.1.0` (27.02.2024)
### Changes:
* Added onDelete cascade constraints to role_capability, user_roles, policy_roles associations (MODROLESKC-157).
* Updated mappings-overrides.json and include additional permissions (MODROLESKC-154).
* Fixed loading reference data multiple times (MODROLESKC-150).
