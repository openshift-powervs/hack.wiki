
## Power VS IPI - Doc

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
  export IBMCLOUD_API_KEY=<API_KEY>
  export OPENSHIFT_INSTALL_RELEASE_IMAGE_OVERRIDE=quay.io/openshift-release-dev/ocp-release-nightly:4.10.0-0.nightly-ppc64le-2021-12-06-194259
  ```
<br>

- Create the installation directory and Install config file

```shell
$ mkdir ocp-test
$ ./bin/openshift-install  create install-config --dir ocp-test
```
1. domain should be `scnl-ibm.com`
1. cluster name should begin with `rdr-`
> Note: `pullSecret` can be found from the following [link](https://console.redhat.com/openshift/install/power/user-provisioned)

- Override the OS image by setting clusterOSImage:
```
$ vi ocp-test/install-config.yaml
```
```yaml

platform:
  powervs:
    serviceInstance: "e449d86e-c3a0-4c07-959e-8557fdf55482"
    clusterOSImage: "rhcos-410-84-202109241717"
    region: lon
    zone: lon04
    vpcRegion: eu-gb
    userid: you@xx.ibm.com
    apikey: blah # or set IBMCLOUD_API_KEY
    powervsResourceGroup: "powervs-ipi-resource-group"
    vpc: "powervs-ipi"
    subnets:
    - subnet2
    pvsNetworkName: pvs-ipi-net
```

Note: When testing in staging, manually update the sysType to `sysType: s922-ocp`

- Create manifests

```shell
./bin/openshift-install create manifests --dir ocp-test
```

- Create `powervs-credentials` secret

```shell
export BASE64_API_KEY=$(echo -n $IBMCLOUD_API_KEY | base64)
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
- In case of errors about existing components, or just to wipe out a cluster, run this cleanup script: https://github.com/openshift-powervs/hack/blob/main/scripts/cleanup.sh
  
   Example usage: `CLUSTER_NAME=rdr-cln INFRA_ID="$(cat ocp-test/terraform.tfvars.json | jq -r .cluster_id)" ./cleanup.sh`

   Your security groups will most likely not be deleted after the number of tries in the script, so wait about 5 minutes and re-run the script if they aren't.

Set the kubeconfig file to access the OCP cluster via oc command

```shell
$ export KUBECONFIG=<dir>/auth/kubeconfig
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
ibmcloud is load-balancer-pool-create ingress-443 <LB_ID> round_robin tcp 20 2 5 tcp --members '[{"port": 443, "target": { "address": "<worker1>"}, "weight": 50 }, {"port": 443, "target": { "address": "<worker2>"}, "weight": 50 }]'
ibmcloud is load-balancer-pool-create ingress-80 <LB_ID> round_robin tcp 20 2 5 tcp --members '[{"port": 80, "target": { "address": "<worker1>"}, "weight": 50 }, {"port": 80, "target": { "address": "<worker2>"}, "weight": 50 }]'
```

- Configure the front end listeners pointing to the proper back-end pools by clicking Create to create a front end TCP listener, and select the appropriate pool. Do this once for each port 443 and 80. You'll then see the following:

![](https://github.com/openshift-powervs/hack/blob/main/Screenshot%202021-08-18%20at%205.06.58%20PM.png)

- Create two new inbound rules allowing ports 80 and 443 for your existing security group:

![](https://github.com/openshift-powervs/hack/blob/main/Screenshot%202021-08-18%20at%205.10.58%20PM.png)

- Complete the install: 
```shell
TF_LOG=debug ./bin/openshift-install wait-for install-complete --log-level=debug --dir ocp-test
```

### Troubleshooting

IPI is supposedly opinionated, allowing few user customizations, thus solid, works every time, and everything, but still dealing with Cloud which goes through constant changes, and sometimes things do break.

- If your bootstrap fails completely, the master nodes may have failed to get their ignition config files from the bootstrap node itself. If you open the console from the UI for your masters, and they're reporting a "network not found" error, delete everything and start over. Our temporary DHCP network seems to have a bottleneck and will get congested if too many clusters are being spun up. If your masters booted and have hostnames, continue to the next steps.

- One of the issues that might happen, due to fluid nature of Cloud/PowerVS, is around VM creation and network routing. If you get hit by this issue early in `openshift-install create cluster` run, you might want to SSH into bootstrap and/or master VM to check things around. We have a "jumpbox" set up that'd allow you to do just that. As of this writing, it's `ssh -J jump@158.175.161.214 core@<private_ip_address>` (in our development VLAN). Can't get it to work? Post to our Slack channel, ask for help, and somebody will come to help you.

