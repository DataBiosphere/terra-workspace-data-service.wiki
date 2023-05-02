### Annotations to use:

Add `@DirtiesContext(classMode = DirtiesContext.ClassMode.AFTER_CLASS)` to every unit test that spins up a Hikari connection pool. This should help to clean up the connection pools and avoid problems with hitting max connections to Postgres when running unit tests.

When possible, specify only the config classes that are necessary for your test class with `@SpringBootTest(classes = {InstanceInitializerConfig.class, MockInstanceDaoConfig.class})` (for example).  This also helps avoid hitting max connections.  See
https://github.com/DataBiosphere/terra-workspace-data-service/pull/188

`@ActiveProfiles({"mock-instance-dao", "local"})`

`@ContextConfiguration`

`@TestInstance(TestInstance.Lifecycle.PER_CLASS)`

### Other patterns
`TestDao` is used when you need to query the database directly for the purpose of a test.