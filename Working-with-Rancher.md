Shepherd can be used in validation and integration tests.
This section covers Shepherd's usages in the release tests and integration tests on Rancher.
Shepherd can be implemented in any Kubernetes project, however its main focus and examples are going to be on Rancher.

Before starting to read this section, please read below:

- [ ] [How to use Shepherd for Testing][how-to-use-shepherd]

- [ ] [Running Tests Locally][running-tests-locally]

## Infrastructure and Pipelines

Infrastructure and Pipelines are strongly related to the Shepherd as it is a testing framework.

### Integration

Rancher uses [Drone][drone-repo] pipeline and [Dapper containers][dapper-repo]. Existing tests happen against [v2prov][v2prov-setup] downstream clusters or Rancher local clusters.
As a Shepherd de facto standard, it needs a configuration file. The configuration setup happens before the v2prov downstream cluster is up.

After the setup is completed, the suites inside this directory run sequentially. You can learn more about this step, [here][go-integration-tests-in-CI].

More information can be found [integration tests documentation][integration-tests-docs].

### Validation

Validation tests on Rancher are the tests that run on demand.
Because of this, to run validation tests, and release pipelines, Jenkins pipelines are being used on Rancher,
you can check some pipeline examples [here][pipeline-dir].
These tests can run recurringly in the [recurring pipeline][pipeline-recurring] if their tags and flags are set.

Validation tests can run against actual environments, docker-like environments - such as integration testing.
Creating or setting an environment as desired is achieved by using the Corral.
[Corral][corral-repo] is the main infrastructure tool for these validation pipelines.
And different environments are part of the [Corral Packages][corral-packages-repo] repository.

## Integration Tests

Integration Tests can be found in [v2/integration][rancher-v2-integration].  To run these tests, a configuration file is required. Learn more about configuration files, [here][configuration-docs]. 

Integration tests usually run in a CI environment with the given rules. These test can run run on demand like the validation tests as well.

Unlike the validation tests, the only necessary setup is this configuration file. You can learn more about [the difference between integration and validation tests][integration-vs-validation].

## Validation Tests

Before starting to read this section, you can learn more about infrastructure and pipeline tools that are used for the validation tests [here][pipeline-infra-validation-section].

Validation Tests are divided into two different subcategories:

- Standalone Validation Tests
- Release Validation Pipelines

### Standalone Validation Tests

As mentioned previously, the validation test examples are given with Rancher tests. These Rancher validation tests can be found in the [v2/validation][rancher-v2-validation] directory in the Rancher repository. These tests run on demand and require external services —for example, a Rancher instance with a downstream cluster with a cloud provider.

To run these tests, a configuration file is required. Learn more about configuration files, [here][configuration-docs].

After these two necessary steps; Configuration and the External Service or Setup, you can run these suites or test cases within a suite as normal Go tests.

### Release Validation Pipelines

Release Validation Pipelines are pipelines that include multiple stages to set the environment, 
do some necessary preparation steps before running the test runs, and run standalone tests in a designed flow.

You can read more about Pipeline Packages and Release Validation Pipelines, [here][pipeline-package-and-release-validation-docs].



[how-to-use-shepherd]: https://github.com/rancher/shepherd/wiki/How-to-Use-Shepherd-For-Testing
[running-tests-locally]: https://github.com/rancher/shepherd/wiki/Running-Tests-Locally

[drone-repo]: https://github.com/rancher/rancher/blob/release/v2.9/.drone.yml
[dapper-repo]: https://github.com/rancher/dapper
[v2prov-setup]: https://github.com/rancher/rancher/blob/release/v2.9/tests/v2prov/cluster/clusters.go

[pipeline-dir]: https://github.com/rancher/rancher/tree/release/v2.9/tests/v2/validation
[pipeline-recurring]: https://github.com/rancher/rancher/blob/release/v2.9/tests/v2/validation/Jenkinsfile.recurring
[corral-repo]: https://github.com/rancherlabs/corral
[corral-packages-repo]: https://github.com/rancherlabs/corral-packages

[pipeline-infra-validation-section]: #infrastructure-and-pipelines
[rancher-v2-validation]: https://github.com/rancher/rancher/tree/release/v2.9/tests/v2/validation
[rancher-v2-integration]: https://github.com/rancher/rancher/tree/release/v2.9/tests/v2/integration
[go-integration-tests-in-CI]: https://github.com/rancher/rancher/blob/release/v2.9/scripts/test#L151-L165
[integration-tests-docs]: https://github.com/rancher/rancher/tree/release/v2.9/tests/v2/integration#integration-tests
[configuration-docs]: https://github.com/rancher/shepherd/wiki/Running-Tests-Locally#configuration-file
[integration-vs-validation]: https://github.com/rancher/shepherd?tab=readme-ov-file#integration-vs-validation
[pipeline-package-and-release-validation-docs]: placeholder
