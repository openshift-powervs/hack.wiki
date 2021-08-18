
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


### How to fix DNS for ingress

- Find the respective load balancer(one without `-int`)

```shell
$ ibmcloud is lb r018-2e53e02c-5bd7-450b-809e-56fc5ee62d0c
Getting load balancer r018-2e53e02c-5bd7-450b-809e-56fc5ee62d0c under account IBM - Power Cloud as user mkumatag@in.ibm.com...

ID                          r018-2e53e02c-5bd7-450b-809e-56fc5ee62d0c
Name                        rdr-mkumatag-ocp-4vc4k-loadbalancer
CRN                         crn:v1:bluemix:public:is:eu-gb:a/65b64c1f1c29460e8c2e4bbfbd893c2c::load-balancer:r018-2e53e02c-5bd7-450b-809e-56fc5ee62d0c
Family                      Application
Datapath logging active     false
Host name                   2e53e02c-eu-gb.lb.appdomain.cloud
Subnets                     ID                                          Name
                            0797-3ad4cd4b-2fd3-4813-9790-b4f81c2e2be2   subnet2

Public IPs                  141.125.160.128, 141.125.106.104
Private IPs                 10.242.64.149, 10.242.64.148
Provision status            active
Operating status            online
Is public                   true
Listeners                   r018-1d411997-066a-4935-a658-12362021b1a3, r018-544b2573-ce84-4ba7-a2c4-0e8a15c1edfe, r018-5bb890a5-736a-4692-8583-8545d1fdac53
Pools                       ID                                          Name
                            r018-a666ab3b-23d4-4cf2-889c-790913330c75   openshift-api-server

Resource group              ID                                 Name
                            c1cb9b2679344ee9951ab8b4bc22eca0   powervs-ipi-resource-group

Created                     2021-08-17T11:07:00.292+05:30
Security groups             ID                                          Name
                            r018-86f801ea-3df0-45cb-ac32-fb8d9456aa49   rdr-mkumatag-ocp-4vc4k-ocp-sec-group

Security groups supported   true
```

- Run the following command to create a backend pool for the ingress app and include the worker nodes in it.

```shell
ibmcloud is load-balancer-pool-create ingress-443 <POOL_ID> round_robin tcp 20 2 5 tcp --members '[{"port": 443, "target": { "address": "<worker1>"}, "weight": 50 }, {"port": 443, "target": { "address": "<worker2>"}, "weight": 50 }]'
ibmcloud is load-balancer-pool-create ingress-80 <POOL_ID> round_robin tcp 20 2 5 tcp --members '[{"port": 80, "target": { "address": "<worker1>"}, "weight": 50 }, {"port": 80, "target": { "address": "<worker2>"}, "weight": 50 }]'
```

- Configure the front end listeners pointing to the proper back-end pools

![](https://github.com/openshift-powervs/hack/blob/main/Screenshot%202021-08-18%20at%205.06.58%20PM.png)

- Configure the security group attached with allowing traffic to those 2 ports - 443, 80

![](https://github.com/openshift-powervs/hack/blob/main/Screenshot%202021-08-18%20at%205.10.58%20PM.png)