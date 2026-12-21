CDN(Content Delivery Network) is a network of geographically distributed servers that delivers website content to users from a server closest to their location.

**Why do we need it?**

Imagine your application is hosted on a server in the USA, but users are accessing it from India.

Without CDN:
- Every users request for images, CSS, JS etc. travels to the USA server.
- It increase network latency and loading time.

Solution: CDN.

**How does it work?**
1. Your app stores static content (images, CSS, JS) on the origin server.
2. CDN copies and caches this content on geographically distributed servers.
3. When a user in India requests an image, CDN serves it from a nearby edge server instead of fetching it from the USA every time.