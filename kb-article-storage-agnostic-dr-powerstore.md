<!--
KB article metadata (set these in the authoring tool fields, not in the body)

Title:        How to configure storage-agnostic disaster recovery for workloads using Dell PowerStore block storage on Red Hat OpenShift Container Platform
Article type: How-to / Solution
Products:     Red Hat OpenShift Container Platform 4.22; Red Hat OpenShift Data Foundation 4.22 (DR operators only);
              Red Hat Advanced Cluster Management for Kubernetes 5.0
Tags:         disaster recovery, storage-agnostic, PowerStore, Dell, CSI-Addons, VolumeGroupReplication, Ramen,
              DRPolicy, DRCluster, DRPlacementControl, Multicluster Orchestrator, asynchronous replication, Technology Preview

Notes for the author:
- Verification commands and YAML below were validated end-to-end on OCP 4.22.2, ACM 5.0.1, and ODF 4.22.11
  operators, with AWS S3 as the user-provided object store (2026-12-01).
- Remove the Technology Preview notes if or when the feature becomes generally available.
- Verify the pinned startingCSV values and channel names against the current catalog before publication.
-->

# How to configure storage-agnostic disaster recovery for workloads using Dell PowerStore block storage on Red Hat OpenShift Container Platform

## Environment

- Red Hat OpenShift Container Platform (OCP) 4.22
- One Red Hat Advanced Cluster Management (RHACM) 5.0 hub cluster managing two OCP managed clusters
- DF Multicluster Orchestrator operator 4.22 (provides the DR orchestrator on the hub)
- CSI Addons operator (`odf-csi-addons-operator`) 4.22 on both managed clusters
- Dell CSI Driver for PowerStore 1.19.0 or later on both managed clusters
- Two Dell PowerStore arrays configured as remote systems of each other, asynchronous replication
- An S3-compatible object store, such as AWS S3 or Red Hat Ceph Storage RADOS Gateway, for OpenShift DR metadata

> **Note**: This feature is a **Technology Preview** and is not supported for production use. The scope is limited to Dell PowerStore block volumes in asynchronous (Async) mode with a non-zero recovery point objective (RPO). PowerStore Metro, synchronous replication, Dell CSM-DR, and `DellCSIReplicationGroup` workflows are not covered. Only `VolumeGroupReplicationClass` is supported for Dell PowerStore; `VolumeReplicationClass` has a known issue.

## Issue

Storage-agnostic disaster recovery (DR) separates OpenShift DR orchestration from a specific storage backend. The storage CSI driver implements the CSI-Addons replication and volume-group APIs, and OpenShift DR uses those APIs to protect, promote, demote, and resynchronize groups of PersistentVolumeClaims (PVCs).

This article describes how to configure storage-agnostic DR for stateful OCP workloads whose persistent volumes are on Dell PowerStore block storage, by using the CSI-Addons `VolumeGroupReplication` APIs. The OpenShift Data Foundation (ODF) storage stack, a `StorageCluster` resource, and Ceph are **not** required on the hub or the managed clusters.

After you create a `DRPlacementControl` (DRPC), OpenShift DR selects the PVCs by using the DRPC `pvcSelector`, selects the matching `VolumeGroupReplicationClass` by using the storage class provisioner, labels, and `schedulingInterval`, labels the PVCs with `ramendr.openshift.io/consistency-group`, and creates a `VolumeGroupReplication` resource in the application namespace. You are responsible for creating and labeling the storage class and the replication class. Do not create `VolumeGroupReplication` or `VolumeGroupReplicationContent` resources manually: manually created resources do not include the ownership labels and annotations that OpenShift DR sets on the resources it creates, so OpenShift DR cannot manage them correctly, for example their replication state is not updated during failover and relocation. Manually created group resources are untested and unsupported in this Technology Preview.

> **Important**: Do not enable Dell CSM-DR and CSI-Addons replication for the same PowerStore CSI driver. They manage different replication APIs and can conflict.

## Resolution

### Prerequisites

1. An RHACM hub cluster that manages two OCP clusters. The managed clusters must be imported and show `Available` status.
2. The S3 object store must be reachable over HTTPS from the hub and both managed clusters, with a separate bucket per managed cluster and an access key ID and secret access key for each bucket. For production, use AWS S3 or a Red Hat Ceph Storage RADOS Gateway. MinIO is not supported for production.
3. Plan an asynchronous RPO. This article uses a five-minute RPO.
4. On both PowerStore arrays, add the peer array as a remote system, and verify that the remote systems are reachable and the data connection state is `Complete`. Record each array's global ID (as configured in the CSI driver array secret) and the remote-system name shown in PowerStore Manager.

