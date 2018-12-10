The provisioning config file allows the user to override the defaults used by the provisioner to get machines. Some of these are expected to be overwritten, since they are mandatory for the provisioner environment to be set up properly. Others are completely optional.

## Getting a Overwritable ProvisioningConfig
You can get the config from through the `MAQEAPI` object, as shown below.
```
def config = MAQEAPI.v1.getProvisioningConfig(this)
```
For here, you can overwrite the variable as follows.
```
config.variableName = variableValue
```

A few of these variables have an _Overwrites Default_ variable that can be used to change the default at runtime. This is most commonly done through the `params` object, which is exposed to the job via the build parameters. Others you can overwrite using the `env` object, which can be added in the Jenkins `configure` settings.

## Configurable Variables
### version
* _Available Since_: `v0.2`
* _Default Value_: `v1.2.1`
* _Description_: `Provisioner version`
* _Required_: `true`
* _Type_: `String`

### cloudName
* _Available Since_: `v0.2`
* _Default Value_: `openshift`
* _Description_: `Jenkins kubernetes cloud name`
* _Required_: `true`
* _Type_: `String`

### jobgroup
* _Available Since_: `v0.2`
* _Default Value_: `''`
* _Description_: `Job group for Beaker provisioning.`
* _Required_: `true`
* _Type_: `String`

### hostrequires
* _Available Since_: `v0.2`
* _Default Value_: `[]`
* _Description_: `Host requirements to pass to linchpin`
* _Required_: `false`
* _Type_: `List<HashMap>`

### tenant
* _Available Since_: `v0.2`
* _Default Value_: `redhat-multiarch-qe`
* _Description_: `name of Openshift tenant to pull provisioning image from.`
* _Required_: `true`
* _Type_: `String`

### dockerUrl
* _Available Since_: `v0.2`
* _Default Value_: `172.30.1.1:5000`
* _Description_: `docker url to pull provisioning image from.`
* _Required_: `true`
* _Type_: `String`

### provisioningImage
* _Available Since_: `v0.2`
* _Default Value_: `provisioner`
* _Description_: `name of provisioning image. Can include tag name.`
* _Required_: `true`
* _Type_: `String`

### provisioningRepoUrl
* _Available Since_: `v0.2`
* _Default Value_: `https://github.com/redhat-multiarch-qe/multiarch-ci-libraries'`
* _Description_: `Provisioning repo url`
* _Required_: `false`
* _Type_: `String`

