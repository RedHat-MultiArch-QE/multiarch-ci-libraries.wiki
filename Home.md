# Getting Started
Once the libraries have been [installed](#installing-the-libraries), you can access the `TestUtils` object to call into the automated scripts. There are three basic functions: `getProvisioningConfig`, `runTest`, and `runParallelMultiArchTest`.

## Installing the Libraries
In your Jenkinsfile, you'll want to add the following block
```
library(
  changelog: false,
  identifier: "multiarch-ci-libraries@${params.LIBRARIES_REF}",
  retriever: modernSCM([$class: 'GitSCMSource',remote: "${params.LIBRARIES_REPO}"])
)
```
This assumes you'll be supplying the repository name and URL via the job parameters.

## Getting the Provisioning Config
Now that you've installed the libraries, the first thing you'll want to do is fetch the ProvioningConfig object. This object and its options are described in the [[Provisioning Configuration]] page.

# TestUtils Functions
These static functions are available through the TestUtils class.

## TestUtils.runTest
If you're looking to run a test on a single architecture, you can use the TestUtils.runTest function.

As of release v1.0, this function has 6 parameters. The `postTest` parameter is optional in order to maintain compatibility with previous releases.

### script
* _Description_: Usually this is just the "this" object of your test. It gives the library access to pipeline steps such as `sh`.
* _Type_: `WorkflowScript`

### arch
* _Description_: Specifies the arch to run the test on.
* _Type_: `String`
* _Valid Values_: `x86_64`, `ppc64le`, `aarch64`, `s390x`

### config
* _Description_: The ProvisioningConfig object. See [[Provisioning Configuration]]
* _Type_: `com.redhat.multiarch.ci.provisioner.ProvisioningConfig`

### test
* _Description_: Closure that takes a single parameter of type `com.redhat.multiarch.ci.provisioner.Host` and wraps your test.
* _Type_: `Closure`

### onTestFailure
* _Description_: Closure that takes a two parameters. The first is of type `com.redhat.multiarch.ci.provisioner.Host`, and the second is of type `Exception`. This is called in the situation that your test closure fails.
* _Type_: `Closure`

### postTest
* _Description_: Closure that is run after the test. It takes no parameters, and does nothing by default.
* _Optional_: `true`
* _Type_: `Closure`

## TestUtils.runParallelMultiArchTest
If you're looking to run a test on a multiple architectures in parallel, you can use the TestUtils.runParallelMultiArchTest function.

This function has 6 parameters.

### script
* _Description_: Usually this is just the "this" object of your test. It gives the library access to pipeline steps such as `sh`.
* _Type_: `WorkflowScript`

### arches
* _Description_: Specifies a comma separated list of arches to run the test on.
* _Type_: `List<String>`
* _Valid Values_: `A non-empty subset of ['x86_64', 'ppc64le', 'aarch64', 's390x']`

### config
* _Description_: The ProvisioningConfig object. See [[Provisioning Configuration]]
* _Type_: `com.redhat.multiarch.ci.provisioner.ProvisioningConfig`

### test
* _Description_: Closure that takes a single parameter of type `com.redhat.multiarch.ci.provisioner.Host` and wraps your test.
* _Type_: `Closure`

### onTestFailure
* _Description_: Closure that takes a two parameters. The first is of type `com.redhat.multiarch.ci.provisioner.Host`, and the second is of type `Exception`. This is called in the situation that your test closure fails.
* _Type_: `Closure`

### postTest
* _Description_: Closure that is run after the individual arch tests. It runs in its own provisioning container. It takes no parameters, and does nothing by default.
* _Optional_: `true`
* _Type_: `Closure`

## TestUtils.testWrapper
If the arch test specific functions don't solve you use case, you can use test wrapper to spin up a provisioning container and run a closure on it. The function is available in release v1.0 and above.

This function has 3 parameters.

### script
* _Description_: Usually this is just the "this" object of your test. It gives the library access to pipeline steps such as `sh`.
* _Type_: `WorkflowScript`

### config
* _Description_: The ProvisioningConfig object. See [[Provisioning Configuration]]
* _Type_: `com.redhat.multiarch.ci.provisioner.ProvisioningConfig`

### test
* _Description_: Closure that takes no parameters and wraps your test.
* _Type_: `Closure`

# Pipeline Steps
These pipeline steps were added in v1.0 to increase the ease of common functions used alongside the [[Test Template|https://github.com/redhat-multiarch-qe/multiarch-ci-test-template/wiki]].

## archiveOutput
This step was added in release v1.0 to simplify the archiving of [[ansible|https://github.com/RedHat-MultiArch-QE/multiarch-ci-test-template/wiki/Adding-a-New-Ansible-Playbook-Test]] and [[script|https://github.com/RedHat-MultiArch-QE/multiarch-ci-test-template/wiki/Adding-a-New-Script-Test]] tests.

This step takes no arguments.

## downloadTests
This step was adding in release v1.0 to simplify the downloading of [[ansible|https://github.com/RedHat-MultiArch-QE/multiarch-ci-test-template/wiki/Adding-a-New-Ansible-Playbook-Test]] and [[script|https://github.com/RedHat-MultiArch-QE/multiarch-ci-test-template/wiki/Adding-a-New-Script-Test]] tests.

This step takes no arguments.

## getRPMFromCIMessage
This step was added in release v1.0 to make it easy to install packages referenced by brew.

It takes 2 parameters.
### message
* _Description_: The CI_MESSAGE that was passed to the job.
* _Type_: `String`
### arch
* _Description_: The architecture of the host the packages are being installed on (for builds that have arch specific packages.
* _Type_: `String`

## getTaskId
The step was added in release v1.0 to make it easy to extract the build ID of a brew task.

It takes one parameter.
### message
* _Description_: The CI_MESSAGE that was passed to the job.
* _Type_: `String`

## installBrewPkgs
This step was added in release v1.0 to make it easy to install packages from brew via the brew task ID or parsing the CI message.

This step takes one parameter.
### params
* _Description_: The params object that was passed to the job.
* _Type_: `Groovy Object`

## runTests
This step was adding in release v1.0 to simplify the running of [[ansible|https://github.com/RedHat-MultiArch-QE/multiarch-ci-test-template/wiki/Adding-a-New-Ansible-Playbook-Test]] and [[script|https://github.com/RedHat-MultiArch-QE/multiarch-ci-test-template/wiki/Adding-a-New-Script-Test]] tests.

This step takes two arguments.
### config
* _Description_: The ProvisioningConfig object. See [[Provisioning Configuration]]
* _Type_: `com.redhat.multiarch.ci.provisioner.ProvisioningConfig`
### host
* _Description_: The provisioned host object. See [[Provisioning Output]]
* _Type_: `com.redhat.multiarch.ci.provisioner.Host`