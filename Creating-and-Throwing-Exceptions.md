Always custom exception classes with an appropriate HTTPStatus and a clear message.
Custom exception classes should be located in `service/src/main/java/org.databiosphere.workspacedataservice/service/model/exception`, extend `RuntimeException` and should use the `@ResponseStatus` annotation.
See [`MissingReferencedTableException`](https://github.com/DataBiosphere/terra-workspace-data-service/blob/main/service/src/main/java/org/databiosphere/workspacedataservice/service/model/exception/MissingReferencedTableException.java) for an example.
