# ACK Controller Permissions — Migration Guidance

## Overview

ACK controllers run with an IAM role (the "ACK capability role") that needs permissions for each AWS service it manages. The skill cannot modify this role — it lives outside the migration scope (typically provisioned via CDK, Terraform, or console).

**The skill's job:** Alert users in MIGRATION-NOTES.md about which permissions the ACK capability role needs for the specific resources being adopted, so they can verify/add them before applying.

## Minimum Permissions by Service (for Adoption)

When adopting existing resources, ACK needs **read** access to describe the resource and sync its state. For ongoing management after adoption, it also needs **write** access.

### S3
- **Adoption (read):** `s3:GetBucket*`, `s3:ListBucket`
- **Management (write):** `s3:CreateBucket`, `s3:DeleteBucket`, `s3:PutBucket*`
- **Common managed policy:** `AmazonS3FullAccess`

### IAM
- **Adoption (read):** `iam:GetRole`, `iam:GetPolicy`, `iam:GetPolicyVersion`, `iam:ListRoleTags`, `iam:ListAttachedRolePolicies`, `iam:ListRolePolicies`, `iam:ListPolicyTags`, `iam:ListPolicyVersions`
- **Management (write):** `iam:CreateRole`, `iam:UpdateRole`, `iam:DeleteRole`, `iam:AttachRolePolicy`, `iam:DetachRolePolicy`, `iam:CreatePolicy`, `iam:DeletePolicy`, `iam:CreatePolicyVersion`, `iam:TagRole`, `iam:TagPolicy`
- **Common managed policy:** `IAMFullAccess`

### EKS (PodIdentityAssociation, Addon, Nodegroup, AccessEntry)
- **Adoption (read):** `eks:DescribePodIdentityAssociation`, `eks:ListPodIdentityAssociations`, `eks:DescribeAddon`, `eks:DescribeNodegroup`, `eks:DescribeAccessEntry`, `eks:ListTagsForResource`
- **Management (write):** `eks:CreatePodIdentityAssociation`, `eks:UpdatePodIdentityAssociation`, `eks:DeletePodIdentityAssociation`, `eks:CreateAddon`, `eks:UpdateAddon`, `eks:DeleteAddon`
- **Common managed policy:** None covers all EKS actions — requires custom policy for self-managed deployments
- **ℹ️ Note:** No AWS managed policy includes `eks:DescribePodIdentityAssociation`. For **self-managed ACK controllers**, likely user will have to add it explicitly to the controller's IAM role.

### EC2 (VPC, Subnet, SecurityGroup, etc.)
- **Adoption (read):** `ec2:DescribeVpcs`, `ec2:DescribeSubnets`, `ec2:DescribeSecurityGroups`, `ec2:DescribeRouteTables`, `ec2:DescribeInternetGateways`, `ec2:DescribeNatGateways`, `ec2:DescribeTags`
- **Management (write):** `ec2:Create*`, `ec2:Delete*`, `ec2:Modify*`, `ec2:AuthorizeSecurityGroup*`, `ec2:RevokeSecurityGroup*`
- **Common managed policy:** `AmazonEC2FullAccess`

### RDS
- **Adoption (read):** `rds:DescribeDBInstances`, `rds:DescribeDBClusters`, `rds:DescribeDBSubnetGroups`, `rds:ListTagsForResource`
- **Management (write):** `rds:CreateDBInstance`, `rds:ModifyDBInstance`, `rds:DeleteDBInstance`, `rds:CreateDBCluster`, `rds:ModifyDBCluster`, `rds:DeleteDBCluster`
- **Common managed policy:** `AmazonRDSFullAccess`

### DynamoDB
- **Adoption (read):** `dynamodb:DescribeTable`, `dynamodb:ListTagsOfResource`, `dynamodb:DescribeContinuousBackups`, `dynamodb:DescribeTimeToLive`
- **Management (write):** `dynamodb:CreateTable`, `dynamodb:UpdateTable`, `dynamodb:DeleteTable`, `dynamodb:TagResource`
- **Common managed policy:** `AmazonDynamoDBFullAccess`

### SQS
- **Adoption (read):** `sqs:GetQueueAttributes`, `sqs:GetQueueUrl`, `sqs:ListQueueTags`
- **Management (write):** `sqs:CreateQueue`, `sqs:DeleteQueue`, `sqs:SetQueueAttributes`, `sqs:TagQueue`
- **Common managed policy:** `AmazonSQSFullAccess`

### SNS
- **Adoption (read):** `sns:GetTopicAttributes`, `sns:ListTagsForResource`
- **Management (write):** `sns:CreateTopic`, `sns:DeleteTopic`, `sns:SetTopicAttributes`, `sns:TagResource`
- **Common managed policy:** `AmazonSNSFullAccess`

### Lambda
- **Adoption (read):** `lambda:GetFunction`, `lambda:ListTags`, `lambda:GetFunctionCodeSigningConfig`
- **Management (write):** `lambda:CreateFunction`, `lambda:UpdateFunctionCode`, `lambda:UpdateFunctionConfiguration`, `lambda:DeleteFunction`, `lambda:TagResource`
- **Common managed policy:** `AWSLambda_FullAccess`

