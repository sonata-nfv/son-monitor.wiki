# Installation

Sonata's Monitoring framework can be installed either as part of the Service Platform by executing the son-install script (recommended) or in as stand alone component following the manual installation process. 

## 1. Sonata Service Platform installation (recommended)
In order to proceed with the full installation of the Service Platform, you must follow installation guide in the [son-install](https://github.com/sonata-nfv/son-install/wiki)
    

## 2. Manual installation
### Prerequisites
Docker >= 1.13

### Get source code

    git clone https://github.com/sonata-nfv/son-monitor.git

### Build docker containers

    cd son-monitor
    docker build -f influxDB/Dockerfile -t son-monitor-influxdb .
    docker build -f pushgatway/Dockerfile -t son-monitor-pushgateway .
    docker build -f prometheus/Dockerfile -t son-monitor-prometheus .
    docker build -f manager/Dockerfile -t son-monitor-manager .

### Run Monitoring Framework

    docker run -d --name son-monitor-influxdb -p 8086:8086 son-monitor-influxdb
    docker run -d --name son-monitor-postgres -e POSTGRES_DB=dbname -e POSTGRES_USER=user -e POSTGRES_PASSWORD=pass -p 5433:5432 ntboes/postgres-uuid
    docker run -d --name son-monitor-pushgateway -p 9091:9091 son-monitor-pushgateway
    docker run -d --name son-monitor-prometheus -p 9090:9090 -p 9089:9089 -e RABBIT_URL=<son-broker-ip>:5671 --add-host pushgateway:127.0.0.1 --add-host influx:127.0.0.1 son-monitor-prometheus
    docker run -d --name son-monitor-manager --add-host postgsql:127.0.0.1 --add-host prometheus:127.0.0.1 -p 8000:8000 son-monitor-manager

 
