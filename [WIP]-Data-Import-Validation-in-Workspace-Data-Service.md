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
- `urls`: Regex patterns matching source URLs
- `requirePrivateWorkspace`: Enforces private workspace requirement
- `requireProtectedDataPolicy`: Enforces protected data policy
- `requiredAuthDomainGroups`: List of auth domains to apply to workspace
- `alwaysApplyAuthDomains`: If `true`, always apply auth domains; if `false`, apply conditionally based on PFB content analysis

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

This validation occurs in [`PfbQuartzJob.executeInternal()`](../blob/main/service/src/main/java/org/databiosphere/workspacedataservice/dataimport/pfb/PfbQuartzJob.java#L89-L135) **during** the import job execution.

#### PFB Content Analysis

The job performs early content inspection to determine auth domain requirements:

```java
// Early PFB content inspection (HTTP connection #0)
Set<UUID> snapshotIds = withPfbStream(uri, this::findSnapshots);
boolean hasNresConsent = false;
if (snapshotIds.isEmpty()) {
  hasNresConsent = withPfbStream(uri, this::hasNresConsentGroup);
}
```

#### NRES Consent Group Detection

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

#### Snapshot Linking

The job identifies and links Terra Data Repo snapshots:

1. **Snapshot discovery**: Extract `source_datarepo_snapshot_id` values from PFB records
2. **Reference creation**: Create workspace references to discovered snapshots via Rawls API
3. **Policy validation**: Ensure no policy conflicts between workspace and snapshots

## Validation Flow Diagram

```mermaid
graph TD
    A[Import Request] --> B[Pre-Import Validation]
    B --> C{URL Valid?}
    C -->|No| D[Reject Import]
    C -->|Yes| E{Workspace Valid?}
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

## Error Handling

### Validation Failures
- **Pre-import failures**: Return HTTP 400 with descriptive error message
- **Runtime failures**: Job marked as failed with error details in job status

### Common Error Scenarios
1. **URL not allowed**: Host or URL pattern not in allowlist
2. **Workspace incompatible**: Private/protected requirements not met
3. **Policy conflicts**: Snapshot policies conflict with workspace settings
4. **Network issues**: Connectivity problems during import

## Testing Validation Logic

Key test files demonstrate validation behavior:

- [`PfbQuartzJobTest.java`](../blob/test/java/org/databiosphere/workspacedataservice/dataimport/pfb/PfbQuartzJobTest.java) - Runtime validation tests
- Test resources in [`service/src/test/resources/avro/`](../tree/main/service/src/test/resources/avro/) - Various PFB scenarios

The test suite includes scenarios for:
- PFBs with/without NRES consent groups
- PFBs with/without snapshot references  
- Different `alwaysApplyAuthDomains` configurations
- Auth domain application logic validation

## Configuration Examples

### Restrictive Source (Always Apply Auth Domains)
```yaml
- urls:
    - ^https://restricted-source\.example\.com/.*
  requirePrivateWorkspace: true
  requireProtectedDataPolicy: true
  requiredAuthDomainGroups:
    - "restricted-data-access"
  alwaysApplyAuthDomains: true
```

### Conditional Source (Content-Based Auth Domains)
```yaml
- urls:
    - ^https://anvil-data\.example\.com/.*
  requirePrivateWorkspace: false
  requireProtectedDataPolicy: false
  requiredAuthDomainGroups:
    - "anvil-access"
  alwaysApplyAuthDomains: false  # Only apply if no NRES consent + no snapshots
```

This validation framework ensures data import compliance with both security requirements and content-specific policies while maintaining flexibility for different data sources.