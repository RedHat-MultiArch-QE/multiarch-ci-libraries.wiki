The TargetHost object allows you to specify the properties and provisioning context of a host you will attempt to provision.

## TargetHost
### id
* _Available Since_: `v1.2.0`
* _Default Value_: `UUID.randomUUID()`
* _Description_: `ID for the host, so that it can be tracked in a DB.`
* _Required_: `true`
* _Type_: `String`
* _Valid Values_: `Any valid ID.`

### hostname
* _Available Since_: `v1.2.0`
* _Default Value_: `null`
* _Description_: `Name of the host`
* _Required_: `true`
* _Type_: `String`
* _Valid Values_: Domain Name / IP

### arch
* _Available Since_: `v0.2`
* _Default Value_: `null`
* _Description_: `Architecture of the host`
* _Required_: `true`
* _Type_: `String`
* _Valid Values_: `x86_64`,`ppc64le`,`aarch64`,`s390x`

### type
* _Available Since_: `v1.2.1`
* _Default Value_: `null`
* _Description_: `Host type specification`
* _Required_: `true`
* _Type_: `String`
* _Valid Values_: `BAREMETAL`,`VM`,`CONTAINER`, `UNKNOWN`

### distro
* _Available Since_: `v1.2.1`
* _Default Value_: `null`
* _Description_: `OS distro type`
* _Required_: `false`
* _Type_: `String`
* _Valid Values_: `RHEL-7.6`, `RHEL-ALT-7.4`, etc

### variant
* _Available Since_: `v1.2.1`
* _Default Value_: `null`
* _Description_: `OS variant type`
* _Required_: `false`
* _Type_: `String`
* _Valid Values_: `Server`, `Workstation`, `Client`, `ComputeNode`

### typePriority
* _Available Since_: `v1.2.0`
* _Default Value_: `null`
* _Description_: `Host type priority list`
* _Required_: `true`
* _Type_: `List<String>`
* _Valid Values_: List of the following strings: `BAREMETAL`,`VM`,`CONTAINER`

### provider
* _Available Since_: `v1.2.1`
* _Default Value_: `null`
* _Description_: `Selected provider type`
* _Required_: `true`
* _Type_: `String`
* _Valid Values_: `OPENSHIFT`,`OPENSTACK`,`DUFFY`, `BEAKER`, `AWS`, `KUBEVIRT`, `UNKNOWN`

### providerPriority
* _Available Since_: `v1.2.0`
* _Default Value_: `null`
* _Description_: `Provider type priority list`
* _Required_: `true`
* _Type_: `List<String>`
* _Valid Values_: List of the following strings: `OPENSHIFT`,`OPENSTACK`,`DUFFY`, `BEAKER`, `AWS`, `KUBEVIRT`

### provisioner
* _Available Since_: `v1.2.1`
* _Default Value_: `null`
* _Description_: `Selected provisioner type`
* _Required_: `true`
* _Type_: `String`
* _Valid Values_: `LINCHPIN`,`OPENSHIFT`,`KUBEVIRT`, `NOOP`

### provisionerPriority
* _Available Since_: `v1.2.0`
* _Default Value_: `null`
* _Description_: `Provisioner type priority list`
* _Required_: `true`
* _Type_: `List<String>`
* _Valid Values_: List of the following strings: `LINCHPIN`,`OPENSHIFT`,`KUBEVIRT`

### bkrHostRequires
* _Available Since_: `v1.2.1`
* _Default Value_: `null`
* _Description_: `Beaker hostrequires specification. Overrides (config.hostrequires)[https://github.com/RedHat-MultiArch-QE/multiarch-ci-libraries/wiki/Provisioning-Configuration#hostrequires]`
* _Required_: `false`
* _Type_: `List<Map>`
* _Valid Values_: See [Test Template docs](https://github.com/RedHat-MultiArch-QE/multiarch-ci-test-template/wiki/Requesting-Specific-Hosts,-System-Pools,-or-Bare-Metal) for examples.

### bkrJobGroup
* _Available Since_: `v1.2.1`
* _Default Value_: `null`
* _Description_: `Beaker job group. Overrides (config.jobgroup)[https://github.com/RedHat-MultiArch-QE/multiarch-ci-libraries/wiki/Provisioning-Configuration#jobgroup]`
* _Required_: `false`
* _Type_: `String`
* _Valid Values_: `A String matching a beaker group.`

### bkrKsMeta
* _Available Since_: `v1.2.1`
* _Default Value_: `null`
* _Description_: `Beaker kickstart file metadata.`
* _Required_: `false`
* _Type_: `String`
* _Valid Values_: `Valid kickstart metadata`

### bkrMethod
* _Available Since_: `v1.2.1`
* _Default Value_: `null`
* _Description_: `Beaker installation method.`
* _Required_: `false`
* _Type_: `String`
* _Valid Values_: `nfs`, `ftp`

### reserveDuration
* _Available Since_: `v1.2.1`
* _Default Value_: `null`
* _Description_: `Reservation duration in seconds. Zero implies infinite reservation.`
* _Required_: `false`
* _Type_: `Integer`
* _Valid Values_: `Integer >= 0`

### scriptParams
* _Available Since_: `v1.2.1`
* _Default Value_: `null`
* _Description_: `Parameters to pass to the script tests.`
* _Required_: `false`
* _Type_: `String`
* _Valid Values_: `String parameters for a shell script`

### remoteUser
* _Available Since_: `v1.2.2`
* _Default Value_: `root`
* _Description_: `Username used to connect to the remote host in SSH mode.`
* _Required_: `false`
* _Type_: `String`
* _Valid Values_: `Valid string username`

### inventoryVars
* _Available Since_: `v1.2.2`
* _Default Value_: `[:]`
* _Description_: `A map of variable names to values that get set for the TargetHost in the inventory file.`
* _Required_: `false`
* _Type_: `Map`
* _Valid Values_: `A map of names to values, which are usually of type String.`

## Deprecated
### type
* _Deprecated In_: `v1.2.1`
* _Available Since_: `v1.2.0`
* _Default Value_: `null`
* _Description_: `Host type specification`
* _Required_: `true`
* _Type_: `String`
* _Valid Values_: `BAREMETAL`,`VM`,`CONTAINER`

### provider
* _Deprecated In_: `v1.2.1`
* _Available Since_: `v1.2.0`
* _Default Value_: `null`
* _Description_: `Selected provider type`
* _Required_: `true`
* _Type_: `String`
* _Valid Values_: `OPENSHIFT`,`OPENSTACK`,`DUFFY`, `BEAKER`, `AWS`, `KUBEVIRT`

### provisioner
* _Deprecated In_: `v1.2.1`
* _Available Since_: `v1.2.0`
* _Default Value_: `null`
* _Description_: `Selected provisioner type`
* _Required_: `true`
* _Type_: `String`
* _Valid Values_: `LINCHPIN`,`OPENSHIFT`,`KUBEVIRT`