tus is an open HTTP based protocol attempting to standardize and simplify 
resumable uploads. Currently there are several client and server 
implementations (http://www.tus.io/implementations.html). 
We are close to finalizing the 1.0 version of the protocol (https://github.com/tus/tus-resumable-upload-protocol/pull/57) which includes Upload-Expiration, Checksum, Stream, Retries, Termination, 
Concatenation and Metadata extensions. All these features have been requested and implemented by the community, consisting of people working at Google, Vimeo, GitHub, Yahoo, Transloadit, and authors of HTTP/1.1, ØMQ, and Node.js (http://www.tus.io/about.html).

As we're launching the open source protocol, we're also updating the the official client/server implementations to the 1.0 specification. 
The goal is to encourage developers and organizations to adopt tus as a standard
and contribute to as many client and server implementations as possible. 

Here are three possible ideas for Google Summer of Code 2015:

Client implementations:
* Java (Android and "plain" Java)
* Objective-C (including Swift binding)
* JavaScript (no dependencies)
* Go

Server implementations:
* Most commonly used back-end languages: Python, Java, Node.js
* More power to you if you want to build an Nginx tus module or write  a concurrent server implementation in Erlang.

Compliance:
* tus 1.0 Server compliance tool (language of your choice)  
As we have more server implementations, it is nice to have a tool that validates
and certifies servers.

As mentors we are able to provide thorough guidance if a student chooses to implement one of these tus 1.0 libraries in the Go, JavaScript, or Python language. If he/she chooses a different language, we would provide more highlevel guidance.