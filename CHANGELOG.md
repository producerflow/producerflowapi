# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.34] - 2026-12-29

### Added

#### ProducerService

- **`continuing_education_expiration_date` on `Producer`** — date the producer's continuing education expires. Output only, unset when the producer has no date recorded
- **`retired` on `ListAgenciesRequest` and `GetAgencyProducersRequest`** — set it to list only the agencies or producers that are retired or have a retirement in progress

#### AppointmentService

- **`florida_county` on `RequestAppointmentRequest`** — the county a Florida appointment is filed for (`FloridaCounty`). Required for a Florida resident's license: without a single county the call fails with `FAILED_PRECONDITION`. A non-resident's license files `FLORIDA_COUNTY_NONE` unless another is given. Ignored for any other state

#### EventService (`producerflow.event.v2`)

- **`EventDelivery`** — the body of an Events API webhook delivery: `id`, `events` and `checkpoint`
- **Event types and `event_data` are documented** for agencies, producers, licenses and appointments, including the context sent with transfers and retirements

#### Webhooks

- **`producer.ended`** — the producer retired. When an agency retires, the event of each of its producers can arrive days after `agency.ended`

### Changed

#### ProducerService

- **`ListAgencies` and `GetAgencyProducers` no longer return retirements by default.** Agencies and producers that are retired or have a retirement in progress are listed only with `retired` set. `GetAgency` still returns a retired agency
- **`principal.npn` on `NewAgency`** can be empty for a sole proprietor when Producerflow has enabled producers without an NPN for your tenant. It is still required otherwise

#### AppointmentService

- **A termination NIPR rejects returns the appointment to `APPOINTED`**, and `appointment.updated` reports it. Before, it stayed `TERMINATION_REQUESTED` with no event
- **`TerminateAppointment`** fails with `FAILED_PRECONDITION` for a Louisiana appointment that holds more than one line of authority. End its lines one at a time from the portal
- Docs now say that a `REJECTED` or `TERMINATED` appointment can be requested again, and list Delaware and Florida among the states that appoint producers only

#### Webhooks — breaking

- **`agency.retired` is now `agency.ended`**, and its deprecated `change_type` is `Ended` (was `Retired`)

---

## [1.0.33] - 2026-11-30

### Added

#### ProducerService

- **`created_at` on `Producer`** — time the producer was created in Producerflow. Output only
- **`ONBOARDING_STATUS_WITHDRAWN`** — the producer left onboarding before finishing it

#### Webhooks

- **`role` on producer events** — the tenant-defined producer role, sent on create and resync when set, and on update only when it changes. An empty string means it was cleared
- **`reason_note` on `agency.retired`** — what happened, in the user's words, when the reason is `other`
- **`change_type`** on agency, appointment, contact, organization and producer events — deprecated, kept for early consumers; use `event_type`

### Changed

#### EventService (`producerflow.event.v2`) — breaking

- **An event names one resource.** `Event` now carries `resource`, the resource name (for example `"agencies/5b2f8d1c"`), in place of the per-entity identifiers (`agency_id`, `producer_id`, `npn`, `organization`, …), which are removed along with `EventOrganization`. Read the kind of resource from `event_type`, never from the resource name
- **The log returns only events for resources the API can read**
- **`FieldChange.field`** is the snake_case field name on the resource. A `FieldChange` with no value means the value is withheld: read the resource to get it (replaces masked sensitive values)
- **`event_data`** is documented by no event type yet

#### AppointmentService

- **`GetAppointmentFees` and `GetTerminationFees` quote the state filing fee plus the NIPR transaction fee.** A request that isn't filed with NIPR is quoted 0, including a synthetic agency appointment (previously an empty response). `GetTerminationFees` fails with `FAILED_PRECONDITION` when the license has no appointed appointment or no resident license

#### ProducerService

- **`CreateProducerOnboardingURL`** returns `INVALID_ARGUMENT` for an internal agency
- **`SyncAgencyWithNIPR`** returns `FAILED_PRECONDITION` while an earlier sync of the agency is still running

#### Webhooks

- **`agency.retired` `reason`** values are now `closed_business`, `acquired_or_merged`, `new_legal_entity`, `stopped_working_with_us`, `low_production`, `license_or_compliance` and `other` (were `acquired`, `merged`)
- **Appointment `at_risk_reasons`** add `state_appointment_terminated` and `regulatory_action`
- **`npn`** on producer events and `producer_npn` on appointment events can be empty when the producer has none
- **Producer `onboarding_status`** adds `ONBOARDING_STATUS_WITHDRAWN`

---

## [1.0.32] - 2026-11-10

### Added

#### ProducerService

- **`LookupNPNByLicense`** — returns the NPN of every producer and agency NIPR finds holding a state license number (`license_number` + two-letter `state`). Each `LicenseHolder` carries `npn`, `name` and `type` (`TYPE_PRODUCER` or `TYPE_AGENCY`). Free NIPR lookup; `NOT_FOUND` when nobody holds the license in the state
- **`contracts` on `GetAgencyFilesResponse`** — the agency's signed contracts whose PDF is stored in Producerflow: `contract_id`, `name`, `provider` (`ContractProvider`: DocuSign, Adobe Sign, Dropbox Sign, Sertifi, or unspecified when recorded by hand), `sent_date`, `signed_date` and `download_url`
- **`other_documents` on `GetAgencyFilesResponse`** — files uploaded to the agency under "Other documents", most recent first: `document_id`, `name`, `updated_at` and `download_url`

### Changed

#### EventService (`producerflow.event.v2`)

- **The log can now be read 30 days back.** A `checkpoint` older than 30 days is `OUT_OF_RANGE`, and `GetEvent` returns `NOT_FOUND` for events older than 30 days. Replaying an older checkpoint returns events again, so deduplicate on `id`

#### AppointmentService

- **`RequestAppointmentResponse.not_eligible_reasons` deprecated** — never populated: a request that cannot be filed fails with an error, and a later NIPR rejection arrives through the `appointment.updated` webhook event
- **`is_registry_state` deprecated** — always false. Use `Carrier.has_nipr_integration` from `GetAppointableCarriers` to predict whether a request completes immediately
- Docs now describe the handlers as they behave: eligibility rules for `ListEligibleLicenses`, the errors of `RequestAppointment`, fee quotes for registry states and synthetic appointments, the default `processing_status` filter of `ListAppointments`, and terminations NIPR rejects

