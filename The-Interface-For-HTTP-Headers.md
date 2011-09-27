According to the HTTP Specification, [headers are case-insensitive](http://www.w3.org/Protocols/rfc2616/rfc2616-sec4.html#sec4.2). This presents an interesting dilemma when designing an interface for a library like Surf. If you expose headers as a hash (that is to say, in Javascript, an object), any logic that depends on those headers must account for the possibilities that the same header can be accessed using what amount different keys.

For example, if we have a method `contentType` that returns the value of the `Content-Type` (or `content-type` or `CONTENT-TYPE`) header, how do we know which case to use? We don't, so we technically have 2,048 possible keys to consider. Obviously, that's not practical.

There are three possible solutions we considered.

1. Assume a given convention. The specification itself consistently uses what we've come to refer to as "girdle-case": `Content-Type`. So we thought about simply following that as the interface. (Internally, we would convert everything to girdle-case before sending or after receiving. So servers that send, say, lower-case headers would still be supported just fine.)

2. Provide a limited access interface where you have to call a method to get or set a given header. Ex: `request.setHeader('cONTENT-tYPE','text/html')`. Internally, we'd convert header names to girdle-case and everything else would work as in (1).

3. I am not going to share what (3) was because it was a terrible idea.

The advantage of (2) is that people used to using girdle case would never be surprised. Virtually all HTTP documentation I've seen uses girdle-case, so it's a very natural default.