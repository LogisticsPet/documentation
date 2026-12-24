# Cleaning up a hung Core destroy

!!! warning "Untested"
    These commands have not been run against a live `core`.

Use this when **Core destroy** cannot finish because a Crossplane provider is unhealthy. Run the commands with your
own admin credentials, after `export AWS_REGION=eu-central-1 AWS_PAGER=""`. Never paste their output into a public
repository or issue.

## What can be left behind

| What | Name |
|---|---|
| IAM roles | `core-cert-manager-irsa`, `core-external-dns-irsa`, `core-loki-irsa` |
| IAM policies | `core-cert-manager-route53`, `core-external-dns`, `core-loki-storage` |
| S3 bucket | `core-loki-storage-<account-id>` |
| Route53 zone | `platform.logisticsonline.nl` |
| Cloudflare `NS` records | `platform`, in the `logisticsonline.nl` zone |
| EC2 | EBS volumes, load balancers, target groups, security groups and network interfaces in the `core` VPC |

The ECR repository `logistics` and the `logistics/*` secrets are kept on purpose. Leftover IAM policies and the
zone also get in the way of the next **Core create**.

## Steps

### 0. Stop and look

Cancel the **Core destroy** run (the job also stops by itself after 60 minutes). The failed or
unfinished step is the one that hung.

`kubectl` needs an access entry. You have one if `logistics/core/admin-user-name` named you at create.
Otherwise add one (the cluster uses access entries); it goes away with the cluster. `ME` is your IAM user or
role ARN, not an assumed-role session ARN.

```bash
aws eks create-access-entry --cluster-name core-eks --principal-arn "$ME"
aws eks associate-access-policy --cluster-name core-eks --principal-arn "$ME" --access-scope type=cluster \
  --policy-arn arn:aws:eks::aws:cluster-access-policy/AmazonEKSClusterAdminPolicy
```

```bash
aws eks update-kubeconfig --name core-eks
kubectl get platforms.platform.logisticsonline.nl -A
kubectl get providers.pkg.crossplane.io
kubectl get pods -n crossplane-system
kubectl get dnszones.platform.logisticsonline.nl -A
kubectl get usages.protection.crossplane.io -A
kubectl get managed -A
kubectl get managed -A -o yaml > ~/core-managed.yaml   # inventory with external names; keep outside the repos
```

**If any `Platform` exists, stop.** This runbook would orphan a whole cluster and its network.

### 1. Repair the provider first

Read the stuck resource first: `kubectl describe` shows its `Synced` condition and events. A `Usage` naming it
means something that uses it still exists: fix that one. Do not set `crossplane.io/paused`, a paused resource
cannot be deleted.

For its provider: `kubectl describe pod -n crossplane-system <pod>` (Pending, OOMKilled,
image pull, credentials), fix, or delete the pod so it restarts. Then run **Core destroy** again; it is safe to
repeat.
Verify: the provider is `Healthy`, and `kubectl get managed -A` shrinks.

If it cannot be repaired, continue. Never delete the Provider. Crossplane's documented way out of a stuck
object is to remove its finalizer, which leaves the cloud resource behind; it is not needed here: deleting the
cluster removes the objects, and with Crossplane gone nothing can re-create what you delete by hand.

### 2. Check that Kubernetes-created resources are gone

Skip if the run reached the step **Delete Crossplane composite resources**; the workflow had already waited for
them.

```bash
kubectl get ingresses,persistentvolumeclaims -A
kubectl get services -A | grep LoadBalancer
kubectl get persistentvolumes
```

Delete what is left, workloads before claims.
Verify: all three are empty, and `aws elbv2 describe-load-balancers` shows none in the `core` VPC.

### 3. Delete the stack

Permanent.

```bash
aws cloudformation delete-stack --stack-name core
aws cloudformation wait stack-delete-complete --stack-name core
```

On `DELETE_FAILED`, find the reason. A `DependencyViolation` usually means a load balancer, network interface or
security group is left in the VPC: delete it, then repeat the two commands above.

```bash
aws cloudformation describe-stack-events --stack-name core \
  --query "StackEvents[?ResourceStatus=='DELETE_FAILED'].[LogicalResourceId,ResourceStatusReason]"
VPC=$(aws ec2 describe-vpcs --filters Name=tag:Name,Values=core-vpc --query 'Vpcs[0].VpcId' --output text)
aws ec2 describe-network-interfaces --include-managed-resources --filters Name=vpc-id,Values=$VPC
aws ec2 describe-security-groups --filters Name=vpc-id,Values=$VPC --query 'SecurityGroups[].[GroupId,GroupName]'
```

