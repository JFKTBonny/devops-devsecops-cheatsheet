# AWS CLI cheatsheet

> `aws` is the command-line interface to every AWS service: the same API calls the console
> makes, scriptable, with JSON in and out. This sheet covers AWS CLI **v2**.

## Mental model

- **`aws <service> <operation> [args]`**: almost every command maps 1:1 to an API call
  (`aws ec2 describe-instances` → `DescribeInstances`). If the API can do it, the CLI can.
  A few services also have friendly high-level commands (`aws s3 cp`, `aws logs tail`,
  `aws eks update-kubeconfig`).
- **Who am I, where am I?** Every call runs as an **identity** (credentials from a
  profile, env vars, SSO or an instance/task role) in a **region**. Most "it's not there"
  surprises are the wrong account or the wrong region: `aws sts get-caller-identity` first.
- **Credential resolution order**: command-line options → environment variables
  (`AWS_ACCESS_KEY_ID`, `AWS_PROFILE`…) → `~/.aws/credentials` → `~/.aws/config` (SSO,
  `role_arn`) → container role (ECS/EKS) → EC2 instance profile. The first one found wins.
- **Filter on the server, shape on the client.** `--filters` (and API params) reduce what
  AWS returns; `--query` (JMESPath) reshapes what came back. `--output` picks the format.
- **Pagination is automatic**: the CLI fetches every page unless you limit it
  (`--max-items`, `--page-size`, `--no-paginate`).

## Install & verify

```bash
# Linux x86_64 (use awscli-exe-linux-aarch64.zip on ARM)
curl -sSLo awscliv2.zip https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip
unzip -q awscliv2.zip && sudo ./aws/install          # add --update to upgrade
aws --version                                        # aws-cli/2.x ...

complete -C aws_completer aws                        # bash completion (add to ~/.bashrc)
aws --cli-auto-prompt                                # interactive command builder
```

Install the **Session Manager plugin** too if you will use `aws ssm start-session` or
`aws ecs execute-command`.

### Configure credentials

```bash
aws configure sso                       # recommended: IAM Identity Center (SSO), short-lived creds
aws sso login --profile dev             # refresh the SSO session
aws login                               # recent v2: log in with your console credentials
aws configure                           # ⚠ static access keys: last resort, for personal sandboxes
aws configure list                      # where each setting is coming from
aws configure list-profiles
aws sts get-caller-identity             # account, ARN, user id: works with no permissions
```

`~/.aws/config` with SSO and an assumed role:
```ini
[sso-session corp]
sso_start_url = https://corp.awsapps.com/start
sso_region = eu-west-1
sso_registration_scopes = sso:account:access

[profile dev]
sso_session = corp
sso_account_id = 111111111111
sso_role_name = DeveloperAccess
region = eu-west-1
output = json

[profile prod-readonly]
source_profile = dev
role_arn = arn:aws:iam::222222222222:role/ReadOnly
region = eu-west-1
```

```bash
export AWS_PROFILE=dev                  # profile for this shell
export AWS_REGION=eu-west-1             # region for this shell
aws s3 ls --profile prod-readonly       # one-off override
eval "$(aws configure export-credentials --profile dev --format env)"   # creds for other tools
```

## Everyday commands

### Global options
| Option | What it does |
|---|---|
| `--profile <name>` / `--region <r>` | Override identity / region for one call |
| `--output json\|yaml\|text\|table` | Output format (`text` is tab-separated, great for `xargs`) |
| `--query '<jmespath>'` | Select and reshape the response client-side |
| `--filters Name=<k>,Values=<v1>,<v2>` | Server-side filter (EC2-style APIs) |
| `--max-items <n>` / `--starting-token <t>` | Limit results / resume pagination |
| `--no-cli-pager` (or `AWS_PAGER=""`) | Don't open `less`: essential in scripts |
| `--dry-run` | Check permissions without acting (EC2 and some others) |
| `--generate-cli-skeleton` / `--cli-input-json file://in.json` | Template / feed params as JSON |
| `--debug` | Full HTTP request/response and credential lookup |
| `aws <service> help` / `aws <service> <op> help` | Built-in docs, with examples |

