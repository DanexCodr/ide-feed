Apache Juneau 10.0.0 is a major release and a complete modernization of the framework. It requires Java 17, adds the CBOR, Hjson, HOCON, JSONL and Protobuf text formats, adds streaming and converter APIs, and hardens security defaults. This release folds in the never-shipped 9.5 version. Juneau is a lightweight, open-source Java toolkit for serializing Java objects into dozens of data formats and building self-documenting REST APIs and microservices. It is a framework that combines object marshalling, web services, and configuration tools. It has a universal REST server and client APIs for creating Swagger-based self-documenting REST interfaces. Using Juneau, developers can serialize any Java object to 38 formats including JSON, XML, HTML, YAML, CSV, MessagePack, and RDF using one API, then serve it over REST. The universal REST server and client APIs handle content negotiation automatically and generate interactive Swagger/OpenAPI documentation directly from Java code, and it also has standalone microservices that pair Juneau's REST framework with embedded Jetty or Tomcat servers. Juneau also has support for the Model Context Protocol (MCP) to expose REST resources as AI tools, as well as built-in fluent testing assertions and large-dataset streaming. The MCP module family is split into revision-neutral cores plus thin adapters per protocol revision, so avoiding pulling in dependencies that aren't relevant to your deployment.  The latest version of Juneau has a new RestClient that is the standard default. It is transport-agnostic and uses pure JDK types (java.net.http.HttpClient) out of the box with no direct Apache HttpClient types in its API signatures. Developers can also can swap underlying transports (such as OkHttp, Jetty, or Apache HttpClient 5) without rewriting client code. This version adds more data formats, with new built-in serialisation and parsing support for CBOR, Hjson, HOCON, JSONL (JSON Lines), and Protobuf text formats. New view-based bean projections mean developers can declare named views on bean properties then pick an active view per serialise or parse call, emitting or consuming only the matching fields.  A live typed-tree wrapper facade has been added for MarshalledNode, with full JSON-Pointer navigation (at, find, set, and remove). There are also new Spring-style @ConfigProperties that provide an annotation that maps an entire configuration prefix directly onto every field of a POJO in a single pass. Apache Juneau 10 is available now.

#### More Information

[Juneau Website](<https://juneau.staged.apache.org/>) [Juneau On GitHub](<https://github.com/apache/juneau>)

#### Related Articles

[Apache Shiro 2.0 Released](<https://www.i-programmer.info/news/80-java/17058-apache-shiro-20-released.html>) [Java API for RESTful Web Services 2.1 Released](<https://www.i-programmer.info/news/80-java/11077--java-api-for-restful-web-services-21-released.html>) To be informed about new articles on I Programmer, sign up for our [weekly newsletter](<https://www.i-programmer.info/edit-profile.html?layout=form>),[ ](<https://s3.amazonaws.com/com.alexa.toolbar/atbp/hfdfGO/download/index.htm>)subscribe to the [RSS feed](<https://www.i-programmer.info/component/ninjarsssyndicator/?feed_id=3&format=raw>) and follow us on [Facebook](<http://www.facebook.com/pages/iProgrammer/127140977307932#%21/pages/iProgrammer/127140977307932?v=wall>) or [Linkedin](<http://www.linkedin.com/company/i-programmer>). | 

* * *

[GitHub Copilot App for Beginners - The Course ](<https://www.i-programmer.info/news/90-tools/19290-github-copilot-app-for-beginners-the-course-.html>)  
17/11/2026  
**GitHub Copilot App for Beginners** is a free, hands-on course, designed to teach developers how to direct, supervise, and review AI coding agents using the desktop GitHub Copilot App.   

---  

* * *

[What Happened At JCON Europe 2026](<https://www.i-programmer.info/news/80-java/19299-what-happened-at-jcon-europe-2026.html>)  
20/11/2026  
JCON Europe, the annual, community-driven conference for Java developers organized by Java User Group Oberpfalz and JAVAPRO Magazine, took place in Cologne, Germany, from April 20–23. We provide an [ ... ]