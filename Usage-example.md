# Contexts

In the Daraja Framework, context are used for the high-level separation of HTTP resources, depending on their first path segment. Here is an example which uses two contexts, 'context1' and 'context2': 

    http://example.com/context1/index.html
    http://example.com/context2/other.html

This example uses 'news', 'files' and 'admin' contexts:

    http://example.com/news/index.html
    http://example.com/files/doc1.pdf
    http://example.com/admin/login.html

### Code
In the Daraja Framework, creating a context only requires the context name as the parameter of the TdjWebAppContext constructor: 

      Server := TdjServer.Create;
      try
        Context1 := TdjWebAppContext.Create('context1');
        Server.AddContext(Context); 
        Context2 := TdjWebAppContext.Create('context2');
        Server.AddContext(Context); 
        Server.Start;
        ... 

# Dynamic resources

Every context can serve any resource 