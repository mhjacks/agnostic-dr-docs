# Configuring storage-agnostic disaster recovery for OpenShift workloads [Technology Preview]

This guide describes how to configure storage-agnostic disaster recovery (DR) for OpenShift workloads by using the CSI-Addons VolumeGroupReplication APIs. The Technology Preview scope is Dell PowerStore block storage in asynchronous (Async) mode. The documented use case is disaster recovery for OpenShift Virtualization virtual machines (VMs): the virtual machine disks are PersistentVolumeClaims (PVCs) on PowerStore block storage that are replicated as a volume group between the two arrays, and the VM, VMI, and related resources are captured and recovered by Kubernetes object protection.

> **Important**
>
> This feature is a **Technology Preview** and is not supported for production use. The initial scope is limited to:
>
> * Dell PowerStore block volumes.
> * Asynchronous replication with a non-zero recovery point objective (RPO).
> * Two managed OpenShift clusters and one Red Hat Advanced Cluster Management (RHACM) hub cluster.
> * Dell PowerStore volumes are replicated as a volume group through the CSI-Addons group replication APIs. You must create both a `VolumeGroupReplicationClass` and a `VolumeReplicationClass` on both managed clusters: OpenShift DR pairs the clusters from the `VolumeReplicationClass` labels, and the CSI-Addons controller passes the `VolumeReplicationClass` parameters to the driver when it enables the group replication on the PowerStore arrays. Per-volume replication through `VolumeReplication` has a known issue. See [Creating the VolumeReplicationClass](#vrc-create).
> * Disaster recovery for OpenShift Virtualization virtual machines. Both managed applications, which are deployed through an RHACM Subscription and Placement or a GitOps ApplicationSet, and discovered applications, which are deployed directly on a managed cluster, are supported. See [Managed and discovered applications](#managed-discovered-apps).
> * Removing DR protection does not clean up the PowerStore volume groups, protection policies, and replication sessions of the protected workload, and PVs that remain on the secondary cluster cannot be reclaimed until their volume group is deleted manually on the secondary array; the leftover-PV behavior is expected to be fixed in the generally available release. See [Removing DR protection from an application](#removing-dr-protection).
> * The DryRun mode for testing failover, the Technology Preview feature of OpenShift Data Foundation 4.22 that tests a failover without disrupting the production application, does not work with Dell PowerStore. Do not use DryRun mode with this workflow. See [Performing DR operations](#perform-dr).
> * After a failover, deleting workload PVCs on the cluster that previously hosted the application can leave its PVs stuck in a delete retry loop while the volumes are still the replication destination. See [Old-site PVs are stuck deleting after failover](#troubleshoot-pv-stuck-deleting).
>
> It does not include PowerStore Metro or synchronous replication, Dell CSM-DR, or `DellCSIReplicationGroup` workflows.

> **Note**
>
> Dell's public CSM documentation provides general PowerStore CSI driver installation and array replication concepts, but it might not yet document this storage-agnostic DR integration. This guide uses Dell-supported driver parameters and public CSI-Addons and OpenShift DR APIs. Where Dell documentation is available, it is referenced directly.

## Understanding the solution {#understanding-the-solution}

Storage-agnostic DR separates OpenShift DR orchestration from any specific storage backend. The storage CSI driver implements the CSI-Addons replication and volume-group APIs, and OpenShift DR uses those APIs to protect, promote, demote, and resynchronize groups of PersistentVolumeClaims (PVCs).

Storage-agnostic DR on Dell PowerStore uses the following components:

- **Red Hat Advanced Cluster Management (RHACM):** manages the hub and the two managed OpenShift clusters.
- **OpenShift DR:** creates and manages `DRPolicy`, `DRPlacementControl`, and `VolumeReplicationGroup` resources. There is a hub DR operator and each managed cluster also runs a cluster DR operator.
- **CSI-Addons controller:** provides the cluster-side `VolumeReplicationClass`, `VolumeGroupReplicationClass`, `VolumeGroupReplication`, and `VolumeGroupReplicationContent` APIs.
- **Recipe:** provides the `Recipe` custom resource, which defines the Kubernetes objects that are captured and recovered for a protected workload, such as the VM, VMI, and related resources of a virtual machine. The Recipe custom resource definition (CRD) is required for the DR cluster Operator to run. See [Installing Recipe for Kubernetes object protection](#installing-recipe-for-k8s-object-protection).
- **OpenShift API for Data Protection / OADP:** deploys Velero, which backs up and restores the Kubernetes objects of the protected workload. OADP is required for Kubernetes object protection. See [Installing OADP for application backup and restore](#installing-oadp-for-app-backup-restore).
- **Dell CSI Driver for PowerStore 1.19.0 or later:** exposes PowerStore volume and volume-group replication operations through CSI-Addons.
- **PowerStore remote systems and replication sessions:** replicate one or more PowerStore volume groups from the source array to the target array.

### Deployment topology {#deployment-topology}

This implementation uses one hub cluster and two managed clusters. Each managed cluster has its own persistent storage backed by a Dell PowerStore volume group. Content is replicated asynchronously from a source volume group (PowerStore A) to a target volume group (PowerStore B), as shown in the following diagram:

```
                +------------------------+
                |       RHACM hub        |
                |      OpenShift DR      |
                +-----------+------------+
                            |
              +-------------+-------------+
              |                           |
   +----------v----------+     +----------v----------+
   |  Managed cluster A  |     |  Managed cluster B  |
   |  PowerStore CSI     |     |  PowerStore CSI     |
   |  DR Cluster Operator|     |  DR Cluster Operator|
   |  CSI-Addons         |     |  CSI-Addons         |
   |  OADP               |     |  OADP               |
   +----------+----------+     +----------+----------+
              |                           |
      +-------v-------+         +-------v-------+
      | PowerStore A  | ------> | PowerStore B  |
      | source group  |  async  | replica group |
      +---------------+         +---------------+
```

Replication flows in one direction at a time. When you fail over or relocate the application, OpenShift DR reverses the direction: the array at the new active site becomes the replication source, and the previously active array becomes the replication destination.

> **Important**
>
> In this Technology Preview, the console UI topology tab does not show PowerStore clusters or their replication relationships, even when the PowerStore arrays and group replication are correctly configured. Use the verification commands in this guide and PowerStore Manager to validate the storage topology. For more information, see [Console topology view does not show PowerStore clusters](#troubleshoot-console-topology).

### What OpenShift DR creates {#what-openshift-dr-creates}

> **Important**
>
> Do not create `VolumeGroupReplication` or `VolumeGroupReplicationContent` resources manually. OpenShift DR identifies the resources that it manages by the ownership labels and annotations that it sets when it creates them. Manually created resources do not include these markings, which prevents OpenShift DR from managing them correctly; for example, their replication state is not updated during failover and relocation. Manually created group resources are untested and unsupported in this Technology Preview.

When you create a `DRPolicy`, OpenShift DR reads the storage classes and replication classes of the managed clusters that the policy includes and records each matching class pair as a peer class in `DRPolicy.status.async.peerClasses`. For PowerStore group replication, the peer class must report `grouping: true`, which requires both the `VolumeReplicationClass` and the `VolumeGroupReplicationClass` described in [Creating and installing the replication classes](#vgrc). See [Creating a DR policy](#dr-policy) for the verification steps.

After you create a `DRPlacementControl` (DRPC), OpenShift DR selects the PVCs by using the DRPC `pvcSelector`, selects the matching `VolumeReplicationClass` and `VolumeGroupReplicationClass` by using the storage class provisioner, labels, and `schedulingInterval`, labels the PVCs with `ramendr.openshift.io/consistency-group`, and creates a `VolumeGroupReplication` resource in the application namespace that references both class names. The CSI-Addons controller then creates the companion `VolumeReplication` resource of the group, which is described in [Creating the VolumeReplicationClass](#vrc-create).

> **Important**
>
> You are responsible for creating and labeling the storage class and the replication classes. OpenShift DR manages the resulting group resources.

### Managed and discovered applications {#managed-discovered-apps}

Storage-agnostic DR supports the following application types:

- **Managed applications** are deployed and managed by RHACM or GitOps. The application is deployed on a managed cluster through an RHACM Subscription and a Placement, or through an Argo CD ApplicationSet, and RHACM or GitOps controls its lifecycle. OpenShift DR moves the application between the clusters that the DR policy defines. The example procedures in this guide use a managed application. See [Protecting an application](#protect-app).
- **Discovered applications** are deployed directly on one of the managed clusters, for example by using `oc apply`, the OpenShift Virtualization console, or Helm. RHACM can discover and display these applications, but it does not manage their lifecycle.

Both application types are supported in this Technology Preview, including virtual machines that are deployed by either method.

Discovered applications require Kubernetes object protection on the DRPC (`spec.kubeObjectProtection`), because there is no RHACM or GitOps source of truth from which to redeploy them. OpenShift DR recovers the Kubernetes objects of the application, such as the VM, VMI, and related resources, from the S3 store. Kubernetes object protection requires the Recipe and OADP components, and it uses the Velero instance that the `DataProtectionApplication` resource deploys. See [Installing Recipe for Kubernetes object protection](#installing-recipe-for-k8s-object-protection) and [Installing OADP for application backup and restore](#installing-oadp-for-app-backup-restore).

To enroll a discovered application, use the **Enroll application** control on the **Protected applications** page of the hub console. The `DRPlacementControl` (DRPC) and Placement resources for a discovered application are created in the `openshift-dr-ops` namespace on the hub cluster.

For virtual machines, you can also manage DR protection for individual VMs or groups of VMs from the **Virtual machines** page of the RHACM console: select **Fleet Virtualization** in the left navigation menu, select the virtual machine, and click **Actions → Manage disaster recovery**. Each virtual machine receives its own DRPC, so virtual machines in the same namespace can fail over and relocate independently. This flow requires the OpenShift Virtualization Operator on the hub cluster.

> **Note**
>
> The virtual machine to be protected must be created and running in a namespace on a managed cluster. Confirm that it has reached the **Running** state before you enroll it or trigger a failover or relocation for it.

For detailed procedures for protecting discovered applications and for granular DR for virtual machines, see the Red Hat DR guide listed in the "Additional resources" section.

## Prerequisites {#prereqs}

- You have installed and configured an RHACM hub cluster that manages two OpenShift Container Platform clusters. See the [RHACM installation documentation](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_management_for_kubernetes/5.0).
- On the 4.22 Technology Preview builds, you have installed the OpenShift GitOps Operator on the hub cluster. The DF Multicluster Orchestrator Operator on these builds requires the `argoproj.io` custom resource definitions that the OpenShift GitOps Operator installs; this requirement is specific to the Technology Preview and is removed in the generally available release. For instructions, see [Installing Red Hat OpenShift GitOps](https://docs.redhat.com/en/documentation/red_hat_openshift_gitops/1.22/html/installing_gitops/installing-openshift-gitops).
- You have installed the DF Multicluster Orchestrator Operator on the hub cluster. This provides the DR orchestrator on the hub cluster. See [Installing the DF Multicluster Orchestrator on the hub cluster](#installing-df-mc-orchestrator-on-hub-cluster) for instructions.
- You have installed the CSI-Addons Operator on both managed clusters. See [Installing the CSI-Addons Operator](#installing-the-csi-addons-operator) for instructions.
- You have installed the Recipe Operator and the OADP Operator on both managed clusters. See [Installing Recipe for Kubernetes object protection](#installing-recipe-for-k8s-object-protection) and [Installing OADP for application backup and restore](#installing-oadp-for-app-backup-restore) for instructions.
- You have installed the OpenShift Virtualization Operator on both managed clusters, and on the hub cluster if you use the **Fleet Virtualization** console to manage DR for virtual machines. The protected workloads are virtual machines whose disk PVCs are replicated between the PowerStore arrays.
- You have **not** installed OpenShift Data Foundation (ODF), a `StorageCluster`, or Ceph on the hub or the managed clusters.
- You have installed the Dell CSI Driver for PowerStore version 1.19.0 (chart `csi-powerstore` 2.19.0) or later on both managed clusters by using Helm. Do not use the Dell CSM Operator for this Technology Preview; it cannot override the `csi-addons` sidecar image to the required Red Hat image. See [Installing PowerStore CSI and enabling CSI-Addons replication](#installing-powerstore-csi-and-enabling-csi-addons-replication).
- Both PowerStore arrays are configured as remote systems of each other.
- PowerStore management and replication networks are healthy and the remote-system data connection state is `Complete`.
- All worker nodes that run protected workloads have the required PowerStore FC, iSCSI, or NVMe/TCP connectivity.
- You have planned an asynchronous Recovery Point Objective (RPO). This guide uses a five-minute RPO.
- You have provided an S3-compatible object store for OpenShift DR metadata, and configured the required S3 profiles. See [Configuring S3 profiles for user-provided S3 storage](#s3-storage). For the GitOps setup, see the [Red Hat DR guide](https://docs.redhat.com/en/documentation/red_hat_openshift_data_foundation/4.22/html/configuring_openshift_data_foundation_disaster_recovery_for_openshift_workloads/index/).

> **Warning**
>
> Do not enable Dell CSM-DR and CSI-Addons replication for the same PowerStore CSI driver. They manage different replication APIs and can conflict.

## Preparing PowerStore {#preparing-powerstore}

Perform these steps in PowerStore Manager, or by using your PowerStore automation tooling.

1. On PowerStore A, add PowerStore B as a remote system.
2. On PowerStore B, add PowerStore A as a remote system.
3. Verify that both remote systems are reachable from both managed clusters and that the data connection state is healthy.
4. Record the following values for each array:
   - **Name:** the remote-system name displayed in PowerStore Manager.
   - **Global ID:** the PowerStore global ID of the array. The global ID of the local array is configured in the CSI driver array secret.
5. Select an asynchronous RPO. For a five-minute policy, use:
   - `schedulingInterval: 5m` in the OpenShift DR resources.
   - `replication.storage.dell.com/rpo: Five_Minutes` in the PowerStore replication class.

> **Note**
>
> The driver creates the PowerStore volume group, protection policy, and replication rule when the `VolumeGroupReplication` resource is reconciled. You do not need to pre-create a protection policy for this workflow.

Supported PowerStore asynchronous RPO values include `Five_Minutes`, `Fifteen_Minutes`, `Thirty_Minutes`, `One_Hour`, `Six_Hours`, `Twelve_Hours`, and `One_Day`. `Zero` is used only for synchronous replication and is outside the Technology Preview scope.

> **Important**
>
> The first synchronization of a newly protected volume group can exceed the configured RPO because of the way PowerStore implements asynchronous replication. Subsequent synchronization cycles are governed by the configured RPO. Monitor the initial synchronization to completion before using the RPO to estimate potential data loss.

## Installing PowerStore CSI and enabling CSI-Addons replication {#installing-powerstore-csi-and-enabling-csi-addons-replication}

Install the Dell CSI Driver for PowerStore 1.19.0 or later on both managed clusters by using Helm. Follow [Dell's PowerStore CSI Helm installation guide](https://dell.github.io/csm-docs/docs/getting-started/installation/kubernetes/powerstore/helm/) with the changes in this section. The Helm chart is `csi-powerstore` version 2.19.0 (`appVersion` 2.19.0) from `https://dell.github.io/helm-charts` and includes OpenShift SCC handling, so the same chart works on OpenShift. Do not use the OpenShift Operator path for this Technology Preview; the Dell CSM Operator cannot override the `csi-addons` sidecar image to the required Red Hat image.

> **Note**
>
> The Dell CSM Operator path is not supported for this Technology Preview. Its `ContainerStorageModule` CRD forbids overriding `spec.driver.sideCars[].image` when `spec.version` is set (CEL validation), and its bundled `csi-addons-replication` module hardcodes the image to `quay.io/csiaddons/k8s-sidecar:v0.15.1` in `operatorconfig/moduleconfig/csi-addons-replication/v1.0.0/container.yaml`. Only a `customRegistry` mirror rewrite could change it. The Helm chart supports `images.csiAddons.image` directly, so this guide requires Helm.

> **Note**
>
> Configure the driver's array secret on each managed cluster with the local PowerStore array only: the array that serves the cluster's volumes. Do not include the remote array in the driver configuration. In some environments, the remote array is not accessible from the local cluster, and including it in the configuration causes the driver to fail at startup.

1. On each managed cluster, create the array secret `powerstore-config` in the target namespace (this guide uses `powerstore`). The secret must contain the local PowerStore array only. See Dell's Helm guide for the secret format.

2. Add the Dell Helm repository:

   ```shell
   helm repo add dell https://dell.github.io/helm-charts
   helm repo update
   ```

3. Fetch the default values for the PowerStore chart so you can edit them:

   ```shell
   wget https://github.com/dell/helm-charts/raw/csi-powerstore-2.19.0/charts/csi-powerstore/values.yaml \
     -O my-powerstore-settings.yaml
   ```

4. Edit `my-powerstore-settings.yaml`:

   - Set `images.csiAddons.image` to the Red Hat CSI-Addons sidecar image that matches your installed CSI-Addons Operator (4.22). Use the image shipped with that Operator — obtain the exact tag or digest from its CSV `relatedImages`:

     ```shell
     oc -n openshift-storage get csv \
       -o jsonpath='{range .items[*].spec.relatedImages[?(@.name=="csi-addons-sidecar")].image}{"\n"}{end}' | head -n 1
     # or, if the CSV name is known:
     oc -n openshift-storage get csv odf-csi-addons-operator.v4.22.12-rhodf -n openshift-storage \
       -o jsonpath='{.spec.relatedImages[?(@.name=="csi-addons-sidecar")].image}{"\n"}'
     ```

     Example value (replace the tag with the one from the CSV, for example `4.22-11` or the exact digest):

     ```yaml
     images:
       csiAddons:
         image: registry.redhat.io/odf4/odf-csi-addons-sidecar-rhel9:4.22
     ```

     The image is `registry.redhat.io/odf4/odf-csi-addons-sidecar-rhel9` (errata RHBA-2024:4217). You must be logged in to `registry.redhat.io` or have the image mirrored. If you use a digest, use the full `image@sha256:...` form from `relatedImages`.

   - Enable CSI-Addons replication and disable legacy CSM-DR:

     ```yaml
     controller:
       csiAddonsReplication:
         enabled: true
     disasterRecovery:
       enabled: false
     ```

     `controller.csiAddonsReplication.enabled` renders the driver env `X_CSI_CSIADDONS_REPLICATION_ENABLED=true`. `disasterRecovery.enabled` renders `X_CSM_DR_ENABLED`; it defaults to `true` in the chart, so you must explicitly set it to `false` for this workflow.

5. Install or upgrade the driver on each managed cluster. Repeat in every managed cluster with that cluster's `my-powerstore-settings.yaml` (local array secret and topology values differ):

   ```shell
   helm upgrade --install powerstore dell/csi-powerstore \
     -n powerstore --version 2.19.0 \
     -f my-powerstore-settings.yaml \
     --create-namespace
   ```

   The release name `powerstore` creates a controller deployment named `powerstore-controller` (`{{ .Release.Name }}-controller`).

Verify that the driver and injected `csi-addons` sidecar are running:

```shell
oc --context <managed-cluster-a> -n powerstore get pods
oc --context <managed-cluster-b> -n powerstore get pods
```

Each `powerstore-controller` pod must include a ready `csi-addons` container.

> **Note**
>
> The `csi-addons` container in the driver pods is a sidecar that the Dell Helm chart injects when `controller.csiAddonsReplication.enabled` is `true`, using the Red Hat image from `images.csiAddons.image` (rendered in `templates/controller.yaml`). It is installed with the Dell CSI Driver, not by the CSI-Addons Operator. The CSI-Addons Operator, which is installed later in this guide, runs the cluster-side controller that watches the `VolumeGroupReplication` resources and calls this sidecar. See [Installing the CSI-Addons Operator](#installing-the-csi-addons-operator).

## Installing the CSI-Addons Operator {#installing-the-csi-addons-operator}

Install the CSI-Addons Operator on both managed clusters by using a subscription. This operator installs the CSI-Addons controller and the required custom resource definitions.

> **Note**
>
> The `openshift-storage` namespace is required by the Operator. Creating the subscription does not install a `StorageCluster` or the storage stack.

In the web console, the Operator is listed in the **Red Hat Operators** catalog source in the **Ecosystem → Software Catalog** page under the name **CSI Addons**. The package name in the subscription is `odf-csi-addons-operator`.

To install the Operator using the web console:

1. Log in to the OpenShift console of managed cluster A, and navigate to **Ecosystem → Software Catalog**.
2. In the **Filter by keyword** field, enter `CSI Addons`.
3. Click the **CSI Addons** tile, and then click **Install**.
4. On the **Install Operator** page, set the following options:
   - **Update channel:** `stable-4.22`
   - **Installation mode:** **A specific namespace on the cluster**, and select `openshift-storage` as the installed namespace
   - **Update approval:** **Automatic**
5. Click **Install**, and wait for the **CSI Addons** Operator to show status **Succeeded** on the **Installed Operators** page in the `openshift-storage` project.
6. Repeat these steps on managed cluster B.

To install the Operator using the CLI, create the `Namespace`, the `OperatorGroup`, and the `Subscription`. The `openshift-storage` namespace does not exist on a cluster that does not already run the storage stack, and a subscription cannot be created in a namespace that has no Operator group:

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

Apply these resources on managed cluster A and managed cluster B. If the `openshift-storage` namespace and its Operator group already exist, for example because another Operator in this guide was installed first, apply only the subscription.

Verify the installation:

```shell
oc --context <managed-cluster-a> -n openshift-storage get subscription odf-csi-addons-operator
oc --context <managed-cluster-b> -n openshift-storage get subscription odf-csi-addons-operator

oc --context <managed-cluster-a> -n openshift-storage get csv | grep odf-csi-addons-operator
oc --context <managed-cluster-b> -n openshift-storage get csv | grep odf-csi-addons-operator

oc --context <managed-cluster-a> -n openshift-storage get deploy | grep csi-addons
oc --context <managed-cluster-b> -n openshift-storage get deploy | grep csi-addons

oc --context <managed-cluster-a> get crd \
  volumegroupreplicationclasses.replication.storage.openshift.io
oc --context <managed-cluster-b> get crd \
  volumegroupreplicationclasses.replication.storage.openshift.io

oc --context <managed-cluster-a> get crd \
  volumereplicationclasses.replication.storage.openshift.io
oc --context <managed-cluster-b> get crd \
  volumereplicationclasses.replication.storage.openshift.io
```

> **Important**
>
> Do not install the upstream `kubernetes-csi-addons` manifests directly. Use the CSI-Addons Operator subscription shown above.

## Installing Recipe for Kubernetes object protection {#installing-recipe-for-k8s-object-protection}

Install the Recipe Operator on both managed clusters. The `recipes.ramendr.openshift.io` custom resource definition (CRD) that the Operator installs is required: when the DR cluster operator starts, it begins watching `Recipe` resources, and if the CRD is missing, the `ramen-dr-cluster-operator` pod in `openshift-dr-system` enters a `CrashLoopBackOff` state. The failure pattern is the same as the one that is described in [DR cluster Operator fails to start on managed clusters](#troubleshoot-operator-fails-to-start). Install Recipe on both managed clusters before you create the `DRCluster` resources, which deploy the DR cluster operator.

Recipe is also used functionally: a `Recipe` custom resource defines the Kubernetes objects that are captured and recovered for a workload whose DRPC uses `spec.kubeObjectProtection`, such as the VM, VMI, and related resources of a virtual machine. See [Managed and discovered applications](#managed-discovered-apps).

On both managed clusters, first determine whether Recipe is already installed:

```shell
oc --context <managed-cluster-a> -n openshift-storage get csv
oc --context <managed-cluster-b> -n openshift-storage get csv
```

If the output already contains a `recipe.v4.22.*-rhodf` CSV, do not create another Recipe subscription. If Recipe is absent, install the Recipe Operator version 4.22 from `redhat-operators`.

> **Note**
>
> Recipe is installed into the `openshift-storage` namespace, which also hosts the CSI Addons Operator. If you have not installed the CSI Addons Operator on the cluster, first create the `openshift-storage` namespace and its Operator group as described in [Installing the CSI-Addons Operator](#installing-the-csi-addons-operator). Otherwise, both the check command above and the subscription fail, because the namespace does not exist.

In the web console, Recipe is listed in the **Red Hat Operators** catalog source in the **Ecosystem → Software Catalog** page under the name **Recipe**. The package name in the subscription is `recipe`.

To install Recipe from the web console:

1. In the OpenShift console of managed cluster A, navigate to **Ecosystem → Software Catalog**.
2. In the **Filter by keyword** field, enter `Recipe`.
3. Click the **Recipe** tile, and then click **Install**.
4. On the **Install Operator** page, set the following options:
   - **Update channel:** `stable-4.22`
   - **Installation mode:** **A specific namespace on the cluster**, and select `openshift-storage` as the installed namespace
   - **Update approval:** **Automatic**
5. Click **Install**, and wait for the **Recipe** Operator to show status **Succeeded** on the **Installed Operators** page in the `openshift-storage` project.
6. Repeat these steps on managed cluster B.

To install Recipe from the CLI, apply the following subscription:

```yaml
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: recipe
  namespace: openshift-storage
spec:
  channel: stable-4.22
  installPlanApproval: Automatic
  name: recipe
  source: redhat-operators
  sourceNamespace: openshift-marketplace
  startingCSV: recipe.v4.22.9-rhodf
```

Verify the installation:

```shell
oc --context <managed-cluster-a> -n openshift-storage get subscription recipe
oc --context <managed-cluster-b> -n openshift-storage get subscription recipe

oc --context <managed-cluster-a> -n openshift-storage get csv | grep recipe
oc --context <managed-cluster-b> -n openshift-storage get csv | grep recipe

oc --context <managed-cluster-a> get crd recipes.ramendr.openshift.io
oc --context <managed-cluster-b> get crd recipes.ramendr.openshift.io
```

> **Note**
>
> Because the subscription uses automatic update approval, Operator Lifecycle Manager can replace the installed CSV with a newer one from the same channel. Do not pin verification commands to the exact CSV version; select the CSV by name, as shown above.

> **Note**
>
> Some installations of the storage stack create the Recipe subscription automatically as a dependency. In that case, use the existing subscription and CSV instead of installing a second copy.

## Installing OADP for application backup and restore {#installing-oadp-for-app-backup-restore}

Install the OpenShift API for Data Protection (OADP) Operator on both managed clusters, and create a `DataProtectionApplication` resource on each. OADP is required:

- The DR cluster operator watches the Velero custom resources during startup. If the Velero CRDs are missing because the OADP Operator is not installed, the `ramen-dr-cluster-operator` pod in `openshift-dr-system` enters a `CrashLoopBackOff` state. The failure pattern is the same as the one that is described in [DR cluster Operator fails to start on managed clusters](#troubleshoot-operator-fails-to-start). Install OADP on both managed clusters before you create the `DRCluster` resources, which deploy the DR cluster operator.
- Kubernetes object protection uses the Velero instance that OADP deploys to back up and restore the Kubernetes objects of a protected workload, such as the VM, VMI, and related resources of a virtual machine. Recipe defines which objects are captured; Velero performs the capture and the recovery.
- Discovered applications cannot be redeployed from RHACM or GitOps, so they always require Kubernetes object protection. See [Managed and discovered applications](#managed-discovered-apps).

OADP is not installed by the DF Multicluster Orchestrator Operator that provides the DR orchestrator.

On each managed cluster, first determine whether OADP is already installed:

```shell
oc --context <managed-cluster-a> -n openshift-adp get csv
oc --context <managed-cluster-b> -n openshift-adp get csv
```

If the `openshift-adp` namespace does not exist, or if the output does not contain an `oadp-operator` CSV, install the Operator as described in this section. If OADP is already installed, use the existing subscription and CSV instead of installing a second copy.

In the web console, the Operator is listed in the **Red Hat Operators** catalog source in the **Ecosystem → Software Catalog** page under the name **OADP Operator**. The package name in the subscription is `redhat-oadp-operator`.

To install the Operator from the web console:

1. Log in to the OpenShift console of managed cluster A, and navigate to **Ecosystem → Software Catalog**.
2. In the **Filter by keyword** field, enter `OADP`.
3. Click the **OADP Operator** tile, and then click **Install**.
4. On the **Install Operator** page, set the following options:
   - **Update channel:** `stable`
   - **Installation mode:** **A specific namespace on the cluster**, and select `openshift-adp` as the installed namespace
   - **Update approval:** **Automatic**
5. Click **Install**, and wait for the **OADP Operator** to show status **Succeeded** on the **Installed Operators** page in the `openshift-adp` project.
6. Repeat these steps on managed cluster B.

To install the Operator from the CLI, create the namespace, the Operator group, and the subscription:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: openshift-adp
---
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata:
  name: oadp-operator-group
  namespace: openshift-adp
spec:
  targetNamespaces:
    - openshift-adp
---
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: redhat-oadp-operator
  namespace: openshift-adp
spec:
  channel: stable
  installPlanApproval: Automatic
  name: redhat-oadp-operator
  source: redhat-operators
  sourceNamespace: openshift-marketplace
  startingCSV: oadp-operator.v1.6.2
```

Apply these resources on managed cluster A and managed cluster B.

> **Note**
>
> The `stable` channel contains the OADP version that is supported for the OpenShift version of the cluster. On OpenShift Container Platform 4.22, this is OADP 1.6, which deploys Velero 1.18 when the `DataProtectionApplication` resource is created. In the `redhat-operators` catalog on OpenShift Container Platform 4.22, `stable` is the only channel of the `redhat-oadp-operator` package. Do not substitute a version-specific channel such as `stable-1.6`, which does not exist in the catalog and prevents the subscription from resolving.

Verify the installation:

```shell
oc --context <managed-cluster-a> -n openshift-adp get subscription redhat-oadp-operator
oc --context <managed-cluster-b> -n openshift-adp get subscription redhat-oadp-operator

oc --context <managed-cluster-a> -n openshift-adp get csv | grep oadp
oc --context <managed-cluster-b> -n openshift-adp get csv | grep oadp

oc --context <managed-cluster-a> -n openshift-adp get pods
oc --context <managed-cluster-b> -n openshift-adp get pods
```

The `openshift-adp-controller-manager` pod must be running on both clusters.

### Creating the DataProtectionApplication {#oadp-dpa}

Installing the Operator does not deploy Velero. Velero is deployed when you create a `DataProtectionApplication` custom resource in the `openshift-adp` namespace. Create the following resource on managed cluster A and managed cluster B:

```yaml
apiVersion: oadp.openshift.io/v1alpha1
kind: DataProtectionApplication
metadata:
  labels:
    app.kubernetes.io/component: velero
  name: velero
  namespace: openshift-adp
spec:
  backupImages: false
  configuration:
    nodeAgent:
      enable: false
      uploaderType: kopia
    velero:
      defaultPlugins:
        - openshift
        - aws
        - kubevirt
      noDefaultBackupLocation: true
```

The `aws` plugin supports S3-compatible object stores, and the `kubevirt` plugin is required for backing up and restoring virtual machine resources. A default backup location is not configured: OpenShift DR distributes the S3 credentials of the DR configuration to the `openshift-adp` namespace and manages the backup storage that Kubernetes object protection uses. For the supported backup storage providers and the full `DataProtectionApplication` configuration reference, see the OADP documentation listed in the "Additional resources" section.

Verify that the `DataProtectionApplication` resource is created and that the `velero` pod is running on both clusters:

```shell
oc --context <managed-cluster-a> -n openshift-adp get dpa
oc --context <managed-cluster-b> -n openshift-adp get dpa

oc --context <managed-cluster-a> -n openshift-adp get pods
oc --context <managed-cluster-b> -n openshift-adp get pods
```

> **Important**
>
> If you install OADP after the DR policy and DRPlacementControl resources already exist, restart the DR cluster operator on both managed clusters so that it detects the OADP installation:
>
> ```shell
> oc --context <managed-cluster-a> -n openshift-dr-system delete pod -l app=ramen-dr-cluster
> oc --context <managed-cluster-b> -n openshift-dr-system delete pod -l app=ramen-dr-cluster
> ```
>
> Delete the pods instead of running `rollout restart` on the deployment. The `ramen-dr-cluster-operator` deployment is deployed and managed by the DR hub Operator on the hub cluster, which reverts the changes that a `rollout restart` makes to the deployment, so the restart never takes effect. The deleted pods are recreated immediately and detect the OADP installation on startup.

## Installing the DF Multicluster Orchestrator on the hub cluster {#installing-df-mc-orchestrator-on-hub-cluster}

The DF Multicluster Orchestrator Operator installs the DR orchestrator, the `ramen-hub-operator`, on the RHACM hub cluster. The DR orchestrator provides the `DRCluster`, `DRPolicy`, and `DRPlacementControl` custom resources and the `ramen-hub-operator-config` ConfigMap that the remaining sections of this guide configure and use.

> **Important**
>
> On the 4.22 Technology Preview builds, install the OpenShift GitOps Operator on the hub cluster before you install the DF Multicluster Orchestrator Operator. When the orchestrator's `odfmo-controller-manager` pod starts on these builds, it sets up an index for GitOps ApplicationSet resources, which requires the `argoproj.io` custom resource definitions that the OpenShift GitOps Operator installs. If OpenShift GitOps is missing, the pod enters a `CrashLoopBackOff` state with a `failed to setup ApplicationSet index` error message, and the DF Multicluster Orchestrator CSV never reaches the `Succeeded` phase. The dependency is not declared in the Operator metadata, so Operator Lifecycle Manager installs the DF Multicluster Orchestrator Operator regardless of whether OpenShift GitOps is present. This requirement is specific to the 4.22 Technology Preview; in the generally available release, the orchestrator starts without OpenShift GitOps and watches ApplicationSet resources dynamically once the OpenShift GitOps Operator is installed. See the OpenShift GitOps documentation listed in the "Additional resources" section.

In the web console, the Operator is listed in the **Red Hat Operators** catalog source in the **Ecosystem → Software Catalog** page under the name **DF Multicluster Orchestrator**. The package name in the subscription is `odf-multicluster-orchestrator`.

Storage-agnostic DR requires only this Operator on the hub cluster. Do not install the storage stack, and do not create a `StorageCluster` resource, on the hub cluster.

To install the Operator from the web console:

1. Log in to the OpenShift console of the hub cluster, and navigate to **Ecosystem → Software Catalog**.
2. In the **Filter by keyword** field, enter `Multicluster Orchestrator`.
3. Click the **DF Multicluster Orchestrator** tile, and then click **Install**.
4. On the **Install Operator** page, set the following options:
   - **Update channel:** `stable-4.22`
   - **Installation mode:** **All namespaces on the cluster (default)**
   - **Installed namespace:** `openshift-operators`
   - **Update approval:** **Automatic**
5. Click **Install**, and wait for the operator to show status **Succeeded** on the **Installed Operators** page.

To install the Operator from the CLI, apply the following subscription on the hub cluster. The `openshift-operators` namespace already contains the global Operator group that the subscription requires, so no namespace or Operator group must be created:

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

> **Note**
>
> Do not modify the `drClusterOperator` section of the `ramen-hub-operator-config` ConfigMap. The DR hub Operator uses this configuration to deploy the DR cluster Operator to the managed clusters automatically when you create the `DRCluster` resources.

## Creating and installing the replication classes {#vgrc}

The `VolumeGroupReplicationClass` is cluster-scoped and must be installed on both managed clusters. Use the same class name and group replication ID on both clusters, but reverse the local and remote PowerStore values.

In addition to the `VolumeGroupReplicationClass`, you must create a `VolumeReplicationClass` on both managed clusters. The `VolumeReplicationClass` has two roles. First, OpenShift DR pairs the managed clusters of a DR policy for asynchronous DR from the `ramendr.openshift.io/replicationid` label of a `VolumeReplicationClass`: a peer class forms only when both clusters report a `VolumeReplicationClass` with a common replication ID, and the group replication ID of the `VolumeGroupReplicationClass` is not considered without such a pair. Second, the CSI-Addons controller passes the parameters of the `VolumeReplicationClass` to the PowerStore driver when it enables the group replication on the arrays. Keep the parameters of the two classes identical on each cluster, except that the `VolumeReplicationClass` does not take the `volumeGroupPrefix` parameter. See [Creating the VolumeReplicationClass](#vrc-create).

Set the `ramendr.openshift.io/resync-on-primary: "true"` label on every `VolumeGroupReplicationClass` used for PowerStore group replication. The label is required for OpenShift DR's resynchronize-on-primary behavior. Do not set the corresponding label on `DRPlacementControl`.

Set the `ramendr.openshift.io/accessibleTopology` parameter on every `VolumeGroupReplicationClass` used for PowerStore group replication. The parameter is required for the recovery of the workload on the peer cluster, and its value must contain the topology keys of the PowerStore arrays attached to the nodes in the managed cluster; see [Restricting restored volumes to accessible nodes](#vgrc-restrict-volumes-to-accessible-nodes).

### Values used in the examples {#vgrc-example-values}

| Value | Managed cluster A | Managed cluster B |
| --- | --- | --- |
| PowerStore global ID | `<powerstore-a-global-id>` | `<powerstore-b-global-id>` |
| Remote PowerStore global ID | `<powerstore-b-global-id>` | `<powerstore-a-global-id>` |
| Remote system name | `<powerstore-b-name>` | `<powerstore-a-name>` |
| Local storage ID label | `powerstore-a` | `powerstore-b` |
| Accessible topology | `<powerstore-a-accessible-topology>` | `<powerstore-b-accessible-topology>` |

Use a stable value for `ramendr.openshift.io/storageid` that identifies the local storage backend. The array global ID is a good choice. Use the same `groupreplicationid` value on both clusters so OpenShift DR can identify the peer relationship. Use the same `replicationid` value on both clusters for the same reason; see [Creating the VolumeReplicationClass](#vrc-create).

> **Note**
>
> The `ramendr.openshift.io/replication-class` label is not interpreted by the PowerStore CSI driver. OpenShift DR uses it as the user-defined selector from `DRPolicy.spec.replicationClassSelector` to list candidate `VolumeReplicationClass` and `VolumeGroupReplicationClass` resources. The label key and value are arbitrary, but `ramendr.openshift.io/replication-class` is the convention used in OpenShift DR documentation. Keep the label value identical to the value in the DR policy.

### Labeling the PowerStore storage class {#vgrc-label-powerstore-storage-class}

Create or update the PowerStore block storage class on both managed clusters. Use the same storage-class name on both clusters, but set the `ramendr.openshift.io/storageid` label and the `arrayID` parameter to the local storage of the cluster being configured. Set the `ramendr.openshift.io/replicationid` and `ramendr.openshift.io/groupreplicationid` labels to the same common values on both clusters.

The following example is for managed cluster A:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: powerstore-block
  labels:
    ramendr.openshift.io/storageid: powerstore-a
    ramendr.openshift.io/groupreplicationid: powerstore-async
    ramendr.openshift.io/replicationid: powerstore-async
provisioner: csi-powerstore.dellemc.com
reclaimPolicy: Delete
volumeBindingMode: Immediate
parameters:
  arrayID: <powerstore-a-global-id>
  csi.storage.k8s.io/fstype: xfs
```

On managed cluster B, create the same storage-class name and parameters, but use:

- `ramendr.openshift.io/storageid: powerstore-b`
- `arrayID: <powerstore-b-global-id>`

Keep the `ramendr.openshift.io/groupreplicationid` and `ramendr.openshift.io/replicationid` labels identical to the values on managed cluster A.

> **Important**
>
> The storage class must carry the `ramendr.openshift.io/replicationid` label, in addition to `ramendr.openshift.io/storageid` and `ramendr.openshift.io/groupreplicationid`. When OpenShift DR creates the `VolumeGroupReplication` for a protected application, it matches the `VolumeReplicationClass` that is described in [Creating the VolumeReplicationClass](#vrc-create) against the storage class of the protected PVCs by provisioner, scheduling interval, `storageid` label, and `replicationid` label. If the storage class does not carry a matching `ramendr.openshift.io/replicationid` label, the `VolumeGroupReplication` is not created and the application protection does not complete, even though the DR policy peer classes formed correctly.

> **Note**
>
> Dell PowerStore CSI supports both `xfs` and `ext4` for block volumes. Dell uses `ext4` as its default, but `xfs` is shown here because it is the common Red Hat choice for large block volumes. Use the filesystem type required by your application and existing storage classes.

> **Important**
>
> Do not use the `replication.storage.dell.com/isReplicationEnabled`, `remoteStorageClassName`, or `remoteClusterID` storage-class parameters from Dell CSM-DR. Storage-agnostic DR uses a normal PowerStore storage class and carries replication settings in the CSI-Addons replication class.

> **Important**
>
> Configure PowerStore replication only through the replication classes that this chapter describes. Per-volume replication through a `VolumeReplication` resource with a PersistentVolumeClaim data source is unsupported in this Technology Preview because of a known issue in the Dell per-volume replication path; see [Creating the VolumeReplicationClass](#vrc-create).

### Creating the VolumeGroupReplicationClass {#vgrc-create}

The `VolumeGroupReplicationClass` configures PowerStore group replication. Create the following object on managed cluster A:

```yaml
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
    ramendr.openshift.io/accessibleTopology: <powerstore-a-accessible-topology>
    replication.storage.dell.com/sourceArray: <powerstore-a-global-id>
    replication.storage.dell.com/targetArray: <powerstore-b-global-id>
    replication.storage.dell.com/remoteSystem: <powerstore-b-name>
    replication.storage.dell.com/replicationMode: ASYNC
    replication.storage.dell.com/rpo: Five_Minutes
    replication.storage.dell.com/volumeGroupPrefix: powerstore-dr
```

On managed cluster B, create the same object with these changes:

- `ramendr.openshift.io/storageid: powerstore-b`
- `ramendr.openshift.io/accessibleTopology: <powerstore-b-accessible-topology>`
- `replication.storage.dell.com/sourceArray: <powerstore-b-global-id>`
- `replication.storage.dell.com/targetArray: <powerstore-a-global-id>`
- `replication.storage.dell.com/remoteSystem: <powerstore-a-name>`

Keep the class name, `groupreplicationid`, `resync-on-primary`, `schedulingInterval`, RPO, and mode the same.

> **Note**
>
> `VolumeGroupReplicationClass.spec.provisioner` and `.spec.parameters` are immutable. To change the RPO, remote system, or scheduling interval, create a new class and update the storage-class labels and DR policy as needed.

### Creating the VolumeReplicationClass {#vrc-create}

A `VolumeReplicationClass` must be created on both managed clusters in addition to the `VolumeGroupReplicationClass`. The class has two roles. For cluster pairing, OpenShift DR pairs the two clusters of a DR policy for asynchronous DR from the `ramendr.openshift.io/replicationid` label of a `VolumeReplicationClass`: the DR policy reports a peer class for the storage class only when both managed clusters have a `VolumeReplicationClass` that matches the storage class and carries a common replication ID. A `VolumeGroupReplicationClass` alone is never sufficient for this pairing; its `ramendr.openshift.io/groupreplicationid` label is evaluated only for a class pair that already has a common replication ID. When both IDs match, the peer class is marked as grouped (`grouping: true`), and OpenShift DR protects the PVCs as a volume group.

For the group replication itself, the CSI-Addons controller passes the parameters of the `VolumeReplicationClass` to the PowerStore driver when it enables the group replication on the arrays. When the `VolumeGroupReplication` is reconciled, the CSI-Addons controller creates a companion `VolumeReplication` resource, named `vr-` followed by the UID of the `VolumeGroupReplication`, in the application namespace. This resource references the `VolumeReplicationClass` and uses the `VolumeGroupReplication` as its data source, and its reconciliation sends the array name, remote system, replication mode, and RPO from the class parameters to the driver. The companion `VolumeReplication` is part of the group replication flow and is managed by the CSI-Addons controller; it is not the unsupported per-volume replication path, which uses a PersistentVolumeClaim data source.

If the `VolumeReplicationClass` is missing, or if its replication ID differs between the clusters, `DRPolicy.status.async.peerClasses` remains empty even when the `VolumeGroupReplicationClass` is configured correctly. The `VolumeReplicationGroup` then misclassifies the application PVCs as VolSync volumes: the DRPC reports the application as not protected, the VRG reports a non-zero VolSync count with VolSync conditions, and the DRPC progression can stall at `PROGRESSION=SettingUpVolSyncDest`. No PowerStore volume group or replication session is created. After you create a matching `VolumeReplicationClass`, OpenShift DR updates the peer classes of the DR policy and propagates them to the existing `VolumeReplicationGroup`, which reclassifies the application PVCs for group replication; the `DRPlacementControl` and the `VolumeReplicationGroup` do not need to be recreated.

> **Important**
>
> The parameters of the `VolumeReplicationClass` must match the parameters of the `VolumeGroupReplicationClass` on the same cluster, except that the `VolumeReplicationClass` does not take the `volumeGroupPrefix` parameter. If the PowerStore parameters are missing from the `VolumeReplicationClass`, the array-side group replication fails: the CSI-Addons controller reports `EnableVolumeReplication` errors such as `resource name may not be empty` from the driver, and the `VolumeGroupReplication` does not reach the `primary` state. Per-volume replication with a PersistentVolumeClaim data source remains unsupported in this Technology Preview because of a known issue in the Dell per-volume replication path.

The `VolumeReplicationClass` is cluster-scoped. Create the following object on managed cluster A:

```yaml
apiVersion: replication.storage.openshift.io/v1alpha1
kind: VolumeReplicationClass
metadata:
  name: powerstore-async-vrc
  labels:
    ramendr.openshift.io/replication-class: powerstore-async
    ramendr.openshift.io/storageid: powerstore-a
    ramendr.openshift.io/replicationid: powerstore-async
spec:
  provisioner: csi-powerstore.dellemc.com
  parameters:
    schedulingInterval: 5m
    ramendr.openshift.io/accessibleTopology: <powerstore-a-accessible-topology>
    replication.storage.dell.com/sourceArray: <powerstore-a-global-id>
    replication.storage.dell.com/targetArray: <powerstore-b-global-id>
    replication.storage.dell.com/remoteSystem: <powerstore-b-name>
    replication.storage.dell.com/replicationMode: ASYNC
    replication.storage.dell.com/rpo: Five_Minutes
```

On managed cluster B, create the same object with these changes:

- `ramendr.openshift.io/storageid: powerstore-b`
- `ramendr.openshift.io/accessibleTopology: <powerstore-b-accessible-topology>`
- `replication.storage.dell.com/sourceArray: <powerstore-b-global-id>`
- `replication.storage.dell.com/targetArray: <powerstore-a-global-id>`
- `replication.storage.dell.com/remoteSystem: <powerstore-a-name>`

Keep the class name, `replicationid`, and `schedulingInterval` identical on both clusters; as with the `VolumeGroupReplicationClass`, only the `storageid` label and the local and remote array values differ between the clusters. Do not set `replication.storage.dell.com/volumeGroupPrefix` on the `VolumeReplicationClass`; it is a `VolumeGroupReplicationClass` parameter only.

For OpenShift DR to discover and pair the class, the following requirements must be met on both clusters:

- The `ramendr.openshift.io/replicationid` label is required. Without it, the DR cluster operator does not report the class to the hub cluster. Use the same value on both clusters; the examples reuse the `powerstore-async` group replication ID as the replication ID, and any stable value that is common to both clusters serves the purpose.
- The `ramendr.openshift.io/storageid` label must match the `ramendr.openshift.io/storageid` label of the storage class on the same cluster.
- The `ramendr.openshift.io/replicationid` label must match the `ramendr.openshift.io/replicationid` label of the storage class on the same cluster. The storage class must carry the label; see [Labeling the PowerStore storage class](#vgrc-label-powerstore-storage-class). OpenShift DR repeats this match when it creates the `VolumeGroupReplication` for a protected application, and records the `VolumeReplicationClass` name in the `VolumeGroupReplication` next to the `VolumeGroupReplicationClass` name.
- The `schedulingInterval` parameter must exactly match `DRPolicy.spec.schedulingInterval`.
- The `provisioner` must exactly match the provisioner of the storage class.

The PowerStore parameters serve the driver: `remoteSystem` is required, `sourceArray` and `targetArray` identify the local and peer arrays, and `replicationMode` and `rpo` configure the replication rule. The driver does not use `schedulingInterval` or `ramendr.openshift.io/accessibleTopology`; `schedulingInterval` is required for the OpenShift DR class matching, and `accessibleTopology` is included only to keep the parameters of the two classes consistent. Like the `VolumeGroupReplicationClass`, a `VolumeReplicationClass` has immutable `spec.provisioner` and `spec.parameters` fields. Its labels can be updated in place, but to change any parameter, delete and recreate the class.

### Restricting restored volumes to accessible nodes {#vgrc-restrict-volumes-to-accessible-nodes}

`ramendr.openshift.io/accessibleTopology` is a required `VolumeGroupReplicationClass.spec.parameters` key in this workflow. Despite its `ramendr.openshift.io` name, it is not a Kubernetes label and must not be added to `metadata.labels`.

When OpenShift DR restores a PersistentVolume (PV) from an S3 store during asynchronous DR, it reads this parameter from the `VolumeGroupReplicationClass` that matches the PV storage class, provisioner, storage ID, and scheduling interval, and replaces the restored PV's existing required node affinity with a node selector derived from the parameter. This ensures that a restored PV can be used only by pods on nodes that can access the local storage topology.

Do not omit the parameter. If it is absent, its value is an empty array, or every object in the array is empty, OpenShift DR does not change the node affinity of the restored PV. The restored PV then keeps the node affinity of the cluster that hosted the workload previously, which typically does not match the nodes of the peer cluster, and the recovered workload cannot start.

The value must be a JSON array of objects. Each key and value pair is a node label and a required value. Within one object, multiple pairs are combined with a logical `AND`; multiple objects are combined with a logical `OR`.

Use the topology keys that the PowerStore CSI driver reports on the managed cluster to resolve the `<powerstore-a-accessible-topology>` and `<powerstore-b-accessible-topology>` placeholders. The driver labels each node with one key per array that the node can access, and lists those keys in the `topologyKeys` field of its entry in the `CSINode` resource of each node. Each key identifies an array and the connectivity protocol that the node uses to reach it, for example `csi-powerstore.dellemc.com/10.46.48.20-nvmetcp`, and the node label value is `true`. To list the keys that the PowerStore driver reports:

```shell
oc --context <managed-cluster-a> get csinode \
  -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.drivers[?(@.name=="csi-powerstore.dellemc.com")].topologyKeys}{"\n"}{end}'
```

Example output:

```text
worker-0.example.com   ["csi-powerstore.dellemc.com/10.46.48.20-nvmetcp","csi-powerstore.dellemc.com/10.46.48.35-nvmetcp"]
worker-1.example.com   ["csi-powerstore.dellemc.com/10.46.48.20-nvmetcp","csi-powerstore.dellemc.com/10.46.48.35-nvmetcp"]
```

The value must contain the topology keys of the PowerStore arrays attached to the nodes in the managed cluster. For example, where the driver reports `csi-powerstore.dellemc.com/10.46.48.20-nvmetcp` and `csi-powerstore.dellemc.com/10.46.48.35-nvmetcp` as the keys of the arrays attached to the nodes:

```yaml
apiVersion: replication.storage.openshift.io/v1alpha1
kind: VolumeGroupReplicationClass
metadata:
  name: powerstore-async-vgrc
spec:
  provisioner: csi-powerstore.dellemc.com
  parameters:
    schedulingInterval: 5m
    ramendr.openshift.io/accessibleTopology: '[{"csi-powerstore.dellemc.com/10.46.48.20-nvmetcp":"true"},{"csi-powerstore.dellemc.com/10.46.48.35-nvmetcp":"true"}]'
    # Other PowerStore parameters are omitted from this example.
```

Set the value on each managed cluster from that cluster's own `CSINode` resources. When the nodes of both clusters have the same arrays attached over the same connectivity protocol, the `<powerstore-a-accessible-topology>` and `<powerstore-b-accessible-topology>` values are identical.

Verify the parameter on each cluster:

```shell
oc --context <managed-cluster-a> get volumegroupreplicationclass powerstore-async-vgrc \
  -o jsonpath='{.spec.parameters.ramendr\.openshift\.io/accessibleTopology}{"\n"}'
oc --context <managed-cluster-b> get volumegroupreplicationclass powerstore-async-vgrc \
  -o jsonpath='{.spec.parameters.ramendr\.openshift\.io/accessibleTopology}{"\n"}'
```

An invalid value, including `null` or a JSON object instead of an array, causes the PV restore to fail. Because replication-class parameters are immutable, to correct an invalid or outdated topology value, you must create a new `VolumeGroupReplicationClass` and update the storage-class labels and DR policy.

### Applying the classes {#vgrc-apply-class}

Save the `VolumeGroupReplicationClass` and `VolumeReplicationClass` manifests for each cluster as, for example, `cluster-a-replication-classes.yaml` and `cluster-b-replication-classes.yaml`, and apply them:

```shell
oc --context <managed-cluster-a> apply -f cluster-a-replication-classes.yaml
oc --context <managed-cluster-b> apply -f cluster-b-replication-classes.yaml
```

Verify the `VolumeGroupReplicationClass` on both clusters:

```shell
oc --context <managed-cluster-a> get volumegroupreplicationclasses

oc --context <managed-cluster-b> get volumegroupreplicationclasses
```

Expected output on each cluster:

```text
NAME                    PROVISIONER                  AGE
powerstore-async-vgrc   csi-powerstore.dellemc.com   2m
```

Verify the `VolumeReplicationClass` on both clusters:

```shell
oc --context <managed-cluster-a> get volumereplicationclasses

oc --context <managed-cluster-b> get volumereplicationclasses
```

Expected output on each cluster:

```text
NAME                   PROVISIONER                  AGE
powerstore-async-vrc   csi-powerstore.dellemc.com   1m
```

After the DR policy is created, confirm that the classes paired successfully, as described in [Creating a DR policy](#dr-policy).

### Class parameter reference {#vgrc-parameter-reference}

The following parameters apply to both the `VolumeGroupReplicationClass` and the `VolumeReplicationClass`, with one exception: `volumeGroupPrefix` is a `VolumeGroupReplicationClass` parameter only and must not be set on the `VolumeReplicationClass`. Keep all other parameter values identical on the two classes of the same cluster; see [Creating the VolumeReplicationClass](#vrc-create).

| Parameter | Description |
| --- | --- |
| `schedulingInterval` | Must exactly match `DRPolicy.spec.schedulingInterval`. OpenShift DR uses this value to select a matching class. The examples use `5m`. |
| `ramendr.openshift.io/accessibleTopology` | Required JSON array of node-label segments used during PV restore to set the restored PV's required node affinity. Segments are ORed; key-value pairs within a segment are ANDed. Must contain the topology keys of the PowerStore arrays attached to the nodes in the managed cluster, as reported by the PowerStore CSI driver in the `CSINode` resources. |
| `replication.storage.dell.com/replicationMode` | Must be `ASYNC` in this Technology Preview. |
| `replication.storage.dell.com/rpo` | PowerStore asynchronous RPO. For a five-minute schedule, use `Five_Minutes`. It must be non-zero for Async mode. |
| `replication.storage.dell.com/remoteSystem` | Name of the remote PowerStore system as configured in PowerStore Manager. |
| `replication.storage.dell.com/sourceArray` | Global ID of the local PowerStore array. On each cluster, this is the array that serves the local PVCs. |
| `replication.storage.dell.com/targetArray` | Global ID of the peer PowerStore array. Reverse this value on the peer cluster. |
| `replication.storage.dell.com/volumeGroupPrefix` | Optional prefix for PowerStore volume group names. The default prefix is `vg`. Set this parameter only on the `VolumeGroupReplicationClass`; the `VolumeReplicationClass` does not take it. |

## Configuring S3 profiles for user-provided S3 storage {#s3-storage}

OpenShift DR stores PersistentVolume (PV) metadata and other cluster data in an S3-compatible object store, and uses that data to recover protected applications on the peer cluster. Storage-agnostic DR does not include the OpenShift Data Foundation storage stack or a Multicloud Object Gateway (MCG), so you must provide your own object store and configure an S3 profile for each managed cluster.

The object store must meet the following requirements:

- It must be S3-compatible and reachable over HTTPS from the hub cluster and from both managed clusters.
- It must provide a separate bucket for each managed cluster. OpenShift DR stores the data that is required to recover an application on a managed cluster in the S3 profile of that cluster, and uploads data from active applications to the S3 profiles of the peer clusters in the same DR policy.
- You must be able to create access credentials, an access key ID and a secret access key, for each bucket.
- You must provide an S3 region for each profile. The region is required even if your object store does not use regions.
- If it serves a certificate that is signed by a private certificate authority (CA), the CA must be added to the trusted CA bundle of the hub cluster and of both managed clusters. See [Configuring trust for object stores that use private certificate authorities](#s3-storage-ca-certificate).

> **Important**
>
> MinIO is not recommended or supported for production deployments. Use MinIO only for evaluation and test environments. For production, use a supported, production-grade, S3-compatible object store, such as Amazon Web Services S3 or a Red Hat Ceph Storage RADOS Gateway.

> **Note**
>
> A bucket can be shared by multiple DR-protected applications in the same hub cluster. Do not use the same bucket for more than one hub cluster, because concurrent uploads from multiple hubs can conflict and corrupt the stored data.

### Creating the S3 credential secrets {#s3-storage-credentials}

On the hub cluster, create a secret for each bucket in the namespace where the DR hub Operator runs. With the default DR orchestrator installation, this is the `openshift-operators` namespace. Each secret must contain the `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` keys:

```shell
oc --context <hub-cluster> -n openshift-operators create secret generic ramen-s3-secret-<managed-cluster-a> \
  --from-literal=AWS_ACCESS_KEY_ID=<access-key-id> \
  --from-literal=AWS_SECRET_ACCESS_KEY=<secret-access-key>

oc --context <hub-cluster> -n openshift-operators create secret generic ramen-s3-secret-<managed-cluster-b> \
  --from-literal=AWS_ACCESS_KEY_ID=<access-key-id> \
  --from-literal=AWS_SECRET_ACCESS_KEY=<secret-access-key>
```

> **Note**
>
> For production, use a different access key pair for each bucket so that each key grants access to only one bucket. If both buckets use the same credentials, you can create one secret and reference it from both S3 profiles.

### Adding the S3 profiles to the DR hub Operator configuration {#s3-storage-hub-config}

S3 profiles are configured in the `ramen-hub-operator-config` ConfigMap on the hub cluster:

```shell
oc --context <hub-cluster> edit configmap ramen-hub-operator-config -n openshift-operators
```

Add a `s3StoreProfiles` entry for each managed cluster under the `ramen_manager_config.yaml` key:

```yaml
[...]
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

Each managed cluster uses the bucket that is configured in its own S3 profile. The two buckets can reside on the same object-store endpoint, or each bucket can reside on a different endpoint.

> **Note**
>
> Do not set a namespace in `s3SecretRef`. OpenShift DR resolves the secret in the namespace of the DR hub Operator on the hub cluster, and in `openshift-dr-system` on the managed clusters. When the DR policy is created, the DR hub Operator copies the credentials to the managed clusters automatically.

Restart the DR hub Operator to apply the configuration change:

```shell
oc --context <hub-cluster> -n openshift-operators delete pod -l app=ramen-hub
```

> **Note**
>
> Delete the pod instead of running `rollout restart` on the deployment. The `ramen-hub-operator` deployment is managed by Operator Lifecycle Manager, which reverts the changes that a `rollout restart` makes to the deployment, so the restart never takes effect. The deleted pod is recreated immediately and reads the updated configuration on startup.

> **Note**
>
> This guide assumes the default installation, where the DR orchestrator and the DR hub Operator run in the `openshift-operators` namespace on the hub cluster. If you installed the DR hub Operator in a different namespace, use that namespace for the ConfigMap, the secrets, and the restart command.

### S3 profile field reference {#s3-storage-reference}

| Field | Description |
| --- | --- |
| `s3ProfileName` | Unique name of the S3 profile. Referenced by `DRCluster.spec.s3ProfileName`. |
| `s3Bucket` | Bucket that stores the cluster data for the managed cluster. The name must follow AWS bucket naming rules. |
| `s3CompatibleEndpoint` | Endpoint of the object store. If the scheme is omitted, `https://` is assumed. An `http://` endpoint is insecure and is intended for testing only. |
| `s3Region` | Region that the S3 client uses for request signing. Required even for object stores that do not use regions. For such stores, use the region configured on the store or a placeholder value such as `us-east-1`. |
| `s3SecretRef.name` | Name of the credential secret that you created on the hub cluster. Do not set the namespace. |
| `caCertificates` | Optional base64-encoded CA bundle. Used only by the kube object protection (Velero) connections to the object store. The DR hub Operator and the DR cluster operators do not use this value; they use the trusted CA bundle of the cluster that they run on. See [Configuring trust for object stores that use private certificate authorities](#s3-storage-ca-certificate). |

### Configuring trust for object stores that use private certificate authorities {#s3-storage-ca-certificate}

The S3 clients of the DR hub Operator and of the DR cluster operators take their trusted CA certificates from the trusted CA bundle of the cluster on which they run. The `caCertificates` field of the S3 profile is used only by the kube object protection (Velero) connections.

If your object store serves a certificate that is signed by a private CA, complete the following procedure on the hub cluster and on both managed clusters. On the hub cluster, complete it before you create the `DRCluster` resources. On the managed clusters, complete steps 1-3 at any time, and complete step 4 after the DR cluster operators are deployed, as described in [Verifying the S3 profile configuration](#s3-storage-verify).

Until the CA is trusted, `DRCluster` validation fails with reason `s3BucketNotFound` and a message that ends with `code: RequestError, message: send request failed`.

1. Save the CA certificate chain of the object store, in PEM format, as `ca-bundle.crt`. If the cluster already uses a `user-ca-bundle` ConfigMap, for example because other private CAs are in use, append the object store CA to the existing bundle instead of replacing it.

2. Create the `user-ca-bundle` ConfigMap in the `openshift-config` namespace of the cluster:

   ```shell
   oc --context <cluster> -n openshift-config create configmap user-ca-bundle \
     --from-file=ca-bundle.crt=ca-bundle.crt
   ```

3. Configure the cluster to use the ConfigMap as its source of trusted CA certificates:

   ```shell
   oc --context <cluster> patch proxy cluster --type merge \
     -p '{"spec":{"trustedCA":{"name":"user-ca-bundle"}}}'
   ```

4. Restart the DR operators so that they load the updated certificate bundle:

   - On the hub cluster, restart the DR hub Operator:

     ```shell
     oc --context <hub-cluster> -n openshift-operators delete pod -l app=ramen-hub
     ```

   - On each managed cluster, restart the DR cluster operator:

     ```shell
     oc --context <managed-cluster-a> -n openshift-dr-system delete pod -l app=ramen-dr-cluster
     oc --context <managed-cluster-b> -n openshift-dr-system delete pod -l app=ramen-dr-cluster
     ```

   The pods are recreated immediately and read the updated bundle on startup.

### Creating the DRCluster resources {#s3-storage-drcluster-resources}

Each managed cluster that participates in a DR policy requires a `DRCluster` resource on the hub cluster that refers to its S3 profile. Save the following resources as, for example, `drclusters.yaml`:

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

The name of each `DRCluster` must match the name of the managed cluster as it is enrolled with RHACM.

Apply the resources:

```shell
oc --context <hub-cluster> apply -f drclusters.yaml
```

> **Important**
>
> `DRCluster.spec.s3ProfileName` is immutable. To change the S3 profile of a managed cluster, first delete the `DRPlacementControl` resources and the DR policy, then delete and recreate the `DRCluster` resource with the new profile.

### Enabling governance policy distribution on CLI-imported managed clusters {#s3-storage-enable-policy-controller}

The DR hub Operator distributes the S3 credentials to the managed clusters as Red Hat Advanced Cluster Management governance policies. The `config-policy-controller` add-on on each managed cluster then processes the credentials.

When you use the CLI to import your managed clusters, the `config-policy-controller` add-on is not enabled by default. In this case, the policy controller add-on is not present to process the credentials, so the policies created on the hub cluster cannot be compliant.

If you imported your managed clusters using the CLI, then you must enable the policy controller add-on on each managed cluster before you create a DR policy.

To enable the add-on, create a `KlusterletAddonConfig` resource on the hub cluster:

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

Repeat for managed cluster B. All controller fields are required. In RHACM 5.0, the `KlusterletAddonConfig` API is served as `agent.open-cluster-management.io/v1`; the `operator.open-cluster-management.io/v1alpha1` group of earlier releases is no longer served.

> **Important**
>
> Keep `applicationManager` enabled if you deploy the protected application through an RHACM Subscription and a Placement, as described in [Protecting an application](#protect-app). The `applicationManager` add-on deploys Subscription-based applications on the managed cluster. If it is disabled, the Subscription is propagated to the managed cluster, but the application is not deployed. You can disable `applicationManager` only when every protected application is deployed through a GitOps ApplicationSet.

The `ramen-s3-secret-*` policies must report `Compliant` after the add-on is running. The `vramen-s3-secret-*` policies distribute the same credentials in the Velero format and remain `NonCompliant` until the OADP Operator and its `openshift-adp` namespace exist on the managed cluster, as described in [Installing OADP for application backup and restore](#installing-oadp-for-app-backup-restore).

### Verifying the S3 profile configuration {#s3-storage-verify}

Wait for each `DRCluster` to be validated:

```shell
oc --context <hub-cluster> get drclusters

oc --context <hub-cluster> describe drcluster <managed-cluster-a>
oc --context <hub-cluster> describe drcluster <managed-cluster-b>
```

Each `DRCluster` must reach phase `Available` with a `Validated` condition of status `True`. A `DRCluster` can report the `Available` phase while its `Validated` condition is still `False`, so check the condition itself, not only the phase. During validation, the DR hub Operator connects to the object store and lists the bucket contents. If validation fails, inspect the `Validated` condition for one of the following reasons:

- `s3ConnectionFailed`: the S3 endpoint is unreachable from the hub cluster.
- `s3BucketNotFound`: the bucket does not exist, or the credentials cannot access it. Most credential and bucket problems are reported with this reason, because the validation checks the bucket with a head request before it lists the contents.
- `s3ListFailed`: the bucket was found and the connection succeeded, but listing the bucket contents failed.
- `ConfigMapGetFailed`: the `ramen-hub-operator-config` ConfigMap could not be read.

If the object store returns a bare `Forbidden` response with no S3 error code, check whether the credentials are restricted by source IP address. For example, an IAM policy that allows access only from an administrative workstation makes credentials that work from that workstation fail from the hub cluster networks.

The DR hub Operator deploys the DR cluster components to each managed cluster and, when the DR policy is created, copies the S3 credentials to the `openshift-dr-system` namespace on each managed cluster. When the DR policy validates after creation, confirm that the profiles and credentials were distributed to the managed clusters:

```shell
oc --context <managed-cluster-a> -n openshift-dr-system get configmap ramen-dr-cluster-operator-config \
  -o yaml | grep -A 14 s3StoreProfiles

oc --context <managed-cluster-a> -n openshift-dr-system get secrets
oc --context <managed-cluster-b> -n openshift-dr-system get secrets
```

Confirm that the DR cluster Operator is running on both managed clusters. The hub Operator deploys it as the `ramen-dr-cluster-operator` deployment in the `openshift-dr-system` namespace:

```shell
oc --context <managed-cluster-a> -n openshift-dr-system get deployment ramen-dr-cluster-operator
oc --context <managed-cluster-b> -n openshift-dr-system get deployment ramen-dr-cluster-operator
```

If the `ramen-dr-cluster-operator` pod repeatedly restarts, see [DR cluster operator fails to start on managed clusters](#troubleshoot-operator-fails-to-start).

> **Note**
>
> If the credential secrets never appear in `openshift-dr-system` and the `ramen-s3-secret-*` and `vramen-s3-secret-*` policies on the hub remain without a compliance state, the managed clusters are missing the policy controller add-on. Enable it as described in [Enabling governance policy distribution on CLI-imported managed clusters](#s3-storage-enable-policy-controller).

## Creating a DR policy {#dr-policy}

On the hub cluster, create a `DRPolicy` whose scheduling interval matches the replication classes.

You can create and update `DRPolicy` resources from the OpenShift console by using the console's `DRPolicy` custom-resource view, or by applying the YAML shown in this section. The required field values are the same in either method:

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

Verify the policy:

```shell
oc --context <hub-cluster> get drpolicy powerstore-async-policy -o yaml
```

Wait for a `Validated` condition with status `True`.

Then confirm that the policy discovered the replication classes on the managed clusters and formed the peer class for the storage class. The peer classes are updated when the policy is validated and whenever the replication classes on the managed clusters change, so the policy does not need to be recreated when the classes are added or corrected:

```shell
oc --context <hub-cluster> get drpolicy powerstore-async-policy \
  -o jsonpath='{.status.async.peerClasses}'
```

Expected output:

```text
[{"replicationID":"powerstore-async","groupreplicationID":"powerstore-async","storageID":["powerstore-a","powerstore-b"],"storageClassName":"powerstore-block","clusterIDs":["<managed-cluster-a-id>","<managed-cluster-b-id>"],"grouping":true}]
```

The entry for the `powerstore-block` storage class must report the replication ID and the group replication ID of the classes that you created, the storage IDs of both clusters, and `grouping` must be `true`. The `clusterIDs` values identify the two managed clusters. If the output is empty, or if `grouping` is `false` or missing, the replication classes did not pair; see [No matching replication class](#troubleshoot-replication-class). The peer classes must exist before you protect an application, because OpenShift DR passes them to the `VolumeReplicationGroup` resources that it creates for the DRPC.

## Protecting an application {#protect-app}

1. Deploy the application on managed cluster A by using an RHACM Placement or a GitOps ApplicationSet.

   The Placement that the DRPC references must disable normal RHACM scheduling, so that the DRPC, and not the RHACM placement controller, decides where the application runs. Set the `cluster.open-cluster-management.io/experimental-scheduling-disable` annotation on the Placement:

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

   Without this annotation, the DRPC reports `Available=False` with the message `placement <placement-name> must be disabled in order for Ramen to be the scheduler`, and the application is not deployed.

2. Verify that every PVC that must be replicated:
   - Uses the `powerstore-block` storage class.
   - Has a label that matches the DRPC `pvcSelector`, for example `app: my-app`.

   For a virtual machine workload, these PVCs are the virtual machine disk claims that the `VirtualMachine` resource or its DataVolumes create.
3. Create the DRPC on the hub cluster. You can create and update DRPC resources from the OpenShift console by using the console's `DRPlacementControl` custom-resource view, or by applying the YAML shown in this step. The required field values are the same in either method:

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

> **Important**
>
> Do not set `spec.action` when you create the DRPC. OpenShift DR starts the initial deployment of the application only when `spec.action` is empty. If you set `action: Relocate` at creation, the DRPC reports `Available=False` with the message `no VRGs exists. Can't relocate`, and the application is not deployed. Set `spec.action` and `spec.failoverCluster` only to trigger a failover or a relocation, as described in [Performing DR operations](#perform-dr).

> **Important**
>
> Do not add a `resync-on-primary` label to the DRPC. The required label is `ramendr.openshift.io/resync-on-primary: "true"` on the `VolumeGroupReplicationClass`, as shown earlier in this document.

> **Note**
>
> If the workload is a discovered application, or if it requires Kubernetes object protection for its resources, add `spec.kubeObjectProtection` to the DRPC. Discovered applications always require it. See [Managed and discovered applications](#managed-discovered-apps).

Monitor the DRPC:

```shell
oc --context <hub-cluster> -n <application-namespace> get drpc my-app-drpc -w
oc --context <hub-cluster> -n <application-namespace> describe drpc my-app-drpc
```

## Verifying PowerStore group replication {#verify-replication}

After the DRPC reaches a deployed state, verify the Kubernetes resources on managed cluster A:

```shell
oc --context <managed-cluster-a> -n <application-namespace> get pvc \
  -l ramendr.openshift.io/consistency-group

oc --context <managed-cluster-a> -n <application-namespace> get vgr
oc --context <managed-cluster-a> -n <application-namespace> describe vgr <vgr-name>
oc --context <managed-cluster-a> get volumegroupreplicationcontents
```

The `VolumeGroupReplication` current state must be `primary`. Its status must list all expected PVCs, and the condition must report that data is ready.

Verify the PowerStore replication session in PowerStore Manager:

1. Open **Storage > Volume Groups** on PowerStore A.
2. Locate the volume group whose name starts with the configured `volumeGroupPrefix`.
3. Confirm that all expected volumes are members.
4. Confirm that the volume group has a protection policy with an asynchronous replication rule.
5. Open the replication session and verify:
   - Role is `Source`.
   - Remote system is PowerStore B.
   - RPO is the configured value.
   - State is healthy or synchronized.

If this is the first synchronization, completion can take longer than the configured RPO. Wait for the initial synchronization to finish before evaluating the session against the configured RPO.

Also verify that the corresponding destination volume group exists on PowerStore B and is not writeable while it is secondary.

## Performing DR operations {#perform-dr}

You trigger failover and relocation by updating the `spec.action` and `spec.failoverCluster` fields of the `DRPlacementControl` (DRPC) resource on the hub cluster. You can update the DRPC from the OpenShift console or from the CLI by patching the object. In the console, use the disaster recovery controls in the **Data services** tab, or edit the DRPC in the `DRPlacementControl` custom-resource view. The required field values are the same in each method. Instructions on the CLI method for performing DR operations are contained in each of the operational sections below.

> **Note**
>
> The DryRun mode for testing failover that OpenShift Data Foundation 4.22 provides as a Technology Preview does not work with Dell PowerStore. Do not set `spec.dryRun: true` on the `DRPlacementControl` of an application that is protected by a PowerStore DR policy.

### Using the disaster recovery controls in the Data services tab {#perform-dr-console-controls}

The DF Multicluster Orchestrator Operator that you installed on the hub cluster adds a **Disaster recovery** page to the **Data services** section of the hub console. The page lists the applications that are protected by DRPC resources on the hub cluster and their DR status, and provides the controls for triggering failover and relocation. When you start an operation from this page, the console sets the `spec.action` and `spec.failoverCluster` fields of the DRPC on your behalf, with the values that you select in the dialog.

> **Note**
>
> In this Technology Preview, the **Topology** tab of this page does not show PowerStore clusters or their replication relationships, even when the PowerStore arrays and group replication are correctly configured. Use the DRPC status and the verification commands in this guide to monitor DR operations. For more information, see [Console topology view does not show PowerStore clusters](#troubleshoot-console-topology).

To fail over or relocate the application from the console:

1. Log in to the OpenShift console of the hub cluster, and switch to the **Fleet Management** perspective.
2. Navigate to **Data services → Disaster recovery → Protected applications**.
3. Click the **Actions** menu (⋮) at the end of the row for the application, and click **Failover** or **Relocate**.
4. In the dialog that opens, verify the following details:
   - **Policy** is the DR policy that protects the application, for example `powerstore-async-policy`.
   - **Target cluster** is the cluster that the application must fail over or relocate to, as specified for each operation in the following sections.
   - For an application that is deployed by an RHACM subscription, the subscription group that the operation applies to. For an application that is deployed by a GitOps ApplicationSet, the ApplicationSet resource.
5. Check the readiness status of the target cluster:
   - If the status is **Ready**, the target cluster is prepared for the operation, and you can continue.
   - If the status is **Not ready** or **Unknown**, wait until the status changes to **Ready** before you continue. For a relocation, this readiness check is the console equivalent of confirming that the `PEER READY` column of the DRPC reports `True`, as described in [Monitoring DR operations](#perform-dr-monitoring).
6. Click **Initiate**.

The operation starts when you click **Initiate**. Its progress is shown for the application on the same page; do not start another operation for the same application until the current operation completes. You can also monitor the operation with the DRPC status commands that are shown in [Monitoring DR operations](#perform-dr-monitoring).

You can also start these operations from the **Applications** page of the RHACM console: navigate to **Applications**, and click the **Actions** menu (⋮) at the end of the application row to select **Failover** or **Relocate**. The dialog is the same as the one on the **Protected applications** tab.

> **Note**
>
> This guide covers the **Failover** and **Relocate** controls. The page also includes an **Enroll application** control, which is used to enroll discovered applications in DR protection, as described in [Managed and discovered applications](#managed-discovered-apps), and a control for removing DR protection, which is described in [Removing DR protection from an application](#removing-dr-protection).

### Editing the DRPC in the custom-resource view {#perform-dr-crd-view}

To update the DRPC from the OpenShift console by editing the resource directly:

1. Log in to the OpenShift console of the hub cluster.
2. Navigate to **Operators → Custom Resource Definitions**, and click **DRPlacementControl**.
3. Click the **Instances** tab, and select the `<application-namespace>` project.
4. Click `my-app-drpc`, and then click the **YAML** tab.
5. Update the `spec.action` and `spec.failoverCluster` fields with the values that are shown in the following sections, and click **Save**.

### Monitoring DR operations {#perform-dr-monitoring}

To monitor the operation on the hub cluster via the CLI:

```shell
oc --context <hub-cluster> -n <application-namespace> get drpc my-app-drpc -o wide
oc --context <hub-cluster> -n <application-namespace> describe drpc my-app-drpc
```

An operation is complete when the `CURRENTSTATE` column reports the result of the action, for example `Relocated` or `FailedOver`, and the `PROGRESSION` column reports `Completed`. Before you start a relocation, confirm that the `PEER READY` column reports `True`. To watch the DRPC continuously while an operation is in progress, add the `-w` flag to the `get` command.

### Planned relocation {#perform-dr-planned-relocation}

Use relocation for planned maintenance or workload movement.

To relocate the application to managed cluster B, set the following fields in the `my-app-drpc` resource:

```yaml
spec:
  action: Relocate
  failoverCluster: <managed-cluster-b>
```

To patch the DRPC from the CLI:

```shell
oc --context <hub-cluster> -n <application-namespace> patch drpc my-app-drpc \
  --type merge \
  -p '{"spec":{"action":"Relocate","failoverCluster":"<managed-cluster-b>"}}'
```

During relocation, OpenShift DR stops the application, performs a final synchronization, makes the source volumes secondary, promotes the target volume group, and starts the application on managed cluster B. The replication direction reverses, and the volume group on managed cluster B becomes the replication source.

### Unplanned failover {#perform-dr-unplanned-failover}

Use failover only when managed cluster A or PowerStore A is unavailable.

To fail over the application to managed cluster B, set the following fields in the `my-app-drpc` resource:

```yaml
spec:
  action: Failover
  failoverCluster: <managed-cluster-b>
```

To patch the DRPC from the CLI:

```shell
oc --context <hub-cluster> -n <application-namespace> patch drpc my-app-drpc \
  --type merge \
  -p '{"spec":{"action":"Failover","failoverCluster":"<managed-cluster-b>"}}'
```

Because this is asynchronous replication, data written after the last successful synchronization can be lost. The maximum expected loss is bounded by, but is not guaranteed to be less than, the configured RPO.

### Returning to the original cluster {#perform-dr-restore-to-original-cluster}

After a failover, use a planned relocation in the opposite direction. To return the application to managed cluster A, set the following fields in the `my-app-drpc` resource:

```yaml
spec:
  action: Relocate
  failoverCluster: <managed-cluster-a>
```

To patch the DRPC from the CLI:

```shell
oc --context <hub-cluster> -n <application-namespace> patch drpc my-app-drpc \
  --type merge \
  -p '{"spec":{"action":"Relocate","failoverCluster":"<managed-cluster-a>"}}'
```

### Removing DR protection from an application {#removing-dr-protection}

Remove DR protection when a workload no longer requires DR, for example before decommissioning it or moving it out of the DR policy. Removing protection does not delete the workload itself: the virtual machine or the application deployment keeps running on the cluster that currently hosts it.

To remove DR protection, delete the DRPC on the hub cluster, or use the remove-protection control on the **Protected applications** page of the hub console. For a virtual machine that was enrolled from the **Virtual machines** page, you can also use its **Remove DR** control. For a discovered application, the DRPC and its Placement are in the `openshift-dr-ops` namespace on the hub cluster:

```shell
oc --context <hub-cluster> -n openshift-dr-ops get drpc,placements
```

Deleting the DRPC removes the `VolumeReplicationGroup` (VRG) resources that the DRPC created on the managed clusters, which in turn removes the `VolumeGroupReplication` (VGR) and `VolumeGroupReplicationContent` resources.

> **Important**
>
> In this Technology Preview, the PowerStore resources of the workload are not cleaned up when DR protection is removed: the volume groups on both arrays, their protection policies, and the replication sessions can remain in place and continue to consume array resources. You must remove them manually in PowerStore Manager. To identify the volume groups, you need the PowerStore volume group IDs, which are recorded in the `VolumeGroupReplication` and `VolumeGroupReplicationContent` resources. These Kubernetes resources are deleted when DR protection is removed, so save copies of them before you delete the DRPC.

> **Note**
>
> When DR protection is removed, the volume group is left on the secondary array, and this is where the cleanup must happen. On the cluster that is the replication secondary, PVs are left that are members of that volume group, and the reclaim policy of these PVs cannot take effect while the volume group exists on the secondary array. Delete the volume group manually on the secondary array; the reclaim policy then takes effect, for example, with a reclaim policy of `Delete`, the PVs and their volumes are deleted. This behavior is a known issue in this Technology Preview and is expected to be fixed in the generally available release.

To remove DR protection and clean up the PowerStore resources:

1. On the managed cluster that currently hosts the workload, and on the peer cluster, save the `VolumeGroupReplication` and `VolumeGroupReplicationContent` resources of the workload:

   ```shell
   oc --context <managed-cluster-a> -n <application-namespace> get volumegroupreplication -o yaml > vgr-managed-cluster-a.yaml
   oc --context <managed-cluster-a> get volumegroupreplicationcontents -o yaml > vgrcontent-managed-cluster-a.yaml
   oc --context <managed-cluster-b> -n <application-namespace> get volumegroupreplication -o yaml > vgr-managed-cluster-b.yaml
   oc --context <managed-cluster-b> get volumegroupreplicationcontents -o yaml > vgrcontent-managed-cluster-b.yaml
   ```

   If multiple protected workloads exist, the `VolumeGroupReplicationContent` resources of this workload are the ones that the saved `VolumeGroupReplication` resources reference in `spec.volumeGroupReplicationContentName`.

2. Record the PowerStore volume group IDs from the saved resources:

   - The `spec.volumeGroupReplicationHandle` field of each `VolumeGroupReplicationContent` is the volume group ID on the array that serves the cluster where the resource was saved.
   - The `status.destinationVolumeGroupID` field of the primary-side `VolumeGroupReplicationContent` is the volume group ID on the peer array.
   - The `spec.volumeGroupAttributes` field records the driver-reported volume group name and the source and target arrays.

   To print the group IDs of all volume group replication contents on a cluster:

   ```shell
   oc --context <managed-cluster-a> get volumegroupreplicationcontents \
     -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.volumeGroupReplicationHandle}{"\t"}{.status.destinationVolumeGroupID}{"\n"}{end}'
   ```

3. Remove DR protection by deleting the DRPC, as shown earlier in this section, and wait until the VRG, VGR, and `VolumeGroupReplicationContent` resources are gone on both managed clusters.

4. In PowerStore Manager, on each array, remove the volume groups of the workload:

   1. Under **Storage > Volume Groups**, locate the volume group by its recorded ID or name, and confirm that it belongs to the workload before you continue.
   2. Remove the protection policy from the volume group. This removes the replication rule and ends the replication session between the two volume groups.
   3. Delete the volume group, and delete its member volumes if they are no longer needed.
   4. Delete the protection policy itself if no other workload uses it.

   Remove the volume group on the array that is the replication source first. A destination volume group cannot be deleted while its replication session is still live, so the source-side group must be removed first. Deleting the destination volume group on the secondary array also allows the reclaim policy of the PVs that remain on the secondary cluster to take effect, as described in the Note above.

> **Note**
>
> The volume group names on the arrays start with the `volumeGroupPrefix` that is configured in the replication class, for example `powerstore-dr`. You can use the prefix to locate the volume groups in PowerStore Manager, but the IDs from the saved resources identify them unambiguously.

## Troubleshooting {#troubleshoot}

### DR cluster Operator fails to start on managed clusters {#troubleshoot-operator-fails-to-start}

After you create the `DRCluster` resources, the DR hub Operator deploys the DR cluster Operator to the managed clusters. In a storage-agnostic deployment, the `ramen-dr-cluster-operator` pod in `openshift-dr-system` can enter a `CrashLoopBackOff` state with log messages similar to the following:

```text
ERROR	controller-runtime.source.Kind	if kind is a CRD, it should be installed before calling Start
	{"kind": "VolumeGroupSnapshotClass.groupsnapshot.storage.openshift.io",
	 "error": "no matches for kind \"VolumeGroupSnapshotClass\" in version \"groupsnapshot.storage.openshift.io/v1beta1\""}
```

The DR cluster Operator requires the `VolumeGroupSnapshotClass`, `VolumeGroupSnapshot`, and `VolumeGroupSnapshotContent` custom resource definitions in the `groupsnapshot.storage.openshift.io` API group. In a deployment that includes the storage stack, these CRDs are installed by the storage stack, which this guide excludes, and they are not installed by the CSI-Addons Operator. Install the CRDs with the **Snapshot Controller** Operator (`odf-external-snapshotter-operator`), which is the Red Hat build of the `external-snapshotter` project and owns exactly these three CRDs. Like the CSI-Addons Operator, the Snapshot Controller Operator does not install a `StorageCluster` or the storage stack, and the volume group snapshot APIs are not used by the PowerStore asynchronous workflow in this guide.

> **Note**
>
> The Snapshot Controller Operator is not shown in the **Ecosystem → Software Catalog** page of the web console, because it is a non-standalone Operator that OpenShift Data Foundation normally installs as a dependency of the storage stack. Install it by applying the subscription shown in this section.

On each managed cluster, apply the following subscription. If you have not installed the CSI-Addons Operator on the cluster, first create the `openshift-storage` namespace and its Operator group as described in [Installing the CSI-Addons Operator](#installing-the-csi-addons-operator). Otherwise, apply only the subscription:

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

Verify the installation:

```shell
oc --context <managed-cluster-a> -n openshift-storage get csv | grep odf-external-snapshotter
oc --context <managed-cluster-b> -n openshift-storage get csv | grep odf-external-snapshotter

oc --context <managed-cluster-a> get crd \
  volumegroupsnapshotclasses.groupsnapshot.storage.openshift.io
oc --context <managed-cluster-b> get crd \
  volumegroupsnapshotclasses.groupsnapshot.storage.openshift.io
```

> **Important**
>
> Do not install the CRDs from the upstream `red-hat-storage/external-snapshotter` GitHub repository. The subscription installs the supported Red Hat build of the same component and keeps it updated within the channel.

The DR cluster Operator recovers on its own retry loop after the CRDs are created; no manual restart is required. It then reconciles the `DRClusterConfig` resource.

The DR cluster Operator also watches `Recipe` resources and the Velero resources. If the `recipes.ramendr.openshift.io` CRD is missing, or if the Velero CRDs, for example `backups.velero.io` and `backupstoragelocations.velero.io`, are missing, the pod crash-loops with the same `if kind is a CRD, it should be installed before calling Start` errors, naming `Recipe.ramendr.openshift.io` or a `velero.io` kind. The Recipe CRD is installed by the Recipe Operator, and the Velero CRDs are installed by the OADP Operator. Like the Snapshot Controller Operator, neither of these Operators installs a `StorageCluster` or the storage stack. Install them on both managed clusters as described in [Installing Recipe for Kubernetes object protection](#installing-recipe-for-k8s-object-protection) and [Installing OADP for application backup and restore](#installing-oadp-for-app-backup-restore), before you create the `DRCluster` resources that deploy the DR cluster Operator.

### No matching replication class {#troubleshoot-replication-class}

If the DRPC reports that no `VolumeGroupReplicationClass` is available:

1. Confirm the class `provisioner` is exactly `csi-powerstore.dellemc.com`.
2. Confirm `schedulingInterval` exactly matches `DRPolicy.spec.schedulingInterval`.
3. Confirm the storage class and both replication classes on the same cluster use the same `ramendr.openshift.io/storageid` value.
4. Confirm the peer clusters use the same `groupreplicationid` value.
5. Confirm the storage class has the `ramendr.openshift.io/groupreplicationid` label.
6. Confirm that a `VolumeReplicationClass` exists on both managed clusters, that it carries the `ramendr.openshift.io/replicationid` label, and that the label value is identical on both clusters.
7. Confirm that the `VolumeReplicationClass` matches the storage class on the same cluster: the same `ramendr.openshift.io/storageid` and `ramendr.openshift.io/replicationid` label values, the same `schedulingInterval` as the DR policy, and the `csi-powerstore.dellemc.com` provisioner. The storage class itself must carry the `ramendr.openshift.io/replicationid` label; see [Labeling the PowerStore storage class](#vgrc-label-powerstore-storage-class).

Without a matching `VolumeReplicationClass` pair, the DR policy cannot form the peer class for the storage class, and `DRPolicy.status.async.peerClasses` remains empty even when the `VolumeGroupReplicationClass` is configured correctly. The application PVCs are then misclassified for VolSync replication: the DRPC reports the application as not protected, the VRG reports a non-zero VolSync count, and the DRPC progression can stall at `PROGRESSION=SettingUpVolSyncDest`. To check whether the classes paired, inspect the peer classes of the DR policy as described in [Creating a DR policy](#dr-policy).

If the classes paired, but the `VolumeGroupReplication` resource is not created for a protected application, the `VolumeReplicationGroup` does not become ready: its `DataReady` condition stays `False` with the message `All PVCs of the VolumeReplicationGroup are not ready`, and the DR cluster operator logs `No VolumeReplicationClass found to match provisioner and schedule` on each reconcile attempt. In this case, the `VolumeReplicationClass` exists, but OpenShift DR cannot match it against the storage class of the protected PVCs when it creates the `VolumeGroupReplication`. Confirm that the storage class carries the `ramendr.openshift.io/replicationid` label with the same value as the `VolumeReplicationClass`, and that the `storageid` label, `schedulingInterval`, and provisioner also match, as described in check 7.

### VolumeGroupReplication remains secondary or not ready {#troubleshoot-vgr-secondary}

1. Inspect the resource:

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

### Replication parameters are rejected {#troubleshoot-replication-parameters}

`VolumeGroupReplicationClass` parameters are validated by the CSI-Addons controller and the PowerStore CSI driver when the `VolumeGroupReplication` resource is reconciled on the managed cluster. A rejected parameter is not reported by the DR cluster Operator. It appears in the following locations:

- The `VolumeGroupReplication` resource in the application namespace on the managed cluster. The resource does not reach the `primary` state, and its status conditions and events report the failure that the driver returned:

  ```shell
  oc --context <managed-cluster-a> -n <application-namespace> describe vgr <vgr-name>
  ```

- The logs of the CSI-Addons controller on the managed cluster, which show the failed calls to the driver:

  ```shell
  oc --context <managed-cluster-a> -n openshift-storage logs deploy/csi-addons-controller-manager
  ```

- The logs of the `csi-addons` sidecar in the PowerStore CSI controller pod, which show the PowerStore API errors, for example a replication rule with an unsupported RPO or a remote system that does not exist:

  ```shell
  oc --context <managed-cluster-a> -n powerstore logs deploy/<powerstore-controller-deployment> -c csi-addons
  ```

On the hub cluster, the DRPC does not report the application as available while the `VolumeGroupReplication` cannot become `primary`.

Common causes are:

- `replicationMode` is not `ASYNC`.
- `rpo` is `Zero`, which is synchronous-only and unsupported in this preview.
- `sourceArray` or `targetArray` does not match a global ID in the PowerStore CSI array secret.
- `remoteSystem` is not the remote-system name configured in PowerStore Manager.
- The RPO value is not supported by the PowerStore array.

Because `VolumeGroupReplicationClass.spec.parameters` are immutable, correct a rejected parameter by creating a new class with the corrected values, and update the storage-class labels and DR policy as needed. See [Creating the VolumeGroupReplicationClass](#vgrc-create).

### Both CSM-DR and CSI-Addons replication are enabled {#troubleshoot-both-replication-types-enabled}

The Helm chart must have CSM-DR disabled and CSI-Addons replication enabled. In `my-powerstore-settings.yaml` set:

```yaml
controller:
  csiAddonsReplication:
    enabled: true
disasterRecovery:
  enabled: false
```

Then upgrade the release:

```shell
helm upgrade --install powerstore dell/csi-powerstore \
  -n powerstore --version 2.19.0 \
  -f my-powerstore-settings.yaml
```

These values render the driver env vars `X_CSM_DR_ENABLED=false` and `X_CSI_CSIADDONS_REPLICATION_ENABLED=true` in the controller deployment. Do not install the Dell CSM replication controller or use `repctl` for this workflow. The `ContainerStorageModule` `controller.envs` path is not used with Helm and was previously incorrect in this guide (it used `spec.driver.controller.envs` instead of `spec.driver.common.envs`, which the operator's `IsCSIAddonsReplicationEnabledViaEnv` check requires).

### Old-site PVs are stuck deleting after failover {#troubleshoot-pv-stuck-deleting}

This is a known issue in this Technology Preview.

After the application fails over to the peer cluster, the old site (the cluster that previously hosted the application) has a `Secondary` `VolumeReplicationGroup`, and the reversed replication session is still live: the old-site volumes are the replication destination. If you delete a DR-protected workload PVC on the old site, for example while cleaning up the failed-over application, OpenShift DR restores the reclaim policy of the PersistentVolume (PV) from `Retain` to `Delete` even though the old-site volume is still the replication destination. PowerStore does not allow a volume to be removed from a replication-destination volume group, so the PowerStore CSI driver cannot delete the volume, and Kubernetes retries the deletion indefinitely.

The affected PVs have the following characteristics:

- The reclaim policy changed from `Retain` to `Delete` when the PVC was deleted.
- The phase remains `Released`, and the PV keeps the `external-provisioner` finalizer.
- The PV repeatedly reports failed delete events with an error similar to:

  ```text
  failed to remove volume <id> from volume group: HTTP 422: Volumes cannot be removed from the replication destination volume group
  ```

The application on the new site and the volume copies on both PowerStore arrays are not affected, and no data is lost. However, the old site cannot be fully cleaned up, and leaving the reclaim policy as `Delete` can delete a replica copy that a later failback or change in DR protection still needs.

To work around this issue:

1. On the old site, identify the affected PVs. They are in the `Released` phase with a `Delete` reclaim policy, and their claim refers to a PVC that you deleted:

   ```shell
   oc --context <old-site-cluster> get pv
   ```

2. Set the reclaim policy of each affected PV back to `Retain`:

   ```shell
   oc --context <old-site-cluster> patch pv <pv-name> \
     -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'
   ```

The deletion retries stop, and both array copies are preserved. OpenShift DR does not change the reclaim policy of these PVs again, because it has already removed its retention annotation from them.

> **Important**
>
> Keep the reclaim policy of these PVs set to `Retain` while the old-site volumes are still the replication destination of a live replication session. Return the policy to `Delete` only after the application is removed from DR protection and replication has been disabled, at which point the old-site volumes can be reclaimed:
>
> ```shell
> oc --context <old-site-cluster> patch pv <pv-name> \
>   -p '{"spec":{"persistentVolumeReclaimPolicy":"Delete"}}'
> ```

### Console topology view does not show PowerStore clusters {#troubleshoot-console-topology}

This is a known limitation in this Technology Preview.

The **Topology** tab of the **Disaster recovery** page in the **Data services** section of the hub console does not show PowerStore clusters or their replication relationships, even when the PowerStore arrays and group replication are correctly configured. The absence of the arrays in the topology view does not indicate a configuration problem, and DR operations are not affected: the DRPC status on the hub cluster reflects failover and relocation, and replication health is reported by the `VolumeGroupReplication` status on the managed clusters.

To validate the storage topology and the replication state, use:

- The verification commands in [Verifying PowerStore group replication](#verify-replication).
- The DRPC status in [Performing DR operations](#perform-dr).
- PowerStore Manager, for the replication session role, RPO, and data connection state.

## Additional resources {#additional-resources}

- [Red Hat OpenShift Data Foundation 4.22 disaster recovery guide](https://docs.redhat.com/en/documentation/red_hat_openshift_data_foundation/4.22/html/configuring_openshift_data_foundation_disaster_recovery_for_openshift_workloads/index/)
- [Installing Red Hat OpenShift GitOps](https://docs.redhat.com/en/documentation/red_hat_openshift_gitops/1.22/html/installing_gitops/installing-openshift-gitops)
- [OpenShift API for Data Protection application backup and restore](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/backup_and_restore/oadp-application-backup-and-restore/)
- [Dell PowerStore CSI Helm installation (Kubernetes guide, applies to OpenShift)](https://dell.github.io/csm-docs/docs/getting-started/installation/kubernetes/powerstore/helm/)
- [Dell CSM replication concepts](https://dell.github.io/csm-docs/docs/concepts/replication/)
- [CSI-Addons VolumeGroupReplicationClass](https://github.com/csi-addons/kubernetes-csi-addons/blob/main/docs/volumegroupreplicationclass.md)
- [Ramen usage and DR operations](https://github.com/ramendr/ramen/blob/main/docs/usage.md)
- [Ramen S3 profile and DRCluster configuration](https://github.com/ramendr/ramen/blob/main/docs/configure.md)
