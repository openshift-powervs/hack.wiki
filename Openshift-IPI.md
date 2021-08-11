
## PowerVS IPI - Doc

> Note: The intention for this doc is to address instructions to install, todos, issues, anything we want to maintain as a running doc

### How to trigger ipi installer:

- Git clone and build the code
  ```shell
  $ git clone https://github.com/openshift-powervs/installer.git && cd installer
  $ go mod vendor
  $ ./hack/build.sh
  ```
- Set the environment variables
  ```shell
  export IBMID="mkumatag@in.ibm.com"
  export IBMID_PASSWORD=<API_KEY>
  export IBMCLOUD_REGION="lon"
  export IBMCLOUD_ZONE="lon04"
  export OPENSHIFT_INSTALL_RELEASE_IMAGE_OVERRIDE="quay.io/powercloud/openshift-release:4.9-powervs-202108060727"
  ```
- Create the installation directory and Install config file

```shell
$ mkdir ocp-test
$ vi ocp-test/install-config.yaml
```
```yaml
apiVersion: v1
baseDomain: scnl-ibm.com
compute:
- architecture: ppc64le
  hyperthreading: Enabled
  name: worker
  platform: {}
  replicas: 2
controlPlane:
  architecture: ppc64le
  hyperthreading: Enabled
  name: master
  platform: {}
  replicas: 3
metadata:
  name: <NAME OF THE CLUSTER>
networking:
  clusterNetwork:
  - cidr: 10.128.0.0/14
    hostPrefix: 23
  machineNetwork:
  - cidr: 10.0.0.0/16
  networkType: OpenShiftSDN
  serviceNetwork:
  - 172.30.0.0/16
platform:
  powervs:
    clusterOSImage: "https://art-rhcos-ci.s3.amazonaws.com/releases/rhcos-4.7-ppc64le/47.83.202102081610-0/ppc64le/rhcos-47.83.202102081610-0-metal.ppc64le.raw.gz"
    region: eu-gb
    #until GetSession() is updated: export IBMCLOUD_REGION=eu-gb
    zone: lon04
    #until GetSession() is updated: export IBMCLOUD_ZONE=lon04
    #userid:
    #apikey: "set IBMCLOUD_PASSWORD instead"
publish: External
pullSecret: '<PULL_SECRET FROM openshift.com sit>'
sshKey: '<SSH PUBLIC KEY>'
```
> Note: Fill in the correct values for `name` `pullSecret` `sshKey` in `install-config.yaml` file

> Note: `pullSecret` can be found from the following [link](https://console.redhat.com/openshift/install/power/user-provisioned)

- Create manifests

```shell
./bin/openshift-install create manifests --dir ocp-test
```

- Create `powervs-credentials` secret

```shell
export BASE64_API_KEY=$(echo -n $IBMID_PASSWORD | base64)
cat <<EOL > ocp-test/manifests/openshift-machine-api-powervs-credentials.yaml
apiVersion: v1
kind: Secret
metadata:
  name: powervs-credentials
  namespace: openshift-machine-api
type: Opaque
data:
  ibmcloud_api_key: ${BASE64_API_KEY}
EOL
```

- Trigger the installer
  ```shell
  ./bin/openshift-install create cluster --dir ocp-test
  ```

### Workarounds:

Set the kubeconfig file to access the OCP cluster via oc command

```shell
$ export KUBECONFIG=<dir>/auth/kubeconfig
```

#### Add worker nodes

- Accept all the pending crs
```shell
$ oc get csr -o name | xargs oc adm certificate approve
```

> Note: May need to accept 2-3 times.

- After that, you will see the nodes in the OCP cluster

```shell
$ oc get nodes
NAME                                  STATUS   ROLES    AGE     VERSION
rdr-mkumatag-ocp-77gqf-master-0       Ready    master   3h44m   v1.21.1+bff0221-1424-dirty-dirty
rdr-mkumatag-ocp-77gqf-master-1       Ready    master   3h44m   v1.21.1+bff0221-1424-dirty-dirty
rdr-mkumatag-ocp-77gqf-master-2       Ready    master   3h45m   v1.21.1+bff0221-1424-dirty-dirty
rdr-mkumatag-ocp-77gqf-worker-6tlvd   Ready    worker   20m     v1.21.1+bff0221-1424-dirty-dirty
rdr-mkumatag-ocp-77gqf-worker-vjnhh   Ready    worker   20m     v1.21.1+bff0221-1424-dirty-dirty
```