#### ProducerService

- Docs now describe the handlers as they behave, including agencies in the NPN lookups

#### TestingService

- `DeleteAgency` docs: the service is available in UAT only, the call also deletes the agency's contacts, locations, onboarding record and uploaded files, and it records `license.deleted` and `agency.deleted` on the Events API
- Regenerated client libraries with latest proto changes

---

## [1.0.31] - 2026-10-19

### Added

#### EventService (`producerflow.event.v2`)

- **`EventService`** — new service that reads the tenant's change log: which entity changed, which of its fields, and the value each one now holds. Current state still comes from the resource APIs; the log says what to read again
- **`ListEvents`** — returns events after a `checkpoint`, in log order, with the next `checkpoint` and `has_more`. Without a checkpoint it returns no events and the present position. `page_size` defaults to 100 (max 1000), and events committed together are never split across responses. The log reaches 90 days back: an older checkpoint is `OUT_OF_RANGE`, and an unreadable or future one is `INVALID_ARGUMENT`
- **`GetEvent`** — returns one event by UUID. `NOT_FOUND` outside the 90-day window
- **`Event`** — `id` (dedup key), `event_type` (`<object>.<action>`), `origin`, `create_time`, the IDs of the entity and its parents, `organization`, `changes` (`FieldChange`: field path + new value, with sensitive values masked to their last four characters) and `event_data` (transfer and status-transition context)

#### ProducerService

- **`state` on `Agency.NIPR.Appointment` and `Producer.NIPR.Appointment`** — two-letter code of the state that issued the appointment. The same carrier and LOA can appear once per state

### Changed

#### ProducerService

- **`GetAgencyFilesResponse.license_doc_url` and `broker_bond_doc_url` deprecated** — ProducerFlow does not collect these documents, so they are always empty

#### AppointmentService

- `RISK_REASON_EO_NOT_FOUND` and `RISK_REASON_EO_INACTIVE` docs now describe the E&O in effect (the organization's shared coverage when shared, otherwise the agency's own) and say "inactive" means pending review or rejected
- Regenerated client libraries with latest proto changes

---

## [1.0.30] - 2026-10-14

### Added

#### ProducerService

- **`state` on `NewAgencyResponse`, `NewProducerResponse` and `NewProducersResult`** — an `OnboardingState` saying whether the records the returned IDs name can be read back yet. `PROCESSING` means the IDs are final but the records are still being created; sending the same request again returns the same IDs once it is done. `COMPLETED` means they can be read back. `UNSPECIFIED` comes from a server that predates the field and reads as `COMPLETED`. A producer created with `location_ids` is never answered `PROCESSING`: the request times out instead, and sending it again applies them
- **`results` on `NewProducersResponse`** — one `NewProducersResult` per producer in the request, in request order, carrying its `producer_id` and `state`. `producer_ids` is unchanged
- **`NewProducersPartialFailureErrorDetail`** — attached to a `NewProducers` error when some producers were created before the one that failed. Carries `results` for the producers created before the failure, in request order from index 0, and `failed_index`, the request index of the producer that failed. The producers after it are not attempted

#### Webhooks

- **`agency.retired` event** — sent when an agency retires and its NIPR sync stops. The agency is kept for history and cannot be reactivated. Carries `reason` (`acquired` or `merged`), and `replacement_agency_id` plus `external_replacement_agency_id` when another agency replaced it in a legal entity change. A producer that moved out is sent as its own `producer.transferred` event. Example payload in `webhooks/examples/agency_retired_example.json`
- **`agency_nipr_regulatory_actions` and `producer_nipr_regulatory_actions`** — the regulatory actions NIPR reports against the agency or producer: state, reason, disposition, dates, file reference, penalty, length of order and origin. Present when NIPR data is synced
- **`nipr.regulatory_actions` payload category** — a fifth independently subscribable NIPR category, subscribed by default like the other four. Unsubscribing removes the regulatory action sections but never suppresses the sync-completion event
- **Documented shared E&O coverage** — `agency_eo` reports the agency's effective coverage. When the agency belongs to an organization that shares its own E&O, these are the organization's values and `inherited_from_organization_id` names that organization. An agency left with no coverage in effect reports an empty `agency_eo` object, since an omitted section means unchanged. When an organization's shared coverage or its sharing switch changes, every onboarded member agency receives an `agency.updated`; the organization itself receives no event

### Changed

#### ProducerService

- **`agency.email` on `NewAgencyRequest` is optional when the tenant allows it** — an empty email passes validation; when provided it must still be a valid address
- **E&O limits on `NewAgencyRequest.EOInfo`** — `carrier` is at most 100 characters; `coverage_amount` and `per_occurrence` may contain at most 16 digits
- **`NewProducers` partial failure and retries** — when a producer fails, the error carries `NewProducersPartialFailureErrorDetail` and resending the same request returns the already-created producers instead of creating them twice. Two producers in one request with the same NPN, or with no NPN and the same email, are refused with `INVALID_ARGUMENT`
- **`UpdateProducer` email rules** — an internal producer's email (one who signs in to ProducerFlow) cannot be changed through the API because it is their login; the request fails with `FAILED_PRECONDITION`. Sending the email they already have is accepted. An email already used by another producer in the tenant fails with `ALREADY_EXISTS`
- **`onboarding_status` on `UpdateProducerRequest`** — a tenant can be set up to use only some statuses; a status the tenant does not use is rejected with `INVALID_ARGUMENT`
- `ListAgencies` and `Producer.nipr_sync_status` documentation now point at `NIPRSyncState` for the full set of values, which also includes `IN_PROGRESS`, `STOPPING` and `NO_LICENSE_FOUND`
- Regenerated client libraries with latest proto changes

---

## [1.0.29] - 2026-08-18

### Added

#### AppointmentService

