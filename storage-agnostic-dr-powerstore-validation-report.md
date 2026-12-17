# Validation report: storage-agnostic-dr-powerstore.md

**Date:** 2026-12-04

- **Environment:** 3 × OCP 4.22.2 (hub `martjack-vp-hub`, managed `martjack-vp-managed-1/-2`), AWS, three regions
- **Catalogs:** early-access redhat-operators at 4.22.11-rhodf (channel head), Dell CSM certified operator at v1.14.0
- **Object store:** versitygw (S3 gateway) deployed on the hub behind an OpenShift Route (MinIO images now require login); no real PowerStore arrays — driver-level behavior could not be exercised
- **Method:** every CLI procedure in the guide executed in order on the three clusters; product-behavior claims cross-checked against ramen/odfmo/csi-addons/Dell sources

Overall: the guide's structure, ordering, OperatorHub procedures, S3-profile flow, and most verification commands are correct and reproduce well. There are **four doc bugs that stop the documented flow dead**, one broken command, and several completeness gaps. Two of the bugs may be early-build (4.22.11) behavior that could be fixed in the 4.22.14 GA target instead — these are flagged as product decisions.

## Status updates

### 2026-12-04 (same day): fixes for findings 1.1, 1.3, 1.4, and 2.1

Findings 1.1, 1.3, 1.4, and 2.1 have been fixed in **both** the guide (`storage-agnostic-dr-powerstore.md`) and the KB article (`kb-article-storage-agnostic-dr-powerstore.md`), adapted to each document's style. Finding 1.2 (VGRC-only peer classes / VolSync misroute) is intentionally left for an engineering decision and remains open, as do the section 3 items.

### 2026-12-07: catalog inspection; Snapshot Controller operator replaces the CRD workaround

After a catalog inspection on the same three clusters (rebuilt that day with the full ODF 4.22.11 operator set), the manual `external-snapshotter` CRD workaround in the "DR cluster Operator fails to start" sections of both documents was replaced with a subscription to `odf-external-snapshotter-operator` ("Snapshot Controller", `stable-4.22` channel), whose CSV owns exactly the three `groupsnapshot.storage.openshift.io` CRDs; this supersedes the curl workaround in finding 2.1.

On the 4.22.11 build, the `odf-csi-addons-operator`, `recipe`, and snapshotter CSVs all carry `operators.operatorframework.io/operator-type: non-standalone`, which hides them from the console catalog view (verified from the CSV annotations, not from the UI); the CSI Addons and Recipe web-console procedures remain in both documents on the expectation that those Operators will be visible in a subsequent release, and still need validation on a fresh cluster. The Snapshot Controller Operator is expected to remain hidden in subsequent releases, so the subscription-only instructions for it in both documents are permanent.

Finding 3.5 (GitOps `argoproj.io` CRDs on the hub) remains open in the guide; `openshift-gitops-operator` v1.22.5 is confirmed to own those CRDs on the hub.

Note: the 2026-12-07 cluster rebuild runs the full storage stack on all three clusters, so it no longer matches this report's storage-agnostic validation environment, and the snapshotter subscription has not yet been exercised on a clean storage-agnostic cluster.

### 2026-12-07 (revalidation): operator procedures on fresh storage-agnostic managed clusters

The tricluster was rebuilt from scratch (OCP 4.22.2, `redhat-operator-index:v4.22` still resolving to 4.22.11-rhodf) and the current operator procedures were executed on the two fresh managed clusters, which have no ODF:

- The CSI Addons bundle (namespace + OperatorGroup + subscription pinned to `odf-csi-addons-operator.v4.22.7-rhodf`), the Recipe subscription (pinned to `recipe.v4.22.9-rhodf`), and the new Snapshot Controller subscription all reached CSV `Succeeded` on both clusters. Both pins installed and then auto-upgraded to the 4.22.11-rhodf channel head, exactly as the guide's update note describes.
- The `csi-addons-controller-manager` and `odf-external-snapshotter-operator` deployments are Running, all documented CRDs were created (`volumegroupreplicationclasses`, `recipes`, and the three `groupsnapshot.storage.openshift.io` CRDs), no `StorageCluster` or `ocs.openshift.io` API exists on either cluster, and no additional subscriptions appeared (the Snapshot Controller package has no OLM dependencies).
- The Recipe CSV deploys no workload (empty deployment strategy; CRD only), which matches the guide's verification commands.

Not validatable on this build: the restored CSI Addons and Recipe web-console procedures — the floating `v4.22` index tag still serves 4.22.11-rhodf, where all three CSVs remain `non-standalone` and the tiles stay hidden.

New finding (fixed in both documents): the OCP 4.22 console has no **Operators > OperatorHub** navigation path anymore; the operator catalog is reached via **Ecosystem → Software Catalog** (verified from the console bundle on these clusters and from the OCP 4.22 documentation), so the navigation steps in all four console procedures, the "listed in OperatorHub" phrasings, and the Snapshot Controller notes were updated to the current path.

### 2026-12-08: reviewer-feedback updates (no new validation run)

Both documents were updated from reviewer feedback, without a new validation run:

