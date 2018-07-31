Deploying a new cluster: 

In my first experience, I started to create two nodes and then make a cluster with one master and one worker.
The OS I used was Ubuntu 16.04.
I have created two vagrant nodes for this use case.

Note 1: I haven't noticed that the hostname of two vagrant nodes is the same so I was baffled why the master is not showing the other node(minion), while the other node has the statement that joined the master node!
 
So I had to change the hostname of the slave as below: 

`vi /etc/hostname`

`vagrant1`

This is the first thing you should notice before you proceed. Two systems with different hostnames!

vagrant1 & vagrant2 

Now you need to install Docker and Kubernetes **on both of your machines**: 
 
First, you need to disable the swap on every node:

`sudo swapoff -a`

Now do the update on your local node:

`sudo apt-get update && sudo apt-get upgrade -y`

Now its time to install Docker:

`sudo apt-get install -y docker.io`

After that installing kubeadm and kubectl:

`sudo sh -c "echo 'deb http://apt.kubernetes.io/ kubernetes-xenial main' >> /etc/apt/sources.list.d/kubernetes.list"`

`sudo sh -c "curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | apt-key add -"`

`sudo apt-get update`

`sudo apt-get install -y kubeadm=1.9.1-00 kubelet=1.9.1-00`

Now on your **master node**, we use a different IP address to provide a communication between master and minion.

Note2: In my case, both vagrant machines have the same IP addresses (NAT) on eth0, I couldn't use this IP address for connecting master and minion so I had to set eth1 as the interface for this connection. 

**MASTER AND MINION:**

 `ifconfig eth0 `

`eth0      Link encap:Ethernet  HWaddr 08:00:27:ee:1d:f7  `

          `inet addr:10.0.2.15  Bcast:10.0.2.255  Mask:255.255.255.0`

          `inet6 addr: fe80::a00:27ff:feee:1df7/64 Scope:Link`

          `UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1`

          `RX packets:28836 errors:0 dropped:0 overruns:0 frame:0`

          `TX packets:9997 errors:0 dropped:0 overruns:0 carrier:0`

          `collisions:0 txqueuelen:1000 `

          `RX bytes:33410450 (33.4 MB)  TX bytes:796358 (796.3 KB)`


**MASTER:**

` ifconfig eth1`

`eth1      Link encap:Ethernet  HWaddr 08:00:27:92:63:9e  `

          `inet addr:192.168.33.10  Bcast:192.168.33.255  Mask:255.255.255.0`

          `inet6 addr: fe80::a00:27ff:fe92:639e/64 Scope:Link`

          `UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1`

          `RX packets:39532 errors:0 dropped:0 overruns:0 frame:0`

          `TX packets:50943 errors:0 dropped:0 overruns:0 carrier:0`

          `collisions:0 txqueuelen:1000 `

          `RX bytes:5849855 (5.8 MB)  TX bytes:51765380 (51.7 MB)`

**MINION:**

`ifconfig eth1`

`eth1      Link encap:Ethernet  HWaddr 08:00:27:18:de:d4  `

          `inet addr:192.168.33.12  Bcast:192.168.33.255  Mask:255.255.255.0`

          `inet6 addr: fe80::a00:27ff:fe18:ded4/64 Scope:Link`

          `UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1`

          `RX packets:50963 errors:0 dropped:0 overruns:0 frame:0`

          `TX packets:39571 errors:0 dropped:0 overruns:0 carrier:0`

          `collisions:0 txqueuelen:1000 `

          `RX bytes:35619738 (35.6 MB)  TX bytes:7408426 (7.4 MB)`

Now on master node use: 

`kubeadm init --apiserver-advertise-address 192.168.33.10 --pod-network-cidr 10.244.0.0/16`

After that, I got this message: (I show the end of the message here)


`To start using your cluster, you need to run the following as a regular user:`

  `mkdir -p $HOME/.kube` _Step 1 _

  `sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config` _Step 2_

  `sudo chown $(id -u):$(id -g) $HOME/.kube/config` _Step 3_

`You should now deploy a pod network to the cluster.` _Step 4_

`Run "kubectl apply -f [podnetwork].yaml" with one of the options listed at:`

  `https://kubernetes.io/docs/concepts/cluster-administration/addons/`

`You can now join any number of machines by running the following on each node`
`as root:`

  `kubeadm join --token c5bfbb.f04e1e5e572ee878 192.168.33.10:6443 --discovery-token-ca-cert-hash sha256:777ddad4b965979ef43dbccc81faff327e95b59cc5006f21da09ea571cf65055`

So I followed the following steps (1,2,3) first and then I download Calico plugin YAML file and apply as mentioned
in step 4: 

`wget https://goo.gl/eWLkzb -O calico.yaml`

`kubectl apply -f calico.yaml`
 

One the MINION node, I used: 

`sudo kubeadm join --token c5bfbb.f04e1e5e572ee878 192.168.33.10:6443 --discovery-token-ca-cert-hash sha256:777ddad4b965979ef43dbccc81faff327e95b59cc5006f21da09ea571cf65055`

and got this message: (last part of the message has shown):

`[discovery] Successfully established connection with API Server "192.168.33.10:6443"`

`This node has joined the cluster:`

`* Certificate signing request was sent to master and a response`
  `was received.`

`* The Kubelet was informed of the new secure connection details.`

`Run 'kubectl get nodes' on the master to see this node join the cluster.`