- **`pagination` on `ListAppointmentsRequest`** — standard `producerflow.producer.v1.Pagination`, so appointment listings page like the rest of the API. Defaults to `page_size=50`, maximum 200. `next_page_token` is empty when there are no more results

#### ProducerService

- **`organization_id` on `UpdateAgencyRequest.AgencyData`** — moves an agency to another organization, attaches one that had none, or detaches it when passed as an empty string. The producers under the agency follow it, since a producer's organization is derived from its agency. The relationship comes from `organization_relationship` when set, and is otherwise preserved from the organization the agency is moved from (`RELATED` when it had none). Maximum 36 characters; the agency must belong to at most one organization, otherwise the source organization is ambiguous and the request fails with `FAILED_PRECONDITION` (detaching is exempt)

#### Webhooks

- **`external_agency_id` on contact events** — the tenant-provided external ID of the agency the contact belongs to. Present only when filled in by the tenant
- **Documented opt-in gzip compression** — on request, deliveries arrive with `Content-Encoding: gzip`. `Producerflow-Signature` always covers the body exactly as sent, so on a compressed delivery it is the HMAC of the compressed bytes: compute it over the raw request body before anything decompresses it
- **Documented delivery headers** — `X-Event-Type`, `X-Event-Resource`, `X-Event-Action`, and `X-Event-Sections`, which lists the structured payload sections the body carries so a delivery can be routed or discarded without verifying, inflating and parsing it. Headers are routing hints, not signed claims
- **Documented NIPR payload categories** — the NIPR sections of an event group into four independently subscribable categories (`nipr.demographics`, `nipr.licenses`, `nipr.appointments`, `nipr.addresses`), all subscribed by default. Unsubscribing narrows the data but never suppresses a sync-completion event

### Changed

#### AppointmentService

- **`license_owner` on `ListAppointmentsRequest` is now required** — previously documented as an optional filter, it is the producer or agency whose appointments to list
- **`RequestAppointment` re-send behavior** — requesting an appointment that already exists for the same license and carrier is refused with `ALREADY_EXISTS`, unless it is `TERMINATED` or `REJECTED`. Those are sent to the state again, reusing the existing appointment's ID and moving it back to `IN_PROGRESS`, so the result reads like a first request. Fix the cause before re-sending a `REJECTED` appointment — an unchanged one gets the same answer and is charged again. Either re-send is refused when the license is inactive or expired, or a NIPR transaction is already in flight

#### ProducerService

- **`organization_relationship` on `UpdateAgencyRequest`** — can now be combined with `organization_id` to move an agency and set its relationship in one call. On its own it still switches the relationship with the agency's current organization. Cannot be combined with an empty `organization_id`, and turning a main agency into a related one requires the agency to have a principal
- `UpdateAgency` documentation now lists IVANS account and organization membership among the updatable fields
- Regenerated client libraries with latest proto changes

---

## [1.0.28] - 2026-08-07

### Added

#### ProducerService

- **`agency` on `Contact`** — basic details of the agency the contact belongs to (`agency_id`, `name`, and the tenant-provided `external_id`), so callers no longer need a follow-up `GetAgency` to map a contact to their own agency identifier. Returned by every RPC that returns a `Contact`, including `GetContact` and `ListAgencyContacts`
- **`organization` on `Contact`** — the organization that the contact's agency belongs to, with full details (id, name, and contact information). Unset when the agency does not belong to any organization. Together with `agency`, this resolves a contact to its partner/source organization in a single call
- **New `AgencyAlreadyExistsErrorDetail`** — when `NewAgency` fails with `ALREADY_EXISTS`, the error now carries the identifiers of the conflicting agency (`agency_id`, `external_id`, `npn`, `organization_id`), so the existing record can be linked without a follow-up lookup. It identifies the agency holding the conflicting agency email or NPN; for a principal email conflict, the agency of the existing producer; and for a sole-proprietor NPN conflict, the existing sole-proprietor agency registered under the principal's NPN. The detail travels in the error's details list as a `google.protobuf.Any` and is provided on a best-effort basis, so handle its absence gracefully

### Changed

- Regenerated client libraries with latest proto changes

---

## [1.0.27] - 2026-07-21

### Added

#### AgencyService

- **`organization_relationship` on `CreateAgencyOnboardingURLRequest`**. Sets whether the onboarded agency is `MAIN` or `RELATED` to the organization. Only allowed when `organization_id` is set, defaults to `RELATED`
- **`organization_relationship` on `NewAgencyRequest`**. Sets the agency's relationship (`MAIN`/`RELATED`) to the organization referenced by `root_organization_id`. Only allowed when that field is set, defaults to `RELATED`, supported for all entity types including sole proprietor
- **`organization_relationship` on `UpdateAgencyRequest`**. Switches the relationship with the agency's current organization. The agency must already belong to an organization or the request fails with `FAILED_PRECONDITION`
- **`external_metadata` on `NewAgencyRequest`**. Custom key-value metadata for the agency, populated via API. Keys are trimmed, and an absent or empty map at creation leaves metadata unset
- **`external_metadata` on `NewAgencyRequest.Principal`**. Custom key-value metadata for the principal. When the principal is unlicensed (no NPN) it is stored on the principal Contact

#### ProducerService

- **`external_metadata` on `NewProducer`**. Custom key-value metadata for the producer, populated via API. Keys are trimmed, and an absent or empty map at creation leaves metadata unset

---

## [1.0.26] - 2026-07-14

### Added

#### AppointmentService

- **New `RISK_REASON_STATE_APPOINTMENT_TERMINATED` on `RiskReason`** — a state has terminated the appointment (reported via NIPR) while ProducerFlow still shows it as active
- **New `RISK_REASON_REGULATORY_ACTION` on `RiskReason`** — an undismissed regulatory action exists (reported via NIPR) against the appointment's producer or agency in the appointment's state

#### ProducerService

- **`organization` field on `Producer`** — the organization that the producer's agency belongs to, with full details (id, name, and contact information); unset when the producer's agency does not belong to any organization

#### TestingService (DEV and UAT only)