1. The Recipe install is now mandatory on both managed clusters: the DR cluster operator crash-loops without the `recipes.ramendr.openshift.io` CRD (same `if kind is a CRD, it should be installed before calling Start` pattern as finding 2.1's `VolumeGroupSnapshotClass` crash; cf. RHBZ 2276344, which names the missing Recipe **and Velero** CRDs as the crash cause). The Recipe section commands also gained the missing `--context` flags (finding 3.2).
2. The OADP install is now mandatory, with a required `DataProtectionApplication` (`openshift`, `aws`, `kubevirt` plugins, `noDefaultBackupLocation: true`, nodeAgent disabled) modeled on the Red Hat DR guide's discovered-application DPA.
3. Both documents now state that managed and discovered applications are supported (new "Managed and discovered applications" section; KB step numbering shifted, Recipe and OADP are steps 3 and 4), and they frame the documented use case as VM DR — VM/VMI and related resources protected by kube object protection — adding the OpenShift Virtualization operator prerequisite, the VM Running-state caution before enrollment/DR operations, and the per-VM **Manage disaster recovery** flow from the **Virtual machines** page.
4. New "Removing DR protection" sections (guide section, KB step 12) document the stop-protect workaround: save the VGR and `VolumeGroupReplicationContent` CRs before removing protection — the PowerStore volume group IDs are in `spec.volumeGroupReplicationHandle`, `spec.volumeGroupAttributes`, and `status.destinationVolumeGroupID` — then delete the volume groups, protection policies, and replication sessions in PowerStore Manager, source side first. The `vramen-s3-secret-*` NonCompliant notes were reworded for OADP being required.

None of this was exercisable on the 4.22.11 build (OADP was deliberately not installed, and there are no real PowerStore arrays), so the OADP-required/DPA flow, discovered-app and VM enrollment, and the stop-protect cleanup workaround all need revalidation on the GA-target build with real arrays.

### 2026-12-08 (browser verification): ODF 4.22 DR guide and release notes cross-check

The ODF 4.22 DR guide and 4.22 release notes were re-checked directly in an authenticated browser session (Playwright MCP extension). Confirmed against the live pages:

- The discovered-application DPA manifest in both documents matches the guide's `dpa.yaml` verbatim (openshift/aws/kubevirt plugins, `noDefaultBackupLocation: true`, nodeAgent disabled, `backupImages: false`).
- Disabling protection is documented as deleting the DRPC and Placement from `openshift-dr-ops`.
- The **Enroll application** control, the **Manage disaster recovery** → **Enroll virtual machine** modal, the hub OpenShift Virtualization prerequisite, and the created-and-running VM prerequisite all match.
- The release notes confirm the **Remove DR** control on the **Virtual machines** page for discovered apps.

One correction applied to both documents: the 4.22 guide reaches VM enrollment via **Fleet Virtualization** in the RHACM console left navigation (the **Infrastructure → Virtual machines** path in the earlier draft was 4.19/4.20 wording), and the VM-state note was simplified to the 4.22 prerequisite wording.

Still not verified in-product: the enrollment flow itself, the **Remove DR** control behavior, and the stop-protect PowerStore cleanup workaround.

### 2026-12-08 (installation revalidation): documented install procedures executed on a fresh tricluster

The tricluster was rebuilt from scratch (same names and regions; OCP 4.22.2, `redhat-operator-index:v4.22` still resolving to 4.22.11-rhodf) with no operators, RHACM, Virtualization, S3 store, or PowerStore arrays, and the documented installation procedures were executed as written.

**Validated:**

1. The CSI Addons bundle (namespace + OperatorGroup + subscription pinned to `odf-csi-addons-operator.v4.22.7-rhodf`) installs on both managed clusters, auto-upgrades to the 4.22.11-rhodf channel head, deploys `csi-addons-controller-manager`, and creates the `volumegroupreplicationclasses` CRD.
2. The Recipe subscription pinned to `recipe.v4.22.9-rhodf` installs, auto-upgrades to 4.22.11-rhodf, deploys no workload, and the section's pre-check and verification commands all work.
3. OADP installs from the `stable` channel at exactly `oadp-operator.v1.6.2` (the channel head) and `openshift-adp-controller-manager` runs.
4. The documented `DataProtectionApplication` applies verbatim on both clusters, reaches `Reconciled=True`, deploys Velero v1.18.2 with the `openshift`, `aws`, and `kubevirt` plugins loaded, creates no BackupStorageLocation (matching `noDefaultBackupLocation: true`), and deploys no nodeAgent — confirming the guide's "OADP 1.6 deploys Velero 1.18 on OCP 4.22" claim; this closes the main revalidation gap flagged in the 2026-12-08 update.
5. The Snapshot Controller subscription installs on both clusters and creates exactly the three `groupsnapshot.storage.openshift.io` CRDs.
6. The SC + VGRC examples (both cluster variants, placeholder IDs) apply cleanly, the verification output matches the documented table, `spec.parameters` immutability is enforced, and the `accessibleTopology` parameter and its jsonpath verification behave as documented.
7. No `StorageCluster` CRD or `ocs.openshift.io` API appears on either managed cluster.
8. The DF MCO subscription creates the `ramen-hub-operator` deployment, the `ramen-hub-operator-config` ConfigMap (whose `drClusterOperator` section references `odr-cluster-operator` in `stable-4.22`, which exists in the catalog), and the three hub CRDs.

**New findings:**

- **(a)** The guide's OADP note recommending the `stable-1.6` channel is wrong for the current catalog — `redhat-oadp-operator` in `redhat-operators` serves only the `stable` channel on OCP 4.22.
- **(b)** The CSI Addons and Recipe CSVs are still annotated `operators.operatorframework.io/operator-type: non-standalone` on 4.22.11-rhodf, so their tiles remain hidden and the web-console procedures in both documents still cannot work (OADP and DF MCO CSVs are standalone and visible; only the Snapshot Controller section documents the hidden case).
- **(c)** On a hub without OpenShift GitOps, `odfmo-controller-manager` crash-loops with `failed to setup ApplicationSet index: ... argoproj.io/v1alpha1: no matches`, the DF MCO CSV stays `Installing`, and `odf-multicluster-console` blocks on the missing `odf-multicluster-console-serving-cert` secret — finding 3.5 (GitOps CRD dependency absent from the prerequisites) is re-confirmed on this build.
- **(d)** The certified-operators catalog still tops out at `dell-csm-operator-certified` v1.14.0, so the documented "PowerStore CSI 1.19.0 or later" requirement remains unattainable through the Dell CSM Operator path that the guide links.

**Hub caveat:** the fresh hub has no RHACM (a documented prerequisite), so `ramen-hub-operator` also crash-loops there on missing `*.open-cluster-management.io` CRDs — expected per the prerequisites, but it means the DF MCO "wait for status Succeeded" step can only complete on a hub that meets the prerequisites *plus* the undocumented GitOps dependency.

**Still open at this point:** the 3.4 editorial leftovers in the guide (the `<!-- ... -->` comments on the prerequisite bullets, the duplicated "do not create VolumeGroupReplication manually" warning, and the duplicated KlusterletAddonConfig sentence pair), and the 3.1 reason-mapping inconsistency, now internal to the documents: the S3 verification sections still map bad credentials or a missing bucket to `s3ListFailed`, while the private-CA sections correctly say `s3BucketNotFound`. Finding 1.2 (VGRC-only peer classes) remains open and could not be retested (needs arrays and the full DR stack).

**Still not validatable here:** the Dell driver install and sidecar verification, S3 profiles, DRCluster/DRPolicy/KlusterletAddonConfig, application protection and DR operations, and the stop-protect workaround (no arrays, no S3 store, no RHACM, no Virtualization).

The placeholder SC/VGRC objects used for validation were deleted afterwards; the operator installations remain on the three clusters.

### 2026-12-08 (fixes): stable-1.6 channel, GitOps prerequisite, findings 3.1 and 3.4

Findings (a), (c), 3.1, and 3.4 from the installation revalidation above were fixed in both documents, and fix (c) was validated on the hub.

**Validation of fix (c):** after the OpenShift GitOps operator was installed on the hub (`openshift-gitops-operator` v1.22.5 from `redhat-operators`, `latest` channel, per its documented CLI procedure), the `argoproj.io` CRDs appeared, the next `odfmo-controller-manager` restart got past the `failed to setup ApplicationSet index` crash, the `odf-multicluster-console` service and its `odf-multicluster-console-serving-cert` secret were created, the console pod reached `Running`, and the DF MCO CSV moved from `Failed` (OLM install timeout from the earlier crash-loop) back to `Installing`; the only remaining startup failures on this hub are the missing RHACM `*.open-cluster-management.io` CRDs, which the documented prerequisites already require and which this hub deliberately lacks.

**Document changes:**

- Both documents now list the OpenShift GitOps operator as a hub prerequisite and explain the failure mode in the DF Multicluster Orchestrator sections.
- The `stable-1.6` OADP channel recommendation was corrected: `stable` is the only channel of `redhat-oadp-operator` in the current `redhat-operators` catalog.
- The S3 verification sections now list `s3BucketNotFound` as the reason for credential and bucket problems, distinguish `s3ListFailed` (listing failure after a successful bucket check), note that the `Available` phase can precede a `False` `Validated` condition, and mention source-IP-restricted credentials (bare `Forbidden`).
- The guide's leftover editorial comments were removed, links were added for the RHACM installation documentation and the Red Hat DR guide, and the duplicated "do not create VolumeGroupReplication manually" and KlusterletAddonConfig passages were deduplicated.

**New observation for engineering:** on 4.22.11-rhodf, the DF Multicluster Orchestrator subscription causes OLM to auto-create an `odr-hub-operator` subscription (`odr-hub-operator-stable-4.22-redhat-operators-openshift-marketplace`); the `odr-hub-operator` CSV owns the `drclusters`, `drpolicies`, and `drplacementcontrols` CRDs and reached `Succeeded`, so a correctly installed hub shows two DR-related CSVs.

The GitOps operator installation remains on the hub for the next validation round. Discrepancy (b) (hidden CSI Addons and Recipe console tiles) was intentionally left unchanged, and discrepancy (d) (certified-operators catalog still at CSM 1.14.0) is expected behavior, per maintainer decision.

### 2026-12-08 (hub completion): RHACM installed; ApplicationSet dependency assessed as hard-fatal on this build, already softened upstream

The reported `ramen-hub-operator` crash (`failed to wait for drcluster caches to sync ... ManagedClusterView`, rotating through `ManifestWork`, `ManagedCluster`, and `Placement`) was the missing-RHACM failure, not the GitOps one: the hub had no `*.open-cluster-management.io` CRDs. RHACM was installed to satisfy the documented prerequisite (`advanced-cluster-management` v5.0.1 from `release-5.0`, `MultiClusterHub` in `open-cluster-management`); the MultiClusterHub reached `Running`, and both `odfmo-controller-manager` and `ramen-hub-operator` recovered on their own crash-loop retry loops as soon as the ACM CRDs appeared — no manual restarts, consistent with the snapshotter-crash recovery behavior the guide documents. With RHACM and GitOps both present, all three hub CSVs are `Succeeded` (`odf-multicluster-orchestrator`, `odr-hub-operator`, `openshift-gitops-operator`), `odf-multicluster-console` is Running, and the DF MCO section's "wait for status Succeeded" verification now passes end-to-end on this build.

**How hard the ApplicationSet dependency is (source-verified):** on 4.22.11-rhodf, `odfmo-controller-manager`'s startup is a sequential controller setup in which any failure calls `os.Exit(1)` (there is no fallback, and the deployment offers no flags beyond `manager --leader-elect`). In this build, the ProtectedApplicationView controller's `SetupWithManager` eagerly creates a cache index on the Argo CD `ApplicationSet` kind (`argoproj.io/v1alpha1`), which cannot be resolved through API discovery when the GitOps CRDs are absent — hence `failed to setup ApplicationSet index` kills the whole process at startup, taking down every odfmo function (MirrorPeer, ManagedCluster/ManagedClusterView, DRPolicy/DRPlacementControl, S3Configuration, ClusterVersion, and the token-exchange and s3config addon managers), not just GitOps-related features. The dependency is invisible to OLM: the bundle's declared dependencies are `ramen-hub-operator`/`odr-hub-operator` and `ocs-tls-profiles` only, with no `argoproj.io` GVKs, so the operator installs regardless and crash-loops afterwards. Only the API presence is required — not a running Argo CD instance — so any source of the `applicationsets.argoproj.io` CRD satisfies it; the OpenShift GitOps operator is the supported source.

Upstream has already refactored this: [PR #607](https://github.com/red-hat-storage/odf-multicluster-orchestrator/pull/607) "add dynamic watch for argo-cd" (commit `09f75391e0c107279d9eb1fb838a78ced48ab4a9`, authored 2026-12-01, merged to `main` 2026-12-02 as merge commit `0855cce`, by Rewant Soni), which fixes [issue #591](https://github.com/red-hat-storage/odf-multicluster-orchestrator/issues/591) ("Argocd is required only for PAV controller, we should be able to start mco even if argocd is not present", opened 2026-11-10). After the fix, `SetupWithManager` indexes only `DRPlacementControl` (always present) and adds a metadata-only watch on the `applicationsets.argoproj.io` CRD object; the ApplicationSet informer and index are created lazily during reconciliation, and only after the CRD is confirmed to exist (`setupApplicationSetWatch`). The source comment states explicitly that the informer "would have crashed the manager at startup if done in SetupWithManager while the CRD is absent." The eager index that breaks 4.22.11-rhodf was introduced with the controller itself in commit `6f1df54` ("feat: add DRPC controller for ProtectedApplicationView generation", authored 2025-11-26). **Branch containment:** the fix is on `main`, `release-5.1` (branched from `main` on 2026-12-02, hours after the merge), and `release-5.2`; it is **not** on `release-4.22` or `release-5.0`, which still carry the eager index at `controllers/ramen/protectedapplicationsview_controller.go`. Unless PR #607 is backported to the 4.22 stream, ODF 4.22.z builds retain the hard GitOps dependency and the GitOps prerequisite note must stay. **Recommend escalating to engineering: backport PR #607 to `release-4.22` for GA, or keep the documented prerequisite.** (Superseded the same day — see the "2026-12-08 (scoping)" update below: GA ships from `release-5.1`, which contains the fix, so no backport is needed and the requirement is documented as 4.22-TP-only.) Note that the RHACM CRD dependency remains eager even on `main` (`ManagedCluster`, `ManagedClusterView`, `Placement`, `PlacementDecision`, `ManifestWork` watches), consistent with RHACM being odfmo's actual control plane and a documented prerequisite.

Hub state for the next validation round: GitOps 1.22.5, ACM 5.0.1 (MultiClusterHub Running), DF MCO and odr-hub CSVs Succeeded. Still absent: managed-cluster import into RHACM, an S3 store, OpenShift Virtualization, and real PowerStore arrays.

### 2026-12-08 (scoping): GitOps prerequisite documented as 4.22-TP-only; GA ships from release-5.1

Maintainer decision: the generally available release of this feature is built from the `release-5.1` branch, which contains the dynamic-watch fix (PR #607, commit `09f7539`, merged to `main` 2026-12-02 and inherited by `release-5.1` at its branch point the same day), so the hard GitOps dependency applies only to the 4.22 Technology Preview builds. Both documents were updated to scope the OpenShift GitOps hub prerequisite and the DF Multicluster Orchestrator Important notes to the 4.22 Technology Preview, stating that the requirement is removed in the generally available release, where the orchestrator starts without OpenShift GitOps and watches ApplicationSet resources dynamically once the OpenShift GitOps Operator is installed. This supersedes the recommendation to backport PR #607 to `release-4.22`: no backport is needed, the 4.22 TP keeps the requirement, and the documents now say so.

### 2026-12-08 (review notes): accessibleTopology required; both-arrays driver config; secondary-side leftovers on unprotect

Two technical review notes were applied to both documents, without a new validation run, and were refined twice in follow-up review. (1) `ramendr.openshift.io/accessibleTopology` is no longer documented as optional: without it, a restored PV keeps the node affinity of the cluster that previously hosted the workload, which typically matches no nodes on the peer cluster, so the recovered workload cannot start. The primary VGRC examples in both documents set the parameter through `<powerstore-a-accessible-topology>` / `<powerstore-b-accessible-topology>` placeholders, the class parameter reference marks it required, and both documents explain how to resolve the placeholders from the `CSINode` resources on the managed clusters, where the PowerStore driver reports one topology key per array that a node can access in `spec.drivers[].topologyKeys` (`get csinode` jsonpath command with example output; the command syntax was verified on the managed clusters against another driver's entry, since the PowerStore driver is not installed there). Per reviewer corrections, the value must contain the topology keys of the PowerStore arrays attached to the nodes in the managed cluster — a reviewer-supplied `CSINode` sample confirmed the key format (`csi-powerstore.dellemc.com/10.46.48.20-nvmetcp`, `csi-powerstore.dellemc.com/10.46.48.35-nvmetcp`, node label value `true`) — and the resolved-value examples OR the keys of the attached arrays in this format, replacing the earlier `topology.kubernetes.io/zone` zone-label example. An interim draft of this change that required "the topology keys of both PowerStore arrays" was corrected: the value is per cluster, from the arrays attached to that cluster's nodes. (2) The driver's array secret on each managed cluster must be configured with the **local** PowerStore array only. The initial review note ("both sides need both arrays") was reversed after further review: in some environments the remote array is not accessible from the local cluster, and including it in the driver configuration causes the driver to fail at startup. The Notes in the driver installation sections of both documents now state this, the cross-references to it were removed from the "Removing DR protection" notes, and the guide's "Preparing PowerStore" global-ID bullet was clarified to say that only the local array's global ID is in the local CSI driver array secret. The "Removing DR protection" sections gained the corresponding behavior: when a DRPC is removed, the volume group is left on the secondary array, which is where the cleanup must happen; the secondary cluster is left with member PVs whose reclaim policy cannot take effect until that volume group is deleted manually on the secondary array, after which the reclaim policy (for example `Delete`) takes effect. The cleanup procedures in both documents note that deleting the destination volume group on the secondary array is what unblocks the reclaim policy, and the Technology Preview summaries point to the secondary array as the cleanup location. The leftover-PV behavior is documented as a known Technology Preview issue that is expected to be fixed in the generally available release, and both documents' Technology Preview summaries were extended accordingly. The array-side behavior could not be revalidated on this build (no PowerStore arrays).

### 2026-12-09: PowerStore CSI driver installation switched from Dell CSM Operator to Helm; Red Hat CSI-Addons sidecar required

The guide's "Installing PowerStore CSI and enabling CSI-Addons replication" section was switched from the Dell CSM Operator (`ContainerStorageModule` CR) to Helm (`dell/csi-powerstore` chart 2.19.0, appVersion 2.19.0, repo `https://dell.github.io/helm-charts`), with no new validation run (no arrays).

**Why Helm is required (source-verified against `dell/csm-operator` and `dell/helm-charts`):**

- The operator's `ContainerStorageModule` CRD forbids overriding `spec.driver.sideCars[].image` when `spec.version` is set (CEL validation), and the bundled `csi-addons-replication` module hardcodes `quay.io/csiaddons/k8s-sidecar:v0.15.1` in `operatorconfig/moduleconfig/csi-addons-replication/v1.0.0/container.yaml`. Only a `customRegistry` mirror rewrite could change it.
- The Helm chart's `templates/controller.yaml` renders `image: {{ required "..." .Values.images.csiAddons.image }}` when `controller.csiAddonsReplication.enabled==true`, so `images.csiAddons.image` can be set to the Red Hat image `registry.redhat.io/odf4/odf-csi-addons-sidecar-rhel9` (RHBA-2024:4217). The guide now requires this image, obtained from the installed `odf-csi-addons-operator` CSV `relatedImages` via `oc -n openshift-storage get csv -o jsonpath`.

**Superseded env-placement issue:** the prior `ContainerStorageModule` example in the guide placed `X_CSM_DR_ENABLED` and `X_CSI_CSIADDONS_REPLICATION_ENABLED` under `spec.driver.controller.envs`, but `dell/csm-operator`'s `IsCSIAddonsReplicationEnabledViaEnv` checks only `spec.driver.common.envs` (and the operator's own sample `samples/v1.19.0/drivers/powerstore/storage_csm_powerstore.yaml` uses `common.envs`). That misplacement is now moot: the Helm path uses `controller.csiAddonsReplication.enabled` (renders `X_CSI_CSIADDONS_REPLICATION_ENABLED`) and `disasterRecovery.enabled` (renders `X_CSM_DR_ENABLED`, default `true` so must be explicitly disabled), not `ContainerStorageModule` envs. The troubleshooting section "Both CSM-DR and CSI-Addons replication are enabled" was updated to the Helm values and upgrade command, and now notes the prior `controller.envs` vs `common.envs` error as historical.

**Other doc changes:** the prerequisites bullet now specifies Helm and notes the operator cannot override the sidecar image; the additional-resources link was changed from the OpenShift operator guide (`.../openshift/powerstore/csmoperator/`) to the Helm guide (`.../kubernetes/powerstore/helm/`), which applies to OpenShift via SCC handling and is the only Helm guide Dell publishes (chart 2.19.0 was verified in `dell/helm-charts`). The array-secret "local array only" note and the `oc get pods -n powerstore` `csi-addons` ready-container verification were kept; the sidecar note now states the Helm chart injects the sidecar with the Red Hat image when the flag is enabled. No `ContainerStorageModule` YAML remains in the guide (remaining mentions are historical explanation only).

### 2026-12-09 (validation): connected tricluster; CSI Add-ons Helm change

The current draft (commit `3822e3e`, "Update with instructions on how to install CSI Add-ons-provided sidecar") was exercised end-to-end on the live connected tricluster to validate the CSI Add-ons Helm change in particular.

**Environment:** 3 × OCP 4.22.2 (hub `martjack-vp-hub` / `martjack-vp-hub-k7rbk` in `us-west-1`, managed `martjack-vp-managed-1` in `us-west-2` and `martjack-vp-managed-2` in `us-east-2`), AWS, fresh install (nodes ~1 h old, no prior operators). **Catalog:** `registry.redhat.io/redhat/redhat-operator-index:v4.22` now resolves to channel head **4.22.12-rhodf** (up from 4.22.11-rhodf on 2026-12-08; `odf-csi-addons-operator`, `recipe`, `odf-external-snapshotter-operator` and `odf-multicluster-orchestrator` all at `v4.22.12-rhodf`). **Dell chart:** `dell/csi-powerstore` `2.19.0` / `appVersion 2.19.0` from `https://dell.github.io/helm-charts` (verified via `helm search` and `helm show values`). **Method:** every install procedure that does not require real PowerStore arrays was executed in order on the three clusters; Helm chart internals were dry-run rendered and checked against Dell's `helm-charts` sources; all guide verification commands were run and compared to the documented expected output.

**Overall:** the Helm-based driver install is correctly described in its chart-version, repo, values keys, default handling, and rendered deployment — but the two documented `oc get csv … relatedImages` commands that tell the user how to obtain the required Red Hat CSI-Addons sidecar image are both broken (wrong `relatedImages` name, so they return empty), which blocks a user following the guide literally from completing the Helm values. All other operator installs, the DPA, the hub GitOps/DF-MCO flow, and the VGRC/SC examples still reproduce exactly as in the 2026-12-08 revalidation, and the previous fixes (accessibleTopology required, local-array-only secret, stop-protect, GitOps TP-only) remain accurate on 4.22.12.

**Validated (pass):**

1. **Prerequisites bullet** now correctly says "by using Helm. Do not use the Dell CSM Operator … it cannot override the `csi-addons` sidecar image" — confirmed against `dell/csm-operator` CEL validation (`spec.driver.sideCars[].image` forbidden when `spec.version` set) and hardcoded `quay.io/csiaddons/k8s-sidecar:v0.15.1` in `operatorconfig/moduleconfig/csi-addons-replication/v1.0.0/container.yaml`.
2. **Helm repo and chart:** `helm repo add dell https://dell.github.io/helm-charts`, `helm repo update`, and `helm search repo dell/csi-powerstore --versions` list `2.19.0` as `appVersion 2.19.0`; `helm show values dell/csi-powerstore --version 2.19.0` contains `images.csiAddons.image: quay.io/csiaddons/k8s-sidecar:v0.15.1`, `controller.csiAddonsReplication.enabled: false` (default), and `disasterRecovery.enabled: true` (default). `wget https://github.com/dell/helm-charts/raw/csi-powerstore-2.19.0/charts/csi-powerstore/values.yaml` returns the same 32 KB file (verified on 2026-12-09).
3. **Helm template rendering:** `controller.csiAddonsReplication.enabled=true` injects the `csi-addons` sidecar container `image: {{ required "Must provide the CSI Addons sidecar container image." .Values.images.csiAddons.image }}` and sets `X_CSI_CSIADDONS_REPLICATION_ENABLED=true` (checked via `helm template powerstore dell/csi-powerstore --version 2.19.0 --set controller.csiAddonsReplication.enabled=true --set disasterRecovery.enabled=false --set images.csiAddons.image=registry.redhat.io/odf4/odf-csi-addons-sidecar-rhel9@sha256:…`); `disasterRecovery.enabled=false` sets `X_CSM_DR_ENABLED=false`, while the default `true` confirms the guide's "must be explicitly set to `false`" note. The rendered controller `Deployment` is named `powerstore-controller` (`{{ .Release.Name }}-controller`) as documented; SCC references (`security.openshift.io/csi-ephemeral-volume-profile`, `security.openshift.io` in `node.yaml`) confirm the "includes OpenShift SCC handling" claim.
4. **Helm guide link:** `https://dell.github.io/csm-docs/docs/getting-started/installation/kubernetes/powerstore/helm/` returns HTTP 200 (verified via `curl -I`), is the only Dell Helm guide for PowerStore, and states the chart works on OpenShift via SCC handling.
5. **Operator installs (managed-1 and managed-2):** the CSI Addons bundle (namespace + OperatorGroup + subscription pinned to `odf-csi-addons-operator.v4.22.7-rhodf`), the Recipe subscription (`recipe.v4.22.9-rhodf`), and the Snapshot Controller subscription all reached `Succeeded` at channel head `v4.22.12-rhodf` within ~2 min, auto-upgrading from the pinned startingCSV as the guide describes. `csi-addons-controller-manager` and `odf-external-snapshotter-operator` are Running; `volumegroupreplicationclasses.replication.storage.openshift.io`, `recipes.ramendr.openshift.io`, and the three `groupsnapshot.storage.openshift.io` CRDs were created; no `StorageCluster`/`ocs.openshift.io` appeared. Recipe CSV still has empty deployment strategy (CRD only) — matches guide. CSVs remain `operators.operatorframework.io/operator-type: non-standalone` on 4.22.12, so the CSI Addons/Recipe console tiles are still hidden (verified via `oc get csv -o jsonpath='{.metadata.annotations}'`).
6. **OADP:** `redhat-oadp-operator` `stable` at `oadp-operator.v1.6.2` → `Succeeded`, `openshift-adp-controller-manager` Running, `DataProtectionApplication` `velero` (openshift/aws/kubevirt, `noDefaultBackupLocation: true`, nodeAgent disabled) created verbatim on both managed clusters, reached `Reconciled=True` and deployed Velero `1.18.2` with `VeleroReady=True`, no `BackupStorageLocation` created, no nodeAgent — closes the 2026-12-08 OADP gap on the new build.
7. **StorageClass + VGRC:** both cluster variants of the guide's SC and `VolumeGroupReplicationClass` examples (placeholder global IDs, `accessibleTopology: '[{"csi-powerstore.dellemc.com/10.46.48.20-nvmetcp":"true"}]'`) apply cleanly, `volumegroupreplicationclasses` `AGE` output matches the guide, `spec.parameters` immutability is enforced (`parameters are immutable`), and the `accessibleTopology` jsonpath verification (`oc get volumegroupreplicationclass … -o jsonpath='{.spec.parameters.ramendr\.openshift\.io/accessibleTopology}'`) returns the expected JSON. `CSINode` topologyKeys command syntax is correct (empty on these clusters as the PowerStore driver is not installed — expected).
8. **Hub GitOps + DF MCO:** `openshift-gitops-operator` `latest` → `v1.22.5` `Succeeded`, `applications.argoproj.io` and `applicationsets.argoproj.io` CRDs appeared; `odf-multicluster-orchestrator` `stable-4.22` → `v4.22.12-rhodf` `Succeeded`, `odr-hub-operator` `v4.22.12-rhodf` `Succeeded`, `odfmo-controller-manager` + `odf-multicluster-console` Running, `ramen-hub-operator` `1/1` Running, `ramen-hub-operator-config` ConfigMap present with `drClusterOperator` `stable-4.22`/`odr-cluster-operator`/`v4.22.12-rhodf`, and the three hub CRDs (`drclusters`, `drpolicies`, `drplacementcontrols`) created — all per the guide's hub verification. The remaining `ramen-hub-operator` log errors (`no matches for kind "ManagedClusterView"/"ManagedCluster"/"ManifestWork"/"Placement"`) are the expected missing-RHACM failure on this hub (no ACM installed), consistent with the prerequisites; the previous GitOps crash-loop `failed to setup ApplicationSet index` does not occur on 4.22.12 with GitOps present, and `odfmo-controller-manager` no longer crash-loops — confirming the 2026-12-08 GitOps TP-only scoping is correct on this build. Placeholder SC/VGRC objects were deleted afterwards (operator installations remain for the next validation round).

**New flow-blocking bug (CSI Add-ons sidecar image retrieval):**

- **Location:** "Installing PowerStore CSI and enabling CSI-Addons replication" step 4, the two `oc get csv … -o jsonpath=…relatedImages…` commands.
- **Documented commands:**
  ```shell
  oc -n openshift-storage get csv \
    -o jsonpath='{range .items[?(@.metadata.name=="odf-csi-addons-operator.v4.22.*")]}{.spec.relatedImages[?(@.name=="odf-csi-addons-sidecar-rhel9")].image}{"\n"}{end}' | head -n 1
  oc -n openshift-storage get csv \
    -o jsonpath='{range .items[*].spec.relatedImages[?(@.name=="odf-csi-addons-sidecar-rhel9")]}{.image}{"\n"}{end}'
  ```
- **Observed on 4.22.12-rhodf on both managed clusters:** both commands return empty (exit 0, `od -c` shows `0000000`). The CSV's `relatedImages` entry for the sidecar is named **`csi-addons-sidecar`**, not `odf-csi-addons-sidecar-rhel9`:
  ```
  odf-csi-addons-operator -> registry.redhat.io/odf4/odf-csi-addons-rhel9-operator@sha256:c171…
  csi-addons-sidecar      -> registry.redhat.io/odf4/odf-csi-addons-sidecar-rhel9@sha256:889b…
  rbac-proxy              -> registry.redhat.io/openshift4/ose-kube-rbac-proxy-rhel9@sha256:fe80…
  ```
  Correct retrieval is:
  ```shell
  oc -n openshift-storage get csv \
    -o jsonpath='{range .items[*].spec.relatedImages[?(@.name=="csi-addons-sidecar")]}{.image}{"\n"}{end}'
  # or, for the exact CSV on this build:
  oc -n openshift-storage get csv odf-csi-addons-operator.v4.22.12-rhodf \
    -o jsonpath='{range .spec.relatedImages[?(@.name=="csi-addons-sidecar")]}{.image}{"\n"}{end}'
  ```
  which on this build returns `registry.redhat.io/odf4/odf-csi-addons-sidecar-rhel9@sha256:889bc66337dc49b68701a7fc1ee3b4dea99037814015f05bc4c4b799f064a77e` — the digest form the guide says to use via `image@sha256:…`. The wildcard pattern `metadata.name=="odf-csi-addons-operator.v4.22.*"` is also not a valid jsonpath glob (no wildcard expansion), but the primary failure is the `relatedImages` name mismatch.
- **Impact:** a user following the guide literally gets no image value and cannot complete `my-powerstore-settings.yaml` with the required Red Hat sidecar; Helm then fails the required-value check `Must provide the CSI Addons sidecar container image`.
- **Doc fix:** change both jsonpath filters to `?(@.name=="csi-addons-sidecar")` (and, if the first form is kept, use a valid filter such as `?(@.metadata.name=="odf-csi-addons-operator.v4.22.12-rhodf")` or drop the wildcard and rely on the second generic form). The example `images.csiAddons.image: registry.redhat.io/odf4/odf-csi-addons-sidecar-rhel9:4.22` and the registry/digest note are otherwise correct.

**Still open (not retestable without arrays / product change):** finding 1.2 (VGRC-only peer classes — `getAsyncPeers()` discards `groupReplicationID` alone; needs `VolumeReplicationClass` with `replicationID` and the grouping propagation fix; could not be retested here), the `non-standalone` hidden-console tiles on 4.22.12 (intentionally left per maintainer decision), and the PowerStore-specific S3/DRCluster/DRPolicy/VRG/PowerStore replication checks (no arrays, no S3 store, no ACM import on this run — by design for the CSI Add-ons focus). The DPA flow that was gap-flagged on 2026-12-08 is now closed on 4.22.12 as above.

**Hub caveat for this run:** the hub has no RHACM (documented prerequisite) and no S3 store, so `ramen-hub-operator` crash-loops on missing `*.open-cluster-management.io` CRDs — expected per prerequisites — while `odfmo-controller-manager` stays healthy when GitOps is present (TP-only requirement satisfied). The fresh hub's DF-MCO "wait for status Succeeded" verification now passes only for the odfmo/odr-hub CSVs; the ramen-hub CSV's readiness still requires the RHACM prerequisite.

### 2026-12-16: finding 1.2 resolved in the guide — VolumeReplicationClass required for peer pairing, VolumeGroupReplicationClass used exclusively

Per the engineering decision on finding 1.2, the guide now instructs creating a `VolumeReplicationClass` alongside the `VolumeGroupReplicationClass` on both managed clusters, and states that group replication through the `VolumeGroupReplicationClass` remains the only supported replication path. The two classes have distinct roles:

- **The `VolumeReplicationClass` is required only for the legacy peer-matching mechanism.** The DRPolicy controller's async peering (`getAsyncPeers()` → `getAsyncVRClassPeer()`/`getVRID()` in ramen main `internal/controller/drpolicy_peerclass.go`) pairs the two managed clusters only from a common `ramendr.openshift.io/replicationid` label on a VolumeReplicationClass pair that matches the storage class (`storageid` label, `schedulingInterval` parameter, provisioner); a VGRC's `groupreplicationid` alone is still explicitly discarded (`if rID == "" { grID = "" … continue }`), and `grouping = rID != "" && grID != ""`. Without the VRC, `DRPolicy.status.async.peerClasses` stays empty and the app PVCs fall to VolSync — the original 1.2 symptom. The DR cluster operator claims the class only when the `replicationid` label is present (`listDRSupportedVRCs()` in `drclusterconfig_controller.go`).
- **The `VolumeReplicationClass` is never used to replicate data.** With `grouping: true`, the VRG searches only VolumeGroupReplicationClasses (`findReplicationClassUsingPeerClass()`), creates a `VolumeGroupReplication`, and creates no per-volume `VolumeReplication` resources, so the unsupported Dell per-volume path is not exercised. All PowerStore parameters (arrays, remoteSystem, RPO, `accessibleTopology`) stay on the VGRC; the VRC carries only `schedulingInterval`.

**Guide changes (no new validation run; no arrays):**

- Technology Preview summary bullet rewritten: group replication through the VGRC is exclusive and per-volume `VolumeReplication` has a known issue, but a VRC must be created on both clusters for pairing only.
- "What OpenShift DR creates" now documents the DRPolicy peer-class step (`status.async.peerClasses`, `grouping: true`) in addition to the DRPC-driven VGR creation.
- The chapter previously titled "Creating and installing the VolumeGroupReplicationClass" (anchor `#vgrc`, unchanged) is retitled "Creating and installing the replication classes" and its intro explains the legacy pairing requirement and the exclusive role of the VGRC.
- The old "Do not use `VolumeReplicationClass` with Dell PowerStore…" Important box in the storage-class section is rewritten: per-volume `VolumeReplication` remains unsupported (known issue), but the required VRC must never be used to replicate data.
- New "Creating the VolumeReplicationClass" subsection (`#vrc-create`): both-cluster examples (`powerstore-async-vrc`, labels `replication-class`/`storageid`/`replicationid`, `schedulingInterval: 5m` parameter, provisioner `csi-powerstore.dellemc.com`, no Dell parameters), the matching requirements with their reasons, the empty-peerClasses/VolSync misroute symptom, and the immutability/labels-can-change notes.
- "Applying the class" retitled "Applying the classes" (anchor `#vgrc-apply-class`, unchanged); example filenames changed to `cluster-a-replication-classes.yaml`/`cluster-b-replication-classes.yaml`; verification extended to `oc get volumereplicationclasses` on both clusters.
- The CSI-Addons Operator verification now also checks the `volumereplicationclasses.replication.storage.openshift.io` CRD (installed by the same Operator).
- The DRPolicy section now verifies `status.async.peerClasses` after `Validated=True` (jsonpath command plus expected entry with `grouping:true`, both IDs, both storage IDs) and states that the peer classes must exist before an application is protected, because the DRPC copies them into the VRG spec (`newVRGSpecAsync()`).
- The "No matching replication class" troubleshooting section gained checks 6-7 (VRC existence, common `replicationid`, storageid/schedulingInterval/provisioner match against the storage class) and the empty-peerClasses → VolSync misroute symptom (`PROGRESSION=SettingUpVolSyncDest`).

**Not revalidated here:** the full flow (peer class formation with `grouping: true`, VGR reaching `primary`, PowerStore session creation) still needs the 4.22.14 GA build with real arrays. The `updatePeerClass()` grouping-propagation concern (the 1.2 secondary issue) only affects VRGs that existed before grouping was enabled; fresh deployments receive the policy peer classes at VRG creation.

### 2026-12-16 (revalidation): VRC steps validated on a fresh tricluster; two new doc bugs found and fixed

The tricluster was rebuilt from scratch on the same day (3 × OCP 4.22.2, same names and regions; `redhat-operator-index:v4.22` still resolving to 4.22.12-rhodf) and the documented flow was executed end-to-end with the new VRC steps as the focus, from the operator installs through application protection and the peer-class verification.

**Environment:** versitygw S3 gateway on the hub behind an edge-terminated Route, pushed to the hub's internal registry from a local `docker.io/versity/versitygw` image (quay.io now requires login for it, as it does for MinIO); the private-CA procedure from the guide was exercised on all three clusters. No PowerStore arrays, so the driver was not installed; the application PVC was statically bound to a hand-made hostPath PV to carry the flow to the group-replication boundary (the 2026-12-04 method).

**Validated (pass):**

1. **Operator installs reproduce as documented:** GitOps (installed from `gitops-1.22` at v1.22.7; note `latest` now serves v1.23.0), ACM 5.0.1 (`release-5.0`, MultiClusterHub Running; CLI import now requires applying the `crds.yaml` key of the `<cluster>-import` secret before the `import.yaml` key — the Klusterlet CRD is not in `import.yaml`), DF MCO + auto-installed `odr-hub-operator` CSVs both `Succeeded` with GitOps present (no ApplicationSet crash), CSI Addons/Recipe/Snapshot Controller at 4.22.12-rhodf (startingCSV pins auto-upgrade as documented), OADP 1.6.2 + DPA deploying Velero v1.18.2-rc.2-OADP with `Reconciled=True`, no nodeAgent, no BackupStorageLocation. The new `volumereplicationclasses` CRD verification in the CSI-Addons section passes (the Operator creates both class CRDs). All three managed-cluster CSVs are still `non-standalone`, so the console tiles remain hidden as documented.
2. **VRC section procedures:** both-cluster examples apply cleanly; `oc get volumereplicationclasses` matches the documented table; `spec.parameters` and `spec.provisioner` immutability is enforced with the documented messages (`parameters are immutable`, `provisioner is immutable`); labels update in place.
3. **Negative path (VRC missing):** with only the SC + VGRC, the DRPolicy validated but `status.async.peerClasses` stayed empty. Protecting the application then misclassified the PVC as VolSync (`VolRep count: 0, VolSync count: 1`; VRG conditions "Not all VolSync PVCs are protected"), and a `ReplicationGroupDestination` appeared on the secondary cluster that fails on the missing `VolumeSnapshotClass` — the documented misroute. One build difference: on 4.22.12 the DRPC still reaches `PROGRESSION=Completed` for the initial deployment and shows the failure in the `Protected=False` condition, rather than stalling at `SettingUpVolSyncDest` as observed on 4.22.11; both documents now describe the symptom as build-dependent.
4. **Positive path (VRC present):** the peer class formed within 15 s of creating the VRCs, with `grouping: true` and every documented field, matching the guide's expected jsonpath output exactly; no DRPolicy recreation is needed. Deleting the VRCs emptied the peer classes again within ~30 s — the policy re-evaluates the classes dynamically. The DRPolicy section now documents this.
5. **Peer-class propagation into the VRG:** a VRG created while peer classes exist receives them in `spec.async.peerClasses` at creation (closes the `updatePeerClass()` concern for fresh VRGs on this build). A VRG created while peer classes were empty (the misroute state) recovered automatically once the VRC was created: the peer classes appeared in its spec, the PVC reclassified to `VolRep count: 1, VolSync count: 0`, and the VGR was created — no DRPC/VRG recreation. The VRC section now documents this self-healing. The remaining false→true grouping-change case (VRG created with `grouping: false` peer classes, then grouping enabled) stays untested.
6. **Group path to the array boundary:** the DRPC labeled the PVC `ramendr.openshift.io/consistency-group`, the VRG matched the VGRC by provisioner and schedule (`Found VolumeGroupReplicationClass that matches provisioner and schedule`), and created the `VolumeGroupReplication` (`vgr-powerstore-async-busybox-drpc`) referencing **both** classes (`volumeGroupReplicationClassName: powerstore-async-vgrc` and `volumeReplicationClassName: powerstore-async-vrc`). It stalls at the expected array boundary on this build (`pvc busybox-pvc is not bound to a CSI PV` in the csi-addons controller — the hand-made PV is not a PowerStore CSI PV). PV/PVC/VRG metadata was uploaded to both S3 buckets (verified in versitygw). The DRPC `-o wide` columns (`Deployed`/`Completed`/`PEER READY`) work as documented.

**New findings (both fixed in the guide):**

- **(a) The storage class must also carry `ramendr.openshift.io/replicationid`.** With the guide's SC example (only `storageid` and `groupreplicationid` labels), the peer class forms, but the VRG never creates the VGR: `DataReady`/`DataProtected` stay `False` with `All PVCs of the VolumeReplicationGroup are not ready`, and the only diagnostic is the DR cluster operator log line `No VolumeReplicationClass found to match provisioner and schedule`. Cause (source-verified in `selectReplicationClassForStorageClass`): when the VRG spec has peer classes, the per-volume-class match that `createVGR` runs against the protected PVC's storage class requires provisioner, `schedulingInterval`, `storageid` label, **and `replicationid` label** to match, so the SC must carry the label. Adding `ramendr.openshift.io/replicationid: powerstore-async` to the SC on both clusters produced the VGR within 15 s. Fixed in the guide: SC examples, a new Important box in "Labeling the PowerStore storage class", the VRC requirement list, and troubleshooting check 7 plus a new symptom paragraph.
- **(b) Both documented `rollout restart` commands are silent no-ops.** `rollout restart deployment/ramen-hub-operator` (S3 profiles section): OLM owns the deployment (owner CSV `odr-hub-operator`, `olm.managed: true`) and strips the restart annotation within seconds, so the original pod keeps running and never reloads the configuration. `rollout restart deployment/ramen-dr-cluster-operator` (OADP section): the deployment is deployed and continuously reconciled by the DR hub operator via ManifestWork, which likewise reverts the annotation. The CA section's `delete pod -l app=ramen-hub` / `-l app=ramen-dr-cluster` method works on both (verified: pods recreated immediately and load the updated configuration). Both sections now use the delete-pod method with an explanation.

**Other observations:**

- The `odr-hub-operator` CSV is present and `Succeeded` on the hub, but no separate `odr-hub` subscription exists on 4.22.12 (the 2026-12-08 note observed an auto-created subscription on 4.22.11); the CSV installs as a dependency of the DF MCO subscription.
- Removing DR protection could not be validated in this array-less environment: the DRPC hangs at `CURRENTSTATE=Deleting` because the VRG waits for the VGR's `Validated`/`Completed` conditions, which the csi-addons controller cannot produce without a driver. The finalizer-removal workaround was used to proceed with the misroute test. With working arrays this flow should complete; revalidate on the GA build.
- After the misroute-and-recover cycle, the secondary's leftover `ReplicationGroupDestination` (`busybox-dr-powerstore-b`) was not cleaned up automatically and keeps erroring on the missing `VolumeSnapshotClass`. Delete it manually if a misroute window occurred.
- The `vramen-s3-secret-*` policies are `Compliant` on both clusters in this run (OADP is installed), matching the guide's conditional wording; the `ramen-s3-secret-*` policies are `Compliant` as required.

**Post-run cleanup (same day):** after the run, the two versitygw S3 buckets and their contents were deleted, and the tricluster was destroyed with `destroy_tricluster_parallel.yml` (parallel `openshift-install-4.22` destroy from `clusters/tricluster/`). Verified gone: all three API endpoints (DNS no longer resolves), all 18 instances (`terminated`), all VPCs, EBS volumes, load balancers, and the three cluster-tagged image-registry S3 buckets.

### 2026-12-17: PR review (nicknevin) — VRC must carry the full PowerStore parameters; DryRun limitation documented

The open PR for the VRC update received a `CHANGES_REQUESTED` review from nicknevin. He tested the documented minimal `VolumeReplicationClass` (only `schedulingInterval`) against real PowerStore arrays and the group replication failed: the CSI-Addons `volumereplication` controller reported `failed to enable volume replication ... rpc error: code = Internal desc = resource name may not be empty` for a `VolumeReplication` named `vr-17b84253-1f82-4719-8944-d454ecfc3f28`. His assessment: the VRC parameters must be the same as the VGRC parameters except `volumeGroupPrefix`.

**Source-verified (both directions), confirming the review:**

- `kubernetes-csi-addons` `volumegroupreplication_controller.go`: after the driver reports the `VolumeGroupReplicationHandle`, the VGR controller creates a companion `VolumeReplication` named `vr-<VGR-UID>` in the application namespace, owned by the VGR, with `spec.VolumeReplicationClass` = the VGR's `volumeReplicationClassName` and `spec.DataSource` = the VGR itself.
- `volumereplication_controller.go`: for a `VolumeGroupReplication` data source, the VR controller resolves `vgrc.Spec.VolumeGroupReplicationHandle` and sends it, with the **VRC's parameters**, in the `EnableVolumeReplication` call. The VRC parameters therefore reach the driver in the supported group flow — the "required only for pairing / never used to replicate data" framing in the guide was wrong.
- Dell `csi-powerstore` `pkg/controller/csiaddons_replication.go`: `EnableVolumeReplication` hard-requires `replication.storage.dell.com/remoteSystem`, and the volume-group path reads `sourceArray`, `targetArray`, `rpo`, and `replicationMode` from the same parameter map; async mode requires a non-zero RPO. `volumeGroupPrefix` is read only by the per-volume path (with a driver default), so it stays VGRC-only — exactly as the reviewer suggested.

**Guide changes (this entry):**

1. The VRC examples on both managed clusters now carry the same parameters as the VGRC minus `volumeGroupPrefix` (`schedulingInterval`, `accessibleTopology`, `sourceArray`, `targetArray`, `remoteSystem`, `replicationMode`, `rpo`), with the local and remote array values reversed on cluster B.
2. The "never used to replicate data", "carries no PowerStore parameters", "takes only `schedulingInterval`", and "no per-volume `VolumeReplication` resources are created" claims were removed or corrected everywhere (TP summary, chapter intro, storage-class Important box, VRC section, parameter reference). The VRC section now documents both roles (pairing + array-side group enablement) and the companion `vr-<VGR-UID>` resource, and the parameter reference states that all parameters except `volumeGroupPrefix` apply to both classes.
3. The VRC section's Important box now documents the failure symptom of a minimal VRC with real arrays (`EnableVolumeReplication` errors such as `resource name may not be empty`, VGR never reaching `primary`), per the review.
4. Per maintainer instruction, the guide now notes that the ODF 4.22 Technology Preview **DryRun mode for testing failover** (`spec.dryRun: true` on the DRPC) does not work with Dell PowerStore: a bullet in the Technology Preview summary and a Note in "Performing DR operations".

**Not revalidated here:** the array-side enablement with the full VRC parameters needs the reviewer's arrays (the 2026-12-16 run had none). The ramen-side mechanics validated in that run — peer-class formation, VRG peer-class propagation, and the storage-class `replicationid` label requirement — are parameter-independent and remain valid; the reviewer's comment was posted against line 718 of the PR, which already included those fixes.

### 2026-12-17 (revalidation): current doc text end-to-end on a fresh tricluster; full-parameter VRC confirmed

After the PR-review fixes, the tricluster was rebuilt from scratch (same names and regions, OCP 4.22.2, catalog still 4.22.12-rhodf, no arrays) and the current guide text was executed end-to-end. This is the first run that required **no workarounds or in-run corrections**: every documented procedure worked as written on the first attempt.

**Validated (pass):**

1. **Operators:** GitOps `gitops-1.22` → v1.22.7 `Succeeded`; ACM 5.0.1 (`release-5.0`, MultiClusterHub Running — one restart cycle during startup churn, then healthy); DF MCO + `odr-hub-operator` CSVs `Succeeded` with GitOps present; CSI Addons/Recipe/Snapshot Controller pins auto-upgrading to 4.22.12-rhodf; OADP 1.6.2 + DPA `Reconciled=True` on both clusters before DRCluster creation.
2. **S3 and CA flow:** versitygw redeployed on the hub (image pushed from the workstation to the fresh internal registry); the private-CA procedure applied on all three clusters; both DRClusters reached `Available` with `Validated=True` within ~60 s of creation; after the DRPolicy was created, both `ramen-s3-secret-*` secrets appeared in `openshift-dr-system` on both clusters and all `ramen-*`/`vramen-*` policies report `Compliant`.
3. **Corrected restart command:** the S3 section's `oc delete pod -l app=ramen-hub` restarts the hub operator as documented (pod recreated immediately, startup log shows the configmap merged onto defaults).
4. **The full-parameter VRC (the PR-review change):** both cluster examples apply cleanly with the seven parameters (`schedulingInterval`, `accessibleTopology`, `sourceArray`, `targetArray`, `remoteSystem`, `replicationMode`, `rpo`); `oc get volumereplicationclasses` matches the documented table; `spec.parameters`/`spec.provisioner` immutability is enforced with the documented messages; the `accessibleTopology` jsonpath verification returns the expected value on both the VGRC and the VRC.
5. **Peer-class formation with the full-parameter VRC:** `DRPolicy.status.async.peerClasses` formed within 15 s of policy validation with `grouping: true` and every documented field, matching the guide's expected jsonpath output exactly — confirming that the added PowerStore parameters do not affect OpenShift DR's class matching, which still keys on provisioner, `schedulingInterval`, and the labels.
6. **Application protection:** the Subscription deployed the busybox app via the Placement; the PVC was statically bound to a hand-made PV (no arrays); the VRG received the grouped peer classes at creation and classified the PVC as `Found 1 PVCs targeted for VolRep and 0 targeted for VolSync`; the DRPC labeled the PVC with `ramendr.openshift.io/consistency-group=powerstore-async`; and the `VolumeGroupReplication` was created within 15 s of binding, referencing **both** classes (`volumeGroupReplicationClassName: powerstore-async-vgrc`, `volumeReplicationClassName: powerstore-async-vrc`). With the storage-class `replicationid` label now part of the documented example, the VGR is created without the manual label fix that the 2026-12-16 run needed. It stalls at the expected array boundary (`pvc busybox-pvc is not bound to a CSI PV`).
7. **S3 uploads and monitoring:** PV/PVC/VRG metadata uploaded to both buckets (verified in versitygw); DRPC reports `Available=True (Deployed)`, `PeerReady=True`, `Protected=False (Error)` — the latter being the array boundary.

**Still not validatable without arrays (unchanged):** the driver-side `EnableVolumeReplication` call with the full VRC parameters (nicknevin's domain — his test drove that fix), the companion `vr-<VGR-UID>` resource, VGR reaching `primary`, PowerStore session checks, failover/relocate, and the DryRun limitation note.

**Environment note:** after the run, the versitygw S3 buckets and their contents were deleted and the tricluster was destroyed with `destroy_tricluster_parallel.yml` at the maintainer's request. Teardown verified clean: all three API endpoints no longer resolve, no active instances, volumes, VPCs, or security groups remain tagged for the infra IDs, and no cluster S3 buckets remain.

**Still not validatable here:** the driver install and sidecar verification, VGR reaching `primary` and the PowerStore session checks, failover/relocate and failback, the old-site PV issue, and the console flows (no arrays; UI not exercised).



---

## 1. Critical findings (flow stops here)

### 1.1 DRPC example sets `action: Relocate` for the initial deployment — app never deploys
- **Location:** "Protecting an application" step 3 (DRPC YAML).
- **Observed:** with `action: Relocate` on creation, the DRPC reports `Available=False (Unknown)`, message `no VRGs exists. Can't relocate`; no PlacementDecision is produced and the application is never deployed.
- **Cause (source-verified):** `executeAction()` dispatches `Relocate` → `RunRelocate()`, which requires existing VRGs. Initial deployment happens only when `spec.action` is **empty**.
- **Verified fix:** removing `action` from the DRPC immediately produced a placement decision, deployed the app via the Subscription, and reached `CURRENTSTATE=Deployed`, `PROGRESSION=Completed`.
- **Doc fix:** drop `action: Relocate` from the creation example; state that `action` is set only when performing DR operations (consistent with "Performing DR operations").

### 1.2 VGRC-only configuration never forms DRPolicy peer classes; PVCs silently fall to VolSync
- **Location:** "Do not use `VolumeReplicationClass` with Dell PowerStore…" (Important box in the VGRC section) + "What OpenShift DR creates".
- **Observed (both directions, reproducible):**
  - VGRC only (as the doc instructs): `DRPolicy.status.async.peerClasses` stays empty → the VRG classifies the app PVCs as **VolSync** ("VolSync count: 1") and the DRPC stalls at `PROGRESSION=SettingUpVolSyncDest` with VolSync-operator conditions. This is wrong for the design — the array is supposed to do the data sync, not the VolSync operator (confirmed as the expectation).
  - VGRC **plus** a VolumeReplicationClass carrying `ramendr.openshift.io/replicationid` (same value on both clusters): peer classes form with `grouping: true`; the VRG logs `separate PVC using peerClasses`, `VolRep count: 1, VolSync count: 0`.
- **Cause (source-verified):** `getAsyncPeers()` requires a common `replicationID` from a **VolumeReplicationClass** (or VolumeGroupSnapshot/VolumeSnapshotClass peers) to pair two clusters; a `groupReplicationID` from a VGRC alone is explicitly discarded (`if rID == "" { grID = ""; … continue }`).
- **Secondary issue (also source-verified):** even with peers formed, `grouping: true` did **not** propagate into the VRG's peer-class spec (`updatePeerClass()` only copies the policy peer class when `to.Grouping == from.Grouping`), so the VRG still took the individual-VolumeReplication path rather than creating a VolumeGroupReplication. Consequently, on 4.22.11 we could not reach a created VGR at all.
- **Impact on the doc:** the doc's expected end state ("creates a `VolumeGroupReplication` resource…", "The `VolumeGroupReplication` current state must be `primary`") is unreachable on this build.
- **Action needed:** either the product must make VGRC-only peering work (and fix the grouping propagation) by the 4.22.14 GA build, or the doc must instruct creating a VolumeReplicationClass alongside the VGRC (and soften the "known issue" warning accordingly). **Recommend escalating to engineering before publication.**

### 1.3 KlusterletAddonConfig example disables `applicationManager` — Subscription apps cannot deploy
- **Location:** "Enabling governance policy distribution on CLI-imported managed clusters".
- **Observed:** with the doc's exact KlusterletAddonConfig (only `policyController: enabled`), the CLI-imported clusters had no app-manager addon. The hub's Subscription controller propagated only a Namespace + Subscription CR via ManifestWork; nothing on the managed cluster fetched the git channel, so the application never deployed. After patching `applicationManager.enabled: true`, the app deployed within ~1 minute.
- **Doc fix:** enable `applicationManager` in the example when applications are deployed via RHACM Subscription/Placement (the guide's step 1 offers that route), or explicitly state the example is only for ApplicationSet-based apps.

### 1.4 `caCertificates` does not make the DR operators trust a private-CA object store
- **Location:** S3 profile field reference ("caCertificates … Add it when the object store uses a certificate that is signed by a private CA").
- **Observed:** with `caCertificates` set in the profile, DRCluster validation still failed with `RequestError, send request failed` (TLS). The ramen S3 client (aws-sdk-go v1, source-verified) ignores the profile CA; only the Velero/BSL path consumes `caCertificates`.
- **Verified fix:** add the object store's CA to the **cluster-wide trusted CA bundle** (`user-ca-bundle` ConfigMap in `openshift-config` + `proxy/cluster` `spec.trustedCA`) on the **hub and both managed clusters**, then restart `ramen-hub-operator` / `ramen-dr-cluster-operator`. After that, DRCluster `Validated=True`, DRPolicy `Validated=True`, and PV/PVC metadata uploads to S3 succeeded.
- **Doc fix:** document the cluster-wide trusted-CA method (with the per-cluster restart), and clarify that `caCertificates` applies to the Velero (kube-object-protection) path only.

---

## 2. Broken command

### 2.1 CRD-install workaround uses a glob with `oc apply -f`
- **Location:** "DR cluster Operator fails to start on managed clusters".
- **Observed:** `oc apply -f groupsnapshot.storage.openshift.io_*.yaml` fails with `error: Unexpected args: [...]` — the glob expands to three files but `-f` takes one positional argument.
- **Fix:** `oc apply -f a.yaml -f b.yaml -f c.yaml` (or apply from the download directory).
- Everything else in that section is **exactly right**: the crash-loop reproduced verbatim (`no matches for kind "VolumeGroupSnapshotClass" in version "groupsnapshot.storage.openshift.io/v1beta1"`), all three `raw.githubusercontent.com/red-hat-storage/external-snapshotter` URLs download, and the operator recovers after the CRDs are applied. One nuance: no manual restart was required — the pod recovered on its own retry loop (doc says "starts on the next restart").

---

## 3. Incomplete / inaccurate details

### 3.1 S3 troubleshooting reason mapping is wrong
- **Doc lists:** `s3ConnectionFailed` (endpoint unreachable), `s3ListFailed` (bad creds or missing bucket), `ConfigMapGetFailed`.
- **Observed:** bad credentials (empty and wrong keys) and missing buckets surface as **`s3BucketNotFound`** (from HeadBucket), which is missing from the doc's list; `s3ListFailed` only occurs for key-listing failures after a successful HeadBucket. Verified with both `EmptyStaticCreds` and `Forbidden` failures.
- Also: DRCluster can report `phase: Available` while `Validated=False` — the doc's phrasing ("must reach phase Available with a Validated condition of status True") reads as if they go together; tell readers to check the condition specifically.
- Suggested addition: IAM source-IP conditions on the S3 credentials produce `Forbidden` (bare, no S3 error XML) — worth a troubleshooting bullet since creds can work from an admin workstation but not from cluster networks (that is exactly what happened here with real AWS S3).

### 3.2 Recipe section omits `--context`
- The "already installed?" check and all three verification commands in the Recipe section run against whatever the current context is, unlike every other section. In a three-cluster procedure this is an easy mistake.

### 3.3 No application-deployment manifests
- "Protecting an application" shows the Placement and DRPC but never the Channel/Subscription (or ApplicationSet) that deploys the workload. Following the guide literally produces no application. Recommend adding a minimal example (the ramendr/ocm-ramen-samples pattern works) and mentioning that the app-manager addon must be enabled (see 1.3).

### 3.4 RHACM prerequisite and leftover editorial comments
- The prerequisite "You have installed and configured an RHACM hub cluster…" has no link to RHACM installation docs.
- Leftover editorial comments still in the source: line 81 (`<!-- If we have included the procedure for this, it's part of the procedure, not a prerequisite. -->`) and line 89 (`<!-- link? -->`).
- Duplicated content: the "do not create VolumeGroupReplication manually" warning appears both as an Important box and, nearly verbatim, in the following paragraph ("What OpenShift DR creates"); the KlusterletAddonConfig section has a duplicated sentence pair ("To enable the add-on, create a KlusterletAddonConfig… / If this applies to your managed clusters, enable the policy controller add-on… Create a KlusterletAddonConfig…").

### 3.5 odfmo requires the ArgoCD ApplicationSet CRD on the hub (4.22.11)
- The DF Multicluster Orchestrator's `odfmo-controller-manager` crash-loops on a hub without OpenShift GitOps: `Failed to create ProtectedApplicationView controller: failed to setup ApplicationSet index: … argoproj.io/v1alpha1: no matches`. Installing the OpenShift GitOps operator (which ships the argoproj.io CRDs) resolved it.
- The guide's prerequisites only require RHACM. Either add "OpenShift GitOps operator on the hub" (the Red Hat DR guide's hub setup includes it) or note the dependency. May be fixed by 4.22.14 — worth re-testing.
- Related, benign: odfmo's DRPolicy reconciler logs `MirrorPeer not found. Requeuing` forever in storage-agnostic deployments (no MirrorPeer exists by design). A short "this is expected" note would prevent confusion.

### 3.6 Minor
- **DRPC immutability:** `placementRef`, `drPolicyRef`, and `pvcSelector` are immutable (CRD XValidations). The doc covers immutability for `DRCluster.spec.s3ProfileName` and VGRC parameters but not the DRPC fields (changing `pvcSelector` requires delete/recreate).
- **Array secret scope:** Dell's driver config secret must include *both* the local and the remote array when replication is enabled (Dell's guide covers it; this guide only implies it via a troubleshooting bullet). One sentence in "Preparing PowerStore" would help.
- **`is-default-class` annotation:** the VGRC example sets `replication.storage.openshift.io/is-default-class: "true"` without explanation. It is the tie-breaker when multiple classes match (verified in ramen source). One sentence would help; it is otherwise optional.
- **VolSync default-on:** the hub operator's default config leaves VolSync enabled (`volSync: {}` appears in VRGs). Combined with 1.2, missing peer classes silently redirect PVCs to VolSync. Consider documenting `volSync.disabled: true` in `ramen-hub-operator-config` for storage-agnostic DR, or (better) fixing 1.2.
- **startingCSV pins:** `odf-csi-addons-operator.v4.22.7-rhodf` and `recipe.v4.22.9-rhodf` exist in `stable-4.22` and install fine, then immediately auto-upgrade to the channel head (4.22.11 here). Consistent with the doc's own "don't pin verification to the CSV" note; no change required, just be aware the pins lag the channel.

---

## 4. Verified correct (no changes needed)

- **Section ordering** is sound: driver → CSI-Addons → Recipe → OADP → DF MCO → classes → S3 → KlusterletAddonConfig → DRCluster → DRPolicy → app → operations. KlusterletAddonConfig correctly precedes DRPolicy creation; the OADP "restart the DR cluster operator if installed later" note anticipates ordering deviations.
- **OperatorHub procedures:** CSI-Addons, Recipe, and DF MCO subscriptions all installed exactly as written; all listed channels exist; every verification command in those sections returns the documented output.
- **CSI-Addons CRD names**, deployment name (`csi-addons-controller-manager`), and the `openshift-storage` namespace/OperatorGroup bootstrap are all correct.
- **VGRC section:** SC + VGRC YAML applied cleanly; `spec.provisioner`/`spec.parameters` immutability confirmed (exact error messages match); `accessibleTopology` jsonpath verification works; invalid topology values are accepted at class creation and only fail later, exactly as the doc warns; `replication.storage.openshift.io/`-prefixed keys are reserved while `replication.storage.dell.com/` keys pass through to the driver (doc's parameter naming is consistent with upstream csi-addons).
- **Labels validated against ramen source:** `ramendr.openshift.io/resync-on-primary` (read from VGRC labels; DRPC must not carry it — doc is right), `ramendr.openshift.io/consistency-group`, `ramendr.openshift.io/replication-class` (DRPolicy `replicationClassSelector` lists candidate classes), `ramendr.openshift.io/storageid`, `ramendr.openshift.io/groupreplicationid`.
- **Troubleshooting "No matching replication class" checklist:** accurate — my own induced label mismatch on cluster B (`groupreplicationid` differing between peers) was precisely diagnosable with items 3–5 of that checklist.
- **S3 credential distribution:** exactly as documented — `ramen-s3-secret-*` policies `Compliant`; `vramen-s3-secret-*` policies `NonCompliant` with the documented cause (`namespaces "openshift-adp" not found`); secrets appear in `openshift-dr-system` on both managed clusters; both profiles' secrets are distributed to both clusters.
- **KlusterletAddonConfig facts:** CLI import creates no KlusterletAddonConfig (verified); RHACM 5.0 serves `agent.open-cluster-management.io/v1` only (old group's CRD is gone); the four controller fields in the example are exactly the CRD's required fields.
- **DRCluster/DRPolicy:** both reach `Validated=True` with a real S3 endpoint; `DRCluster.spec.s3ProfileName` immutability not directly tested but consistent with CRD.
- **Monitoring:** `oc get drpc -o wide` columns (`CURRENTSTATE`, `PROGRESSION`, `PEER READY`, `FAILOVERCLUSTER`) exist as documented; the relocate patch command is syntactically valid and drives `DESIREDSTATE=Relocate`/`CURRENTSTATE=Relocating`; describe/events output matches.
- **External links:** all seven verified live (Dell CSM operator guide, Dell replication concepts, ODF 4.22 DR guide, OADP 4.22 guide, csi-addons VGRC doc, ramen usage.md, ramen configure.md) plus the three external-snapshotter CRD URLs.
- **Dell CSM section:** the CR structure and both env vars (`X_CSM_DR_ENABLED`, `X_CSI_CSIADDONS_REPLICATION_ENABLED`) match Dell's current operator samples (verified against dell/csm-operator main, v1.18.3 sample). The certified catalog only has CSM 1.14.0, which **silently drops both env vars and deploys no `csi-addons` sidecar** — the doc's "1.19.0 or later" requirement and its "verify the sidecar is present" step are both essential and correct.

---

## 5. Not validated (requires real PowerStore / UI / newer builds)

- VolumeGroupReplication reaching `primary` and the PowerStore session checks in "Preparing PowerStore" / "Verifying PowerStore group replication" (blocked by 1.2 on this build, and by the absence of arrays regardless).
- Actual failover/relocate completion and the failback flow ("Returning to the original cluster").
- The "Old-site PVs are stuck deleting after failover" known issue and workaround.
- Console flows: the Data services → Disaster recovery page, the Failover/Relocate dialogs, and the "Topology tab does not show PowerStore" limitation (the `odf-multicluster-console` and `multicluster-integrations` components deploy and run, but the UI itself was not exercised).
- CSM 1.19 driver behavior (sidecar injection, `X_CSI_CSIADDONS_REPLICATION_ENABLED`) — not yet released.
- OADP install/restart note (OADP deliberately not installed, per the doc's own guidance, to validate the `vramen-s3-secret-*` NonCompliant claim).

---

## 6. Environment notes (for reproducibility)

- Dell CSM operator installed from `certified-operators` (v1.14.0); the doc's CSM CR with `version: v1.19.0` was accepted and even pulled `csi-powerstore:v2.19.0` images, but with no `csi-addons` sidecar and both env vars dropped.
- MinIO container images now require registry authentication (quay.io/minio and docker.io/minio both deny anonymous pulls). An S3 gateway (`versity/versitygw`, posix backend, edge-terminated Route) was pushed to the hub's internal registry and used instead. This also exercised the private-CA path (finding 1.4).
- Real AWS S3 could not be used from the clusters: the account's IAM allows S3 from the workstation IP but returns bare `403 Forbidden` from the cluster networks (source-IP condition).
- The PVC was statically bound to a hand-made PV to carry the flow past PVC binding; the VR then created and stalled at the expected driver boundary: `no leader for the ControllerService of driver "csi-powerstore.dellemc.com"` (no sidecar, no array).
- Cleanup: all four S3 buckets (`martjack-tricluster-dr-m1/-m2`, `mhjacks-tricluster-dr-managed-1/-2`) were deleted after the run as requested. The DR configuration remains on the three clusters (DRClusters will now report `Validated=False` since the buckets are gone); the sample app repo is `github.com/mhjacks/tricluster-dr-app`.
