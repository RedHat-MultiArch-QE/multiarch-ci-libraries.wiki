A call into the multiarch-ci-libraries exposes a Host object to the test that calls it. This is the primary mechanism for providing information about the library call back to the caller.

## Host Properties
### arch
* _Available Since_: `v0.2`
* _Default Value_: `null`
* _Description_: `Architecture of the host`
* _Required_: `true`
* _Type_: `String`
* _Valid Values_: `x86_64`,`ppc64le`,`aarch64`,`s390x`

### hostName
* _Available Since_: `v1.0`
* _Default Value_: `null`
* _Description_: `Name of the host`
* _Required_: `true`
* _Type_: `String`
* _Valid Values_: Domain Name / IP

### error
* _Available Since_: `v0.2`
* _Default Value_: `null`
* _Description_: `Any error that occurred during provisioning`
* _Required_: `false`
* _Type_: `String`

### name
* _Available Since_: `v0.2`
* _Default Value_: `null`
* _Description_: `Name of the host as it will appear in Jenkins`
* _Required_: Only when [runOnSlave](Provisioning-Configuration#runonslave) is `true`
* _Type_: `String`

### target
* _Available Since_: `v0.2`
* _Default Value_: `null`
* _Description_: `Target of the linchpin PinFile`
* _Required_: `true`
* _Type_: `String`

### inventory
* _Available Since_: `v0.2`
* _Default Value_: `null`
* _Description_: `Full path to the inventory file`
* _Required_: `true`
* _Type_: `String`

### initialized
* _Available Since_: `v0.2`
* _Default Value_: `false`
* _Description_: `Whether provisioning initialization was successful`
* _Required_: `true`
* _Type_: `Boolean`

### provisioned
* _Available Since_: `v0.2`
* _Default Value_: `false`
* _Description_: `Whether provisioning was successful`
* _Required_: `true`
* _Type_: `Boolean`

### connectedToMaster
* _Available Since_: `v0.2`
* _Default Value_: `false`
* _Description_: `Whether connecting the host to Jenkins via cinch was successful`
* _Required_: `true`
* _Type_: `Boolean`

### ansibleInstalled
* _Available Since_: `v0.2`
* _Default Value_: `false`
* _Description_: `Whether installing Ansible on the host was successful`
* _Required_: `true`
* _Type_: `Boolean`

### credentialsInstalled
* _Available Since_: `v1.0`
* _Default Value_: `false`
* _Description_: `Whether installing credentials on the host was successful`
* _Required_: `true`
* _Type_: `Boolean`

### rhpkgInstalled
* _Available Since_: `v1.0`
* _Default Value_: `false`
* _Description_: `Whether installing rhpkg on the host was successful`
* _Required_: `true`
* _Type_: `Boolean`