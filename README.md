# SolutionArchitect

## 1. Architecture Process
  **Define Functional Requirements:** Clarify business workflows, services and user interfaces\
  **Define Non Functional Requirements:** Establish measurable targets for performance, latency, throughput, load, data growth, concurrent users and availability\
  **Design for Quality attributes:** Ensure scalability, manageability, modularity, extensibility and testability\
  **Optimize Performance:** Address bottlenecks caused by queue build-up through efficient resource utilization



## 2. Software Engineering
Software Architecture focuses on the high-level structure of a system, including services, communication, scalability, security and reliability. Software Design focuses on the internal design of components using principles such as SOLID and Design Patterns

### &emsp; 2.1 Software Architecture

#### &emsp;&emsp; 2.1.1 Architecture Styles and Patterns

##### &emsp;&emsp;&emsp; 2.1.1.1 Layered Architecture
##### &emsp;&emsp;&emsp; 2.1.2.2 Microservices
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; Microservices is an architecture in which various functionalities are implementated as seperate, loosely coupled services that interat with each other using standard, lightweight protocol. Microservices transform tightly coupled applications into independently deployable business capabilities, improving resilence, accelerating innovation and enabling cost effective scalability. (Note: These benefits depend on effective service boundaries, fault isolation, automation and operational governance)\
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; Core principles of Microservices boundaries are Cohesion, Single Responsibility and Loose coupling\
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; Decomposition of Monolithic Application to Microservices\
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; Business Capability - Based Decomposition\
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; Subdomain-Based Decomposition (Domain-Driven Design)\
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; Migration of Monolithic Application to Microservices - Strangler Fig Pattern

##### &emsp;&emsp;&emsp;&emsp; 2.1.2.2.1 Microservices - Principles and Best Practices
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; Database per microservice principle\
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; DRY (Dont Repeat Yourself) in Mircoservices and shared libraries\
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; Structured autonomy for development teams\
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; Micro frontends architecture patterns

##### &emsp;&emsp;&emsp;&emsp; 2.1.2.2.2 Microservices - Characteristics of microservices
<table>
 <tr>
  <td>
   Componentization via services : modularity can be acheived
  </td>
  <td>
   Libraries - called directly within the process. Services - called by out-of-the-process mechanism (Web API, RPC). Using services instead of libraries makes our component - have independent deployment and well defined interface
  </td>
   </tr>
 <tr>
  <td>Organized around business capabilities</td>
  <td>With microservices, every service handles a well defined business capability. Motivation : quick development (single team for a service) and well defined boundaries</td>
 </tr>
 <tr>
  <td>Products not projects</td>
  <td>The goal is the deliver a working product (unlike a project where code is delivered). A product needs ongoing support and requires close relationship with the customer. The team is responsible for the microservice after the delivery too. Motivation : Increase customers satisfaction, change developer mindset</td>
 </tr>
 <tr>
  <td>Smart Endpoints and Dumb pipes</td>
  <td>Microservices systems uses dumb pipes - simple protocols. Strive to use what the web already offers. Usually REST API, the simplest API in existence. Motivation : Accelerate development, make the app easier to maintain. Direct connections between services not a good idea. Better use discovery service or a gateway. More protocols like GraphQL, gRPC</td>
 </tr>
 <tr>
  <td>Decentralized Governance</td>
  <td>Each team mekes its own decisions on the dev platform to use, databse etc. Motivation: Enables making the optimized technological decisions for specific service</td>
 </tr>
 <tr>
  <td>
   Decentralized Data Management
  </td>
  <td>
   With microservices, each service has own database. Motivation : Right tool for the right task - having the right DB is important. Encourages isolation. Most Controversial attribute of microservices is raise probles such as distributed transactions, data duplication, etc.,
  </td>
 </tr>
 <tr>
  <td>
   Infrastructure Automation
  </td>
  <td>
   For microservices, automation is essential. SHort deployment cycles are a must. Deployment cannot be done manually. There are lot of automation tools (Jenkins, Gitlab). Motivation: Short deployment cycles
  </td>
 </tr>
 <tr>
  <td>Design for failure</td>
  <td>With mocroservices, there are a lots of processes and a lot of network. THe code must assume failure can happen and handle it gracefully. Excessive logging and monitoring should be in place. Motivation : Increase systems reliability</td>
 </tr>
 <tr>
  <td>Evolutionary Design</td>
  <td></td>
 </tr>
</table>