> **Note**: The driver creates the PowerStore volume group, protection policy, and replication rule when the `VolumeGroupReplication` resource is reconciled. You do not need to pre-create a protection policy. Supported PowerStore asynchronous RPO values are `Five_Minutes`, `Fifteen_Minutes`, `Thirty_Minutes`, `One_Hour`, `Six_Hours`, `Twelve_Hours`, and `One_Day`. The first synchronization of a newly protected volume group can exceed the configured RPO.

### 1. Install the DF Multicluster Orchestrator operator on the hub cluster

The DF Multicluster Orchestrator operator installs the DR orchestrator, the `ramen-hub-operator`, on the hub cluster. In the web console, it is listed in the **Red Hat Operators** catalog source in the **Ecosystem → Software Catalog** page under the name **DF Multicluster Orchestrator**. The package name in the subscription is `odf-multicluster-orchestrator`.

Install the operator with **All namespaces on the cluster (default)** installation mode, the `stable-4.22` update channel, `openshift-operators` as the installed namespace, and **Automatic** update approval. From the CLI:

```yaml
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: odf-multicluster-orchestrator
  namespace: openshift-operators
spec:
  channel: stable-4.22
  installPlanApproval: Automatic
  name: odf-multicluster-orchestrator
  source: redhat-operators
  sourceNamespace: openshift-marketplace
```

The `openshift-operators` namespace already contains the required global operator group, so no namespace or operator group must be created.

Verify the installation:

```shell
oc --context <hub-cluster> -n openshift-operators get csv | grep multicluster-orchestrator
oc --context <hub-cluster> -n openshift-operators get deployment ramen-hub-operator
oc --context <hub-cluster> -n openshift-operators get configmap ramen-hub-operator-config
oc --context <hub-cluster> get crds \
  drclusters.ramendr.openshift.io \
  drpolicies.ramendr.openshift.io \
  drplacementcontrols.ramendr.openshift.io
```

> **Note**: Do not modify the `drClusterOperator` section of the `ramen-hub-operator-config` ConfigMap. The DR hub operator uses it to deploy the DR cluster operator to the managed clusters automatically when you create the `DRCluster` resources.

### 2. Install the CSI Addons operator on both managed clusters

In the **Ecosystem → Software Catalog** page of the web console, the operator is listed under the name **CSI Addons**; the package name is `odf-csi-addons-operator`. Install it into the `openshift-storage` namespace with the `stable-4.22` update channel and **Automatic** update approval. The `openshift-storage` namespace does not exist on a cluster without the storage stack, and a subscription cannot be created in a namespace that has no operator group, so create both:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: openshift-storage
---
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata:
  name: openshift-storage-operatorgroup
  namespace: openshift-storage
spec:
  targetNamespaces:
    - openshift-storage
---
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: odf-csi-addons-operator
  namespace: openshift-storage
spec:
  channel: stable-4.22
  installPlanApproval: Automatic
  name: odf-csi-addons-operator
  source: redhat-operators
  sourceNamespace: openshift-marketplace
  startingCSV: odf-csi-addons-operator.v4.22.7-rhodf
```

Apply these resources on both managed clusters. Verify:

```shell
oc --context <managed-cluster-a> -n openshift-storage get csv | grep odf-csi-addons-operator
oc --context <managed-cluster-b> -n openshift-storage get csv | grep odf-csi-addons-operator
oc --context <managed-cluster-a> get crd volumegroupreplicationclasses.replication.storage.openshift.io
oc --context <managed-cluster-b> get crd volumegroupreplicationclasses.replication.storage.openshift.io
```

> **Note**: Do not install the upstream `kubernetes-csi-addons` manifests directly. Use the `odf-csi-addons-operator` subscription shown above.

### 3. Install the Dell PowerStore CSI driver with CSI-Addons replication enabled

Install the Dell CSI Driver for PowerStore 1.19.0 or later on both managed clusters by following Dell's OpenShift PowerStore CSI Operator installation guide (see Additional details). When you install or update the Dell `ContainerStorageModule` custom resource, explicitly disable legacy CSM-DR and enable CSI-Addons replication:

```yaml
apiVersion: storage.dell.com/v1
kind: ContainerStorageModule
metadata:
  name: powerstore
  namespace: powerstore
spec:
  version: v1.19.0
  driver:
    csiDriverType: powerstore
    controller:
      envs:
        - name: X_CSM_DR_ENABLED
          value: "false"
        - name: X_CSI_CSIADDONS_REPLICATION_ENABLED
          value: "true"
