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

A: A JavaScript served from serverAcan not a communicate with a service hosted on server B. This limitation can be mitijated by ross-origin resource sharing.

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