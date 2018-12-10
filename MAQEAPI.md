These static functions are available through the MAQEAPI class. In versions of the libraries up to and including v1.1, this variable was called `TestUtils`, and the version specification was assumed to be `v1`, so calling `MAQEAPI.v1.runTest` would be `TestUtils.runTest`.

# API Version 1
This encapsulates the functions available and supported throughout the v1.y.z release life-cycle of the multiarch-ci-libraries.

## MAQEAPI.v1.getProvisioningConfig
This function serves as the main way to get a provisioning configuration that will be used in the other API functions. The function has been available since v1.0.

### script
* _Description_: Usually this is just the "this" object of your test. This captures the params and environment variable defaults.
* _Type_: `WorkflowScript`

## MAQEAPI.v1.runTest
If you're looking to run a test on a single architecture, you can use the MAQEAPI.runTest function.
> **_IMPORTANT NOTE_**  
> This function is broken in version v1.0. If you are on v1.0, please use [runParallelMultiArchTest](#testutilsrunparallelmultiarchtest) instead.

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
* _Type_: `com.redhat.ci.provisioner.ProvisioningConfig`

### test
* _Description_: Closure that takes a single parameter of type `com.redhat.ci.hosts.ProvisionedHost` and wraps your test.
* _Type_: `Closure`

### onFailure
* _Description_: Closure that takes a two parameters. The first is of type `com.redhat.ci.hosts.ProvisionedHost`, and the second is of type `Exception`. This is called in the situation that your test closure fails.
* _Type_: `Closure`

### postRun
* _Description_: Closure that is run after the test. It takes no parameters, and does nothing by default.
* _Optional_: `true`
* _Type_: `Closure`

## MAQEAPI.v1.runParallelMultiArchTest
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
* _Type_: `com.redhat.ci.provisioner.ProvisioningConfig`

### test
* _Description_: Closure that takes a single parameter of type `com.redhat.ci.hosts.ProvisionedHost` and wraps your test.
* _Type_: `Closure`

### onFailure
* _Description_: Closure that takes a two parameters. The first is of type `com.redhat.ci.hosts.ProvisionedHost`, and the second is of type `Exception`. This is called in the situation that your test closure fails.
* _Type_: `Closure`

### postRun
* _Description_: Closure that is run after the individual arch tests. It runs in its own provisioning container. It takes no parameters, and does nothing by default.
* _Optional_: `true`
* _Type_: `Closure`

## MAQEAPI.v1.testWrapper
If the arch test specific functions don't solve you use case, you can use test wrapper to spin up a provisioning container and run a closure on it. The function is available in release v1.0 and above.

This function has 3 parameters.

### script
* _Description_: Usually this is just the "this" object of your test. It gives the library access to pipeline steps such as `sh`.
* _Type_: `WorkflowScript`

### config
* _Description_: The ProvisioningConfig object. See [[Provisioning Configuration]]
* _Type_: `com.redhat.ci.provisioner.ProvisioningConfig`

### test
* _Description_: Closure that takes no parameters and wraps your test.
* _Type_: `Closure`

## MAQEAPI.v1.runTest
Version `v1.2.0` adds a new way to define your target host. If you're looking to run a test on a single architecture, you can now use the MAQEAPI.runTest function. This function has 6 parameters. The `postTest` parameter is optional to align with the other runTest functions.

### script
* _Description_: Usually this is just the "this" object of your test. It gives the library access to pipeline steps such as `sh`.
* _Type_: `WorkflowScript`

### target
* _Description_: Specifies the aspects of the [[TargetHost]] to provision.
* _Type_: `TargetHost`

### config
* _Description_: The ProvisioningConfig object. See [[Provisioning Configuration]]
* _Type_: `com.redhat.ci.provisioner.ProvisioningConfig`

### test
* _Description_: Closure that takes a single parameter of type `com.redhat.ci.hosts.ProvisionedHost` and wraps your test.
* _Type_: `Closure`

### onFailure
* _Description_: Closure that takes a two parameters. The first is of type `com.redhat.ci.hosts.ProvisionedHost`, and the second is of type `Exception`. This is called in the situation that your test closure fails.
* _Type_: `Closure`

### postRun
* _Description_: Closure that is run after the test. It takes no parameters, and does nothing by default.
* _Optional_: `true`
* _Type_: `Closure`

## MAQEAPI.v1.runTest
Version `v1.2.0` adds a new way to define a list of target hosts. If you're looking to run a test on several single hosts with differing configuration such as architecture, you can use the new version of the MAQEAPI.runTest function. This function has 6 parameters. The `postTest` parameter is optional to align with the other runTest functions.

### script
* _Description_: Usually this is just the "this" object of your test. It gives the library access to pipeline steps such as `sh`.
* _Type_: `WorkflowScript`

### targets
* _Description_: A list of the [[TargetHost]] objects to provision.
* _Type_: `List<TargetHost>`

### config
* _Description_: The ProvisioningConfig object. See [[Provisioning Configuration]]
* _Type_: `com.redhat.ci.provisioner.ProvisioningConfig`

### test
* _Description_: Closure that takes a single parameter of type `com.redhat.ci.hosts.ProvisionedHost` and wraps your test.
* _Type_: `Closure`

### onFailure
* _Description_: Closure that takes a two parameters. The first is of type `com.redhat.ci.hosts.ProvisionedHost`, and the second is of type `Exception`. This is called in the situation that your test closure fails.
* _Type_: `Closure`

### postRun
* _Description_: Closure that is run after the test. It takes no parameters, and does nothing by default.
* _Optional_: `true`
* _Type_: `Closure`

## MAQEAPI.v1.newTargetHost
Version `v1.2.1` adds a wrapper for the TargetHost constructor. An issue with Jenkins has been preventing dynamically loaded shared libraries for being able to call library object constructors, so this gets around this limitation.

### map
* _Description_: A map containing the keys and values of a [TargetHost](#TargetHost) object.
* _Type_: `Map`