### Identity, accounts & regions
| Command | What it does |
|---|---|
| `aws sts get-caller-identity` | Who am I (account, role ARN) |
| `aws sts assume-role --role-arn <arn> --role-session-name me` | Temporary creds for another role |
| `aws sts decode-authorization-message --encoded-message <msg>` | Explain an encoded "access denied" |
| `aws ec2 describe-regions --query 'Regions[].RegionName' --output text` | List enabled regions |
| `aws organizations list-accounts --query 'Accounts[].[Id,Name,Status]' --output table` | Accounts in the org |

### IAM
| Command | What it does |
|---|---|
| `aws iam list-roles --query 'Roles[].RoleName'` | List roles |
| `aws iam get-role --role-name <r>` | Role detail + trust policy |
| `aws iam list-attached-role-policies --role-name <r>` | Managed policies on a role |
| `aws iam list-role-policies --role-name <r>` | Inline policies on a role |
| `aws iam create-role --role-name <r> --assume-role-policy-document file://trust.json` | Create a role |
| `aws iam attach-role-policy --role-name <r> --policy-arn <arn>` | Attach a managed policy |
| `aws iam create-policy --policy-name <p> --policy-document file://policy.json` | Create a managed policy |
| `aws iam simulate-principal-policy --policy-source-arn <arn> --action-names s3:GetObject --resource-arns <arn>` | Would this be allowed? |
| `aws iam list-access-keys --user-name <u>` | A user's access keys |
| `aws iam generate-credential-report && aws iam get-credential-report` | Account-wide user/key/MFA report (CSV, base64) |
| `aws accessanalyzer validate-policy --policy-type IDENTITY_POLICY --policy-document file://p.json` | Lint a policy |