##### &emsp;&emsp;&emsp; 2.1.2.3 Event-Driven Architecture
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; An "Event" represents a Fact, Change  or State Change that happens in a system and is always immutable. Unlike a request event, can be stored indefinitely and can be consumed multiple times by different services.

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; Request-Response Vs Event Driven\
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; Synchronous Vs Asynchronous\
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; Inversion of Control\
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; Loose Coupling

###### &emsp;&emsp;&emsp;&emsp;&emsp; 2.1.2.3.1 Use Cases and patterns of Event-Driven Architecture
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; Event Delivery Patterns\
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; Event Streaming Patterns\
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; Reliable Delivery\
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; Anomaly detection or pattern recognition\
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; Pub Sub\
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; Fire and Forget\
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; Infinite streams of events\
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; Broadcasting\
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; Buffering

###### &emsp;&emsp;&emsp;&emsp;&emsp; 2.1.2.3.2 Message Delivery Semantics in Event Driven Architecture
<table>
  <tr>
    <th>At-Most-Once</th>
    <th>At-Least-Once</th>
   <th>Exactly-Once</th>
  </tr>
  <tr>
    <td>Data Loss; Least overhead lowest latency</td>
    <td>Data loss is unacceptable ; data duplication is ok; increased latency</td>
   <td>Most difficult to acheive ; Increased latency</td>
  </tr>
</table> 

###### &emsp;&emsp;&emsp;&emsp;&emsp; 2.1.2.3.3 Distributed System Patterns
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; Saga Pattern - helps us perform a distribute transaction across different microservices and databases\
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; Command Query Responsibility Segregation (CQRS) Pattern - Useful with high frequency updates that require near real time query capabilities\
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; Event Sourcing - In certain  situations we need to know the current state and every previous state that lead to the current state

Circuit Breaker, Retry, Fallback, and Idempotency are resilence and reliability patterns used in distributed and microservices architectures. Circuit Breaker prevents cascading failures, Retry handles transient failuers, Fallback ensures graceful degradation, and Idempotency prevents duplicate processing.





##### &emsp;&emsp;&emsp; 2.1.2.4 Service-Oriented Architecture
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; App is built from the ground of sharing capability usually using a well defined API and the way to communicate with that API is by consuming services metadata. With SOA, every service advertises it capabilities and the way to consume them using a well defined metadata file (implemented using SOAP and WSDL). ESB claims to provide all of the cross cutting concerns of SOA based apps from authorization, authentication, routing, validation, monitoring etc.,
<table>
 <tr>
  <th>
   Pros
  </th>
  <th>
   Cons
  </th>
 </tr>
<tr>
 <td> Sharing data and functionality. Polygot between services </td>
 <td>ESB is complex and expensive. Very difficult to maintain ws-* protocol (inter-service communication is complicated and difficult to maintain).</td>
</tr>
</table>

##### &emsp;&emsp;&emsp; 2.1.2.5 Monolithic Architecture
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; All software components are executed in a single process. No distribution of any kind. Monoliths are often silos and do not expose ways to share data and functionality

<table>
 <tr>
  <th>
   Pros
  </th>
  <th>
   Cons
  </th>
 </tr>
<tr>
 <td> Easier to design (No network, No messaging mechanism, No queues, No cross processor debugging). Performance (No network hops, no serialization and deserialization layers, all calls are in process) </td>
 <td>Single technology platform. Need to upgrade the whole app. Inflexible deployment (whole app needs deployment). Ineffiecient compute resources (CPU, RAM). Codebase is large and complex. Organizations scalability and System Scalability</td>
</tr>
</table>

#### &emsp;&emsp; 2.1.2 System Architecture

##### &emsp;&emsp;&emsp; 2.1.2.1 Service Boundaries
##### &emsp;&emsp;&emsp; 2.1.2.2 API Design
API first a strategic architectural approach where APIs are treated as first class citizens and developed before any other application code or user interfaces are written. Core design principles are -\
&emsp;&emsp;&emsp;&emsp; Design before implementation\
&emsp;&emsp;&emsp;&emsp; The APIs as a contract\
&emsp;&emsp;&emsp;&emsp; Parralel development\
&emsp;&emsp;&emsp;&emsp; Abstracted capabilities

##### &emsp;&emsp;&emsp; 2.1.2.3 Service Communication
##### &emsp;&emsp;&emsp; 2.1.2.4 Service Discovery
##### &emsp;&emsp;&emsp; 2.1.2.5 API Gateway
&emsp;&emsp;&emsp;&emsp;&emsp; Load balancers ensure high availability and efficient traffic distribution, while API Gateways provide cenralized API management, security and governance across enterprise applications

