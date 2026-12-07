# Serverless, application integration and messaging

**Recorded status: Studied / revised; practical deployments not confirmed**

This page groups services that were covered in SAA-C03 study and scenario practice. The learning record does not confirm hands-on deployments for these services.

## Services and concepts covered

| Service / concept | Learning focus |
|---|---|
| AWS Lambda | Serverless execution, concurrency and event-driven compute |
| Amazon API Gateway | API exposure, stages, method/stage caching and integration patterns |
| Amazon SQS | Message queues and decoupling application components |
| Amazon SNS | Publish/subscribe messaging and fan-out concepts |
| Amazon Kinesis | Streaming data ingestion and processing use cases |
| AWS Step Functions | Orchestrating multi-step workflows and service integrations |
| Amazon SWF | Workflow execution concepts and comparison with newer orchestration approaches |
| AWS Fargate | Managed serverless compute for containers; storage and persistence considerations |
| AWS Elastic Transcoder | Media transcoding service use cases covered in course revision |
| Web Identity Federation | Federated access concepts for applications and users |

## Targeted revision areas

- Lambda reserved concurrency versus provisioned concurrency.
- API Gateway stage caching and method-level caching.
- Fargate container storage versus persistent/shared storage patterns.
- DynamoDB index behaviour where applications use API-driven access patterns.
- Choosing between SQS queue-based decoupling, SNS pub/sub fan-out and Kinesis streaming.

## Further practice

- Build a small API Gateway endpoint backed by Lambda.
- Configure a queue-triggered Lambda and add a dead-letter queue.
- Compare SNS fan-out to multiple SQS queues with a simple event diagram.
- Model a Step Functions workflow with retry and catch behaviour.
- Deploy a Fargate task and test the lifecycle of ephemeral task storage versus external persistent storage.
