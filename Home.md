Welcome to the Rancher wiki!

***


Shepherd provides tools for writing integrations and validation tests. Shepherd manages interactions with the external services being tested and aids in cleaning up resources after a test is completed. 

Shepherd is organized into two disciplines: clients, and extensions. Shepherd consists of a few core libraries used to make it easy to write homologous tests. See [extensions](https://github.com/rancher/shepherd?tab=readme-ov-file#extensions) and [clients](https://github.com/rancher/shepherd?tab=readme-ov-file#clients) for more details.

***

### Concepts

#### Integration vs Validation
Integration tests - Don't require any external configuration or access to any other external services. These should also be short running as they will run on every PR within CI. Integration tests do not need access keys to cloud providers to run.

Validation tests - Require access to external services, and needs to a config file to run them.

#### Extensions
Extensions are functions that complete common operations used by tests. Extensions should not require much configuration or support multiple behaviors. Extensions should be simple enough that they can be used in many tests without needing to be tested themselves.

#### Clients
Clients are used to create the resources in the tests. The advantage of the cients is they register the cleanups with sessions, making resource cleanup trivial. There are three clients; the rancher client, dynamic client, and the k3d client. The rancher client is used to create resources on a rancher instance. Given a host url, and a bearer token the rancher client communicates directly with the rancher instance. The dynamic client is used as means of communication on a downstream cluster, and used for kubernete resource management on that cluster. The k3d client is used to create a minimal k3d cluster, this is to give the integration tests the ability to test against a downstream cluster.

#### Wait
Wait is used to monitor resources, and wait for specified conditions. There are multiple ways to wait for a resource. There is WatchWait that uses the watch.Interface of a resource to wait until the check function returns true. For more generic polling or waiting, the "k8s.io/apimachinery/pkg/util/wait" package can be used.

#### Sessions
Sessions are used to track resources created by tests. A session allows cleanup functions to be registered while it is open. Once a session is closed the cleanup functions will be called latest to oldest. Sessions should be closed after a set of tests that use the same resources is completed. This eliminates the need for each test to create and tear down its own resources allowing for more efficient reuse of some resources. When pared with a client sessions are a powerful tool that can track and cleanup any resource a tests creates with no additional work from the developer.

#### Configuration
Configuration is loaded from the yaml or json file described in CATTLE_TEST_CONFIG. Configuration objects are loaded from their associated key in the configuration file. Default values can also be set on configuration objects.

***


### Table of Contents

* [How to Use Shepherd For Testing][how-to-use-shepherd-for-testing]
  * [Generate Shepherd Version][generate-shepherd-version]
  * [How to Import Shepherd to Your Testing Project][how-to-import-shepherd-to-your-testing-project]
* [Running Tests Locally][running-tests-locally]
  * [Configuration File][configuration-file]
  * [Running Your Test with Your Configuration File][running-your-test-with-your-configuration]
* [Use Cases: Rancher][working-with-rancher]
  * [Rancher Release Validation Pipelines][release-validation-pipelines]


[how-to-use-shepherd-for-testing]: https://github.com/rancher/shepherd/wiki/How-to-Use-Shepherd-For-Testing
[generate-shepherd-version]: https://github.com/rancher/shepherd/wiki/How-to-Use-Shepherd-For-Testing#generate-shepherd-version
[how-to-import-shepherd-to-your-testing-project]: https://github.com/rancher/shepherd/wiki/How-to-Use-Shepherd-For-Testing#how-to-import-shepherd-to-your-testing-project
[how-to-test-remote-changes-with-shepherd-and-your-testing-project]: https://github.com/rancher/shepherd/wiki/How-to-Use-Shepherd-For-Testing#how-to-test-remote-changes-with-shepherd-and-your-testing-project
[how-to-work-locally-with-shepherd-and-your-testing-project]: https://github.com/rancher/shepherd/wiki/How-to-Use-Shepherd-For-Testing#how-to-work-locally-with-shepherd-and-your-testing-project


[running-tests-locally]: https://github.com/rancher/shepherd/wiki/Running-Tests-Locally
[running-your-test-with-your-configuration]: https://github.com/rancher/shepherd/wiki/Running-Tests-Locally#running-your-test-with-your-configuration-file
[configuration-file]: https://github.com/rancher/shepherd/wiki/Running-Tests-Locally#configuration-file


[working-with-rancher]:https://github.com/rancher/shepherd/wiki/Working-with-Rancher
[release-validation-pipelines]: https://github.com/rancher/shepherd/wiki/Working-With-Rancher:-Release-Validation-Pipelines
