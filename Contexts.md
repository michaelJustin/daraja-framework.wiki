A context represents a logical unit in a web application.

## Context creation 

The line

`Context := TdjWebAppContext.Create('baz');`

creates the new context `baz`.

## Context registration

`Server.Add(Context);`

registers the context with the server.

## Options

### Session support

`Context := TdjWebAppContext.Create('qux', True);`

creates the new context `qux` with automatic session creation.

#### Code example

https://github.com/michaelJustin/daraja-framework/blob/c8802f0f595393f7b165be71b2091fe4d1a29ce6/demo/02_sessions/MainUnit.pas#L41-L58
