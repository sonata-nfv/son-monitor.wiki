<p align="justify"><strong>5G Tango/Sonata monitoring framework</strong> provides the ability to collect data from VNFs using SNMP protocol. This functionality increases the flexibility of the monitoring framework taking account that many VNF developers use SNMP in order to provide metrics that are related with the performance of their services. Also, retrieving data via SNMP is widely used in the last decades and can be easily used to new implementations with minimum effort. Currently, implementation supports public access via SNMPv2 and also secured access via SNMPv3.  The developer in order to enable the SNMP must provide the necessary information (metrics, SNMP OIDs, time interval etc) inside the VNF descriptor. For this purpose, the VNF descriptor schema of 5GTango/Sonata has been extended accordingly.  

### SNMP definition inside VNFD
 
1. Access to public SNMP server
```
snmp_parameters:
      version: "v2"
      auth_protocol: "None"
      security_level: "None"
      username: "public"
      port: 3401
      interval: 7
      oids:
        - oid: "1.3.6.1.4.1.3495.1.1.3.0"
          metric_name: "cacheUptime"
          metric_type: "gauge"
          unit: "secs"
          mib_name: "SQUID-MIB"
        - oid: "1.3.6.1.4.1.3495.1.1.1.0"
          metric_name: "cacheSysVMsize"
          metric_type: "gauge"
          unit: "MB"
          mib_name: "SQUID-MIB"
```
2. Access to secured SNMP server  
```
snmp_parameters:
      version: "v3"
      auth_protocol: "MD5"
      security_level: "authnoPriv"
      username: "username"
      port: 161
      interval: 5
      oids:
        - oid: "1.3.6.1.4.1.8072.1.3.2.3.1.2.18.104.97.112.114.111.120.121.45.85.112.116.105.109.101.95.115.101.99"
          metric_name: "haproxy-Uptime_sec"
          metric_type: "gauge"
          unit: "secs"
          mib_name: "NET-SNMP-EXTEND-MIB::nsExtendOutputFull"
        - oid: "1.3.6.1.4.1.8072.1.3.2.3.1.2.21.104.97.112.114.111.120.121.45.102.114.111.110.116.101.110.100.45.115.99.117.114"
          metric_name: "haproxy-frontend-scur"
          metric_type: "gauge"
          unit: "sespsec"
          mib_name: "NET-SNMP-EXTEND-MIB::nsExtendOutputFull"`
```