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

## The TestUtils.runTest Function
If you're looking to run a test on a single architecture, you can use the TestUtils.runTest function.

This function has 5 parameters.

### script
* _Description_: Usually this is just the "this" object of your test. It gives the library access to pipeline steps such as `sh`.
* _Type_: `WorkflowScript`

### arch
* _Description_: Specifies the arch to run the test on.
* _Type_: `String`
* _Valid Values_: `x86_64`, `ppc64le`, `aarch64`, `s390x`

### config
* _Description_: The ProvisioningConfig object. See [[Provisioning Configuration]]
* _Type_: `ProvisioningConfig`

### test
* _Description_: Closure that takes a single parameter of type `com.redhat.multiarch.ci.provisioner.Host` and wraps your test.
* _Type_: `Closure`

### onTestFailure
* _Description_: Closure that takes a two parameters. The first is of type `com.redhat.multiarch.ci.provisioner.Host`, and the second is of type `Exception`. This is called in the situation that your test closure fails.
* _Type_: `Closure`

## The TestUtils.runParallelMultiArchTest Function
If you're looking to run a test on a multiple architectures in parallel, you can use the TestUtils.runParallelMultiArchTest function.

This function has 5 parameters.

### script
* _Description_: Usually this is just the "this" object of your test. It gives the library access to pipeline steps such as `sh`.
* _Type_: `WorkflowScript`

### arches
* _Description_: Specifies a comma separated list of arches to run the test on.
* _Type_: `List<String>`
* _Valid Values_: `A non-empty subset of ['x86_64', 'ppc64le', 'aarch64', 's390x']`

### config
* _Description_: The ProvisioningConfig object. See [[Provisioning Configuration]]
* _Type_: `ProvisioningConfig`

### test
* _Description_: Closure that takes a single parameter of type `com.redhat.multiarch.ci.provisioner.Host` and wraps your test.
* _Type_: `Closure`

### onTestFailure
* _Description_: Closure that takes a two parameters. The first is of type `com.redhat.multiarch.ci.provisioner.Host`, and the second is of type `Exception`. This is called in the situation that your test closure fails.
* _Type_: `Closure`