https://github.com/suneelbayya/spring-reactive-gateways

##### &emsp;&emsp;&emsp; 2.1.2.6 Caching
&emsp;&emsp;&emsp;&emsp;&emsp; Brings data closer to its consumer so that its retrieval will be faster
<table>
  <tr>
    <th></th>
    <th>Reliability</th>
    <th>Performance</th>
  </tr>
  <tr>
    <td>Database</td>
    <td>High</td>
   <td>Good</td>
  </tr>
  
  <tr>
    <td>Cache</td>
    <td>Poor</td>
    <td>Excellent</td>
  </tr>
  
</table>

&emsp;&emsp;&emsp;&emsp;&emsp; **Cache Types** \
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; 1. In-Memory, In-Process Cache: Existing libraries, can be easily implemented using static concurrent collection, great performance, size is limited to the process memory \
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; 2. Distributed Cache: External product, data is stored in seperate process, provides interface for accessing the data, size virtually unlimited and auto nodes synching (not the best performance and stores primitive types)
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;

##### &emsp;&emsp;&emsp; 2.1.2.7 Messaging

<table>
  <tr>
    <th></th>
    <th>REST API</th>
    <th>HTTP Push</th>   
    <th>Queue</th>
    <th>File and DB based</th>
  </tr>
  <tr>
    <td>Performance</td>
    <td>Very fast</td>
   <td>Excellent</td>
   <td>Not so good</td>
   <td>Not so good</td>
  </tr>
  
  <tr>
    <td>Message Size</td>
    <td>Same as HTTP limitations</td>
   <td>Limited</td>
   <td>Technically unlimited</td>
   <td>Unlimited</td>
  </tr>
  
  <tr>
    <td>Execution Model</td>
    <td>Request Response</td>
   <td>Websocket Long Polling</td>
   <td>Polling</td>
   <td>Polling</td>
  </tr>
  
  <tr>
    <td>Feedback and Reliability</td>
    <td>Immediate feedback</td>
   <td>None</td>
   <td>Very reliable</td>
   <td>Very reliable</td>
  </tr>
  <tr>
    <td>Complexity</td>
    <td>Extremely easy</td>
   <td>Extremely easy</td>
   <td>Requires training and setup</td>
   <td>Requires training and setup</td>
  </tr>
  
  <tr>
    <td>Useful For</td>
    <td>Traditional web apps</td>
   <td>Chat, Monitoring</td>
   <td>Complex system with lots of data where order and reliability are top priority</td>
   <td>Complex system with lots of data. Better use queues</td>
  </tr>
  
</table>


##### &emsp;&emsp;&emsp; 2.1.2.8 Logging and Monitoring
##### &emsp;&emsp;&emsp; 2.1.2.9 Security

### &emsp; 2.2 Software Design

#### &emsp;&emsp; 2.2.1 SOLID principles
 &emsp; SOLID principles enable the design of flexible, maintainable and scalable software by promoting high cohesion, loosing coupling and dependency on abstractions rather than implementations.

 <table>
  <tr>
    <th>Principle</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>Single Responsibility</td>
    <td>A component or class should have only one responsibility and one reason to change.</td>
  </tr>
  
  <tr>
    <td>Open Closed</td>
    <td>Component should be open for extension but closed for modification.</td>
  </tr>
  
  <tr>
    <td>Liskov Substitution</td>
    <td>Subclasses should be replaceable for their parent classes without breaking functionality</td>
  </tr>
  
  <tr>
    <td>Interface Segregation</td>
    <td>Client should not depend on interfaces they do not use</td>
  </tr>
  
  <tr>
    <td>Dependency Injection</td>
    <td>High-level and low-level modules should depend on abstractions, not concrete implementations </td>
  </tr>
</table>

#### &emsp;&emsp; 2.2.2 Design Patterns
 &emsp; Design Patterns are proven software design solutions that help to solve recurring design problems. For example, Factory pattern simplifies object creation, Repository pattern abstracts data access, Facade pattern hides system complexity behind a simple interface, and Command Pattern encapsulates actions as objects for flexible execution. Together, they improve maintainability, scalability and loose coupling in enterprise applications.
## 3. Gen AI and Agentic AI

## 4. Programming Languages

### 4.1 Java
#### 4.1.1 Java Versions

https://github.com/suneelbayya/Java8Features