```

Apply the same configuration on both managed clusters. Each controller pod must include a ready `csi-addons` container:

```shell
oc --context <managed-cluster-a> -n powerstore get pods
oc --context <managed-cluster-b> -n powerstore get pods
```

### 4. Create the PowerStore storage class and VolumeGroupReplicationClass

The `VolumeGroupReplicationClass` is cluster-scoped and must be installed on both managed clusters. Use the same class name and group replication ID on both clusters, but reverse the local and remote PowerStore values. Replace the placeholder global IDs and remote-system names with the values recorded in the prerequisites.

On managed cluster A:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: powerstore-block
  labels:
    ramendr.openshift.io/storageid: powerstore-a
    ramendr.openshift.io/groupreplicationid: powerstore-async
provisioner: csi-powerstore.dellemc.com
reclaimPolicy: Delete
volumeBindingMode: Immediate
parameters:
  arrayID: <powerstore-a-global-id>
  csi.storage.k8s.io/fstype: xfs
---
apiVersion: replication.storage.openshift.io/v1alpha1
kind: VolumeGroupReplicationClass
metadata:
  name: powerstore-async-vgrc
  labels:
    ramendr.openshift.io/replication-class: powerstore-async
    ramendr.openshift.io/resync-on-primary: "true"
    ramendr.openshift.io/storageid: powerstore-a
    ramendr.openshift.io/groupreplicationid: powerstore-async
  annotations:
    replication.storage.openshift.io/is-default-class: "true"
spec:
  provisioner: csi-powerstore.dellemc.com
  parameters:
    schedulingInterval: 5m
    replication.storage.dell.com/sourceArray: <powerstore-a-global-id>
    replication.storage.dell.com/targetArray: <powerstore-b-global-id>
    replication.storage.dell.com/remoteSystem: <powerstore-b-name>
    replication.storage.dell.com/replicationMode: ASYNC
    replication.storage.dell.com/rpo: Five_Minutes
    replication.storage.dell.com/volumeGroupPrefix: powerstore-dr
```

On managed cluster B, create the same resources with these changes:

- `ramendr.openshift.io/storageid: powerstore-b` on both resources
- `arrayID: <powerstore-b-global-id>`
- `replication.storage.dell.com/sourceArray: <powerstore-b-global-id>`
- `replication.storage.dell.com/targetArray: <powerstore-a-global-id>`
- `replication.storage.dell.com/remoteSystem: <powerstore-a-name>`

Keep the class name, `groupreplicationid`, `resync-on-primary` label, `schedulingInterval`, RPO, and mode the same on both clusters.

Key requirements:

- `schedulingInterval` must exactly match `DRPolicy.spec.schedulingInterval` (OpenShift DR uses it to select the class).
- `ramendr.openshift.io/resync-on-primary: "true"` is required on every `VolumeGroupReplicationClass` used for PowerStore group replication. Do not set the corresponding label on the DRPC.
- The storage class and the replication class on the same cluster must use the same `ramendr.openshift.io/storageid` value; peer clusters must use the same `groupreplicationid`.
- `spec.provisioner` and `spec.parameters` are immutable. To change the RPO, remote system, or scheduling interval, create a new class and update the storage-class labels and DR policy.
- Do not use the `replication.storage.dell.com/isReplicationEnabled`, `remoteStorageClassName`, or `remoteClusterID` storage-class parameters from Dell CSM-DR.
- Do not use `VolumeReplicationClass` with Dell PowerStore in this Technology Preview.

Optionally, restrict where restored volumes can attach by adding the `ramendr.openshift.io/accessibleTopology` parameter to `spec.parameters`. The value is a JSON array of node-label objects; objects are ORed, key-value pairs within an object are ANDed. When OpenShift DR restores a PersistentVolume (PV) from the S3 store, it replaces the restored PV's required node affinity with a node selector derived from this parameter:

```yaml
    ramendr.openshift.io/accessibleTopology: '[{"topology.kubernetes.io/zone":"powerstore-zone-a"},{"topology.kubernetes.io/zone":"powerstore-zone-b"}]'
```

Verify on both clusters:

```shell
oc --context <managed-cluster-a> get volumegroupreplicationclasses
oc --context <managed-cluster-b> get volumegroupreplicationclasses
```

### 5. Configure S3 profiles for OpenShift DR metadata

On the hub cluster, create a credential secret for each bucket in the `openshift-operators` namespace:

```shell
oc --context <hub-cluster> -n openshift-operators create secret generic ramen-s3-secret-<managed-cluster-a> \
  --from-literal=AWS_ACCESS_KEY_ID=<access-key-id> \
  --from-literal=AWS_SECRET_ACCESS_KEY=<secret-access-key>

oc --context <hub-cluster> -n openshift-operators create secret generic ramen-s3-secret-<managed-cluster-b> \
  --from-literal=AWS_ACCESS_KEY_ID=<access-key-id> \
  --from-literal=AWS_SECRET_ACCESS_KEY=<secret-access-key>
```

