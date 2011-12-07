According to the HTTP specification, [headers are case-insensitive](http://www.w3.org/Protocols/rfc2616/rfc2616-sec4.html#sec4.2). This presents an interesting dilemma when designing an interface for a library like Surf. If you expose headers as a hash (that is to say, in Javascript, an object), any logic that depends on those headers must account for the possibilities that the same header can be accessed using what amount different keys.

For example, if we have a method `contentType` that returns the value of the `Content-Type` (or `content-type` or `CONTENT-TYPE`) header, how do we know which case to use? We don't, so we technically have 2,048 possible keys to consider. Obviously, that's not practical.

There are three possible solutions we considered.

1. Assume a given convention. The specification itself consistently uses what we've come to refer to as "corset-case": `Content-Type`. So we thought about simply following that as the interface. (Internally, we would convert everything to corset-case before sending or after receiving. So servers that send, say, lower-case headers would still be supported just fine.)

2. Provide a limited access interface where you have to call a method to get or set a given header. Ex: `request.setHeader('cONTENT-tYPE','text/html')`. Internally, we'd convert header names to corset-case and everything else would work as in (1).

3. I am not going to share what (3) was because it was a terrible idea.

The advantage of (2) is that people used to using girdle case would never be surprised. Virtually all HTTP documentation I've seen uses girdle-case, so it's a very natural default. So it seemed to follow POLS [Principle of Least Surprise](http://en.wikipedia.org/wiki/Principle_of_least_astonishment).

We decided against this for a couple of reasons. First, one of the constant hurdles to using HTTP effectively is that so much HTTP-related software is implemented based on convention rather than specification. For that to stop, we all have to make our little contributions, and this was an opportunity for us to do that. In this, we were following the lead of Sencha Labs [Connect](http://senchalabs.github.com/connect/) framework, the success of which gave us reason to believe people wouldn't find this approach objectionable.

Perhaps more importantly, headers are not really a hash of strings anyway. It might seem like a reasonable approximation, but it isn't. You can have multiple values for some headers. Order matters. And some header elements are actually quite sophisticated, and are probably better represented by objects. 

The `Accept` header is a great example of this. Content negotiation is a pain to handle correctly in part because most frameworks represent the `Accept` header as a string, and do some sort of regular expression to match against it. But proper use of `Accept` headers would incorporate quality and version attributes, to say the least. Arguably, the value of the `Accept` header should be an object that can actually determine if a given `Content-Type` is unacceptable.

So we've decided upon the following interface.

`getHeader(name)`: takes a header name and returns the corresponding value. The header name is case-insensitive.

```js
// this returns true
request.getHeader('content-type') == request.getHeader('Content-Type')
```

`getHeaders([names])`: takes an optional array of names and returns an frozen object whose keys are the values of the corresponding headers. If `names` is not provided, a frozen object representing all the headers is returned. Header names are case-insensitive. Header names will be returned as girdle-case  (`Content-Type` versus, say `content-type`), which is also how they are sent in requests.

```js
    // would return something like:
    // 
    //   {
    //     'Content-Type': 'text/html',
    //     'Content-Length`: 109,
    //     'Connection': 'close',
    //     'User-Agent': 'curl/7.20.0 [...]'
    //   }
    
    response.getHeaders()
```

`setHeader(name,value)`: given a header name, sets the corresponding value. Header names are case-insensitive. Values will be converted to objects where applicable.

```js
    setHeader('cOnTeNt-TyPe','text/html')
    getHeader('content-type') // returns 'text/html'
```

`setHeaders(object)`: given an object, uses the keys and values of the object to set the corresponding headers using `setHeader`.

```js
    setHeaders({
      'content-type': 'application/json; charset=utf-8',
      'content-length': 109
    })
    
    // returns 109 unless the body exists, in which case setting
    // Content-Length is ignored ...
    getHeader("CONTENT-LENGTH")
```