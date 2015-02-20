TUS is an open HTTP based protocol attempting to standardize and simplify 
resumable uploads. Currently there are currently several client and server 
implementations (http://www.tus.io/implementations.html). 
We are close to finalizing the 1.0 version of the protocol 
(https://github.com/tus/tus-resumable-upload-protocol/pull/57) 
that includes Upload-Expiration, Checksum, Stream, Retries, Termination, 
Concatenation (formerly Merge) and Metadata extensions. All these features have
been requested by community.

We are also in parallel updating the official client/server implementations to 1.0 spec. 
The goal is to encourage developers and organizations to adopt TUS as standard
and contribute to as many client and server implementations as possible. 

Here are 3 possible ideas for Google Summer of Code 2015:

Clients:
* Java (Android and plain Java)
* Obj-C (including Swift binding)
* JavaScript (no dependencies)

Server implementations:
* Most commonly used backend languages: Python, Java, Node.js
* More power to you if you want to build a nginx TUS module or write 
a concurrent server implementation in erlang.

TUS 1.0 Server compliance tool (language of your choice)
* As we have more server implementations, it is nice to have a tool that validates
and certifies servers.