Add an `s3StoreProfiles` entry for each managed cluster to the `ramen-hub-operator-config` ConfigMap on the hub cluster, under the `ramen_manager_config.yaml` key:

```yaml
data:
  ramen_manager_config.yaml: |
    apiVersion: ramendr.openshift.io/v1alpha1
    kind: RamenConfig
    # [...]
    s3StoreProfiles:
    - s3ProfileName: s3profile-<managed-cluster-a>
      s3Bucket: <s3-bucket-a>
      s3CompatibleEndpoint: https://<s3-endpoint>
      s3Region: <s3-region>
      s3SecretRef:
        name: ramen-s3-secret-<managed-cluster-a>
    - s3ProfileName: s3profile-<managed-cluster-b>
      s3Bucket: <s3-bucket-b>
      s3CompatibleEndpoint: https://<s3-endpoint>
      s3Region: <s3-region>
      s3SecretRef:
        name: ramen-s3-secret-<managed-cluster-b>
```

Field notes:

- `s3CompatibleEndpoint`: if the scheme is omitted, `https://` is assumed. `http://` is for testing only.
- `s3Region`: required even for object stores that do not use regions; use the configured region or a placeholder such as `us-east-1`.
- `s3SecretRef.name`: reference only, do not set a namespace. OpenShift DR resolves the secret on the hub and copies the credentials to the managed clusters when the DR policy is created.
- `caCertificates`: used only by the kube object protection (Velero) connections to the object store. The DR hub operator and the DR cluster operators do not use this value; they use the trusted CA bundle of the cluster that they run on. See the following note.

Restart the DR hub operator to apply the change:

```shell
oc --context <hub-cluster> -n openshift-operators rollout restart deployment/ramen-hub-operator
```

> **Important**: If the object store serves a certificate that is signed by a private certificate authority (CA), the CA must be added to the trusted CA bundle of the hub cluster and of both managed clusters. The S3 clients of the DR hub operator and of the DR cluster operators take their trusted CA certificates from the trusted CA bundle of the cluster on which they run. Save the CA certificate chain of the object store, in PEM format, as `ca-bundle.crt`, and run the following commands on the hub cluster and on both managed clusters:

```shell
oc --context <cluster> -n openshift-config create configmap user-ca-bundle \
  --from-file=ca-bundle.crt=ca-bundle.crt
oc --context <cluster> patch proxy cluster --type merge \
  -p '{"spec":{"trustedCA":{"name":"user-ca-bundle"}}}'
```

If a `user-ca-bundle` ConfigMap already exists on the cluster, for example because other private CAs are in use, append the object store CA to the existing bundle instead of replacing it. Run the commands on the hub cluster before you create the `DRCluster` resources (step 6). On the managed clusters, run them at any time, and restart the DR cluster operator after it is deployed, so that the operators load the updated bundle:

```shell
oc --context <hub-cluster> -n openshift-operators delete pod -l app=ramen-hub
oc --context <managed-cluster-a> -n openshift-dr-system delete pod -l app=ramen-dr-cluster
oc --context <managed-cluster-b> -n openshift-dr-system delete pod -l app=ramen-dr-cluster
```

Until the CA is trusted, `DRCluster` validation fails with reason `s3BucketNotFound` and a message that ends with `code: RequestError, message: send request failed`.

### 6. Create the DRCluster resources

The name of each `DRCluster` must match the managed cluster name as enrolled with RHACM:

```yaml
apiVersion: ramendr.openshift.io/v1alpha1
kind: DRCluster
metadata:
  name: <managed-cluster-a>
spec:
  s3ProfileName: s3profile-<managed-cluster-a>
---
apiVersion: ramendr.openshift.io/v1alpha1
kind: DRCluster
metadata:
  name: <managed-cluster-b>
spec:
  s3ProfileName: s3profile-<managed-cluster-b>
```

> **Important**: `DRCluster.spec.s3ProfileName` is immutable. To change it, delete the DRPC resources and the DR policy, then delete and recreate the `DRCluster`.

Wait for each `DRCluster` to reach phase `Available` with a `Validated` condition of status `True`:

```shell
oc --context <hub-cluster> get drclusters
oc --context <hub-cluster> describe drcluster <managed-cluster-a>
```

If validation fails, the `Validated` condition reports `s3ConnectionFailed` (endpoint unreachable), `s3ListFailed` (invalid credentials or missing bucket), or `ConfigMapGetFailed` (ConfigMap could not be read).