#### 4.1.2 Spring framework
#### 4.1.2 Spring Boot
&emsp; Spring Boot provides a opinionated configuration through auto configuration. @SpringBootApplication contains three annotations -\
&emsp;&emsp;&emsp; @SpringBootConfiguration\
&emsp;&emsp;&emsp; @EnableAutoConfiguration\
&emsp;&emsp;&emsp; @ComponentScan - All classes in the package\
https://github.com/suneelbayya/shoppingcartservice \
https://github.com/suneelbayya/userservice \
https://github.com/suneelbayya/productservice \
https://github.com/suneelbayya/supplierservice \
https://github.com/suneelbayya/dashboardservice

##### 4.1.2.1 Spring Boot Features
&emsp;&emsp;&emsp; Spring Boot Auto configuration looks at frameworks available on the CLASSPATH and existing configuration for the application. Based on these, Spring Boot provides basic configuration needed to configure the application with these frameworks. This is called Auto Configuration and it is done through spring-boot-autoconfigure.jar\
&emsp;&emsp;&emsp; Spring Boot External Configuration - We can configure the spring boot application using application.properties or application.yaml. We can define custom application properties using @Configuration properties\
&emsp;&emsp;&emsp; Spring Boot profiles allows us to have different configuration for different  environments. Used to configure resources - databases. queues and external services

##### 4.1.2.2 Spring Boot Features
###### 4.1.2.2.1 Injection
<table>
  <tr>
    <td>Field Injection</td>
    <td>Avoid field injection when possible, as it can lead to issues with testability, immutability and hidden dependencies</td>
  </tr>
    <tr>
    <td>Setter Injection</td>
    <td>Use setter injection for optional dependencies only and avoid it for mandatory dependencies</td>
  </tr>
  <tr>
    <td>Constructor Injection</td>
    <td>Use constructor injection for mandatory dependencies to ensure clear, immutable, and testable code</td>
  </tr>
</table>

###### 4.1.2.2.2 Qualifiers, Primary
###### 4.1.2.2.3 Lazy Initialization
&emsp;&emsp;&emsp; By default, when the application starts, all the beans are initialized and spring will create an instance of each bean. Instead of creating all beans upfront, we can specify lazy initialization by adding @Lazy annotation to a given a class. A bean will be initialized in the following cases (it is needed for dependency injection or it is explicitly requested)\
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; spring.main.lazy-initialization = true (Lazy Initialization - Global configuration)
###### 4.1.2.2.4 Bean Scopes
&emsp;&emsp;&emsp; Scope refers to the life cycle of a bean (How long does the bean live?, How many instances are created ?, How is bean shared)
<table>
 <tr>
   <th>Scope</th>
   <th>Description</th>
 </tr>
  <tr>
    <td>Singleton</td>
    <td>Create a single shared instance of the bean. Default scope</td>
  </tr>
    <tr>
    <td>Prototype</td>
    <td>Creates a new bean instance for each container request</td>
  </tr>
  <tr>
    <td>Request</td>
    <td>Scoped to a HTTP web request. Only used for web apps</td>
  </tr> 
  <tr>
    <td>Session</td>
    <td>Scoped to a HTTP session. Only used for web apps</td>
  </tr>
    <tr>
    <td>application</td>
    <td>Scoped to a web app servlet context. Only user for web apps</td>
  </tr>
  <tr>
    <td>websocket</td>
    <td>Scope to a web socket. Only used for web apps</td>
  </tr> 
  <tr>
    <td></td>
    <td>@Component\
    @Scope(ConfigurableBeanFactory.SCOPE_PROTOTYPE)\
    public class someclass{}</td>
  </tr>
</table>

###### 4.1.2.2.5 Bean Lifecycle Methods
&emsp;&emsp;&emsp; container started -> bean instantiation -> dependency injection -> internal spring processing -> your custom init method (@PostConstruct) -> Bean is ready to USE -> container shut down -> @PreDestroy -> Stop\

###### 4.1.2.2.6 Java Config Bean
&emsp;&emsp;&emsp; @Bean - to make an existing third party class available to spring framework (AWSS3Client)

##### 4.1.2.3 JDBC, JPA, Hibernate
&emsp;&emsp;&emsp; JPA/Hibernate uses JDBC for all database communication. These are an abstraction layer on top of HDBC
<table>

 <tr>
    <td>JPA</td>
    <td>Jakarta Persistence API - Stanadard API for ORM. Only a specification that defines set of interfaces and requires a implementation to be usable</td>
  </tr>
    <tr>
    <td>Hibernate</td>
    <td>Default implementation of JPA in springboot. A framework for persisting / saving java objects into DB. Hibernate handles all the low level SQL and  provides the Object-to-Relational Mapping (ORM)</td>
  </tr>

 </table>

 ##### 4.1.2.3 Spring Security
 &emsp;&emsp;&emsp; Spring security defines a framework for security. Implemented using servlet filters in the background -
 &emsp;&emsp;&emsp;&emsp;&emsp;&emsp; Basically, servlet filters are used to pre-process / post-process web requests. Servlet Filters can route web requests based pn security logic. Spring provides a bulk of security functionality with servlet filters
 &emsp;&emsp;&emsp;&emsp;&emsp;&emsp; Using Spring security, we can do Authentication and Authorization through - In memory, JDBC, LDAP and Custom / Pluggable. Spring provides - 