- **New `TestingService`** — cleanup utilities that let tenants reset their test environments between automated runs. Every method is enabled exclusively in dev and UAT; in production every call is rejected with `PERMISSION_DENIED`
- **New `DeleteAgency` RPC** — permanently removes an agency and every producer, appointment, and NIPR record scoped to it, freeing the underlying licenses to be appointed again
- **New `DeleteAppointment` RPC** — permanently removes a single appointment, freeing the underlying license to be appointed again (unlike termination, which leaves a record that still blocks re-appointment)

### Changed

- Regenerated client libraries with latest proto changes

## [1.0.25] - 2026-06-15

### Added

#### ProducerService

- **New `GetContact` RPC** — retrieves a single contact without requiring the agency to be known, usable in flows where only the contact is known. Supports lookup by contact ID (UUID) or by tenant-defined external ID (exactly one required); returns `NOT_FOUND` if the contact doesn't exist or doesn't belong to the tenant. The response includes the contact's `external_id` and `external_metadata`
- **`external_id` on `Contact`** — tenant-provided external identifier for a contact, set via `SetExternalID`; empty string if unassigned
- **`external_id` and `external_metadata` on `Producer.Agency`** — the associated agency now exposes its tenant-provided external ID and external metadata, so callers don't need an extra `GetAgency` call
- **`agency_name` on `ValidateAgencyNPNResponse`** — the agency name as registered in NIPR, populated only when the NPN is valid
- **`NIPR_SYNC_STATE_NO_LICENSE_FOUND` on `NIPRSyncState`** — NIPR returned no license information for a valid NPN (not an error; the sync is not auto-retried), distinguished from `NIPR_SYNC_STATE_FAILING`

### Changed

#### ProducerService

- **`valid` field on `ValidateProducerNPNResponse` and `ValidateAgencyNPNResponse` is now `optional`** — so the field is always emitted in JSON, even when `false`
- Regenerated client libraries with latest proto changes

#### Webhooks

- **New `producer.transferred` event type** — emitted when a producer is moved from one agency to another within the same tenant. Adds `transfer_id`, `source_agency_id`, and `external_source_agency_id` fields; for this event `agency_id`/`external_agency_id` refer to the target agency. Includes a new `producer_transferred_example.json` example payload

## [1.0.24] - 2026-05-29

### Added

#### AppointmentService

- **`operational_status` filter on `ListAppointments`** — filter appointments by operational status (`OPERATIONAL_STATUS_ACTIVE`, `OPERATIONAL_STATUS_AT_RISK`); omit to return appointments regardless of operational status

#### ProducerService

- **New `ListProducerRoles` RPC** — returns the producer role labels configured for the authenticated tenant; use it to populate role pickers, validate role inputs, or detect whether the per-tenant producer-role feature is enabled (an empty list means no role should be sent)
- **`role` field on `Producer`, `NewProducer`, and `UpdateProducerRequest`** — tenant-defined producer role label (e.g. "Licensed Producer", "CSR", "Agency Principal"). On create/update the value must match a role configured in the tenant's settings or the request is rejected with `INVALID_ARGUMENT`; on update, omit to preserve the existing role or send an empty string to clear it
- **`regulatory_actions` list and `RegulatoryAction.state_code`** — producers can now expose multiple regulatory actions per state via the new repeated `regulatory_actions` field, each carrying its own `state_code`
- Regenerated client libraries with latest proto changes

### Deprecated

#### ProducerService

- **`CONTACT_ROLE_UNLICENSED_PRODUCER`** — requests carrying this value are still accepted for backward compatibility and stored as `CONTACT_ROLE_UNLICENSED_SERVICE`
- **`regulatory_actions_by_state` map** — deprecated in favor of the new `regulatory_actions` list; the map carries only one action per state and is populated for backward compatibility only

## [1.0.23] - 2026-04-28

### Changed

#### ProducerService

- **`SyncAgencyWithNIPR` rejects sole proprietor agencies** — sole proprietor agencies can no longer be synced via this RPC; sync the underlying producer instead
  - New precondition documented: agency must not be a sole proprietor
  - Returns `FAILED_PRECONDITION` when called for a sole proprietor agency
- Regenerated client libraries with latest proto changes

## [1.0.22] - 2026-04-15

### Added

#### ProducerService

- **New fields in NIPR license data: `license_class` and `license_class_code`** — each license now includes the state DOI license class description (e.g., "Insurance Producer", "Surplus Lines Broker") and its corresponding NIPR-standardized numeric code for programmatic matching
- **`external_id` on `Location`** — locations now expose a tenant-specific external identifier, readable via all location RPCs (`GetAgency`, `GetAgencyLocation`, `GetAgencyLocations`)
- **`external_id` on `UpdateAgencyLocationRequest`** — the external ID can be set or cleared when updating a location

#### Webhooks

- **`external_id` in location webhook events** — each location object in agency webhook payloads now includes the `external_id` field when set by the tenant
- **`designated_home_state` in producer NIPR license data** — added to producer webhook schema and examples, matching the field already present in agency webhooks

### Changed

#### Webhooks

- **Clarified `tenant_additional_questions` and `external_metadata` presence semantics** — these fields are now documented as present only when they change; an empty object (`{}`) means the field was cleared, and absence means no change in this event (applies to agency, producer, and contact schemas)
- **Clarified `locations` array presence semantics** — the `locations` field is now documented as absent when locations were not updated; an empty array (`[]`) means all locations have been removed
- Regenerated client libraries with latest proto changes

## [1.0.21] - 2026-04-06

### Added

#### ProducerService

- **New RPC: `GetAgencyProducers`** — returns all producers for an agency with pagination, without the overhead of fetching full agency details
  - Each producer includes basic info, NIPR data (licenses, appointments, biographic), location assignments, and onboarding status
  - Accepts `agency_id` (required, UUID) and standard pagination parameters
- **New enum value: `NIPR_SYNC_STATE_IN_PROGRESS`** — added to `NIPRSyncState` (value `5`) to represent an active synchronization in progress
- **New enum value: `NIPR_SYNC_STATE_STOPPING`** — added to `NIPRSyncState` (value `6`) to represent a synchronization that is being stopped
- **New filters in `ListAgencies`** — two new optional filter fields for state-based agency queries
  - `resident_states`: filter agencies by resident license state (OR logic for multiple values)
  - `licensed_states`: filter agencies by any active license state, resident or non-resident (OR logic for multiple values)

