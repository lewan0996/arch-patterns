# Communication between microservices

Avoid routine synchronous calls between microservices. A caller that waits on another service also depends on that service’s latency and availability. When a use case can tolerate a short delay, keep a local read model updated by the owning service’s integration events. Define how fresh that copy must be and how to rebuild it. Each service owns its data and commits its own changes. [Interservice communication](https://learn.microsoft.com/en-us/azure/architecture/microservices/design/interservice-communication)

Use the owning service’s published HTTP API when a decision requires a current answer. For business changes across services, publish a fact after committing the change so subscribers can react in their own transactions.

## Looking up a reservation

Suppose Billing needs the current reservation details from Orders.

| | HTTP | Wolverine request/reply over a broker |
| --- | --- | --- |
| Request path | Billing sends `GET /reservations/{id}` to Orders. Orders dispatches its query inside its own process. | Billing sends a lookup message to a queue that Orders listens to. Orders’ handler sends a correlated reply. |
| What Billing receives | An HTTP response with a status code and, on success, a body. | A reply message matching the original request. |
| What both services must agree on | The endpoint and its request and response contract. | The request and reply schemas, plus the routing to the receiver and back to the caller. |

Billing waits for an answer in both cases. The broker adds queueing and reply routing, and the caller can still time out while waiting for Orders. This catalog uses HTTP for the occasional current read and keeps Wolverine invocation local. [Wolverine request/reply](https://wolverinefx.net/guide/messaging/message-bus#request-reply)
