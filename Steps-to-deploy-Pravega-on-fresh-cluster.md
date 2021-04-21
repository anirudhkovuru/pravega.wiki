# Deploying Pravega on an enki cluster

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

* Install helm 2.
```
> wget https://storage.googleapis.com/kubernetes-helm/helm-v2.10.0-linux-amd64.tar.gz
> tar -zxvf helm-v2.10.0-linux-amd64.tar.gz
> sudo cp linux-amd64/helm /usr/local/bin
```

* Run the following to setup tiller on the cluster(?)
```
> kubectl create serviceaccount --namespace kube-system tiller
> kubectl create clusterrolebinding tiller-cluster-rule --clusterrole=cluster-admin --serviceaccount=kube-system:tiller
> helm init --service-account tiller --wait
```

* 