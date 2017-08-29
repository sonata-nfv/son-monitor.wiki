# Architecture

The SONATA monitoring framework collects and processes data from several sources, providing the developer the ability to activate metrics and thresholds in order to capture generic or service-specific behaviour. Moreover, the developer can define rules based on metrics gathered from one or more VNFs deployed in one or more NFVIs in order to receive notifications in real time. In general, the developer is able to subscribe to a message queue or he can get the alert notifications by email and/or SMS on his smartphone. Most importantly, monitoring data and alerts are also accessible through a RESTful API or directly accessing a websocket URL. The internal architecture of Monitoring Framework is depicted in the following figure.

<p align="center"><img src="https://github.com/sonata-nfv/son-monitor/wiki/images/son-mon-arch.png" width="75%" height="75%" />

### Data Collection 

In the implemented framework, there are four different types of sources for collecting data: 1) container exporter which runs inside the container of the VNFs to collect data from its performance, 2) VM exporter that collects data from Virtual Machines (VMs) hosting VNFs, 3) OpenFlow exporter which utilizes OpenDayLight API to collect data from the OpenFlow controller, and 4) OpenStack exporter that has also been developed as a software module that uses OpenStack API to collect data from all OpenStack components.

### Push Gateway

This component is part of the open source Prometheus monitoring solution that has been adopted and extended to cover the needs of SONATA Monitoring Framework. Push Gateway is utilized so that the exporters/sources use HTTP POST method to “push” monitoring data to the Push Gateway, while Prometheus server collects the data in a predefined time interval. The advantage of this approach is that in the case of the deployment of a new service, there is no need for the Prometheus monitoring server to search for data related to the newly deployed VNF, but rather collect them from the PushGateway. 

### Prometheus Monitoring Server

Prometheus is an open-source service monitoring system, based on time series database that implements a highly dimensional data model. A time series entry is identified by a metric name and a set of key-value pairs. Prometheus has a sophisticated local storage subsystem (LevelDB), which is essentially dealing with data on disk and relies on the disk caches of the operating system for optimal performance. Prometheus server is responsible for collecting the data and communicating with the time-series database for retrieving data upon request.

### Monitoring Manager

Monitoring manager is a Django-based server that offers RESTful APIs to the users with respect to the monitoring data of their instantiated 5G services, including: 1) the relation among services, network functions, NFVIs and users, 2) the ability to modify rules and thresholds during service/function runtime, 3) the reconfiguration of Prometheus server, 4) the ability to define the notification methods in case of alert generation, 5) the definition of a new websocket to get data in real-time and many other features

### Alert Manager

Alert Manager is responsible (along with the implementation of a message queuing mechanism, such as RabbitMQ) for sending notifications about firing alerts to the subscribed users. After this notification, the user can take advantage of the API to further investigate the fault or activate a websocket to receive real-time monitoring data.

### Websocker server

The implementation of websockets allows the user to collect streaming data from VNFs that have been deployed in the Service Platform. This is highly beneficial to the developers, as they would be able to monitor the performance of a new service in real environment. Prior to the establishment of a new websocket, the user must be aware of the metrics collected per VNF, the VNFs comprising his deployed Network Services and other related information and this information is already provided by the existing Monitoring Manager API framework. After selecting the VNF and the respective metrics to be send, the user requests the creation of a new websocket from the Monitoring Manager. After checking the validity of the request, the Monitoring Manager communicates with the Websocket server that creates and sends new URL for the user to connect to and where metric values are pushed into. 