<table>

 <tr>
    <td>Declarative Security</td>
    <td>Define application security constraints in configuration. Provides seperation of concerns between application code and security (All Java config : @Configuration)</td>
  </tr>
    <tr>
    <td>Programmatic Security</td>
    <td>Spring Security provides an API for custom application coding. Provides greater customization for specific app requirements</td>
  </tr>

 </table>
 
## 5. Security
### 5.1 HTTP Vs HTTPS
&emsp;&emsp;&emsp; HTTP is vulnerable with Men In The Middle Attack (MITM)
### 5.2 JSON Web Token (JWT)
&emsp;&emsp;&emsp; JWT is an open statndard that defines a compact and secure way of transmitting information between two parties. Session-based authentication maintains user authentication state on the server, whereas JWT based authentication uses signed tokens that services can validate independently. Sessions simplify centralized revocation, while JWTs support scalable, distributed authentication.
### 5.3 OAuth
&emsp;&emsp;&emsp; OAuth 2.0 is an authorization framework that enables secure, token-based access to APIs without sharing user credentials
### 5.4 Security Asserting Markup Language (SAML)
&emsp;&emsp;&emsp; SAML is an open source standard xml based for exchanging authenticated and authorization data between two parties i.e. identity provider and service provider. SAML enables SSO.

## 6. Cloud
### 6.1 Containers
&emsp;&emsp;&emsp; Containers are light weight, standardized ways of being able to package of application code and its dependencies. Key difference when compared with virtual machines powered by hypervisors is that allocation happens at the OS level. This means that containers can start up faster and they are light weight.

### 6.2 Container Orhestration - Kubernetes
https://github.com/suneelbayya/kubernetes-practice \
https://github.com/suneelbayya/VOTING-APPS-DEMO 

&emsp;&emsp;&emsp; Kubernetes is an orchestration tool allowing you to run and manage containers at scale and comes with a host of complexities. In the context of Kubernetes, a pod is just one or more containers, POD is a logical grouping. Kubernetes is - 
<table>

 <tr>
    <td>Self-Healing</td>
    <td>Automatically detects and replaces failed containers</td>
  </tr>
  
  <tr>
    <td>Autoscaling</td>
    <td>Supports horizontal pod scaling, vertical pod scaling, and cluster node scaling</td>
  </tr>
  
   <tr>
    <td>Service Discovery and Networking</td>
    <td>Kubernetes abstracts this into something called a service. Essentially what you can do is give it a selector and say look pick all the pods with a specific name and call it a service</td>
  </tr>
  
  <tr>
    <td>Secret Management</td>
    <td>Securely manages sensitive configuration data</td>
  </tr>
  
  <tr>
    <td>Automatic rollout</td>
    <td>Enables controlled application updates with minimal downtime</td>
  </tr>

 </table>

&emsp;&emsp;&emsp; Kubernetes follows a Control Plane and Worker Node architecture. The Control Plane manages cluster state, scheduling, and orchestration through components such as the API Server, etcd, Scheduler and Control Manager. Worker Nodes execute application workloads using Kubelet, a container runtime, and networking components. Applications run inside Pods, which contain multiple containers, including sidecars. Kubernetes continously reconciles actual cluster state with desired state to provide scalability, resilience and automated recovery.

&emsp;&emsp;&emsp; **Pods** which are deployed and managed by deployments. And then, facilitating access to the pods created by **deployments** using **services**. These are 3 major components working together with Kubernetes master and all the worker nodes to allow you to redefine the devops workflow for deploying your applications into managed k8s service

### 6.3 Helm
&emsp;&emsp;&emsp; Helm is a package manager for Kubernetes that simplifies application deployment, configuration, dependency and lifecycle managment using reusable packages called Helm Charts


## 7. Gen AI and AI Agents 
https://github.com/suneelbayya/langchain-searchagent \
https://github.com/suneelbayya/langchain-project-helloworld \
https://github.com/suneelbayya/modelcontextserver \
https://github.com/suneelbayya/mcpclient \

