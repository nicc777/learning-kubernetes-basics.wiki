
- [1. Objectives of the Scenario](#1-objectives-of-the-scenario)
- [2. Technology & Patterns](#2-technology--patterns)
- [3. Step-by-Step Demo Walk Through](#3-step-by-step-demo-walk-through)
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
| 3  | Within the `CI` leg, use tools to scan code and containers. | `Sonarqube` and `Anchore` | The primary focus of this scenario, wehere we will implement the two Ope Source products in our `CI` pipeline. |
| 4  | Assuming the `CD` have done an automated deployment, you can use this phase for penetration testing and vulnerability scanning, assuming you are applying the Cloud-Native principle of `Dev/Prod Parity` which should ensure your testing environment very closely resembles your production environment. | Upto your penetration testing team. Probably [Kali Linux](https://www.kali.org/) | Not applicable for this series |
| 5  | Ensure sufficient gates are in place to ensure all security testing passed before releasing into production. | Not a tool per se but more the concept of `GitOps` configured with sufficient rules to satisfy your particular needs in terms of compliance and governance. | Not applicable for this series |
| 6  | Ensure the `CD` pipeline into production can only be triggered from an approved Pull Request (see previous step). This is mainly a `CD` configuration concern. | `Argo` | Not applicable yet (for future implementation) |
| 7  | Various tools and approaches can be used to ensure your applications are properly secured at all times. | Various, dependant on your operational environment. | Not applicable for this series |
| 8  | Mainly concentrating on the `Detect` portion of Information Security practices. Includes event correlation etc. | Several [Open Source `SIEM`](https://logz.io/blog/open-source-siem-tools/) are available. Also depends largely on your operational environment. | Not applicable yet (for future implementation) |
| 9  | See point 1 to 3 | n/a | n/a |
| 10 | See point 4 to 6 | n/a | n/a |
| 11 | See point 7 and 8 | n/a | n/a |

# 3. Step-by-Step Demo Walk Through

TODO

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

* Article: [20 DevSecOps Reference Architectures to Help](https://blog.sonatype.com/start-with-devsecops-reference-architectures) (last accessed 2020-05-25)
* Article: [DevSecOps - A New Chance for Security](https://dzone.com/articles/shifting-left-devsecops) (last accessed 2020-05-25)
* Article: [How to implement Docker image scanning with open source tools](https://sysdig.com/blog/docker-image-scanning/) (last accessed 2020-05-25)
* [Anchore](https://anchore.com/) - A service that analyzes docker images and applies user-defined acceptance policies to allow automated container image validation and certification
* [Free/Open Source Source Code Scanners from Sonatype](https://www.sonatype.com/products-dev-tools)
  * [Jake](https://github.com/sonatype-nexus-community/jake) - An OSS Index integration to check your Conda environments for vulnerable Open Source packages
* [Sonarqube Static Code Analysis](https://www.sonarqube.org/)