#### Webhooks

- **Bank account data in location events** — each location in the `locations` array now includes a `bank_account` object when a bank account is associated with that location
  - Fields: `bank_account_id`, `account_number`, `routing_number`, `account_type`, `account_holder_name` (all optional)
  - Triggered by changes to both locations and their associated bank accounts
- **New HTTP headers on webhook delivery** — `X-Event-Type`, `X-Event-Resource`, and `X-Event-Action` headers are now included on all webhook requests, enabling consumers to route and filter events without parsing the JSON body
- **`designated_home_state` in NIPR license data** — new field in `agency_nipr_licenses` and `producer_nipr_licenses` representing the Designated Home State (ADHS) for adjuster licenses

### Fixed

#### ProducerService

- **Deprecated `GetAgencyAndProducers`** — use `GetAgency` + `GetAgencyProducers` instead

#### Webhooks

- **Empty `locations` array on full removal** — when all locations are removed from an agency, the event now correctly sends `"locations": []` instead of omitting the field

### Changed

#### ProducerService

- **`AddAgencyLocations` error codes** — duplicate location name errors are now split into two distinct codes:
  - `INVALID_ARGUMENT`: duplicate location names within the same request
  - `ALREADY_EXISTS`: a location with the same name already exists in the agency
- Regenerated client libraries with latest proto changes

## [1.0.20] - 2026-03-05

### Fixed

#### ProducerService

- **Biographic data missing in `GetProducer` and `GetAgencyAndProducers`** - `Producer.NIPR.Biographic` was always empty in responses even when NIPR data existed
  - `first_name`, `last_name`, `middle_name`, and `date_of_birth` are now correctly populated from NIPR for producers with an active NIPR sync status
- **`address_line_1` missing in `GetProducer` and `GetAgencyAndProducers`** - `Producer.Address.address_line_1` was not being mapped and always returned empty; it is now correctly populated

### Deprecated

#### ProducerService

- **`fein`, `company_name`, `state_domicile` in `Producer.NIPR.Biographic`** - These fields are deprecated and will always be empty
  - Producers in ProducerFlow are always individual agents. NIPR does not return FEIN, company name, or state of domicile for individual agents — only for firm/agency entities.
  - These fields were defined in the proto but never populated. They are now formally marked `deprecated = true` to make this explicit.
  - No migration needed; the fields were always empty and their removal has no impact on existing integrations.

## [1.0.19] - 2026-02-19

### Added

#### ProducerService

- **Agency Organization Relationship** - New field indicating whether an agency is the main or a related agency within an organization
  - `organization_relationship` field added to `Agency` message (field 16)
  - `organization_relationship` field added to `AgencySummary` message (field 12)
  - New `AgencyOrganizationRelationship` enum with values:
    - `AGENCY_ORGANIZATION_RELATIONSHIP_UNSPECIFIED` - Agency does not belong to any organization
    - `AGENCY_ORGANIZATION_RELATIONSHIP_MAIN` - The primary agency that owns or manages the organization
    - `AGENCY_ORGANIZATION_RELATIONSHIP_RELATED` - An agency that is part of the organization but not the primary owner
  - Field is always populated based on the agency's actual organization membership

- **Generic Signature Template ID** - New field to support multiple e-signature providers in onboarding URL generation
  - `signature_template_id` field added to `GetOnboardingURLRequest` (field 16)
  - Replaces the provider-specific `docusign_template_id` field
  - The system automatically detects the configured e-signature provider (Docusign or Adobe Sign) from tenant settings
  - Fixes a bug where onboarding URLs were generated with Docusign even when the tenant had not configured Docusign

### Changed

#### ProducerService

- **Enhanced NPN Documentation** - Improved NPN field documentation across `ProducerService` and `AppointmentService`
  - Clarified NPN format (1-10 digit numeric string), validation rules, and NIPR references for all NPN fields on agencies, principals, and producers
  - Documented NPN behavior for sole proprietors (principal NPN used instead of agency NPN)

#### AppointmentService

- **Enhanced Appointment Documentation** - Improved documentation for the managed `Appointment` message and its fields
  - Added descriptions for all `Appointment` message fields including `appointment_id`, `license_number`, `agency_id`, `producer_id`, `carrier_name`, `appointment_type`, `processing_status`, `effective_at`, `terminated_at`, `updated_at`, and `operational_status`
  - Carrier identifier fields (NPN, FEIN, NAIC CoCode) now include format examples and reference links

### Deprecated

#### ProducerService

- **`docusign_template_id` in `GetOnboardingURLRequest`** - Deprecated in favor of the new `signature_template_id` field
  - `docusign_template_id` (field 4) will continue to work for backward compatibility
  - Migrate to `signature_template_id` (field 16) to support both Docusign and Adobe Sign providers

- Regenerated client libraries with latest proto changes

---

## [1.0.18] - 2026-02-11

### Changed

#### ProducerService

- **Onboarding Status in UpdateProducer** - Added `onboarding_status` field to `UpdateProducerRequest` to allow updating a producer's onboarding status
  - When set, the `onboarding_status_updated_at` timestamp is automatically updated
  - If not provided, the onboarding status remains unchanged
- Regenerated client libraries with latest proto changes

---

## [1.0.17] - 2026-01-22

### Added

#### ProducerService

- **IVANS Account Support in Agency Creation** - New capability to provide IVANS account information when creating agencies
  - `ivans_account` field added to `NewAgencyRequest.Agency` message
  - Supports `account_number`, `ams_software`, `ams_version`, and `mailbox_number` fields
  - All IVANS fields are required when providing IVANS account information
  - Enables electronic communication setup with carriers during agency onboarding

- **IVANS Account Updates** - New capability to update IVANS account information for existing agencies
  - `ivans_account` field added to `UpdateAgencyRequest.Agency` message
  - Supports partial updates - only specified fields are updated
  - Update behavior:
    - Not provided: existing IVANS account preserved unchanged
    - Provided with all fields: IVANS account created or completely replaced
    - Partial fields: only specified fields updated

