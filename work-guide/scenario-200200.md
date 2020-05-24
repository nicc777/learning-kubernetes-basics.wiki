
- [1. Objectives of the Scenario](#1-objectives-of-the-scenario)
- [2. Technology & Patterns](#2-technology--patterns)
- [3. Step-by-Step Demo Walk Through](#3-step-by-step-demo-walk-through)
  - [3.1. Installing Argo](#31-installing-argo)
    - [3.1.1. Installing Argo in the cluster](#311-installing-argo-in-the-cluster)
    - [3.1.2. Installing the CLI](#312-installing-the-cli)
    - [3.1.3. Web Access](#313-web-access)
  - [3.2. Using our Pipeline](#32-using-our-pipeline)
    - [3.2.1 Preparing for our pipeline](#321-preparing-for-our-pipeline)
    - [3.2.2 Creating our application](#322-creating-our-application)
- [4. Scenario Discussion](#4-scenario-discussion)
  - [4.1 Trail-Map Progress](#41-trail-map-progress)
  - [4.2 Cloud-Native Principles Progress](#42-cloud-native-principles-progress)
- [5. References](#5-references)

# 1. Objectives of the Scenario

In order to automate the deployment of artifacts into an environment, several options are available. I have opted to stick with the tools as described in the [Cloud-Native Compute Foundation](https://www.cncf.io/) version of the [trail map](https://github.com/cncf/landscape/blob/master/README.md#trail-map) which suggests [Argo](https://argoproj.github.io/argo-cd/).

[Up to now](scenario-300001) we have only deployed the application stack manually to the Kubernetes cluster.

All work will be done in the `kube-ops-200200` branch.

# 2. Technology & Patterns

TODO

# 3. Step-by-Step Demo Walk Through

## 3.1. Installing Argo

In preparation, if first had a look at some videos on YouTube that could give some insights. I found [this one](https://youtu.be/2WSJF7d8dUg) particularly useful. It definitely influenced my approach chosen for this project.

### 3.1.1. Installing Argo in the cluster

I have followed the [instructions](https://argoproj.github.io/argo-cd/getting_started/) of the argo site for the installation, but kept in mind some observations from the Video.

```bash
$ kubectl create namespace argocd
$ kubectl apply -n argocd -f state-200200/argo/install.yaml 
```

After the last command, you will typically see the following:

```bash
$ kubectl get all -n argocd
NAME                                                 READY   STATUS              RESTARTS   AGE
pod/argocd-application-controller-7c77748d75-zqcz4   0/1     ContainerCreating   0          37s
pod/argocd-dex-server-5666668895-mhqrz               0/1     Init:0/1            0          37s
pod/argocd-redis-6d7f9df848-47wnh                    0/1     ContainerCreating   0          37s
pod/argocd-repo-server-dfb5c86ff-cn2m6               0/1     ContainerCreating   0          36s
pod/argocd-server-878dc8cd7-8fpzq                    0/1     ContainerCreating   0          36s

NAME                            TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)                      AGE
service/argocd-dex-server       ClusterIP   10.106.194.38   <none>        5556/TCP,5557/TCP,5558/TCP   38s
service/argocd-metrics          ClusterIP   10.99.243.192   <none>        8082/TCP                     38s
service/argocd-redis            ClusterIP   10.96.89.57     <none>        6379/TCP                     38s
service/argocd-repo-server      ClusterIP   10.102.68.241   <none>        8081/TCP,8084/TCP            37s
service/argocd-server           ClusterIP   10.99.22.105    <none>        80/TCP,443/TCP               37s
service/argocd-server-metrics   ClusterIP   10.96.108.147   <none>        8083/TCP                     37s

NAME                                            READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/argocd-application-controller   0/1     1            0           37s
deployment.apps/argocd-dex-server               0/1     1            0           37s
deployment.apps/argocd-redis                    0/1     1            0           37s
deployment.apps/argocd-repo-server              0/1     1            0           37s
deployment.apps/argocd-server                   0/1     1            0           36s

NAME                                                       DESIRED   CURRENT   READY   AGE
replicaset.apps/argocd-application-controller-7c77748d75   1         1         0       37s
replicaset.apps/argocd-dex-server-5666668895               1         1         0       37s
replicaset.apps/argocd-redis-6d7f9df848                    1         1         0       37s
replicaset.apps/argocd-repo-server-dfb5c86ff               1         1         0       36s
replicaset.apps/argocd-server-878dc8cd7                    1         1         0       36s
```

Wait until all pods are in a running state. On my machine that took about two and a half minutes. You will see something similar to:

```bash
$ kubectl get pods -n argocd
NAME                                             READY   STATUS    RESTARTS   AGE
argocd-application-controller-7c77748d75-zqcz4   1/1     Running   0          6h19m
argocd-dex-server-5666668895-mhqrz               1/1     Running   0          6h19m
argocd-redis-6d7f9df848-47wnh                    1/1     Running   0          6h19m
argocd-repo-server-dfb5c86ff-cn2m6               1/1     Running   0          6h19m
argocd-server-878dc8cd7-8fpzq                    1/1     Running   0          6h19m
```

### 3.1.2. Installing the CLI

In general, I put arbitrary binaries (programs) downloaded from the Internet in `~/opt/bin`. This path is also in my main `PATH` variable.

Therefore, the CLI was downloaded on the `Server` with the following command:

```bash
$ curl -sSL -o ~/opt/bin/argocd https://github.com/argoproj/argo-cd/releases/download/$VERSION/argocd-linux-amd64
$ chmod 700 ~/opt/bin/argocd
```

### 3.1.3. Web Access

For port forwarding, I used port 8081 as that was the next one available in my case:

```bash
$ kubectl port-forward svc/argocd-server -n argocd 8081:443
Forwarding from 127.0.0.1:8081 -> 8080
Forwarding from [::1]:8081 -> 8080
```

Then, from my `Workstation` I logged into the `Server` from a terminal using the following command:

```bash
$ ssh -L 127.0.0.1:8081:127.0.0.1:8081 192.168.0.160
```

And then, on my `Workstation` I opened the page [http://127.0.0.1:8081](http://127.0.0.1:8081)

__Note: Credentials__

To get the `admin` user password, run:

```bash
$ kubectl get pods -n argocd -l app.kubernetes.io/name=argocd-server -o name | cut -d'/' -f 2
argocd-server-xxxxxxxx-xxxxx
```

## 3.2. Using our Pipeline

### 3.2.1 Preparing for our pipeline

Since we previously deployed resources into a namespace, I am going to delete these namespaces:

```bash
$ kubectl delete namespace coolapp-prod
namespace "coolapp-prod" deleted
$ kubectl delete namespace coolapp-dev
namespace "coolapp-dev" deleted
```

__Note__: The delete actions may take some time if you have running pods and services.

__Important__: I have chosen to keep the PostgreSQL data in tact. This was the whole reason for choosing a persistent storage in the first place. So when we finally deploy the application, we will still have the data as it was in the previous deployment.

### 3.2.2 Creating our application

After some experimentation I realized it would be best to split the pipeline in several parts:

* The first obvious split is for the namespaces - one for production and one for development/testing
* Within the namespaces, I had to further split the Argo configuration between an infrastructure pipeline (one that prepares the namespaces and persistent storage volumes) and one for the application resources

First, we start the infrastructure project:

```bash
$ kubectl apply -n argocd -f state-200200/argo/01-infrastructure.yaml 
application.argoproj.io/coolapp-infrastructure created
```

In the Argo web UI, you will need to wait until you observe all resources have been created successfully:

([click on the map for a larger version](https://raw.githubusercontent.com/nicc777/learning-kubernetes-basics/master/wiki-images/argo-01.png))

<center><a href="https://raw.githubusercontent.com/nicc777/learning-kubernetes-basics/master/wiki-images/argo-01.png"><img src="https://raw.githubusercontent.com/nicc777/learning-kubernetes-basics/master/wiki-images/argo-01.png" alt="Trail Map" height="350" width="172"></a></center>

After everything is stable, proceed to apply the application configurations:

```bash
$ kubectl apply -n argocd -f state-200200/argo/02-application.yaml
application.argoproj.io/coolapp created
```

In the web browser you should now see the following:

([click on the map for a larger version](https://raw.githubusercontent.com/nicc777/learning-kubernetes-basics/master/wiki-images/argo-02.png))

<center><a href="https://raw.githubusercontent.com/nicc777/learning-kubernetes-basics/master/wiki-images/argo-02.png"><img src="https://raw.githubusercontent.com/nicc777/learning-kubernetes-basics/master/wiki-images/argo-02.png" alt="Trail Map" height="350" width="169"></a></center>

# 4. Scenario Discussion

TODO

In each scenario we will map our progress against the Cloud-Native Trail Map and against the Cloud-Native Principles.

## 4.1 Trail-Map Progress

| Category                               | Technologies & Patterns Used | Progress and other notes |
|----------------------------------------|------------------------------|--------------------------|
| Containers (Docker)                    | n/a                          | not started yet          |
| CI/CD                                  | n/a                          | not started yet          |
| Orchestration & Application Definition | n/a                          | not started yet          |
| Observability and Analysis             | n/a                          | not started yet          |
| Service Proxy, Discovery & Mesh        | n/a                          | not started yet          |
| Networking, Policy & Security          | n/a                          | not started yet          |
| Distributed Database & Storage         | n/a                          | not started yet          |
| Streaming & Messaging                  | n/a                          | not started yet          |
| Container Registry & Runtime           | n/a                          | not started yet          |
| Software Distribution                  | n/a                          | not started yet          |

## 4.2 Cloud-Native Principles Progress

| Factor                        | Progress and Discussion |
|-------------------------------|-------------------------|
| Code Base                     | No progress yet         |
| Dependencies                  | No progress yet         |
| Configurations                | No progress yet         |
| Backing Services              | No progress yet         |
| Build, Release, Run           | No progress yet         |
| Processes                     | No progress yet         |
| Port Binding                  | No progress yet         |
| Concurrency                   | No progress yet         |
| Disposability                 | No progress yet         |
| Dev/Prod Parity               | No progress yet         |
| Logging                       | No progress yet         |
| Admin Processes               | No progress yet         |
| API First                     | No progress yet         |
| Telemetry                     | No progress yet         |
| Authentication/ Authorization | No progress yet         |

# 5. References

* [Basic ARGO Introduction and walk through](https://youtu.be/2WSJF7d8dUg) 
* [Argo Getting Started Guide](https://argoproj.github.io/argo-cd/getting_started/)
* Kubernetes Port Forwarding
  * Tutorial/Example: [Use Port Forwarding to Access Applications in a Cluster](https://kubernetes.io/docs/tasks/access-application-cluster/port-forward-access-application-cluster/)
  * [Documentation for port forwarding](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#port-forward)
* [Argo Declarative Setup](https://argoproj.github.io/argo-cd/operator-manual/declarative-setup/) - The process we will be using to define our application in Argo.
* [5 GitOps Best Practices](https://blog.argoproj.io/5-gitops-best-practices-d95cb0cbe9ff) - We will not be able yet to implement all the proposals, but still something we need to start to think about