The DR hub operator deploys the DR cluster operator (`ramen-dr-cluster-operator` in `openshift-dr-system`) to each managed cluster. Confirm that it is running:

```shell
oc --context <managed-cluster-a> -n openshift-dr-system get deployment ramen-dr-cluster-operator
oc --context <managed-cluster-b> -n openshift-dr-system get deployment ramen-dr-cluster-operator
```

### 7. Create the DRPolicy

On the hub cluster:

```yaml
apiVersion: ramendr.openshift.io/v1alpha1
kind: DRPolicy
metadata:
  name: powerstore-async-policy
spec:
  drClusters:
    - <managed-cluster-a>
    - <managed-cluster-b>
  schedulingInterval: 5m
  replicationClassSelector:
    matchLabels:
      ramendr.openshift.io/replication-class: powerstore-async
```

The `schedulingInterval` must match the `VolumeGroupReplicationClass` parameter. Verify and wait for a `Validated` condition with status `True`:

```shell
oc --context <hub-cluster> get drpolicy powerstore-async-policy -o yaml
```

Confirm that the S3 credentials were distributed to the managed clusters:

```shell
oc --context <managed-cluster-a> -n openshift-dr-system get configmap ramen-dr-cluster-operator-config \
  -o yaml | grep -A 14 s3StoreProfiles

oc --context <managed-cluster-a> -n openshift-dr-system get secrets
oc --context <managed-cluster-b> -n openshift-dr-system get secrets
```

If the credential secrets do not appear in `openshift-dr-system`, enable the governance policy add-on; see *Diagnostic steps*.

### 8. Protect an application

1. Deploy the application on managed cluster A by using an RHACM Placement or a GitOps ApplicationSet.

   The Placement that the DRPC references must be disabled for scheduling, so that the DRPC, not the RHACM placement controller, decides where the application runs:

   ```yaml
   apiVersion: cluster.open-cluster-management.io/v1beta1
   kind: Placement
   metadata:
     name: <placement-name>
     namespace: <application-namespace>
     annotations:
       cluster.open-cluster-management.io/experimental-scheduling-disable: "true"
   spec:
     numberOfClusters: 1
     predicates:
       - requiredClusterSelector:
           labelSelector:
             matchExpressions:
               - key: name
                 operator: In
                 values:
                   - <managed-cluster-a>
   ```

   Without this annotation, the DRPC reports `Available=False` with the message `placement <placement-name> must be disabled in order for Ramen to be the scheduler`.

2. Ensure every PVC that must be replicated uses the `powerstore-block` storage class and has a label that matches the DRPC `pvcSelector`, for example `app: my-app`.

3. Create the DRPC on the hub cluster:

   ```yaml
   apiVersion: ramendr.openshift.io/v1alpha1
   kind: DRPlacementControl
   metadata:
     name: my-app-drpc
     namespace: <application-namespace>
   spec:
     preferredCluster: <managed-cluster-a>
     drPolicyRef:
       name: powerstore-async-policy
     placementRef:
       kind: Placement
       name: <placement-name>
     pvcSelector:
       matchLabels:
         app: my-app
   ```

   > **Important**: Do not set `spec.action` when you create the DRPC. OpenShift DR starts the initial deployment of the application only when `spec.action` is empty. If you set `action: Relocate` at creation, the DRPC reports `Available=False` with the message `no VRGs exists. Can't relocate`, and the application is not deployed. Set `spec.action` and `spec.failoverCluster` only to trigger a failover or a relocation, as described in step 9.

   Do not add a `resync-on-primary` label to the DRPC; the required label is on the `VolumeGroupReplicationClass`.

4. Monitor the DRPC:

   ```shell
   oc --context <hub-cluster> -n <application-namespace> get drpc my-app-drpc -w
   oc --context <hub-cluster> -n <application-namespace> describe drpc my-app-drpc
   ```

5. After the DRPC reaches a deployed state, verify on managed cluster A that the PVCs carry the `ramendr.openshift.io/consistency-group` label, that the `VolumeGroupReplication` current state is `primary` and lists all expected PVCs, and that a matching `VolumeGroupReplicationContent` exists:

   ```shell
   oc --context <managed-cluster-a> -n <application-namespace> get pvc -l ramendr.openshift.io/consistency-group
   oc --context <managed-cluster-a> -n <application-namespace> get vgr
   oc --context <managed-cluster-a> -n <application-namespace> describe vgr <vgr-name>
   oc --context <managed-cluster-a> get volumegroupreplicationcontents
   ```