- **Principal Tenant Additional Questions** - Agency principals can now have tenant-specific custom questions
  - `tenant_additional_questions` field added to `Agency.Principal` message
  - Allows capturing custom onboarding questions and responses for the principal
  - Consistent key-value format matching agency and producer custom questions

### Changed

#### ProducerService

- **Enhanced SyncProducerWithNIPR Documentation** - Improved error handling and billing documentation
  - Added billing information noting external NIPR API calls that may incur charges:
    - NPN validation lookup
    - Producer license data sync (if not already synced)
    - PDB alerts subscription (if enabled for tenant)
  - Refined error codes documentation:
    - `NOT_FOUND` now clarifies when NPN cannot be found in NIPR (error message: "producer NPN could not be found in NIPR")
    - `INVALID_ARGUMENT` simplified to only cover missing NPN cases
    - Added `INTERNAL` error code for unexpected errors during NIPR lookup/sync

- **Enhanced SyncAgencyWithNIPR Documentation** - Improved billing documentation for agency sync operations
  - Added billing information noting external NIPR API calls that may incur charges:
    - NPN validation lookup
    - Agency license data sync (if not already synced)
    - PDB alerts subscription (if enabled for tenant)
    - Additional per-producer calls when `sync_all_producers` is true

---

## [1.0.16] - 2026-01-16

### Added

#### Kotlin Client Library

- **gRPC Support** - Full gRPC stub generation for traditional gRPC usage
  - Java gRPC stubs with `BlockingStub`, `FutureStub`, and async `Stub` variants
  - Kotlin coroutine-based gRPC stubs for async operations
  - Stubs available for `ProducerService` and `AppointmentService`
  - Example: `ProducerServiceGrpc.newBlockingStub(channel)`

- **Kotlin Protobuf DSL Builders** - Idiomatic Kotlin syntax for building protobuf messages
  - DSL builders for all message types
  - Example: `producer { id = "123"; name = "John" }`

- **New Dependencies** - Additional runtime dependencies for gRPC support
  - `io.grpc:grpc-stub:1.70.0`
  - `io.grpc:grpc-protobuf:1.70.0`
  - `io.grpc:grpc-kotlin-stub:1.4.1`
  - `io.grpc:grpc-netty-shaded:1.70.0` (server/JVM transport)
  - `io.grpc:grpc-okhttp:1.70.0` (mobile/Android transport)
  - `com.google.protobuf:protobuf-kotlin:4.28.3`

### Changed

#### Kotlin Client Library

- **Kotlin Version** - Updated from 2.1.0 to 2.1.10
- **Code Organization** - Reorganized generated code structure
  - Java files now in `src/main/java`
  - Kotlin files now in `src/main/kotlin`

---

## [1.0.15] - 2026-01-09

### Fixed

#### ProducerService

- **Sole Proprietor Field in GetAgencyAndProducers** - Fixed missing `is_sole_proprietor` field in response
  - `is_sole_proprietor` field now correctly populated in `GetAgencyAndProducers` endpoint response

#### AppointmentService

- **Synthetic Appointment Termination Documentation** - Synthetic appointments can now be terminated via API
  - Updated `TerminateAppointment` documentation to indicate synthetic appointments are supported
  - Synthetic appointment terminations are processed automatically and immediately
  - No NIPR interaction required for synthetic appointment terminations

---

## [1.0.14] - 2026-01-08

### Added

#### ProducerService

- **Sole Proprietor Indicator for Agencies** - New field to identify agencies operating as sole proprietors
  - `is_sole_proprietor` field added to `Agency` message (returned by `GetAgency` and `GetAgencyAndProducers` endpoints)
  - `true`: Individual producer operating as their own agency (ENTITY_TYPE_SOLE_PROPRIETOR)
  - `false`: Standard agency with multiple producers (ENTITY_TYPE_AGENCY)
  - Enables differentiation between sole proprietor agencies and standard multi-producer agencies

---

## [1.0.13] - 2026-01-07

### Added

#### ProducerService

- **Onboarding Status Tracking** - New fields to track producer progression through the onboarding workflow
  - `onboarding_status` field added to `Producer` message (returned by `GetProducer` and `GetAgencyAndProducers` endpoints)
  - `onboarding_status_updated_at` timestamp field for tracking status changes
  - New `OnboardingStatus` enum with values:
    - `ONBOARDING_STATUS_ONBOARDED` - Producer has completed the initial onboarding process
    - `ONBOARDING_STATUS_APPROVED` - Producer has been approved and verified
    - `ONBOARDING_STATUS_READY_TO_QUOTE` - Producer is fully ready to quote and sell insurance products
    - `ONBOARDING_STATUS_TERMINATED` - Producer has been terminated and is no longer active
  - Only populated when the tenant has enabled the onboarding status feature

#### Webhook System

- **Onboarding Status in Webhook Payloads** - Producer webhooks now include onboarding status tracking
  - `onboarding_status` field added to producer webhook payloads
  - `onboarding_status_updated_at` timestamp included in webhook events
  - Enables real-time notifications when producer onboarding status changes

---

## [1.0.12] - 2026-01-07

### Added

#### ProducerService

- **External ID in API Responses** - External identifiers now included in agency and producer responses
  - `external_id` field added to `Agency` message (returned by `GetAgency` and `GetAgencyAndProducers` endpoints)
  - `external_id` field added to `Producer` message (returned by `GetProducer` and `GetAgencyAndProducers` endpoints)
  - Enables easier correlation with external systems without additional lookups

### Changed

#### ProducerService

- **Phone Fields Now Optional for Producers and Contacts** - Phone number fields for producers and contacts can now be omitted
  - Affects: `Producer.phone` and `Contact.phone` fields
  - Improves flexibility for records where phone numbers are not available or not required

---

## [1.0.11] - 2025-12-22

### Added

#### ProducerService

- **GetAgency Endpoint** - New RPC for retrieving detailed agency information
  - `GetAgency` RPC added to fetch agency details by agency ID or external tenant ID

