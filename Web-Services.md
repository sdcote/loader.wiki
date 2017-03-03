There is a very simple web server, running in a separate thread which listens on a port for connections and spawns another thread to handle HTTP requests on it. 

##Overview
When a connection is accepted, it is passed through an Access Control List (ACL) and a Denial of Service (DoS) filter before being passed through a simple RegEx-based router to determine which handler to call to support the request based on the URL in the message. The ACL is configurable and can help secure your service from unwanted access. The DoS filter (also configurable) limits the number connections accepted from a remote address or subnet in a particular time window.

Once the connection has passed security checks, it is passed to a request router which matches the request URL to any handler classes registered with the router to handle the request. If one is found, the request is passed to a new instance of that handler in a separate thread for processing. Otherwise, a 404 is sent back to the client.

## Usage
All that is necessary is to create an instance of the `HTTPRouter`, add your "URL Handler" mappings and `start()` the router to stand-up a lightweight HTTP server in any of your devices\environments. Components running on your device can now communicate via HTTP request-response messages including via web service concepts such as ReST.

The Loader project has several handlers which can be used in your code to handle different request-response scenarios such as static response messages and message streaming. It is easy to subclass one of these (or implement one of your one) and add it to the router. 

## Nuggets
URL handlers are referred to a "Nuggets" and represent a small unit of logic to be executed when a request is received at a particular URL. You register your nugget with the `HTTPDRouter` using a RegEx pattern the router will match against received requests and if a match is found, the request is passed to your nugget for processing.

## Expected Applications
While it is possible to serve content from this facility, the goal is to perform web service processing with relatively small units of data. This is because the Loader is expected to be deployed on devices with limited resources. The feature set of the `HTTPRouter` is determined by this deployment scenario. 

For example, device deployment often implies no file system access, therefore handlers are expected to operate only with memory. This drives many design decisions in this portion of the project.

Again, this is not intended to be a replacement for an application server and will not have a similar feature set.

