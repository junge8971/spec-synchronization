# Spec Delta

## MODIFIED Requirements

### Requirement: Explicit save and readback recovery

The configurator SHALL participate in the single explicit card action defined by `surface-card-save` instead of exposing its own configuration save button. The common action SHALL include dirty configuration together with any dirty scenarios; clean configuration MUST NOT be written. Configuration MUST NOT autosave on tab change, preview, publication or a background read. A scenarios-only save MUST NOT write unchanged configuration. Saving SHALL lock competing card writes and submitted editing, retain existing mutation guards, and start a fresh detail GET after each successful PUT. An earlier in-flight GET MUST NOT confirm the write. Only fresh readback SHALL establish the normalized saved configuration baseline; status, timestamp, token and connection values remain server-owned. Saving MUST NOT fabricate draft-to-configured transitions or re-embedding requirements.

A confirmed write followed by failed readback SHALL be shown as saved with unconfirmed refreshed data, not a failed write. Last-known facts and entered values SHALL remain available; publication SHALL remain blocked until successful readback. Recovery SHALL retry GET only and MUST NOT repeat the successful PUT, continue another write or implicitly publish. Failed writes SHALL preserve drafts and distinguish validation, conflict, permission and transport failures; 409 SHALL use existing manual-refresh behavior, and no automatic mutation replay is allowed. Readback of scenarios while configuration is still unsaved SHALL preserve the configuration draft. A shared save SHALL report complete success only when every changed part has been confirmed; partial results SHALL follow `surface-card-save`.

#### Scenario: Explicit configuration save

- **WHEN** only configuration is dirty and the user activates «Сохранить изменения»
- **THEN** one complete configuration PUT is sent without skills, a new GET reads saved configuration, and the normalized result becomes the clean baseline without client-generated status or timestamp

#### Scenario: Successful write but failed readback

- **WHEN** PUT succeeds and the following GET fails, then the user retries recovery
- **THEN** the successful write is distinguished from the read failure, only GET is retried, no PUT/POST is sent, and publication remains unavailable until confirmation and a new explicit action

#### Scenario: Both drafts use one action

- **WHEN** configuration and scenarios are dirty and the user activates the common save action
- **THEN** both are included according to `surface-card-save`; scenarios readback preserves the unsaved configuration, and no second tab-specific save button is required

#### Scenario: Independent drafts

- **WHEN** readback confirms one part of a shared save while the other part is not yet saved or confirmed
- **THEN** only the completed part becomes clean, the other draft remains intact, and both publication entry points remain blocked until all changes and required reads are confirmed

#### Scenario: Rejected save

- **WHEN** configuration save receives 422, 403, 409 or a transport failure
- **THEN** input is preserved, no complete success is fabricated, accepted earlier stages remain visible, no automatic write replay occurs, and conflict recovery follows the existing manual GET-only policy
