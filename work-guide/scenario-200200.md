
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

<center><a href="https://raw.githubusercontent.com/nicc777/learning-kubernetes-basics/master/wiki-images/argo-01.png"><img src="https://raw.githubusercontent.com/nicc777/learning-kubernetes-basics/master/wiki-images/argo-01.png" alt="Trail Map" width="350" height="172"></a></center>

After everything is stable, proceed to apply the application configurations:

```bash
$ kubectl apply -n argocd -f state-200200/argo/02-application.yaml
application.argoproj.io/coolapp created
```

In the web browser you should now see the following:

([click on the map for a larger version](https://raw.githubusercontent.com/nicc777/learning-kubernetes-basics/master/wiki-images/argo-02.png))

<center><a href="https://raw.githubusercontent.com/nicc777/learning-kubernetes-basics/master/wiki-images/argo-02.png"><img src="https://raw.githubusercontent.com/nicc777/learning-kubernetes-basics/master/wiki-images/argo-02.png" alt="Trail Map" width="350" height="169"></a></center>

From the command line you can check the following:

```bash
$ kubectl get all -n coolapp-dev

NAME                                    READY   STATUS    RESTARTS   AGE
pod/coolapp-6d9bdd8c96-ktddh            1/1     Running   0          37m
pod/coolapp-database-768954fdc4-vxh4q   1/1     Running   0          37m

NAME                       TYPE       CLUSTER-IP       EXTERNAL-IP   PORT(S)          AGE
service/coolapp-app        NodePort   10.102.144.27    <none>        8080:31334/TCP   37m
service/coolapp-database   NodePort   10.100.163.110   <none>        5432:30173/TCP   37m

NAME                               READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/coolapp            1/1     1            1           37m
deployment.apps/coolapp-database   1/1     1            1           37m

NAME                                          DESIRED   CURRENT   READY   AGE
replicaset.apps/coolapp-6d9bdd8c96            1         1         1       37m
replicaset.apps/coolapp-database-768954fdc4   1         1         1       37m
```

You can even inspect the pod logs:

```bash
$ kubectl logs pod/coolapp-6d9bdd8c96-ktddh -n coolapp-dev
[2020-05-24 12:40:31 +0000] [1] [INFO] Starting gunicorn 20.0.4
[2020-05-24 12:40:31 +0000] [1] [INFO] Listening at: http://0.0.0.0:8080 (1)
[2020-05-24 12:40:31 +0000] [1] [INFO] Using worker: sync
[2020-05-24 12:40:31 +0000] [9] [INFO] Booting worker with pid: 9

--==>  2020-05-24 12:40:32,879 - INFO - [None] [service_app.py:34:<module>] Reading OpenAPI from file "/opt"

$ kubectl logs pod/coolapp-database-768954fdc4-vxh4q -n coolapp-dev

PostgreSQL Database directory appears to contain a database; Skipping initialization

2020-05-24 12:41:01.091 UTC [1] LOG:  starting PostgreSQL 12.3 (Debian 12.3-1.pgdg100+1) on x86_64-pc-linux-gnu, compiled by gcc (Debian 8.3.0-6) 8.3.0, 64-bit
2020-05-24 12:41:01.092 UTC [1] LOG:  listening on IPv4 address "0.0.0.0", port 5432
2020-05-24 12:41:01.092 UTC [1] LOG:  listening on IPv6 address "::", port 5432
2020-05-24 12:41:01.093 UTC [1] LOG:  listening on Unix socket "/var/run/postgresql/.s.PGSQL.5432"
2020-05-24 12:41:01.104 UTC [25] LOG:  database system was shut down at 2020-05-24 10:03:34 UTC
2020-05-24 12:41:01.108 UTC [1] LOG:  database system is ready to accept connections
```

Log onto the database and check if everything is working:

```bash
$ minikube service coolapp-database --url -n coolapp-dev
http://172.17.0.4:30173

$ psql -h 172.17.0.4 -p 30173 -U postgres coolapp
Password for user postgres:
psql (10.12 (Ubuntu 10.12-0ubuntu0.18.04.1), server 12.3 (Debian 12.3-1.pgdg100+1))
WARNING: psql major version 10, server major version 12.
         Some psql features might not work.
Type "help" for help.

coolapp=# \d
                  List of relations
 Schema |         Name          |   Type   |  Owner
--------+-----------------------+----------+----------
 public | notes                 | table    | postgres
 public | notes_nid_seq         | sequence | postgres
 public | user_profiles         | table    | postgres
 public | user_profiles_uid_seq | sequence | postgres
(4 rows)

coolapp=# select * from user_profiles;
 uid | user_alias | user_email_address | account_status
-----+------------+--------------------+----------------
   1 | User-1     | user1@example.tld  |              1
(1 row)

coolapp=# \q
```

Test the application:

```bash
$ minikube service coolapp-app --url -n coolapp-dev
http://172.17.0.4:31334

$ curl -X GET "http://172.17.0.4:31334/v1/user-profiles/search?email_address=user1%40example.tld"
{
  "AccountStatus": 1,
  "UserAlias": "User-1",
  "UserEmailAddress": "user1@example.tld",
  "UserId": 1,
  "UserProfileLink": "/user-profiles/1"
}
```

# 4. Scenario Discussion

We have successfully completed the implementation of Argo into our cluster as part of the `CD` portion of `CI/CD`. 

__Note__: More specifically, we have implemented the pipeline into the DEVELOPMENT environment.

We have set-up our projects in a `GitOps` way of work, where all changes to our configuration has to be committed and pushed to Git. You can further enhance the governance by enforcing Pull Requests with certain conditions which will be especially useful once you implement the pipeline into your production clusters.

There is still a fair amount of manual intervention, but things are progressing well to a fully automated state. The final implementation (full maturity) will probably still include one or more manual gates, but those will be more approval gates, for example Pull Requests required before applying configuration into production.

## 4.1 Trail-Map Progress

| Category                               | Technologies & Patterns Used | Progress and other notes |
|----------------------------------------|------------------------------|--------------------------|
| Containers (Docker)                    | Docker                       | Current application and database have been containerized |
| CI/CD                                  | Jenkins & Argo               | Pipelines into the development/testing environment is complete |
| Orchestration & Application Definition | Minikube, `kubectl`          | We have created a Kubernetes cluster in a lab environment using Minikube. All infrastructure and applications were manually deployed using the `kubectl` command. |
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
| Code Base                     | Source code is tracked in Git. Each version will have it's own branch. Each version can be independently built and deployed. |
| Dependencies                  | As part of the containerization effort, all dependencies are defined in the base and main application Docker files. There is still potential for finding a more lightweight base image to start with. The approach takes was to use the base Docker configuration to install all required software and dependencies. This image is typically build once as it will take the most time to build. The application Docker image is essentially just an installation of the latest Python application package and the build is relatively quick and is perfectly geared to be done many times. |
| Configurations                | Configuration is now done entirely through environment variable defined in the Docker configuration files. Configuration parameters can be set when launching the application. The same principle have been applied to the `CI` pipeline. |
| Backing Services              | The database server has also been containerized. The application is simple enough to not rely too much on database versions and therefore almost any version of PostgreSQL can be used. Changing from PostgreSQL to something else is relatively easy as long as that something else is supported by [SQLAlchemy](https://www.sqlalchemy.org) and only minor code changes will then be required. If this will happen often (which it shouldn't), more configuration options and a more dynamic dependency system can be considered. |
| Build, Release, Run           | `CI/CD` have now been implemented, using `Jenkins` and `Argo` respectively. Work remains to refine the configurations up to production grade. Only the development/testing pipeline have been implemented on `Argo`. |
| Processes                     | No active effort have been made to ensure the application is truly stateless. Future testing will prove this and the application will be adjusted accordingly. At the moment the application should be able to run with multiple instances. |
| Port Binding                  | Port binding is now managed in the Kubernetes configurations. We have split configuration files into `Persisted Volumes`, `Deployments` and `Services` - each in their own file. The port binding portion is defined in both the `Deployments` and `Services` files. |
| Concurrency                   | Untested but assumed to not be a problem. Will revisit during more testing in future scenarios. |
| Disposability                 | Untested but assumed to not be a problem. Will revisit during more testing in future scenarios. |
| Dev/Prod Parity               | We have started the introduction of `Namespaces` which will help us separate development and production environments. For the moment we are still deploying everything in our lab environment running `Minikube`. |
| Logging                       | Logs are now logged to a file as well as `STDOUT`, and can be accessed via the Kubernetes API. No log events are published yet and more work remain. |
| Admin Processes               | No progress yet         |
| API First                     | Through the use of [connexion](https://github.com/zalando/connexion) the application have been implemented with an API first principle from the start. This is considered DONE. |
| Telemetry                     | No progress yet         |
| Authentication/ Authorization | No progress yet. The application currently completely trusts the Application Server and relies on external configuration to prevent other unauthorized services connecting to it. |

# 5. References

* [Basic ARGO Introduction and walk through](https://youtu.be/2WSJF7d8dUg) 
* [Argo Getting Started Guide](https://argoproj.github.io/argo-cd/getting_started/)
* Kubernetes Port Forwarding
  * Tutorial/Example: [Use Port Forwarding to Access Applications in a Cluster](https://kubernetes.io/docs/tasks/access-application-cluster/port-forward-access-application-cluster/)
  * [Documentation for port forwarding](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#port-forward)
* [Argo Declarative Setup](https://argoproj.github.io/argo-cd/operator-manual/declarative-setup/) - The process we will be using to define our application in Argo.
* [5 GitOps Best Practices](https://blog.argoproj.io/5-gitops-best-practices-d95cb0cbe9ff) - We will not be able yet to implement all the proposals, but still something we need to start to think about