&emsp;&emsp;&emsp; Generative AI refers to AI systems that can create new content rather than just analyzing existing data. Three pillars that made Gen AI possibles - \
<table>
 <tr>
  <td>Algorithms</td>
  <td>Tranformer architecture revolutionized processing of long text passages.</td>
 </tr>
 <tr>
  <td>Data explosion</td>
  <td>Explosion of digital data (website, code repositories, and other text provided raw material for training Gen AI systems</td>
 </tr>
 <tr>
  <td>Computing power</td>
  <td>Massive increases in computational power (chips like GPUs) made it possible to train these models on all the data</td>
 </tr>
</table>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; How Gen AI works - \
<table>
 <tr>
  <td>Pre-training</td>
  <td>Models analyze billions of text examples, learning to predict what comes next.</td>
 </tr>
 <tr>
  <td>Fine-tuning</td>
  <td>Models are refined to follow instructions, be helpful and avoid harmful text</td>
 </tr>
 <tr>
  <td>Deployment</td>
  <td>Users provide prompts, and the model generates responses based on the prompts and patterns it learned during the training</td>
 </tr>
</table>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; -
<table>
 <tr>
  <th>Key capabilities</th>
  <th>Current limitations</th>
 </tr>
 <tr>
  <td>Versatile language skills. General purpose abilities. Learning from examples. Connecting to external tools and data.</td>
  <td>Knowledge cutoff fate. Potential inaccuracies (hallucinations), Context window constraints, Challenges with complex reasoning and math.</td>
 </tr>
</table>
&emsp;&emsp;&emsp; Gen AI answers questions. AI Agents solve problems. AI agents open up countless possibilities for organizations of every size and sector, but implementing them requires careful consideration of architecture pattern, cost management and operational governance. \
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; AI agents offer - \
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; - Open-ended problem solving \
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; - Dynamic decision making \
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; - Complex multistep process where the path forward isn't predetermined

### 7.1 AI Agents
#### 7.1.1 Agent design best practices
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; - 1) Start simple, scale intelligently \
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; - 2) Choose the right model for the job - The key is balancing three factors : capabilities, speed and cost \
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; - 3) Practice modular design : Agent modularity, for example might levergae a composition pattern where \
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; - Prompts are defined in centralized configuration files or libraries \
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; - Tools as discrete resusable modules \
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; This composite pattern might have seperate modules web search, database queries, email composition, along with prompt templates for different reasoning styles (analytical, creative, technical) or for different roles. \
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; As new AI capabilities emerge, a componentized agent architecture offers natural integration points without system-wide refactoring \
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; - 4) Extend capabilities with Agent skills: Agents skills provide a structured way to equip your agents with specialized knowledge, workflows and tool integrations. When to use skills - \
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; - Domain specific expertise \
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; - Standard workflows your organization has refined \
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; - Specialized tool integrations (databases, APIs, internal systems)\
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; - Industry specific best practices and compliance requirements \
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; - 5) Build observation systems that explain themselves. We need the visibility into prompt chains, model decision paths, retrieval contexts, token consumption and the entire reasoning workflow

#### 7.1.1 Agent Architecture Patterns
<table>
  <tr>
    <td>Single Agent System</td>
    <td>An AI powered agent operates in a continous loop: perceive the environment, decide next step and act to accomplish a goal</td>
   <td>Architecuture overview: The core components of a Single Agent System include: An AI model that serves as the reasoning engine. A prompt that defines the agents roles and responsibilities. A tool kit of integrations that enable the agent to interact with external system and perform specific functions. Skills also provide additional layer of capability equipping agents with specialized domain knowledge, workflows and best practices that extend beyond their base training</td>
   <td>When to use: Single agents excel when tackling open ended problems where the path forward is not clear</td>
   <td>When to avoid: when you need to get the perfect answer on the first try, 100% of the time</td>
  </tr>
  
  <tr>
    <td>Multi-agent systems</td>
    <td>Rather than one AI model handling everything tasks are decomposed, distributed, and executed across multiple agents, often with distinct expertise for specific type of queries</td>
   <td>Architecture overview: Multiple agents with specialized capabilities work towards common goals. This might involve orchestrators delegating to specialists or hierarchial structures where senior agents manage sub agents. Communication happens directly between agents through shared memory and message queues that coordinate their efforts. Agent skills can also be strategically distributed across agents to create deep specialization</td>
   <td>When to use: Tasks involve open ended problem where it is difficult to predict the steps in advance and require the flexibility to pivot or explore tangential connections as the invetigation unfolds. You need specialized expertise that would overhelm a generalist agent, research shows single agents fall off sharply when there are two or more distractor domains. Problems demand broad based queries that involve pursuing multiple indenpendent direction simultaneously where parallel processing provides substantial performance gains</td>
   <td>when to avoid:</td>
  </tr>