- **Organization Data in Agency Endpoints** - Agency responses now include organization information
  - `organization` field added to `Agency` message
  - Available in `GetAgency` and `GetAgencyAndProducers` endpoints

---

## [1.0.10] - 2025-12-12

### Added

#### ProducerService

- **External Metadata for Contacts** - Custom metadata support extended to contact records
  - `external_metadata` field added to `Contact` message
  - Allows tenants to attach arbitrary key-value pairs to contacts for business logic, reporting, or integration needs
  - Can be updated via `UpdateContact` endpoint and is returned by `ListAgencyContacts` endpoint
  - Update behavior: omit to preserve, empty map to clear, or provide values to replace entirely

---

## [1.0.9] - 2025-12-10

### Changed

#### ProducerService

- **License Date Fields** - New date fields instead of timestamps, deprecating the old timestamp-based fields
  - `expires_on` replaces `expiration_date` (now deprecated) for license expiration
  - `issued_on` replaces `issue_date` (now deprecated) for license issue date
  - `last_updated_on` replaces `update_date` (now deprecated) for license last update
  - Affects: `Agency.License`, `Producer.License`, and their `LineOfAuthority` messages
  - Date fields provide cleaner representation without timezone complexity

  The deprecated timestamp fields (`expiration_date`, `issue_date`, `update_date`) will continue to be populated for backward compatibility but should be migrated to the new date fields.

---

## [1.0.8] - 2025-12-09

### Added

#### ProducerService

- **License ID Field** - Unique identifier added to license objects for tracking and reference
  - `license_id` field added to `Agency.License` message (returned by `GetAgency` and related endpoints)
  - `license_id` field added to `Producer.License` message (returned by `GetProducer` and related endpoints)
  - Enables direct license lookup and cross-system reference

#### Webhook System

- **License ID in Webhook Payloads** - License identifiers now included in webhook notifications
  - `license_id` field added to agency webhook license objects
  - `license_id` field added to producer webhook license objects
  - Simplifies correlation between API data and webhook events

### Changed

#### ProducerService

- **Phone Fields Now Truly Optional** - Phone number fields across multiple endpoints now properly support omission
  - Affects: `NewAgencyRequest.phone`, `NewAgencyRequest.Principal.phone`, `UpdateProducerRequest.phone`, `UpdateAgencyRequest.phone`, `UpdateContactRequest.phone`, `UpdateAgencyLocationRequest.phone`
  - Empty phone values are now ignored during validation rather than triggering format errors
  - Improves flexibility for agencies and producers without phone numbers on file

---

## [1.0.7] - 2025-12-04

### Added

#### ProducerService

- **UpdateContact Endpoint** - New RPC for updating existing contact information
  - `UpdateContact` RPC added to update contact details including name, email, phone, address, and role
  - Supports partial updates where only provided fields are modified
  - Includes email uniqueness validation across both producers and contacts within the tenant
  - Comprehensive validation rules for all updatable fields

- **ContactRole Enum** - New enumeration for standardized contact roles
  - Five validated role types: Agency Administrator, CSR, Other, Unlicensed Producer, and Unlicensed Service
  - Enforces type safety and prevents invalid role values
  - Affects: `NewContact` (used by `NewContact` and `NewContacts` endpoints)
  - Available roles:
    - `CONTACT_ROLE_AGENCY_ADMINISTRATOR` - A contact with administrative responsibilities
    - `CONTACT_ROLE_CSR` - Customer Service Representative (unlicensed)
    - `CONTACT_ROLE_OTHER` - Flexible role assignment for non-standard roles
    - `CONTACT_ROLE_UNLICENSED_PRODUCER` - Producer-like capacity without active license
    - `CONTACT_ROLE_UNLICENSED_SERVICE` - Service provider without insurance license

- **NIPR Sync Status Tracking** - Producer NIPR data now includes synchronization state tracking
  - Affects: `Producer` message (returned by `GetProducer` and `GetAgencyAndProducers` endpoints)
  - `nipr_sync_status` field to monitor sync state (active, failing, pending, disabled)
  - `nipr_sync_status_updated_at` timestamp field for tracking status changes
  - Enables monitoring of NIPR data synchronization health

### Changed

#### ProducerService

- **Contact Message Fields** - The `Contact` message (returned by `ListAgencyContacts` endpoint) still uses string-based role field
  - `role` field remains as `string` type for backward compatibility but adds new field `role_type` as an enum
  - Maintains consistency with existing integrations

---

## [1.0.5] - 2025-11-28

### Added

#### ProducerService

- **License Carrier ID** – The License object now includes a `carrier_id` field to identify which carrier a license is associated with.

---

## [1.0.4] - 2025-11-28

### Added

#### ProducerService

- **Organization Creation** - New RPC for programmatic organization management
  - `CreateOrganization` RPC added to create organizations via API
  - Accepts organization name, external_id, and email
  - Returns the created organization_id

### Changed

#### Documentation

