Running functional tests with client-server software is sometimes a bit tricky because you have to do integration tests across multiple components. Ideally, you can run a test script that starts up whatever servers it needs and then runs the tests, shutting everything down when finished.

It took an almost ridiculous amount of tinkering and I'm still not entirely sure why some of the variants I tried didn't work, but I ended up with a fairly nice solution. I used CoffeeScript and the `cake` command to ultimately startup my test server and then run my tests and then shut down the server again.

The first thing is this little run function that is handy for things like this:

    sys = require 'sys'
    {spawn, exec} = require 'child_process'
    run = (command) ->
      console.log(command.line)
      child = exec(command.line)
      child.stdout.on "data", command.handler||(data) -> sys.print(data)
      child.stderr.on "data", (data) -> process.stderr.write(data)
      child.on "exit", -> console.log(command.line + " exited.")
      child

This assumes you're going to give it a command object and it takes care of the rest, including dumping any child output to standard output or error and letting you know when the child process exits. It also returns the child process for you to do with what you like.

So what does a command look like? Here are two:

    commands = {
      server: {
        line: "rephraser spec/rephraser.conf",
        handler: (data) -> 
          sys.print data
          # we're assuming here that output to stdout
          # means a successful start and so we set up
          # our exit handler to shut down rephraser
          unless commands.specs.child
            commands.specs.child = run commands.specs
            commands.specs.child.on "exit", ->
              commands.server.child.kill()
      },
      specs: {
        line: "node_modules/vows/bin/vows --spec spec/*.js",
      }
    }

Basically, you provide a `line` property and an optional `handler` property. I originally had `line` split into `path`, `arguments`, and `options` for use with `spawn`. But the thing is, that complicates using various shell operators and so I went away from that.

The thing is that you don't really get much to work with. You get standard input, output, and error, and you can send signals to the child process. So what we do with the handler is just hook into standard out. In this case, we're using it as evidence that the child process, [rephraser](http://github.com/borderstylo/rephraser) is up and running. At which point, we know it's safe to run our tests. So then we run the command associated with the specs. Of course, we have to check to see if it's been run already, since this callback gets triggered every single time something is written to standard out.

We also set up the exit handler - and this is key. This allows us to basically say "when the client specs have run, kill the server". That's what this bit is about:

    # we're assuming here that output to stdout
    # means a successful start and so we set up
    # our exit handler to shut down rephraser
    unless commands.specs.child
      commands.specs.child = run commands.specs
      commands.specs.child.on "exit", ->
        commands.server.child.kill()


So then we just need to run the server:

      commands.server.child = run commands.server
      
Again, it's important we're storing the child processes so that we can get at them in our callbacks. This is what allows to avoid repeatedly starting the tests every time the server logs some output and to kill the server once the client specs are finished.

The whole thing, with the `cake` task window dressing is in the [Surf repository](https://github.com/borderstylo/surf/blob/master/Cakefile).

When we're done, we get something that looks like this:

    $ cake test
    rephraser spec/rephraser.conf
    Starting up rephraser on [0.0.0.0:1337]
    node_modules/vows/bin/vows --spec spec/*.js

    ♢ Surf

    Processing request options ..
    Creating request ..
    <Surf Request>  GET http:://localhost:1337/200
    - Headers:
    	Content-Type: text/plain
    	Host: localhost
    Sending request ...
    127.0.0.1 - - [Fri, 23 Sep 2011 04:44:51 GMT] "GET /200 HTTP/1.1" 200 109 "-" "-"
    Received response ..
      A minimal valid GET request
        ✓ should have a status code of 200
        ✓ should have a content type of 'text/plain'
 
    ✓ OK » 2 honored (0.015s)

    node_modules/vows/bin/vows --spec spec/*.js exited.
    rephraser spec/rephraser.conf exited.

We've got a lot of logging turned on, plus the vows output, plus the `cake` output, so it's a bit of a mess. But basically, I just run `cake test` and my server starts, my client tests run, and then everything shuts down gracefully.
