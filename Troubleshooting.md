# Troubleshooting

### Marathon tries to start application but never is able to do so

* First, go to Mesos, search for one of those failed processes and check their logs (sandbox link)
* Check Marathon logs
* Check for logs in the Mesos log folder. 
* Restart docker service if you find an error in the Mesos logs that ends with something like

>    iptables failed: iptables -t nat -A DOCKER -p tcp -d 0/0 --dport {some_port} -j DNAT --to-destination {some_ip:port} ! -i docker0: iptables: No chain/target/match by that name. 