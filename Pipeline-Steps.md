These pipeline steps were added in v1.0 to increase the ease of common functions used alongside the [[Test Template|https://github.com/redhat-multiarch-qe/multiarch-ci-test-template/wiki]].

## archiveOutput
This step was added in release v1.0 to simplify the archiving of [[ansible|https://github.com/RedHat-MultiArch-QE/multiarch-ci-test-template/wiki/Adding-a-New-Ansible-Playbook-Test]] and [[script|https://github.com/RedHat-MultiArch-QE/multiarch-ci-test-template/wiki/Adding-a-New-Script-Test]] tests.

This step takes no arguments.

## downloadTests
This step was adding in release v1.0 to simplify the downloading of [[ansible|https://github.com/RedHat-MultiArch-QE/multiarch-ci-test-template/wiki/Adding-a-New-Ansible-Playbook-Test]] and [[script|https://github.com/RedHat-MultiArch-QE/multiarch-ci-test-template/wiki/Adding-a-New-Script-Test]] tests.

This step takes no arguments.

## getRPMFromCIMessage
This step was added in release v1.0 to make it easy to install packages referenced by brew. It was removed in release v1.2.0 since the CI messages changed.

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