This page provides code snippets and information for how to accomplish little things that everyone needs in his custom interceptor.

## Extract info from the message body

This works for both request and response. The examples are with a request in a public Outcome handleRequest(Exchange exc) {} method.

At first you need to make sure the message body is read: (I assume this is for request and response. and it might become obsolete once https://github.com/membrane/service-proxy/issues/10 is closed. however, it doesn't hurt since it won't read again if read already.)

    exc.getRequest().readBody();

Then you get the string with the correct character set:

    String messageBody = new String(exc.getRequest().getBody().getContent(), exc.getRequest().getCharset());

(TODO: I suggest adding a method somewhere, either in Request and Response or to a utility class, that does these 2 things and just returns the String.)

Now you can use common string functionality, regex, or xpath to extract your information.

### Using XPath

Something like this:

    XPath xpath = XPathFactory.newInstance().newXPath();
    //optionally, not sure if that's required: set the name space context.
    //you can find an example in the membrane-soa source code itself.
    //(TODO someone correct me)
    //xpath.setNamespaceContext(nsCtx); 
    String myThing = xpath.evaluate("/sometag/othertag", messageBody);

There are online tools to test xpath expressions on documents. A convenient one is http://chris.photobooks.com/xml/default.htm (select the XPath radio button on the left).


## Distinguish schema requests from real service requests 

Interceptors are called for all incoming requests. If your interceptor only needs to handle one kind, then check if it ends in ?wsdl or contains ?xsd (such as "?xsd=1"). 

TODO The framework should provide some utility methods for that. 
TODO I believe the keywords should be checked case insensitive, could not find official documentation about that.

## Read values from the http header

Example:

    List<HeaderField> values = exc.getRequest().getHeader().getValues(new HeaderName("X-Forwarded-For"));
