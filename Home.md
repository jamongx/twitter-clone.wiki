# Twitter (Clone)
Personal project, Twitter clone that is based on a microservices architecture


# Considerations
There are several considerations to ensure that the system in a microservices architecture is robust, scalable, and maintainable.

- [Design and Decoupling](design-and-decoupling.md)
- [Data Management](data-management.md)
- [Communication](communications.md)
- [Scalability and Performance](scalability.md)
- [Deployment and Orchestration](deployment.md)
- [Logging](logging.md)
- [Monitoring](monitoring.md)
- [Security](security.md)
- [Documentation and Governance](documentation.md)
- [Identify and resolve bottlenecks](bottlenecks.md)
- [Reliability and Resilience](resilience.md)


# System Design
High level design and architecture of the system.

- [Requirements](requirement.md)
- [Back of the envelope estimation](back-of-the-envelope-estimation.md)
- [Technical stack](technical-stack.md)
- [High-level design](high-level-design.md)
- [Data model design](data-model.md)
- [External communication, API design](api-design.md)
- [Inter-service communication](inter-comm.md)
- [Detailed design](detailed-design.md)


# Build CI/CD pipeline
Build CI/CD pipeline on AWS, using Ansible, Jenkins, GitHub, Docker, Kubernetes and SonarQube.
This includes required software, environment variable settings, database configurations, etc.

- [Basic Preparations](basic-preparations.md)
- [AWS Configuration](aws.md)
- [Git Repository](git-repository.md)
- [Install Jenkins](jenkins.md)
- [Install Ansible](ansible.md)
- [Jenkins & Git Integration](jenkins-git-integration.md)
- [Configure Jenkins Pipeline](config-jenkins-pipeline.md)
- [Write a Dockerfile](write-dockerfile.md)
- [Trigger Build](trigger-build.md)
- [Run Tests](run-tests.md)
- [Docker Build](docker-build.md)
- [Push to Docker Registry](push-docker-registry.md)
- [Write Ansible Playbook](write-ansible-playbook.md)
- [Run Ansible Playbook](run-ansible-playbook.md)
- [Create Kubernetes YAML Files](kubernetes-yaml-files.md)
- [Kubernetes Deployment](kubernetes-deployment.md)
- [Monitoring and Logging](monitoring-logging.md)
- [Documentation](documentation.md)


# Development Plan
Develop the services including database schemas, API endpoints, and class diagrams according to the plan.


## Phase 1
- [Gateway Service](gateway-service.md)
- [Service Discovery](service-discovery.md)
- [User Service](user-service.md)


## Phase 2
- [Tweet Service](tweet-service.md)
- [Media Service](media-service.md)
- [Timeline Service](timeline-service.md)
- [Notification Service](notification-service.md)
- [Search Service](search-service.md)
- [Message Service](message-service.md)
- [Ranking Service](ranking-service.md)
- [Analytics Service](analytic-service.md)


# [Test Plan](test-plan.md)
Specifies the testing strategy and individual test cases.


# Contribution Guidelines
- [Getting Started](getting-started.md)
- [Java Code Style Guide](java-code-style-guide.md).
- [Logging Style](logging-style.md)
- [Submitting Changes](submitting-changes.md)
- [Branching Strategy](branching-strategy.md)
- [Code Reviews](code-reviews.md)
- [Issue Tracking](issue-tracking.md)
- [Testing](testing.md)


# References
- [System Design Interview - An Insider’s Guide](https://www.amazon.ca/System-Design-Interview-insiders-Second/dp/B08CMF2CQF)
- [Karan Pratap Singh - System Design (2022)](https://www.karanpratapsingh.com/courses/system-design/twitter)


# History
- [2023-09-19, Jenkins CI/CD Pipeline - SonarQube, Docker, Github Webhooks on AWS](2023-09-19.md)