### EC2 & networking
| Command | What it does |
|---|---|
| `aws ec2 describe-instances --filters Name=instance-state-name,Values=running` | Running instances |
| `aws ec2 run-instances --image-id <ami> --instance-type t3.micro --subnet-id <s> --security-group-ids <sg> --iam-instance-profile Name=<p> --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=web}]'` | Launch an instance |
| `aws ec2 start-instances` / `stop-instances --instance-ids <id>` | Start / stop |
| `aws ec2 terminate-instances --instance-ids <id>` | **⚠** Delete an instance |
| `aws ec2 wait instance-running --instance-ids <id>` | Block until the state is reached |
| `aws ec2 get-console-output --instance-id <id> --latest --output text` | Boot log (instance won't come up) |
| `aws ssm start-session --target <id>` | Shell on an instance, no SSH or open port needed |
| `aws ec2-instance-connect ssh --instance-id <id>` | SSH using EC2 Instance Connect |
| `aws ec2 describe-vpcs` / `describe-subnets --filters Name=vpc-id,Values=<vpc>` | Network layout |
| `aws ec2 describe-security-groups --group-ids <sg>` | Rules of a security group |
| `aws ec2 authorize-security-group-ingress --group-id <sg> --protocol tcp --port 443 --cidr 10.0.0.0/16` | Open a port |
| `aws ec2 revoke-security-group-ingress --group-id <sg> --protocol tcp --port 22 --cidr 0.0.0.0/0` | Close a port |
| `aws ec2 describe-images --owners amazon --filters 'Name=name,Values=al2023-ami-*-x86_64'` | Find AMIs |
| `aws ssm get-parameter --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 --query Parameter.Value --output text` | Latest Amazon Linux AMI ID |
| `aws ec2 create-snapshot --volume-id <vol> --description "pre-upgrade"` | Snapshot an EBS volume |

### S3
| Command | What it does |
|---|---|
| `aws s3 ls` / `aws s3 ls s3://<bucket>/prefix/ --recursive --human-readable --summarize` | List buckets / objects |
| `aws s3 mb s3://<bucket>` | Create a bucket |
| `aws s3 cp file.txt s3://<bucket>/path/` | Upload (`--recursive` for directories) |
| `aws s3 cp s3://<bucket>/path/file.txt -` | Stream an object to stdout |
| `aws s3 sync ./dist s3://<bucket>/ --delete` | **⚠** Mirror a directory (removes extra remote files) |
| `aws s3 sync ... --dryrun` | Show what sync would do |
| `aws s3 mv` / `aws s3 rm s3://<bucket>/path --recursive` | **⚠** Move / delete objects |
| `aws s3 rb s3://<bucket> --force` | **⚠** Empty and delete a bucket (not old versions) |
| `aws s3 presign s3://<bucket>/file --expires-in 3600` | Temporary download URL |
| `aws s3api get-bucket-policy --bucket <b>` | Bucket policy |
| `aws s3api put-public-access-block --bucket <b> --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true` | Block all public access |
| `aws s3api put-bucket-versioning --bucket <b> --versioning-configuration Status=Enabled` | Enable versioning |
| `aws s3api list-object-versions --bucket <b> --prefix <p>` | Find old versions / delete markers |

### Containers: ECR, ECS, EKS
| Command | What it does |
|---|---|
| `aws ecr get-login-password \| docker login --username AWS --password-stdin <acct>.dkr.ecr.<region>.amazonaws.com` | Log Docker in to ECR |
| `aws ecr create-repository --repository-name <r> --image-scanning-configuration scanOnPush=true --image-tag-mutability IMMUTABLE` | Create a hardened repo |
| `aws ecr describe-images --repository-name <r> --query 'sort_by(imageDetails,&imagePushedAt)[-5:].imageTags'` | Latest 5 image tags |
| `aws ecr describe-image-scan-findings --repository-name <r> --image-id imageTag=<t>` | Scan results |
| `aws eks update-kubeconfig --name <cluster> --region <r> --alias <ctx>` | Add the cluster to `~/.kube/config` |
| `aws eks list-clusters` / `describe-cluster --name <c>` | Clusters / version, endpoint, status |
| `aws ecs list-services --cluster <c>` | Services in a cluster |
| `aws ecs update-service --cluster <c> --service <s> --force-new-deployment` | Restart tasks (pull image again) |
| `aws ecs wait services-stable --cluster <c> --services <s>` | Wait for a rollout to finish |
| `aws ecs execute-command --cluster <c> --task <t> --container <name> --interactive --command /bin/sh` | Shell into a running task |

### Serverless, logs & config
| Command | What it does |
|---|---|
| `aws lambda list-functions --query 'Functions[].[FunctionName,Runtime]' --output table` | Functions + runtimes |
| `aws lambda invoke --function-name <f> --payload '{"k":"v"}' --cli-binary-format raw-in-base64-out out.json` | Invoke synchronously |
| `aws lambda update-function-code --function-name <f> --zip-file fileb://fn.zip` | Deploy new code |
| `aws logs tail /aws/lambda/<f> --follow --since 1h --filter-pattern ERROR` | Live-tail logs |
| `aws logs describe-log-groups --query 'logGroups[?!retentionInDays].logGroupName'` | Log groups that keep data forever |
| `aws logs put-retention-policy --log-group-name <g> --retention-in-days 30` | Set retention |
| `aws ssm get-parameter --name /app/prod/db_url --with-decryption --query Parameter.Value --output text` | Read a parameter |
| `aws ssm get-parameters-by-path --path /app/prod --recursive --with-decryption` | Read a whole tree |
| `aws ssm put-parameter --name /app/prod/key --type SecureString --value '<v>' --overwrite` | Write a secret parameter |
| `aws secretsmanager get-secret-value --secret-id <id> --query SecretString --output text` | Read a secret |
| `aws secretsmanager rotate-secret --secret-id <id>` | Trigger rotation |
| `aws cloudwatch describe-alarms --state-value ALARM` | Alarms currently firing |

### Infrastructure: CloudFormation, RDS, Route 53, cost
| Command | What it does |
|---|---|
| `aws cloudformation deploy --template-file t.yaml --stack-name <s> --parameter-overrides Env=prod --capabilities CAPABILITY_NAMED_IAM` | Create or update a stack |
| `aws cloudformation describe-stack-events --stack-name <s> --max-items 20` | Why did it fail/roll back |
| `aws cloudformation delete-stack --stack-name <s>` | **⚠** Delete a stack and its resources |
| `aws rds describe-db-instances --query 'DBInstances[].[DBInstanceIdentifier,DBInstanceStatus,Engine,EngineVersion]' --output table` | Databases |
| `aws rds create-db-snapshot --db-instance-identifier <db> --db-snapshot-identifier <db>-$(date +%F)` | Manual snapshot |
| `aws route53 list-hosted-zones` / `list-resource-record-sets --hosted-zone-id <z>` | DNS zones / records |
| `aws elbv2 describe-target-health --target-group-arn <arn>` | Why targets are unhealthy |
| `aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=DeleteBucket` | Who did what (last 90 days) |
| `aws ce get-cost-and-usage --time-period Start=2026-12-01,End=2026-12-16 --granularity MONTHLY --metrics UnblendedCost --group-by Type=DIMENSION,Key=SERVICE` | Spend by service |

## Recipes

**`--query` patterns you will reuse (JMESPath)**
```bash
# Flatten instances: id, type, private IP, Name tag
aws ec2 describe-instances \
  --query 'Reservations[].Instances[].[InstanceId,InstanceType,PrivateIpAddress,Tags[?Key==`Name`]|[0].Value]' \
  --output table

# Filter client-side and pick one value
aws ec2 describe-vpcs --query 'Vpcs[?IsDefault].VpcId' --output text

# Rename fields into objects
aws lambda list-functions --query 'Functions[].{name:FunctionName,mem:MemorySize}'

# Sort, take the newest
aws ec2 describe-images --owners self --query 'sort_by(Images,&CreationDate)[-1].ImageId' --output text
```

**Act on many resources with `text` output + `xargs`**
```bash
# Stop every running instance tagged env=dev
aws ec2 describe-instances \
  --filters Name=tag:env,Values=dev Name=instance-state-name,Values=running \
  --query 'Reservations[].Instances[].InstanceId' --output text \
| xargs -r aws ec2 stop-instances --instance-ids
```

**Run a command across every region**
```bash
for r in $(aws ec2 describe-regions --query 'Regions[].RegionName' --output text); do
  echo "== $r"
  aws ec2 describe-instances --region "$r" \
    --query 'Reservations[].Instances[].[InstanceId,State.Name]' --output text
done
```

**Assume a role in a script**
```bash
read -r AK SK ST < <(aws sts assume-role \
  --role-arn arn:aws:iam::222222222222:role/Deployer --role-session-name ci-$$ \
  --query 'Credentials.[AccessKeyId,SecretAccessKey,SessionToken]' --output text)
export AWS_ACCESS_KEY_ID=$AK AWS_SECRET_ACCESS_KEY=$SK AWS_SESSION_TOKEN=$ST
aws sts get-caller-identity
```
(With a `role_arn` profile in `~/.aws/config`, `--profile` does this for you and refreshes it.)

**Create a private, encrypted, versioned bucket**
```bash
B=org-app-artifacts-$(aws sts get-caller-identity --query Account --output text)
aws s3api create-bucket --bucket "$B" --region eu-west-1 \
  --create-bucket-configuration LocationConstraint=eu-west-1   # omit in us-east-1
aws s3api put-public-access-block --bucket "$B" --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
aws s3api put-bucket-versioning --bucket "$B" --versioning-configuration Status=Enabled
aws s3api put-bucket-encryption --bucket "$B" --server-side-encryption-configuration \
  '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"aws:kms"},"BucketKeyEnabled":true}]}'
```

**Push an image to ECR and roll out on ECS**
```bash
ACCT=$(aws sts get-caller-identity --query Account --output text); REG=eu-west-1
REPO=$ACCT.dkr.ecr.$REG.amazonaws.com/shop-api
aws ecr get-login-password --region $REG | docker login --username AWS --password-stdin "${REPO%%/*}"
docker build -t "$REPO:$GIT_SHA" . && docker push "$REPO:$GIT_SHA"
aws ecs update-service --cluster prod --service shop-api --force-new-deployment
aws ecs wait services-stable --cluster prod --services shop-api
```

**CloudWatch Logs Insights from the shell**
```bash
QID=$(aws logs start-query --log-group-name /aws/lambda/checkout \
  --start-time $(date -d '-1 hour' +%s) --end-time $(date +%s) \
  --query-string 'fields @timestamp, @message | filter @message like /ERROR/ | sort @timestamp desc | limit 20' \
  --query queryId --output text)
sleep 5; aws logs get-query-results --query-id "$QID"
```

**Quick hygiene audit**
```bash
# Security groups open to the world
aws ec2 describe-security-groups \
  --query "SecurityGroups[?IpPermissions[?IpRanges[?CidrIp=='0.0.0.0/0']]].[GroupId,GroupName]" --output table
# Unattached EBS volumes (you pay for them)
aws ec2 describe-volumes --filters Name=status,Values=available \
  --query 'Volumes[].[VolumeId,Size,CreateTime]' --output table
# Unassociated Elastic IPs (also billed)
aws ec2 describe-addresses --query 'Addresses[?!AssociationId].PublicIp' --output text
# Access keys older than you'd like
aws iam list-users --query 'Users[].UserName' --output text | tr '\t' '\n' | \
  xargs -I{} aws iam list-access-keys --user-name {} \
  --query 'AccessKeyMetadata[].[UserName,AccessKeyId,Status,CreateDate]' --output text
```

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Unable to locate credentials` | No profile/env vars/role found | `aws configure list`; set `AWS_PROFILE`; `aws sso login` |
| `The SSO session ... has expired` / `Token has expired` | SSO token is short-lived | `aws sso login --profile <p>` |
| `ExpiredToken` / `RequestExpired` | Old session creds, or clock skew | Re-assume the role; sync the clock (`timedatectl`) |
| `AccessDenied` / `UnauthorizedOperation` | Missing permission, SCP, permission boundary or resource policy | `get-caller-identity`; `decode-authorization-message`; check CloudTrail for the denied call |
| Resource "doesn't exist" but it's in the console | Wrong region or account | `aws configure get region`; `--region`; `get-caller-identity` |
| `You must specify a region` | No default region set | `aws configure set region eu-west-1` or `AWS_REGION` |
| Output opens in `less` and the script hangs | v2 pager | `--no-cli-pager` or `export AWS_PAGER=""` |
| `Invalid base64` on Lambda invoke | v2 expects base64 blobs by default | `--cli-binary-format raw-in-base64-out` |
| `ThrottlingException` / `Rate exceeded` | Too many calls in a loop | Set `retry_mode = adaptive`, `max_attempts = 10` in the profile; add sleeps |
| `InvalidClientTokenId` | Key deleted/inactive, or region not enabled | Check the key in IAM; enable the opt-in region |
| Need to see what's actually happening | — | `--debug 2>&1 \| less` (shows credential source and HTTP calls) |

## Security & best practices

- **No long-lived access keys on laptops or in CI.** People use IAM Identity Center (SSO);
  CI uses **OIDC federation** (GitHub Actions, GitLab) to assume a role; workloads use
  instance profiles, ECS task roles or EKS Pod Identity / IRSA.
- **Least privilege, separate roles**: read-only by default, a distinct role to deploy, and
  an even more restricted, audited path to production. Validate policies with Access Analyzer.
- **MFA on anything human**, and `aws:MultiFactorAuthPresent` conditions on sensitive roles.
- **Never put secrets on the command line** (`--secret-string ...`, `--value ...`): it lands
  in shell history and process lists. Read from a file (`file://secret.json`) or stdin, and
  prefer generating secrets inside AWS.
- **Treat `~/.aws/` as sensitive**: `chmod 600`, never commit it, run Gitleaks against keys
  (`AKIA...`) leaking into repos.
- **Use `--dry-run`, `--dryrun` (s3 sync) and `wait`** in automation; confirm the identity
  and region at the start of every destructive script:
  `aws sts get-caller-identity --query Account --output text | grep -qx 222222222222 || exit 1`.
- **Turn on and keep the audit trail**: CloudTrail in every region, GuardDuty, Security Hub,
  Config. The CLI is how most incidents are investigated (`cloudtrail lookup-events`).
- **Tag everything** (`owner`, `env`, `cost-center`) so `--filters Name=tag:...` scripts and
  cost reports work.

## Gotchas

- `file://` reads a file as text, `fileb://` as raw bytes: zip files, certificates and
  binary payloads need `fileb://`.
- `describe-instances` nests instances in `Reservations[].Instances[]`: forgetting the outer
  level gives empty results.
- `--query` runs **after** all pages are downloaded; on huge accounts use `--filters` (or
  `--page-size`) to cut the data at the source.
- `text` output is tab-separated and splits lists across lines unpredictably for nested
  data: use it only for flat values you pipe into `xargs`/`read`.
- `aws s3 sync` never deletes without `--delete`, and decides by size + timestamp, not
  content: files of the same size touched earlier can be skipped.
- `aws s3 rb --force` and `s3 rm --recursive` don't remove old **versions** or delete
  markers in versioned buckets; the bucket stays non-empty.
- `create-bucket` outside `us-east-1` needs `LocationConstraint`; inside `us-east-1` it must
  be omitted.
- IAM is global but IAM **changes are eventually consistent**: a new role may fail to be
  assumed for a few seconds. Add a short retry.
- `AWS_ACCESS_KEY_ID` in the environment beats `AWS_PROFILE`: a leftover export from an
  earlier `assume-role` silently sends calls to the wrong account. Only an explicit
  `--profile` on the command line wins over it. When in doubt: `aws configure list`.
- `aws configure` writes plain-text keys to `~/.aws/credentials`.
