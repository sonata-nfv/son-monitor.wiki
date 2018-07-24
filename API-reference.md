

Monitoring manager is a Django-based server that offers RESTful APIs to the users with respect to the monitoring data of their instantiated 5G services, including: 
1. The relation among services, network functions, NFVIs and users 
2. The ability to modify rules and thresholds during service/function runtime 
3. The reconfiguration of Prometheus server 
4. The ability to define the notification methods in case of alert generation 
5. The definition of a new websocket to get data in real-time.

Monitoring Manager's RESTFul api documentation provided via a Swager UI which is available at [http://<sonata_sp_ip>:8000/docs/](http://sp.int3.sonata-nfv.eu:8000/docs/)

<p align="center"><img src="https://github.com/sonata-nfv/son-monitor/wiki/images/swagger.png" width="75%" height="75%"/>

and at [5Gtango documentation](https://sonata-nfv.github.io/tng-doc/) 

<p align="center"><img src="https://github.com/sonata-nfv/son-monitor/wiki/images/tango_swagger.png" width="75%" height="75%"/>