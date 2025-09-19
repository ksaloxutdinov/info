# Backend Concepts Overview

This README covers some core backend concepts and tools:
- Asynchronous vs Synchronous (10 differences)
- API Gateway
- Mono Repo
- TCP vs gRPC
- RabbitMQ, Kafka, Redis

---

## 1. Asynchronous vs Synchronous

### **Synchronous**
- Tasks are executed one after another.
- Each task must finish before the next one starts.
- Example: Calling someone on the phone — you wait for them to pick up and finish talking before moving on.

### **Asynchronous**
- Tasks can start and continue without waiting for others to finish.
- Multiple tasks can be in progress at the same time.
- Example: Sending a text message — you send it, and while waiting for a reply, you can do something else.

### **10 Key Differences**
1. **Execution**:  
   - Sync → One by one.  
   - Async → Parallel/non-blocking.

2. **Waiting**:  
   - Sync → Caller waits for response.  
   - Async → Caller doesn’t wait.

3. **Performance**:  
   - Sync → Slower for heavy workloads.  
   - Async → Faster for I/O-heavy tasks.

4. **Resource usage**:  
   - Sync → Blocks CPU while waiting.  
   - Async → Frees CPU for other tasks.

5. **Example**:  
   - Sync → File read with `fs.readFileSync()` in Node.js.  
   - Async → File read with `fs.readFile()`.

6. **User experience**:  
   - Sync → User may see delays/freezes.  
   - Async → Smoother, responsive apps.

7. **Complexity**:  
   - Sync → Easier to implement/debug.  
   - Async → More complex (callbacks, promises).

8. **Best use**:  
   - Sync → Small, quick operations.  
   - Async → Network requests, database queries.

9. **Scalability**:  
   - Sync → Harder to scale.  
   - Async → Easier to scale horizontally.

10. **Error handling**:  
   - Sync → Straightforward `try/catch`.  
   - Async → Requires promises, async/await, or special handling.

---

## 2. API Gateway

An **API Gateway** is a server that acts as a single entry point for multiple backend services.  

### **Functions**
- Routing requests to correct microservices.  
- Authentication & authorization.  
- Rate limiting & throttling.  
- Response aggregation (combine results from many services).  
- Load balancing.  

### **Examples**
- Kong  
- NGINX  
- AWS API Gateway  

---

## 3. Mono Repo

A **Monorepo** is a single repository that stores code for multiple projects/services.  

### **Pros**
- Shared dependencies & libraries.  
- Easier cross-project refactoring.  
- Centralized CI/CD pipeline.  

### **Cons**
- Can get very large & heavy.  
- Complex build times.  
- Requires strong tooling (e.g., Nx, Lerna, Bazel).  

---

## 4. TCP vs gRPC

### **TCP**
- Low-level communication protocol.  
- Reliable, ordered, connection-based.  
- Used for sockets, streaming, HTTP (built on top of TCP).  

### **gRPC**
- High-level framework built on HTTP/2.  
- Uses Protocol Buffers (Protobuf) for serialization.  
- Enables easy microservice-to-microservice communication.  
- Features: bi-directional streaming, low latency, strong typing.  

👉 **In short:**  
- TCP = transport layer (foundation).  
- gRPC = application framework (built on top of TCP/HTTP2).  

---

## 5. RabbitMQ, Kafka, Redis

### **RabbitMQ**
- Message broker (queue-based).  
- Follows AMQP protocol.  
- Good for **task queues, background jobs, request/reply messaging**.  

### **Kafka**
- Distributed event streaming platform.  
- Handles huge volumes of data.  
- Great for **real-time analytics, log aggregation, event sourcing**.  

### **Redis**
- In-memory data store (NoSQL).  
- Can be used as a cache, message broker, or pub/sub system.  
- Extremely fast, but not designed for very heavy distributed streaming like Kafka.  

👉 **Comparison**  
- RabbitMQ → Messaging (work distribution).  
- Kafka → Event streaming (big data pipelines).  
- Redis → Fast cache + lightweight pub/sub.  

---
