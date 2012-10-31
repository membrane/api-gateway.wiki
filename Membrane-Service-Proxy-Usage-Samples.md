# Usage Samples

At this page we want to collect some sample configurations for the usage of Membrane Service Proxy.

## Providing access to Services and REST Resources behind a Firewall or NAT ##

By installing a Membrane Service Proxy in the DMZ you can route HTTP traffic from the Internet to internal servers. The following configuration show how to route traffic to *external.host.name* to an internal server listening on port 8080.

    <serviceProxy port="80" host="external.host.name">
        <target host="host.in.internal.network" port="8080" />
    </serviceProxy>

You can use SSL, BasicAuthentication, Text Message tokens (SMS Tokens), XML protecting and more to secure the routing into your internal network. Membrane Service Proxy works as *Application Level Gateway* for HTTP and can be used as a part of a firewall setup.


## Proxying and Securing a Subversion Repository

The Web Distributed Authoring and Versioning (WebDAV) extends the HTTP protocol. WebDAV can be used to access a subversion repository. Because Membrane Service Proxy can route WebDAV messages you can proxy your subversion installation and make it accessible from the Internet.

Sometimes the repository has to inform the client about an URL. This is done by the Destination HTTP header field. The URL used there are absolute and the host name will be that from your subversion installation and not from your proxy. Therefore the URLs in the header must be rewritten. 

The following configuration shows how a service proxy can be configured to do this rewriting.

	<serviceProxy port="443">
		<ssl>
			<keystore location="my.keystore" password="secret" keyPassword="secret" />
		</ssl>
		<request> <!-- workaround for absoluteURI in "Destination" header field, see WebDAV RFC 2518 section 9.3 -->
			<regExReplacer regex="https://predic8.com/" replace="http://192.168.2.102:8030/" target="header" />
		</request>
		<target host="192.168.2.102" port="8030" />
	</serviceProxy>

We will incorporate the rewriting into the [ReverseProxyingInterceptor](https://github.com/membrane/service-proxy/blob/master/core/src/main/java/com/predic8/membrane/core/interceptor/rewrite/ReverseProxyingInterceptor.java). So in the future you do not need the regExReplacer to proxy WebDAV. See https://github.com/membrane/service-proxy/issues/9