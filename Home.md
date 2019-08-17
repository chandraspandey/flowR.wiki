FlowR is a purpose built framework for developing reactive ecosystem in edge computing components in context of orchestrated process flow in distributed computing. The remarkable departure of approach is in the context of not constraining reactivity to client or server side computing but balancing the needs to be use case driven solution. As the volume of data processing increases there is always a trade-off between complexity & usability in large scale applications, therefore the framework approach provides the modularity for client & server component development with event driven architecture. The information flow is the central theme of the framework to provide the data flow with possible, leveled enrichment of event information at logical end points of Adapters & Notification Dispatchers for Upstream &  Downstream information flow across different applications, processes & workflows. Adapters & Notification Dispatchers in turn can also act as local hub for information propagation to spoke use cases. This provides right level of loose coupling between diverse set of components for flexible adoption. The framework is developed to address the needs to address heavy duty data aggregation, composition, notification & distribution in intra process communications &
Enterprise workflow for applications with evolutionary traits and not just app interaction design. It provides both state full, stateless & mix in characteristics which resides at client & server side components via promises with the definition of reactive Subject & Target as logical end points.

(![FlowR event processing](https://github.com/chandraspandey/flowR/blob/master/flowr_event_processing.png))
 
Version 1.0 Release provides reference implementation of promise as state change machine for following types:
1. Promise. (Synchronous use cases)
2. Deferred Promise. (Asynchronous use cases)  
3. Phased Promise. (Asynchronous phased change event use cases) 
4. Scheduled Promise. (Asynchronous negotiated call back change event use cases) 
 
It provides concrete implementation in memory event pipelines that provides loss less event flow by design & decouples the client subscriptions and server side publications with layer of abstraction as piped data flow. This in turn provides the ability for differential processing possibilities both at server & client end based on event priority & severity as defined by custom implementation of Scale as logical construct of communication between client & server side application components.

Client & server abstraction layers leverage the concept of end points as URL's for intercommunication & data propagation across nodes. The framework provides built in mechanism back pressure handling, high availability & circuit breaking functionalities for high volume of event flow in distributed computing. The framework is open at both the ends for custom client & server development with standardization of process with built in scale with usage of node base URL based end points. Substantial efforts has been taken to maintain 90+% of process & component re usability. 

![FlowR Pipeline processing](https://github.com/chandraspandey/flowR/blob/master/flowr_pipeline_processing.png)

The framework provides basic Node based IO implementation for rich use case specific instrumentation which may require additional read & write operation when multiple hops is design choice for upstream & downstream data enrichment. Node Client & Node Server IO operations are instrumented as an abstraction layer for decoupled data pipelines for loss less operations. It also provides custom definitions for metrics & external integration via data flow pipelines. It also provides interface definitions, security, and job for custom implementation at the logical end points.

Additional instrumentation for IoT aggregation & collector use cases to be added for value added analytics & complex events processing for 6G era.  

Version 2.0 Roadmap:
1.	Map Promise, Stream Promise, Stage Promise etc.
2.	Complex Event Processing.
3.	Rich processing support for native operation for binaries for image, audio & video files as node functionalities.
4.	Rich Node level implementation for cluster level participation.
5.	Many more integrations.



