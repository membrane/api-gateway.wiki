**Q: What is difference between Membrane ESB, Membrane Router and Membrane Service Proxy**

A: Membrane Service Proxy was renamed several times. Membrane ESB and Membrane Router are old names for the same project. The documentation and Web page will be updated to Membrane Service Proxy in the next couple of weeks.


**Q: Can *Membrane Service Proxy* host more than one Service Proxy?**

A: Yes. You can configure as many proxies as you want. In some installations there hundreds of service proxies.


**Q: How is a Service Proxy selected for an incoming Request?**

A: Starting at the top of the proxies configuration each service is matched against a request. The first service proxy that matches the request wins.


**Q: Based on what criteria are Services Proxies matched against incoming Requests?**

A: The selection can be based on:

* HTTP Method 
* Request URI
* Portnumber
* Hostname (from the HTTP header field hostname)
* IP address

All of the criteria have to match the request. If one criteria does not match Membrane will look for the next service proxy definition. If there is no match an error message will be returned.



**Q: Can one *&lt;serviceProxy&gt;* route Requests to more then one Service?**

A: Yes.


**Q: Should I use one *&lt;serviceProxy&gt;* for one Service?**

A: You can have one *&lt;serviceProxy&gt;* for one real service or you can have one *&lt;serviceProxy&gt;* for multiple real services. 

For example you can have a lot of REST resources and subresources at one host. All of those resources can be made available with just one *&lt;serviceProxy&gt;*.


**Q: Should I use one *&lt;soapProxy>* for one Web Service?**

A: Yes. Because you can specify only one WSDL for a *&lt;soapProxy>*.



**Q: What is a virtual Service?**

A: A virtual service is a proxy for a real service. A client of a virtual service can not tell the difference to the real service. You can setup virtual services using the *&lt;serviceProxy>* and *&lt;soapProxy>* configuration elements.

**Q: What benefits does a Virtual Service provide?**

A: See the list below

* It can provide access to a hidden real service
* Do monitoring
* Provide security e.g. encryption, or denial of service protection
* It can log messages
* Mediate between different protocols and formats (e.g. REST to SOAP conversion, message transformation using XSLT)


**Q: Does Membrane support WebDAV**

A: Yes. 

## Configuration

**Q: How to set a Proxy Server. I tried ___-Dhttp.proxyHost=proxyhostURL
-Dhttp.proxyPort=proxyPortNumber___ but it does not work?**

A: Configure your proxy server in the proxies.xml file as follows:

    <proxies>
      ...
      <global>
        <proxyConfiguration active="true"
                            authentication="false"
                            host="127.0.0.1"
                            port="2000"
                            password=""
                            username="" />
      </global>
    </proxies>

## Optimisation

**Q: What time should I use for the Connection Timeout in the HttpClient?**

A: A values a bit smaller than the value of the target servers.

## Errors and Exceptions ##

**Q: I see a log of "connection to server XXXX closed before ..." after I changed the loglevel to DEBUG**

A: This is normal keep alive behaviour. After the response is returned to the client the connection is kept open to serve a future request the server or client can close the connection which causes an exception on the other side.

**Q: I see a log of "client connection closed before ..." after I changed the loglevel to DEBUG**

A: Normal keep alive ...

**Q: How do I set an HTTP Header**

A: You can use a small Groovy script to set HTTP headers:

    <serviceProxy port="2000"> 
      <request> 
        <groovy> 
          exc.response.header.addHeader("MyCustomRequestHeader","my value" ) 
        </groovy> 
      </request> 
      <response> 
        <groovy> 
          exc.response.header.addHeader("MyCustomResponseHeader","my value" ) 
        </groovy> 
      </response> 
      <target host="thomas-bayer.com" port="80"/> 
    </serviceProxy> 

**Q: How to use Cross-origin Resource Sharing**

A: You can set the Access-Control-Allow-Origin HTTP header in a service proxy configuration.

    <request>
      <groovy>
      </groovy>
    </request>

**Q: I got ... sending an AJAX Request from my mobile App.**

A:

**Q: What is the Same Origin Policy?**

A: A JavaScript served from server Acan not a communicate with a service hosted on server B. This limitation can be migitated by cross-origin resource sharing.

**Q: Why doesn't Membrane show a request in the Web.Admin.Console after loading an URL?**

A: It is possible that your browser has already cached the ressource.
Try reloading the ressource using the following shortcuts:
* Safari: ALT + click reload or CMD + SHIFT + R while using a mac
* Firefox: SHIFT + click reload
* Chrome: SHIFT + F5 or CONTROL + F5
* IE: CONTROL + F5

**Q: How can I engage an Interceptor only for the Request or Response Flow?**

A: See the following proxy definition that only logs requests:

    <serviceProxy port="2000"> 
      <request> 
        <log/> 
      </request> 
      <target host="thomas-bayer.com" port="80"/> 
    </serviceProxy> 

## Development
**Q: How can I change the target destination from my custom interceptor?**

A: In Membrane's language, "target" is a host+port or an URL: It describes where requests are to be forwarded to. The "target" is statically configured in proxies.xml for each serviceProxy.

The "destination" property of the Exchange object tracks the exactly this information (=the URL where this Exchange's request is to be forwarded) during the Exchange's flow through the interceptors. The destination property is set during dispatching ("step 2" described below) and may be changed by the interceptors (as does, for example, the <rewriter> interceptor).

(See also http://www.membrane-soa.org/service-proxy-doc/4.0/architecture.htm . Note that there is an error in the graphic: the green "HTTP Server Handler" should be "rule matching".)


The usual Membrane setup contains a global interceptor chain (for 3.X versions explicitly in monitor-beans.xml, since 4.X in most cases implicitly in proxies.xml) of

1. ruleMatching - this is where the first serviceProxy (or proxy or soapProxy) is selected, whose filter criteria (port, path, etc.) match the incoming HTTP request.
1. dispatching - this is where the exchange's destination is set to the selected serviceProxy's target.
1. userFeature - this is where the selected serviceProxy's interceptor sub-chain is executed. (This is the part where in most cases custom configuration in proxies.xml comes into play.)
1. httpClient - this is where the request is actually forwarded to the exchange's destination.

The usual setup where you typically would want to change the exchange's destination property is in the serviceProxy's subchain which is executed in step 3.


For example:

    <serviceProxy port="8080">
      <request>
        <groovy>
          exc.destinations.clear()
          exc.destinations.add("http://myhost:1234/some/path")
          CONTINUE
        </groovy>
      </request>
    </serviceProxy>

This is basically the same thing as the <rewriter> interceptor does - except the <rewriter> computes the host and path based on a list of rules configured in proxies.xml.

The same can be done within a custom interceptor's handleRequest() implementation in Java.

In this example, the groovy interceptor is the only interceptor in this serviceProxy's interceptor sub-chain. It is therefore the only interceptor executed by the global userFeature interceptor in step 3.

Specifying a target for this <serviceProxy> does not make sense (and can simply be omitted), as the exchange's destination will always be discarded by the groovy interceptor.


Specifying more than one destination causes the httpClient (step 4) to fail-over to the second one (then the third one, and so on) if the previous one could not be reached.