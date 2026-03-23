# Configure and Manage Message Queues with Amazon SQS

## Overview

In this lab, I took on the role of a solution architect for an e-commerce platform implementing a robust messaging architecture using **Amazon SQS and Amazon SNS**.

The objective was to design a scalable and reliable system capable of processing different types of events—such as orders, payments, and inventory updates—while ensuring proper routing and fault tolerance.

This solution leverages:
- **Amazon SQS** for decoupled message processing
- **Amazon SNS** for fan-out message distribution
- **AWS Lambda** for event processing and orchestration
- **Dead Letter Queues (DLQs)** for failure handling and recovery

---

## Architecture Overview

The system processes different types of business events and routes them to dedicated queues using a **fan-out architecture with message filtering**.

Flow:
1. Messages are produced and sent to **MainQueue**
2. **PrimaryProcessingLambda** consumes messages in batches
3. Messages are published to an **SNS topic**
4. SNS distributes messages to multiple SQS queues using **filter policies**
5. Each queue processes a specific type of event:
   - Orders
   - Payments
   - Inventory updates

This approach ensures **loose coupling, scalability, and independent processing pipelines**.

---

## Lambda Processing Setup

The lab provided a pre-configured Lambda function named **PrimaryProcessingLambda**.

This function:
- Consumes batches of messages from **MainQueue**
- Processes them
- Publishes the results to an **SNS topic**

I configured **MainQueue as an event source trigger** for the Lambda function.

![lambda_trigger](evidence/lambda_trigger.png)

Additionally, I configured:
- **Message retention period**
- **Retry behavior**
- **Dead Letter Queue (DLQ) integration**

These settings ensure failed messages are retried and eventually isolated if processing continues to fail.

![async_config](evidence/async_config.png)

---

## Fan-Out Architecture with SNS and SQS

To distribute messages based on their type, I implemented a **fan-out architecture** using SNS.

### Pre-existing resources:

**SNS Topic**
- `event-distribution-topic`

**SQS Queues**
- `OrderProcessingQueue`
- `PaymentProcessingQueue`
- `InventoryProcessingQueue`

---

## Subscriptions and Message Filtering

Each SQS queue was subscribed to the SNS topic with **filter policies**.

Example:
- `OrderProcessingQueue` receives only order-related events
- `PaymentProcessingQueue` receives only payment events
- `InventoryProcessingQueue` receives only inventory updates

![order_subscription](evidence/order_subscription.png)
![queues_subscriptions](evidence/queues_subscriptions.png)

This ensures that:
- Each service processes only relevant messages
- The system avoids unnecessary load and improves efficiency

---

## Testing Message Routing

To validate the architecture, I sent a test message to the SNS topic and verified that it was delivered to the correct SQS queue.

![sns_test_message](evidence/sns_test_message.png)
![sqs_test_message](evidence/sqs_test_message.png)

---

## Message Generation and Processing

The lab included a Lambda function named **MessageGeneratorLambda**, which generates different types of e-commerce events:
- Orders
- Payments
- Inventory updates

These messages are sent to **MainQueue**, triggering the full processing pipeline.

![test_values](evidence/test_values.png)

I verified successful processing by polling messages from the respective queues.

![order_messages_confirmation](evidence/order_messages_confirmation.png)

All queues received the correct messages based on their filtering rules.

---

## Dead Letter Queue (DLQ) Handling

To improve system resilience, I validated the DLQ behavior.

A pre-built Lambda function named **DLQProcessingLambda** was provided. This function:
- Reads failed messages from the DLQ
- Fixes or transforms them
- Sends them back for reprocessing

Initially, I added the DLQ as a trigger for this Lambda but kept it **disabled** to simulate failure scenarios.

![dlq_lambda_trigger](evidence/dlq_lambda_trigger.png)

---

## Simulating Failures

I forced failure scenarios using **MessageGeneratorLambda**, generating messages that would fail processing.

![testing_failure](evidence/testing_failure.png)

After some time:
- Messages were moved to the **DeadLetterQueue**

![test_failed_messages](evidence/test_failed_messages.png)

---

## DLQ Reprocessing

Once I confirmed that failed messages were correctly routed to the DLQ, I enabled the trigger for **DLQProcessingLambda**.

![enabling_trigger](evidence/enabling_trigger.png)

After enabling:
- The DLQ was automatically drained
- Messages were reprocessed and sent back to the system

![empty_dlq](evidence/empty_dlq.png)

---

## Key Concepts Learned

This lab reinforced several important distributed system concepts:

- **Fan-out architecture using SNS enables scalable event distribution**
- **Message filtering ensures efficient and targeted processing**
- **SQS provides decoupling between producers and consumers**
- **DLQs isolate failed messages for debugging and recovery**
- **Lambda enables event-driven processing with automatic scaling**

---

## Engineering Considerations

- Systems using SQS follow an **at-least-once delivery model**, so consumers must be **idempotent**
- DLQs are critical for **observability and failure recovery**
- Message filtering reduces unnecessary processing and improves performance
- Batch processing in Lambda improves throughput but requires careful error handling

---

## Final Note

This lab demonstrates how combining **SQS, SNS, and Lambda** enables the design of scalable, event-driven architectures.

By implementing fan-out patterns, message filtering, and DLQ strategies, systems can achieve high reliability, fault tolerance, and maintainability in production environments.