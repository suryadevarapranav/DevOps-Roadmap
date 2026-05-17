# Part 6: Application Services

---

## 6.1 Messaging and Event-Driven

### Service Comparison

| Feature | SQS | SNS | EventBridge | Kinesis | MSK (Kafka) |
|---------|-----|-----|-------------|---------|-------------|
| **Pattern** | Queue (P2P) | Pub/Sub | Event bus | Stream | Stream |
| **Ordering** | FIFO optional | FIFO optional | Best-effort | Per-shard | Per-partition |
| **Retention** | 14 days max | None (immediate) | 24h (archive available) | 1-365 days | Configurable |
| **Throughput** | Unlimited (Standard) | High | High | 1 MB/s per shard | Very high |
| **Replay** | No (once read) | No | Archive replay | Yes (per shard) | Yes (consumer groups) |
| **Delivery** | At-least-once (Standard), Exactly-once (FIFO) | At-least-once | At-least-once | At-least-once | At-least-once |
| **Best for** | Decoupling, job queues | Fan-out notifications | Event routing, SaaS integration | Real-time analytics | High-throughput streaming |

### SQS + Lambda Pattern

```bash
# Create FIFO queue with DLQ
aws sqs create-queue \
  --queue-name "orders.fifo" \
  --attributes '{
    "FifoQueue": "true",
    "ContentBasedDeduplication": "true",
    "VisibilityTimeout": "300",
    "MessageRetentionPeriod": "1209600",
    "RedrivePolicy": "{\"deadLetterTargetArn\":\"arn:aws:sqs:us-east-1:123456789012:orders-dlq.fifo\",\"maxReceiveCount\":\"3\"}"
  }'

# Lambda event source mapping
aws lambda create-event-source-mapping \
  --function-name "process-order" \
  --event-source-arn "arn:aws:sqs:us-east-1:123456789012:orders.fifo" \
  --batch-size 10 \
  --maximum-batching-window-in-seconds 5 \
  --function-response-types "ReportBatchItemFailures"
```

### EventBridge

```json
// EventBridge rule: route deployment events
{
  "Source": ["custom.deployments"],
  "DetailType": ["deployment.completed"],
  "Detail": {
    "environment": ["production"],
    "status": ["success", "failed"]
  }
}

// EventBridge targets for the rule:
// 1. SNS topic → notify team
// 2. Lambda → update dashboard
// 3. Step Functions → start post-deploy tests
// 4. CloudWatch Log Group → audit trail
```

---

## 6.2 API Gateway

### API Types

| Type | Protocol | Use Case | Pricing |
|------|----------|----------|---------|
| **REST API** | HTTP/HTTPS | Full-featured APIs (caching, WAF, usage plans) | $3.50/million requests |
| **HTTP API** | HTTP/HTTPS | Simple, low-latency APIs (cheaper) | $1.00/million requests |
| **WebSocket** | WebSocket | Real-time bidirectional (chat, gaming) | $1.00/million messages |

### REST API Configuration

```bash
# Create REST API with Lambda integration
aws apigateway create-rest-api \
  --name "Orders API" \
  --endpoint-configuration types=REGIONAL

# Create resource and method
aws apigateway create-resource \
  --rest-api-id $API_ID \
  --parent-id $ROOT_ID \
  --path-part "orders"

aws apigateway put-method \
  --rest-api-id $API_ID \
  --resource-id $RESOURCE_ID \
  --http-method POST \
  --authorization-type COGNITO_USER_POOLS \
  --authorizer-id $AUTH_ID

# Lambda proxy integration
aws apigateway put-integration \
  --rest-api-id $API_ID \
  --resource-id $RESOURCE_ID \
  --http-method POST \
  --type AWS_PROXY \
  --integration-http-method POST \
  --uri "arn:aws:apigateway:us-east-1:lambda:path/2015-03-31/functions/$LAMBDA_ARN/invocations"
```

---

## 6.3 Step Functions

### State Machine Example

