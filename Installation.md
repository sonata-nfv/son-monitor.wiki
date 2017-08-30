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
    docker build -f pushgatway/Dockerfile -t son-monitor-pushgateway .
    docker build -f prometheus/Dockerfile -t son-monitor-prometheus .
    docker build -f manager/Dockerfile -t son-monitor-manager .

### Run Monitoring Framework

 
