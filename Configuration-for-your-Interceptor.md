**WARNING: As of now this method has the drawback that the MyInterceptor can't be a service. This is probably a bug and will be fixed soon ... waiting for an answer.**

***


[Interceptors](http://membrane-soa.org/esb-doc/3.5/interceptors/) are configured in the proxies.xml file as children of the &lt;serviceProxy&gt; tag. Example: 

    <interceptor refid="myInterceptor" />

You may have noticed that built-in interceptors use their own tags. Examples:

    <wsdlRewriter />
    <interceptor refid="myInterceptor" />

According to Tobias Polley you can use your own custom tags too: 

Although we have not yet settled on this method, in 3.5.x you can currently extend the proxies.xml "language" by the following method: Define your interceptor in the separate project as follows:

    package mypackage;
    @com.predic8.membrane.core.config.ElementName("myInterceptor")
    public class MyInterceptor extends com.predic8.membrane.core.interceptor.AbstractInterceptor {
        public MyInterceptor() {}
            ...
    }

Define a bean in monitor-beans.xml (unless you use [annotation-based spring](Annotation Based Spring)):

    <spring:bean id="myInterceptor" class="mypackage.MyInterceptor" />

Then use

    <myInterceptor />

in proxies.xml as any other interceptor. (Note that &lt;myInterceptor /&lt; will, of course, not be valid according to our schema for proxies.xml.)

The element could have arbitrary attributes or children: These could be read by overriding any of the parse*() methods in MyInterceptor.

Here's an example:

     /**
      * Looking for the mandatory attribute named "my-attribute".
      * Example tag: <myInterceptor my-attribute="my value"/>
      * @throws Exception I hope this aborts the reading process.
      */
     @Override
     protected void parseAttributes(XMLStreamReader token) throws Exception {
         this.myAttribute = readAttributeOrNull(token, "my-attribute");
     }
     /**
      * Reads an attribute of the interceptor's tag.
      * @return Trimmed value. <code>null</code> if either the attribute is missing or empty.
      */
     private String readAttributeOrNull(XMLStreamReader token, String attributeName) {
         if (token==null) return null; //dunno if that could happen. better test.
         String value = token.getAttributeValue("", attributeName);
         if (value == null) return null;
         value = value.trim();
         if (value.isEmpty()) return null;
         return value;
     }

Note: the class name MyInterceptor and the tag name myInterceptor don't have to match. You can name your tag anything you like. However, to avoid naming conflicts, it may be a good idea to use the same identifier as the class name, starting lower case.

(this will probably change:)
Tobias also writes: The spring bean definition creates one superfluous instance of the interceptor class, which is not used for anything else but to get a reference to the interceptor class.