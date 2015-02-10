# Testing  

To ensure the correct working of the PowerMatcher, unit tests have been written that cover the essential classes of the API and Core bundles. These tests are located in the test folder of their respective bundle. These tests can be ran in bulk by running the test suites. Any new unit tests should be added to these suites, to ensure that running the suite covers the whole range of tests.

## Integration testing
A series of test has been ported from the previouw PowerMatcher code that, when run together, form a series of integration tests. These tests have been put under net.powermatcher.integrationTests. The integration tests can be ran in bulk by running the IntegrationTestSuite.