# Azure Security, Messaging & Architecture

Use a dedicated resource group such as `rg-azure-security-messaging-lab`. Run the labs in order so you can reuse the Key Vault and storage account. Use dummy data and delete the lab resource group when finished.

## 1. Azure Key Vault

**Remember.** Secrets store values such as API tokens. Keys support cryptographic operations. Certificates manage TLS certificates and their lifecycle. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/key-vault/secrets/quick-create-portal?utm_source=chatgpt.com)

1. Create a **Key Vault** in the lab resource group. Choose **Azure role-based access control** and enable **purge protection** for the next lab.
2. Open **Access control (IAM) → Add role assignment** and assign yourself **Key Vault Secrets Officer** at vault scope.
3. Go to **Objects → Secrets → Generate/Import**. Create `demo-api-token` with the value `lab-only-token`.
4. Open the secret, select its current version, and choose **Show Secret Value**. Verify that it displays `lab-only-token`. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/key-vault/secrets/quick-create-portal?utm_source=chatgpt.com)

## 2. Encryption at rest with PMK and CMK

| Key type | Who manages the key? | When to use it |
|---|---|---|
| **PMK** — Platform-managed key | Azure manages the key lifecycle | Default Azure Storage encryption |
| **CMK** — Customer-managed key | Your team controls access and rotation through Key Vault | A policy or compliance requirement calls for customer control |

1. Create a general-purpose v2 storage account. Open **Encryption** and confirm that Microsoft-managed keys are selected.
2. In the Key Vault, assign yourself **Key Vault Crypto Officer**. Go to **Objects → Keys → Generate/Import** and create an RSA key named `storage-cmk`.
3. In the storage account, enable its **system-assigned managed identity**. In the vault’s **Access control (IAM)**, assign that identity **Key Vault Crypto Service Encryption User**.
4. Return to **Storage account → Encryption**. Select **Customer-managed keys**, choose `storage-cmk` and the system-assigned identity, then save. Reopen **Encryption** to verify the selected key. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/common/customer-managed-keys-configure-existing-account?tabs=azure-portal\&utm_source=chatgpt.com)

## 3. Microsoft Defender for Cloud

**Remember.** Recommendations identify security posture gaps. Defender workload protection plans provide threat detection for covered workloads. Use the free Foundational CSPM capabilities for this walkthrough. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-cloud-introduction?utm_source=chatgpt.com)

1. Open **Microsoft Defender for Cloud → Recommendations** and filter to your lab subscription.
2. Open an available recommendation. Review the affected resource and remediation steps.
3. Apply one relevant fix to a lab resource. Verify the setting on the resource, then check the recommendation after Defender reassesses it. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-cloud-introduction?utm_source=chatgpt.com)

## 4. Azure Service Bus

**Remember.** Use a **queue** to hand off work to a consumer, such as processing an order. Use a **topic with subscriptions** when several applications each need a copy of a message. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/service-bus-messaging/explorer?utm_source=chatgpt.com)

1. Create a **Service Bus namespace** and a queue named `orders`.
2. Assign your lab user **Azure Service Bus Data Sender** and **Azure Service Bus Data Receiver** for the queue.
3. Open **orders → Service Bus Explorer → Send messages**. Send `{"orderId":1001,"action":"process"}`.
4. Choose **Peek Mode → Peek from start**. Verify the message body. Peek leaves the message in the queue. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/service-bus-messaging/explorer?utm_source=chatgpt.com)

## 5. Azure Event Hubs

**Remember.** Use Event Hubs for streams such as telemetry and logs. Consumers can reread events within the retention window and track their progress independently using consumer groups. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/event-hubs/event-hubs-data-explorer?utm_source=chatgpt.com)

1. Create an **Event Hubs namespace** and an event hub named `telemetry`.
2. Assign your lab user **Azure Event Hubs Data Sender** and **Azure Event Hubs Data Receiver** for the hub.
3. Open **Data Explorer → Send events → Custom payload**. Choose JSON and send `{"deviceId":"sensor-01","temperature":27}`.
4. Choose **View events → All partition IDs → `$Default` → Oldest position**. Verify that the payload appears. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/event-hubs/event-hubs-data-explorer?utm_source=chatgpt.com)

## 6. Azure Event Grid

**Remember.** Use Event Grid to notify subscribers that something happened, such as a blob being created. [Microsoft Learn](https://learn.microsoft.com/en-us/azure///event-grid/blob-event-quickstart-portal?utm_source=chatgpt.com)

1. Deploy the sample Event Grid viewer from the Microsoft Learn quickstart under **Create a message endpoint**. Open the viewer before proceeding.
2. Go to **Storage account → Events → + Event Subscription**. Select **Blob Created** as the event type and **Web Hook** as the endpoint type.
3. Set the endpoint to `https://<viewer-app>.azurewebsites.net/api/updates` and create the subscription.
4. Create a container if needed, then upload `demo.txt` as a new blob. Verify that the viewer displays a `Microsoft.Storage.BlobCreated` event. [Microsoft Learn](https://learn.microsoft.com/en-us/azure///event-grid/blob-event-quickstart-portal?utm_source=chatgpt.com)

## 7. Azure Well-Architected Framework

Use the order-processing workload from the Service Bus lab. For each pillar, write down one design decision and how you would verify it. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/well-architected/what-is-well-architected-framework?utm_source=chatgpt.com)

| Pillar | Question to ask in class |
|---|---|
| Reliability | If the worker fails halfway through an order, how do we retry safely? |
| Security | Which identity can send messages, and which can receive them? |
| Cost Optimization | What service tier meets the workload’s actual requirements? |
| Operational Excellence | Who responds when dead-lettered messages accumulate? |
| Performance Efficiency | How much traffic can the worker process before queue latency rises? |

## 8. Azure security best practices

- **Identity and access.** Use managed identities for applications. Scope RBAC to the resource and grant the permissions each identity needs. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/active-directory/managed-identities-azure-resources/managed-identity-best-practice-recommendations?utm_source=chatgpt.com)
- **Secrets and keys.** Store secrets in Key Vault and rotate them on a defined schedule. For CMK, document which resources depend on each key before changing its access or lifecycle. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/key-vault/general/apps-api-keys-secrets?utm_source=chatgpt.com)
- **Audit lab.** Open **Key Vault → Diagnostic settings → Add diagnostic setting**. Select **audit**, send logs to a **Log Analytics workspace**, and save. Retrieve the test secret again, then verify that the operation appears in the logs after ingestion. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/key-vault/general/howto-logging?utm_source=chatgpt.com)

**Class recap.** Use **Service Bus** to process an order, **Event Hubs** to ingest device readings, and **Event Grid** to react when a file arrives.