### provisioningRepoRef
* _Available Since_: `v0.2`
* _Default Value_: [version](#version)
* _Description_: `Provisioning repo ref`
* _Required_: `false`
* _Type_: `String`

### provisioningWorkspaceDir
* _Available Since_: `v0.2`
* _Default Value_: `workspace`
* _Description_: `Provisioning workspace location (needed for Linchpin). This can reference a relative path in the above repo or it can reference a relative path that already exists in the current directory`
* _Required_: `true`
* _Type_: `String`

### hostTypePriority
* _Available Since_: `v1.2.0`
* _Default Value_: `[]`
* _Description_: `The default priority order for provisioning host types. Empty array means that no order is specified.`
* _Required_: `true`
* _Type_: `String`

### providerPriority
* _Available Since_: `v1.2.0`
* _Default Value_: `[]`
* _Description_: `The default priority order for provisioning provider types. Empty array means that no order is specified.`
* _Required_: `true`
* _Type_: `String`

### provisionerPriority
* _Available Since_: `v1.2.0`
* _Default Value_: `[]`
* _Description_: `The default priority order for provisioner types. Empty array means that no order is specified.`
* _Required_: `true`
* _Type_: `String`

### krbPrincipalCredentialId
* _Available Since_: `v1.0`
* _Default Value_: `redhat-multiarch-qe-krbprincipal`
* _Description_: `Id of the the Jenkins credential for the Kerberos principal needed for Beaker authentication.`
* _Required_: `true`
* _Type_: `String`

### keytabCredentialId
* _Available Since_: `v0.2`
* _Default Value_: `redhat-multiarch-qe-keytab`
* _Description_: `ID of Jenkins credential for keytab needed for Beaker authentication.`
* _Required_: `true`
* _Type_: `String`

### krbConfCredentialId
* _Available Since_: `v1.0`
* _Default Value_: `redhat-multiarch-qe-krbconf`
* _Description_: `ID of the Jenkins credential for the krb conf needed for Beaker authentication.`
* _Required_: `true`
* _Type_: `String`

### bkrConfCredentialId
* _Available Since_: `v1.0`
* _Default Value_: `redhat-multiarch-qe-bkrconf`
* _Description_: `ID of the Jenkins credential for the bkr conf needed for Beaker authentication.`
* _Required_: `true`
* _Type_: `String`

### sshPrivKeyCredentialId
* _Available Since_: `v0.2`
* _Default Value_: `redhat-multiarch-qe-sshprivkey`
* _Description_: `ID of Jenkins credential for SSH private key to will be copied to provisioned resource. *** This must be the same as what was added to Beaker ***`
* _Required_: `true`
* _Type_: `String`

### sshPubKeyCredentialId
* _Available Since_: `v0.2`
* _Default Value_: `redhat-multiarch-qe-sshpubkey`
* _Description_: `ID of Jenkins credential for SSH public key to will be copied to provisioned resource *** This must be the same as what was added to Beaker ***`
* _Required_: `true`
* _Type_: `String`

### jenkinsSlaveCredentialId
* _Available Since_: `v0.2`
* _Default Value_: `jenkins-slave-credentials`
* _Description_: `ID of the Jenkins credential for the username and password used by cinch to connect the provisioned host to the Jenkins master`
* _Required_: `false`
* _Type_: `String`

### jenkinsMasterUrl
* _Available Since_: `v0.2`
* _Default Value_: `''`
* _Description_: `URL of the Jenkins master that cinch will use to connect the provisioned host as a slave.`
* _Overwrites Default_: `env.JENKINS_MASTER_URL`
* _Required_: `false`
* _Type_: `String`

### jswarmExtraArgs
* _Available Since_: `v0.2`
* _Default Value_: `''`
* _Description_: `Extra arguments passed to the jswarm call. Allows for the connection to be tunneled in the case of an OpenShift hosted Jenkins.`
* _Overwrites Default_: `env.JSWARM_EXTRA_ARGS`
* _Required_: `false`
* _Type_: `String`

### mode
* _Available Since_: `v1.2.0`
* _Default Value_: `SSH`
* _Description_: `How Jenkins should connect to the provisioned host. Replaces runOnSlave.`
* _Required_: `true`
* _Type_: `String`
* _Valid Values_: `SSH`, `JNLP`

### installAnsible
* _Available Since_: `v0.2`
* _Default Value_: `true`
* _Description_: `Whether Ansible should be installed on the provisioned host.`
* _Required_: `true`
* _Type_: `Boolean`
* _Valid Values_: `true`, `false`

### installCredentials
* _Available Since_: `v1.0`
* _Default Value_: `true`
* _Description_: `Whether the ssh keypair and kerberos keytab should be installed on the provisioned host.`
* _Required_: `true`
* _Type_: `Boolean`
* _Valid Values_: `true`, `false`

### installRhpkg
> Installing RHPKG requires installCredentials to be true. Also, when calling RHPKG, the default user is pulled from Kerberos, so you may need to override it to match the user whose keys are installed. In the Multi-Arch QE Jenkins environment, this means passing `--user jenkins` to the RHPKG calls.
* _Available Since_: `v1.0`
* _Default Value_: `false`
* _Description_: `Whether rhpkg should be installed on the provisioned host.`
* _Required_: `true`
* _Type_: `Boolean`
* _Valid Values_: `true`, `false`

## Deprecated

### krbPrincipal
* _Available In Versions_: `v0.2`
* _Default Value_: `jenkins/multiarch-qe-jenkins.rhev-ci-vms.eng.rdu2.redhat.com`
* _Description_: `Kerberos principal for Beaker authentication.`
* _Required_: `true`
* _Type_: `String`
* _Valid Values_: `Kerberos Principal`

### runOnSlave
* _Available In Versions_: `v0.2` to `v1.2.0`
* _Default Value_: `true`
* _Description_: `Whether the closure should be run on directly on the provisioned host.`
* _Overwrites Default_: ``
* _Required_: `true`
* _Type_: `Boolean`
* _Valid Values_: `true`, `false`
