# Known Limitations

## CRD Validation Requires Spec Fields (Even for Adoption)

**Issue:** The ACK documentation suggests `spec: {}` for strict adoption, but CRD validation enforces required fields regardless of adoption annotations.

**Impact:** Adoption CRs with empty spec will be rejected by the API server with `Invalid value` errors.

**Workaround:** Always populate required spec fields from TF state attributes:
- `Bucket` → `spec.name` (required)
- `Role` → `spec.name` + `spec.assumeRolePolicyDocument` (required)
- `Policy` → `spec.name` + `spec.policyDocument` (required)
- `PodIdentityAssociation` → `spec.namespace` + `spec.serviceAccount` (CRD-required on upstream main [cite: https://raw.githubusercontent.com/aws-controllers-k8s/eks-controller/main/helm/crds/eks.services.k8s.aws_podidentityassociations.yaml]); also write `spec.clusterName` (or `clusterRef`) and `spec.roleARN` (or `roleRef`) from tfstate — the CRD does not require them because each has a `*Ref` alternative, but the association is meaningless without them. The installed version may differ.

**Source of truth:** TF state `attributes` section contains all values needed.

## EKS Auto Mode — ACK Capability Permissions

**Issue:** When ACK is installed as an EKS Auto Mode capability, the controller role (`<cluster>-ack-capability`) may not include all service-specific permissions by default.

**Impact:** Adoption CRs are accepted by the API server but the controller reports `AccessDeniedException` in conditions, and the resource stays in `Unknown` sync state.

**Workaround:** 
1. The skill generates a scoped IAM policy in MIGRATION-NOTES.md
2. User must attach this policy to the ACK capability role before applying CRs
3. Once permissions are added, the controller automatically retries and adoption succeeds

**Common missing permissions:**
- `eks:DescribePodIdentityAssociation` — needed for PodIdentityAssociation adoption
- `eks:ListPodIdentityAssociations` — needed for listing/discovery
- Service-specific Describe/Get actions for any resource being adopted

## Resources Whose Adoption Is Unverified or Unavailable

| Resource Type | Reason | Workaround |
|---------------|--------|------------|
| `aws_eks_pod_identity_association` | **Unverified:** the eks-controller may ignore adoption annotations for this Kind depending on its version (one observation on v1.14.0; the upstream e2e suite has a Cluster adoption test but none for this Kind, which proves nothing either way) | Author it as an adopt CR and ask the operator at Checkpoint 2. If adoption is confirmed not to work on the installed version, the operator may choose recreate: ACK **creates** it fresh with the same spec (no adoption annotations) and the old association is deleted from AWS. **Do NOT `terraform state rm`** — TF state is left untouched (see below). |
| `aws_iam_role_policy_attachment` | No ACK CRD — merged into Role | ACK auto-discovers attached policies on Role adoption |
| `aws_security_group_rule` | No ACK CRD — merged into SecurityGroup | Include in SG `ingressRules`/`egressRules` |
| `aws_route` | No ACK CRD — merged into RouteTable | Include in RT `routes` |
| `aws_s3_bucket_versioning` | No ACK CRD — merged into Bucket | ACK reads versioning config on Bucket adoption |
| `aws_s3_bucket_policy` | No ACK CRD — merged into Bucket | ACK reads bucket policy on Bucket adoption |
| `random_password` | TF-specific, no AWS resource | Pre-create K8s Secret |
| `null_resource` | TF-specific | K8s Job if needed |

### EKS PodIdentityAssociation — Detailed Explanation

**Status: unverified.** On one cluster running eks-controller v1.14.0, a PodIdentityAssociation
(and, reportedly, Addon, Nodegroup, AccessEntry and FargateProfile) created with
`adoption-policy: adopt` received no status and no events, while the same CR without adoption
annotations reconciled immediately. No upstream issue or changelog confirming or refuting this
was found; the controller may ignore adoption annotations for non-Cluster Kinds depending on its
version. Upstream `test/e2e/resources/` contains `cluster_adoption.yaml` and no adoption fixture
for these Kinds — an absent test is not evidence that adoption is unimplemented.

**How to proceed:**
- Default: author the adopt CR as usual (adoption annotations, `retain`) and raise the installed
  eks-controller version under ⚠️ Needs Attention at Checkpoint 2.
- After applying (operator-run), check whether the CR gets an `ACK.ResourceSynced` condition. If
  it stays without status or events, adoption is not working on that version.

**Recreate strategy (operator decision only, when adoption is confirmed not to work):**
1. In the RGD, do NOT use adoption annotations for this resource — use a plain create spec, and emit it under `create/` (validate-all flags an un-annotated CR under `adopt/` as an error); record the operator's decision in decisions.json
2. Delete the existing association in AWS before applying: `aws eks delete-pod-identity-association --cluster-name <cluster> --association-id <id>`
3. ACK creates a new one with the same spec (same cluster, namespace, SA, role = functionally identical)
4. Inform the user that this resource will be recreated (not adopted) — the old TF-managed one should be cleaned up separately

**Important:** Do NOT recommend modifying Terraform state files (`terraform state rm`). Instead, inform the user that:
- The PodIdentityAssociation will be created fresh instead of adopted (operator's choice)
- The old TF-managed association should be deleted from AWS (via console, CLI, or `terraform destroy` targeting that resource)
- After migration, Terraform will show the resource as "missing" on next plan — this is expected and can be resolved by removing the resource block from `.tf` files

## Adoption-Fields Lookup Variations

**Issue:** Some resources require compound lookup fields (multiple values in the adoption-fields JSON).

**Known compound lookups:**
- `PodIdentityAssociation` → `{"associationID": "...", "clusterName": "..."}`
- `Nodegroup` → `{"nodegroupName": "...", "clusterName": "..."}`
- `Addon` → `{"addonName": "...", "clusterName": "..."}`
- `AccessEntry` → `{"clusterName": "...", "principalARN": "..."}`

**Impact:** If only one field is provided, adoption fails silently or adopts the wrong resource.

## KRO + Adoption Annotations in Templates

**Issue:** When using KRO RGD with CEL expressions inside annotation values (e.g., `adoption-fields`), the JSON must be carefully formatted to avoid CEL parsing conflicts.

**Tested form:** a single-quoted YAML scalar holding the JSON (no escaping needed):
```yaml
annotations:
  services.k8s.aws/adoption-fields: '{"name":"${schema.spec.bucketName}"}'
```

**Alternative:** a block scalar (`|`) for the same JSON:
```yaml
annotations:
  services.k8s.aws/adoption-fields: |
    {"name": "${schema.spec.bucketName}"}
```

A double-quoted single-line value with backslash-escaped inner quotes is a further, untested
alternative (`references/kro/rgd-reference.md` § YAML Quoting Rules, Rule 3).

## Constructs Not Verifiable Offline

These pass validate-all offline but their runtime behaviour was not observed. Whenever you emit
one, list it under decisions.json `needs_attention` and MIGRATION-NOTES §8:
- annotation-based ordering edges (`rekoncile.io/depends-on-<id>: ${<id>.status…}`) — kro
  should treat them like any template reference; not cluster-verified here;
- `includeWhen` combined with ternaries or `?.…orValue()` on resources that other templates
  reference (cascade of excluded/defaulted values);
- the Role ↔ Policy binding variant chosen (`spec.policies` with sibling status, or `policyRefs`);
- any nested shape written from the standard ACK shape without a CRD
  (`references/crd-field-enumeration.md` § Evidence chain, tier 2);
- every row marked untested in `references/kro/creation/hcl-to-rgd.md` § HCL function → CEL;
- a cycle broken with a `schema.spec`-built ARN (`references/kro/rgd-reference.md` § Breaking a
  reference cycle), cross-RGD inputs and the multi-instance `from-tf-address` CEL
  (`references/rgd-contracts.md` §8);
- a `forEach` member selected from a sibling with `.filter(...)[0]` (`references/rgd-contracts.md`
  §8e) — mark it `# VERIFY`;
- a computed ACK `*Ref` `from.name` built from `schema.spec` to break an opaque-ID cycle, and an
  ungated referrer that keeps a ternary reference to an `includeWhen`-gated sibling
  (`references/kro/rgd-reference.md`);
- map-typed tags merged with kro's `.merge()` (`references/kro/creation/hcl-to-rgd.md`).

## KRO Needs Kubernetes RBAC to Manage ACK Resources

**Issue:** KRO creates ACK CRs (Buckets, Roles, Policies, etc.) as part of reconciling a ResourceGraphDefinition. By default, the KRO capability role has no Kubernetes RBAC permissions to access ACK API groups.

**Impact:** RGD instances go to `ERROR` state with:
```
"buckets" is forbidden: User "...-kro-capability/KRO" cannot get resource "buckets"
in API group "s3.services.k8s.aws" in the namespace "default"
```

**Root cause:** Two separate permission layers exist:
- **AWS IAM** — controls what ACK can do in AWS (s3:GetBucket, etc.)
- **Kubernetes RBAC** — controls what KRO can do inside the cluster (create/get/update CRs)

**Solution (pick one):**

1. **EKS Access Entry (recommended for EKS Auto Mode):**
   Add an access entry for the KRO role with `AmazonEKSClusterAdminPolicy`:
   ```python
   # In CDK
   eks.CfnAccessEntry(self, "KroAccessEntry",
       cluster_name=cluster_name,
       principal_arn=kro_role.role_arn,
       type="STANDARD",
       access_policies=[eks.CfnAccessEntry.AccessPolicyProperty(
           access_scope=eks.CfnAccessEntry.AccessScopeProperty(type="cluster"),
           policy_arn="arn:aws:eks::aws:cluster-access-policy/AmazonEKSClusterAdminPolicy",
       )],
   )
   ```

2. **ClusterRole + ClusterRoleBinding (manual/GitOps):**
   ```yaml
   apiVersion: rbac.authorization.k8s.io/v1
   kind: ClusterRole
   metadata:
     name: kro-ack-resource-manager
   rules:
     - apiGroups: ["s3.services.k8s.aws", "iam.services.k8s.aws", "eks.services.k8s.aws"]
       resources: ["*"]
       verbs: ["*"]
   ---
   apiVersion: rbac.authorization.k8s.io/v1
   kind: ClusterRoleBinding
   metadata:
     name: kro-ack-resource-manager-binding
   subjects:
     - kind: User
       name: arn:aws:sts::<account>:assumed-role/<cluster>-kro-capability/KRO
       apiGroup: rbac.authorization.k8s.io
   roleRef:
     kind: ClusterRole
     name: kro-ack-resource-manager
     apiGroup: rbac.authorization.k8s.io
   ```

**Note:** The API groups in the ClusterRole must match the ACK services used in the RGD. Add more as needed.

## Future Extension — Out-of-Scope Migration Paths

The following three migration paths are **out of scope** for the current AWS/ACK-path skill. They are documented here as potential future additions, not as removed capabilities.

### Native-Kubernetes Adoption (Terraform `kubernetes`/`helm` providers)

**Issue:** Terraform manages Kubernetes resources (Deployments, Services, ConfigMaps, etc.) via the `kubernetes` and `helm` providers. Migrating ownership of these resources to a Kubernetes-native controller requires Server-Side Apply (SSA) field-level ownership transfer combined with `terraform state rm` to release Terraform's hold on the resource.

### Helm Chart Conversion

**Issue:** Converting Terraform-managed Helm releases (via the `helm_release` resource) into standalone Helm charts or FluxCD/ArgoCD HelmRelease CRs requires extracting the chart reference and values, then removing the resource from Terraform state so Helm can assume full ownership.

### Kustomize Conversion

**Issue:** Converting Terraform-managed Kubernetes manifests into Kustomize overlays requires transferring field ownership via SSA and removing the resources from Terraform state so Kustomize can manage them directly.

---

### Why These Are Excluded

All three paths rely on a fundamentally different ownership mechanism than the AWS/ACK adoption path:

| Mechanism | AWS/ACK Path (current) | Native-K8s / Helm / Kustomize (future) |
|-----------|------------------------|----------------------------------------|
| Ownership transfer | ACK adoption annotations — controller discovers existing AWS resource by ARN/ID | Server-Side Apply (SSA) — field-level ownership transfer inside the cluster |
| Terraform state handling | **Never modified** — TF state is read-only input | Requires `terraform state rm` to release resources |
| Risk model | Zero-downtime; TF and ACK coexist safely during transition | Modifying TF state is irreversible; mistakes orphan resources |

The AWS-path skill's Key Principle is to **never modify Terraform state**. The native-K8s paths violate this principle because SSA ownership transfer only works if Terraform relinquishes its state tracking of the resource via `terraform state rm`. Mixing the two mechanisms in a single skill would undermine the safety guarantees the adopt-path provides.

### Path Forward

These paths are viable future extensions once:
1. A dedicated skill or skill-mode is created with its own safety model for state modification.
2. Guardrails are established for `terraform state rm` (dry-run validation, rollback plan, state backup).
3. SSA conflict-resolution logic is documented for common Terraform-to-K8s resource mappings.

Until then, users needing native-K8s migration should handle it manually or through a separate workflow.
