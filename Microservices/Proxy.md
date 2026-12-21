# Forward Proxy

A Forward Proxy sits between the client and the internet.
- It acts on **behalf of the client**.
- It forward the request to external servers.
- It can hide the client's IP address and control internet access.

**Example:** Suppose you're working in a company, and all employees access the internet through a company proxy server. (**company proxy**)

**Flow:** Client → Forward Proxy → Internet

**Why do we need a Forward Proxy?**

**Problem:** Imagine a company has 500 employees. All employees can access the internet directly.

This creates some problems:
- Employees might access malicious or unauthorized websites.
- The company can't easily monitor internet usage.
- every employee device communicates directly with external websites.
- The company wants centralized control over internet access.

**Solution:** Forward Proxy.

# Reverse Proxy

A Reverse Proxy sits between clients and backend servers.
- It acts on **behalf of the server**.
- It receives incoming client requests and forwards them to backend servers.

**Example:** Suppose you have three Spring Boot microservices running on different servers.

A reverse proxy receives incoming traffic and forwards them to the appropriate service. (**Nginx**)

**Flow:** Client → Reverse Proxy → Backend Server

**Why do we need a Reverse Proxy?**

**Problem:** Imagine you're building an e-commerce application using Spring Boot microservices.

You have:
- User Service
- Product Service
- Order Service
- Payment Service

All these services run independently on different servers or ports.

Now consider thse problems:
- Client needs to know IP addresses and port of every backend service.
- How do you distributes 10,000 incoming requests across multiple instances?
- How do you protect backend servers from direct public access?
- Where should you centerally handle HTTPS/SSL termination?

**Solution:** Reverse Proxy.

**Real-world use cases:**

- Load balancing across multiple application instances.
- Hiding internal backend server IPs.
- SSL/TLS termination.
- Routing requests to different microservices.
- Caching frequently requested responses.

**Note:** 
- API gateway handles incoming traffic and forwards it to backend servers, but API gateway is an entry point to microservices with additional API-specific capabilities.
- API Gateway provides the routing, rate limiting, authentication, authorization, request/response modification, and other API-specific functionalities.
- Reverse Proxy is General-purpose traffic intermediary, API Gateway is API-focused traffic intermediary.