6. In PowerStore Manager on the source array, verify under **Storage > Volume Groups** that the volume group whose name starts with the configured `volumeGroupPrefix` contains all expected volumes, has a protection policy with an asynchronous replication rule, and has a healthy replication session with role `Source` and the configured RPO. Verify that the destination volume group exists on the peer array and is not writeable while secondary.

### 9. Perform DR operations

You trigger failover and relocation by updating the `spec.action` and `spec.failoverCluster` fields of the DRPC on the hub cluster. The required field values are the same whether you update the DRPC from the OpenShift console or from the CLI.

To trigger the operation from the console, use the disaster recovery controls in the **Data services** tab, which the DF Multicluster Orchestrator operator adds to the hub console. Log in to the console of the hub cluster, switch to the **Fleet Management** perspective, and navigate to **Data services → Disaster recovery → Protected applications**. Click the **Actions** menu (⋮) at the end of the application row and click **Failover** or **Relocate**. In the dialog, verify the policy, the target cluster, and the subscription group or ApplicationSet resource that the operation applies to; confirm that the readiness status is **Ready**; and click **Initiate**. These controls set `spec.action` and `spec.failoverCluster` on the DRPC for you, and the progress of the operation is shown on the same page. The same controls are available from the **Applications** page of the RHACM console. This article covers only the failover and relocation controls; the enrollment and removal controls are not covered.

To update the DRPC from the OpenShift console by editing the resource directly, navigate to **Operators → Custom Resource Definitions**, click **DRPlacementControl**, click the **Instances** tab, select the `<application-namespace>` project, click `my-app-drpc`, click the **YAML** tab, update `spec.action` and `spec.failoverCluster` with the values shown in the following procedures, and click **Save**.

Planned relocation to managed cluster B (`spec.action: Relocate`, `spec.failoverCluster: <managed-cluster-b>`):

```shell
oc --context <hub-cluster> -n <application-namespace> patch drpc my-app-drpc \
  --type merge \
  -p '{"spec":{"action":"Relocate","failoverCluster":"<managed-cluster-b>"}}'
```

During relocation, OpenShift DR stops the application, performs a final synchronization, makes the source volumes secondary, promotes the target volume group, and starts the application on managed cluster B. The replication direction reverses.

Unplanned failover (`spec.action: Failover`, `spec.failoverCluster: <managed-cluster-b>`). Use only when managed cluster A or its PowerStore array is unavailable; data written after the last successful synchronization can be lost:

```shell
oc --context <hub-cluster> -n <application-namespace> patch drpc my-app-drpc \
  --type merge \
  -p '{"spec":{"action":"Failover","failoverCluster":"<managed-cluster-b>"}}'
```

After a failover, return to the original cluster with a planned relocation in the opposite direction (`action: Relocate`, `failoverCluster: <managed-cluster-a>`).

Monitor the operation and confirm completion:

```shell
oc --context <hub-cluster> -n <application-namespace> get drpc my-app-drpc -o wide
oc --context <hub-cluster> -n <application-namespace> describe drpc my-app-drpc
```

An operation is complete when the `CURRENTSTATE` column reports the result of the action, for example `Relocated` or `FailedOver`, and the `PROGRESSION` column reports `Completed`. Do not start another operation for the same application until the current operation completes. Confirm that the `PEER READY` column reports `True` before starting a relocation. In this release, the **Topology** tab of the **Data services → Disaster recovery** page does not show PowerStore clusters or their replication relationships; use the DRPC status, the verification commands in this article, and PowerStore Manager to monitor DR operations.

## Diagnostic steps

### The S3 credential secrets do not appear on the managed clusters

The DR hub operator distributes the S3 credentials as RHACM governance policies, which are processed by the `config-policy-controller` add-on on each managed cluster. If the managed clusters were imported by using the command line, this add-on is not enabled by default: the `ramen-s3-secret-*` and `vramen-s3-secret-*` policies in the `openshift-operators` namespace on the hub remain without a compliance state, and the credential secrets never appear in `openshift-dr-system`.

Enable the policy controller add-on on each managed cluster by creating a `KlusterletAddonConfig` resource on the hub cluster:

```yaml
apiVersion: agent.open-cluster-management.io/v1
kind: KlusterletAddonConfig
metadata:
  name: <managed-cluster-a>
  namespace: <managed-cluster-a>
spec:
  clusterName: <managed-cluster-a>
  clusterNamespace: <managed-cluster-a>
  applicationManager:
    enabled: true
  certPolicyController:
    enabled: false
  policyController:
    enabled: true
  searchCollector:
    enabled: false
```

All controller fields are required. In RHACM 5.0, the `KlusterletAddonConfig` API is served as `agent.open-cluster-management.io/v1`; the `operator.open-cluster-management.io/v1alpha1` group of earlier releases is no longer served.

