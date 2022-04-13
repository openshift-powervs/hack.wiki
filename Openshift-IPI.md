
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
  export OPENSHIFT_INSTALL_RELEASE_IMAGE_OVERRIDE=quay.io/openshift-release-dev/ocp-release-nightly@sha256:32813b0745ecf5e975115c2d32b034a29bcbb83333ff2104479a46d9f97b79e5
  ```
     Note: You can find the latest promoted release image here: https://mirror.openshift.com/pub/openshift-v4/ppc64le/clients/ocp-dev-preview <br>
     You shouldn't need any special pull secrets to download these images. <br>
     Make sure you can pull the image before you spin up a cluster, e.g. `podman pull quay.io/openshift-release-dev/ocp-release-nightly@sha256:32813b0745ecf5e975115c2d32b034a29bcbb83333ff2104479a46d9f97b79e5`
<br>

- Create the installation directory and Install config file

If you don't have an install-config.yaml already:
```shell
$ mkdir ocp-test
$ ./bin/openshift-install  create install-config --dir ocp-test
```
1. domain should be `scnl-ibm.com`
1. cluster name should begin with `rdr-<your_ibm_id`
> Note: `pullSecret` can be found from the following [link](https://console.redhat.com/openshift/install/power/user-provisioned)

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
- Cloud Credentials

You'll need to get two credentials files from someone who has admin authority on your account. Copy them into your `manifests/` directory:
```shell
cp ~/Downloads/openshift-cloud-controller-manager-ibm-cloud-credentials-credentials.yaml ocp-test/manifests/.
cp ~/Downloads/openshift-ingress-operator-cloud-credentials-credentials.yaml ocp-test/manifests/.
```
Note: These will contain API keys that are tied to a service account created under your account. Do not change the API Keys here to your own.

- Trigger the installer
  ```shell
  TF_LOG=debug ./bin/openshift-install create cluster --log-level=debug --dir ocp-test
  ```

### Workarounds:
- In case of errors about existing components, or just to wipe out a cluster, run this cleanup script in this PR: https://github.com/openshift-powervs/hack/pull/10. It does need some work, so bug Christy to fix it after you've gotten your cluster created.
  
   Example usage: `CLUSTER_NAME=rdr-cln INFRA_ID="$(cat ocp-test/terraform.tfvars.json | jq -r .cluster_id)" ./cleanup.sh`

   Your security groups will most likely not be deleted after the number of tries in the script, so wait about 5 minutes and re-run the script if they aren't.

Set the kubeconfig file to access the OCP cluster via oc command

```shell
$ export KUBECONFIG=<dir>/auth/kubeconfig
```

### Troubleshooting

IPI is supposedly opinionated, allowing few user customizations, thus solid, works every time, and everything, but still dealing with Cloud which goes through constant changes, and sometimes things do break.

- If your bootstrap fails completely, the master nodes may have failed to get their ignition config files from the bootstrap node itself. If you open the console from the UI for your masters, and they're reporting a "network not found" error, delete everything and start over. Our temporary DHCP network seems to have a bottleneck and will get congested if too many clusters are being spun up. If your masters booted and have hostnames, continue to the next steps.

- One of the issues that might happen, due to fluid nature of Cloud/PowerVS, is around VM creation and network routing. If you get hit by this issue early in `openshift-install create cluster` run, you might want to SSH into bootstrap and/or master VM to check things around. We have a "jumpbox" set up that'd allow you to do just that. As of this writing, it's `ssh -J jump@158.175.161.214 core@<private_ip_address>` (in our development VLAN). Can't get it to work? Post to our Slack channel, ask for help, and somebody will come to help you.

