This section explains how to run the tests locally and accepts you've read and followed the below sections:

- [ ] [How to use Shepherd for Testing][how-to-use-shepherd]

## Configuration File

The configuration file is a necessary file to run the tests that use Shepherd, the file format can be in either YAML or JSON.
This file contains information about your testing environment and preferences.

It can be existing fields that are used in the tests; to name a few, rancher server hostname or admin token, test cluster provisioning options, choosing what cluster to upgrade, choosing a cluster to run RBAC or charts tests.

When adding a new test, you can add new fields to this configuration that are going to be used in your tests; you can also modify, or directly use the existing ones.

### Creating Your First Configuration File

> Before starting: This section needs a running Rancher Server, it can be an HA instance or a Rancher Docker.

The starting point to create your first configuration is the [shepherd client's parent field][shepherd-client-field] which includes your rancher server related information:

```
rancher:
  adminPassword: <string>
  adminToken: <string>
  caCerts: <string>
  caFile: <string>
  cleanup: <bool>
  clusterName: <string>
  host: <string>
  insecure: <bool>
  shellImage: <string>
```

Whenever you use the shepherd client, the above `rancher` parent will need to be in your configuration file to instantiate the client.

1. Create a configuration file in the root dir
    `touch $HOME/my-first-cattle-config.yaml` 
2. Add your rancher instance host by editing this file `vim $HOME/my-first-cattle-config.yaml`:
    ```
    rancher:
      // After creating a rancher instance with host my-rancher-server-host.com or localhost
      host: myrancherserver.com
    ```
3.  The client needs an API token from your Rancher instance. 
This is a bearer token that you can create or use an existing one.
 To create your first token on your Rancher please follow [Rancher Docs - Creating API Keys][rancher-docs-creating-api].
Add your rancher instance API bearer token by editing this file `vim $HOME/my-first-cattle-config.yaml`:
    ```
    rancher:
      host: my-rancher-server-host.com 
      adminToken: my-new-generated-bearer-token
    ```
### Adding Your Configuration File as an Environment Variable

[Shepherd][link-to-shepherd] needs an environment variable called `CATTLE_TEST_CONFIG` to be set to run the tests.
 This environment variable is the path to your configuration file.

#### Exporting the environment variable in  terminal with Go Test Command

You can export `CATTLE_TEST_CONFIG` with the command `export CATTLE_TEST_CONFIG=$HOME/my-first-cattle-config.yaml` to run the tests with the go test command in your terminal. 

If you prefer to store this variable in your shell configuration you can add this command to your shell configuration file such as zshrc or bashrc.

#### Adding the environment variable on VSCode

For this section, you'll create a file that points to the environment variable.
This is one of the many ways, to name a few other approaches that this section won't cover; using `.env` file or setting this environment variable on your VSCode Personal Preferences Customization.


1. Create a `.zprofile` file in your testing project
2. Add your `CATTLE_TEST_CONFIG` path to this file as:
    ```
    export CATTLE_TEST_CONFIG=$HOME/my-first-cattle-config.yaml
    ```

## Running Your Test with Your Configuration File

Running your tests depends on what testing stack you are using in your testing project.

This section covers how to run the test suites in rancher/rancher with [testify suites][testify-suites].

### Running the tests in a terminal with Go Test Command

To run the test with the go test command, the configuration file environment variable has to be set. You can set it by following [this][exporting-the-environment-variable-in-terminal-with-go-test-command].

You can use the go test command to run a single test:

```
/usr/local/go/bin/go test -timeout <int> <s/m> ^TestProjectUserTestSuite/TestCreateNamespaceProjectMember$
 github.com/rancher/rancher/tests/v2/integration/projects -v
```

You can use the go test command to run the whole suite:

```
/usr/local/go/bin/go test -timeout <int> <s/m> ^TestProjectUserTestSuite$ github.com/rancher/rancher/tests/v2/integration/projects -v
```

### Running the tests on VSCode

> Before running the tests with VSCode, installing [Go in Visual Code][go-in-visual-code] extension is highly recommended.
This extension bundles many good and required Go-related LSP servers, Linters, Formatters, and Debugger.

To run the test with VSCode, the configuration file environment variable has to be set. You can set it by following [this][adding-the-environment-variable-on-vscode].

On top of each test and suite, there is an option to RUN or DEBUG them. You can use Run Test option.

[how-to-use-shepherd]: https://github.com/rancher/shepherd/wiki/How-to-Use-Shepherd-For-Testing 
[go-in-visual-code]: https://code.visualstudio.com/docs/languages/go
[testify-suites]: https://github.com/stretchr/testify?tab=readme-ov-file#suite-package
[rancher-docs-creating-api]: https://ranchermanager.docs.rancher.com/reference-guides/user-settings/api-keys#creating-an-api-key
[shepherd-client-field]: https://github.com/rancher/shepherd/blob/main/clients/rancher/config.go#L3-L17]
[link-to-shepherd]: https://github.com/rancher/shepherd
[adding-the-environment-variable-on-vscode]: https://github.com/rancher/shepherd/wiki/Running-Tests-Locally#adding-the-environment-variable-on-vscode
[exporting-the-environment-variable-in-terminal-with-go-test-command]: https://github.com/rancher/shepherd/wiki/Running-Tests-Locally#exporting-the-environment-variable-in--terminal-with-go-test-command