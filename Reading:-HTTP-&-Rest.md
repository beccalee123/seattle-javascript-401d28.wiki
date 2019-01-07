# What Is HTTP
- HTTP stands for hypertext transfer protocol
- It's a stateless, application-layer protocol for communicating between distributed systems. 

## What does it do?
- At allows for communication between a variety of hosts and clients
- Communication usually takes place over TCP/IP with a default port of 80
- Communication occurs via a request/response pair

## URLs
- URL stands for uniform resource locator
- Protocol is typically http, but can be https for secure communications

## Request Verbs
- GET: fetch an existing resource. The url contains all necessary info.
- POST: create a new resource. Carries a payload that specifies data for the new resource
- PUT: update an existing resource. Payload may contain updated data for the resource
- DELETE: exactly what it sounds like.
- HEAD, TRACE, and OPTIONS are also seen on occasion, but aren't used frequently. 

## Status Codes
- 1xx: informational messages
- 2xx: successful
- 3xx: redirection
- 4xx: client error
- 5xx: server error


Notes from: [HTTP: The Protocol Every Web Developer Must Know by Paven Podila](https://code.tutsplus.com/tutorials/http-the-protocol-every-web-developer-must-know-part-1--net-31177)