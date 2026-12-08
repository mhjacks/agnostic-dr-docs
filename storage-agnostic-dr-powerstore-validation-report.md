# Validation report: storage-agnostic-dr-powerstore.md

**Date:** 2026-12-04
**Status update (same day):** findings 1.1, 1.3, 1.4, and 2.1 have been fixed in **both** the guide (`storage-agnostic-dr-powerstore.md`) and the KB article (`kb-article-storage-agnostic-dr-powerstore.md`), adapted to each document's style. Finding 1.2 (VGRC-only peer classes / VolSync misroute) is intentionally left for an engineering decision and remains open, as do the section 3 items.
**Status update (2026-12-07):** after a catalog inspection on the same three clusters (rebuilt that day with the full ODF 4.22.11 operator set), the manual `external-snapshotter` CRD workaround in the "DR cluster Operator fails to start" sections of both documents was replaced with a subscription to `odf-external-snapshotter-operator` ("Snapshot Controller", `stable-4.22` channel), whose CSV owns exactly the three `groupsnapshot.storage.openshift.io` CRDs; this supersedes the curl workaround in finding 2.1. On the 4.22.11 build, the `odf-csi-addons-operator`, `recipe`, and snapshotter CSVs all carry `operators.operatorframework.io/operator-type: non-standalone`, which hides them from the console catalog view (verified from the CSV annotations, not from the UI); the CSI Addons and Recipe web-console procedures remain in both documents on the expectation that those Operators will be visible in a subsequent release, and still need validation on a fresh cluster. The Snapshot Controller Operator is expected to remain hidden in subsequent releases, so the subscription-only instructions for it in both documents are permanent. Finding 3.5 (GitOps `argoproj.io` CRDs on the hub) remains open in the guide; `openshift-gitops-operator` v1.22.5 is confirmed to own those CRDs on the hub. Note: the 2026-12-07 cluster rebuild runs the full storage stack on all three clusters, so it no longer matches this report's storage-agnostic validation environment, and the snapshotter subscription has not yet been exercised on a clean storage-agnostic cluster.
**Status update (2026-12-07, revalidation):** the tricluster was rebuilt from scratch (OCP 4.22.2, `redhat-operator-index:v4.22` still resolving to 4.22.11-rhodf) and the current operator procedures were executed on the two fresh managed clusters, which have no ODF: the CSI Addons bundle (namespace + OperatorGroup + subscription pinned to `odf-csi-addons-operator.v4.22.7-rhodf`), the Recipe subscription (pinned to `recipe.v4.22.9-rhodf`), and the new Snapshot Controller subscription all reached CSV `Succeeded` on both clusters. Both pins installed and then auto-upgraded to the 4.22.11-rhodf channel head, exactly as the guide's update note describes. The `csi-addons-controller-manager` and `odf-external-snapshotter-operator` deployments are Running, all documented CRDs were created (`volumegroupreplicationclasses`, `recipes`, and the three `groupsnapshot.storage.openshift.io` CRDs), no `StorageCluster` or `ocs.openshift.io` API exists on either cluster, and no additional subscriptions appeared (the Snapshot Controller package has no OLM dependencies). The Recipe CSV deploys no workload (empty deployment strategy; CRD only), which matches the guide's verification commands. Not validatable on this build: the restored CSI Addons and Recipe web-console procedures — the floating `v4.22` index tag still serves 4.22.11-rhodf, where all three CSVs remain `non-standalone` and the tiles stay hidden. New finding (fixed in both documents): the OCP 4.22 console has no **Operators > OperatorHub** navigation path anymore; the operator catalog is reached via **Ecosystem → Software Catalog** (verified from the console bundle on these clusters and from the OCP 4.22 documentation), so the navigation steps in all four console procedures, the "listed in OperatorHub" phrasings, and the Snapshot Controller notes were updated to the current path.
**Status update (2026-12-08):** both documents were updated from reviewer feedback, without a new validation run. (1) The Recipe install is now mandatory on both managed clusters: the DR cluster operator crash-loops without the `recipes.ramendr.openshift.io` CRD (same `if kind is a CRD, it should be installed before calling Start` pattern as finding 2.1's `VolumeGroupSnapshotClass` crash; cf. RHBZ 2276344, which names the missing Recipe **and Velero** CRDs as the crash cause). The Recipe section commands also gained the missing `--context` flags (finding 3.2). (2) The OADP install is now mandatory, with a required `DataProtectionApplication` (`openshift`, `aws`, `kubevirt` plugins, `noDefaultBackupLocation: true`, nodeAgent disabled) modeled on the Red Hat DR guide's discovered-application DPA. (3) Both documents now state that managed and discovered applications are supported (new "Managed and discovered applications" section; KB step numbering shifted, Recipe and OADP are steps 3 and 4), and they frame the documented use case as VM DR — VM/VMI and related resources protected by kube object protection — adding the OpenShift Virtualization operator prerequisite, the VM Running-state caution before enrollment/DR operations, and the per-VM **Manage disaster recovery** flow from the **Virtual machines** page. (4) New "Removing DR protection" sections (guide section, KB step 12) document the stop-protect workaround: save the VGR and `VolumeGroupReplicationContent` CRs before removing protection — the PowerStore volume group IDs are in `spec.volumeGroupReplicationHandle`, `spec.volumeGroupAttributes`, and `status.destinationVolumeGroupID` — then delete the volume groups, protection policies, and replication sessions in PowerStore Manager, source side first. The `vramen-s3-secret-*` NonCompliant notes were reworded for OADP being required. None of this was exercisable on the 4.22.11 build (OADP was deliberately not installed, and there are no real PowerStore arrays), so the OADP-required/DPA flow, discovered-app and VM enrollment, and the stop-protect cleanup workaround all need revalidation on the GA-target build with real arrays.
**Status update (2026-12-08, browser verification):** the ODF 4.22 DR guide and 4.22 release notes were re-checked directly in an authenticated browser session (Playwright MCP extension). Confirmed against the live pages: the discovered-application DPA manifest in both documents matches the guide's `dpa.yaml` verbatim (openshift/aws/kubevirt plugins, `noDefaultBackupLocation: true`, nodeAgent disabled, `backupImages: false`); disabling protection is documented as deleting the DRPC and Placement from `openshift-dr-ops`; the **Enroll application** control, the **Manage disaster recovery** → **Enroll virtual machine** modal, the hub OpenShift Virtualization prerequisite, and the created-and-running VM prerequisite all match; the release notes confirm the **Remove DR** control on the **Virtual machines** page for discovered apps. One correction applied to both documents: the 4.22 guide reaches VM enrollment via **Fleet Virtualization** in the RHACM console left navigation (the **Infrastructure → Virtual machines** path in the earlier draft was 4.19/4.20 wording), and the VM-state note was simplified to the 4.22 prerequisite wording. Still not verified in-product: the enrollment flow itself, the **Remove DR** control behavior, and the stop-protect PowerStore cleanup workaround.
**Environment:** 3 × OCP 4.22.2 (hub `martjack-vp-hub`, managed `martjack-vp-managed-1/-2`), AWS, three regions
**Catalogs:** early-access redhat-operators at 4.22.11-rhodf (channel head), Dell CSM certified operator at v1.14.0
**Object store:** versitygw (S3 gateway) deployed on the hub behind an OpenShift Route (MinIO images now require login); no real PowerStore arrays — driver-level behavior could not be exercised
**Method:** every CLI procedure in the guide executed in order on the three clusters; product-behavior claims cross-checked against ramen/odfmo/csi-addons/Dell sources

Overall: the guide's structure, ordering, OperatorHub procedures, S3-profile flow, and most verification commands are correct and reproduce well. There are **four doc bugs that stop the documented flow dead**, one broken command, and several completeness gaps. Two of the bugs may be early-build (4.22.11) behavior that could be fixed in the 4.22.14 GA target instead — these are flagged as product decisions.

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
