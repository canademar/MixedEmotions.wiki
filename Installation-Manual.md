# Installation Manual

Due to its toolbox nature, MixedEmotions' modules are mostly wrapped in Docker containers so they could be used outside the platform with little effort.

However, in case you need a Big Data platform, here is the installation instructions of the MixedEmotions platform.

## Docker
Docker is the only required service for running MixedEmotions' modules. The MixedEmotions platform has been tested with Docker 1.7.1. Go to the [Docker](https://docs.docker.com/engine/installation/linux/) page for more information.

## Zookeeper
Zookeeper is used by many of the components of the platform (and is a very usual component in Big Data architectures). MixedEmotions was tested using zookeeper 3.4.6. More information about zookeeper can be found in its [page](https://zookeeper.apache.org/).

## Mesos
MixedEmotions has been tested using Mesos 0.22.1. You can find more information about Mesos installation here (http://mesos.apache.org/downloads/)

## Marathon
Marathon has been the container manager of choice for the MixedEmotions' platform. The platform has been tested using Marathon 0.10.1. More information about Marathon can be found in its [page](http://mesosphere.github.io/marathon/).

For running Marathon this command can be used:

    nohup bin/start --master zk://zkserver1:2181,zkserver2:2181,zkserver3:2181/mesos --zk zk://zkserver1:2181,zkserver2:2181,zkserver3:2181/marathon --task_launch_timeout 300000 &

Where **zkserver** stands for the appropriate zookeeper servers.

## Mesos-DNS
Mesos-DNS is the discovery service used in the MixedEmotions' platform for retrieving the docker modules ip and ports. Mesos-DNS is usually run directly by Marathon as a Marathon service. An example configuration for launching Mesos-DNS in marathon can be found in MixedEmotions' [Marathon configurations repository](https://github.com/MixedEmotions/marathon_configurations/blob/master/mesos-dns.json).

Regarding the proper Mesos-DNS configuration, here is an example configuration:

    {
      "zk":      "zk://zkserver1:2181,zkserver2:2181,zkserver3:2181/mesos",
      "refreshSeconds": 60,
      "ttl": 60,
      "domain": "mesos",
      "port": 53,
      "resolvers": ["nameserver1", "nameserver2"],
      "timeout": 5,
      "email": "root.mesos-dns.mesos",
      "masters": ["mesos-master:5050", "mesos-master-replica:5050"]
    }

Also, it is neccesary to edit `/etc/resolv.conf`. First, use the ips shown in the nameserver as values for the resolvers params in the previous configuration server. Then add as a first line in `/etc/resolv.conf` as `nameserver {machine_ip}`. If the cluster machines are in the same local network, it is possible that `{machine_ip}` has to be set to the internal ip.

To check if it Mesos-DNS is working, do `dig @localhost google.com`.

Also, try to access Mesos-DNS REST interface, usually in port 8123. The url must be: `http://localhost:8123/v1/services/_mesos-dns._tcp.marathon.mesos`

The response should look like:

    [
      {
       "service": "_mesos-dns._tcp.marathon.mesos",
       "host": "mesos-dns-ib9gc-s0.marathon.slave.mesos.",
       "ip": "192.168.1.12",
       "port": "31941"
      }
    ]

## Docker in Mesos
For using Docker in Mesos, it is necessary to make a couple changes on the Mesos configuration. Add these lines to **mesos-slave-env.sh**.

    export MESOS_containerizers=docker,mesos
    export MESOS_execution_registration_timeout=5mins

Alternatively these params can be passed as arguments during runtime. 

More information [here](http://mesos.apache.org/documentation/latest/docker-containerizer/).


## Elasticsearch

Elasticsearch is the recommended indexer to store the results produced by the MixedEmotions platform. It is necessary to run Kibi as a visualization tool. MixedEmotions platform was tested using Elasticsearch 2.3.5. More information in its [page](https://www.elastic.co/downloads/elasticsearch)

## Kibi

Kibi is a Kibana fork with added Linked Data and Visualization capabilities. For installation instructions go to its [home page](https://siren.solutions/kibi/).