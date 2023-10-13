So, you want to create a new async API, or at least a new async job.

_Quickstart:_ look at [`ImportService`](https://github.com/DataBiosphere/terra-workspace-data-service/blob/main/service/src/main/java/org/databiosphere/workspacedataservice/service/ImportService.java), which creates [`ImportJobInput`](https://github.com/DataBiosphere/terra-workspace-data-service/blob/main/service/src/main/java/org/databiosphere/workspacedataservice/dataimport/ImportJobInput.java) and [`TdrManifestSchedulable`](https://github.com/DataBiosphere/terra-workspace-data-service/blob/main/service/src/main/java/org/databiosphere/workspacedataservice/dataimport/TdrManifestSchedulable.java) and eventually executes [`TdrManifestQuartzJob`](https://github.com/DataBiosphere/terra-workspace-data-service/blob/main/service/src/main/java/org/databiosphere/workspacedataservice/dataimport/TdrManifestQuartzJob.java).

In more depth, for each new async API, you will need to:
1. Define the *API signature*, including request and response payloads, in OpenAPI YAML. New "v1" APIs should go in [`apis-v1.yaml`](https://github.com/DataBiosphere/terra-workspace-data-service/blob/main/service/src/main/resources/static/swagger/apis-v1.yaml).
2. Define a model for the *user-supplied input arguments*, i.e. the request payload, by subclassing [`JobInput`](https://github.com/DataBiosphere/terra-workspace-data-service/blob/main/service/src/main/java/org/databiosphere/workspacedataservice/shared/model/job/JobInput.java)

