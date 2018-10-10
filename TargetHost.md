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
* _Available Since_: `v1.2.0`
* _Default Value_: `null`
* _Description_: `Host type specification`
* _Required_: `true`
* _Type_: `String`
* _Valid Values_: `BAREMETAL`,`VM`,`CONTAINER`

### typePriority
* _Available Since_: `v1.2.0`
* _Default Value_: `null`
* _Description_: `Host type priority list`
* _Required_: `true`
* _Type_: `List<String>`
* _Valid Values_: List of the following strings: `BAREMETAL`,`VM`,`CONTAINER`

### provider
* _Available Since_: `v1.2.0`
* _Default Value_: `null`
* _Description_: `Selected provider type`
* _Required_: `true`
* _Type_: `String`
* _Valid Values_: `OPENSHIFT`,`OPENSTACK`,`DUFFY`, `BEAKER`, `AWS`, `KUBEVIRT`

### providerPriority
* _Available Since_: `v1.2.0`
* _Default Value_: `null`
* _Description_: `Provider type priority list`
* _Required_: `true`
* _Type_: `List<String>`
* _Valid Values_: List of the following strings: `OPENSHIFT`,`OPENSTACK`,`DUFFY`, `BEAKER`, `AWS`, `KUBEVIRT`

### provider
* _Available Since_: `v1.2.0`
* _Default Value_: `null`
* _Description_: `Selected provisioner type`
* _Required_: `true`
* _Type_: `String`
* _Valid Values_: `LINCHPIN`,`OPENSHIFT`,`KUBEVIRT`

### provisionerPriority
* _Available Since_: `v1.2.0`
* _Default Value_: `null`
* _Description_: `Provisioner type priority list`
* _Required_: `true`
* _Type_: `List<String>`
* _Valid Values_: List of the following strings: `LINCHPIN`,`OPENSHIFT`,`KUBEVIRT`