### Secrets Manager
- **Adoption (read):** `secretsmanager:DescribeSecret`, `secretsmanager:ListSecrets`
- **Management (write):** `secretsmanager:CreateSecret`, `secretsmanager:UpdateSecret`, `secretsmanager:DeleteSecret`, `secretsmanager:TagResource`, `secretsmanager:UntagResource`
- **Secret value (only if the CR manages the value):** `secretsmanager:GetSecretValue`, `secretsmanager:PutSecretValue`
- **Common managed policy:** `SecretsManagerReadWrite` — its policy document grants `secretsmanager:*`, so it covers every action above. If the secret is encrypted with a customer-managed KMS key, the key's permissions are separate — **verify** them and say so in MIGRATION-NOTES §4.

### ECR
- **Adoption (read):** `ecr:DescribeRepositories`, `ecr:ListTagsForResource`
- **Management (write):** `ecr:CreateRepository`, `ecr:DeleteRepository`, `ecr:PutLifecyclePolicy`, `ecr:TagResource`
- **Common managed policy:** `AmazonECRFullAccess`

### KMS (Key, Alias)
- **Adoption (read):** `kms:DescribeKey`, `kms:GetKeyPolicy`, `kms:GetKeyRotationStatus`, `kms:ListResourceTags`, `kms:ListAliases`
- **Management (write):** `kms:CreateKey`, `kms:ScheduleKeyDeletion`, `kms:PutKeyPolicy`, `kms:EnableKeyRotation`, `kms:CreateAlias`, `kms:UpdateAlias`, `kms:DeleteAlias`, `kms:TagResource`, `kms:UntagResource`
- **Common managed policy:** none listed here — **verify** which managed policy (if any) the operator uses; key policies can also deny the controller role.

### ACM (Certificate)
- **Adoption (read):** `acm:DescribeCertificate`, `acm:ListTagsForCertificate`
- **Management (write):** `acm:RequestCertificate`, `acm:DeleteCertificate`, `acm:AddTagsToCertificate`, `acm:RemoveTagsFromCertificate`
- **Common managed policy:** `AWSCertificateManagerFullAccess` (**verify** coverage). DNS validation records are separate resources (Route53).

### CloudFront (Distribution, OriginAccessControl, CachePolicy, Function)
- **Adoption (read):** `cloudfront:GetDistribution`, `cloudfront:GetDistributionConfig`, `cloudfront:GetOriginAccessControl`, `cloudfront:GetCachePolicy`, `cloudfront:DescribeFunction`, `cloudfront:ListTagsForResource`
- **Management (write):** `cloudfront:CreateDistribution`, `cloudfront:UpdateDistribution`, `cloudfront:DeleteDistribution`, `cloudfront:CreateOriginAccessControl`, `cloudfront:UpdateOriginAccessControl`, `cloudfront:DeleteOriginAccessControl`, `cloudfront:TagResource`
- **Common managed policy:** `CloudFrontFullAccess` (**verify** coverage).

The KMS, ACM and CloudFront action lists are the service API action names for the operations
these Kinds need; they are not read from the controllers' recommended policies — mark them
"verify" in MIGRATION-NOTES §4.

### Services not listed here
For any service without a section above, write `no reference data — verify the controller's
recommended IAM policy` in MIGRATION-NOTES §4. Never guess action names.

## For MIGRATION-NOTES.md Generation

The skill should include a section like:

```markdown
## ACK Capability Role — Required Permissions

The ACK capability role needs permissions for the following services
used in this migration:

| Service | Actions Needed | Covered by Managed Policy |
|---------|---------------|--------------------------|
| S3      | GetBucket*, ListBucket | AmazonS3FullAccess ✅ |
| IAM     | GetRole, GetPolicy, ... | IAMFullAccess ✅ |
| EKS     | DescribePodIdentityAssociation | ⚠️ No managed policy (self-managed only) |

> **ℹ️ Note (self-managed deployments only):** If running self-managed ACK controllers,
> ensure the controller IAM role includes the EKS permissions above.


**How to diagnose missing permissions after applying:**
    kubectl describe <kind> <name> | grep -A3 "ACK.Recoverable"
Look for `AccessDeniedException` — it names the exact missing action.
```

## KRO Kubernetes RBAC (separate layer from IAM)

KRO creates the ACK CRs while reconciling an RGD, so the KRO controller identity needs
Kubernetes RBAC (get/list/watch/create/update/patch/delete) on every ACK API group the RGD uses
(`rds.services.k8s.aws`, `iam.services.k8s.aws`, …). Without it reconciliation fails before any
AWS call, e.g. `"buckets" is forbidden: User "...-kro-capability/KRO" cannot get resource
"buckets" in API group "s3.services.k8s.aws"`. Remedy: an EKS access entry for the KRO role, or
a scoped ClusterRole + ClusterRoleBinding (example in `references/known-limitations.md`). On EKS
managed capabilities this is normally provisioned for you; include it in MIGRATION-NOTES §5 as
an informational note.

**Rules:**
1. List only the services involved in this specific migration
2. Note services where no managed policy covers the needed actions — as informational, relevant specially for self-managed ACK deployments. 
3. Do NOT generate IAM policy JSON — the user manages their role externally
4. Include the diagnosis command for post-apply troubleshooting
5. A service with no section in this file is reported as "no reference data", not guessed
