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
        Server.AddContext(Context1); 
        Context2 := TdjWebAppContext.Create('context2');
        Server.AddContext(Context2); 
        Server.Start;
        ... 

# Dynamic resource handlers

Contexts need resource handlers to process requests. A **resource handler** is responsible for the generation of the HTTP response matching a specific client request.

However, the routing between the actual HTTP request and the resource handler is performed via 'mapping' rules.

For example, a resource handler which returns a HTML document could be mapped to the `/context1/index.html` resource path with this **absolute path** resource handler mapping:

    Context1.Add(TIndexPageResource, '/index.html');

Alternatively, a more general **suffix mapping** resource handler may be used, which should handle requests to any resources with the extension `*.html`:

    Context1.Add(TCatchAllHtmlResource, '*.html');

This resource handler will be invoked for all requests for *.html resources - independent of their actual document name, and also for resources in sub-paths like `/context1/this/works/with_any_page.html`. (But note: the resource handler will _not_ receive requests for other context, such as `/context2/index.html`!)
