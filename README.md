# Amazon Connect Observability Monitoring

Companion AWS CloudFormation template for the AWS blog post
"Observability best practices for Amazon Connect."

This template attaches a tiered Amazon CloudWatch alarm set, a composite
"contact center under stress" alarm, an encrypted Amazon SNS notification topic,
and an operations dashboard to an **existing** Amazon Connect instance. It creates no
Connect instance and no sample data, so it is safe to run against a live
instance.

## What it deploys

- Six CloudWatch alarms:
  - `ContactFlowErrors` across all flows (Tier 1, page)
  - `ContactFlowFatalErrors` across all flows (Tier 1, page)
  - `ThrottledCalls` (Tier 1, page)
  - `CallsBreachingConcurrencyQuota` (Tier 1, page)
  - `ConcurrentCallsPercentage` / high concurrency (Tier 1, page)
  - `CallRecordingUploadError` (Tier 2, warn)
- One composite "contact center under stress" alarm (high concurrency AND throttled calls)
- One Amazon SNS topic with an email subscription, encrypted with a customer
  managed AWS KMS key (with automatic key rotation) whose key policy lets
  CloudWatch alarms in your account publish to it. CloudWatch alarms can't
  publish to a topic encrypted with the AWS managed `alias/aws/sns` key, which
  is why the template creates its own key.
- One CloudWatch operations dashboard

Amazon Connect publishes flow metrics per flow (`InstanceId`, `MetricGroup`,
`ContactFlowName`). The two flow alarms use CloudWatch Metrics Insights queries
that sum across every flow in the instance, so flows you add later are covered
without editing the alarms.

These alarms are a starting point, not a complete monitoring setup. As your
contact center grows, extend them to per-queue (`QueueSize`,
`LongestQueueWaitTime`), per-flow, and voice-quality metrics.

## Prerequisites

- An existing Amazon Connect instance (you supply its instance ID)
- Permissions to create CloudWatch, SNS, AWS KMS, and CloudFormation resources
  in the Region where your Connect instance runs
- Call or chat traffic on the instance. Connect publishes most metrics only when
  there is activity, so an idle instance shows no data.

## Deploy

Deploy in the same Region as your Connect instance:

```bash
aws cloudformation deploy \
  --template-file connect-observability-monitoring.yaml \
  --stack-name connect-observability \
  --parameter-overrides \
      InstanceId=<your-connect-instance-id> \
      NotificationEmail=<you@example.com>
```

After deployment, confirm the subscription email that AWS sends to
`NotificationEmail`. Alarms will not notify until the subscription is confirmed.

## Verify the alarms see your metrics

Alarms use `TreatMissingData: notBreaching`, so an alarm whose dimensions do not
match a published metric sits in `OK` and never fires. After your instance has
had some traffic, confirm the metrics exist:

```bash
aws cloudwatch list-metrics --namespace AWS/Connect \
  --dimensions Name=InstanceId,Value=<your-connect-instance-id>
```

## Parameters

| Parameter | Description | Default |
| --- | --- | --- |
| `InstanceId` | Your existing Amazon Connect instance ID (36-character GUID) | — |
| `NotificationEmail` | Email address subscribed to the alarm topic | — |
| `HighConcurrencyThreshold` | `ConcurrentCallsPercentage` threshold as a decimal (`0.9` = 90%). The voice metric is published as 0–1; chat, task, and email percentage metrics use 0–100. | `0.9` |
| `ContactFlowErrorsThreshold` | Flow error-branch executions across all flows in 5 minutes that trigger the flow-errors alarm | `5` |

## Clean up

Deleting the stack removes everything it created (the six alarms, the composite
alarm, the SNS topic, the KMS key alias, and the dashboard). The KMS key is
scheduled for deletion and is deleted after a 7-day waiting period, which AWS KMS
requires. Your Connect instance is not modified.

```bash
aws cloudformation delete-stack --stack-name connect-observability
aws cloudformation wait stack-delete-complete --stack-name connect-observability
```

## Security

This template creates no IAM roles or policies and takes no credentials. It
reads the `AWS/Connect` metrics your instance already publishes and sends alarm
notifications to the email you provide. Notifications are encrypted at rest
with a customer managed KMS key. The key policy grants your account
administrative access and grants `cloudwatch.amazonaws.com` only `kms:Decrypt`
and `kms:GenerateDataKey*`, restricted to your account with `aws:SourceAccount`.

## Cost

The alarms and dashboard follow standard
[CloudWatch pricing](https://aws.amazon.com/cloudwatch/pricing/). The customer
managed KMS key costs $1 per month, and each of its first two automatic yearly
rotations adds $1 per month (capped after the second rotation), plus request
charges. See [AWS KMS pricing](https://aws.amazon.com/kms/pricing/).

See [CONTRIBUTING](CONTRIBUTING.md#security-issue-notifications) and
[SECURITY](SECURITY.md) for how to report a security issue.

## Disclaimer

This is sample code, for non-production usage. You should work with your
security and legal teams to meet your organizational security, regulatory, and
compliance requirements before deployment.

## License

This library is licensed under the MIT-0 License. See the [LICENSE](LICENSE) file.
