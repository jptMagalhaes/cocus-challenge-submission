# Exercise 4 - Azure API Management

## 1. Publishing and Securing the API

Publishing a .NET backend API through Azure API Management follows four main steps.

**Register the API**
Import the API into APIM by pointing it to the backend URL. APIM will expose it to external clients without them ever having direct access to the underlying service.

**Define the endpoints**
Specify which routes are available to external consumers. This acts as a contract between the API and its clients, and allows hiding internal endpoints that should never be exposed.

**Enforce Authentication**
For external clients, Subscription Keys are the baseline — every request must include a valid key in the header. For more robust scenarios, OAuth2 with JWT token validation ensures that only authenticated and authorised clients can call the API.

**Force HTTPS**
APIM enforces HTTPS on all inbound traffic by default. The backend is never called directly by external clients, which keeps internal infrastructure hidden and secure.

---

## 2. Policies and Features for Access Control and Monitoring

**Rate Limiting**
Limits the number of requests a client can make within a given time window. This is the first line of defence against DDoS attacks and also prevents any single client from monopolising backend resources.

**IP Filtering**
Restricts access to a whitelist of known IP addresses. In a B2B context where clients connect through a corporate VPN, this ensures that only traffic from trusted networks reaches the API at all.

**Caching**
Stores responses for repeated identical requests, reducing unnecessary load on the backend. This is not a security measure but it directly improves response times for external clients and reduces infrastructure costs under high traffic.

**Logging and Monitoring via Application Insights**
Software will always fail. Integrating APIM with Azure Application Insights provides visibility into errors, latency, and traffic volume in real time. The goal is to detect and diagnose issues before users report them, and when they do report something, to identify the root cause quickly and fix it with confidence.
