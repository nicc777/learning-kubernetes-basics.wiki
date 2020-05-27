
- [1. Objectives of the Scenario](#1-objectives-of-the-scenario)
- [2. Technology & Patterns](#2-technology--patterns)
- [3. Step-by-Step Demo Walk Through](#3-step-by-step-demo-walk-through)
  - [3.1. Integrating Sonarqube into the Jenkins Pipeline](#31-integrating-sonarqube-into-the-jenkins-pipeline)
  - [3.2. Integrating Anchore into the Jenkins Pipeline](#32-integrating-anchore-into-the-jenkins-pipeline)
- [4. Scenario Discussion](#4-scenario-discussion)
  - [4.1 Trail-Map Progress](#41-trail-map-progress)
  - [4.2 Cloud-Native Principles Progress](#42-cloud-native-principles-progress)
- [5. References](#5-references)

# 1. Objectives of the Scenario

In this scenario I explore ways to integrate some of the security tooling from [the previous scenario](scenario-600001) into the `CI` pipeline.

The plan:

| Tool        | Integration                                       |
|-------------|---------------------------------------------------|
| `Jake`      | I use this from my local development environment. |
| `Sonarqube` | Integrate just before the build step              |
| `Anchore`   | Integrate after each of the Image build steps     |

I'm not going to worry about `Jake` in this scenario. I'm sure each developer can figure out how to integrate their favorite/required static code analysis tool into their IDE.

# 2. Technology & Patterns

We are introducing more gates in our pipeline that need to pass. As a result, we will be in effect adding steps to our build process.

This scenario is a continuation of [the previous scenario](scenario-600001), but where we will now start to introduce more complex workflow within the pipeline.

# 3. Step-by-Step Demo Walk Through

## 3.1. Integrating Sonarqube into the Jenkins Pipeline

TODO

## 3.2. Integrating Anchore into the Jenkins Pipeline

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

TODO