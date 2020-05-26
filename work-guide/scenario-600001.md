
- [1. Objectives of the Scenario](#1-objectives-of-the-scenario)
- [2. Technology & Patterns](#2-technology--patterns)
- [3. Step-by-Step Demo Walk Through](#3-step-by-step-demo-walk-through)
  - [3.1. Jake](#31-jake)
  - [3.2. Sonarqube](#32-sonarqube)
  - [3.3. Anchore](#33-anchore)
- [4. Scenario Discussion](#4-scenario-discussion)
  - [4.1 Trail-Map Progress](#41-trail-map-progress)
  - [4.2 Cloud-Native Principles Progress](#42-cloud-native-principles-progress)
- [5. References](#5-references)

# 1. Objectives of the Scenario

In this scenario we will be looking at options for scanning our source code and Docker images for common vulnerabilities.

In the interest of keeping everything accessible and open, only Open Source solutions will be considered. There are many options available in the market. The market itself is growing with more players and products entering the market each year.

# 2. Technology & Patterns

There are many patterns and options available, as can be seen from articles [like this one](https://blog.sonatype.com/start-with-devsecops-reference-architectures).

Below is a very simplified image from which we will identify in which steps we will do what in order to get to an initial embedding of security scanning technologies in the `CI/CD` pipelines:

([click on the map for a larger version](https://raw.githubusercontent.com/nicc777/learning-kubernetes-basics/master/wiki-images/devsecops-cicd-security.png))

<center><a href="https://raw.githubusercontent.com/nicc777/learning-kubernetes-basics/master/wiki-images/devsecops-cicd-security.png"><img src="https://raw.githubusercontent.com/nicc777/learning-kubernetes-basics/master/wiki-images/devsecops-cicd-security.png" alt="DevSecOps Architecture" width="350" height="184"></a></center>

| Nr | Security Goals | Tools | Scope and Description |
|----|----------------|-------|-----------------------|
| 1  | Use this opportunity to review lessons from production to refine policies, rules etc. within the various tools. Feedback comes mainly from points 7 and 8. | None Yet (coming soon) | For the purpose of the initial implementation we will use the defaults from te various tools and not take much further actions in terms of this step. |
| 2  | Install static code analysis tools in your IDE for instant analysis and feedback. | Dependant on your IDE of choice, the languages you use etc. In our example I will be using `Jake`. | No applicable for this series, as it is dependant on your environment. I do, however, encourage you to use static code analysis tools as far as possible. |
| 3  | Within the `CI` leg, use tools to scan code and containers. | `Sonarqube` and `Anchore` | The primary focus of this scenario, where we will implement the two Ope Source products in our `CI` pipeline. |
| 4  | Assuming the `CD` have done an automated deployment, you can use this phase for penetration testing and vulnerability scanning, assuming you are applying the Cloud-Native principle of `Dev/Prod Parity` which should ensure your testing environment very closely resembles your production environment. | Upto your penetration testing team. Probably [Kali Linux](https://www.kali.org/) | Not applicable for this series |
| 5  | Ensure sufficient gates are in place to ensure all security testing passed before releasing into production. | Not a tool per se but more the concept of `GitOps` configured with sufficient rules to satisfy your particular needs in terms of compliance and governance. | Not applicable for this series |
| 6  | Ensure the `CD` pipeline into production can only be triggered from an approved Pull Request (see previous step). This is mainly a `CD` configuration concern. | `Argo` | Not applicable yet (for future implementation) |
| 7  | Various tools and approaches can be used to ensure your applications are properly secured at all times. | Various, dependant on your operational environment. | Not applicable for this series |
| 8  | Mainly concentrating on the `Detect` portion of Information Security practices. Includes event correlation etc. | Several [Open Source `SIEM`](https://logz.io/blog/open-source-siem-tools/) are available. Also depends largely on your operational environment. | Not applicable yet (for future implementation) |
| 9  | See point 1 to 3 | n/a | n/a |
| 10 | See point 4 to 6 | n/a | n/a |
| 11 | See point 7 and 8 | n/a | n/a |

# 3. Step-by-Step Demo Walk Through

## 3.1. Jake

In this example I installed `Jake` on the `Server` for my user:

```bash
$ pip3 install jake
```

__Note__: You may need to add `~/.local/bin/` to your `PATH`.

Ensure you are in the `appsrc-0.0.3` branch activate the Python virtual environment:

```bash
$ git checkout appsrc-0.0.3
$ . venv/bin/activate
(venv) $ cd app-src/
```

Run the report and review:

```bash
(venv) $ jake ddt > /tmp/report.txt
```

Resolve issues as you see fit. This is usually in consultation wit your security experts working with your team. In some cases, if you cannot resolve an issue, it may be necessary for the security team to consider additional controls (for example more WAF rules) to identify and block potential exploits. These processes will be different for each organization.

## 3.2. Sonarqube

This will be a very quick crash-intro into Sonarqube. I am not building it into my pipeline yet - just a quick test to ensure everything is working. You may need to do a number of alternative configurations based on your environment and your preferences.

I followed the [official guide for installing the server](https://docs.sonarqube.org/latest/setup/install-server/). My strategy for now was to keep it out of the Kubernetes cluster and just run a normal Docker container on the `Server` where the source code lives.

Steps:

```bash
$ docker volume create --name sonarqube_data
$ docker volume create --name sonarqube_extensions
$ docker volume create --name sonarqube_logs
$ docker volume ls | grep sonar
local               sonarqube_data
local               sonarqube_extensions
local               sonarqube_logs
$ docker run --rm -p 9000:9000 -v sonarqube_extensions:/opt/sonarqube/extensions sonarqube:latest
   .
   .
   .
2020.05.25 07:57:40 INFO  ce[][o.s.ce.app.CeServer] Compute Engine is operational
2020.05.25 07:57:41 INFO  app[][o.s.a.SchedulerImpl] Process[ce] is up
2020.05.25 07:57:41 INFO  app[][o.s.a.SchedulerImpl] SonarQube is up
```

Wait until the server starts complete, and then exit with `CTRL+C`.

You can now add whatever plugin you may need.

Startup the server again:

```bash
$ docker run -d --name sonarqube -p 0.0.0.0:9000:9000 -v sonarqube_data:/opt/sonarqube/data -v sonarqube_extensions:/opt/sonarqube/extensions -v sonarqube_logs:/opt/sonarqube/logs sonarqube:latest
```

Wait a minute or two for the server to start up (you can tail the logs and wait for the message `SonarQube is up`). Then open your browser and navigate to [http://yourserverip:9000/](http://yourserverip:9000/)

Login with the default admin credentials:

* Username: `admin`
* Password: `admin`

Create a new project and download the scanning client as per instructions from the web (below is my example). I downloaded on the `Server`:

```bash
$ cd ~/Downloads
$ mkdir sonarqube_client
$ cd sonarqube_client
$ wget -t 0 -c https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-4.3.0.2102-linux.zip
$ unzip sonar-scanner-cli-4.3.0.2102-linux.zip
$ mv sonar-scanner-4.3.0.2102-linux ~/opt
```

Add the `bin` folder to your path:

```bash
$ export PATH=$PATH:~/opt/sonar-scanner-4.3.0.2102-linux/bin
$ cd ~/git/learning-kubernetes-basics/app-src/
```

Just before we run the scan, its a good idea to just do another unit test and coverage report, compatible with the Sonarqube reporting engine. At this stage I still assume you are on the `Server` in the `app-src/` directory:

```bash
$ coverage run --source cool_app/ -m unittest
$ coverage xml --omit=test*  -o /tmp/report.xml
```

Finally, run the scan based on the command you copied from the Sonarqube web interface:

```bash
$ sonar-scanner \
  -Dsonar.projectKey=coolapp-test1 \
  -Dsonar.sources=. \
  -Dsonar.host.url=http://192.168.0.160:9000 \
  -Dsonar.login=xxxxxxxxxxxxxxxxxxxx
```

The results from the scan can be seen below. The security findings is ok, as we are not using the random numbers for anything sensitive - in fact, we are not using it at all yet. So for now, the results are ok.

_First Test Run_:

<center><a href="https://raw.githubusercontent.com/nicc777/learning-kubernetes-basics/master/wiki-images/sonarqube-01.png"><img src="https://raw.githubusercontent.com/nicc777/learning-kubernetes-basics/master/wiki-images/sonarqube-01.png" alt="Sonarqube Screenshot" width="350" height="219"></a></center>

_Identifying an Issue_:

<center><a href="https://raw.githubusercontent.com/nicc777/learning-kubernetes-basics/master/wiki-images/sonarqube-02.png"><img src="https://raw.githubusercontent.com/nicc777/learning-kubernetes-basics/master/wiki-images/sonarqube-02.png" alt="Sonarqube Screenshot" width="350" height="235"></a></center>

_Accepting an Issue_:

<center><a href="https://raw.githubusercontent.com/nicc777/learning-kubernetes-basics/master/wiki-images/sonarqube-03.png"><img src="https://raw.githubusercontent.com/nicc777/learning-kubernetes-basics/master/wiki-images/sonarqube-03.png" alt="Sonarqube Screenshot" width="350" height="231"></a></center>


In terms of the code smells etc. you can review and adjust based on your team's agreed standards and principles.

For certain issues you can now start to raise issues on your backlog, for example like this one:

_Dealing with Code Smells and Other Issues_:

<center><a href="https://raw.githubusercontent.com/nicc777/learning-kubernetes-basics/master/wiki-images/sonarqube-04.png"><img src="https://raw.githubusercontent.com/nicc777/learning-kubernetes-basics/master/wiki-images/sonarqube-04.png" alt="Sonarqube Screenshot" width="350" height="190"></a></center>

At this stage I'm not going to work too much on the code as I want to keep some issues open for the remainder of the exercise, especially once we integrate into a automated pipeline.

## 3.3. Anchore

For the purpose of this section, I followed the [Anchore Engine Quickstart](https://docs.anchore.com/current/docs/engine/quickstart/). These are pretty straight forward. All commands are issued on the `Server`:

```bash
$ wget https://docs.anchore.com/current/docs/engine/quickstart/docker-compose.yaml
$ docker-compose up -d
```

__Note__: I tried using the [`helm` instructions](https://docs.anchore.com/current/docs/engine/engine_installation/helm/), but at the time of doing this exercise I was unable to get that to work. I basically got the following error: `Error: unable to build kubernetes objects from release manifest: unable to recognize "": no matches for kind "Deployment" in version "extensions/v1beta1"`. You are welcome to try those instructions - my error may very well be to do with my setup at the time and I did not want to waste time figuring that out - at least for now.

After a couple of minutes you can check that everything is up and running:

```bash
$ docker-compose ps
         Name                        Command               State           Ports
-----------------------------------------------------------------------------------------
anchore_analyzer_1        /docker-entrypoint.sh anch ...   Up      8228/tcp
anchore_api_1             /docker-entrypoint.sh anch ...   Up      0.0.0.0:8228->8228/tcp
anchore_catalog_1         /docker-entrypoint.sh anch ...   Up      8228/tcp
anchore_db_1              docker-entrypoint.sh postgres    Up      5432/tcp
anchore_policy-engine_1   /docker-entrypoint.sh anch ...   Up      8228/tcp
anchore_queue_1           /docker-entrypoint.sh anch ...   Up      8228/tcp

$ docker-compose exec api anchore-cli system status
Service apiext (anchore-quickstart, http://api:8228): up
Service policy_engine (anchore-quickstart, http://policy-engine:8228): up
Service simplequeue (anchore-quickstart, http://queue:8228): up
Service analyzer (anchore-quickstart, http://analyzer:8228): up
Service catalog (anchore-quickstart, http://catalog:8228): up

Engine DB Version: 0.0.13
Engine Code Version: 0.7.1
```

Next, you have to give it some time to download all the core vulnerability data feeds to download. I used a watch to check the progress:

```bash
$ watch -n 5 docker-compose exec api anchore-cli system feeds list
```

You will see something like this, updating every 5 seconds. You should see the `RecordCount` column update:

```text
Every 5.0s: docker-compose exec api anchore-cli system feeds list                                                                                                                                                                ng3: Tue May 26 09:52:45 2020

Feed                   Group                  LastSync                          RecordCount
github                 github:composer        pending                           None
github                 github:gem             pending                           None
github                 github:java            pending                           None
github                 github:npm             pending                           None
github                 github:nuget           pending                           None
github                 github:python          pending                           None
nvdv2                  nvdv2:cves             pending                           None
vulnerabilities        alpine:3.10            2020-05-26T07:40:02.766452        1725
vulnerabilities        alpine:3.11            2020-05-26T07:40:23.556078        1904
vulnerabilities        alpine:3.3             2020-05-26T07:40:45.805279        457
vulnerabilities        alpine:3.4             2020-05-26T07:40:51.695487        681
vulnerabilities        alpine:3.5             2020-05-26T07:40:59.911796        875
vulnerabilities        alpine:3.6             2020-05-26T07:41:10.282724        1051
vulnerabilities        alpine:3.7             2020-05-26T07:41:22.997568        1395
vulnerabilities        alpine:3.8             2020-05-26T07:41:39.918251        1486
vulnerabilities        alpine:3.9             2020-05-26T07:41:58.003937        1558
vulnerabilities        amzn:2                 2020-05-26T07:42:16.888168        351
vulnerabilities        centos:5               2020-05-26T07:42:32.336340        1347
vulnerabilities        centos:6               2020-05-26T07:43:06.856408        1407
vulnerabilities        centos:7               2020-05-26T07:43:46.212746        1070
vulnerabilities        centos:8               2020-05-26T07:44:30.166426        281
vulnerabilities        debian:10              2020-05-26T07:44:47.306459        22804
vulnerabilities        debian:11              2020-05-26T07:48:53.480421        19949
vulnerabilities        debian:7               pending                           None
vulnerabilities        debian:8               pending                           None
vulnerabilities        debian:9               pending                           None
vulnerabilities        debian:unstable        pending                           None
vulnerabilities        ol:5                   pending                           None
vulnerabilities        ol:6                   pending                           None
vulnerabilities        ol:7                   pending                           None
vulnerabilities        ol:8                   pending                           None
vulnerabilities        rhel:5                 pending                           None
vulnerabilities        rhel:6                 pending                           None
vulnerabilities        rhel:7                 pending                           None
vulnerabilities        rhel:8                 pending                           None
vulnerabilities        ubuntu:12.04           pending                           None
vulnerabilities        ubuntu:12.10           pending                           None
vulnerabilities        ubuntu:13.04           pending                           None
vulnerabilities        ubuntu:14.04           pending                           None
vulnerabilities        ubuntu:14.10           pending                           None
vulnerabilities        ubuntu:15.04           pending                           None
vulnerabilities        ubuntu:15.10           pending                           None
vulnerabilities        ubuntu:16.04           pending                           None
vulnerabilities        ubuntu:16.10           pending                           None
vulnerabilities        ubuntu:17.04           pending                           None
vulnerabilities        ubuntu:17.10           pending                           None
vulnerabilities        ubuntu:18.04           pending                           None
vulnerabilities        ubuntu:18.10           pending                           None
vulnerabilities        ubuntu:19.04           pending                           None
vulnerabilities        ubuntu:19.10           pending                           None
vulnerabilities        ubuntu:20.04           pending                           None
```

__Note__: In my case it took just over an hour for the process to complete.

Running a scan on our two images:

```bash
$ docker-compose exec api anchore-cli image add 192.168.0.160:5000/cool-app-base:15
Image Digest: sha256:c210e613404161c01afaddc59f760635fb3c158490416ff468ffd55a03201c82
Parent Digest: sha256:c210e613404161c01afaddc59f760635fb3c158490416ff468ffd55a03201c82
Analysis Status: not_analyzed
Image Type: docker
Analyzed At: None
Image ID: 615a9beae619997f10c1d7edb3c6dfa506fd48886df9c13e7db8544e57c50307
Dockerfile Mode: None
Distro: None
Distro Version: None
Size: None
Architecture: None
Layer Count: None

Full Tag: 192.168.0.160:5000/cool-app-base:15
Tag Detected At: 2020-05-26T08:52:27Z

$ docker-compose exec api anchore-cli image add 192.168.0.160:5000/cool-app:12
Image Digest: sha256:c6b73127c3b89c6acea47f954e524e56b9ef3a573be0a3a2b84e622987dd6ef7
Parent Digest: sha256:c6b73127c3b89c6acea47f954e524e56b9ef3a573be0a3a2b84e622987dd6ef7
Analysis Status: not_analyzed
Image Type: docker
Analyzed At: None
Image ID: 92279ac115238eebe0b9574fe4a2738d5c1c1f15269d0d4e55b40d4f46e88d56
Dockerfile Mode: None
Distro: None
Distro Version: None
Size: None
Architecture: None
Layer Count: None

Full Tag: 192.168.0.160:5000/cool-app:12
Tag Detected At: 2020-05-26T08:53:29Z
```

And now we wait for the scan to complete, for example:

```bash
$ docker-compose exec api anchore-cli image wait 192.168.0.160:5000/cool-app:12
Status: analyzing
Waiting 5.0 seconds for next retry.
Status: analyzing
Waiting 5.0 seconds for next retry.
   .
   .
   .
```

Once it's complete, we can inspect the result:

```bash
$ docker-compose exec api anchore-cli image vuln 192.168.0.160:5000/cool-app:12 all
Vulnerability ID        Package                                                 Severity          Fix                    CVE Refs        Vulnerability URL                                                     Type        Feed Group          Package Path
CVE-2009-5155           libc-bin-2.27-3ubuntu1                                  Low               None                                   http://people.ubuntu.com/~ubuntu-security/cve/CVE-2009-5155           dpkg        ubuntu:18.04        pkgdb
CVE-2009-5155           libc-dev-bin-2.27-3ubuntu1                              Low               None                                   http://people.ubuntu.com/~ubuntu-security/cve/CVE-2009-5155           dpkg        ubuntu:18.04        pkgdb
CVE-2009-5155           libc6-2.27-3ubuntu1                                     Low               None                                   http://people.ubuntu.com/~ubuntu-security/cve/CVE-2009-5155           dpkg        ubuntu:18.04        pkgdb
   .
   .
   .
$ docker-compose exec api anchore-cli evaluate check 192.168.0.160:5000/cool-app:12
Image Digest: sha256:c6b73127c3b89c6acea47f954e524e56b9ef3a573be0a3a2b84e622987dd6ef7
Full Tag: 192.168.0.160:5000/cool-app:12
Status: pass
Last Eval: 2020-05-26T09:33:24Z
Policy ID: 2c53a13c-1765-11e8-82ef-23527761d060
```

__Note__: Take note of the final `Status` line.

You will have to make an educated guess as to any interventions you may need to take. 

# 4. Scenario Discussion

In this scenario we looked at three technologies we can introduce in our pipelines to ensure we enforce security from the onset. This scenario did not build the solutions into the actual pipeline, but it was more an exploratory exercise. In the next scenario I will start to enforce some of the checks in the pipeline.

## 4.1 Trail-Map Progress

| Category                               | Technologies & Patterns Used | Progress and other notes |
|----------------------------------------|------------------------------|--------------------------|
| Containers (Docker)                    | Docker                       | Current application and database have been containerized |
| CI/CD                                  | Jenkins & Argo               | Pipelines into the development/testing environment is complete |
| Orchestration & Application Definition | Minikube, `kubectl`          | We have created a Kubernetes cluster in a lab environment using Minikube. All infrastructure and applications were manually deployed using the `kubectl` command. |
| Observability and Analysis             | n/a                          | not started yet          |
| Service Proxy, Discovery & Mesh        | n/a                          | not started yet          |
| Networking, Policy & Security          | Securing the `CI` pipeline. Tooling: `Jake`, `Sonarqube` and `anchore` | The first real security interventions have started. Still a lot to do. The tooling still need to be integrated into the pipeline. |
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

* Article: [20 DevSecOps Reference Architectures to Help](https://blog.sonatype.com/start-with-devsecops-reference-architectures) (last accessed 2020-05-25)
* Article: [DevSecOps - A New Chance for Security](https://dzone.com/articles/shifting-left-devsecops) (last accessed 2020-05-25)
* Article: [How to implement Docker image scanning with open source tools](https://sysdig.com/blog/docker-image-scanning/) (last accessed 2020-05-25)
* [Anchore](https://anchore.com/) - A service that analyzes docker images and applies user-defined acceptance policies to allow automated container image validation and certification
* [Free/Open Source Source Code Scanners from Sonatype](https://www.sonatype.com/products-dev-tools)
  * [Jake](https://github.com/sonatype-nexus-community/jake) - An OSS Index integration to check your Conda environments for vulnerable Open Source packages
* [Sonarqube Static Code Analysis](https://www.sonarqube.org/)