# AWSGoat: module 1

[AWSGoat](https://github.com/ine-labs/AWSGoat) by INE: a damn vulnerable AWS infrastructure. This
repository runs its module 1 in your own AWS account: [`cloud/`](cloud) is AWSGoat's Terraform
module for it, unchanged, with the Cyber CTF launcher's lab file [`cloud/lab.yml`](cloud/lab.yml)
beside it. The rest of AWSGoat (its attack and defence manuals, policy and licence) sits unchanged
in [`app/`](app).

| Cloud services | What |
| --- | --- |
| API Gateway, Lambda, DynamoDB, S3 | The serverless blog application and its data |
| EC2, VPC | A t3.micro instance with an instance profile |
| IAM | Roles and policies with privilege escalation paths |

It always runs in `us-east-1` (upstream's provider sets the region), whatever the account's
default region.

## Cost

About **$0.02 an hour** while it runs: the t3.micro instance and its public IPv4 address
(about $0.015), and the two DynamoDB tables' provisioned capacity (about $0.003). API Gateway,
Lambda and S3 are billed per request and stay in cents for a session. A t3.micro is Free Tier
eligible, so an account on the AWS Free plan can run it.

## Run it

From the Cyber CTF launcher: start it on an AWS account; Stop (or the account's auto-stop)
destroys it.

By hand, with Terraform, the AWS CLI signed in to an account you use for nothing else, and
`python3` with `boto3` (upstream's deploy steps seed DynamoDB with it, and call GNU `sed -i`: run
it on Linux, or on macOS with GNU sed first in your `PATH`):

```bash
terraform -chdir=cloud init
terraform -chdir=cloud apply      # about 2 minutes; prints app_url, the blog
terraform -chdir=cloud destroy
```

Upstream's deploy steps write into `cloud/` while they run: they fill placeholders (bucket name,
API URL, EC2 address) in files under `cloud/resources/` and put Lambda archives in
`cloud/resources/lambda/out/`. `git checkout -- cloud && git clean -fd cloud` restores the
pristine copy.

## Cleanup

A destroy (the launcher's Stop) removes everything Terraform created. Two things AWS made itself
remain afterwards, and cost nothing until they hold logs:

- the Lambda functions' log groups `/aws/lambda/blog-application` and
  `/aws/lambda/blog-application-data`: delete them with
  `aws logs delete-log-group --region us-east-1 --log-group-name <name>`.

Lab guide: [`app/attack-manuals/module-1/`](app/attack-manuals/module-1).

Upstream version and commit: [UPSTREAM.md](UPSTREAM.md).

## Licence

MIT, as AWSGoat ([LICENSE](LICENSE), [app/LICENSE](app/LICENSE)). This lab is deliberately
vulnerable: deploy it only in an account you use for nothing else, and destroy it when you are
done.