> **Important**: Keep `applicationManager` enabled if the protected application is deployed through an RHACM Subscription and a Placement, as described in step 8. The `applicationManager` add-on deploys Subscription-based applications on the managed cluster; if it is disabled, the Subscription is propagated to the managed cluster but the application is not deployed. Disable it only when every protected application is deployed through a GitOps ApplicationSet.

After the add-on is running, the `ramen-s3-secret-*` policies must report `Compliant`. The `vramen-s3-secret-*` policies distribute the same credentials in the Velero format and remain `NonCompliant` until the OADP operator and its `openshift-adp` namespace exist on the managed cluster; this is expected when OADP is not installed.

### The DR cluster operator fails to start on the managed clusters

After the `DRCluster` resources are created, the `ramen-dr-cluster-operator` pod in `openshift-dr-system` can enter `CrashLoopBackOff` with log messages similar to:

```text
ERROR	controller-runtime.source.Kind	if kind is a CRD, it should be installed before calling Start
	{"kind": "VolumeGroupSnapshotClass.groupsnapshot.storage.openshift.io",
	 "error": "no matches for kind \"VolumeGroupSnapshotClass\" in version \"groupsnapshot.storage.openshift.io/v1beta1\""}
```

The DR cluster operator requires the `VolumeGroupSnapshotClass`, `VolumeGroupSnapshot`, and `VolumeGroupSnapshotContent` CRDs in the `groupsnapshot.storage.openshift.io` API group. In a deployment that includes the storage stack, these CRDs are installed by the storage stack, which this procedure excludes, and they are not installed by the CSI Addons operator. Install them with the **Snapshot Controller** operator (`odf-external-snapshotter-operator`) from `redhat-operators`: it is the Red Hat build of the `external-snapshotter` project, it owns exactly these three CRDs, and, like the CSI Addons operator, it does not install a `StorageCluster` or the storage stack. The volume group snapshot APIs are not used by the PowerStore asynchronous workflow. The operator is not listed in the **Ecosystem → Software Catalog** page of the web console, because it is a non-standalone operator that OpenShift Data Foundation normally installs as a dependency of the storage stack, so install it by applying a subscription on both managed clusters:

```yaml
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: odf-external-snapshotter-operator
  namespace: openshift-storage
spec:
  channel: stable-4.22
  installPlanApproval: Automatic
  name: odf-external-snapshotter-operator
  source: redhat-operators
  sourceNamespace: openshift-marketplace
```

The `openshift-storage` namespace and operator group created in step 2 are reused; if they do not exist, create them as described in step 2. Verify:

```shell
oc --context <managed-cluster-a> -n openshift-storage get csv | grep odf-external-snapshotter
oc --context <managed-cluster-b> -n openshift-storage get csv | grep odf-external-snapshotter
oc --context <managed-cluster-a> get crd volumegroupsnapshotclasses.groupsnapshot.storage.openshift.io
oc --context <managed-cluster-b> get crd volumegroupsnapshotclasses.groupsnapshot.storage.openshift.io
```

> **Note**: Do not install the CRDs from the upstream `red-hat-storage/external-snapshotter` GitHub repository. The subscription installs the supported Red Hat build of the same component and keeps it updated within the channel.

The DR cluster operator recovers on its own retry loop after the CRDs are created; no manual restart is required. It then reconciles the `DRClusterConfig` resource.

### The DRPC reports that no VolumeGroupReplicationClass is available

1. Confirm the class `provisioner` is exactly `csi-powerstore.dellemc.com`.
2. Confirm `schedulingInterval` exactly matches `DRPolicy.spec.schedulingInterval`.
3. Confirm the storage class and the replication class on the same cluster use the same `ramendr.openshift.io/storageid` value.
4. Confirm the peer clusters use the same `groupreplicationid` value.
5. Confirm the storage class has the `ramendr.openshift.io/groupreplicationid` label.

### The VolumeGroupReplication remains secondary or not ready

1. Inspect the resource and the CSI-Addons controller logs:

   ```shell
   oc --context <managed-cluster-a> -n <application-namespace> describe vgr <vgr-name>
   oc --context <managed-cluster-a> -n openshift-storage logs deploy/csi-addons-controller-manager
   ```

2. Inspect the PowerStore CSI controller logs:

   ```shell
   oc -n powerstore logs deploy/<powerstore-controller-deployment> -c csi-powerstore
   oc -n powerstore logs deploy/<powerstore-controller-deployment> -c csi-addons
   ```

3. In PowerStore Manager, verify the remote system, replication session state, and data connection state.