- **Enhanced API Documentation** - Comprehensive documentation improvements across all proto files
  - Expanded service and RPC descriptions with detailed behavior explanations
  - Added validation rules, typical workflows, and common error codes to all endpoints
  - Improved field-level documentation with clearer descriptions
  - See the full [API Reference](https://github.com/producerflow/producerflowapi/wiki/API-Reference)

#### Address Field Standardization

- **Address Fields Renamed** - Standardized address field naming across all messages
  - `address_line_1` replaces `street` as the primary address field
  - `address_line_2` replaces `street_line_2` for secondary address line
  - Affected messages: `Address`, `NewAgency`, `NewProducer`, `UpdateAgencyRequest` and `UpdateProducerRequest`

### Deprecated

- **Legacy Address Field** - `street` field deprecated in favor of `address_line_1`
  - Affects all `Address` message types throughout the API
  - `street` will continue to work for backward compatibility, but migration to new field is recommended

---

## [1.0.2] - 2025-11-19

### Added

#### ProducerService

- **External Metadata Support** - New capability to store custom tenant-specific metadata on agencies and producers
  - `external_metadata` field added to `Agency`, `Producer`, `UpdateAgencyRequest`, and `UpdateProducerRequest` messages
  - Supports storing references to external system states, custom tags, classifications, and derived data

- **Enhanced Custom Questions** - New standardized field for tenant-specific custom questions
  - `tenant_additional_questions` field added to `Agency`, `Producer`, `NewAgency`, and `NewProducer` messages
  - Provides consistent key-value pair format for storing custom onboarding questions and responses

- **Address Enhancement** - Added support for multi-line street addresses
  - `street_line_2` optional field added to `Address` message for apartments, suites, units, etc.

#### Webhook System

- **Enhanced Webhook Payloads** - Agency and producer webhooks now include additional custom metadata
  - `tenant_additional_questions` field added to agency and producer webhook payloads
  - `external_metadata` field included in webhook payloads for both agencies and producers

### Deprecated

- **Legacy Metadata Questions** - `metadata_questions` field deprecated in favor of `tenant_additional_questions`
  - Affects `Agency`, `Producer`, `NewAgency`, and `NewProducer` messages
  - `tenant_additional_questions` provides better structure and consistency
  - `metadata_questions` will be removed in a future release

---

## [1.0.1] - 2025-11-12

### Added

#### AppointmentService

- **Synthetic Appointment Support** - Support for synthetic appointments in states where only agency-level appointments are permitted (CA, DC, HI, KY, LA, MA, MT, UT, WA)
  - New `APPOINTMENT_TYPE_SYNTHETIC` appointment type
  - `parent_appointment_id` field added to `Appointment` message to link synthetic appointments to their parent agency appointments
  - Synthetic appointments are automatically created when agency appointments are approved
  - Synthetic appointments inherit properties from parent agency appointments and are terminated when the parent is terminated

---

## [1.0.0] - 2025-11-10

### Added

#### Core API Services

- **ProducerService** - Comprehensive API for managing insurance producers and agencies
  - Agency onboarding with self-service URL generation
  - Producer onboarding with optional NPN pre-fill
  - Bulk operations for creating multiple producers and contacts
  - Agency and producer data synchronization with NIPR
  - Organization management for hierarchical agency structures
  - Location management for multi-location agencies
  - Contact management for non-producer agency personnel
  - External ID mapping for integration with external systems

- **AppointmentService** - Complete appointment lifecycle management
  - Request and terminate license appointments through NIPR
  - Support for registry states and capacity carriers
  - Appointment fee calculation (appointment and termination fees)
  - Eligibility checking for license appointments
  - Appointment operational status monitoring
  - Termination reason management by state
  - Real-time appointment status tracking

#### Protocol & Client Libraries

- **gRPC and Connect Protocol Support** - Multi-protocol API access
  - Production endpoint: `https://api.producerflow.com`
  - UAT endpoint: `https://api.uat.producerflow.com`
  - Full gRPC support with Connect compatibility
  - Protocol Buffer definitions for all services

- **Go Client Library** (`gen/go/`)
  - Complete Go implementation with gRPC and Connect support
  - Type-safe client generation from Protocol Buffers
  - Full API coverage for all services

- **TypeScript/JavaScript Client Library** (`gen/ts/`)
  - Full TypeScript/JavaScript client with type definitions
  - Published to npm as `@producerflow/producerflowapi`
  - Node.js 20+ support
  - Complete type safety with generated TypeScript definitions

#### NIPR Integration

- **National Insurance Producer Registry (NIPR) Synchronization**
  - Automatic license data synchronization
  - Biographic information retrieval
  - License status and expiration tracking
  - Lines of Authority (LOA) management
  - Carrier appointment data from NIPR
  - Regulatory action tracking
  - Manual resync capabilities
  - NIPR sync state management (active, failing, pending, disabled)
  - NPN validation for producers and agencies
  - FEIN to NPN lookup functionality

#### Webhook System

- **Real-time Event Notifications**
  - Agency webhooks (`agency.created`, `agency.updated`)
  - Producer webhooks (`producer.created`, `producer.updated`)
  - Contact webhooks (`contact.created`, `contact.updated`, `contact.deleted`)
  - Appointment webhooks (`appointment.created`, `appointment.updated`)
  - Webhook signature verification for security
  - JSON Schema validation for all webhook payloads
  - Example payloads and schema definitions

#### Appointment Features

- **Appointment Operational Status**
  - Daily monitoring of appointment health and compliance
  - Risk assessment (active, at_risk status)
  - Risk reason tracking (license inactive, expired, E&O issues)
  - Webhook notifications for operational status changes
  - API endpoints for retrieving operational status

#### Agency & Producer Management

- **Agency Features**
  - Support for Sole Proprietor and Agency entity types
  - Multiple address types (mailing, physical, invoicing)
  - Bank account information for commission payments
  - Errors & Omissions (E&O) insurance tracking
  - Business hours configuration with timezone support
  - IVANS account integration
  - Points of contact with role-based communication
  - Custom metadata questions and answers
  - Agency file management (E&O docs, voided checks, W9, licenses, broker bonds)

- **Producer Features**
  - Multi-state license management
  - License expiration tracking
  - Lines of Authority (LOA) per license
  - Producer-to-location assignments
  - Principal producer designation
  - Custom metadata questions and answers
  - Background check integration support

- **Location Management**
  - Multiple locations per agency
  - Location-specific contact information
  - Primary location designation
  - Producer-to-location assignments
  - Bulk location operations (add/remove up to 100 locations)

### Security

- Initial security implementation with API key authentication
- Webhook signature verification support
- SOC 2 compliance certification

---

## Template for Future Releases

Copy and modify the following template for new releases:

```markdown
## [X.Y.Z] - YYYY-MM-DD

### Added
- New features and enhancements

### Changed
- Changes in existing functionality

### Deprecated
- Soon-to-be removed features (with migration guidance)

### Removed
- Now removed features

### Fixed
- Bug fixes and improvements

### Security
- Vulnerability fixes and security improvements
```

## Release Guidelines

- **MAJOR** version when you make incompatible API changes
- **MINOR** version when you add functionality in a backwards compatible manner
- **PATCH** version when you make backwards compatible bug fixes

For more information, see [Semantic Versioning](https://semver.org/).