</table>

##### 7.1.1.1 Multi-agent architecture patterns
&emsp;&emsp;&emsp; Multi agent system organize around two fundamental concepts
<table>
 <tr>
  <td>Centralized Systems</td>
  <td>Employ hierarchial patterns where a central supervisor intelligently delegate tasks to specialized agents, creating clear chain of responsibility that mirror effective human organizational structures. These hierarchial systems are known by various names such as supervisory, orchestrator or routing patterns. In Hierarchial or Supervisory systems, supervisor agents analyzes incoming requests, routes them to appropriate specialistss and synthesizes responses, creating a clear chain of responsibility that scales effectively with organizational complexity. In this systems, individual sub agents are treated as tools, where a supervisor agent uses a tool calling model to decide which agent tools to invoke</td>
  <td>Implementation variations differ in how they balance coordination overhead with response quality. 
  1. Full Orchestration - Systems maintain complete supervisory control over user interactions and task execution
  2. Routing focussed - Implementations specialize in delegation decisions, potentially handing off user communication to specialist agents
  3. Hybrid coordination - Approaches selectively involve supervisors based on task complexity
  </td>
  <td>Key Challenge : context management : The context complexity manifests as context window overflow , degraded reasoning performance, and coordination failures between agents. Successful implementations need solid context management strategies. Context editing - automatically clears stale tool calls and results when you approach token limits while keeping conversation flow intact, and memory tools let your agents store and retrieve information outside the context window through file based systems that persist across sessions. You should also consider having your tools include pagination, range selection, filtering and truncation with sensible defaults, capping responses at mangeable sizes to prevent context exhaustion</td>
 </tr>
 <tr>
  <td>Collaborative Systems</td>
  <td>Collaborative patterns emphasize peer to peer interaction where agents communicate directly, negotiate roles dynamically, and collectively solve complex problem through distributed intelligence. The key differentiator is that coordination emerges from agent interactions rather than being imposed by a central authority</td>
  <td>Implementation variations differ in how agents coordinate and share context. 
  1. Group Chat Orchestration - enables multiple agents to solve problems, make decisions, or validate work by participating in a shared conversation thread where they collaborate through discussion
  2. Event driven coordination - uses events as shared language, acting as structural updates that enable agents to interpret instructions, share context and coordinate tasks
  3. Blackboard architectures - provides shared knowledge repositories where all agents can read from and write to a central knowledge repository acting as collective memory 
  </td>
  <td>Key challenge : communication complexity and emergent behavior unpredictability. Frequent communication between agents leads to increased computational costs and complexity, while multi-agent have emergent behaviors that arise without specific programming where small changes can unpredictably affect how agents behvae.</td>
 </tr>
</table>

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; Supporting centralized and decentralized architecture patterns are agentic workflows, which provide structured orchestration for multistep process, defining the sequence and conditions under which agents execute taks across distributed environments. The core distinction lies in their coordination philosophy : Centralized versus distributed autonomy versus structured orchestration. Organizations frequently combine these patterns to create robust, scalable solutions that match their specific business requirements. \
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; Agentic Workflows - These define the structure of how agents operate, including how they communicate, handoff tasks, and collaborate towards shared objectives. Unlike the dynamic behavior of individual agents, workflows are predefined and static. \
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; The agent workflow patterns are Sequential workflows, Parallel workflows and Evaluator-Optimizer workflows. The emerging agent workflow patterns are Agent pattern (Dynamic agent generation) and Network or peer-to-peer systems

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; Decision framework : The critical challenge is selecting the right approach for specific constraints: budget, timeline, complexity and risk tolerance
<table>
 <tr>
 <td>What level of control do you need ?</td>
 <td>High Control Requirements : Regulatory compliance, financial transactions, safety-critical operations. Start with single agents or sequential workflows
 Moderate Control Requirement : Customer support, content creation, data analysis. Consider hierarchial multi-agent systems. Low Control Requirements : Research, brainsorming, complex analysis. Collaborative multi-agent systems become viable</td>
 </tr>
 <tr>
  <td>
   How complex is your problem ?
  </td>
  <td>
   Single domain problems : answering product questions, processing returns, generating reports. Single agents handles these efficiently.
   Multi-domain but predictable problems : Employee onboarding, compliance workflows, standard analysis tasks. Sequential or parallel workflows.
   Complex, open-ended problems : Strategic analysis, research projects, system troubleshooting - Multi agent architecture
  </td>
 </tr>
 <tr>
  <td>What are your resource constraints ? </td>
  <td>Limited budget or tokens : Single agents or carefully designed parallel workflows.
  Time-to-market pressure : Start with single agents, plan an evaluation path. 
  Long term strategic initiative : Design for modular evaluation.</td>
 </tr>
 <tr>
  <td>Do you need a domain expertise ?</td>
  <td>Single domain with established workflows : Single agent with specialized skills. 
  Multiple distinct domains requiring coordination : Multi agent systems with specialized skills</td>
 </tr>