After that on MASTER I ran: 

`kubectl get nodes`

Result: 

`NAME       STATUS    ROLES     AGE       VERSION`
`vagrant    Ready     master    3m        v1.9.1`
`vagrant1   Ready     <none>    19s       v1.9.1`

then: 

`kubectl get node -o wide`

`NAME       STATUS    ROLES     AGE       VERSION   INTERNAL-IP   EXTERNAL-IP   OS-IMAGE             KERNEL-VERSION     CONTAINER-RUNTIME`

`vagrant    Ready     master    3m        v1.9.1    10.0.2.15     <none>        Ubuntu 16.04.5 LTS   4.4.0-87-generic   docker://17.3.2`

`vagrant1   Ready     <none>    25s       v1.9.1    10.0.2.15     <none>        Ubuntu 16.04.5 LTS   4.4.0-87-generic   docker://17.3.2`

AS you can see both internal IP addresses are the same, so we can change the IP addresses by editing: 

`vi /etc/hosts`

`127.0.0.1       localhost`

`127.0.1.1       vagrant1.vm     vagrant1`

`# The following lines are desirable for IPv6 capable hosts`

`::1     localhost ip6-localhost ip6-loopback`

`ff02::1 ip6-allnodes`

`ff02::2 ip6-allrouters`

`**`192.168.33.12 vagrant1`**`(added this line)

Agian: 

 `kubectl get node -o wide`

`NAME       STATUS    ROLES     AGE       VERSION   INTERNAL-IP     EXTERNAL-IP   OS-IMAGE             KERNEL-VERSION     CONTAINER-RUNTIME`

`vagrant    Ready     master    4m        v1.9.1    10.0.2.15       <none>        Ubuntu 16.04.5 LTS   4.4.0-87-generic   docker://17.3.2`

`vagrant1   Ready     <none>    1m        v1.9.1    192.168.33.12   <none>        Ubuntu 16.04.5 LTS   4.4.0-87-generic   docker://17.3.2`

You can see MINION node internal IP has changed, do the same for MASTER. 

`vi /etc/hosts`

`27.0.0.1       localhost`

`127.0.1.1       vagrant.vm      vagrant`

`# The following lines are desirable for IPv6 capable hosts`

`::1     localhost ip6-localhost ip6-loopback`

`ff02::1 ip6-allnodes`

`ff02::2 ip6-allrouters`

`**192.168.33.10   vagrant**` (added this line)

Now: 

`kubectl get node -o wide`

`NAME       STATUS    ROLES     AGE       VERSION   INTERNAL-IP     EXTERNAL-IP   OS-IMAGE             KERNEL-VERSION     CONTAINER-RUNTIME`

`vagrant    Ready     master    5m        v1.9.1    192.168.33.10   <none>        Ubuntu 16.04.5 LTS   4.4.0-87-generic   docker://17.3.2`

`vagrant1   Ready     <none>    1m        v1.9.1    192.168.33.12   <none>        Ubuntu 16.04.5 LTS   4.4.0-87-generic   docker://17.3.2`

You can see both IP addresses has changed. 

So congratulations you have created a cluster. 

Some other NOTES: 

1. To delete the kubernetes:  `kubeadm reset `

2. To find the kebernetes version:  `kubeadm version`

3. To find if docker is running:  `docker ps`

4. `kubectl get pod -n kube-system`

5. After restart : `ls /etc/kubernetes/` and `find /etc/kubernetes/` and `ls /etc/kubernetes/manifests/` and `ls /etc/kubernetes/pki/`

6. `journalctl -xeu kubelet`

7. `kubectl describe pod kube-apiserver-vagrant -n kube-system`

## Expose a service ## 

One the experiments that I found it confusing for myself was exposing an application to other pods and outside the cluster. 

Default service type is **ClusterIP**, which is an internal IP and is only reachable from within the cluster. 

If you create a service to run a nginx on port 80 (please note that this service is running on your Minion node) is accessible from your Master node using the internal cluster IP. 

To expose a port to outside the cluster, we will need to create a **NodePort** in your service. If you delete a service and create a new one you can see type is changed to NodePort and a new ClusterIP is assigned as well as changes in the Port(s) (e.g. 80:32000/TCP, 32000 uses as a high port). 
now you need to find the IP address of your Minion. In my example; `_192.168.33.12_`, so it is accessible from outside of the cluster (i.e. minion is inside the cluster and cluster is inside the vm, so now we should have access the nginx from the vm, also vm is inside the local machine so you can also access it from your local machine as below )

**LOCAL MACHINE: **

`Farzanehs-MBP:vagrant-test-1 farpak$ curl http://192.168.33.12:32000`

`<!DOCTYPE html>`

`<html>`

`<head>`

`<title>Welcome to nginx!</title>`

`<style>`

    `body {`

        `width: 35em;`

        `margin: 0 auto;`

        `font-family: Tahoma, Verdana, Arial, sans-serif;`

    `}`

`</style>`

`</head>`

`<body>`

`<h1>Welcome to nginx!</h1>`

`<p>If you see this page, the nginx web server is successfully installed and`

`working. Further configuration is required.</p>`

`<p>For online documentation and support please refer to`

`<a href="http://nginx.org/">nginx.org</a>.<br/>`

`Commercial support is available at`

`<a href="http://nginx.com/">nginx.com</a>.</p>`

`<p><em>Thank you for using nginx.</em></p>`

`</body>`

`</html>`