```json
{
  "Comment": "Order processing workflow",
  "StartAt": "ValidateOrder",
  "States": {
    "ValidateOrder": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:123456789012:function:validate-order",
      "Next": "CheckInventory",
      "Retry": [
        {
          "ErrorEquals": ["States.TaskFailed"],
          "IntervalSeconds": 3,
          "MaxAttempts": 2,
          "BackoffRate": 2.0
        }
      ],
      "Catch": [
        {
          "ErrorEquals": ["ValidationError"],
          "Next": "OrderFailed"
        }
      ]
    },
    "CheckInventory": {
      "Type": "Task",
      "Resource": "arn:aws:states:::dynamodb:getItem",
      "Parameters": {
        "TableName": "Inventory",
        "Key": { "ProductId": { "S.$": "$.productId" } }
      },
      "Next": "IsInStock"
    },
    "IsInStock": {
      "Type": "Choice",
      "Choices": [
        {
          "Variable": "$.Item.Quantity.N",
          "NumericGreaterThan": 0,
          "Next": "ProcessPayment"
        }
      ],
      "Default": "OutOfStock"
    },
    "ProcessPayment": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:123456789012:function:process-payment",
      "Next": "ParallelFulfillment"
    },
    "ParallelFulfillment": {
      "Type": "Parallel",
      "Branches": [
        {
          "StartAt": "UpdateInventory",
          "States": {
            "UpdateInventory": { "Type": "Task", "Resource": "...", "End": true }
          }
        },
        {
          "StartAt": "SendConfirmation",
          "States": {
            "SendConfirmation": { "Type": "Task", "Resource": "...", "End": true }
          }
        }
      ],
      "Next": "OrderComplete"
    },
    "OrderComplete": { "Type": "Succeed" },
    "OutOfStock": { "Type": "Fail", "Error": "OutOfStock" },
    "OrderFailed": { "Type": "Fail", "Error": "OrderFailed" }
  }
}
```

---

## 6.4 Cognito

### User Pool vs Identity Pool

| Feature | User Pool | Identity Pool |
|---------|-----------|--------------|
| **Purpose** | Authentication (who are you?) | Authorization (what can you access?) |
| **Output** | JWT tokens (ID, Access, Refresh) | Temporary AWS credentials |
| **Auth methods** | Username/password, social, SAML, OIDC | Cognito, social, SAML, custom |
| **MFA** | SMS, TOTP, email | N/A |
| **Use case** | API Gateway auth, app login | Direct AWS service access from clients |

---

## 6.5 CloudWatch

### Key CloudWatch Components

| Component | Purpose |
|-----------|---------|
| **Metrics** | Time-series data (CPU, network, custom) |
| **Logs** | Centralized log aggregation |
| **Logs Insights** | SQL-like log querying |
| **Alarms** | Threshold and anomaly-based alerts |
| **Dashboards** | Visualization |
| **Events/EventBridge** | Event routing and scheduling |
| **Contributor Insights** | Top-N contributor analysis |
| **ServiceLens** | Distributed tracing integration |

### CloudWatch Logs Insights Queries

```
# Find top error messages
fields @timestamp, @message
| filter @message like /ERROR/
| stats count() as errorCount by @message
| sort errorCount desc
| limit 20

# API Gateway latency analysis
fields @timestamp, @message
| filter @message like /Endpoint request timed out/
| stats count() as timeouts by bin(1h)

# Lambda cold starts
filter @type = "REPORT"
| fields @requestId, @duration, @billedDuration, @memorySize, @maxMemoryUsed, @initDuration
| filter ispresent(@initDuration)
| stats count() as coldStarts, avg(@initDuration) as avgColdStart by bin(1h)

# ECS container errors
fields @timestamp, @message
| filter @logStream like /ecs/ and @message like /Exception|Error|FATAL/
| sort @timestamp desc
| limit 50

# VPC Flow Logs — rejected traffic
fields @timestamp, srcAddr, dstAddr, srcPort, dstPort, protocol, action
| filter action = "REJECT"
| stats count() as rejections by srcAddr, dstAddr, dstPort
| sort rejections desc
| limit 20
```

---

## 6.6 AWS Service Selection Guide

| Need | Service | Alternative |
|------|---------|-------------|
| **Static website** | S3 + CloudFront | Amplify Hosting |
| **REST API** | API Gateway + Lambda | App Runner |
| **Container workloads** | ECS Fargate | EKS Fargate |
| **Batch processing** | AWS Batch | Step Functions + Lambda |
| **Real-time streaming** | Kinesis Data Streams | MSK (Kafka) |
| **Event routing** | EventBridge | SNS + SQS |
| **Workflow orchestration** | Step Functions | MWAA (Airflow) |
| **ML inference** | SageMaker | Bedrock (foundation models) |
| **File processing** | Lambda + S3 events | Step Functions + Lambda |
| **Scheduled tasks** | EventBridge Scheduler | CloudWatch Events |

---

*Next: [Part 7 — DevOps and Operations](07-devops-and-operations.md)*
