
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
  export OPENSHIFT_INSTALL_RELEASE_IMAGE_OVERRIDE="quay.io/powercloud/openshift-release:4.9-powervs-20210804"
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
  
- Trigger the installer
  ```shell
  ./bin/openshift-install create cluster --dir ocp-test
  ```

### Workarounds:

Set the kubeconfig file to access the OCP cluster via oc command

```shell
$ export KUBECONFIG=<dir>/auth/kubeconfig
```

#### Missing powervs-credentials-secret
Fix:


Create the following resource
```shell
# base64 of API KEY
$ export BASE64_API_KEY=$(echo -n $IBMID_PASSWORD | base64)

$ cat <<EOL > openshift-machine-api-powervs-credentials.yaml
apiVersion: v1
kind: Secret
metadata:
  name: powervs-credentials
  namespace: openshift-machine-api
type: Opaque
data:
  ibmcloud_api_key: ${BASE64_API_KEY}
EOL

$ oc apply -f openshift-machine-api-powervs-credentials.yaml
```

#### Add worker nodes

- Edit the machineset for the worker node and feed the proper details like service instance ID, imageID etc.

```shell
$ oc get machinesets -A
NAMESPACE               NAME                            DESIRED   CURRENT   READY   AVAILABLE   AGE
openshift-machine-api   rdr-mkumatag-ocp-77gqf-worker   2         2         2       2           3h41m
```

```shell
$ oc edit machineset rdr-mkumatag-ocp-77gqf-worker -n openshift-machine-api
```

sample data:

```yaml
$ oc get machineset rdr-mkumatag-ocp-77gqf-worker -n openshift-machine-api -o=yaml
apiVersion: machine.openshift.io/v1beta1
kind: MachineSet
metadata:
  creationTimestamp: "2021-08-05T02:27:01Z"
  generation: 2
  labels:
    machine.openshift.io/cluster-api-cluster: rdr-mkumatag-ocp-77gqf
  name: rdr-mkumatag-ocp-77gqf-worker
  namespace: openshift-machine-api
  resourceVersion: "133608"
  uid: 4de4bc9d-1243-4f35-9606-bf0e5f31d012
spec:
  replicas: 2
  selector:
    matchLabels:
      machine.openshift.io/cluster-api-cluster: rdr-mkumatag-ocp-77gqf
      machine.openshift.io/cluster-api-machineset: rdr-mkumatag-ocp-77gqf-worker
  template:
    metadata:
      labels:
        machine.openshift.io/cluster-api-cluster: rdr-mkumatag-ocp-77gqf
        machine.openshift.io/cluster-api-machine-role: worker
        machine.openshift.io/cluster-api-machine-type: worker
        machine.openshift.io/cluster-api-machineset: rdr-mkumatag-ocp-77gqf-worker
    spec:
      metadata: {}
      providerSpec:
        value:
          apiVersion: powervsproviderconfig.openshift.io/v1alpha1
          credentialsSecret:
            name: powervs-credentials-secret
          imageID: 11b3470c-e747-4f92-ba70-428054ca4672
          keyPairName: mkumatag-pub-key
          kind: PowerVSMachineProviderConfig
          memory: "32"
          metadata:
            creationTimestamp: null
          networkIDs:
          - daf2b616-542b-47ed-8cec-ceaec1e90f4d
          procType: shared
          processors: "0.50"
          serviceInstanceID: e449d86e-c3a0-4c07-959e-8557fdf55482
          sysType: s922
          userDataSecret:
            name: worker-user-data
```
- Delete old machines:


```shell
$ oc get machines -n openshift-machine-api | grep worker
openshift-machine-api   rdr-mkumatag-ocp-77gqf-worker-8wfdq                                  3h
openshift-machine-api   rdr-mkumatag-ocp-77gqf-worker-8wfdq                                  3h
```

```shell
$ oc delete machine rdr-mkumatag-ocp-77gqf-worker-8wfdq -n openshift-machine-api
$ oc delete machine rdr-mkumatag-ocp-77gqf-worker-8wfdq -n openshift-machine-api
```

> Note: In the above delete command oc won't exit because of the finalizer issue due to an invalid machine object, hence need to be killed via ctrl+c and remove the finalizer

- Remove the finalizer from the workers stuck in the deleting state

```shell
$ oc get machines -n openshift-machine-api| grep worker | grep Deleting| awk -F ' ' '{print $1}' | xargs oc patch --type merge machine -n openshift-machine-api -p '{"metadata":{"finalizers":null}}'
```

- Wait till we see the IP address associated with the machine and started pinging
- Accept all the pending crs
```shell
$ oc get csr -o name | xargs oc adm certificate approve
```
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