</table>

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; Common hybrid patterns - \
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; Hierarchial systems with parallel processing \
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; Sequential workflows with dynamic routing \
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; Single agent with multi-agent escalation

## 8. 
### 8.1 RabbitMQ
&emsp;&emsp;&emsp; RabbitMQ is the open source implementation of Advanced Messaging Queuing Protocol (AMQP). It provides a robust and flexible messaging platform designed to onteroperate with other messaging systems. Rabbit MQ allows multiple connection channels inside a single TCP connection in order to remove the overhead of opening a large number of TCP connections to the message broker.
<table>
  <tr>    
    <th></th>
    <th>Description</th>
  </tr>
  <tr>
    <td>Exchange</td>
    <td>Actual AMQP elements where messages are sent at first. Take a message and routes into one or more queues. Routing algorithm decides where to send messages from exchange. Routing algorithms depends on the exchange types and rules called "bindings". Bindings are simply used to bind exchanges to queues for message delivery. Four Exchange types are Direct Exchange, Fanout Exchange, Topic Exchange and Headers Exchange</td>
  </tr>
  
  <tr>
    <td>Queue</td>
    <td>Queues are final destinations in RabbitMQ before being received by subscribers. The properties of queues are Name (The name of the queue), Durable (Either persist the queue to the disk or not), Exclusive (Delete the queue if not used anymore) and Auto-Delete (Delete the queue when consumer unsubscribes)</td>
  </tr>
  
  <tr>
    <td>Topics</td>
    <td>Topics are simply the "subject" part of the messages. Defined as routing_key for message grouping. Topic exchanges are defined using topics for message delivery.</td>
  </tr>

  
  <tr>
    <td>Bindings</td>
    <td>Rules that exchanges use route messages to queues. May have an optional routing key attribute used by sime exchange types. So the routing key acts like a filter. If a message cannot be routed to any queue (there are no bindings for the exchange it was published to) it is either dropped or returned to the publisher, dependening on the message attributes the publisher has set.</td>
  </tr>
</table>

### 8.2 Kafka
### 8.3 Camunda
https://github.com/suneelbayya/camunda8.zeebeclient.springboot \
https://github.com/suneelbayya/camunda8.modeler.bpmndmn \
https://github.com/suneelbayya/camunda8.orchestrationrestapi.consumers \
https://github.com/suneelbayya/camundapractice 


&emsp;&emsp;&emsp; Camunda is an enterprise-grade process orchestration platform that enables organizations to design, automate, execute, and monitor end to end business processes. It uses BPMN and DMN standards to orchestrate workflows, integrate applications and services, automate business decisions, and manage human tasks, enabling greater operational efficiency, scalability and business agility.

<table>

<tr>
    <th>Feature</th>
    <th>Camunda 7</th>
    <th>Camunda 8</th>
  </tr>

 <tr>
    <td>Architecture</td>
    <td>Centralized, monolithic</td>
    <td>Distributed, cloud-native</td>
  </tr>
  
  <tr>
    <td>Scalability</td>
    <td>Limited by database architecture</td>
    <td>Unlimited horizontal scalability</td>
  </tr>
  
   <tr>
    <td>Deployment</td>
    <td>Manual configuration required</td>
    <td>Simplified with Docker or Helm charts</td>
  </tr>
  
  <tr>
    <td>Resilence</td>
    <td>Prone to single points of failure</td>
    <td>Highly resilient with Kubernetes</td>
  </tr>
  
  <tr>
    <td>Cloud Support</td>
    <td>Basic</td>
    <td>Full cloud-native support</td>
  </tr>

 </table>

&emsp;&emsp;&emsp;  Camunda 8 introduces a distributed workflow execution model powered by Zeeba, its light weigh workflow engine.

#### 8.3.1 Camunda Components

##### 8.3.1.1 Orchestration Cluster
