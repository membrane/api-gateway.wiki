**Q: What is difference between Membrane ESB, Membrane Router and Membrane Service Proxy**

A: Membrane Service Proxy was renamed several times. Membrane ESB and Membrane Router are old names for the same project. The documentation and Web page will be updated to Membrane Service Proxy in the next couple of weeks.


**Q: Can I 

A: 


**Q: Can one *&lt;serviceProxy&gt;* proxy more then one Service?**

A: Yes.


**Q: Should I use one *&lt;serviceProxy&gt;* for one Service? **

A: 


**Q: Should I use one *&lt;soapProxy>* for one Web Service? **

A: Yes. Because you can specify one WSDL for a *<soapProxy>*.



**Q: What is a virtual Service?**

A: A virtual service is a proxy for a real service. A client of a virtual service can not tell the difference to the real service. You can setup virtual services using the *<serviceProxy>* and *<soapProxy>* configuration elements.

**Q: What benefits does a Virtual Service provide? **

A: See the list below

* It can provide access to a hidden real service
* Do monitoring
* Provide security e.g. encryption, or denial of service protection
* It can log messages
* Mediate between different protocols and formats (e.g. REST to SOAP conversion, message transformation using XSLT)


**Q: Does Membrane support WebDAV**

A: Yes. 