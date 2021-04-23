# Deploying Pravega on an enki cluster

**Note: you can run `watch kubectl get pods` on another terminal to check the status of the pods that are being created.**

* Make the cluster in the **#nautilus-clusters** channel
```
!cc --pks-env=enki --flavor-size=medium
```

* Use Jarvis to login to cluster on local system. Append the /etc/hosts file with a new entry like below using the output from the jarvis command in case the entry does not exist.
```
####### enki:rogue #######
10.243.39.109 rogue.k8s-api.en.sdp.hop.lab.emc.com
```
* For logging into the cluster
```
jarvis save <cluster-name>
```

* Install helm 3.
```
curl -L https://raw.githubusercontent.com/helm/helm/master/scripts/get-helm-3 | bash
```

* Install the cert-manager using helm as mentioned [here](https://cert-manager.io/docs/installation/kubernetes/). If you have the `cert-manager.yaml` file then do the following to create the cert-manager.
```
kubectl create -f cert-manager.yaml
```

* Clone the [pravega-charts repository](https://github.com/helm/charts). Within the charts repository run the following in order to set up the nfs.
```
helm install --set nfs.server=10.249.249.220 --set nfs.path=/ifs --set storageClass.name=nfs --set nfs.mountOptions='{nolock,sec=sys,vers=4.0}' stable/nfs-client-provisioner
```

* Use the `pvc.yaml` file to setup the tier 2 storage as follows.
```
kubectl create -f pvc.yaml
```

* Clone the [zookeeper-operator repository](https://github.com/pravega/zookeeper-operator). Within the repository run the following to install the zookeeper-operator and the zookeeper.
```
> helm install zk-op charts/zookeeper-operator/
> helm install zookeeper charts/zookeeper/
```

* Clone the [bookkeeper-operator repository](https://github.com/pravega/bookkeeper-operator). Within the repository run the following to setup the bookkeeper certificate.
```
kubectl create -f deploy/certificate.yaml
```

* Similarly as done in the case of the zookeeper-operator, install the bookkeeper-operator and the bookkeeper.
```
> helm install bk-op charts/bookkeeper-operator/
> helm install bookkeeper charts/bookkeeper/
```

* Clone the [pravega-operator repository](https://github.com/pravega/pravega-operator). Within the repository run the following to setup the pravega certificate.
```
kubectl create -f deploy/certificate.yaml 
```

* Install the pravega-operator and pravega.
```
> helm install pravega-op charts/pravega-operator/
> helm install pravega charts/pravega/
```