CloudFormation can also give up on resources (`delete-stack --retain-resources <logical-id>`, or
`--deletion-mode FORCE_DELETE_STACK`). Avoid both: what they skip keeps existing, unmanaged, and a NAT gateway,
address or cluster keeps costing.
Verify: `describe-stacks --stack-name core` says it does not exist.

### 4. Find the leftovers

Compare with `~/core-managed.yaml`. Run **Core destroy** again: with no stack it only checks for leftovers and lists
them. Or look by hand:

```bash
ACC=$(aws sts get-caller-identity --query Account --output text)
aws iam list-roles --query "Roles[?starts_with(RoleName,'core-')].RoleName"
aws iam list-policies --scope Local --query "Policies[?starts_with(PolicyName,'core-')].PolicyName"
aws s3api head-bucket --bucket "core-loki-storage-$ACC"
aws route53 list-hosted-zones-by-name --dns-name platform.logisticsonline.nl. --query 'HostedZones[].[Id,Name]'
dig NS platform.logisticsonline.nl +trace
aws ec2 describe-instances --include-managed-resources --filters Name=tag:eks:eks-cluster-name,Values=core-eks \
  Name=instance-state-name,Values=pending,running,stopping,stopped \
  --query 'Reservations[].Instances[].[InstanceId,State.Name]'
aws ec2 describe-volumes --include-managed-resources --filters Name=tag:eks:eks-cluster-name,Values=core-eks \
  --query 'Volumes[].VolumeId'
aws elbv2 describe-target-groups --query 'TargetGroups[].[TargetGroupName,VpcId]'
```

Delete only what belongs to `core`, as listed in [What can be left behind](#what-can-be-left-behind). Keep ECR `logistics` and every
`logistics/*` secret.

### 5. Delete, in this order

**a. Cloudflare NS records, before the zone**, as Route53 advises: a delegation to a deleted zone can be
hijacked. In the
dashboard, zone `logisticsonline.nl`, DNS: delete the `NS` records named `platform` (comment
`Crossplane DNSZone platforms/core-zone`). Stale records left here end up mixed with the next create's records.
Verify: `dig NS platform.logisticsonline.nl +trace` shows no delegation (TTL 300).

**b. Route53.** Records first, except the apex `NS` and `SOA`. Check that only one zone has this name.

```bash
D=platform.logisticsonline.nl.
Z=$(aws route53 list-hosted-zones-by-name --dns-name $D --query "HostedZones[?Name=='$D'].Id | [0]" --output text)
aws route53 list-resource-record-sets --hosted-zone-id "$Z" --output json |
  jq --arg d "$D" '{Changes: [.ResourceRecordSets[]
    | select((.Name == $d and (.Type == "NS" or .Type == "SOA")) | not)
    | {Action: "DELETE", ResourceRecordSet: .}]}' > /tmp/records.json
jq . /tmp/records.json     # read it before the next line; skip that line if Changes is empty
aws route53 change-resource-record-sets --hosted-zone-id "$Z" --change-batch file:///tmp/records.json
aws route53 delete-hosted-zone --id "$Z"
```

Verify: `list-hosted-zones-by-name` no longer shows the name.

**c. IAM.** Attachments, then roles, then policies.

```bash
for pair in cert-manager-irsa:cert-manager-route53 external-dns-irsa:external-dns loki-irsa:loki-storage; do
  role=core-${pair%:*}; policy=arn:aws:iam::$ACC:policy/core-${pair#*:}
  aws iam detach-role-policy --role-name "$role" --policy-arn "$policy"
  aws iam delete-role --role-name "$role"
  aws iam delete-policy --policy-arn "$policy"
done
```

A role cannot be deleted with policies attached, inline policies or an instance profile (`core` tool roles have
only the attachment). If `delete-policy` reports `DeleteConflict`, detach it everywhere
(`aws iam list-entities-for-policy`) and delete its non-default versions (`aws iam list-policy-versions`, then
`delete-policy-version`).
Verify: both `list` commands in step 4 return `[]`.

**d. Loki bucket.** Deletes all stored logs. `rb --force` does not delete object versions; the manifest enables
no versioning, so the first command should print nothing. If it prints a status, delete all object versions
and delete markers first.

```bash
aws s3api get-bucket-versioning --bucket "core-loki-storage-$ACC"
aws s3 rb "s3://core-loki-storage-$ACC" --force
```

Verify: `head-bucket` returns 404.

**e. Instances and volumes**, if step 4 listed any. Auto Mode instances are managed instances: you cannot
terminate them yourself. EKS deletes them with the cluster, so wait; if one stays, open an AWS Support case.
Delete volumes once `available`: `aws ec2 delete-volume --volume-id <id>`. **f. Target groups** of the old
`core` VPC: `aws elbv2 delete-target-group --target-group-arn <arn>`.
Verify: **Core destroy** ends with `No leftovers found`, and the step 4 target group list has none of `core`.
