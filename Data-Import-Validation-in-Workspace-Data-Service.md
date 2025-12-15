 This document outlines the multi-stage validation process for data imports in WDS, covering both synchronous pre-import validation and asynchronous runtime validation.

## Configuration Structure

### Application Configuration Files

Which URLs can be imported from, and what restrictions apply to the imports are defined in the `application.yml` files:

- **Base configuration**: [`application.yml`](../blob/main/service/src/main/resources/application.yml). Applies in every environment
- **Environment-specific overrides**: `application-{profile}.yml` (e.g., `application-prod.yml`).  Applies in the specified environment or profile.  Note that environment-specific files **override** base configuration values

### Import Source Configuration

Import validation is controlled by the `twds.data-import` configuration in `application.yml`:

```yaml
twds:
  data-import:
   allowed-hosts:
      - anvil\.gi\.ucsc\.edu
    sources:
      - urls:                           # List of regex patterns for URLs
          - ^https://storage\.googleapis\.com/datarepo-.*
        requirePrivateWorkspace: false  # Must import into private workspace
        requireProtectedDataPolicy: false # Must import into protected workspace  
        requiredAuthDomainGroups:       # Auth domains to apply
          - "auth-domain-name"
        alwaysApplyAuthDomains: true   # Apply auth domains regardless of content
```

**Key Configuration Fields:**
- `allowed-hosts`: Inclusive list of URL hosts that imports are allowed to be from.  Any import not in the following sources OR the allowed-host list (or the drs.allowed-host defined elsewhere in `application.yml`) will be rejected
- `sources.urls`: These are regex patterns, so more flexibly defined than `allowed-hosts`, but they come with defined requirements on the import:
  - `requirePrivateWorkspace`: Enforces private workspace requirement; if `true`, imports from this source cannot import into public workspaces
  - `requireProtectedDataPolicy`: Enforces protected data policy; if `true`, imports from this source cannot import into workspaces without the protected data policy
  - `requiredAuthDomainGroups`: List of auth domains to apply to workspace.  Note that the workspaces will be modified, upon import, to have these auth domains applied.
  - `alwaysApplyAuthDomains`: If `true`, always apply auth domains; if `false`, apply conditionally based on PFB content analysis

This configuration is imported into an [`ImportSourceConfig`](../blob/main/service/src/main/java/org/databiosphere/workspacedataservice/config/DataImportProperties.java#L152) object.

## Validation Stages

### Stage 1: Pre-Import Synchronous Validation

This validation occurs in [`DefaultImportValidator.validateImport()`](../blob/main/service/src/main/java/org/databiosphere/workspacedataservice/dataimport/DefaultImportValidator.java#L89-L135) **before** the asynchronous import job starts.

#### URL Validation
1. **Scheme validation**: URL must use supported scheme (`https`, `gs`, `drs`)
2. **Host allowlisting**: URL host must match patterns in `allowed-hosts` configuration
3. **Source allowlisting**: URL must match patterns in `data-import.sources[].urls`

#### Workspace Requirements Validation
1. **Protected data policy**: If source requires it, destination workspace must support protected data
2. **Private workspace**: If source requires it, destination workspace must be private
3. **Workspace accessibility**: User must have access to destination workspace

### Stage 2: Runtime Asynchronous Validation

This validation occurs in `QuartzJob.executeInternal()` **during** the import job execution.

This validation occurs in [`PfbQuartzJob.executeInternal()`](../blob/main/service/src/main/java/org/databiosphere/workspacedataservice/dataimport/pfb/PfbQuartzJob.java#L89-L135) **during** the import job execution.

#### PFB Content Analysis

PFBs do further import validation after the asynchronous job has started, since the requirements are sometimes defined inside the actual PFB content.  

All PFBs inspect the content for the presence of Terra Data Repo snapshots, and, if found, link those snapshots, which may require adding additional auth domains on the workspace:

1. **Snapshot discovery**: Extract `source_datarepo_snapshot_id` values from PFB records
2. **Reference creation**: Create workspace references to discovered snapshots via Rawls API
3. **Policy validation**: Ensure no policy conflicts between workspace and snapshots


##### AnVIL Imports

As of https://github.com/DataBiosphere/terra-workspace-data-service/pull/1075, AnVIL imports require inspection of the PFB content for the presence of a consent group in order to determine whether the data is open access or not.  

The [`hasNresConsentGroup()`](../blob/main/service/src/main/java/org/databiosphere/workspacedataservice/dataimport/pfb/PfbQuartzJob.java#L264-L305) method checks if:

1. **At least one `anvil_dataset` record exists** with a non-empty `consent_group` field
2. **ALL consent groups contain only "NRES" values** across all `anvil_dataset` records

#### Auth Domain Application Logic

Auth domains are applied based on this decision matrix:

| Condition | `alwaysApplyAuthDomains: true` | `alwaysApplyAuthDomains: false` |
|-----------|-------------------------------|--------------------------------|
| Has snapshots | ✅ Apply auth domains | ✅ Apply auth domains |
| No snapshots + NRES consent | ✅ Apply auth domains | ❌ Skip auth domains |
| No snapshots + No NRES consent | ✅ Apply auth domains | ✅ Apply auth domains |


## Validation Flow Diagram

```mermaid
graph TD
    A[Import Request] --> B[Pre-Import Validation]
    B --> C{URL Valid?}
    C -->|No| D[Reject Import]
    C -->|Yes| E{Workspace Complies with Requirements?}
    E -->|No| D
    E -->|Yes| F[Start Async Job]
    
    F --> G[PFB Content Analysis]
    G --> H[Find Snapshots]
    G --> I[Check NRES Consent]
    
    H --> J{Snapshots Found?}
    I --> K{NRES Consent?}
    
    J -->|Yes| L[Apply Auth Domains]
    J -->|No| K
    K -->|Yes + alwaysApply=false| M[Skip Auth Domains]
    K -->|No| L
    K -->|Yes + alwaysApply=true| L
    
    L --> N[Link Snapshots]
    M --> N
    N --> O[Import Data]
    O --> P[Complete]
```