### Replication parameters are rejected

Parameters are validated by the CSI-Addons controller and the PowerStore CSI driver when the `VolumeGroupReplication` resource is reconciled on the managed cluster; the failure is not reported by the DR cluster operator. The `VolumeGroupReplication` does not reach the `primary` state and reports the failure in its conditions and events (`oc describe vgr`), the CSI-Addons controller logs show the failed calls to the driver (`oc -n openshift-storage logs deploy/csi-addons-controller-manager`), and the `csi-addons` sidecar in the PowerStore CSI controller pod shows the PowerStore API errors (`oc -n powerstore logs deploy/<powerstore-controller-deployment> -c csi-addons`). On the hub cluster, the DRPC does not report the application as available while the `VolumeGroupReplication` cannot become `primary`.

Common causes:

- `replication.storage.dell.com/replicationMode` is not `ASYNC`.
- `replication.storage.dell.com/rpo` is `Zero`, which is synchronous-only and unsupported in this preview.
- `sourceArray` or `targetArray` does not match a global ID in the PowerStore CSI array secret.
- `remoteSystem` is not the remote-system name configured in PowerStore Manager.
- The RPO value is not supported by the PowerStore array.

Because `spec.provisioner` and `spec.parameters` are immutable, correct a rejected parameter by creating a new `VolumeGroupReplicationClass` with the corrected values and updating the storage-class labels and DR policy as needed.

### Old-site PVs are stuck deleting after failover

This is a known issue in this Technology Preview. After the application fails over to the peer cluster, the old site has a `Secondary` `VolumeReplicationGroup`, and the old-site volumes are still the replication destination. If you delete a DR-protected workload PVC on the old site, OpenShift DR restores the reclaim policy of the PV from `Retain` to `Delete`, but PowerStore does not allow a volume to be removed from a replication-destination volume group, so Kubernetes retries the deletion indefinitely. The affected PVs remain in phase `Released` and repeatedly report errors similar to:

```text
failed to remove volume <id> from volume group: HTTP 422: Volumes cannot be removed from the replication destination volume group
```

The application on the new site and the volume copies on both arrays are not affected. To work around the issue, set the reclaim policy of each affected PV back to `Retain`:

```shell
oc --context <old-site-cluster> patch pv <pv-name> \
  -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'
```

Keep the reclaim policy set to `Retain` while the old-site volumes are still the replication destination of a live replication session. Return the policy to `Delete` only after the application is removed from DR protection and replication has been disabled.

## Additional details

- Recipe for Kubernetes object protection is required only if the DRPC uses `spec.kubeObjectProtection` and refers to a `Recipe` custom resource. Recipe is installed into `openshift-storage` from the `recipe` package on the `stable-4.22` channel; the namespace and operator group from step 2 are shared. If a `recipe.v4.22.*-rhodf` CSV is already present, do not install a second subscription.
- The OADP operator is required only for Velero-based backup and restore or for protecting discovered applications. It is not installed by the DF Multicluster Orchestrator. If you install OADP after the DR policy and DRPC resources already exist, restart the DR cluster operator on both managed clusters so that it detects the OADP installation:

  ```shell
  oc --context <managed-cluster-a> -n openshift-dr-system rollout restart deployment/ramen-dr-cluster-operator
  oc --context <managed-cluster-b> -n openshift-dr-system rollout restart deployment/ramen-dr-cluster-operator
  ```

- In this release, the **Topology** tab of the **Data services → Disaster recovery** page in the hub console does not show PowerStore clusters or their replication relationships. Use the verification commands in this article and PowerStore Manager to validate the storage topology.
- A bucket can be shared by multiple DR-protected applications in the same hub cluster. Do not use the same bucket for more than one hub cluster.
- Red Hat OpenShift Data Foundation 4.22 disaster recovery guide: https://docs.redhat.com/en/documentation/red_hat_openshift_data_foundation/4.22/html/configuring_openshift_data_foundation_disaster_recovery_for_openshift_workloads/index/
- Dell PowerStore CSI Operator installation on OpenShift: https://dell.github.io/csm-docs/docs/getting-started/installation/openshift/powerstore/csmoperator/
- Dell CSM replication concepts: https://dell.github.io/csm-docs/docs/concepts/replication/
- CSI-Addons VolumeGroupReplicationClass: https://github.com/csi-addons/kubernetes-csi-addons/blob/main/docs/volumegroupreplicationclass.md
- Ramen usage and DR operations: https://github.com/ramendr/ramen/blob/main/docs/usage.md
- Ramen S3 profile and DRCluster configuration: https://github.com/ramendr/ramen/blob/main/docs/configure.md
